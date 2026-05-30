# ai-assistant-platform

> 一套**与行业无关**的方法论 + 脚手架，配合 [Claude Code](https://claude.com/claude-code) 使用：把「某个岗位每天的活儿」快速变成一个**真能用、能在本地一条命令起起来给人看**的 AI 原生工作台。
>
> An industry-agnostic **Claude Code skill** for rapidly scaffolding AI-native *role-assistant* platforms — one **portal home** + a set of **decoupled, independently-deployable assistants** — and standing it up locally so people can see it actually work.

制造质量、财务对账、HR 初筛、设备点检、供应链供销、政务审批、农牧核查…… 只要这个岗位的工作能讲清楚，就能套这套出一个助理。它抽象的是**一套设计**，不绑定任何具体行业、产品或人设。

## 这是什么

**一个平台 = 一个门户首页（App Store 式入口）+ 一组岗位助理。** 每个助理是自包含、互相解耦的一个单元（自己的后端包、路由、skill、数据边界），助理之间零互相依赖，只共用一层很薄的平台内核。你不需要事先知道会有几个助理——加一个就插一个，谁也不影响谁；任意助理日后能干净拆出去独立部署。

核心特点：

- 🗣️ **先反问，再动手** —— 触发后第一件事是需求访谈，逐条问清（做什么助理、叫什么、哪些 skill/规则/测评、是否通用、用什么模型），不脑补。专为「现场问需求 → 讨论 → 当场做原型 → 本地起起来」的演示设计。
- 🧩 **门户 + 可插拔独立助理** —— 加助理像装 App；解耦守卫测试守住边界，单进程本地起，可独立部署。
- 🖥️ **两条线、都上界面** —— 业务侧（每天用）+ Console 搭建侧（配置/调优/观测）；业务功能点得到、测评看着跑。
- 🧠 **AI 原生底盘** —— FastAPI + Pydantic AI + 每用户记忆注入 + 文件系统级 skill + 纠正反馈闭环。
- 🔌 **模型可换，默认 DeepSeek** —— OpenAI 兼容接口，换模型只改一处；**key 只走环境变量，绝不进代码或仓库**。
- 💻 **本地优先** —— 本地起通是硬目标；上云 / CI/CD / GitHub 都是可选后续。

## 安装

把它克隆进 Claude Code 的 skills 目录即可：

```bash
git clone https://github.com/sasa935/ai-assistant-platform ~/.claude/skills/ai-assistant-platform
```

> 想装在某个项目里而不是全局，克隆到该项目的 `.claude/skills/ai-assistant-platform` 即可。
> 重启 Claude Code 后，相关请求会自动触发本 skill。

## 怎么用

在一个空目录里起 `claude`，说一句类似的话：

> 我要给**质量管理**这个岗位做一个 AI 助理平台，第一个助理先做**来料检验判定**。

它会**先跟你走一遍需求访谈**，然后搭门户底座、落地第一个助理，最后**在本地把前后端起起来**让你看见它能用。之后每加一个助理，再走一遍「加一个助理」子流程。

## LLM 配置

默认接 DeepSeek（OpenAI 兼容）。把这三个环境变量配好（如写进 `~/.zshrc` 的 `export`），任何项目都能复用：

```bash
export DEEPSEEK_API_KEY="你的key"
export LLM_BASE_URL="https://api.deepseek.com/v1"
export LLM_MODEL="deepseek-chat"
```

换别的厂商（通义 / OpenAI / 本地 vLLM…）只改 `LLM_BASE_URL` + `LLM_MODEL` + 对应 key。**任何密钥都只走环境变量，不要写进代码。**

## 结构

```
ai-assistant-platform/
├── SKILL.md                       # 中心:两个过程 + 反问第0步 + 门户/可插拔助理
├── templates/
│   ├── requirements-interview.md  # 需求访谈(反问)
│   ├── new-project-CLAUDE.md.tmpl
│   └── skeleton-skill.md
├── references/
│   ├── architecture-stack.md      # 门户+可插拔独立助理+解耦守卫
│   ├── llm-and-deepseek.md        # LLM/DeepSeek 接入
│   ├── ia-portal-and-surfaces.md  # App Store 首页 + 业务/Console 两条线
│   ├── console-and-evals.md       # 把业务功能与测评摆上界面
│   ├── design-system.md           # 主题参数化
│   ├── agent-and-memory.md        # Pydantic AI + 每用户记忆
│   ├── corrections-loop.md        # 纠正 → fork 用户技能 闭环
│   ├── filesystem-skills.md       # 文件系统级 skill
│   └── overview-hero.md           # 首屏 hero strip 配方
└── examples/
    └── example-assistants.md      # 跨行业映射示例(全虚构占位)
```

## License

[MIT](LICENSE)
