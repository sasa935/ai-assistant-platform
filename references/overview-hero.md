# 首屏 Hero Strip 配方

每个助理业务侧 Overview 的**第一张卡**是这个 hero strip。一行容下「问候 + CTA + 4 个 KPI」，让业务用户一眼看到「今天有几件事要看」。屏效是这套平台对「PoC 感」系统的核心差异——**不是两张卡、不是上下堆。**

## 长什么样

```
┌─────────────────────────────────────────────────────────────────────┐
│ [头像]  [chip: ${助理名} · 今日盘点]   [meta: 最近运行 · 时间]         │
│         中午好，这里有 N 件事需要你今天看一下。                         │
│         [主CTA][次CTA][问助理今天看什么]      ┌─┐┌─┐┌─┐┌─┐           │
│                                              │KP││KP││KP││KP│         │
│                                              └─┘└─┘└─┘└─┘             │
└─────────────────────────────────────────────────────────────────────┘
```

## 1:1 实现（节选，直接抄）

```tsx
// pages/<id>/Overview.tsx
<Card variant="glass" className="overflow-hidden">
  <div className="relative px-6 py-5">
    <div className="absolute -top-16 -right-12 h-72 w-72 rounded-full opacity-30 blur-3xl pointer-events-none"
         style={{ background: "rgb(var(--brand-primary) / .5)" }} />
    <div className="relative flex flex-col lg:flex-row lg:items-center gap-4">
      {/* LEFT · 问候 + CTA */}
      <div className="flex items-start gap-4 min-w-0 flex-1">
        <AssistantAvatar size={60} />
        <div className="flex-1 min-w-0">
          <div className="flex items-center gap-2 text-xs text-ink-muted">
            <Badge tone="brand" size="sm"><Sparkles className="h-2.5 w-2.5" />{assistantName} · 今日盘点</Badge>
            <span className="text-ink-faint truncate">
              {activeRun ? `${activeRun.name} · ${formatRelative(activeRun.started_at)}` : "等待第一次"}
            </span>
          </div>
          {/* 大字号问候 · 整句渐变 · 单行兜底 */}
          <h2 className="mt-1.5 text-[19px] leading-tight font-semibold tracking-tight whitespace-nowrap overflow-hidden text-ellipsis">
            <span className="text-ink">{greeting}，</span>
            {urgent.count > 0
              ? <span className="text-gradient">这里有 {urgent.count} 件事需要你今天看一下。</span>
              : overview.total > 0
              ? <span className="text-gradient">今天没有告警，{overview.total} 份${主对象}可以回看。</span>
              : <span className="text-gradient">从「上传与识别」开始第一份${主对象}。</span>}
          </h2>
          <div className="mt-2 flex flex-wrap gap-1.5">
            <Button variant="gradient" size="sm" asChild><Link to="upload">主CTA</Link></Button>
            <Button variant="glass"    size="sm" asChild><Link to="library">次CTA</Link></Button>
            <Button variant="soft"     size="sm" onClick={() => openChat("今天最值得看的几件事是？")}>问{assistantName}今天看什么</Button>
          </div>
        </div>
      </div>
      {/* RIGHT · 4 KPI · 固定宽居中 */}
      <div className="grid grid-cols-4 gap-1.5 shrink-0 lg:w-[460px]">
        <KpiChip label="${KPI1}" value={kpi1} tone="t-quantity" />
        <KpiChip label="${KPI2}" value={kpi2} tone="t-risk" />
        <KpiChip label="${KPI3}" value={kpi3} tone="t-focus" />
        <KpiChip label="${KPI4}" value={kpi4} tone="t-health" />
      </div>
    </div>
  </div>
</Card>
```

`KpiChip` 是一个玻璃态小卡（图标 + label + 大号数字），用 CVA 管 tone。

## 关键参数（别改）

| 元素 | 值 | 不能改的原因 |
|---|---|---|
| Avatar | **60 px** | 字号 + KPI 共生比例的甜点 |
| 问候字号 | **19 px** | 22px 会断行（窄屏更明显） |
| 单行兜底 | `whitespace-nowrap overflow-hidden text-ellipsis` | 不允许换行，超出 `…` |
| 卡片 padding | `px-6 py-5` | 紧凑但不挤 |
| CTA size | `sm` | 大 button 会顶字号 |
| KPI 容器宽 | `lg:w-[460px]` | 4 × 110 + gap，稳定不跳 |
| KPI value 字号 | **20 px** | 与 sidebar 数字/正文层级平衡 |

## 「N 件事」计算

```tsx
const urgent = useMemo(() => {
  // 域专属口径，但「相加 = 紧迫度」的设计不变
  const open = aggregates.reduce((a, x) => a + x.open_count, 0);
  const latest = activeRun?.findings.filter(f => f.tier === "t1" || f.tier === "t2").length ?? 0;
  const warn = insights.filter(i => i.tone === "t1" || i.tone === "t2").length;
  return { count: open + latest + warn };
}, [aggregates, activeRun, insights]);
```

「什么算 1 件事」由域 PM 想清楚；给助理留学习口子（记忆里能记下「上次我说 X 不该算 1 件事」这种修正）。

## 三种语态

| 状态 | 文案 |
|---|---|
| 有事 | ${问候}，**这里有 N 件事需要你今天看一下。** |
| 无事 | ${问候}，**今天没有告警，N 份${主对象}可以回看。** |
| 空白 | ${问候}，**从「上传与识别」开始第一份${主对象}。** |

问候按时段切：

```tsx
function getGreeting() {
  const h = new Date().getHours();
  return h < 5 ? "夜深了" : h < 11 ? "早上好" : h < 14 ? "中午好" : h < 18 ? "下午好" : "晚上好";
}
```

## 验收

- 浏览器 1280px 宽下问候不换行
- 渐变方向：主色 → 副色，从中文过渡到右边数字自然过渡
- 4 个 KPI 居中、总宽稳定不因数字长短跳动
- KPI tone 顺序：量 → 风险 → 重点 → 健康度，读起来像看体检报告
