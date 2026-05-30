# 架构与技术栈 · 门户 + 可插拔独立助理

这套栈在多个真实项目上跑通过，**不要重新选型**。新平台起手就用这套；想换某一块（如 SQLite → Postgres）的时机写在每节末尾。

核心约束一句话：**一个平台一个门户 + 一组互相解耦的助理。助理之间零互相 import，只依赖一层薄薄的 `app/core/` 平台内核。** 这样你不需要事先知道会有几个助理，也能让任意助理日后干净拆出去独立部署。

## 后端

### 核心栈

| 层 | 选什么 | 为什么 |
|---|---|---|
| Web 框架 | **FastAPI** | 类型友好、SSE 支持好、Pydantic 一脉相承 |
| Agent 框架 | **Pydantic AI** | typed output、retries、stream 都有；**禁止裸调 LLM SDK** |
| LLM | **OpenAI 兼容客户端，默认 DeepSeek** | 见 `llm-and-deepseek.md`；换模型只改一处 |
| 持久化 | **SQLite + 文件系统** | 单文件、易备份、本地即生产；并发写变大再上 Postgres |
| 包管理 | **uv** | 比 pip/poetry 快很多，lockfile 跨平台 |
| Server | **uvicorn**（`--reload` 开发 / `--workers N` 生产） | — |

### 目录约定 —— 门户 + 可插拔助理

一个平台一个后端 app。门户装配 + 平台内核在 `app/` 顶层与 `app/core/`；**每个助理是 `app/assistants/<id>/` 下一个自包含的包**。

```
backend/
├── pyproject.toml · uv.lock
└── app/
    ├── main.py                 # 门户：装配各助理 router + 平台公共接口（health / 注册表 / me-* / files）
    ├── agent_main.py           # （可选）单独的 agent app，给「拆出去独立部署」留缝
    ├── core/                   # 平台内核 —— 每个助理都依赖它，助理之间互不依赖
    │   ├── config.py           # 从 os.environ 读：模型 / key / 路径
    │   ├── registry.py         # 助理注册表：自动发现 assistants/* 的 manifest
    │   ├── deps.py             # 共享 DI providers（get_store / get_llm / get_user…）
    │   ├── llm.py              # build_model()（OpenAI 兼容，默认 DeepSeek）
    │   ├── storage.py          # SQLite schema + CRUD + 幂等迁移；每助理独立表命名空间
    │   ├── memory.py           # 每用户 working memory 读写 + render_for_agent
    │   ├── agent_base.py       # compose_system_prompt() —— 平台共享 agent 工厂
    │   └── chat.py             # 共享聊天框架（build_chat_agent / stream_chat）
    └── assistants/             # 每个助理一个自包含包（可整包拷走独立部署）
        └── <id>/
            ├── __init__.py     # ★ manifest：声明 id / 名称 / 图标 / 路由前缀 / 状态
            ├── routes.py       # APIRouter(prefix="/api/<id>") —— REST
            ├── chat.py         # APIRouter(prefix="/api/<id>") —— 复用 core.chat
            └── agents/         # 这个助理专属的 typed agents（typed + retries=3）
        
backend/runtime/                # 运行时数据；git ignore 内容、保留目录
├── <platform>.db
├── memories/<user_id>/working.md
└── uploads/
```

**依赖方向只有一个**：`main.py → assistants/<id>/ → core/`。助理之间**零互相 import**，由解耦守卫测试守住——这是「任意助理能干净拆出去」的地基。

### 助理 manifest（自描述 + 自动发现）

每个助理在 `__init__.py` 声明一份 manifest，门户靠它自动发现、前端靠它画卡片：

```python
# app/assistants/intake_check/__init__.py
from app.core.registry import AssistantManifest
from .routes import router as rest_router
from .chat import router as chat_router

manifest = AssistantManifest(
    id="intake-check",
    name="来料检验助理",          # 显示名（参数，不写死）
    icon="ClipboardCheck",        # lucide 图标名
    prefix="/api/intake-check",
    status="active",              # active / building / paused
    routers=[rest_router, chat_router],
)
```

```python
# app/core/registry.py（要点）
import importlib, pkgutil
from dataclasses import dataclass, field
from fastapi import APIRouter

@dataclass
class AssistantManifest:
    id: str
    name: str
    icon: str
    prefix: str
    status: str = "active"
    routers: list[APIRouter] = field(default_factory=list)

def discover() -> list[AssistantManifest]:
    """扫 app.assistants 下每个子包，收集 manifest。加助理 = 放个新包，零改动门户。"""
    import app.assistants as pkg
    found = []
    for m in pkgutil.iter_modules(pkg.__path__):
        mod = importlib.import_module(f"app.assistants.{m.name}")
        if hasattr(mod, "manifest"):
            found.append(mod.manifest)
    return found
```

```python
# app/main.py（要点）
from fastapi import FastAPI
from app.core.registry import discover

app = FastAPI()
ASSISTANTS = discover()
for a in ASSISTANTS:
    for r in a.routers:
        app.include_router(r)

@app.get("/api/assistants")              # 门户首页读这个画卡片
def list_assistants():
    return [{"id": a.id, "name": a.name, "icon": a.icon,
             "prefix": a.prefix, "status": a.status} for a in ASSISTANTS]
```

### 解耦守卫（别省这条测试）

```python
# tests/test_assistant_boundaries.py
import ast, pathlib, pytest

ASSISTANTS_DIR = pathlib.Path("app/assistants")
IDS = [p.name for p in ASSISTANTS_DIR.iterdir() if p.is_dir() and not p.name.startswith("_")]

@pytest.mark.parametrize("aid", IDS)
def test_no_cross_assistant_import(aid):
    """每个助理只许依赖 app.core；不许 import 别的助理的包。"""
    for py in (ASSISTANTS_DIR / aid).rglob("*.py"):
        tree = ast.parse(py.read_text(encoding="utf-8"))
        for node in ast.walk(tree):
            mod = (getattr(node, "module", None)
                   or (node.names[0].name if isinstance(node, ast.Import) else ""))
            if mod and mod.startswith("app.assistants.") and f"app.assistants.{aid}" not in mod:
                pytest.fail(f"{py} 跨助理 import 了 {mod} —— 只许走 app.core")
```

这条测试是「将来某个助理能干净拆出去独立部署」的保险。每加一个助理就让它进这条测试。

### 关键代码契约

所有 agent 走同一个工厂、所有 system prompt 走同一个拼装函数（见 `agent-and-memory.md`）。Typed agent 必带 `retries=3`；流式 chat 走 `run_stream` + SSE。

### 升级路径

- **SQLite → Postgres**：写并发 > 50 req/s 或要真正多机部署时。`storage.py` 的 SQL 99% 兼容。
- **某个助理 → 独立服务**：当某个助理需要独立团队 / 独立扩容 / 独立发版时。因为 `assistants/<id>/` 边界已切干净（守卫测着），把这个包连同 `core/` 拷出去单起一个 app 即可——**不重写、不换范式**。在那之前别拆，一个进程的运维成本远低于多服务。

---

## 前端

### 核心栈

| 层 | 选什么 |
|---|---|
| Build | **Vite** |
| Language | **TypeScript** strict |
| Framework | **React 19**（hooks + Suspense + transitions） |
| Routing | **React Router**（BrowserRouter + Outlet） |
| Styling | **Tailwind** + tailwindcss-animate + **CVA**（变体管理） |
| Primitives | **Radix UI**（dialog / tabs / tooltip / switch…） |
| Motion | **Framer Motion** |
| Charts | **Recharts** |
| Cmd palette / Toast | **cmdk** / **sonner** |
| Markdown | 项目内轻量 `lib/markdown.tsx`，不引重型库 |

### 目录约定

```
frontend/src/
├── App.tsx                 # BrowserRouter —— 门户首页 + 每个助理一条路由 shell
├── AppProvider.tsx         # 全局 store + API client + chat state
├── styles.css              # tailwind base + 主题 token（参数化，见 design-system.md）
├── lib/
│   ├── api.ts              # fetch wrapper（拼 API_BASE）
│   ├── assistants.ts       # 助理注册表 + findAssistantByPath（对应后端 /api/assistants）
│   ├── store.ts · types.ts · markdown.tsx
├── components/
│   ├── ui/                 # Card Badge Button Input MarkdownEditor…（CVA）
│   ├── brand/              # BrandMark + AssistantAvatar（人设头像，参数化）
│   ├── layout/             # Shell / Sidebar / ConsoleSidebar / Topbar —— 按当前助理路由切换
│   └── chat/               # FloatingChat —— 按当前助理显示身份
└── pages/
    ├── Home.tsx            # ★ 门户首页（App Store 式助理卡片网格）
    └── <id>/               # 每个助理一个目录：业务侧页面 + console/ 搭建侧 + 它自己的 api.ts
```

### 路由约定

- `/` —— **门户首页**（App Store 式：所有助理平铺成卡片，点哪个进哪个），不挂业务功能
- 每个助理一条 shell：`/<id>`（业务侧）+ `/<id>/console/*`（搭建侧）
- 进哪个助理，sidebar / topbar / FloatingChat 就只显示哪个助理——`findAssistantByPath(pathname)` 解析当前助理
- 业务侧 ↔ Console 用切换器切，不要把 console 入口塞业务 sidebar

### 升级路径

- bundle 太大（> 1.5 MB gzipped）：用 `manualChunks` 把 charts / framer 拆出来
- SSR 需求出现：从 Vite 切到 Next.js；JSX 不动，路由要重写

---

## 跨端契约

- 前端 `lib/types.ts` 和后端 `schemas` **永远一一对应**——任一边加字段，另一边同步，否则 TS 报错
- 后端发 `snake_case`，前端**不要**自动转 camelCase——保持原样省心
- 时间字段统一 ISO 8601 字符串 + 前端相对时间渲染
- API 路径：
  - 每个助理走 `/api/<id>/*` 前缀（该助理 `routes.py` 的 `APIRouter(prefix=...)`）
  - 平台公共走无助理前缀的 `/api/*`：`/api/health`、`/api/assistants`（注册表）、`/api/me/*`（个人偏好与技能）、`/api/raw-files/*`
  - 助理首屏聚合 `GET /api/<id>/overview` 一次性返回；`POST /api/<id>/chat/stream` SSE 流式
  - 前端统一拼 `API_BASE`（`VITE_API_BASE_URL`）——别写裸相对 `/api/...`，生产环境反代缺 `/api` 前缀会被当 SPA 兜底返回 index.html（真踩过的坑）
