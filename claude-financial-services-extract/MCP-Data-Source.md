# Financial-Services 项目 MCP 数据源深度分析

> 基于项目克隆代码扫描 + 各提供商官方信息交叉验证
> 项目本地路径: `d:\95-Devs\claude-finance\financial-services`

---

## 1. MCP 配置文件分布

项目中共有 **5 个 `.mcp.json` 文件**，但实际只有 3 个包含连接器配置：

| 文件路径 | 连接器数量 | 说明 |
|----------|-----------|------|
| `vertical-plugins/financial-analysis/.mcp.json` | **11 个** | ★ 核心配置，所有数据源集中于此 |
| `partner-built/lseg/.mcp.json` | 1 个 | LSEG 独立 partner plugin（URL 略有不同） |
| `partner-built/spglobal/.mcp.json` | 1 个 | S&P Global 独立 partner plugin（与核心重复） |
| `vertical-plugins/investment-banking/.mcp.json` | 0（空） | 占位文件 |
| `vertical-plugins/private-equity/.mcp.json` | 0（空） | 占位文件 |

> [!IMPORTANT]
> **关键发现**：`equity-research`、`wealth-management`、`fund-admin`、`operations` 这四个垂直插件**没有自己的 `.mcp.json`**。它们通过安装 `financial-analysis` 核心插件来共享数据连接。

---

## 2. 各 Agent 实际绑定的 MCP 工具

通过扫描所有 agent 的系统提示（`agents/*.md` 中的 `tools:` 声明），确认各 agent 实际调用的 MCP 数据源：

| Agent | 绑定的 MCP 工具 | 对应的实际数据源 |
|-------|----------------|-----------------|
| **Model Builder** | `mcp__capiq__*`, `mcp__daloopa__*` | S&P Capital IQ + Daloopa |
| **Earnings Reviewer** | `mcp__factset__*`, `mcp__daloopa__*` | FactSet + Daloopa |
| **Market Researcher** | `mcp__capiq__*`, `mcp__factset__*` | S&P Capital IQ + FactSet |
| **Pitch Agent** | `mcp__capiq__*` | S&P Capital IQ |
| **Meeting Prep** | `mcp__crm__*`, `mcp__capiq__*` | 内部 CRM + S&P Capital IQ |
| **GL Reconciler** | `mcp__internal-gl__*`, `mcp__subledger__*` | 内部总账 + 子账簿（需自行配置） |
| **Month-End Closer** | `mcp__internal-gl__*` | 内部总账（需自行配置） |
| **Valuation Reviewer** | `mcp__portfolio__*` | 内部组合数据（需自行配置） |
| **Statement Auditor** | `mcp__nav__*` | 内部 NAV 数据（需自行配置） |
| **KYC Screener** | `mcp__screening__*` | 内部筛查系统（需自行配置） |

> [!NOTE]
> **实际被 Agent 直接引用的外部商业 MCP 只有 3 个**：S&P Capital IQ (capiq)、FactSet、Daloopa。
> 其余如 `crm`, `internal-gl`, `subledger`, `nav`, `screening`, `portfolio` 都是**占位符**，需要用户指向自己公司的内部系统。

---

## 3. 全部 13 个 MCP 数据源详细分析

### 3.1 核心金融数据类（建模/估值/研报必需）

#### ① Daloopa — 历史财务数据基础设施
| 属性 | 详情 |
|------|------|
| **MCP URL** | `https://mcp.daloopa.com/server/mcp` |
| **提供的数据** | 5,000+ 全球上市公司的结构化历史财务数据（每家公司比其他提供商多 10x 数据点）；每个数据点可追溯至原始 SEC 文件来源 |
| **MCP 工具** | `discover_companies` — 按 ticker/名称搜索公司；`search_series` — 搜索财务指标/科目；`get_values` — 获取基本面数据；`get_stock_prices` — OHLCV 股价数据 |
| **项目中谁用** | `dcf-model`、`comps-analysis`、`model-builder` agent、`earnings-reviewer` agent |
| **用途举例** | 拉取历史财务报表数据用于 DCF 建模、交易倍数计算、季度通胀点追踪 |
| **是否需要订阅** | ✅ **是** |
| **订阅条件** | 提供 Free 计划（有限访问），Standard/Plus 计划需联系销售获取定价，Enterprise 定制方案。**MCP Server 免费使用但需要 Daloopa 账户** |
| **面向对象** | 对冲基金、股票研究分析师、需要高精度可溯源财务数据的机构 |

#### ② S&P Global (Kensho) — Capital IQ 金融数据
| 属性 | 详情 |
|------|------|
| **MCP URL** | `https://kfinance.kensho.com/integrations/mcp` |
| **提供的数据** | S&P Capital IQ 完整数据集：公司财务报表、Compustat 财务数据、市场数据、关键事件、M&A 交易、财报电话会议转录、业务关系、证券标识符 |
| **MCP 工具** | 通过 Kensho LLM-ready API 提供自然语言查询接口 |
| **项目中谁用** | `comps-analysis`（最高优先级数据源）、`pitch-agent`、`model-builder`、`market-researcher`、`meeting-prep` 以及 S&P Global partner plugin 的 tearsheet/earnings-preview/transaction-summary 三个 skill |
| **用途举例** | 可比公司分析中拉取交易倍数、pitch book 制作、财务数据提取 |
| **是否需要订阅** | ✅ **是** |
| **订阅条件** | 需要 **S&P Global LLM-ready API** 订阅（通过 [S&P Global Marketplace](https://marketplace.spglobal.com) 购买），或 **Capital IQ Pro** 订阅。价格未公开，需联系 Kensho 销售（commercial@kensho.com） |
| **面向对象** | 投行、股票研究、企业融资专业人士 |

#### ③ FactSet — 全方位金融数据平台
| 属性 | 详情 |
|------|------|
| **MCP URL** | `https://mcp.factset.com/mcp` |
| **提供的数据** | 9 大数据集：Fundamentals（基本面）、Consensus Estimates（共识预期）、Ownership（持股）、Global M&A（全球并购）、Global Pricing（全球定价）、People（高管）、Events（事件）、Supply Chain（供应链）、Geographic Revenue Exposure（地理收入分布） |
| **项目中谁用** | `comps-analysis`、`earnings-reviewer` agent、`market-researcher` agent、earnings-analysis workflow |
| **用途举例** | 获取共识预期用于财报分析，拉取实际报告数据 vs 预期对比 |
| **是否需要订阅** | ✅ **是** |
| **订阅条件** | 需要 **FactSet 终端订阅**。FactSet 是面向 ~9,000 家机构客户和 237,000+ 用户的企业平台。定价基于模块 + 用户数，**未公开价格**，需联系 FactSet 销售。据行业估算，单用户年费约 $12,000-$25,000+ |
| **面向对象** | 买方资管、卖方分析师、投资研究团队 |

---

### 3.2 新闻/事件/转录类（实时信息流）

#### ④ MT Newswires — 实时金融新闻
| 属性 | 详情 |
|------|------|
| **MCP URL** | `https://vast-mcp.blueskyapi.com/mtnewswires` |
| **提供的数据** | 原创实时金融新闻：每日 2,000+ 条新闻，170+ 类别，1,300+ 美国证券 + 45,000+ 全球公司的 ticker 标注和分类编码，覆盖股票/固收/大宗商品/外汇/全球宏观 |
| **项目中谁用** | 配置在核心 `.mcp.json` 中供所有 skill 按需调用 |
| **用途举例** | 晨会笔记获取最新市场新闻、催化事件追踪、实时 breaking news |
| **是否需要订阅** | ✅ **是** |
| **订阅条件** | 通过 **viaNexus/BlueSky Data Platform** 分发 MCP。需要 MT Newswires 新闻订阅。个人投资者可通过 News CONNECT 订阅（有限时 50% 折扣），机构版定价联系销售。价格未公开（"Pricing available upon request"） |
| **面向对象** | 交易员、财富管理、市场数据应用、算法交易 |

#### ⑤ Aiera — 财报电话会/事件智能
| 属性 | 详情 |
|------|------|
| **MCP URL** | `https://mcp-pub.aiera.com` |
| **提供的数据** | 实时财报电话会转录（实时 + 人工审核版）；AI 生成的事件摘要；SEC 文件（10-K/10-Q/8-K）搜索与检索；事件日历（确认/预估财报日期）；投资者演示文稿和新闻发布；覆盖 60,000+ 年度事件、13,000+ 全球公司 |
| **项目中谁用** | 配置在核心 `.mcp.json` 中 |
| **用途举例** | earnings-analysis 中读取完整财报电话会转录、提取管理层指引和情绪 |
| **是否需要订阅** | ✅ **是** |
| **订阅条件** | 需要 **Aiera 平台订阅**。Aiera 是面向机构投资者的 AI 金融研究平台，由 Wall Street 研究机构联盟支持。定价需要 "Request a Demo"，**未公开价格**，企业定制方案 |
| **面向对象** | 买方/卖方分析师、机构投资者 |

---

### 3.3 信用/风险类

#### ⑥ Moody's — 信用评级与风险数据
| 属性 | 详情 |
|------|------|
| **MCP URL** | `https://api.moodys.com/genai-ready-data/m1/mcp` |
| **提供的数据** | GenAI-ready 信用数据：信用评级、研究报告、全球 6 亿+ 公共和私有实体的公司数据、所有权结构、财务报表 |
| **项目中谁用** | 配置在核心 `.mcp.json` 中 |
| **用途举例** | 信用评估、贷款审批、KYC 尽调中的实体风险评估 |
| **是否需要订阅** | ✅ **是** |
| **订阅条件** | 需要 **Moody's GenAI-ready data** 订阅。Moody's 提供 Smart APIs 和 MCP Server 作为 AI 数据接入方式。定价为企业级方案，需联系 Moody's 销售 |
| **面向对象** | 银行、保险、买方、企业 |

---

### 3.4 固定收益/衍生品/宏观类（Partner Plugin）

#### ⑦ LSEG — 伦敦证券交易所集团金融分析
| 属性 | 详情 |
|------|------|
| **MCP URL** | `https://api.analytics.lseg.com/lfa/mcp`（核心）/ `..../lfa/mcp/server-cl`（partner） |
| **提供的数据** | 完整的 26 个工具覆盖：债券定价（bond_price, bond_future_price）、外汇定价（fx_spot, fx_forward）、利率曲线（interest_rate_curve, inflation_curve, credit_curve）、掉期（ir_swap）、期权（option_value + Greeks）、波动率曲面（FX + 股票 implied vol）、IBES 分析师共识预期、公司基本面、历史股价、宏观经济指标、YieldBook 固收分析 |
| **项目中独立 plugin** | LSEG partner plugin 包含 8 个命令 + 8 个 skill：债券相对价值、FX carry trade、股票研究、掉期曲线策略、期权波动率、固收组合、宏观利率监控、国债期货基差 |
| **是否需要订阅** | ✅ **是** |
| **订阅条件** | 需要 **LSEG MCP Server 访问凭证 + LSEG 数据权限**（data entitlements）。LSEG（前 Refinitiv/路透）是机构级数据平台，定价为企业级协议，需联系 LSEG 销售 |
| **面向对象** | 固收交易员、宏观策略师、衍生品定价、组合管理 |

---

### 3.5 私募/另类投资类

#### ⑧ PitchBook — PE/VC 交易数据
| 属性 | 详情 |
|------|------|
| **MCP URL** | `https://premium.mcp.pitchbook.com/mcp` |
| **提供的数据** | 私募、风投、M&A 交易数据；公司融资历史、估值、投资人关系；基金募集数据；有限合伙人（LP）数据 |
| **项目中谁用** | 配置在核心 `.mcp.json` 中，`initiating-coverage` skill 引用 PitchBook 作为融资历史数据源 |
| **是否需要订阅** | ✅ **是** |
| **订阅条件** | PitchBook（Morningstar 全资子公司）不公开定价。通过销售团队报价，基于用户数 + 数据模块 + 合同期限。**参考价格**：单用户 $12,000-$40,000/年；3 用户 $18,000-$32,000/年；10 用户 ~$70,000/年 |
| **面向对象** | PE/VC 基金、投行、企业战略发展 |

#### ⑨ Chronograph — 私募基金组合监控
| 属性 | 详情 |
|------|------|
| **MCP URL** | `https://ai.chronograph.pe/mcp` |
| **提供的数据** | 机构 PE/VC 投资者的私有组合数据：基金业绩、底层公司指标、敞口分析。用于自然语言查询私人投资组合 |
| **项目中谁用** | 配置在核心 `.mcp.json` 中 |
| **用途举例** | 组合审查、LP 报告准备、管理人比较、底层组合公司敞口分析 |
| **是否需要订阅** | ✅ **是（双重要求）** |
| **订阅条件** | 需要：(1) **Chronograph 客户**（已上传组合数据到 Chronograph 平台）+ (2) **Claude 付费订阅**（Pro/Max/Team/Enterprise）。Chronograph 面向世界最大的 PE/VC 机构投资者，定价需联系销售（info@chronograph.pe） |
| **面向对象** | 机构 LP、GP、PE/VC 基金 |

---

### 3.6 基础设施/文档类

#### ⑩ Egnyte — 企业文档管理
| 属性 | 详情 |
|------|------|
| **MCP URL** | `https://mcp-server.egnyte.com/mcp` |
| **提供的数据** | 企业文档存储中的文件和内容：文件搜索、读取、元数据。用于从公司内部文档库中检索相关材料（CIM、备忘录、合同等） |
| **项目中谁用** | 配置在核心 `.mcp.json` 中 |
| **用途举例** | 在准备 pitch book 或尽调时搜索公司内部文档库中的历史材料 |
| **是否需要订阅** | ✅ **是** |
| **订阅条件** | 需要 **Egnyte 订阅 + AI/Copilot 插件**（MCP 功能是 AI 插件的一部分）。Egnyte 定价：Business $20/用户/月、Enterprise Lite $38/月、Elite $46/月。MCP Server 作为托管服务包含在订阅中 |
| **面向对象** | 金融机构的内部文档管理 |

#### ⑪ Morningstar — 投资研究数据
| 属性 | 详情 |
|------|------|
| **MCP URL** | `https://mcp.morningstar.com/mcp` |
| **提供的数据** | 市值、评级、公允价值估计、财务比率等 Morningstar 数据点；基金/股票/ETF 研究文章和分析报告 |
| **项目中谁用** | 配置在核心 `.mcp.json` 中 |
| **是否需要订阅** | ✅ **是** |
| **订阅条件** | MCP Server 本身免费，但需要 **Morningstar 账户 + API 访问权限**，可能涉及不同的定价层级。需联系 Morningstar 获取认证 token 和专用端点 |
| **面向对象** | 基金分析师、财富管理 |

---

## 4. 综合对比总览

| # | MCP 提供商 | 数据类别 | 项目中被 Agent 直接调用 | 订阅要求 | 参考价格区间 | 个人可用性 |
|---|-----------|---------|:-----:|---------|-----------|:----------:|
| 1 | **Daloopa** | 历史财务数据 | ✅ model-builder, earnings-reviewer | Daloopa 账户 | Free tier 有限 → 联系销售 | ⚠️ 有限 |
| 2 | **S&P Global (Kensho)** | Capital IQ 全量金融数据 | ✅ pitch-agent, model-builder, market-researcher, meeting-prep | Capital IQ Pro 或 LLM-ready API 订阅 | 企业级，未公开 | ❌ |
| 3 | **FactSet** | 基本面/预期/M&A/定价等 9 大数据集 | ✅ earnings-reviewer, market-researcher | FactSet 终端订阅 | ~$12,000+/用户/年 | ❌ |
| 4 | **MT Newswires** | 实时金融新闻 | 间接 | MT Newswires 新闻订阅 | 联系销售 | ⚠️ 个人版可用 |
| 5 | **Aiera** | 财报电话会转录/SEC 文件/事件 | 间接 | Aiera 平台订阅 | 企业级，联系 Demo | ❌ |
| 6 | **Moody's** | 信用评级/风险/实体数据 | 间接 | Moody's GenAI data 订阅 | 企业级，未公开 | ❌ |
| 7 | **LSEG** | 固收/FX/衍生品/宏观 | 间接 | LSEG 数据权限 + MCP 凭证 | 企业级，未公开 | ❌ |
| 8 | **PitchBook** | PE/VC 交易/基金/公司 | 间接 | PitchBook 订阅 | $12,000-$70,000/年 | ❌ |
| 9 | **Chronograph** | 私募组合监控 | 间接 | Chronograph 客户 + Claude 付费 | 企业级，联系销售 | ❌ |
| 10 | **Egnyte** | 企业文档存储 | 间接 | Egnyte + AI 插件 | $20-$46/用户/月 | ⚠️ 可行 |
| 11 | **Morningstar** | 投资研究/评级/基金数据 | 间接 | Morningstar 账户 + API | MCP 免费但 API 可能收费 | ⚠️ 可能 |

---

## 5. 关键结论

### 5.1 全部都需要订阅

> [!CAUTION]
> **所有 11 个 MCP 数据源都需要各自提供商的订阅或 API Key。** 没有任何一个是完全免费开放的。

### 5.2 三级可达性分类

```mermaid
graph LR
    subgraph "🔴 纯机构级 — 个人基本无法获取"
        A["S&P Global Capital IQ"]
        B["FactSet"]
        C["Aiera"]
        D["Moody's"]
        E["LSEG"]
        F["PitchBook"]
        G["Chronograph"]
    end

    subgraph "🟡 可能可用 — 有 Free Tier 或个人版"
        H["Daloopa (Free tier)"]
        I["MT Newswires (个人版)"]
        J["Morningstar (MCP 免费)"]
    end

    subgraph "🟢 相对易获取"
        K["Egnyte ($20/月起)"]
    end
```

### 5.3 项目没有 MCP 仍可运行

项目的 skill 文件中大量出现这样的模式：
```
FIRST: Check for MCP data sources — If S&P Kensho MCP, FactSet MCP, 
or Daloopa MCP are available, use them exclusively...
```

以及 fallback 逻辑：
```
otherwise Bloomberg, SEC filings
```

这意味着**即使没有任何 MCP 订阅，所有 skill 仍然可以工作**——只是 Claude 会降级到使用公开信息（SEC 文件、公司 IR 页面等）或提示用户手动提供数据，数据精度和自动化程度会大幅下降。

### 5.4 占位符 MCP 列表

以下 MCP 名称出现在 agent `tools:` 声明中但**不在任何 `.mcp.json` 中配置**，它们是需要用户自行配置指向内部系统的占位符：

| MCP 名称 | Agent | 预期连接 |
|----------|-------|---------|
| `mcp__crm__*` | Meeting Prep | 公司内部 CRM 系统 |
| `mcp__internal-gl__*` | GL Reconciler, Month-End Closer | 公司内部总账系统 |
| `mcp__subledger__*` | GL Reconciler | 公司子账簿系统 |
| `mcp__portfolio__*` | Valuation Reviewer | 组合管理系统 |
| `mcp__nav__*` | Statement Auditor | NAV 计算系统 |
| `mcp__screening__*` | KYC Screener | 合规筛查系统 |

### 5.5 最常被引用的 Top 3 数据源

基于代码库中的引用频次和 agent 绑定统计：

1. **S&P Capital IQ (Kensho)** — 4 个 agent 直接绑定，`comps-analysis` 中优先级最高
2. **Daloopa** — 3 个 agent 直接绑定，历史财务数据的首选
3. **FactSet** — 3 个 agent 直接绑定，共识预期和报告数据的首选
