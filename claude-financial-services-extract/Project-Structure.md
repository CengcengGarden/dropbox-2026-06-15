# Anthropic Financial-Services 项目架构分析

> 仓库地址：https://github.com/anthropics/financial-services
> ⭐ ~9.5k Stars | Apache 2.0 License

## 1. 项目定位

这是 Anthropic 官方发布的**金融行业 AI Agent 参考实现**，覆盖投行、股票研究、私募、财富管理、基金管理和运营等六大金融垂直领域。

**核心理念：** 纯文件驱动（Markdown + JSON），无构建步骤。所有 Agent 能力通过 **Skills（技能）**、**Commands（斜杠命令）** 和 **MCP Connectors（数据连接器）** 组装而成。

**两种部署方式（同一套源代码）：**
1. **Claude Cowork Plugin** — 在 Claude 的 Cowork 界面直接安装使用
2. **Claude Managed Agents API** — 通过 `/v1/agents` API 无头部署到自有工作流引擎

---

## 2. 整体架构

```mermaid
graph TB
    subgraph "仓库顶层结构"
        A["plugins/"] --> A1["agent-plugins/"]
        A --> A2["vertical-plugins/"]
        A --> A3["partner-built/"]
        B["managed-agent-cookbooks/"]
        C["scripts/"]
        D["claude-for-msft-365-install/"]
    end

    subgraph "Agent Plugins (10 个独立 Agent)"
        A1 --> AP1["pitch-agent"]
        A1 --> AP2["market-researcher"]
        A1 --> AP3["earnings-reviewer"]
        A1 --> AP4["model-builder"]
        A1 --> AP5["meeting-prep-agent"]
        A1 --> AP6["gl-reconciler"]
        A1 --> AP7["month-end-closer"]
        A1 --> AP8["statement-auditor"]
        A1 --> AP9["valuation-reviewer"]
        A1 --> AP10["kyc-screener"]
    end

    subgraph "Vertical Plugins (7 个垂直领域)"
        A2 --> VP1["financial-analysis ★ 核心"]
        A2 --> VP2["equity-research"]
        A2 --> VP3["investment-banking"]
        A2 --> VP4["private-equity"]
        A2 --> VP5["wealth-management"]
        A2 --> VP6["fund-admin"]
        A2 --> VP7["operations"]
    end

    subgraph "Partner Plugins"
        A3 --> PP1["LSEG"]
        A3 --> PP2["S&P Global"]
    end
```

### 2.1 四层架构模型

| 层级 | 是什么 | 存放位置 |
|------|--------|----------|
| **Agents** | 端到端工作流 Agent，自包含（内置所需 skills） | `plugins/agent-plugins/<slug>/` |
| **Skills** | 领域知识 + 步骤化方法论，Claude 自动触发 | `plugins/vertical-plugins/<vertical>/skills/`（源）→ agent 中打包副本 |
| **Commands** | 斜杠命令，用户显式触发（`/comps`, `/thesis` 等） | `plugins/vertical-plugins/<vertical>/commands/` |
| **Connectors** | MCP Server，连接外部数据源 | `plugins/vertical-plugins/financial-analysis/.mcp.json` |

### 2.2 每个 Plugin 的内部结构

```
<plugin>/
├── .claude-plugin/
│   └── plugin.json          # 插件元数据（name, version, description）
├── commands/
│   └── *.md                 # 斜杠命令定义
├── hooks/
│   └── hooks.json           # 钩子配置（目前为空数组 []）
├── skills/
│   └── <skill-name>/
│       └── SKILL.md         # 技能定义（Markdown，核心逻辑所在）
└── .mcp.json                # MCP 数据连接器配置（仅 financial-analysis 有）
```

---

## 3. 数据连接层 — 11 个 MCP 集成

所有数据连接器**集中在 `financial-analysis` 核心插件**中，其他插件共享使用：

| Provider | MCP URL | 数据类型 |
|----------|---------|----------|
| **Daloopa** | `https://mcp.daloopa.com/server/mcp` | 财务数据自动提取 |
| **Morningstar** | `https://mcp.morningstar.com/mcp` | 基金/股票评级与研究 |
| **S&P Global** | `https://kfinance.kensho.com/integrations/mcp` | Capital IQ 金融数据 |
| **FactSet** | `https://mcp.factset.com/mcp` | 金融市场数据终端 |
| **Moody's** | `https://api.moodys.com/genai-ready-data/m1/mcp` | 信用评级与风险数据 |
| **MT Newswires** | `https://vast-mcp.blueskyapi.com/mtnewswires` | 实时金融新闻 |
| **Aiera** | `https://mcp-pub.aiera.com` | 财报电话会议/事件转录 |
| **LSEG** | `https://api.analytics.lseg.com/lfa/mcp` | 债券、外汇、衍生品数据 |
| **PitchBook** | `https://premium.mcp.pitchbook.com/mcp` | PE/VC 交易数据 |
| **Chronograph** | `https://ai.chronograph.pe/mcp` | PE 基金管理数据 |
| **Egnyte** | `https://mcp-server.egnyte.com/mcp` | 企业文档存储 |

> [!NOTE]
> 这些 MCP 服务均需要对应提供商的订阅或 API Key。

---

## 4. Thesis-Tracker 深度解析 🔍

### 4.1 实现本质

> **Thesis-tracker 不是传统意义上的"代码实现"，而是一套纯 Markdown 定义的 Prompt Engineering 工作流。**

整个 thesis-tracker 功能仅由 **两个文件** 构成：

| 文件 | 路径 | 作用 |
|------|------|------|
| `SKILL.md` | `plugins/vertical-plugins/equity-research/skills/thesis-tracker/SKILL.md` | 核心逻辑：定义 Claude 处理投资论点的完整方法论 |
| `thesis.md` | `plugins/vertical-plugins/equity-research/commands/thesis.md` | 入口命令：`/thesis [ticker]`，加载 SKILL.md |

### 4.2 触发方式

**显式触发（Command）：**
```
/thesis AAPL
```
命令文件 `thesis.md` 内容非常简单：
```yaml
---
description: Create or update an investment thesis
argument-hint: "[company ticker]"
---
Load the `thesis-tracker` skill to create a new thesis or update an existing one with new data points.
If a ticker is provided, use it. Otherwise ask the user which position to review.
```

**隐式触发（Skill auto-trigger）：**
SKILL.md 的 description 中定义了自然语言触发条件：
- "update thesis for [company]"
- "is my thesis still intact"
- "thesis check"
- "add data point to [company]"
- "review my positions"

### 4.3 完整工作流（5 步）

```mermaid
flowchart TD
    A["Step 1: 定义/加载 Thesis"] --> B["Step 2: 更新日志"]
    B --> C["Step 3: Thesis 记分卡"]
    C --> D["Step 4: 催化剂日历"]
    D --> E["Step 5: 输出"]

    A1["新论点：公司/仓位/核心论点/\n支撑支柱/风险/催化剂/\n目标价/止损触发"] --> A
    A2["已有论点：用户提供\n新数据点或发展"] --> A

    style A fill:#1e3a5f,color:#fff
    style B fill:#2d5a87,color:#fff
    style C fill:#3d7ab0,color:#fff
    style D fill:#4d9ad8,color:#fff
    style E fill:#5dbaff,color:#000
```

#### Step 1: Define or Load Thesis
**创建新论点**时需要 7 个要素：
- **Company** — 公司名 + 股票代码
- **Position** — Long 或 Short
- **Thesis statement** — 1-2 句核心投资论点
- **Key pillars** — 3-5 个支撑论点的论据
- **Key risks** — 3-5 个可能推翻论点的风险
- **Catalysts** — 即将发生的催化事件（财报、产品发布、监管决定）
- **Target price / valuation** + **Stop-loss trigger**

**更新已有论点**时，要求用户提供新的数据点或市场发展。

#### Step 2: Update Log
为每个新数据点记录：
- **Date** — 发生时间
- **Data point** — 变化内容（业绩超预期、管理层变动、竞争对手行动等）
- **Thesis impact** — 强化/弱化/中和了哪个支柱？
- **Action** — 无变化 / 加仓 / 减仓 / 清仓
- **Updated conviction** — High / Medium / Low

#### Step 3: Thesis Scorecard（记分卡）
维护一个动态更新的矩阵：

| Pillar | Original Expectation | Current Status | Trend |
|--------|---------------------|----------------|-------|
| Revenue growth >20% | On track | Q3 was 22% | Stable |
| Margin expansion | Behind | Margins flat YoY | Concerning |
| New product launch | Pending | Delayed to Q2 | Watch |

#### Step 4: Catalyst Calendar
跟踪即将到来的催化事件及其预期影响。

#### Step 5: Output
生成适用于多种场景的报告：
- 晨会讨论
- 组合审查
- 风险委员会汇报

### 4.4 数据来源分析 ⚡

> [!IMPORTANT]
> **Thesis-tracker 本身不直接连接任何数据源。** 它是一个"方法论框架"，数据通过以下三条路径流入：

```mermaid
flowchart LR
    subgraph "数据来源"
        U["👤 用户输入"]
        MCP["🔌 MCP Connectors\n(11个金融数据源)"]
        SK["📄 其他 Skills\n(earnings-analysis,\nmodel-update 等)"]
    end

    subgraph "Thesis Tracker"
        TT["thesis-tracker\nSKILL.md"]
    end

    U -->|"直接对话提供\n论点、判断、数据点"| TT
    MCP -->|"Claude 自动调用\n获取财务数据/新闻"| TT
    SK -->|"交叉引用\n其他 skill 的输出"| TT
```

**路径 1：用户直接输入**
- 核心投资论点、判断、仓位信息
- 手动更新的数据点（"AAPL Q3 营收超预期 5%"）
- 信念等级调整

**路径 2：MCP Connectors（间接）**
- 当 Claude 需要验证论点时，会自动调用 `financial-analysis` 中配置的 MCP 服务器
- 例如通过 **Daloopa** 获取最新财务数据、**MT Newswires / Aiera** 获取新闻和财报电话会转录
- 这些 MCP 连接在同一个 Claude 会话中全局可用

**路径 3：其他 Skills 的输出（协同）**
- `earnings-analysis` 的财报分析结果可以直接喂入论点更新
- `model-update` 更新的财务模型数据
- `morning-note` 中的市场动态
- `catalyst-calendar` 中的催化事件跟踪

**路径 4：跨会话持久化**
- SKILL.md 明确要求"Store thesis data in a structured format so it can be referenced across sessions"
- 依赖 Claude 的会话记忆 / 项目知识库来持久化论点数据

### 4.5 设计理念总结

| 特征 | 说明 |
|------|------|
| **无代码** | 纯 Markdown prompt，无 Python/JS 逻辑 |
| **可证伪性原则** | "A thesis should be falsifiable — if nothing could disprove it, it's not a thesis" |
| **双向追踪** | 同等力度跟踪确认和否定证据 |
| **定期审查** | 至少每季度一次，即使没有重大变化 |
| **多仓位支持** | 支持全组合论点审查 |

---

## 5. Equity-Research 插件完整技能列表

| Skill | 命令 | 功能 |
|-------|------|------|
| earnings-analysis | `/earnings` | 财报后季度更新报告 |
| earnings-preview | `/earnings-preview` | 财报前情景分析 |
| initiating-coverage | `/initiate` | 机构级首次覆盖报告 |
| model-update | `/model-update` | 用新数据更新财务模型 |
| morning-note | `/morning-note` | 晨会笔记和交易想法 |
| sector-overview | `/sector` | 行业全景和主题报告 |
| **thesis-tracker** | **`/thesis`** | **维护和更新投资论点** |
| catalyst-calendar | `/catalysts` | 跟踪覆盖范围内的催化事件 |
| idea-generation | `/screen` | 股票筛选和想法挖掘 |

---

## 6. 关键洞察

> [!TIP]
> **这个项目的本质是"金融分析师的方法论模板库"。** 它不是一个传统的软件应用，而是将金融行业 best practice 编码为 Claude 能理解和执行的 Markdown 指令集。真正的"运行时"是 Claude 本身。

1. **没有传统意义上的"后端"** — 所有逻辑都嵌入在 Markdown 文件中，由 Claude 的推理能力来"执行"
2. **MCP 是数据桥梁** — 11 个金融数据 MCP Server 提供实时市场数据，但需要各自的商业订阅
3. **高度可定制** — 用户可以直接编辑 Markdown 文件来调整工作流、术语和输出格式
4. **Skills 同步机制** — `scripts/sync-agent-skills.py` 负责从 vertical-plugins（源）同步到 agent-plugins（副本），确保一致性
