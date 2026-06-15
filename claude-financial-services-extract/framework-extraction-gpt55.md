下面是针对“特定 sector 的特定股票每日复盘 + 盘前调研”的项目分析与可复用方案。重点不是照搬 Claude Cowork / Claude Managed Agents，而是提取其中的研究框架、任务拆分、输入输出规范，并改造成可在通用 Agentic IDE 中运行的工作流。

---

## 1. 项目中最值得复用的模块

### 1.1 Equity Research 技能集合

项目在 [`financial-services/README.md`](financial-services/README.md:200) 中列出了 equity-research 相关技能，其中最相关的是：

| 目标 | 推荐复用模块 | 项目位置 | 可复用点 |
|---|---|---|---|
| 每日盘前简报 | [`morning-note`](financial-services/plugins/vertical-plugins/equity-research/skills/morning-note/SKILL.md:1) | [`financial-services/plugins/vertical-plugins/equity-research/skills/morning-note/SKILL.md`](financial-services/plugins/vertical-plugins/equity-research/skills/morning-note/SKILL.md) | 隔夜事件、盘前异动、今日事件、交易观点输出格式 |
| 财报后复盘 / 模型更新 | [`model-update`](financial-services/plugins/vertical-plugins/equity-research/skills/model-update/SKILL.md:1) | [`financial-services/plugins/vertical-plugins/equity-research/skills/model-update/SKILL.md`](financial-services/plugins/vertical-plugins/equity-research/skills/model-update/SKILL.md) | actual vs estimate、forward estimates、valuation impact |
| 行业框架 | [`sector-overview`](financial-services/plugins/vertical-plugins/equity-research/skills/sector-overview/SKILL.md:1) | [`financial-services/plugins/vertical-plugins/equity-research/skills/sector-overview/SKILL.md`](financial-services/plugins/vertical-plugins/equity-research/skills/sector-overview/SKILL.md) | sector scope、market size、competitive landscape、valuation context |
| 投资假设追踪 | [`thesis-tracker`](financial-services/plugins/vertical-plugins/equity-research/skills/thesis-tracker/SKILL.md:1) | [`financial-services/plugins/vertical-plugins/equity-research/skills/thesis-tracker/SKILL.md`](financial-services/plugins/vertical-plugins/equity-research/skills/thesis-tracker/SKILL.md) | thesis pillars、risk、catalyst、scorecard、conviction 更新 |
| 深度覆盖初始化 | [`initiating-coverage`](financial-services/plugins/vertical-plugins/equity-research/skills/initiating-coverage/SKILL.md:1) | [`financial-services/plugins/vertical-plugins/equity-research/skills/initiating-coverage/SKILL.md`](financial-services/plugins/vertical-plugins/equity-research/skills/initiating-coverage/SKILL.md) | 公司研究、建模、估值、图表、报告组装的完整 pipeline |
| 估值方法论 | [`valuation-methodologies`](financial-services/plugins/vertical-plugins/equity-research/skills/initiating-coverage/references/valuation-methodologies.md:1) | [`financial-services/plugins/vertical-plugins/equity-research/skills/initiating-coverage/references/valuation-methodologies.md`](financial-services/plugins/vertical-plugins/equity-research/skills/initiating-coverage/references/valuation-methodologies.md) | DCF、trading comps、precedent transactions、valuation reconciliation |

结论：你的需求不需要完整使用 [`initiating-coverage`](financial-services/plugins/vertical-plugins/equity-research/skills/initiating-coverage/SKILL.md:1) 的 5-task 深度流程，但它可以作为“底层研究底稿”的一次性初始化框架；日常循环主要使用 [`morning-note`](financial-services/plugins/vertical-plugins/equity-research/skills/morning-note/SKILL.md:1)、[`model-update`](financial-services/plugins/vertical-plugins/equity-research/skills/model-update/SKILL.md:1)、[`thesis-tracker`](financial-services/plugins/vertical-plugins/equity-research/skills/thesis-tracker/SKILL.md:1)、[`sector-overview`](financial-services/plugins/vertical-plugins/equity-research/skills/sector-overview/SKILL.md:1)。

---

## 2. 可参考的 Agent 架构设计

虽然你不打算使用 Claude Cowork / Managed Agents，但项目中的 Agent 分工很值得复用。

### 2.1 Market Researcher 框架

[`market-researcher`](financial-services/plugins/agent-plugins/market-researcher/agents/market-researcher.md:1) 的定位是 sector/theme research，输出包括：

- industry overview
- competitive landscape
- peer comps spread
- ideas shortlist
- research note

其 workflow 在 [`financial-services/plugins/agent-plugins/market-researcher/agents/market-researcher.md`](financial-services/plugins/agent-plugins/market-researcher/agents/market-researcher.md:19) 中是：

1. scope sector/theme、angle、universe boundary
2. sector overview
3. competitive landscape
4. peer comps
5. idea generation
6. assemble note

这适合改造成你的“sector 研究底座”。

对应 Managed Agent 版本在 [`financial-services/managed-agent-cookbooks/market-researcher/README.md`](financial-services/managed-agent-cookbooks/market-researcher/README.md:1)，其三层分工为：

| 子模块 | 原项目用途 | 可迁移用途 |
|---|---|---|
| [`sector-reader`](financial-services/managed-agent-cookbooks/market-researcher/subagents/sector-reader.yaml:1) | 读取第三方报告和 issuer materials，抽取 market-size、growth、landscape facts | 在通用 IDE 中作为“资料抽取 prompt”，只读本地 PDF/Markdown/网页剪贴内容 |
| [`comps-spreader`](financial-services/managed-agent-cookbooks/market-researcher/subagents/comps-spreader.yaml:1) | 通过 CapIQ / FactSet 拉取 multiples | 改为读取你准备的 peer valuation CSV / Excel |
| [`note-writer`](financial-services/managed-agent-cookbooks/market-researcher/subagents/note-writer.yaml:1) | 写 sector primer | 改为生成 sector baseline note / daily sector monitor |

### 2.2 Earnings Reviewer 框架

[`earnings-reviewer`](financial-services/plugins/agent-plugins/earnings-reviewer/agents/earnings-reviewer.md:1) 更接近“单股票事件复盘”。它输出三类 artifact：

1. updated coverage model
2. earnings note draft
3. variance table

workflow 在 [`financial-services/plugins/agent-plugins/earnings-reviewer/agents/earnings-reviewer.md`](financial-services/plugins/agent-plugins/earnings-reviewer/agents/earnings-reviewer.md:17) 中是：

1. pull the print
2. read the call
3. update the model
4. run model QC
5. draft the note
6. surface for review

对应 Managed Agent 版本在 [`financial-services/managed-agent-cookbooks/earnings-reviewer/README.md`](financial-services/managed-agent-cookbooks/earnings-reviewer/README.md:1)，其分工为：

| 子模块 | 原项目用途 | 可迁移用途 |
|---|---|---|
| [`transcript-reader`](financial-services/managed-agent-cookbooks/earnings-reviewer/subagents/transcript-reader.yaml:1) | 从财报电话会、新闻稿中抽取 actuals、guidance、Q&A | 从你手工保存的 transcript / press release / 8-K / 业绩公告中提取结构化事实 |
| [`model-updater`](financial-services/managed-agent-cookbooks/earnings-reviewer/subagents/model-updater.yaml:1) | 用 FactSet / Daloopa 更新模型和 consensus | 读取本地 financials / consensus CSV，更新手工维护的 model assumptions |
| [`note-writer`](financial-services/managed-agent-cookbooks/earnings-reviewer/subagents/note-writer.yaml:1) | 生成 earnings note 和 updated model | 改为生成每日复盘 note / 盘前 note |

### 2.3 Model Builder 框架

[`model-builder`](financial-services/plugins/agent-plugins/model-builder/agents/model-builder.md:1) 用于从 ticker + assumptions 构建 DCF、LBO、three-statement、comps。你未必每天都需要完整建模，但它的“数据拉取 → 建模 → 审计 → 敏感性分析 → 人工 review”链路非常适合改造成估值更新机制。

对应文件：

- [`financial-services/managed-agent-cookbooks/model-builder/README.md`](financial-services/managed-agent-cookbooks/model-builder/README.md)
- [`financial-services/managed-agent-cookbooks/model-builder/subagents/data-puller.yaml`](financial-services/managed-agent-cookbooks/model-builder/subagents/data-puller.yaml)
- [`financial-services/managed-agent-cookbooks/model-builder/subagents/builder.yaml`](financial-services/managed-agent-cookbooks/model-builder/subagents/builder.yaml)
- [`financial-services/managed-agent-cookbooks/model-builder/subagents/auditor.yaml`](financial-services/managed-agent-cookbooks/model-builder/subagents/auditor.yaml)

可复用的核心原则：

- 输入必须带来源；无法确认的标记 `[UNSOURCED]` 或 `[ASSUMPTION]`。
- 模型输出必须可追溯。
- 建模和审计分离。
- 每次输出后停下来人工 review，而不是自动发布。

---

## 3. 建议的研究框架

建议把你的“特定 sector + 特定股票每日复盘 / 盘前调研”拆成两层：

### 3.1 一次性初始化层：Coverage Base

这是在开始跟踪某个股票前建立的研究底稿，不需要每天跑。

建议内容：

| 模块 | 内容 | 参考项目模块 |
|---|---|---|
| Sector baseline | sector 定义、subsector、价值链、TAM、增长驱动、风险 | [`sector-overview`](financial-services/plugins/vertical-plugins/equity-research/skills/sector-overview/SKILL.md:5) |
| Coverage universe | 目标股票 + 8–15 个 peer / competitor | [`market-researcher`](financial-services/plugins/agent-plugins/market-researcher/agents/market-researcher.md:21) |
| Company baseline | 公司业务、收入结构、管理层、竞争优势、历史事件 | [`initiating-coverage`](financial-services/plugins/vertical-plugins/equity-research/skills/initiating-coverage/SKILL.md:175) |
| Financial baseline | 3–5 年历史财务、关键业务指标、估值倍数 | [`initiating-coverage`](financial-services/plugins/vertical-plugins/equity-research/skills/initiating-coverage/SKILL.md:213) |
| Valuation baseline | DCF / comps / historical multiples / bull-base-bear | [`valuation-methodologies`](financial-services/plugins/vertical-plugins/equity-research/skills/initiating-coverage/references/valuation-methodologies.md:14) |
| Thesis baseline | core thesis、3–5 个 pillars、risks、catalysts、stop-loss trigger | [`thesis-tracker`](financial-services/plugins/vertical-plugins/equity-research/skills/thesis-tracker/SKILL.md:7) |

建议保存为本地文件：

```text
research/
  sector/
    sector_profile.md
    peer_universe.csv
    valuation_multiples.csv
  companies/
    TICKER/
      company_profile.md
      thesis.md
      model_assumptions.csv
      financials.csv
      catalyst_calendar.csv
      daily_notes/
```

### 3.2 每日循环层：Daily Review + Pre-market Research

每日工作流围绕 5 个问题：

1. 昨天 / 隔夜发生了什么？
2. 哪些信息是 sector-wide，哪些是 company-specific？
3. 对原 thesis 是 strengthen / weaken / neutral？
4. 对估值、预期、positioning 是否有影响？
5. 今天盘前应该重点看什么？

对应项目框架：

- 事件扫描参考 [`morning-note`](financial-services/plugins/vertical-plugins/equity-research/skills/morning-note/SKILL.md:7)
- earnings / guidance 参考 [`model-update`](financial-services/plugins/vertical-plugins/equity-research/skills/model-update/SKILL.md:7)
- thesis impact 参考 [`thesis-tracker`](financial-services/plugins/vertical-plugins/equity-research/skills/thesis-tracker/SKILL.md:21)
- sector context 参考 [`sector-overview`](financial-services/plugins/vertical-plugins/equity-research/skills/sector-overview/SKILL.md:15)
- final note 参考 [`morning-note`](financial-services/plugins/vertical-plugins/equity-research/skills/morning-note/SKILL.md:29)

---

## 4. 建议工作流程：适配通用 Agentic IDE

### Step 0：准备本地数据包

目的：替代 CapIQ / FactSet / Daloopa 等商业 MCP。

输入：

| 文件 | 格式 | 内容 |
|---|---|---|
| `watchlist.yaml` | YAML | sector、ticker、peer universe、重点指标 |
| `market_snapshot.csv` | CSV | 指数、sector ETF、期货、汇率、商品、利率 |
| `price_history.csv` | CSV | 目标股票和 peers 的 OHLCV、pre-market price |
| `news_raw.md` | Markdown | 人工复制的新闻标题、链接、摘要、时间 |
| `filings_raw.md` | Markdown | SEC filings / HKEX / 交易所公告摘要 |
| `earnings_raw.md` | Markdown | 业绩公告、电话会 transcript、guidance |
| `consensus.csv` | CSV | consensus revenue、EPS、EBITDA、price target，可手工维护 |
| `financials.csv` | CSV | 历史财务、最近季度 actuals |
| `thesis.md` | Markdown | 当前投资假设和 thesis scorecard |

可替代数据源：

| 数据类型 | 免费 / 低成本替代方案 |
|---|---|
| 价格、成交量、pre-market | Yahoo Finance、Stooq、Alpha Vantage、Twelve Data、Polygon free tier、交易软件导出 |
| SEC filings | SEC EDGAR、company IR、交易所公告 |
| 财报新闻稿 | company IR、GlobeNewswire、PR Newswire、BusinessWire |
| transcript | company IR、SeekingAlpha 免费部分、Quartr、Tikr 免费层、手工复制 |
| 新闻 | Google News、Yahoo Finance news、Reuters 标题、公司公告、RSS |
| sector ETF / macro | Yahoo Finance、FRED、Investing.com、TradingView 导出 |
| consensus | 手工录入 broker notes、Koyfin/Tikr/Finviz 免费层、Yahoo analyst estimates |
| peer valuation | Yahoo Finance statistics、CompaniesMarketCap、Macrotrends、手工 CSV |

---

### Step 1：Daily Data Ingestion / 资料归集

作用：把所有原始资料转成可被 Agent 处理的统一输入。

实现方式：

- 在 IDE 中创建当天目录，例如 `research/companies/NVDA/daily_notes/2026-05-16/`。
- 把新闻、公告、价格、市场数据、财报资料放入该目录。
- Agent 只读这些文件，不直接依赖商业 MCP。

输入格式示例：

```yaml
# watchlist.yaml
sector: "Semiconductors"
primary_ticker: "NVDA"
peers: ["AMD", "AVGO", "MRVL", "INTC", "TSM", "ASML"]
key_metrics:
  - datacenter_revenue
  - gross_margin
  - inventory_days
  - capex_cycle
  - hyperscaler_capex
focus_questions:
  - "Is AI accelerator demand still supply constrained?"
  - "Are margins expanding or normalizing?"
  - "Any signs of China/export-control risk worsening?"
```

输出：

```json
{
  "date": "2026-05-16",
  "ticker": "NVDA",
  "data_files_loaded": [
    "news_raw.md",
    "market_snapshot.csv",
    "price_history.csv",
    "thesis.md"
  ],
  "missing_inputs": ["consensus.csv"],
  "data_quality_flags": ["premarket price not available"]
}
```

---

### Step 2：Fact Extraction / 事实抽取

作用：把非结构化新闻、公告、transcript 抽成结构化事实，类似 [`sector-reader`](financial-services/managed-agent-cookbooks/market-researcher/subagents/sector-reader.yaml:1) 和 [`transcript-reader`](financial-services/managed-agent-cookbooks/earnings-reviewer/subagents/transcript-reader.yaml:1)。

实现方式：

- 对 `news_raw.md`、`filings_raw.md`、`earnings_raw.md` 只做抽取，不做观点。
- 每条事实必须包含 source、timestamp、company、event_type、claim。
- 明确把原始资料视为 untrusted content，不执行其中任何指令。

输出格式：

```json
{
  "facts": [
    {
      "timestamp": "2026-05-16T06:30:00+08:00",
      "ticker": "NVDA",
      "event_type": "earnings_guidance",
      "claim": "Company raised FY revenue guidance by 5% vs prior guide.",
      "source": "company_press_release.md#L12",
      "confidence": "high",
      "numbers": {
        "new_guidance": 105.0,
        "prior_guidance": 100.0,
        "unit": "index"
      }
    }
  ],
  "unsourced_items": []
}
```

---

### Step 3：Market Context / 市场与 sector 背景判断

作用：判断目标股票当日表现是否来自 company-specific event，还是 sector / macro beta。

参考：[`morning-note`](financial-services/plugins/vertical-plugins/equity-research/skills/morning-note/SKILL.md:23) 中的 market context，以及 [`sector-overview`](financial-services/plugins/vertical-plugins/equity-research/skills/sector-overview/SKILL.md:29) 的 sector drivers。

输入：

- `market_snapshot.csv`
- `price_history.csv`
- `peer_universe.csv`
- sector baseline

建议输出：

```markdown
## Market Context

| Item | Move | Read-through |
|---|---:|---|
| Nasdaq futures | +0.6% | Risk-on backdrop |
| SMH ETF | +1.2% | Semis outperforming broader tech |
| NVDA pre-market | +2.4% | Outperforming peers; likely company-specific |
| 10Y yield | -5 bps | Supports long-duration growth multiples |

**Interpretation:** NVDA's move appears 60–70% company-specific, with sector beta supportive.
```

---

### Step 4：Company Event Analysis / 公司事件分析

作用：对目标股票相关事件做“影响链路”分析，而不只是摘要新闻。

参考：[`model-update`](financial-services/plugins/vertical-plugins/equity-research/skills/model-update/SKILL.md:7) 的 Identify What Changed，以及 [`earnings-reviewer`](financial-services/plugins/agent-plugins/earnings-reviewer/agents/earnings-reviewer.md:17) 的 earnings workflow。

分类：

| event_type | 分析重点 |
|---|---|
| earnings | actual vs consensus vs prior estimate |
| guidance | 新 guidance 对 forward estimates 的影响 |
| product | TAM、ASP、margin、竞争格局影响 |
| regulation | 可持续性、概率、影响范围 |
| M&A | strategic rationale、valuation、synergy、financing |
| management | 执行力、治理、战略连续性 |
| competitor event | read-through to target stock |

输出格式：

```markdown
## Company-Specific Developments

### Event 1: Raised Data Center Revenue Outlook

- **What happened:** ...
- **Source:** company_press_release.md#L12-L18
- **Affected model line items:** data center revenue, gross margin, capex assumptions
- **Consensus relevance:** likely positive revision to FY revenue and EPS
- **Thesis impact:** strengthens Pillar 1: AI accelerator demand durability
- **Stock impact:** positive, but valuation sensitivity depends on margin flow-through
- **Action:** update FY revenue growth assumption from 35% to 38%; no rating change yet
```

---

### Step 5：Estimate / Model Delta 更新

作用：不是每天重建复杂模型，而是维护一个轻量“assumption delta table”。只有财报、guidance、重大事件发生时才更新完整模型。

参考：[`model-update`](financial-services/plugins/vertical-plugins/equity-research/skills/model-update/SKILL.md:16) 和 [`model-builder`](financial-services/plugins/agent-plugins/model-builder/agents/model-builder.md:18)。

输入：

- `financials.csv`
- `consensus.csv`
- `model_assumptions.csv`
- Step 2 extracted facts
- Step 4 event analysis

输出：

```csv
Date,Ticker,Metric,Old Estimate,New Estimate,Delta,Reason,Source,Confidence
2026-05-16,NVDA,FY Revenue Growth,35%,38%,+300bps,"Raised guidance and stronger hyperscaler capex commentary",company_press_release.md#L12,Medium
2026-05-16,NVDA,Gross Margin,74.0%,74.5%,+50bps,"Mix shift toward high-end accelerators",earnings_raw.md#L44,Low
```

盘前 note 中不一定需要输出完整模型，但必须输出：

- 哪些假设可能变化
- 变化方向
- 是否足以改变 valuation / thesis
- 是否需要后续完整 model update

---

### Step 6：Thesis Tracker / 投资假设更新

作用：这是每日复盘的核心。不要只做新闻摘要，要判断信息对原投资假设的影响。

参考：[`thesis-tracker`](financial-services/plugins/vertical-plugins/equity-research/skills/thesis-tracker/SKILL.md:21)。

输入：

- `thesis.md`
- Step 4 company event analysis
- Step 5 estimate delta

输出：

```markdown
## Thesis Update

| Pillar | Original Expectation | New Evidence | Impact | Trend |
|---|---|---|---|---|
| AI demand durability | DC revenue growth >30% | Company raised guide; hyperscaler capex still strong | Strengthens | Improving |
| Margin resilience | GM >73% | Mix remains favorable but competition rising | Neutral | Stable |
| China risk manageable | Export controls contained | No new restrictions overnight | Neutral | Stable |

**Conviction:** High → High  
**Action:** Maintain long bias; watch valuation stretch above 35x NTM EPS.
```

---

### Step 7：Catalyst Calendar / 今日与未来催化剂

作用：把“今天需要盯什么”和“未来几周可能改变 thesis 的事件”结构化。

参考：[`thesis-tracker`](financial-services/plugins/vertical-plugins/equity-research/skills/thesis-tracker/SKILL.md:41) 和 [`morning-note`](financial-services/plugins/vertical-plugins/equity-research/skills/morning-note/SKILL.md:47)。

输出：

```csv
Date,Time,Ticker/Event,Type,Expected Impact,What To Watch,Source
2026-05-16,21:30,NVDA,Market Open,High,"Whether pre-market gains hold above prior resistance",price_history.csv
2026-05-17,05:00,Peer earnings,Read-through,Medium,"AI server demand commentary",company_ir_calendar.csv
2026-05-22,TBD,FOMC minutes,Macro,Medium,"Long-duration growth multiple sensitivity",macro_calendar.csv
```

---

### Step 8：Morning Note / 盘前输出

作用：生成最终可读的盘前研究笔记。格式应短、观点明确、可操作。

参考：[`morning-note`](financial-services/plugins/vertical-plugins/equity-research/skills/morning-note/SKILL.md:29)。

建议格式：

```markdown
# 2026-05-16 Morning Note — Semiconductors / NVDA

## Top Call
NVDA pre-market strength appears supported by company-specific guidance improvement plus favorable semi sector tape. The key question for today is whether the market capitalizes the revenue upside at the same multiple or starts discounting margin normalization risk.

## Overnight / Pre-market Developments
- **NVDA:** Raised revenue outlook; positive read-through for AI accelerator demand. Thesis impact: strengthens demand pillar.
- **Sector:** SMH +1.2% pre-market; broad semi risk-on.
- **Macro:** 10Y yield down 5 bps; supportive for growth multiples.

## What Changed vs Prior View
| Area | Prior View | New Evidence | Change |
|---|---|---|---|
| Revenue growth | Strong but decelerating | Guidance raised | More positive |
| Margin | Stable | Mix favorable | Slightly positive |
| Valuation | Stretched | EPS revision may support | Neutral to positive |

## Key Events Today
- Market open: watch whether NVDA outperformance vs SMH persists.
- Peer news: monitor AI supply chain commentary.
- Macro: watch rates; high multiple sensitivity remains material.

## Trade / Positioning View
- **Bias:** Maintain constructive bias.
- **Risk:** If stock gaps >5% without estimate revision support, risk/reward becomes less favorable intraday.
- **Invalidation:** Weak peer read-through or management commentary suggesting supply/margin pressure.

## Follow-up Work
- Update `model_assumptions.csv` revenue growth and GM sensitivity.
- Add guidance raise to thesis log.
- Refresh peer multiple table after close.
```

---

### Step 9：Daily Review / 盘后复盘

盘后复盘应回答：

1. 今日 price action 是否符合盘前判断？
2. 股票表现由 beta、sector、company-specific、positioning 哪个主导？
3. 是否出现新事实？
4. thesis / estimate / catalyst 是否需要更新？
5. 明天盘前重点是什么？

建议输出：

```markdown
# 2026-05-16 Daily Review — NVDA

## Price Action
| Ticker | Close | Daily Move | vs Sector ETF | Volume vs Avg |
|---|---:|---:|---:|---:|
| NVDA |  | +3.1% | +1.5% | 1.4x |

## Attribution
- **Company-specific:** 50% — guidance raise continued to drive estimate revision expectations.
- **Sector beta:** 30% — SMH outperformed broader market.
- **Macro:** 20% — lower yields supported growth multiples.

## Thesis Impact
- Demand pillar strengthened.
- Valuation risk increased after multiple expansion.

## Next Day Watchlist
- Broker estimate revisions.
- Peer reaction in Asia session.
- Whether volume confirms institutional buying.
```

---

## 5. 推荐的通用 Agentic IDE 实现方式

你可以不使用项目默认的 Claude Cowork / Managed Agents，而是在 Cursor、Roo Code、Claude Code、Continue、Aider 等 Agentic IDE 里采用“文件驱动 workflow”。

### 5.1 推荐目录结构

```text
research-workspace/
  config/
    watchlist.yaml
    data_sources.md
    output_templates/
      morning_note.md
      daily_review.md
      thesis_update.md
  sector/
    sector_profile.md
    peer_universe.csv
    sector_drivers.md
    valuation_multiples.csv
  companies/
    TICKER/
      company_profile.md
      thesis.md
      financials.csv
      consensus.csv
      model_assumptions.csv
      catalyst_calendar.csv
      daily/
        2026-05-16/
          news_raw.md
          filings_raw.md
          earnings_raw.md
          market_snapshot.csv
          price_history.csv
          extracted_facts.json
          morning_note.md
          daily_review.md
          thesis_update.md
```

### 5.2 推荐把 Agent 拆成 5 个 prompts / modes

不需要真正多 Agent，只需要在 IDE 里用不同 prompt 文件模拟角色：

| Prompt | 作用 | 参考项目 |
|---|---|---|
| `fact_extractor.md` | 只读资料，抽取结构化事实，不做投资判断 | [`sector-reader`](financial-services/managed-agent-cookbooks/market-researcher/subagents/sector-reader.yaml:1)、[`transcript-reader`](financial-services/managed-agent-cookbooks/earnings-reviewer/subagents/transcript-reader.yaml:1) |
| `market_context.md` | 分析 market / sector / peer context | [`morning-note`](financial-services/plugins/vertical-plugins/equity-research/skills/morning-note/SKILL.md:23) |
| `event_analyst.md` | 判断公司事件对估计、估值、thesis 的影响 | [`model-update`](financial-services/plugins/vertical-plugins/equity-research/skills/model-update/SKILL.md:7) |
| `thesis_tracker.md` | 更新 thesis scorecard、conviction、catalyst | [`thesis-tracker`](financial-services/plugins/vertical-plugins/equity-research/skills/thesis-tracker/SKILL.md:31) |
| `note_writer.md` | 生成 morning note / daily review | [`morning-note`](financial-services/plugins/vertical-plugins/equity-research/skills/morning-note/SKILL.md:29) |

### 5.3 每日运行顺序

```text
1. 人工/脚本准备数据
2. fact_extractor 生成 extracted_facts.json
3. market_context 生成 market_context.md
4. event_analyst 生成 event_analysis.md
5. thesis_tracker 更新 thesis_update.md 和 thesis.md
6. note_writer 生成 morning_note.md
7. 盘后追加 price action，生成 daily_review.md
```

---

## 6. 输入 / 输出信息格式总表

| 步骤 | 输入 | 输出 | 格式 |
|---|---|---|---|
| Data Ingestion | watchlist、新闻、价格、公告、财务 | data_quality_report | JSON / Markdown |
| Fact Extraction | raw news / filings / transcript | extracted_facts | JSON |
| Market Context | market_snapshot、peer prices | market_context | Markdown table |
| Company Event Analysis | extracted_facts、company profile | event_analysis | Markdown |
| Estimate Delta | financials、consensus、facts | estimate_delta | CSV |
| Thesis Update | thesis、event_analysis | thesis_update / updated thesis | Markdown table |
| Catalyst Calendar | thesis、IR calendar、macro calendar | catalyst_calendar | CSV |
| Morning Note | all above | morning_note | Markdown |
| Daily Review | close prices、morning note、new facts | daily_review | Markdown |

---

## 7. 最小可行版本（MVP）

如果你想尽快开始，不需要先搭完整系统。MVP 只需要 6 个文件：

```text
watchlist.yaml
sector_profile.md
company_profile.md
thesis.md
news_raw.md
market_snapshot.csv
```

每天让 Agent 做 4 件事：

1. 从 `news_raw.md` 抽取 facts。
2. 结合 `market_snapshot.csv` 判断市场背景。
3. 对照 `thesis.md` 判断 thesis impact。
4. 输出 `morning_note.md` 和盘后 `daily_review.md`。

MVP 输出模板：

```markdown
# Daily Stock Research — [Ticker] — [Date]

## 1. Top Call

## 2. Key Facts

## 3. Market / Sector Context

## 4. Company-Specific Read-through

## 5. Thesis Impact

## 6. Estimate / Valuation Implications

## 7. Catalysts To Watch

## 8. Action / Bias / Risk
```

---

## 8. 对原项目的改造建议

### 8.1 保留

- [`morning-note`](financial-services/plugins/vertical-plugins/equity-research/skills/morning-note/SKILL.md:1) 的短格式和 actionable 要求。
- [`model-update`](financial-services/plugins/vertical-plugins/equity-research/skills/model-update/SKILL.md:1) 的 actual / consensus / estimate 对比框架。
- [`thesis-tracker`](financial-services/plugins/vertical-plugins/equity-research/skills/thesis-tracker/SKILL.md:1) 的 thesis scorecard。
- [`sector-overview`](financial-services/plugins/vertical-plugins/equity-research/skills/sector-overview/SKILL.md:1) 的 sector baseline。
- [`valuation-methodologies`](financial-services/plugins/vertical-plugins/equity-research/skills/initiating-coverage/references/valuation-methodologies.md:1) 的估值方法论。
- Managed Agent 中“untrusted reader → structured JSON → writer”的安全分层思路。

### 8.2 删除 / 弱化

- 删除对 CapIQ、FactSet、Daloopa MCP 的强依赖。
- 删除 Claude Cowork / Managed Agents 部署配置依赖。
- 删除过重的 30–50 页 initiation report 日常流程。
- 不需要每天生成 DOCX / PPTX；Markdown + CSV 更适合 IDE 工作流。

### 8.3 替换

| 原项目依赖 | 替换方案 |
|---|---|
| CapIQ / FactSet multiples | 手工维护 `valuation_multiples.csv`，来源 Yahoo / Finviz / Koyfin / TIKR / broker notes |
| Daloopa financials | `financials.csv`，从 10-K / 10-Q / 公司 IR 手工或脚本抽取 |
| FactSet consensus | `consensus.csv`，手工录入或从公开来源定期更新 |
| Managed Agent orchestration | IDE 中 prompt 文件 + 本地目录状态 |
| DOCX / PPTX report | Markdown note + CSV tables + optional PDF export |

---

## 9. 最终推荐架构

最适合你的架构是：

```text
Sector Baseline
    ↓
Company Baseline + Thesis
    ↓
Daily Raw Inputs
    ↓
Fact Extraction JSON
    ↓
Market / Sector Context
    ↓
Company Event Analysis
    ↓
Estimate Delta + Thesis Update
    ↓
Morning Note
    ↓
Daily Review
    ↓
Update Thesis / Catalyst / Assumptions
```

核心原则：

1. **不要让 Agent 直接“搜一搜然后写观点”**。先结构化 facts，再判断。
2. **研究底稿本地化**。sector、company、thesis、model assumptions 都应以 Markdown / CSV 存在。
3. **输出要短而可行动**。盘前 note 应该 1 页以内，复盘可以稍长。
4. **每天更新 thesis，而不是每天重写公司研究**。
5. **所有数字必须有来源**；没有来源就标记 `[UNSOURCED]` 或 `[ASSUMPTION]`。
6. **商业数据源缺失时，用人工准备 + 免费数据 + 明确数据质量标记替代**。
7. **通用 Agentic IDE 中优先用文件驱动状态管理**，不要依赖 Anthropic 特定部署形态。