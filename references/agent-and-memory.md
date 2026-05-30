# Agent 与记忆系统

两条硬规矩：
1. **所有 LLM 调用走 Pydantic AI**，禁止裸调任何 LLM SDK（见 `llm-and-deepseek.md`）
2. **每次 agent 调用都注入当前用户的工作记忆**，让 agent 看见这个用户的口径

这两条加起来 = 系统的「AI 原生」骨头。

## Pydantic AI 模式

### 为什么不裸调 LLM

- typed output 让前后端 type 对得上，前端不用做 schema 校验
- `retries=3` 救命——模型偶尔输出不合 schema 的 JSON
- `run_stream()` 给逐 token delta，配 SSE 直接做流式 UI
- 换模型只改 `build_model()` 一处（见 `llm-and-deepseek.md`）

### 共享 agent 工厂

```python
# app/core/agent_base.py
from app.core.llm import build_model      # OpenAI 兼容，默认 DeepSeek
from app.core import memory

def memory_system_block(user_id: str) -> str:
    md = memory.render_for_agent(user_id)   # 已剥注释 + 限长
    if not md:
        return ""
    return f"\n\n## 用户工作记忆（每次调用自动注入）\n\n{md}\n"

def compose_system_prompt(base: str, user_id: str, extras: list[str] | None = None) -> str:
    """统一拼装 system prompt。所有 agent 调用都走这个。"""
    parts = [base, memory_system_block(user_id)]
    if extras:
        parts.extend(extras)
    return "".join(p for p in parts if p)
```

### Typed agent（结构化输出）

```python
# app/assistants/<id>/agents/<primary_object>_agent.py
from pydantic import BaseModel
from typing import Literal
from pydantic_ai import Agent
from app.core.agent_base import build_model, compose_system_prompt

class ReviewOutput(BaseModel):
    tier: Literal["t1", "t2", "t3", "t4"]   # 对应访谈得到的 4 档分级
    title: str
    reason: str
    recommendation: str | None = None
    confidence: float = 0.8

BASE_PROMPT = "你是${域}的判定 agent，按域内 skill 给出结构化判断……"

agent = Agent(model=build_model(), output_type=ReviewOutput, retries=3, system_prompt=BASE_PROMPT)  # ← retries 必加

async def review(user_id: str, payload: dict) -> ReviewOutput:
    sys = compose_system_prompt(BASE_PROMPT, user_id)
    result = await agent.run(json.dumps(payload, ensure_ascii=False), model_settings={"system": sys})
    return result.output
```

### 流式 chat（无 output_type）

```python
# app/core/chat.py —— 共享聊天框架，各助理复用，人设/prompt 各是各的
def build_chat_agent(persona_prompt: str) -> Agent:
    return Agent(model=build_model(), system_prompt=persona_prompt)

async def stream_chat(agent: Agent, user_id: str, prompt: str, history: list, context: dict):
    sys = compose_system_prompt(
        agent._system_prompt, user_id,
        extras=[f"\n## 当前上下文\n```json\n{json.dumps(context, ensure_ascii=False)}\n```\n"],
    )
    async with agent.run_stream(prompt, message_history=history, model_settings={"system": sys}) as r:
        async for delta in r.stream_text(delta=True):
            yield delta
```

> 助理人设（界面自称名 + 语气）作为 `persona_prompt` 传进来，**不写死**。比如「你是${人设名}，简洁、专业、不卑不亢。」

### SSE endpoint + 前端消费

```python
# app/assistants/<id>/chat.py
from fastapi.responses import StreamingResponse

@router.post("/chat/stream")
async def chat_stream(body: ChatStreamRequest):
    async def event_source():
        try:
            async for delta in stream_chat(CHAT_AGENT, body.user_id, body.prompt, body.history, body.context):
                yield f"data: {json.dumps({'delta': delta})}\n\n"
            yield "data: [DONE]\n\n"
        except Exception as e:
            yield f"data: {json.dumps({'error': str(e)})}\n\n"
    return StreamingResponse(event_source(), media_type="text/event-stream")
```

前端用 `fetch` + `ReadableStream` 读 `data:` 行，`[DONE]` 收尾；`MarkdownBlock` 收到增量自动重渲，自带流式 MD 效果。（不用 `EventSource`——它不支持 POST body。）

---

## 记忆系统

### 文件位置

```
backend/runtime/memories/<user_id>/working.md
```

### 六段固定 schema（平台统一）

```md
# 我 · 工作记忆

## 我是谁 / 工作背景
- 角色：${业务岗位}
- 负责${主对象}类型：（按需补充）
- 常对接${聚合维度}：（按需补充）

## 我的口径 / 个人偏好
- 默认处理指令：（这个岗位默认怎么判）
- 重点关注：${域专属示例}

## ${聚合维度}笔记
<!-- 每个聚合维度一行：- {名称}: {笔记} -->

## 术语别名
<!-- 每条一行：- {别名} → {正式名称} -->

## 历史修正摘要
<!-- 暂无修正记录 -->

## 自由笔记
```

### 注入规则

```python
# app/core/memory.py
import re, pathlib
MAX_INJECTED_CHARS = 4500   # 防止挤爆 context window
HTML_COMMENT_RE = re.compile(r"<!--.*?-->", re.DOTALL)

def render_for_agent(user_id: str) -> str:
    path = memories_dir(user_id) / "working.md"
    if not path.exists():
        return ""
    stripped = HTML_COMMENT_RE.sub("", path.read_text(encoding="utf-8")).strip()
    if len(stripped) > MAX_INJECTED_CHARS:
        stripped = stripped[:MAX_INJECTED_CHARS] + "\n\n…（已截断）"
    return stripped
```

章节级 API（前端可单段读写）：`get_section(user_id, title)` / `put_section(user_id, title, body)`。前端「我的偏好」页用 `MarkdownEditor` 整文件编辑；「纠正」流程只追加到「历史修正摘要」段。

### 修正自动回写记忆

`memory.update_lessons_from_corrections(user_id, recent_n=20)`：拉用户最近 N 条纠正，摘要成几行人话，写回「## 历史修正摘要」段，下次 agent 调用自动注入。这是「纠正反馈闭环」的核心——见 `corrections-loop.md`。

## 必备 agent 清单（每个助理至少）

| Agent | 干嘛 | typed | stream |
|---|---|---|---|
| `preflight_agent` | 上传后预识别（主对象类型、聚合维度归属、关键字段） | ✅ | ❌ |
| `<primary_object>_agent` | 主判定 agent（结构化输出 finding 列表） | ✅ | ❌ |
| `portrait_agent` | 聚合维度横向画像（多份主对象聚合洞察） | ✅ | ❌ |
| `chat_agent` | 通用对话（浮动 chat） | ❌ | ✅ |

`portrait_agent` 调用前**必须 trim 输入**（如 30 份原始 run → 最多 12 份只留关键字段）——模型在大 context 下 JSON 容易崩，`retries=3` 也救不回来。

## 「不要」清单

- ❌ 不要在业务代码里裸 `import` LLM SDK —— 走 `build_model()`
- ❌ 不要每次新建 Agent —— 模块级 init 一次（agents 无状态）
- ❌ 不要忘 `retries=3`
- ❌ 不要在非 chat agent 的 prompt 里写人设话术 —— 那是 chat_agent 的事，别的 agent 一律业务 prompt
- ❌ 不要把记忆当 RAG 用 —— 它是「这个用户的口径覆盖层」，不是知识库（知识库走 skill 的 `references/`）
- ❌ 不要把别的用户的记忆混进来 —— `<user_id>/` 严格隔离
