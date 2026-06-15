# Financial Research Agent Notes

这个仓库是一组关于 **AI 辅助金融研究工作流** 的文档集合，主要围绕两个方向：

1. 拆解 Anthropic 开源项目 `claude-financial-services` 中可复用的金融研究 Agent 方法论。
2. 基于这些方法论，构思一个面向个人投资者的 **单 ticker 叙事 / 催化剂驱动研究框架**。

当前仓库以 Markdown 文档为主，不是一个已经完成的软件产品，也不包含可直接运行的交易或投研系统。

---

## 仓库内容概览

```text
.
├── claude-financial-services-extract/
│   ├── framework-extraction-gpt55.md
│   ├── MCP-Data-Source.md
│   └── Project-Structure.md
│
└── researcher/
    ├── FRAMEWORK.md
    ├── LAYER-FACTORS.md
    └── REQUIREMENTS.md
```

---

## 1. `claude-financial-services-extract/`

这个目录中的文档用于拆解、分析和提取 Anthropic 开源项目 **`claude-financial-services` / `financial-services`** 的内容。

重点不是复刻原项目的 Claude Cowork Plugin 或 Managed Agents 部署方式，而是提取其中对个人研究工作流有价值的部分：

- 金融研究 Agent 的任务拆分方式
- Equity Research 相关 skills 的方法论
- `morning-note`、`model-update`、`thesis-tracker`、`sector-overview` 等模块的可复用逻辑
- MCP 数据源的配置、依赖和可替代方案
- 如何将机构级工作流改造成通用 Agentic IDE 可运行的文件驱动流程

### 主要文档

#### `Project-Structure.md`

分析原始 `financial-services` 仓库的整体结构，包括：

- Agent Plugins、Vertical Plugins、Partner Plugins 的分层关系
- Skills、Commands、MCP Connectors 的组织方式
- `thesis-tracker` 的实现本质：纯 Markdown prompt workflow
- Equity Research 插件中的核心技能列表

适合先读，用来理解原项目到底是什么。

#### `MCP-Data-Source.md`

分析原项目中 MCP 数据源的配置与实际用途，包括：

- Daloopa、S&P Capital IQ、FactSet、Aiera、LSEG、PitchBook 等数据源
- 哪些 MCP 被 Agent 直接引用，哪些只是占位符
- 这些数据源的订阅要求、个人可达性和替代方案
- 没有商业 MCP 时，如何降级到公开数据和手工输入

适合用于评估：原项目的数据依赖是否适合个人投资者复用。

#### `framework-extraction-gpt55.md`

从原项目中提取一个更适合个人使用的研究框架，重点包括：

- 每日盘前调研 / 盘后复盘的流程拆解
- Coverage Base、Daily Review、Pre-market Research 的分层设计
- Fact Extraction、Market Context、Company Event Analysis、Thesis Update 等步骤
- 如何用 Markdown / CSV 取代机构级商业数据源

适合用于理解：如何把机构研究 Agent 方法论改造成本地文件驱动的研究工作流。

---

## 2. `researcher/`

这个目录是一个新的研究系统构思，主题是：

> 面向用户已选定美股单一标的的叙事驱动、事件驱动、催化剂驱动研究框架。

它关注的不是选股，也不是完整财务建模，而是回答：

- 这只股票当前的主流多空叙事是什么？
- 哪些主题正在支撑或削弱这个叙事？
- 最近事件是否验证了原 thesis？
- 未来哪些 catalyst 会继续验证或推翻 thesis？
- 如何用本地 Markdown 文件和 git 记录研究判断的演化？

### 主要文档

#### `FRAMEWORK.md`

早期完整框架设计稿，定义了一个按需触发的 **Research Session** 工作流。

主要内容包括：

- 单 ticker 研究的适用场景和边界
- Narrative、Theme、Catalyst、Event、Sentiment、Technical 六层结构
- `thesis.md` 作为中央文件的设计
- 每次 Research Session 的 7 步流程
- 文件结构、命名规范、git 协同方式
- MSFT 示例 thesis

适合用于了解整个系统的最初完整设想。

#### `LAYER-FACTORS.md`

定义每个分析层需要追踪的 factors 和判定标准。

当前覆盖：

- Macro
- Theme
- Narrative
- Event
- Catalyst
- Calendar

并明确暂缓：

- Sentiment
- Technical

适合用于后续编写 prompt、模板和 `thesis.md` schema。

#### `REQUIREMENTS.md`

开发需求的 single source of truth。

它将早期框架收敛成更可执行的 v1 范围，包括：

- v1 优先开发哪些 layer
- 哪些 layer 暂缓
- Source / Annotation / Thesis 三层数据架构
- source frontmatter 规范
- annotation 文件规范
- session 工作流
- v1 与 v2 的边界
- 分阶段开发建议

适合作为后续真正实现系统时的主参考文档。

---

## 两个目录之间的关系

可以把这个仓库理解为两层：

```text
claude-financial-services-extract/
    ↓ 提取方法论、任务拆分、数据源经验

researcher/
    ↓ 基于上述经验，重新设计个人可用的单 ticker 研究框架
```

前者偏 **项目拆解与方法论提取**，后者偏 **新系统设计与需求定义**。

---

## 推荐阅读顺序

如果你是第一次打开这个仓库，建议按以下顺序阅读：

1. `claude-financial-services-extract/Project-Structure.md`
2. `claude-financial-services-extract/MCP-Data-Source.md`
3. `claude-financial-services-extract/framework-extraction-gpt55.md`
4. `researcher/FRAMEWORK.md`
5. `researcher/LAYER-FACTORS.md`
6. `researcher/REQUIREMENTS.md`

如果你只关心最终要做什么，可以直接从 `researcher/REQUIREMENTS.md` 开始。

---

## 适用场景

这些文档适合以下用途：

- 学习如何把金融研究流程拆解成 AI Agent 可执行的步骤
- 研究 Anthropic `financial-services` 项目的结构和方法论
- 设计个人投资研究中的 `thesis` / `catalyst` / `narrative` 管理方式
- 在 Cline、Cursor、Claude Code、Continue、Aider 等 Agentic IDE 中构建文件驱动研究流程
- 用 Markdown + git 记录研究判断的演化

---

## 不适用场景

这些文档不适合直接用于：

- 高频交易或日内交易
- 自动下单系统
- 完整机构级财务建模
- 需要 Bloomberg、FactSet、Capital IQ 等商业终端实时数据的流程
- 无人工 review 的自动投资决策

---

## 当前状态

当前仓库处于 **文档整理 / 框架设计阶段**。

已经完成：

- 原始开源项目结构分析
- MCP 数据源分析
- 可复用金融研究 workflow 提取
- 单 ticker narrative research framework 初步设计
- v1 需求边界定义

尚未完成：

- prompts 模板落地
- ticker 示例目录
- source / annotation / thesis 文件样例
- 自动化脚本
- Sentiment / Technical 数据源可行性分析

---

## Attribution

本仓库中的部分分析基于 Anthropic 开源项目：

- GitHub: <https://github.com/anthropics/financial-services>

原项目采用 Apache 2.0 License。本文档不是 Anthropic 官方项目，也不代表 Anthropic 立场。

---

## Disclaimer

本仓库内容仅用于研究、学习和工作流设计讨论，不构成投资建议、交易建议或任何形式的金融顾问服务。

任何投资决策都应由使用者自行判断，并承担相应风险。