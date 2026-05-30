# 纠正反馈闭环

平台的差异化能力之一：**每个用户的每次「纠正」都会自动改进系统，且改进只对该用户生效**（不污染其他人、不动团队基线）。

## 闭环

```
业务侧 finding 卡片 ──[用户点「纠正」]──▶ 弹窗：原级别 ▼ → 改为 ▼ + 一句话说明
        │
        ▼ POST /api/<id>/corrections
┌──────────────────────────────────────────────┐
│ 1. 落库 corrections 表                          │
│ 2. 用户没 fork 过来源 skill → 自动 fork 到       │
│    user_skills（团队基线不动）                   │
│ 3. 把这条修正翻成 override 文本，追加进           │
│    该 user-skill 的 custom_rules                │
│ 4. 异步 update_lessons_from_corrections          │
│    → 摘要写回 working.md「历史修正摘要」段        │
└──────────────────────────────────────────────┘
        │
        ▼ 下次该用户跑同类对象
┌──────────────────────────────────────────────┐
│ • skill 路由先看用户有没有 fork → 有就用 user 版 │
│ • system prompt 注入 working.md（含修正摘要）    │
│ • 模型自然就用上这个用户的口径                    │
└──────────────────────────────────────────────┘
```

## 后端要点

### Schema

```python
class Correction(BaseModel):
    id: str; user_id: str; source_run_id: str; source_finding_id: str
    skill_id: str; user_skill_id: str | None
    subject: str | None                 # 被纠正的判定主题
    original_tier: str; suggested_tier: str
    comment: str; created_at: str

class UserSkill(BaseModel):
    id: str; user_id: str; parent_skill_id: str
    name: str; prompt: str; custom_rules: str    # markdown override 段
    notes: str; version: int; created_at: str; updated_at: str
```

### 写入流程

```python
@router.post("/corrections")
async def post_correction(body: CorrectionCreate):
    corr = storage.insert_correction(body)
    user_skill = storage.get_user_skill(body.user_id, body.skill_id)
    if not user_skill:                                  # 没 fork 过就 fork
        parent = storage.get_skill(body.skill_id)
        user_skill = storage.fork_skill(body.user_id, parent, name=f"{parent.name}（我的版本）")
    storage.append_user_skill_rule(user_skill.id, render_correction_as_override(corr))
    memory.update_lessons_from_corrections(body.user_id)   # 后台跑，不阻塞
    return {"correction": corr, "user_skill_id": user_skill.id}
```

### override 文本格式（占位示例，按域填）

```md
- 当 ${聚合维度} = ${X} 时，「${判定主题}」按 ${新档} 处理而不是 ${原档}（原因：${用户说明}）
```

例：`- 当 ${聚合维度} = ${某类} 时，「${某主题}」按「跟进」处理而不是「报警」（原因：${这个口径在我们这边的实际情况}）`

> 示例里**不要写任何真实客户/合作方/人名**——一律占位。

## 前端要点

- finding 卡片右上角一个小「纠正」按钮 → 开弹窗
- 弹窗：原档/新档两个下拉 + 一句话说明 Textarea（不是大表单——业务用户只想说「这条不对，改成这样」）
- 保存触发 `POST /corrections`，本地乐观更新该 finding 的档位，toast：「已记录 · 同类问题下次按你的口径判」
- 「我的偏好」页展示「我的修正记录」列表（原档 → 新档 + 说明 + 来源 skill）

## 「不要」清单

- ❌ 不要让纠正改**团队 skill** —— 永远 fork 到 user_skills，团队基线不动
- ❌ 不要弹大表单（分类/打标签/关联）—— 一句话搞定
- ❌ 不要 await `update_lessons_from_corrections` —— 放后台，不阻塞 UI
- ❌ 不要把 corrections 当训练数据 —— 它是 personal override layer，不训模型
- ❌ 不要在 Agent 调试 UI 里藏掉「这次用了哪些 user-skill override」—— 不展示就成黑盒
