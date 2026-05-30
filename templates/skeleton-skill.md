---
name: ${skill-id}
description: 当${正例 1}、${正例 2}、${正例 3}时使用；不要用于${反例 1，转 ${另一个 skill}}、${反例 2}。覆盖：${域内主题 1}、${域内主题 2}、${域内主题 3}。
---

# ${中文 skill 名}

## 目标

一句话说清这个 skill 解决什么业务问题。
例：把${域}里的 ${input}，按 ${rule_source} 判成 ${output}。

## 触发条件

优先触发本 Skill：
- ${正例 1：业务场景 + 关键词}
- ${正例 2}
- ${正例 3}

不要触发本 Skill：
- ${反例 1：什么场景应转给 `${another-skill}`}
- ${反例 2}

## 必读资源

- `data/rules.json`：结构化规则；agent 推理必先读
- `data/eval_cases.json`：测评样本（Console 评测套件读它）
- `references/playbook.md`：判定优先级、必查项、bad case 归因
- `schemas/review-output.schema.json`：输出 schema 镜像

## 流程

1. ${第 1 步：先做什么判断，决定是否转给别的 skill}
2. ${第 2 步：把原始输入还原成业务主题}
3. ${第 3 步：查 `data/rules.json` 找命中规则}
4. ${第 4 步：按 ${某种优先级} 判定每条 finding 的档位}
5. ${第 5 步：输出符合 schema 的结构化结果，`selected_skill.id = ${skill-id}`}

## 判定优先级

- `t1 / ${最重档 zh}`：${什么样的命中算最重}
- `t2 / ${次档 zh}`：${…}
- `t3 / ${三档 zh}`：${…}
- `t4 / ${最轻档 zh}`：${…}

## Bad case 归因

- ${常见错判 1：症状 → 修法}
- ${常见错判 2}

## 反例样本（不应被本 skill 触发的输入）

- ${反例输入 1}：因为 ${原因}，应转给 ${another-skill}
- ${反例输入 2}：因为 ${原因}，应转给 ${another-skill}
