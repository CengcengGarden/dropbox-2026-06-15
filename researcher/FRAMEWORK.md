# Single-Ticker Narrative Research Framework
# 单 Ticker 叙事驱动研究框架（美股版）

> 面向**用户已选定的美股单一标的**的按需调研工作流
>
> 核心特征：单 ticker、按需触发（非每日）、叙事驱动、事件驱动、催化剂驱动；弱化财务建模
>
> 设计原则：通用 Agentic IDE 兼容、文件驱动、git 友好

---

## 一、设计前提

### 1.1 用户决策摘要

| 决策项 | 选择 | 对设计的影响 |
|-------|------|------------|
| A 时间安排 | 按需盘后（不每日） | 工作流以"Research Session"为单位，事件触发 |
| B 工作量 | 每次研究跑完整流程 | 单次会话覆盖全部六层 |
| C 语言策略 | 混合（中英素材并存） | 数据模板/prompt 设计为语言无关 |
| D AI 工具 | 通用 Agentic IDE，模型由用户配置 | 不绑定 Cline/Cursor 特定功能 |
| E 数据采集 | 设计输入格式，人工或脚本均可 | 重点设计 schema |
| F 存储 | git 跟踪 | 文件命名、提交规则需配套 |
| G 持仓记录 | 仅做研究，不做交易复盘 | 移除所有 trade record 字段 |
| H Thesis 修改 | 允许人工编辑 | thesis.md 不被锁定，AI 与人共写 |
| I 多 Ticker | 完全独立目录 | `tickers/{TICKER}/` 各自隔离 |
| J 失败恢复 | 跳过 | 无补录机制 |

### 1.2 适用场景

- 已经选定具体研究标的（无需 AI 选股）
- 持仓周期：中期（数周-数月）
- 关注 **why it moves**（叙事/事件/主题），不强求 DCF/相对估值
- 研究节奏：**事件触发**为主（财报、重大公告、行业大事），辅以**周期性主动检视**（每隔几天）

### 1.3 不适用

- 高频/日内交易
- 需要严格基本面建模的长期价值投资
- 量化策略

---

## 二、核心分析框架：六层结构

### 2.1 总览

```
                ┌─────────────────────────┐
                │   核心论点 (Thesis)      │  ← 中央枢纽
                │   多空叙事 / 失效条件     │     (thesis.md)
                └────────────┬────────────┘
                             │
        ┌──────────┬─────────┼─────────┬──────────┐
        │          │         │         │          │
   ┌────▼────┐ ┌──▼────┐ ┌──▼────┐ ┌──▼────┐
   │ ① Narrative│② Theme │③ Catalyst│④ Event │
   │   叙事     │   主题  │  催化剂   │  事件  │
   │   骨架     │   背景  │   引擎    │  验证  │
   │  (story)   │ (风口) │  (前瞻)   │ (后视) │
   └────────────┘└────────┘└──────────┘└────────┘
        ▲          ▲           ▲          ▲
        │          │           │          │
        └──────────┴── 互相校验 ───────────┘
                             │
                ┌────────────┼────────────┐
                │                         │
           ┌────▼─────┐              ┌───▼──────┐
           │⑤ Sentiment│              │⑥ Technical│
           │   情绪    │              │   技术   │
           │   水温    │              │   钟表   │
           │  (赔率)   │              │  (时机)  │
           └──────────┘              └──────────┘
```

### 2.2 各层定位

| 层 | 角色 | 时间方向 | 决定什么 | 美股特定关注点 |
|----|------|---------|---------|--------------|
| ① Narrative | 骨架 | 持续 | "故事是什么" | Sell-side analyst 共识叙事、CEO 表态 |
| ② Theme | 背景 | 中长期 | 故事有没有"风" | Hyperscaler capex / AI cycle / Fed policy |
| ③ Catalyst | 引擎 | 前瞻 | 未来能否验证 | Earnings、analyst day、产品发布、Fed/CPI |
| ④ Event | 验证 | 后视 | 过去对不对 | 8-K/10-Q filings、CEO/CFO 公开发言 |
| ⑤ Sentiment | 水温 | 当下 | 赔率（上下空间） | Short interest、Options flow、13F、Insider Form 4 |
| ⑥ Technical | 钟表 | 短期 | 时机 | 关键价位、200/50 DMA、相对 SPX/QQQ 强弱 |

### 2.3 关键关系

- 叙事是中心，其他五层都是它的证据来源
- 主题给叙事提供"风"，事件验证叙事过去对不对，催化剂决定叙事未来能否验证
- 情绪和技术不直接判断对错，而是判断**赔率**和**时机**
- 论点失效（Thesis Invalidation）通常表现为：
  - 主题熄火（②变弱，例如 hyperscaler capex 周期见顶）
  - 关键事件证伪叙事（④削弱累计，例如财报超预期但价格大跌）
  - 催化剂连续兑现但价格无反应（③与⑤背离，过度拥挤）

---

## 三、中央文件：`thesis.md`（带 MSFT 实例）

每只 ticker 有且仅有一份 `thesis.md`，作为所有分析的中心整合。下面是基于 2026 年 5 月真实 MSFT 上下文的示例填充版本：

```markdown
<!-- 文件: tickers/MSFT/thesis.md -->

# Microsoft (MSFT) — Investment Thesis

Last updated: 2026-05-16 by [user|ai]
Schema version: v1

---

## 0. Static Info / 基本信息

- **Sector / Industry**: Technology / Software & Cloud Infrastructure
- **Market Cap**: ~$3.15T (as of last update)
- **Last Price / 52W Range**: $424.46 / [$355, $475]
- **FY**: Fiscal year ends June (FY26 Q3 = Jan-Mar 2026)
- **Coverage Status**: Active research / Watchlist / Paused
- **Time Horizon**: Medium (1-3 months) / Long (3M+)

---

## 1. Narrative Layer / 叙事层

### Bull Narrative (current dominant)
> Microsoft is the prime beneficiary of the enterprise AI infrastructure cycle.
> Azure is reaccelerating to 40% growth, AI revenue is at $37B run rate, and
> $627B in commercial RPO provides multi-year visibility. The $190B FY26 capex
> commitment is justified by undersupply of AI compute capacity.

**Narrative strength**: Strong / Medium / Weak — currently **Medium-Strong**
**Momentum**: ↑ Strengthening / → Sideways / ↓ Decaying — currently **→**
(post-earnings, market is digesting capex shock)

### Bear Narrative (counter)
> The $720B industry-wide hyperscaler capex is approaching 100% of operating
> cash flows in 2026. If AI demand fails to scale at the pace assumed, MSFT
> faces depreciation drag, idle capacity, and FCF compression. Azure's 40%
> growth has consumed its peak guidance — deceleration risk from here.

### Personal View
- **Direction**: Long / Short / Neutral — **Long**
- **Confidence**: High / Medium / Low — **Medium**
- **Top 3 reasons**:
  1. RPO of $627B = 7-8x current annual cloud revenue, demand pre-booked
  2. Azure reaccel from 33% → 40% breaks "deceleration" bear thesis
  3. Capex elasticity: MSFT can throttle if demand softens (vs over-commit)

---

## 2. Theme Layer / 主题层

| Theme | Purity (this ticker) | Theme Strength | Trend |
|-------|---------------------|---------------|-------|
| Enterprise AI infrastructure | High | Strong | ↑ |
| Hyperscaler capex cycle | High | Peak / Late stage | → (peak debate) |
| Software / SaaS rerating | Medium | Medium | → |
| Fed policy / rate sensitivity | Low (mega-cap defensive) | - | - |

### Theme watch points
- **Critical theme**: Enterprise AI infra demand. Failure signal = any hyperscaler peer guides down capex.
- **Theme exhaustion signals**:
  - Multiple hyperscalers cutting capex guidance in same quarter
  - Enterprise AI ROI studies showing weaker-than-expected adoption
  - GPU oversupply reports from Nvidia / suppliers

---

## 3. Catalyst Layer / 催化剂层（前瞻）

| Date | Event | Type | Expected Impact | Probability | Significance to Narrative | Status |
|------|-------|------|----------------|-------------|--------------------------|--------|
| 2026-05-19 to 2026-05-22 | Microsoft Build conference | Confirmed | Med ↑ | 100% | AI/Copilot product evolution | Pending |
| 2026-07-29 (est) | Q4 FY26 Earnings | Confirmed | Major | 100% | Validates Azure 40% guide; FY27 capex direction | Pending |
| Ongoing 2026 | OpenAI partnership renegotiation news | Speculative | Variable | Med | Restructures revenue share / equity | Monitoring |
| Ongoing | Hyperscaler peer earnings (GOOGL/META/AMZN) | Confirmed | Indirect | 100% | Reads on enterprise AI demand | Monitoring |
| H2 2026 | Possible US tech antitrust action | Speculative | Med ↓ | Low | Sector overhang | Monitoring |

### Catalyst priority
- ⭐⭐⭐ Earnings, FY27 capex guidance (multi-quarter narrative shifts)
- ⭐⭐ Build conference, OpenAI deal news (incremental narrative)
- ⭐ Routine product announcements (sentiment-only)

---

## 4. Event Layer / 事件层（后视，最近 30-60 天）

| Date | Event | Market Reaction | Narrative Impact |
|------|-------|----------------|-------------------|
| 2026-04-29 | Q3 FY26: rev $82.9B (+18%), Azure +40%, AI $37B run rate | -1.1% post-print despite beat | ⚠️ Weakening (capex shock outweighs beat) |
| 2026-04-29 | $190B FY26 capex guide announced | Sell-side mixed: bulls bullish, bears flagged FCF risk | 🔄 Re-narrating (intensity vs efficiency debate) |
| 2026-04-25 | "Capex Trap" coverage emerges (Motley Fool, others) | Sector pressure | ⚠️ Weakening (peer narrative spillover) |

### Cumulative judgment
- Strengthening events: 1
- Weakening events: 2
- Re-framing events: 1
- **Verdict**: Narrative under stress test, not invalidated. Watching for next data point (Build conference, peer earnings).

---

## 5. Sentiment Layer / 情绪层（水温）

Last assessed: 2026-05-12

| Indicator | Current | Previous | Reading |
|-----------|---------|----------|---------|
| Short interest (% of float) | 0.65% | 0.58% | Slight uptick, still very low |
| Insider transactions (Form 4, last 90d) | Net selling, modest | Mixed | Routine 10b5-1, not alarming |
| Institutional flow (13F latest) | Hedge funds trimmed; LO net buyers | Hedge funds added | Rotation to passive/value names |
| Analyst rating distribution | 52 Buy / 8 Hold / 1 Sell | 51 Buy / 9 Hold | Slightly more bullish |
| Options put/call ratio | 0.85 | 0.72 | Slight risk-off lean |
| Reddit / FinTwit chatter | Cooling vs Q1 | Hot in Jan-Feb | Crowd less enthusiastic |

### Sentiment temperature
- Current: **Warm** (cool / warm / hot / euphoric)
- Crowdedness: **Medium** (low / med / high)
- **Risk-reward implication**: Narrative still respected but post-print enthusiasm has cooled. Asymmetry slightly favorable for adds on dips, less so for chasing rallies.

---

## 6. Technical Layer / 技术层（钟表）

Last updated: 2026-05-15

### Key levels (USD)
- **Strong support**: $400 (psychological, prior consolidation top from 2025)
- **Soft support**: $415-420 (post-earnings consolidation low)
- **Soft resistance**: $440 (post-earnings gap)
- **Strong resistance**: $475 (52-week high)

### Pattern & volume
- Pattern: Consolidation post-earnings, holding 50DMA
- Volume: Average post-print, no panic selling
- Relative strength: Roughly in line with QQQ; slight underperformance vs IGV (software)

### Technical alerts for narrative
- **Early warning** (narrative cracks): Daily close below $400 with volume = bear narrative gaining traction
- **Early confirmation** (narrative reasserts): Reclaim $440 with volume = capex concerns priced in

---

## 7. Invalidation Conditions / 失效条件

> When ANY of the below triggers, the thesis is considered invalidated and must
> be rewritten or position exited.

- [ ] Two consecutive quarters of Azure growth deceleration (e.g., 40% → 35% → 30%)
- [ ] Hyperscaler peer (GOOGL/META/AMZN) cuts FY26 capex guidance materially (>10%)
- [ ] Daily close below $400 that is not reclaimed within 10 trading days
- [ ] 3+ "weakening" events accumulate in 30 days without offsetting "strengthening" events
- [ ] OpenAI partnership materially deteriorates (e.g., exclusivity loss, equity write-down)
- [ ] Major regulatory action constraining AI/cloud business (DOJ, EU)

---

## 8. Update Log / 更新日志

| Date | Change | Reason | Source |
|------|--------|--------|--------|
| 2026-05-16 | Initial thesis built | New coverage | session 2026-05-16 |
| 2026-05-16 | Added "capex trap" to bear narrative | Motley Fool / industry coverage | external research |
```

> **关于多语言混合**：
> - 字段标签用中英双语（"Narrative Layer / 叙事层"）
> - 内容用最适合表达的语言。技术术语（capex、RPO、hyperscaler、stablecoin、GENIUS Act）保留英文
> - 中文素材输入时不需翻译，AI 应能直接处理
> - 写定性判断时，**"用最准确表达的语言写"** 优于强求统一

---

## 四、工作流：按需 Research Session 模式

### 4.1 触发条件（什么时候启动一次会话）

按需会话由以下触发条件启动：

| 触发类型 | 示例 | 优先级 |
|---------|------|--------|
| 财报 | Earnings release | ⭐⭐⭐ 必跑 |
| 重大公告 | 8-K filing, 重大产品发布, M&A | ⭐⭐⭐ 必跑 |
| 大幅波动 | 单日 ±5% / 周 ±10% | ⭐⭐ 强烈建议 |
| 主题级新闻 | 监管动作、行业政策、宏观事件 | ⭐⭐ 强烈建议 |
| 主动检视 | 每 N 天的定期检查 | ⭐ 可选 |
| 同行业相关事件 | 竞争对手、客户、供应商动态 | ⭐ 视情况 |

> 没有触发条件时不必勉强做会话。本框架的核心是"研究质量 > 流程频率"。

### 4.2 单次会话的标准流程

每次 Research Session 跑完整 7 步（按用户决策 B：每次跑完整流程）。

```
┌─────────────────────────────────────────────────────────────┐
│              Single Research Session 流程                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Step 1 → Step 2 → Step 3 → Step 4 → Step 5 → Step 6 → Step 7 │
│  素材    事件→叙事 催化剂  Session  价格快照 复盘     论点    │
│  收集    影响判断  日历    Brief    与现状   分析     更新    │
│  (人工)  (AI)     (AI)    (AI)    (人工)   (AI)     (AI)    │
│                                                             │
└─────────────────────────────────────────────────────────────┘

无论触发原因是什么，每次会话都执行全部 7 步。
不再区分"盘前盘后"——所有步骤在同一会话中按顺序完成。
```

### 4.3 各步骤详细设计

#### Step 1 — Materials Collection / 素材收集（人工）

**作用**：收集自上次 session 以来与该 ticker 相关的所有可能影响叙事的素材

**触发问题**：
- 自上次会话以来发生了什么？
- 是什么事件触发了本次会话？

**输入文件名规范**：
```
tickers/{TICKER}/sessions/{YYYY-MM-DD}-{trigger}/raw-input.md
```

`{trigger}` 用 kebab-case 描述触发原因，例：
- `2026-04-29-q3-earnings`
- `2026-05-15-routine-checkin`
- `2026-05-20-build-conference`

**输出文件格式**（参见 `templates/raw-input-template.md`）：

```markdown
<!-- File: tickers/MSFT/sessions/2026-04-29-q3-earnings/raw-input.md -->

# MSFT Session Input — 2026-04-29 (Trigger: Q3 FY26 Earnings)

## Session Meta
- Trigger: Q3 FY26 Earnings release
- Last session: 2026-03-15-routine-checkin (45 days ago)
- Time horizon focus: Medium-term (3-month)

---

## A. Company-Specific Events / 公司直接事件

### A1. Filings & Releases (SEC EDGAR)
- [8-K] 2026-04-29: Q3 FY26 results press release
  - Source: https://www.sec.gov/cgi-bin/browse-edgar?action=...
  - Key facts: Revenue $82.9B (+18% YoY), Net income $31.78B,
    EPS $4.27 (vs $4.05 est), Operating income $38.4B
- [10-Q] 2026-04-30: Quarterly filing
  - Source: ...
  - Key facts: ...

### A2. Earnings Call Transcript (key quotes only)
- CFO Amy Hood on Azure: "Azure growth at 40% in Q3, expecting 40% in Q4..."
- CEO Satya Nadella on capex: "We expect approximately $190B of total capex
  in FY26 to expand AI and data center capacity..."
- CFO on RPO: "Commercial RPO of $627B, +25% YoY..."

### A3. Press Releases / Product Announcements
- 2026-04-15: GitHub Copilot Enterprise hits 1M+ paid seats milestone
- ...

### A4. Insider / Institutional (Form 4, 13F)
- Form 4 latest 30 days: CFO sold 5,000 shares (10b5-1, routine)
- 13F (Q1 2026): Hedge fund net trim ~2%, mutual fund net add ~1%

---

## B. Theme & Industry Context / 主题与行业

### B1. Hyperscaler Capex Theme
- 2026-04-25 (Motley Fool): "$720 Billion Capex Trap" coverage
  - Argument: Industry capex ~100% of OCF in 2026
  - Identifies MSFT and GOOGL as "spending on growth" vs others on maintenance
- 2026-05-14 (Yahoo Finance): "Real Reason MSFT Just Went All-In on AI Infra"
  - Argument: Power capacity = revenue capacity, undersupply justifies capex

### B2. Peer Reads
- GOOGL Q1 2026 earnings (Apr 25): Cloud growth 30%, capex guide raised
- META Q1 2026: Reels/AI infra spend continuing to expand
- AMZN AWS Q1: 19% growth, slightly soft vs MSFT/GOOGL

### B3. Macro / Policy
- Fed: Last FOMC held rates; market pricing 50% chance of cut by Sep
- AI regulation: EU AI Act enforcement timeline; US executive order context

---

## C. Sentiment Signals / 情绪信号

### C1. Sell-Side
- Post-earnings analyst notes (paraphrased):
  - JPM (Buy, PT $510): "Azure reaccel + RPO durability outweigh capex shock"
  - MS (Overweight, PT $495): "Watching FCF trajectory closely"
  - Goldman: "Maintaining Buy, raising PT to $500"

### C2. Retail / Social
- Reddit r/stocks top thread: "Is MSFT capex actually too much?" (mixed sentiment)
- StockTwits sentiment: 70% bullish (down from 78% pre-earnings)
- FinTwit notable threads: [list 1-3 relevant analysts]

### C3. Options Flow / Positioning
- Unusual activity (last 5 days): Mostly call selling, modest put buying
- IV rank: 35 (declining post-earnings)
- 25-delta skew: Slightly elevated put skew (defensive positioning)

---

## D. Price & Technical Context / 价格与技术

- Pre-session close: $424.46 (-1.12%)
- Post-earnings range (since Apr 29): $415 - $440
- 50-DMA: $432; 200-DMA: $410
- Relative to QQQ (since earnings): -1.5% (slightly underperforming)

---

## E. Open Questions / 待跟踪问号

- [ ] OpenAI deal renegotiation rumors — any concrete reports?
- [ ] Q4 FY26 capex pace — early reads from analyst Day or industry?
- [ ] Build conference (May 19-22) — what to watch for?
```

**Key design notes**:
- 顶部"Session Meta"块明确触发原因和距上次的时间，便于 git diff 和回溯
- 五大块（A 公司、B 主题、C 情绪、D 技术、E 问号）一次性覆盖六层所需输入
- 素材可中可英；URL 标注便于核实

---

#### Step 2 — Event-to-Narrative Impact / 事件→叙事影响判断（AI）

**作用**：把 raw-input 中每条素材映射到六层框架，判定对当前叙事的影响

**输入**：`raw-input.md` + 当前 `thesis.md`

**关键 prompt 要求**：
1. 对每条素材判断：归属层、方向（强化/削弱/改写/中性）、强度（高/中/低）
2. 关注**素材组合**（单条弱、组合强）
3. 与近期累计事件的**一致性 vs 反向**
4. 对照 thesis 中的**失效条件清单**，逐项判断是否被触发

**输出文件**：

```markdown
<!-- File: tickers/MSFT/sessions/2026-04-29-q3-earnings/narrative-check.md -->

# MSFT Narrative Impact Analysis — 2026-04-29

## Per-Item Impact

### Item 1: Q3 Revenue $82.9B (+18% YoY) beats $81.29B est
- **Layer**: Event + Narrative
- **Direction**: ✅ Strengthens
- **Strength**: Medium (in-line beat, not a major surprise)
- **Reading**: Validates "AI cloud monetization" core narrative.
  Beat magnitude (~2%) consistent with last 4 quarters' pattern.
- **Action**: Add to Event Layer table in thesis.md

### Item 2: Azure +40% growth, guided 40% for Q4
- **Layer**: Event + Narrative
- **Direction**: ✅ Strengthens (significant)
- **Strength**: High
- **Reading**: This is the single most narrative-defining data point.
  Reverses prior "deceleration" bear thesis. 40% sustained = AI revenue
  $37B run rate is real, not optical.
- **Action**: Update Narrative Layer momentum from → to ↑;
  raise confidence consideration

### Item 3: $190B FY26 capex guide
- **Layer**: Event + Theme
- **Direction**: 🔄 Re-frames (mixed)
- **Strength**: High
- **Reading**: Capex magnitude beyond expectations triggers "capex trap"
  framing. Bulls see it as demand-capacity match. Bears see FCF risk.
  Net: introduces a new bear talking point that didn't exist 90 days ago.
- **Action**: Add to Bear Narrative section in thesis;
  add "capex trap" to Theme exhaustion signals

### Item 4: -1.1% post-print reaction despite beats
- **Layer**: Event + Sentiment
- **Direction**: ⚠️ Weakens (price action signal)
- **Strength**: Medium
- **Reading**: Beat-and-fade is meaningful when narrative is already
  priced in. Shows sentiment ahead of fundamentals; reduces near-term
  upside asymmetry.
- **Action**: Update Sentiment temperature (Hot → Warm);
  revisit Technical levels

### Item 5: Hyperscaler peer reads (GOOGL +cap, AMZN AWS soft)
- **Layer**: Theme
- **Direction**: 🔄 Mixed
- **Strength**: Medium
- **Reading**: GOOGL capex raise = same theme cycle still going.
  AMZN AWS soft = some demand variance across hyperscalers, MSFT
  appears to be relative winner.
- **Action**: Note in Theme Layer commentary

[... continue for all materials ...]

---

## Combination Effect / 组合影响

| Combination | Net Effect |
|------------|-----------|
| Beat + capex shock + price -1.1% | 🔄 Narrative under stress test |
| Azure 40% + RPO $627B | ✅ Demand visibility validated |
| Capex $190B + "capex trap" coverage | ⚠️ Bear thesis gains a coherent angle |

---

## Invalidation Check / 失效条件检查

Per current thesis.md Section 7:

- [ ] Two consecutive quarters of Azure growth deceleration
  → **NOT triggered** (Q3 reaccel from 33% → 40%)
- [ ] Hyperscaler peer cuts FY26 capex guidance materially
  → **NOT triggered** (GOOGL raised, AMZN held)
- [ ] Daily close below $400 not reclaimed in 10 days
  → **NOT triggered** (price $424)
- [ ] 3+ weakening events in 30 days without offsetting strengtheners
  → **NOT triggered** (current count 2W vs 1S, but Azure +40% is strong S)
- [ ] OpenAI partnership materially deteriorates
  → **No new info this session**
- [ ] Major regulatory action
  → **No new info this session**

**Conclusion**: Thesis intact. Stress-tested but not broken.

---

## Overall Conclusion / 综合结论

- **Today's net direction**: Mixed-positive on fundamentals, neutral-negative on
  near-term price action
- **Narrative strength change**: Medium-Strong → **Medium-Strong (held, with new
  bear angle to monitor)**
- **Action items for thesis update** (Step 7):
  1. Add 4 events to Event Layer
  2. Update bear narrative to include capex trap angle
  3. Update theme exhaustion signals
  4. Update sentiment temperature reading
  5. Add 2 new catalyst monitoring items (FY27 capex guide, OpenAI rumors)
```

---

#### Step 3 — Catalyst Calendar Review / 催化剂检视（AI）

**作用**：检视 thesis 中的催化剂日历，识别状态变更和新增项

**输入**：`thesis.md` 第 3 节 + `narrative-check.md`

**输出**（追加到 session brief，无独立文件，或可作为短小独立 catalyst-update.md）：

```markdown
## Catalyst Calendar Updates

### Status changes (events that occurred since last session)
- ✅ 2026-04-29 Q3 Earnings — TRIGGERED, results captured in Event Layer
  → Mark as "Past" in catalyst table

### New catalysts identified
- ➕ 2026-05-19 to 22 Microsoft Build Conference (Confirmed)
- ➕ TBD H2 2026: OpenAI partnership renegotiation news (Speculative)

### Upcoming (next 30 days)
| Date | Event | Significance | What to watch |
|------|-------|--------------|---------------|
| May 19-22 | Build Conference | Med ↑ | Copilot enterprise traction, AI agent products |
| ~Jul 29 | Q4 FY26 Earnings | Major | Azure Q4 actual vs 40% guide; FY27 capex direction |

### Watching for (no specific date)
- Hyperscaler peer earnings (GOOGL July, META July, AMZN July)
- Any Fed pivot signaling
```

---

#### Step 4 — Session Brief / 会话简报（AI）

**作用**：综合 Step 2/3 结果，输出可读、有观点、可操作的研究简报

> 注：因用户决策 A 是按需盘后单次研究，本步骤替代原"晨会简报"概念，叫做"Session Brief"

**输入**：`narrative-check.md` + Step 3 catalyst review + `thesis.md`

**输出**：

```markdown
<!-- File: tickers/MSFT/sessions/2026-04-29-q3-earnings/session-brief.md -->

# MSFT Session Brief — 2026-04-29
Trigger: Q3 FY26 Earnings | Reading time: 3 min

---

## TL;DR (3 lines)

1. Azure reaccel to 40% **strengthens core long thesis**;
   $37B AI run rate validates demand.
2. **New bear angle introduced**: $190B FY26 capex magnitude raises
   "capex trap" narrative; this is a real risk to monitor.
3. Price action (-1.1% on beats) signals sentiment was ahead of
   fundamentals; near-term upside asymmetry less attractive than
   60 days ago.

## What changed since last session
- Bull case: confirmed (+) — Azure reaccel
- Bear case: extended (~) — capex trap angle added
- Sentiment: cooled (-) — beat-and-fade signals positioning ahead
- Net thesis state: **Held, stress-tested**

## What to watch over next 30 days
- 🔴 May 19-22 Build Conference — AI product evolution signals
- 🔴 Hyperscaler peer earnings (GOOGL/META/AMZN) — theme reads
- 🟡 Price levels: $400 (downside trigger) / $440 (upside reclaim)
- 🟡 Form 4 insider activity in next 60 days
- 🟡 Any concrete OpenAI deal renegotiation news

## Open questions to research before next session
- Build conference: which products represent FY27 narrative pivot?
- Hyperscaler capex coordination: are peers all peaking simultaneously?
- 13F filings (45 days post-quarter, due ~mid-May) — institutional flow

## Recommended thesis updates (handled by Step 7)
See narrative-check.md "Action items for thesis update" section
```

> Session Brief 控制在一屏内，如果有判断要点 > 5 条，说明信息密度过高，需筛选。

---

#### Step 5 — Price & Status Snapshot / 价格快照（人工）

**作用**：快照本次会话的"事实地标"，便于回看时知道当时的价格与市场状态

> 因用户决策 G（不做交易复盘），本步骤不再包含个人操作记录

**输出**：

```markdown
<!-- File: tickers/MSFT/sessions/2026-04-29-q3-earnings/snapshot.md -->

# MSFT Snapshot at Session — 2026-04-29

## Price (at session time)
- Last: $424.46
- Day change: -1.12%
- Week / Month / YTD: -2.5% / +3.2% / +9.8%

## Volume
- Daily volume: 45M (vs 30-day avg 22M, +105% — earnings reaction)
- 30-day avg: 22M

## Indices context
- SPX day change: +0.3%
- QQQ day change: -0.5%
- IGV (software ETF) day change: -0.8%
- Relative to QQQ today: -0.6%

## Volatility / Options
- IV (30D): 22 (declining post-earnings)
- IV rank: 35
- 25-delta skew: Slight put skew

## Key valuation snapshots (informational only, not the analysis basis)
- Forward P/E: ~31x (vs 5Y avg 30x)
- EV/EBITDA: ~22x

## Fund flows (if available)
- 13F latest (Q1): Hedge net -2%, MF net +1%
- ETF flows last 5 days: Slightly positive into QQQ

---
*Note: Per framework decision G, this snapshot does not include personal
position or trade records. It is purely for state-of-the-world capture.*
```

---

#### Step 6 — Session Review / 会话复盘（AI）

**作用**：本会话的"自我审计"。AI 严格审视：本次素材→叙事判断是否站得住脚？是否过于乐观/悲观？是否漏了反向证据？

**特别要求**：因为没有"盘前 vs 盘后"的预期-现实对比，本步骤的复盘聚焦于：
1. 解释力检验：narrative-check 能否解释当前价格行为？
2. 反向论证：用"魔鬼代言人"视角找漏洞
3. 认知偏差检查：是否被叙事框架绑架，对反向证据视而不见

**Prompt 关键要求**：

```markdown
你是 {ticker} 的复盘审计员。

请对本次会话的产出（narrative-check.md, session-brief.md）做严格 audit：

A. 解释力检验
- 当前价格行为（snapshot.md）能否被本次叙事判断完全解释？
- 如果不能，差距在哪里？是否暗示遗漏的因素？

B. 反向论证
- 用魔鬼代言人视角：本次"强化"判断的反方证据是什么？被忽略了吗？
- 本次"削弱"判断的反方证据是什么？被忽略了吗？

C. 认知偏差检查
- 是否存在"为已有论点辩护"的倾向？
- 是否对显著的反向信号做了"合理化"处理？
- 是否过度依赖某一个数据点（anchoring）？

D. 信息缺口
- 本次决策依据是否充分？哪些应该但缺失的输入？
- 下次 session 之前，哪些信息必须主动获取？

E. 经验记录
- 这次研究中，什么思维方式有效？什么应该避免？
- 用具体语言（非空泛）：例如"对 capex 数字的解读偏 binary，
  应该用 trajectory 视角（vs 同期增速对比）"
```

**输出**：

```markdown
<!-- File: tickers/MSFT/sessions/2026-04-29-q3-earnings/session-review.md -->

# MSFT Session Review — 2026-04-29

## A. Explanatory Power Check

Current price -1.1% post-print is **partially explained** by our analysis:
- ✅ Capex shock magnitude > beat surprise → fade explained
- ⚠️ But: relative to QQQ -0.6% suggests stock-specific selling, not just sector
- **Gap**: Narrative-check did not specifically model "beat magnitude vs
  capex magnitude" tension. This nuance was implicit but not explicit.

## B. Devil's Advocate

### Reversing "Strengthening" judgments
- Azure +40% reaccel: Could this be **pulled-forward demand** rather than
  durable growth? Need to watch Q4 (40% guide) AND Q1 FY27 (no guide yet).
- RPO $627B: **Composition** matters. Multi-year contracts vs short-term?
  Did not investigate.

### Reversing "Weakening" judgments
- Capex $190B: Bears assume linear FCF drag, but **deferred recognition**
  of compute capacity may extend the runway. We treated capex too
  one-dimensionally as "drag".

## C. Cognitive Bias Check

- **Anchoring detected**: We anchored on prior thesis ("Azure reaccel is
  central"). When new bear angle appeared, we framed it as "monitor" rather
  than potentially as "structural".
- **Availability bias**: Recent "capex trap" media coverage may have
  over-weighted one frame. Need cross-source validation.

## D. Information Gaps

- Did NOT examine: Form 4 insider activity in detail (only summarized)
- Did NOT examine: Specific 13F holders' rationales
- Did NOT examine: GOOGL Q1 cloud margin trajectory (only growth rate)
- **Must get before next session**: Build conference takeaways;
  hyperscaler peer earnings reads.

## E. Experience Notes

- ✅ **Worked well**: Separating "beat magnitude" from "capex magnitude"
  surprised both sides; the analysis recognized this tension.
- ❌ **Should improve**: Initial reading treated capex shock as primarily
  about FCF; in retrospect, it's also about **growth durability signal**
  (i.e., management seeing demand 7-8 quarters out). This positive framing
  was under-weighted.
- 📝 **Lesson for future**: For mega-cap AI infra names, capex announcements
  are simultaneously bear and bull signals; explicitly separate the two
  framings before judging direction.

## F. Confidence Calibration

- Pre-session confidence in long thesis: ~Medium-High (~70%)
- Post-session: ~Medium (~60%)
- Reason for downward revision: Bear angle gained coherent framing;
  near-term sentiment cooled; price action validates partial concerns.
- This is **healthy revision**, not capitulation.
```

---

#### Step 7 — Thesis Update / 论点更新（AI + 人工 review）

**作用**：把本次会话的判断"沉淀"到 thesis.md

**输入**：`narrative-check.md` + `session-review.md` + 当前 `thesis.md`

**用户决策 H 影响**：允许人工编辑，AI 输出建议变更，用户决定接受/调整

**Prompt 要求**：

```markdown
基于本次会话产出（narrative-check.md, session-review.md），
按以下规则更新 thesis.md：

1. 必更新：
   - 第 4 节 Event Layer：追加本次新事件
   - 第 8 节 Update Log：写入本次变更摘要

2. 视情况更新：
   - 第 1 节 Narrative Layer：仅当 strength/momentum 有明确证据变化
   - 第 2 节 Theme Layer：theme 强度或新增/移除主题
   - 第 3 节 Catalyst Layer：状态变更（已发生→已过）+ 新催化剂
   - 第 5 节 Sentiment Layer：仅当本次会话明确评估了情绪
   - 第 6 节 Technical Layer：仅当价位/形态有显著变化
   - 第 7 节 Invalidation Conditions：仅当出现新的失效维度

3. 更新原则：
   - 增量优于重写；每次小步推进
   - 删除已不相关的内容（保持 thesis 不臃肿）
   - 保留更新日志（追溯能力）
   - 控制总长度在 1500 字以内
   - 任何信心度变化必须有具体依据（来自 session-review.md）

输出方式：
- 输出**完整的更新后 thesis.md**
- 同时输出 **change summary**（diff 摘要）便于用户 review
```

**输出**：
- 直接覆写 `tickers/{TICKER}/thesis.md`
- `tickers/{TICKER}/sessions/{date}-{trigger}/thesis-diff.md`（变更摘要）

人工 review 步骤：
- 用户在 git 中检视 `git diff tickers/MSFT/thesis.md`
- 不满意的地方手动调整后 `git add . && git commit`

---

## 五、文件结构与命名规范

```
Researcher/
├── README.md                       # 项目说明
├── FRAMEWORK.md                    # 本文档
├── DEVELOPMENT-PLAN.md             # 开发计划
├── decisions.md                    # 用户决策档案（可选）
│
├── prompts/                        # 跨 ticker 共享的 AI prompts
│   ├── 02-narrative-check.md
│   ├── 03-catalyst-review.md
│   ├── 04-session-brief.md
│   ├── 06-session-review.md
│   └── 07-thesis-update.md
│
├── templates/                      # 跨 ticker 共享的模板
│   ├── thesis-template.md
│   ├── raw-input-template.md
│   └── snapshot-template.md
│
├── tickers/                        # 标的数据（独立目录）
│   ├── MSFT/
│   │   ├── thesis.md               # 中央论点（六层）
│   │   ├── README.md               # ticker 特定说明 / 关注变量
│   │   └── sessions/               # 会话归档
│   │       ├── 2026-04-29-q3-earnings/
│   │       │   ├── raw-input.md          # Step 1
│   │       │   ├── narrative-check.md    # Step 2
│   │       │   ├── catalyst-update.md    # Step 3 (可选独立)
│   │       │   ├── session-brief.md      # Step 4
│   │       │   ├── snapshot.md           # Step 5
│   │       │   ├── session-review.md     # Step 6
│   │       │   └── thesis-diff.md        # Step 7 (可选)
│   │       ├── 2026-05-15-routine-checkin/
│   │       └── 2026-05-20-build-conference/
│   │
│   └── CRCL/
│       ├── thesis.md
│       ├── README.md
│       └── sessions/
│
├── archive/                        # 老旧 session 归档（>90 天）
│   └── tickers/
│       └── MSFT/sessions/...
│
└── scripts/                        # 可选辅助脚本（独立于框架）
    ├── new-session.py              # scaffold 新 session 目录
    └── data-fetch.py               # 自动拉行情/SEC filings 等
```

### 命名规范

- **Session 目录命名**：`{YYYY-MM-DD}-{trigger-slug}/`
  - `trigger-slug` 用 kebab-case 描述触发原因
  - 例：`2026-04-29-q3-earnings`、`2026-05-15-routine-checkin`、`2026-05-20-build-conference`

- **文件名**：固定使用上述列出的英文文件名（跨 ticker 一致）

- **git commit message 规范**：
  ```
  session(MSFT/2026-04-29-q3-earnings): initial run, thesis update
  thesis(MSFT): narrative momentum → after Build conference
  prompt(02-narrative-check): add devil's advocate explicit step
  ```

---

## 六、数据采集与输入格式设计（重点）

按用户决策 E：本框架重点是设计**输入格式 schema**，让人工或脚本都能按相同格式产出。

### 6.1 raw-input.md 的 schema 设计原则

1. **结构化但非僵化**：用 markdown 标题分段，但允许自由文本内容
2. **来源可追溯**：每条素材标注来源（URL/媒体/时间）
3. **语言无关**：内容字段不强制语言；标签字段中英双语
4. **粒度可变**：紧急事件可以只填关键段，定期检视填全
5. **AI 易解析**：固定的 markdown 结构便于 prompt 中引用

### 6.2 五大段落（A-E）固定结构

| 段落 | 内容 | 来源（美股） |
|------|------|------------|
| A. Company-Specific | 公司公告、财报、电话会、内部人 | SEC EDGAR (8-K/10-Q/10-K/Form 4)、公司 IR、Seeking Alpha 转录 |
| B. Theme & Industry | 主题动态、行业事件、宏观 | 行业媒体、券商研报、FRED、Treasury.gov |
| C. Sentiment Signals | 情绪、分析师、社交、机构 | 分析师评级、Reddit、StockTwits、FinTwit、whalewisdom (13F) |
| D. Price & Technical | 价格、量、技术 | Yahoo Finance、TradingView |
| E. Open Questions | 待跟踪、问号 | 用户主观 |

### 6.3 美股关键数据源（免费/低成本）

| 类型 | 来源 | 频率 | 备注 |
|------|------|------|------|
| Filings | SEC EDGAR (sec.gov) | 实时 | 主要源 |
| 价格/量 | Yahoo Finance, TradingView | 实时 | 免费 |
| 财报转录 | Seeking Alpha (free tier) | 季度 | 部分免费 |
| 内部人交易 | openinsider.com | 实时 | 完全免费，整合 Form 4 |
| 机构持仓 | whalewisdom.com (free tier) | 季度（45 天滞后）| 13F 解读 |
| 期权异动 | unusualwhales.com, barchart.com | 实时 | 部分免费 |
| 散户情绪 | r/stocks, r/wallstreetbets, StockTwits | 实时 | 嘈杂但有信号 |
| 分析师评级 | Yahoo Finance, Tipranks free | 实时 | 共识聚合 |
| 财报/事件日历 | Yahoo Finance Calendar, Earnings Whispers | 实时 | 免费 |
| 宏观数据 | FRED (fred.stlouisfed.org), BLS, Treasury | 滞后 | 官方 |
| 行业研究 | Motley Fool, Seeking Alpha | 实时 | 偏散户视角 |
| 财经媒体 | Bloomberg, Reuters, CNBC, WSJ | 实时 | 部分付费 |

### 6.4 中文素材的处理

由于用户决策 C（混合语言），可能出现中文素材：
- 中文财经媒体（财联社、雪球、东方财富对美股的报道）
- 中文研报（中资券商海外科技研究）
- 部分 KOL 中文评论

**处理原则**：
- 中文素材**直接保留中文**录入 raw-input.md，不必翻译
- AI 在 narrative-check 时会自动跨语言理解
- 如果是关键引用（如 CEO 原话），保留原文（不论中英）+ 中文摘要

### 6.5 示例：CRCL（混合语言场景）

```markdown
## C. Sentiment Signals

### C2. Retail / Social
- Reddit r/CryptoCurrency (English): "USDC vs USDT market share trend"
  thread, ~500 comments, mostly bullish on USDC dominance
- 雪球（中文）：用户 @xxx 关于 CRCL 的长文，关注稳定币立法 GENIUS Act
  对 Circle 的护城河影响，主要观点：监管认证 = 先发优势
- StockTwits: 60% bullish, declining from 75% pre-earnings
```

混合语言素材在 markdown 文件中并存，AI 处理时不需特别声明。

---

## 七、在通用 Agentic IDE 中的实现

按用户决策 D：不绑定特定 IDE，所有步骤通过"打开文件 + 对话"完成。

### 7.1 通用工作流（任何 Agentic IDE 适用）

每一步的执行模式：

```
1. 打开 prompt 文件 (prompts/02-narrative-check.md)
2. 复制 prompt 内容到 AI 对话
3. 让 AI 读取相关输入文件（raw-input.md, thesis.md）
4. AI 输出结果
5. 复制 AI 输出 → 保存到目标位置（sessions/.../narrative-check.md）
6. git commit
```

不依赖任何 IDE 的特殊功能（slash commands、tasks、自定义 agents）。

### 7.2 Prompt 文件的设计要求

每个 prompts/*.md 文件应该是**自包含的指令**，包含：
- Role 定义
- 任务说明
- 输入文件指引（"读取 thesis.md 和 raw-input.md"）
- 输出格式规范
- 质量标准（包括反向检验、避免空泛等）

这样可以直接复制粘贴到任意 AI 对话中使用，与具体 IDE 解耦。

### 7.3 工作流执行的可能模式

| 模式 | 操作方式 | 适合场景 |
|-----|---------|---------|
| Sequential（串行） | 一次会话连续跑 7 步 | 集中时间段做完整研究 |
| Parallel（并行） | Step 2/3 并行（独立） | 时间紧时省时 |
| Spread（分散） | 7 步分多天完成 | 重大事件、需深度思考 |

---

## 八、与 git 的协同

按用户决策 F：git 跟踪。

### 8.1 推荐 git 配置

```bash
cd Researcher/
git init
```

### 8.2 .gitignore 建议

```gitignore
# 本地草稿
*.draft.md
**/scratch/
.DS_Store

# 可选：大文件 / 二进制
**/screenshots/
**/charts/
*.xlsx
```

### 8.3 commit 节奏

每次 session 至少 2 次 commit：
1. **Mid-session**：所有 AI 产出（narrative-check, session-brief, session-review）
   ```
   session(MSFT/2026-04-29-q3-earnings): AI outputs
   ```
2. **Post-session**：thesis.md 更新
   ```
   thesis(MSFT): post Q3 earnings — capex trap added to bear narrative
   ```

如果有人工编辑 thesis（决策 H）：
3. **Manual edit**：
   ```
   thesis(MSFT): manual edit — refine bull narrative wording
   ```

### 8.4 branch 策略（可选）

简单使用 main 即可。如需做"假设性思考"（如"如果 capex trap 真的发生会怎样"），可临时分支：
```bash
git checkout -b thesis-experiment-capex-bear
# 修改 thesis 走极端 bear 论点
git checkout main  # 不合并，仅作思考记录
```

---

## 九、MVP 启动方案

按"先 MSFT 单只标的 + 完整流程"启动。

### 9.1 Day 1 — 脚手架

- [ ] 创建目录结构（参见第五节）
- [ ] 写入 prompts/ 5 个核心 prompt（02/03/04/06/07）
- [ ] 写入 templates/ 3 个模板（thesis-template, raw-input-template, snapshot-template）
- [ ] `cd Researcher && git init && git add . && git commit -m "init"`

### 9.2 Day 2 — MSFT thesis 初版

- [ ] 用本文档第三节的 MSFT 示例作为起点，填写 `tickers/MSFT/thesis.md`
- [ ] 这是"论点 v0"，未必完美，是后续会话演化的起点

### 9.3 Day 3-N — 第一次正式会话

等待触发条件（财报/重大公告/大幅波动），或直接启动一次 routine-checkin：

- [ ] 创建 `sessions/{date}-{trigger}/` 目录
- [ ] 准备 raw-input.md（人工，30-45 分钟）
- [ ] 跑 Step 2-7（AI，每步 5-15 分钟）
- [ ] git commit
- [ ] 复盘：哪些 prompt 输出有用？哪里需要调整？

### 9.4 Week 2+ — 加 CRCL

当 MSFT 流程稳定后，复制目录结构到 `tickers/CRCL/`，写 CRCL thesis 初版。

---

## 十、关键设计原则

### 10.1 thesis.md 是中心，但不被锁定

- 所有分析最终汇集到 thesis.md
- AI 通过 Step 7 提交建议变更
- 但用户可以**任何时候手动编辑** thesis.md（决策 H）
- git diff 始终可见变更来源

### 10.2 叙事而非数字

- 财务数据只作为叙事的"证据"出现
- 不做 DCF、不做敏感性分析、不做相对估值矩阵
- 但仍记录关键 KPI 趋势（如 Azure growth rate）作为叙事支撑

### 10.3 失效条件优于目标价

- 不强求设定明确的目标价（容易锚定）
- 强求明确的失效条件（强迫思考"什么情况下我错了"）
- 失效条件触发时立即响应，不等"再观察一下"

### 10.4 复盘的诚实度大于工作量

- Step 6 复盘的核心是"严格 audit"
- AI prompt 必须强制要求"找漏洞、不为自己已有判断辩护"
- 经验记录必须具体（"对 X 信号的解读偏 Y"），不能空泛

### 10.5 拒绝信息过载

- thesis.md 控制在 1500 字以内
- session-brief.md 控制在 500 字以内
- 累计的事件记录定期归档（90 天以上的迁到 archive/）

### 10.6 框架不绑定工具

- 所有 prompts 与模板都是纯 markdown
- 任何 IDE + 任何 AI 模型都可以使用
- 自动化（如 scripts/）独立于框架本身，可有可无

### 10.7 git 是研究演化的真相

- 想知道"3 个月前我对 MSFT 的看法"？看 git log
- 想知道"capex trap 这个 bear 角度是什么时候加进来的"？git blame
- 想做框架本身的迭代？git log prompts/

---

## 十一、当前选择的妥协与边界

诚实声明本框架不擅长什么：

1. **不擅长高频反应**：按需触发模式下，可能错过盘中急转的窗口。
2. **不擅长精确估值**：弱化财务建模，无法回答"MSFT 值 $XXX"
3. **不擅长跨标的相对价值**：单 ticker 视角，不做 pair trade / sector relative
4. **依赖人工素材质量**：raw-input 摘录质量直接决定输出质量。垃圾进 = 垃圾出
5. **AI 模型能力上限**：复盘的"诚实度"取决于模型本身的反思能力

如果未来这些边界变成痛点，可以考虑扩展（例如增加 sector overview 模块），但不要过早建构。

---

*Framework version: v1*  
*Last updated: 2026-05-17*  
*Project: claude-finance / Researcher*  
*Reference (original source): anthropic/financial-services (GitHub) — equity-research vertical plugin*
