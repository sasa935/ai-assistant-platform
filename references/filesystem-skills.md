# 文件系统级 Skills

助理的业务知识不放数据库、不放向量库、不写死在代码里——**全部放在 `.claude/skills/<name>/` 目录**。Claude Code 起会话时自动扫描，agent 路由时按 description 触发。这也是「改规则不改代码」的根基。

## 目录结构

```
.claude/skills/
├── ${assistant}-${primary}-review/    # 某助理的主判定 skill
│   ├── SKILL.md                       # 必有
│   ├── references/
│   │   ├── playbook.md                # 判定优先级、必查项
│   │   └── casebook.md                # 历史样本人话版
│   ├── data/
│   │   ├── rules.json                 # 结构化规则（agent 用）
│   │   ├── eval_cases.json            # 测评样本（Console 评测套件读它）
│   │   └── case_expectations.json     # 期望矩阵
│   ├── schemas/
│   │   └── review-output.schema.json  # agent output 的 JSON Schema 镜像
│   └── scripts/
│       └── skill_tools.py             # 这个 skill 用到的工具函数
├── ${assistant}-portrait/             # 聚合画像 skill
├── handoff-package/                   # 通用：审计 / 交接 / 备份（平台层共享）
└── evaluation-observability/          # 通用：测评 + 观测（平台层共享）
```

> **专属 vs 通用**（访谈第 ⑦ 项问过）：助理专属的 skill 放在该助理相关命名下；多个助理通用的（如下面两个）抽到平台层一份，所有助理共享，**不要分叉**。

## SKILL.md 必备结构

```md
---
name: ${skill-id}
description: ${什么时候触发 · 含正例 + 反例 · 用域里真会说的词}
---

# ${中文 skill 名}

## 目标
一句话说清这个 skill 解决什么业务问题。

## 触发条件
优先触发：${正例…}
不要触发：${反例，转 ${另一个 skill}}

## 必读资源
- `data/rules.json` · `references/playbook.md` …

## 流程
1. … 2. … 3. 输出符合 `schemas/review-output.schema.json`

## 判定优先级 / Bad case 归因
- …
```

**SKILL.md 是给 agent 看的真身**；业务用户看的是 Console「技能维护」UI（直接渲染 SKILL.md，见 `console-and-evals.md`）。

## description 字段写法

这是 agent 决定是否触发 skill 的**唯一依据**，必须：

1. **覆盖正反例**：「当 X、Y、Z 时使用；不要用于 A、B，转 ${另一个 skill}」
2. **用域专属名词**：业务真的会说的词，不用「通用/全能」这种泛词
3. **不超过 4-5 行**：按语义匹配，太长不一定准

## 必有的两个通用 skill

每个新平台起手就把这两个建好（平台层共享，所有助理通用）：

- `handoff-package/` —— 生成「审计快照 / 团队交接 / 备份」三类导出包
- `evaluation-observability/` —— 组织测评集、排查样本失败、生成回归报告（Console「评测套件」的后端逻辑）

## 一个 SKILL.md 写多少

- **长**（>500 行）→ 切成 `references/` 子文件，SKILL.md 挂链接
- **短**（<50 行）→ 大概率漏了触发条件/必读资源，补回来
- **典型**：100-300 行，能让 agent 一次读完就知道怎么干

## 数据文件约定

| 文件 | 内容 | 谁读 |
|---|---|---|
| `data/rules.json` | 结构化规则 `[{id, title, category, tier, content}]` | agent + 后端 |
| `data/eval_cases.json` | 测评样本 `[{id, input, expected}]` | Console 评测套件 |
| `schemas/*.schema.json` | JSON Schema 镜像 | 前端类型 / 后端校验 |
| `scripts/*.py` | 这个 skill 专属脚本 | 后端 import |

## 用户级技能 fork

业务侧「我的技能」(`/<id>/me/skills`) 是 team skill 的 fork 层：

- team skill 在 `.claude/skills/<x>/`
- user fork 在 SQLite `user_skills` 表（`user_id, skill_id, custom_prompt, custom_rules, notes, version`）
- agent 运行时合并：**user fork override > team skill base**
- fork 要么用户手动点，要么「纠正」流程自动触发（见 `corrections-loop.md`）

## 「不要」清单

- ❌ 不要把 skill 内容硬编码在代码里 —— 必须 SKILL.md
- ❌ 不要一个 SKILL.md 塞多个互斥业务 —— 切多个 skill
- ❌ 不要在 description 写「通用 / 全能」—— agent 永远不知道该不该触发
- ❌ **不要把 PII / 真实客户名 / 真实人名写进 `data/`** —— 一律占位（甲方 A / 对象 X）
- ❌ 不要忘了 Console「技能维护」UI 要能 CRUD 这些 skill —— 后端配 `/api/<id>/skills/*`
