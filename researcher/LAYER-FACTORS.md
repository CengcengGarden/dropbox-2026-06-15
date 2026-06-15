# Layer Factors — 各层分析因子定义

> 本文档定义每个分析层需要回答的核心问题、要追踪的具体 factors、可执行的判定标准，
> 作为后续 prompt 设计与 thesis 模板的基础。

---

## 0. 适用范围与约定

### 0.1 范围
本文档覆盖 **6 个 layer**（按分析流向排列）：

```
Macro → Theme → Narrative → Event (post) → Catalyst (forward) → Calendar
```

**Sentiment 与 Technical 暂缓**：这两层强依赖具体数据源能力（如 short interest API、
options flow data、技术指标计算工具），需要先做 data source 可行性分析后再展开。
当前框架可以在没有这两层的情况下运行，留扩展空间即可。

### 0.2 评级系统统一约定

**所有定性程度评级一律采用 3 级**（已废弃 5 级）：
- `High / Medium / Low`（强度类）
- `Strong / Medium / Weak`（叙事类）
- `Up / Sideways / Down`（趋势/动量类）
- `Major (⭐⭐⭐) / Medium (⭐⭐) / Minor (⭐)`（重要性类）

**所有评级必须配套 evidence 字段**：
```markdown
- Strength: Strong
- Evidence: ① sell-side >75% 共识; ② 管理层近 90 天明确表态; ③ Q3 财报验证关键数据
```

不允许出现"裸评级"（无依据的 Strong/Medium/Weak）。AI 在 prompt 输出时
被强制要求填 evidence；人工编辑时同此要求。

### 0.3 与 thesis.md 的关系

每个 layer 在 `tickers/{TICKER}/thesis.md` 中对应一个固定 section。本文档定义
section 内的字段结构与判定标准。`thesis-template.md` 将以此为基础生成。

### 0.4 数据源默认前提

本文档所有 factor 假设可获取以下基础数据源：

| 类型 | 来源 |
|------|------|
| Filings | SEC EDGAR |
| 价格/量 | Yahoo Finance, TradingView |
| 财报转录 | Seeking Alpha (free tier), 公司 IR |
| 宏观 | FRED (fred.stlouisfed.org), Treasury, BLS |
| 经济日历 | Yahoo Finance Calendar, Investing.com |
| 行业研究 | Motley Fool, Seeking Alpha |
| 财经媒体 | CNBC, Bloomberg headlines, WSJ |
| 中文素材 | 雪球、财联社、东方财富、慧博研报 |

涉及更专业数据源（13F 持仓、options flow、insider transactions）的 layer
（即 Sentiment）暂缓。

---

## 1. Layer: Macro 宏观

### 1.1 核心问题

1. 当前宏观环境是什么 regime？（rate cycle / risk regime / liquidity）
2. 该 ticker 对哪些宏观变量敏感？（rates、USD、风险偏好）
3. 近期宏观变化对该 ticker 的方向性影响是什么？

### 1.2 关键 factors

| Factor | 描述 | 数据源 | 更新频率 |
|--------|------|--------|---------|
| **Rate regime** | Fed funds rate 当前水平 + 未来 6/12M 市场预期路径 + 10Y yield 水平与趋势 | FRED (FEDFUNDS, DGS10), CME FedWatch | 每次 session |
| **USD regime** | DXY 当前水平 + 30D 趋势 + 关键阈值（如 100/105/110） | TradingView (DXY) | 每次 session |
| **Inflation regime** | 最新 CPI YoY、Core CPI、PCE、5Y breakevens | FRED (CPIAUCSL, PCEPI, T5YIE) | 月度 + session 时拉最新 |
| **Liquidity regime** | HY OAS、IG OAS、VIX 水平、Fed BS 趋势（QT 进度） | FRED (BAMLH0A0HYM2, VIXCLS, WALCL) | 每次 session |
| **Risk regime** | SPX 30D 趋势、VIX 水平、Risk-on/off 信号 | TradingView (SPX, VIX) | 每次 session |
| **Ticker macro sensitivity** | 该 ticker 与 SPX/yields/USD 的近期 beta/correlation；是否有特定方向敞口 | 历史价格相关性分析 / 公司披露的海外营收占比 | 季度更新即可 |

### 1.3 判定标准

#### Rate regime（机械分类）
- **Hawkish**: 市场在 6M 内定价加息 OR 10Y yield 30D 上行 >30bp
- **Neutral**: 6M 路径平稳，10Y 区间波动
- **Dovish**: 市场在 6M 内定价 ≥1 次降息 OR 10Y yield 30D 下行 >30bp

#### Risk regime（机械分类）
- **Risk-on**: SPX 在 50DMA 之上 + VIX <16 + HY OAS 收窄
- **Mixed/Transition**: 信号不一致
- **Risk-off**: SPX 在 50DMA 之下 + VIX >22 + HY OAS 走阔

#### Ticker macro sensitivity（评级）
- **High sensitivity**: 该变量 30D 变化 |X| 时，该 ticker 近期价格 |Y/X| > 1.5
- **Medium**: 0.5 < |Y/X| < 1.5
- **Low**: |Y/X| < 0.5 OR 无明显相关

### 1.4 不分析

- ❌ 自己做宏观经济学预测（"我认为 Fed 接下来会..."）
- ❌ 长期通胀理论辩论
- ❌ 全球地缘政治推演

只读已有数据点和市场已定价的预期。

### 1.5 Macro 层在 thesis.md 中的体现

```markdown
## 1. Macro Layer / 宏观层

Last updated: {date}

### Current regimes
- **Rate regime**: Dovish (Evidence: market pricing 1 cut by Sep; 10Y down 25bp last 30D)
- **USD regime**: DXY weak, sub-100 (Evidence: 30D trend ↓, weakening)
- **Inflation regime**: Cooling (Evidence: latest Core CPI 2.8%, declining 3 of last 4 months)
- **Risk regime**: Risk-on (Evidence: SPX +5% MTD, VIX 14, HY OAS at 320bp tight)

### This ticker's macro sensitivity
- **Rates**: Low-Medium (mega-cap, modest negative duration)
- **USD**: Medium (Evidence: ~50% international revenue exposure; weak USD = tailwind)
- **Risk**: Medium-low (Evidence: defensive mega-cap, 30D beta to SPX ~0.95)

### Macro implications for thesis
{1-3 句话: 当前宏观环境对 thesis 是 tailwind / headwind / neutral，理由}
```

---

## 2. Layer: Theme 主题

### 2.1 核心问题

1. 这只 ticker 挂靠哪些主题？
2. 该 ticker 是这些主题的多纯标的？
3. 主题处于哪个生命周期阶段？
4. 什么会延续主题？什么会杀死主题？

### 2.2 关键 factors

| Factor | 描述 | 数据源 |
|--------|------|--------|
| **Theme list** | 1-3 个主题名称 + 简短描述 | 主观识别（基于行业研究/sell-side 报告） |
| **Purity** | 该 ticker 表达此主题的纯度（业务占比） | 公司披露（10-K segment data） |
| **Phase** | 主题生命周期阶段 | 综合判定（见 2.3） |
| **Theme drivers** | 推动主题的具体因素 | 行业新闻、政策、公司表态 |
| **Theme risks** | 杀死主题的具体因素 | 行业反向信号、监管、技术替代 |
| **Adjacent themes** | 相邻主题（强化或冲突） | 行业理解 |

### 2.3 判定标准

#### Purity（评级）
- **High**: 该主题占公司 >50% 营收/利润 OR 该公司是该主题最纯的上市标的
- **Medium**: 占 20-50% 业务
- **Low**: 间接受益（<20% 业务）

#### Phase（机械化指标）

每个 phase 至少有 2 个客观信号支持：

| Phase | 信号 1 | 信号 2 | 信号 3（可选） |
|-------|--------|--------|---------------|
| **Emerging** | 主流财经媒体报道频次低 | 主题相关股票估值未明显拔高 | sell-side 覆盖广度低 |
| **Growing** | 资金加速流入主题 ETF（如 30D 净流入 >2 std） | sell-side 覆盖广度上升 | 估值倍数扩张中 |
| **Mature** | 主题估值溢价稳定 ≥6 个月 | 主流共识形成 | 业绩印证已普遍 |
| **Late** | 估值倍数停止扩张 | 出现"过度拥挤"讨论 | 增量买盘减弱 |
| **Declining** | 资金流出主题 ETF | 主题代表股 underperform 大盘 ≥3 个月 | sell-side 评级下调潮 |

> Phase 判定难免有主观成分，但要求至少给出 2 条客观证据。

### 2.4 不分析

- ❌ 长篇大论行业分析（这是 sell-side 写报告的事，不是个人投资者）
- ❌ 详细的 TAM 计算
- ❌ 跨主题 deep correlation 矩阵

只识别"挂哪些主题、纯度、阶段"。

### 2.5 Theme 层在 thesis.md 中的体现

```markdown
## 2. Theme Layer / 主题层

Last updated: {date}

| Theme | Description | Purity | Phase | Phase evidence |
|-------|-------------|--------|-------|---------------|
| Enterprise AI infrastructure | Cloud + AI compute monetization | High | Growing | ① $720B industry capex; ② Azure/GCP both reaccel; ③ sell-side coverage broadening |
| Hyperscaler capex cycle | Datacenter buildout cycle | High | Mature/Late | ① Capex/OCF approaching 100%; ② "Capex trap" debate emerging |
| Software / SaaS rerating | Multiple expansion theme | Medium | Mature | ① Mature theme since 2023; ② Average IGV multiples stable |

### Theme drivers (what keeps them alive)
- Enterprise AI ROI evidence (specific use cases scaling)
- GPU/compute supply tightness
- Multi-year RPO stickiness

### Theme risks (what could kill them)
- Multiple hyperscalers cut capex guidance same quarter
- Enterprise AI ROI study shows weaker-than-hyped adoption
- GPU oversupply emerges (Nvidia signaling)

### Adjacent themes
- Reinforcing: Power/utilities (data center power demand), Semis (Nvidia, ASML)
- Conflicting: Cybersecurity (different capex priority allocation)
```

---

## 3. Layer: Narrative 叙事

### 3.1 核心问题

1. 市场为什么觉得这只股票应该涨/跌？故事是什么？
2. 这个故事谁在讲？讲了多久？
3. 故事中包含哪些可验证的具体声明？
4. 故事强度如何？动量是什么方向？

### 3.2 关键 factors

| Factor | 描述 | 数据源 |
|--------|------|--------|
| **Bull narrative** | 一段话讲清楚多头逻辑（含 quantifiable claims） | sell-side 报告头条、CEO 公开发言 |
| **Bear narrative** | 一段话讲清楚空头逻辑 | 短头观点、风险文章、bear cases |
| **Origin** | 谁在讲此叙事？ | （CEO / sell-side 共识 / 龙头分析师 / KOL / 散户 meme） |
| **Age** | 此叙事形成多久了？ | 时间标记 |
| **Embedded claims** | 故事中包含的具体可验证声明 | 从 narrative 文本中提取 |
| **Strength** | 叙事强度（3 级） | 见 3.3 |
| **Momentum** | 叙事方向（3 级） | 见 3.3，机械计算 |
| **Personal direction** | 个人判断方向 | Long / Short / Neutral |
| **Personal confidence** | 个人置信度（3 级） | 见 3.3 |

### 3.3 判定标准

#### Strength（强度，3 级）

每级满足条件越多越坚实。要求至少 2 条对应证据：

- **Strong**: ① sell-side ≥75% 覆盖采用此叙事 ② 管理层近 90 天明确强化 ③ 近 30 天有强化事件 ≥2 条 ④ 主流财经媒体多频报道
- **Medium**: 满足 1-2 条上述
- **Weak**: 满足 0 条 / 受到主流挑战 / 没有清晰主流叙事

#### Momentum（动量，机械计算）

基于 Event 层近 30 天数据：

- **Up (↑)**: 强化事件数 - 削弱事件数 ≥ +2
- **Sideways (→)**: 差值在 ±2 之间
- **Down (↓)**: 强化-削弱差值 ≤ -2

> 注意：单个 high-strength 强化/削弱事件等价于 2 个 medium。

#### Personal Confidence（个人置信度，3 级）

要求多维度交叉对齐：

- **High**: 至少 3 个独立维度（如：财务数据 + 管理层指引 + 行业 read）同方向支持，且无重大反向证据
- **Medium**: 2 个维度对齐，或 3 个维度但有反向噪音
- **Low**: 维度间有冲突，或情况快速演变中

> Confidence 不是"多看好"，而是"判断有多稳"。可以"看多但 confidence 低"
> （即"我看多，但承认证据不充分"）。

### 3.4 不分析

- ❌ 自己虚构没有市场基础的"独家叙事"
- ❌ 把临时新闻当作 narrative（区分 narrative vs event）
- ❌ 多过 3 个并列的 narrative（如果有 3+ 个，说明没有真正的主流叙事）

### 3.5 Narrative 层在 thesis.md 中的体现

```markdown
## 3. Narrative Layer / 叙事层

Last updated: {date}

### Bull Narrative
> Microsoft is the prime beneficiary of the enterprise AI infrastructure cycle.
> Azure is reaccelerating to 40% growth, AI revenue is at $37B run rate, and
> $627B in commercial RPO provides multi-year visibility. The $190B FY26 capex
> commitment is justified by undersupply of AI compute capacity.

**Origin**: Sell-side consensus + Satya Nadella's Q1 FY26 emphasis on AI run rate
**Age**: Dominant since ~Jan 2024 (~2.5 years)
**Embedded testable claims**:
- (C1) Azure growth sustains ≥35% in next 4 quarters
- (C2) AI revenue run rate continues to expand
- (C3) RPO converts to revenue at expected pace
- (C4) Capex efficiency justifies scale

### Bear Narrative
> The $720B industry-wide hyperscaler capex is approaching 100% of OCF in 2026.
> If AI demand fails to scale at assumed pace, MSFT faces depreciation drag,
> idle capacity, and FCF compression. Azure's 40% growth has consumed peak guidance.

**Origin**: Motley Fool / industry coverage emerging since Apr 2026
**Age**: ~2 months (relatively new)
**Embedded testable claims**:
- (CB1) Capex/OCF approaches 100% causes FCF strain
- (CB2) Enterprise AI ROI is weaker than priced in
- (CB3) Capacity buildout outpaces demand absorption

### Strength
- Bull strength: **Strong**
- Evidence: ① sell-side ~85% Buy rating ② Nadella + Hood reinforced Q3 ③ 2 strengthening events last 30D ④ broad media coverage
- Bear strength: **Medium**
- Evidence: ① Coherent framing now exists ② Limited mainstream sell-side adoption ③ Some empirical support (capex/OCF math)

### Momentum
- Direction: **Sideways (→)**
- Calculation: Last 30 days, 2 strengthening events vs 2 weakening events. No clear direction.

### Personal View
- **Direction**: Long
- **Confidence**: Medium
- **Confidence evidence**: ① Strong financial data (Azure +40%, RPO $627B); ② Aligned management messaging; ③ But: capex magnitude is genuine new risk vector. 2 of 3 dimensions support thesis but bear angle gained credibility.
```

---

## 4. Layer: Event 事件 (Post)

### 4.1 核心问题

1. 自上次 session 以来发生了什么？
2. 市场如何反应？
3. 这些事件对 narrative 的具体影响是什么？
4. 累积的事件序列形成什么 pattern？

### 4.2 关键 factors

#### Per-event factors（单个事件层面）

| Factor | 描述 | 强制 |
|--------|------|------|
| **Date** | YYYY-MM-DD | ✅ |
| **Event type** | earnings / 8-K / product / regulatory / management / peer-event / macro-event / industry-event | ✅ |
| **Source** | URL（SEC EDGAR / 公司 IR / 媒体链接） | ✅ |
| **Key facts** | 量化事实优先 | ✅ |
| **Market reaction** | 当日 % 变化 + 相对 sector 表现 + 量价异常 | ✅ |
| **Narrative impact** | ✅ Strengthen / ⚠️ Weaken / 🔄 Reframe / ⚪ Neutral | ✅ |
| **Strength** | High / Medium / Low | ✅ |
| **Targets which claim** | 影响哪条 narrative 的 embedded claim（如 C1, CB2） | 可选 |

#### Aggregate factors（聚合层面）

| Factor | 描述 |
|--------|------|
| **Event balance (30D)** | 强化数 vs 削弱数 |
| **Event balance (60D)** | 强化数 vs 削弱数 |
| **Event balance (90D)** | 强化数 vs 削弱数 |
| **Pattern detection** | 同类事件聚集？（如多次内部人卖出、多次产品延期） |
| **Velocity** | 事件密度变化（accelerating vs decelerating） |

### 4.3 判定标准

#### Narrative Impact（与 narrative 的因果关系）

- **✅ Strengthen**: 验证 thesis 中具体的 bull claim
  - 例：MSFT Azure +40% 直接验证 C1（"Azure 增速 ≥35%"）
- **⚠️ Weaken**: 反驳一条 bull claim 或 验证一条 bear claim
  - 例：财报后 -1.1% 弱化"narrative 反应充分"的隐含假设
- **🔄 Reframe**: 引入 thesis 中未涵盖的新维度
  - 例：$190B capex 引入"capex trap" 视角，bear narrative 多了一条
- **⚪ Neutral**: 无具体 narrative 含义（噪音）

#### Strength of Impact（影响强度）

- **High**: 该事件单独就能改变 narrative 方向（如 CEO 离职）
- **Medium**: 是某趋势的一环，多个事件之一
- **Low**: 边缘贡献，但仍值得记录

### 4.4 不分析

- ❌ 把每个新闻都当作事件录入（噪音过多）
- ❌ 主观推测事件背后的"真实意图"
- ❌ 重复记录同一事件的多次报道（合并为一条）

### 4.5 Event 层在 thesis.md 中的体现

```markdown
## 4. Event Layer / 事件层 (Post)

### Recent events (last 30 days)
| Date | Type | Key facts | Reaction | Impact | Strength | Targets |
|------|------|-----------|----------|--------|----------|---------|
| 2026-04-29 | Earnings | Rev $82.9B (+18%), Azure +40%, AI $37B run rate | -1.1% post-print | ✅ Strengthen | High | C1, C2 |
| 2026-04-29 | Guidance | $190B FY26 capex | Sell-side mixed | 🔄 Reframe | High | New: CB-capex-trap |
| 2026-04-25 | Industry | Motley Fool "$720B Capex Trap" coverage | Sector pressure | ⚠️ Weaken | Medium | (cumulative bear) |
| 2026-04-25 | Peer | GOOGL Q1: cloud +30%, capex ↑ | Mixed | ✅ Strengthen | Medium | C1 (theme intact) |

### Aggregate (last 30 days)
- Strengthen: 2 (1 high + 1 medium)
- Weaken: 1 (medium)
- Reframe: 1 (high)
- Neutral: ignored

### Pattern detection
- No notable clustering. Capex theme appearing across multiple events suggests
  this is a structural narrative shift, not noise.

### Velocity
- 30D: 4 narrative-relevant events vs 60D: 7 events. Slightly above baseline
  (typical 30D = 3-5 events for MSFT).
```

---

## 5. Layer: Catalyst 催化剂 (Forward)

### 5.1 核心问题

1. 未来什么事件会验证或推翻 narrative？
2. 这些事件什么时间发生？多大概率？
3. 兑现时该看什么具体指标？
4. 哪些是 thesis-defining，哪些只是噪音？

### 5.2 关键 factors

| Factor | 描述 | 强制 |
|--------|------|------|
| **Date / window** | YYYY-MM-DD 或 "Q3 2026" 或 "TBD H2 2026" | ✅ |
| **Event description** | 简短描述（1 句话） | ✅ |
| **Type** | Confirmed / Expected / Speculative | ✅ |
| **Significance** | ⭐⭐⭐ Major / ⭐⭐ Medium / ⭐ Minor | ✅ |
| **Probability** | 仅 Speculative 类型需评估 (High >70% / Medium 30-70% / Low <30%) | 条件性 |
| **Direction bias** | Bull / Bear / Variable / Unknown | ✅ |
| **What to watch** | 兑现时要看的具体指标 | ✅ |
| **Status** | Pending / In-progress / Past (resolved) | ✅ |
| **Targets which claim** | 关联 narrative 的 embedded claim（C1/CB2 等） | 可选 |

### 5.3 判定标准

#### Significance（重要性）

判定原则是"对叙事的结构性影响"，可用预期股价波动作为代理：

- **⭐⭐⭐ Major**: 兑现日预期波动 ±10% 以上 OR 定义未来 1-2 个季度叙事方向
  - 典型：财报、CEO 变更、收购完成、关键监管裁决
- **⭐⭐ Medium**: 兑现日预期波动 ±3-7% OR 增量推进/削弱叙事
  - 典型：行业大会、产品发布、analyst day
- **⭐ Minor**: <3% 预期波动，仅情绪冲击，对 thesis 无结构性影响
  - 典型：常规产品更新、媒体专访

#### Type 区分

- **Confirmed**: 时间和事件都已确定（如 "2026-07-29 earnings"）
- **Expected**: 事件大概率发生但时间不定（如 "Q4 2026 收购完成"）
- **Speculative**: 事件可能发生（如 "OpenAI 重新谈判传闻"）；要标 probability

#### Probability（仅 Speculative）

- **High (>70%)**: 多个独立来源、强证据指向
- **Medium (30-70%)**: 一些信号但未确认
- **Low (<30%)**: 单一来源 / 模糊传闻

### 5.4 不分析

- ❌ 列出过远（>1 年）的催化剂（噪音 > 信号）
- ❌ 把所有 calendar 事件都当 catalyst（区分 Calendar vs Catalyst）
- ❌ 高频列举 Minor 催化剂（保留 ⭐⭐ 及以上为主，⭐ 仅在有特殊关注时记录）

### 5.5 Catalyst 层在 thesis.md 中的体现

```markdown
## 5. Catalyst Layer / 催化剂层 (Forward)

| Date | Event | Type | Significance | Direction | Probability | What to watch | Status | Targets |
|------|-------|------|--------------|-----------|-------------|---------------|--------|---------|
| 2026-05-19 to 22 | Microsoft Build conference | Confirmed | ⭐⭐ | Bull | - | Copilot enterprise traction; AI agent product launches | Pending | C2 |
| 2026-07-29 (est) | Q4 FY26 Earnings | Confirmed | ⭐⭐⭐ | Variable | - | Azure Q4 actual vs 40% guide; FY27 capex direction; RPO trajectory | Pending | C1, C3, C4 |
| TBD H2 2026 | OpenAI partnership renegotiation | Speculative | ⭐⭐⭐ | Variable | Medium (45%) | Equity stake changes; revenue share terms; exclusivity provisions | Monitoring | New: OpenAI structural |
| Ongoing 2026 | Hyperscaler peer earnings (GOOGL/META/AMZN) | Confirmed | ⭐⭐ | Variable | - | Capex guidance direction; cloud growth deceleration signals | Monitoring | C1 (theme), CB1 |
| TBD H2 2026 | Possible US tech antitrust action | Speculative | ⭐⭐ | Bear | Low (15%) | DOJ filings, EU AI Act enforcement | Monitoring | New: regulatory overhang |
```

---

## 6. Layer: Calendar 日历

### 6.1 核心问题

1. 未来 N 天有什么定时事件需要跟踪？
2. 哪些事件可能影响价格但不直接挑战 narrative？
3. 操作上需要避开/关注哪些时间窗口？

### 6.2 与 Catalyst 的关系

```
Calendar (operational tracking, 全集)
   │
   └── 子集: 有 narrative 含义的 → Catalyst
   └── 其他: 操作型事件 (除息、分拆、lock-up等)
   └── 其他: 宏观事件 (CPI, FOMC) — 影响价格但通常不直接改 thesis
```

> Catalyst 必须出现在 Calendar 中（通过引用），但 Calendar 远比 Catalyst 大。
> Calendar 不需要每个条目都做 narrative impact 分析。

### 6.3 关键 factors

| Factor | 描述 |
|--------|------|
| **Date** | YYYY-MM-DD |
| **Event** | 简短描述 |
| **Category** | Earnings / Macro / Industry / Investor / Mechanical / Filing |
| **Relevance to ticker** | Direct (本 ticker) / Indirect (peers/theme) / Background (general macro) |
| **Action item** | 需要做什么（如 "记录 PCE 数据"、"看 GOOGL 财报会议关键引用"） |
| **Linked catalyst** | 如果是 Catalyst 层中的事件，标注其 catalyst-id |

### 6.4 Category 定义

| Category | 包含什么 | 数据源 |
|----------|---------|-------|
| **Earnings** | 该 ticker + 关键 peers + 主要客户/供应商的财报日 | Yahoo Finance Calendar, Earnings Whispers |
| **Macro** | FOMC, CPI, PCE, NFP, GDP, Retail Sales, ISM 等 | 经济日历（Investing.com, Yahoo Finance） |
| **Industry** | 行业大会、监管 deadline、政策窗口 | 行业新闻、政府官网 |
| **Investor** | analyst day、investor conference、capital markets day | 公司 IR 公告 |
| **Mechanical** | 除息、stock split、lock-up expiry、index rebalancing | 公司公告、SEC filings |
| **Filing** | 13F (季报后 45 天)、10-Q/10-K/8-K 预期窗口 | SEC 监管周期 |

### 6.5 不分析

- ❌ Calendar 中的每条都做深度分析（那是 Catalyst 的事）
- ❌ 列举所有可能影响市场的事件（聚焦"对该 ticker 相关"）

### 6.6 Calendar 层在 thesis.md 中的体现

> Calendar 不是放在 thesis.md 中，而是单独维护的 `calendar.md` 文件
> （因为 Calendar 是操作型，更新频繁，不希望污染中央 thesis）

```markdown
<!-- File: tickers/MSFT/calendar.md -->

# MSFT Calendar

Last updated: 2026-05-17

## Next 30 Days

| Date | Event | Category | Relevance | Action | Catalyst link |
|------|-------|----------|-----------|--------|---------------|
| 2026-05-19 | Microsoft Build kickoff | Industry | Direct | Watch keynote for AI agent products | C-build-2026 |
| 2026-05-22 | Microsoft Build close | Industry | Direct | Compile takeaways | C-build-2026 |
| 2026-05-30 | PCE inflation data | Macro | Background | Note reading | - |
| 2026-06-12 | FOMC meeting | Macro | Indirect (rate sensitivity low-med) | Note rate path implications | - |
| 2026-06-15 | NVDA Q1 earnings | Earnings | Indirect (peer/supplier) | Watch capex commentary | - |

## 30-90 Days

| Date | Event | Category | Relevance | Action | Catalyst link |
|------|-------|----------|-----------|--------|---------------|
| 2026-07-22 | GOOGL Q2 earnings | Earnings | Indirect (peer) | Cloud growth read | C-peer-reads |
| 2026-07-29 (est) | MSFT Q4 FY26 earnings | Earnings | Direct | Full session | C-q4-earnings |
| 2026-07-31 (est) | META Q2 earnings | Earnings | Indirect (peer) | Capex/AI commentary | C-peer-reads |

## Beyond 90 Days

- 2026 H2: OpenAI partnership renegotiation (TBD)
- 2026-10 (est): Q1 FY27 earnings — first FY27 capex view
- 2027-01 (est): Q2 FY27 earnings + likely guidance refresh

## Mechanical / Filing

- 13F deadlines: 2026-05-15 (Q1 13F due) → re-check whalewisdom data after this
- Form 4 monitoring: continuous (key insiders on watch: Hood, Nadella)
```

---

## 7. 跨层依赖关系

```
                 Macro
                   │
                   ▼
                 Theme ◄────┐
                   │        │ (theme exhaustion is a narrative weakening signal)
                   ▼        │
              Narrative ◄───┘
                ▲   ▲
                │   │
        Event───┘   └───Catalyst
        (验证)         (测试)
                ▲
                │
         指向 ──┘
                │
         Calendar (操作型超集)
            │
            └── 子集: Catalyst（叙事相关）
            └── 其他: macro events, mechanical events
```

### 关键交叉规则

1. **Macro → Theme**: 宏观环境变化常常是 theme 阶段转换的根本原因
   - 例：rate cycle 转向 dovish 推动 software theme rerating

2. **Theme → Narrative**: 主题给 narrative 提供 macro tailwind
   - 例：AI infra theme 是 MSFT bull narrative 的 macro 背景

3. **Narrative ↔ Event**: Event 验证或反驳 narrative 中的 embedded claims
   - 关联机制：Event factor 中的 `Targets which claim` 指向 narrative 中的 (C1/CB2/...)

4. **Narrative ↔ Catalyst**: Catalyst 是 narrative 的"未来测试"
   - 关联机制：Catalyst factor 中的 `Targets which claim` 同上

5. **Catalyst ⊂ Calendar**: Catalyst 是 Calendar 的子集
   - 关联机制：Calendar 中 `Linked catalyst` 字段

---

## 8. Thesis.md 的整体结构（更新后）

基于本文档，`thesis-template.md` 应包含以下 sections：

```markdown
# {COMPANY} ({TICKER}) — Investment Thesis

Last updated: {date} by [user|ai]

---

## 0. Static Info / 基本信息
{基础数据：sector、market cap、价格、FY 等}

## 1. Macro Layer / 宏观层
{见 §1.5 模板}

## 2. Theme Layer / 主题层
{见 §2.5 模板}

## 3. Narrative Layer / 叙事层
{见 §3.5 模板 — 包括 Bull/Bear narrative + Embedded claims + Strength/Momentum/Confidence + Personal View}

## 4. Event Layer / 事件层 (Post)
{见 §4.5 模板 — 近 30 天事件表 + aggregates}

## 5. Catalyst Layer / 催化剂层 (Forward)
{见 §5.5 模板}

## 6. Invalidation Conditions / 失效条件
{4-6 条具体的、可验证的失效条件，与 narrative claims 关联}

## 7. Update Log / 更新日志
{时间倒序的变更摘要}
```

并独立维护：
```
tickers/{TICKER}/calendar.md  # Layer 6: Calendar (操作型)
```

> **变更**：相比 FRAMEWORK.md 的初版，新增了 Macro 与 Calendar 两层；
> Sentiment 与 Technical 暂未纳入 thesis.md（待数据源能力确定后补入）。

---

## 9. 与 prompt 设计的衔接

每个 layer 的 factor 决定了对应 prompt 的输入要求与输出结构：

| Prompt（计划） | 输入需要的 factors | 输出 factor（要填写） |
|--------------|-----------------|---------------------|
| `01-macro-snapshot.md` | 当前 FRED/市场数据 + 当前 thesis Macro 层 | 更新 Macro 层全部 factors |
| `02-narrative-check.md` | raw-input 全部 + thesis | Event factor 表（per-event）+ 对 narrative claims 的归属 |
| `03-catalyst-review.md` | thesis Catalyst 层 + raw-input 中的前瞻信号 | 更新 Catalyst 表（status 变更 + 新增） |
| `04-session-brief.md` | narrative-check + catalyst-review + thesis | Session brief 主观摘要 |
| `06-session-review.md` | 本 session 全部产出 | 解释力检验、devil's advocate、cognitive bias check |
| `07-thesis-update.md` | session-review + 当前 thesis | 更新 thesis 各层 factor |
| `theme-review.md` (低频) | 行业素材 + 当前 thesis Theme 层 | 重新评估 Theme phase 与 drivers/risks |

> 每个 prompt 都对应一个或多个 layer 的 factor 输出。Prompt 设计时
> 直接 reference 本文档对应章节中的 factor 列表与判定标准。

---

## 10. 不在本期范围

明确声明本期 LAYER-FACTORS.md 不覆盖：

1. **Sentiment Layer**: 待 data source 可行性分析（short interest API, options data, retail sentiment 抓取）
2. **Technical Layer**: 待确定技术指标计算方式（手算 vs TradingView 截图喂入 vs API 拉取）
3. **Sector / Cross-ticker comparison**: 单 ticker 视角下不需要

待 Sentiment / Technical 的数据源可行性明确后，会有 v2 版本补充这两层的 factor 定义。

---

*Document version: v1*  
*Last updated: 2026-05-19*  
*Scope: 6 layers (Macro / Theme / Narrative / Event / Catalyst / Calendar)*  
*Deferred: Sentiment / Technical (pending data source analysis)*
