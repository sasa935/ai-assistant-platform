# 接 LLM · 默认 DeepSeek（OpenAI 兼容）

这套平台的所有 LLM 调用都走**一个 OpenAI 兼容客户端**。默认接 **DeepSeek**（便宜、中文好、OpenAI 兼容），但**模型是可换的**——任何 OpenAI 兼容端点（DeepSeek / 通义 / 月之暗面 / 本地 vLLM / OpenAI 本体……）改一处配置即可。

## 铁律：key 只走环境变量，绝不进代码或仓库

- ✅ 代码只读 `os.environ` / `.env`（`.env` 必须在 `.gitignore` 里）
- ❌ 任何明文 key 写进 `.py` / `.ts` / 提交进 git —— 一次都不行
- 开源 / 交接前再扫一遍：仓库里不该出现任何 `sk-` 开头的真实串

## 优先复用本机已配好的 key

很多开发机已经把 DeepSeek key 全局配在环境变量里了。**起项目时先探一下环境变量，读到就直接用，不要急着问用户要、更不要让用户把 key 贴进代码：**

```bash
# 探测（只看存不存在，不打印明文）
[ -n "$DEEPSEEK_API_KEY" ] && echo "已有 DEEPSEEK_API_KEY，直接复用" || echo "未配置，需向用户索取"
echo "base_url=${LLM_BASE_URL:-未设}  model=${LLM_MODEL:-未设}"
```

约定这三个环境变量（很多机器上已全局配好）：

| 变量 | 默认值 | 说明 |
|---|---|---|
| `DEEPSEEK_API_KEY` | （无，必填） | DeepSeek API key |
| `LLM_BASE_URL` | `https://api.deepseek.com/v1` | OpenAI 兼容端点 |
| `LLM_MODEL` | `deepseek-chat` | 默认模型名 |

**读到了就用；读不到，再请用户给一个 key**，然后引导他配成环境变量（或写进项目 `.env`，`.env` 进 `.gitignore`），而不是贴进代码。

> 想让「所有项目都能用同一个 key」，最省心的是把这三个变量写进 shell 配置（如 `~/.zshrc` / `~/.bashrc`）的 `export`，新开的终端和任何项目都能 `os.environ` 读到。**这是用户本机的事，skill 文档里只描述这个模式，不要写任何具体机器上的路径。**

## 校验 key 是否可用（最轻量，不耗 token）

```bash
curl -s https://api.deepseek.com/user/balance -H "Authorization: Bearer $DEEPSEEK_API_KEY"
# 返回 {"is_available":true, "balance_infos":[...]} 即可用
```

## 统一模型工厂（所有 agent 共用）

```python
# app/core/llm.py
from openai import AsyncOpenAI
from pydantic_ai.models.openai import OpenAIModel
from app.core.config import settings   # 从 os.environ 读

def build_model(timeout: float = 60.0) -> OpenAIModel:
    """所有 agent 共用的模型工厂。换模型 / 换厂商只改这里。"""
    return OpenAIModel(
        model_name=settings.llm_model,                  # e.g. "deepseek-chat"
        openai_client=AsyncOpenAI(
            base_url=settings.llm_base_url,             # e.g. "https://api.deepseek.com/v1"
            api_key=settings.deepseek_api_key,          # 来自 os.environ
            timeout=timeout,
        ),
    )
```

```python
# app/core/config.py
import os
from dataclasses import dataclass

@dataclass(frozen=True)
class Settings:
    deepseek_api_key: str = os.environ.get("DEEPSEEK_API_KEY", "")
    llm_base_url: str = os.environ.get("LLM_BASE_URL", "https://api.deepseek.com/v1")
    llm_model: str = os.environ.get("LLM_MODEL", "deepseek-chat")

settings = Settings()
```

## 为什么走 Pydantic AI 而不是裸调

- **typed output**：前后端 type 对得上，前端不用做 schema 校验
- **`retries=3`**：DeepSeek 偶尔输出不合 schema 的 JSON，重试救命
- **`run_stream()`**：逐 token delta，配 SSE 直接做流式 UI
- **换模型只改 `build_model()` 一处**，不用全代码搜

详见 `agent-and-memory.md`。

## 换模型 / 多模型路由

- 换厂商：改 `LLM_BASE_URL` + `LLM_MODEL` + 对应的 key 环境变量即可，代码不动。
- 多模型分流（某类任务用更强的模型）：在 `app/core/llm.py` 加一个按任务类型选模型的 router，业务代码仍只调 `build_model(task=...)`。

## 「不要」清单

- ❌ 不要在业务代码里 `import openai` 直接调——走 `build_model()`
- ❌ 不要把 key、base_url 之外的东西写死——其余都从 `os.environ` 读
- ❌ 不要在文档/代码/示例里出现任何真实 key 或具体机器路径
- ❌ 不要忘了 `retries=3`——DeepSeek 输出不合 schema 是日常
