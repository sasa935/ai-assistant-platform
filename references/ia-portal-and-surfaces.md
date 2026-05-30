# 信息架构：门户首页 + 每个助理的两条线

平台的 IA 是**两层**：

- **第一层 · 门户首页**（`/`）—— App Store 式入口。所有助理平铺成卡片，列出各自名称、状态、入口。**不挂任何业务功能，是纯启动页。** 门户是平的，没有「大中小、管理层」之类的层级——业务自己怎么分组就怎么分组。
- **第二层 · 每个助理一条 shell** —— 进了某个助理（`/<id>`），才是下面讲的「业务侧 + Console」两条 sidebar。**这两条是这个助理自己的**：进 A 助理只显示 A 的导航、身份、浮窗；进 B 助理只显示 B 的。用 `findAssistantByPath(pathname)` 解析当前助理、整套 shell 跟着切。

下面「业务侧 / Console」的所有规则，都是在**单个助理的 shell 内**成立的。示例路由都要带助理前缀：业务侧 = `/<id>/*`，Console = `/<id>/console/*`，个人段 = `/<id>/me/*`。

## 门户首页（App Store 式）

```
┌──────────────────────────────────────────────────────────────┐
│  ${平台名}                                          [搜索/⌘K]   │
│  选一个助理开始今天的工作                                        │
│                                                                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │ [icon]   │  │ [icon]   │  │ [icon]   │  │   ＋     │       │
│  │ 来料检验  │  │ 应收对账  │  │ 设备点检  │  │ 新建助理 │       │
│  │ active   │  │ active   │  │ building │  │          │       │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
└──────────────────────────────────────────────────────────────┘
```

- 卡片数据来自后端 `GET /api/assistants`（registry 自动发现，加一个助理就多一张卡，**门户零改动**）
- 卡片显示：人设头像/图标 + 助理名 + 状态徽标（active / building / paused）
- 点卡片 → 进 `/<id>`（该助理业务侧）
- 「新建助理」卡片（可选）→ 指向 Console 或一段「怎么加助理」的引导

## 两条线的分工

| | 业务侧（默认） | Console 搭建侧 |
|---|---|---|
| 路由前缀 | `/<id>` | `/<id>/console/*` |
| 用户 | 业务团队（每天用） | 产品 + 工程（按需进） |
| 核心目标 | 完成今天的工作 | 配置 / 调优 / 观测 / **跑测评** |
| 界面上突出 | **所有业务功能**点得到 | **所有测评 + 运行观测**看得到 |
| 视觉气质 | 友好、面板感、彩色 | 紧凑、数据感、克制 |

> 这一点是「AI 原生」的体现：**业务功能和测评都摆在界面上**，不是埋在代码或脚本里。详见 `console-and-evals.md`。

## 业务侧 sidebar 模板

每个助理的业务侧 `Sidebar.tsx` 按这个分段（占位用 `${}`，访谈结果填进去）：

```tsx
const sections = [
  { label: "今日", items: [
    { to: "/<id>", end: true, label: "${域}总览", icon: "Compass", hint: "今日聚光灯 · 摘要" },
  ]},
  { label: "${主对象}处理", items: [   // 围绕访谈得到的 3 个动作命名
    { to: "/<id>/upload", label: "上传与识别", icon: "UploadCloud", hint: "批量 · 自动判型" },
    { to: "/<id>/queue",  label: "${主对象}队列", icon: "Inbox", hint: "进行中 · 已完成" },
  ]},
  { label: "${主对象}库", items: [
    { to: "/<id>/library",        label: "${主对象}库",  icon: "FolderKanban", hint: "按${聚合维度} / 类型" },
    { to: "/<id>/${aggregate}",   label: "${聚合维度}画像", icon: "Users", hint: "跨${主对象}聚合洞察" },
  ]},
  { label: "知识", items: [
    { to: "/<id>/knowledge", label: "知识快查", icon: "BookOpen", hint: "标准 · 口径" },
  ]},
  { label: "我的", items: [    // 必须有，且两条
    { to: "/<id>/me",        end: true, label: "我的偏好", icon: "Heart", hint: "记忆 / 修正 / 收藏" },
    { to: "/<id>/me/skills",            label: "我的技能", icon: "BrainCircuit", hint: "fork · 调试 · 上架" },
  ]},
];
```

**「我的」段必须有，且必须有两条**：「我的偏好」+「我的技能」。这是这套平台区别于普通工作台的地方——**每个用户可以叠自己的口径**（见 `corrections-loop.md`）。

### NavLink「不可同时点亮」陷阱

React Router `NavLink` 默认前缀匹配，`/me/skills` 时 `/me` 也会被算 active。凡「父路径 + 子路径都是 nav item」，父路径必须 `end: true`。

## Console 搭建侧 sidebar 模板

Console 侧**所有助理都长一样**（设计意图：工程师跨助理时不用重新学）。七项固定，名称可按域微调但**存在与顺序不要动**：

```tsx
const items = [
  { to: "/<id>/console",                end: true, label: "控制台总览",  icon: "Gauge",         hint: "Runtime · LLM · 历史" },
  { to: "/<id>/console/debug",          label: "Agent 调试",  icon: "Activity",       hint: "最新 Trace · 工具调用" },
  { to: "/<id>/console/skills",         label: "技能维护",    icon: "BrainCircuit",   hint: "人设 · prompt · 资产" },
  { to: "/<id>/console/rules",          label: "规则库",      icon: "ShieldAlert",    hint: "技能里的判定规则" },
  { to: "/<id>/console/eval",           label: "评测套件",    icon: "ClipboardCheck", hint: "回归 · 历史" },
  { to: "/<id>/console/observability",  label: "运行时观测",   icon: "FlaskConical",   hint: "健康 · 模型 · 集成" },
  { to: "/<id>/console/handoff",        label: "交付导出",    icon: "Archive",        hint: "审计 · 交接 · 备份" },
];
```

「规则库」可按域改名（如财务域叫「记账规则库」），但七项的存在与顺序不要动。

## 两侧切换器

放 sidebar 顶部，logo 下方：

```tsx
<div className="grid grid-cols-2 gap-1.5 rounded-xl bg-white/45 p-1">
  <NavLink to="/<id>" end>业务 · ${助理名}</NavLink>
  <NavLink to="/<id>/console">搭建 · Console</NavLink>
</div>
```

## 「不要」清单

- ❌ 不要把 Console 入口塞业务 sidebar —— 永远靠切换器
- ❌ 不要在业务 sidebar 末端塞「系统状态」「模型在线」之类小卡片 —— 屏效低
- ❌ 不要把「测评 / 观测 / 交付」散在业务侧 —— 必须集中在 Console
- ❌ 不要让两条 sidebar 共用同一个组件 —— `Sidebar.tsx` 和 `ConsoleSidebar.tsx` 是两个独立文件
- ❌ 不要在门户首页搞「层级 / 分层」—— 平铺卡片就好
