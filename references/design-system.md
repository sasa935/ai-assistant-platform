# 设计系统 · 主题是参数，不是硬规矩

一个平台**内部**统一一套视觉语言（让一组助理看起来像一家人）；但**配色 / 人设名 / 头像 / 平台名都是参数**——访谈里问出来、在一处集中配置，不写死成「不许改」。下面给一套**默认主题**（玻璃态 + 一组柔和渐变），换主题只改 token。

## 主题 token（集中在一处）

```css
/* styles.css —— 改这里就换全平台主题 */
:root {
  /* 品牌主/副色：默认给一组，平台可改。用 RGB 分量便于透明度叠加 */
  --brand-primary:   124 92 255;   /* 默认主色 */
  --brand-secondary:  34 211 238;  /* 默认副色 */
  --brand-accent:    255 180 67;

  /* 分级语义色（必须保持「色越红越严重」，这条是认知约定，别改语义） */
  --tier-1: 239 68 68;     /* 最重 红 */
  --tier-2: 249 115 22;    /* 橙 */
  --tier-3: 245 158 11;    /* 黄 */
  --tier-4: 16 185 129;    /* 最轻 绿 */

  --ink: 15 18 23;  --ink-subtle: 55 65 81;  --ink-muted: 107 114 128;  --ink-faint: 156 163 175;
}
```

**唯一的硬约定**：分级语义色「越红越严重」，因为业务用户靠颜色读严重度。品牌主副色随便换。

## 玻璃态 + 氛围底（默认视觉语言）

```css
.glass        { background: rgba(255,255,255,.55); backdrop-filter: blur(20px); border: 1px solid rgba(255,255,255,.7); }
.glass-strong { background: rgba(255,255,255,.85); backdrop-filter: blur(24px); border: 1px solid rgba(255,255,255,.8); }
.glass-faint  { background: rgba(255,255,255,.35); backdrop-filter: blur(16px); border: 1px solid rgba(255,255,255,.5); }

.shadow-glass-sm { box-shadow: 0 1px 2px rgba(15,18,23,.04), 0 4px 12px rgba(15,18,23,.04); }
.shadow-glass-md { box-shadow: 0 2px 4px rgba(15,18,23,.05), 0 8px 24px rgba(15,18,23,.06); }
.shadow-glass-lg { box-shadow: 0 4px 12px rgba(15,18,23,.06), 0 24px 64px rgba(15,18,23,.08); }
```

```css
/* 页面级柔光底；颜色引用品牌 token，换主题自动跟着变 */
.aurora-bg {
  background:
    radial-gradient(40% 40% at 20% 10%, rgb(var(--brand-primary) / .18) 0%, transparent 60%),
    radial-gradient(40% 40% at 80% 20%, rgb(var(--brand-secondary) / .16) 0%, transparent 60%),
    radial-gradient(40% 40% at 60% 90%, rgb(var(--brand-accent) / .14) 0%, transparent 60%),
    linear-gradient(180deg, #f8f7fb 0%, #f3f1f7 100%);
  background-attachment: fixed;
}
```

渐变文字（大字号高亮，引用品牌色）：

```css
.text-gradient {
  background: linear-gradient(135deg, rgb(var(--brand-primary)) 0%, rgb(var(--brand-secondary)) 100%);
  -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent; color: transparent;
}
```

## 组件目录（统一命名 / 统一 API）

新平台起手先把这些原子建好（CVA 做变体，不要手写 className 大杂烩）：

| 组件 | 文件 | 关键 props |
|---|---|---|
| `Card` | `ui/Card.tsx` | `variant: "glass" \| "glass-strong" \| "glass-faint"` |
| `Badge` | `ui/Badge.tsx` | `tone`（含 4 档分级色）, `size` |
| `Button` | `ui/Button.tsx` | `variant: "primary" \| "gradient" \| "glass" \| "soft" \| "ghost" \| "outline"`, `size`, `asChild` |
| `Input`/`Textarea` | `ui/Input.tsx` | Radix forwarded ref |
| `Switch`/`Tabs`/`Tooltip`/`Dialog` | `ui/*.tsx` | Radix |
| `Avatar` | `ui/Avatar.tsx` | `name`, `size` |
| `Progress`/`Separator` | `ui/*.tsx` | — |
| **`MarkdownEditor`** | `ui/MarkdownEditor.tsx` | `value`, `onChange`, `storageKey`, 默认并排，⌘+B 加粗 / ⌘+K 链接 |

## 人设（参数化）

```
src/components/brand/
├── BrandMark.tsx          # logo + 平台名 + 英文 subtitle
└── AssistantAvatar.tsx    # 助理人设头像 —— 名字/图片都是参数
```

`AssistantAvatar` 接受人设名/图片作为参数，不写死任何具体形象。一个平台内的多个助理可以共用一套头像风格，也可以各有各的——访谈决定。

## 命名约定

| 类型 | 风格 | 示例 |
|---|---|---|
| React 组件文件 | PascalCase | `RiskScatter.tsx` |
| 工具函数文件 | camelCase | `utils.ts` |
| 页面 | PascalCase | `Overview.tsx` |
| 后端 Python | snake_case | `agent_base.py` |
| 助理包目录 / Skill 目录 | kebab-case | `intake-check/` |
| SQLite 表 | snake_case 复数 | `runs`、`findings`、`user_skills` |

## 「不要」清单

- ❌ 不要把品牌色写死成「不许改」—— 它是 token，平台自己定
- ❌ 不要改分级色的语义顺序 —— 越红越严重是认知约定
- ❌ 不要用 Material UI / Ant Design / Chakra —— 站在 Tailwind + Radix + CVA 上，混栈就乱
- ❌ 不要写 `style={{…}}` inline —— 一律 Tailwind className
- ❌ 不要用 emoji 装饰 UI —— 用图标库（如 lucide-react）
