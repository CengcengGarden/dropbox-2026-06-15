# Single-Ticker Narrative Research System — Development Requirements


本文档是开发需求的单一可信来源（single source of truth）。
设计细节在 `LAYER-FACTORS.md` 与 `FRAMEWORK.md`，本文档只定义"做什么、为什么、怎么分阶段做"。

---

## 1. 开发目的

为个人投资者构建一套**单 ticker 叙事驱动**的研究工作流系统，运行在通用 Agentic IDE 中，
以**按需触发**的"Research Session"为单位，针对**美股标的**做事件驱动的深度调研。

**核心特征**：
- 范围：用户已选定的单一 ticker，无需选股
- 频率：按需触发（财报、重大公告、大幅波动、主动检视），非每日
- 主轴：叙事 / 主题 / 催化剂 / 事件，弱化财务建模
- 工具：通用 Agentic IDE（不绑定特定 IDE 功能），AI 模型由用户配置
- 存储：本地 markdown 文件 + git 跟踪

---

## 2. 分析框架：8 个 Layer

### 2.1 Layer 定义

| # | Layer | 定义 | 时间方向 |
|---|-------|------|---------|
| 1 | **Macro** | 宏观环境对该 ticker 的影响 | 持续 |
| 2 | **Theme** | 该 ticker 挂靠的中长期主题及其生命周期 | 中长期 |
| 3 | **Narrative** | 市场对该 ticker 的多空叙事，含可验证的具体声明 | 持续 |
| 4 | **Event** (Post) | 已发生的事件及其对 narrative 的影响 | 后视 |
| 5 | **Catalyst** (Forward) | 未来会验证或推翻 narrative 的具体事件 | 前瞻 |
| 6 | **Sentiment** | 市场定位、情绪温度、拥挤度 | 当下 |
| 7 | **Technical** | 关键价位、趋势、量价 | 短期 |
| 8 | **Calendar** | 操作型日历（Catalyst 的超集） | 前瞻 |

### 2.2 分析流向（自上而下）

```
                        Macro
                          │
                          ▼
                        Theme ◄────────┐
                          │            │
                          ▼            │ (theme exhaustion 是
                      Narrative ◄──────┘  narrative 弱化的原因)
                       ▲   ▲
                       │   │
               Event ──┘   └── Catalyst
              (验证)            (测试)
                                   │
                                   ▼
                              Calendar (操作型超集，Catalyst ⊂ Calendar)
                                   │
                       ┌───────────┴───────────┐
                       │                       │
                  Sentiment                Technical
                  (赔率)                   (时机/失效)
```

### 2.3 跨层关系

| 关系 | 含义 | 实现机制 |
|------|------|---------|
| **Macro → Theme** | 宏观 regime 决定 theme 是否有 tailwind | Theme 层引用 Macro 层的关键变量 |
| **Theme → Narrative** | Theme 给 narrative 提供风口或逆风 | Narrative 在判断 strength 时参考 Theme phase |
| **Narrative ↔ Event** | Event 验证或反驳 narrative 的 embedded claims | Event 字段 `Targets which claim` 反向链接 |
| **Narrative ↔ Catalyst** | Catalyst 是 narrative 的"未来测试" | Catalyst 字段 `Targets which claim` 反向链接 |
| **Catalyst ⊂ Calendar** | Catalyst 是有 narrative 含义的 Calendar items | Calendar 字段 `Linked catalyst` 引用 |
| **Sentiment + Technical** | 不直接判断对错，调整赔率与时机 | 与失效条件挂钩 |

### 2.4 关键设计：Embedded Claims

**Narrative 中的 testable claims** 是跨层关联的枢纽。例如：
- Bull narrative 包含 (C1) "Azure growth ≥35% in next 4 quarters"
- Event 层中"Azure +40%"标记 `Targets: C1` 表示验证 C1
- Catalyst 层中"Q4 earnings"标记 `Targets: C1` 表示该催化剂会再次测试 C1

这套机制确保 Event/Catalyst 不是孤立的列表，而是与 narrative 形成可追踪的因果链。

---

## 3. 开发优先级

### 3.1 优先开发（v1 目标）

**Theme → Narrative → Event → Catalyst → Calendar**（5 个 layer）

理由：这 5 层覆盖了"叙事驱动研究"的最小闭环，且不依赖外部专业数据源。

### 3.2 简化范围

**Macro 层瘦身**：仅保留"ticker-specific macro sensitivity"，删除全市场 regime 判断
- 保留：USD 敞口、利率敏感度、相对 SPX 的 beta 等 ticker 特定的宏观依赖
- 删除：Fed regime、Risk regime、Liquidity regime 的独立分类

理由：通用宏观判断对单 ticker 决策的边际价值低，且维护成本高。
ticker-specific 的宏观敏感度才是 actionable insight。

### 3.3 暂缓开发

**Sentiment 与 Technical 暂缓**

阻塞原因：依赖外部数据源
- Sentiment 需要：short interest、options flow、13F 持仓变化、insider transactions、retail sentiment
- Technical 需要：技术指标的可靠获取方式（手算 / 截图 / API）

启动条件：完成 data source 可行性分析，明确：
1. 哪些数据可免费/低成本获取
2. 通过什么方式（手动摘录 / API 脚本 / 浏览器插件）
3. 录入到本框架的格式

完成可行性分析后，会有 v2 版本补入这两层。

### 3.4 优先级一览表

| Layer | v1 状态 | 备注 |
|-------|---------|------|
| Macro | 简化 | 仅 ticker-specific sensitivity |
| Theme | 优先 | 完整开发 |
| Narrative | 优先 | 完整开发，含 embedded claims |
| Event | 优先 | 完整开发 |
| Catalyst | 优先 | 完整开发 |
| Sentiment | 暂缓 | 等 data source 分析 |
| Technical | 暂缓 | 等 data source 分析 |
| Calendar | 优先 | 完整开发，独立文件 |

---

## 4. 数据架构：3 层

```
┌──────────────────────────────────────────────────────────┐
│  Layer 1: Source (raw)                                    │
│  原始素材 markdown 化，几乎不带分析                          │
│  目录: tickers/{TICKER}/sources/                          │
│  产生者: 用户（手动 / 工具）                                 │
└──────────────────────────────────────────────────────────┘
                          │
                          │ (LLM 入库分析，按 session 批量)
                          ▼
┌──────────────────────────────────────────────────────────┐
│  Layer 2: Annotation (入库层)                              │
│  LLM 对每个 source 的分类、关联、判断                        │
│  目录: tickers/{TICKER}/annotations/                      │
│  产生者: LLM（首次入库时，每个 source 一个伴生文件）             │
└──────────────────────────────────────────────────────────┘
                          │
                          │ (session 时综合)
                          ▼
┌──────────────────────────────────────────────────────────┐
│  Layer 3: Thesis (distilled)                              │
│  综合判断的投资论点，6 layer 结构                            │
│  文件: tickers/{TICKER}/thesis.md, calendar.md            │
│  产生者: LLM + 用户共同维护                                 │
└──────────────────────────────────────────────────────────┘
```

### 4.1 三层职责边界

| 层 | 包含什么 | 不包含什么 |
|----|---------|-----------|
| Source | 原始内容 + URL + 时间戳 | 任何分析、分类、判断 |
| Annotation | 分类、关联、判断 | 原始内容（只引用 source） |
| Thesis | 综合判断、我方观点 | 单条素材的细节 |

### 4.2 Source 层规范

**Frontmatter 极简**（仅 3 个字段）：

```markdown
---
url: https://www.fool.com/investing/2026/04/25/...
published_at: 2026-04-25-14
acquired_at: 2026-05-19-22
---

# The $720 Billion Capex Trap

[正文 markdown 化的内容...]
```

**说明**：
- 不带 type / quality / tier / layers / claims 等任何分类字段（这些是 annotation 的事）
- 标题用 H1，不重复进 frontmatter
- 中文文章原样保留，不翻译
- 文件名格式：`{published_at}-{publisher-slug}-{topic-slug}.md`
  - 例：`2026-04-25-14-fool-720b-capex-trap.md`

**典型来源**：
- Tavily / Brave / Perplexity 搜索结果转 markdown
- 用户主动收藏的网络文章（财经媒体、研报、KOL 长文）
- 公司 IR / SEC EDGAR filings 摘录
- Earnings call transcripts
- 中文素材（雪球、财联社、东方财富等）

### 4.3 Annotation 层规范

每个 source 配一个 annotation 文件，由 LLM 在入库时生成。

**文件位置**：`tickers/{TICKER}/annotations/{source-filename}.annotation.md`

**内容字段**（半结构化 markdown）：

```markdown
<!-- Source: ../sources/2026-04-25-14-fool-720b-capex-trap.md -->

## Type
- Source type: opinion / analysis  (factual / opinion / analysis / filing / transcript / news)
- Quality tier: tier_3
- Aging characteristic: medium

## Layer relevance
- macro: no
- theme: yes (hyperscaler-capex-cycle)
- narrative: yes
- event: marginal
- catalyst: no
- calendar: no

## Identified content
### Facts mentioned
- Industry capex 2026: $720B aggregate
- Capex/OCF approaching ~100% in 2026

### Names mentioned
- MSFT, GOOGL, META, ORCL, AMZN

### Themes touched
- hyperscaler-capex-cycle (primary)
- enterprise-AI-infrastructure (secondary)

## Narrative impact
- Direction: ⚠️ Weakens bull narrative
- Strength: Medium
- Targets: introduces new bear claim "CB-capex-trap"

## Cross-source links (optional)
- Related sources: 2026-05-14-22-yahoo-msft-ai-infra (same theme, opposite framing)
- Conflict type: B (interpretive, not factual)

## Action recommendation
- impact_level: medium
- action: queue_for_next_session
- one_liner: Introduces FCF-risk framing to bull narrative; not yet mainstream

## Annotation timestamp
- annotated_at: 2026-05-19-23
- annotated_by: {model name}
```

**字段含义**：
- `Quality tier`:
  - tier_1 = primary（SEC filings、official transcripts、央行/政府数据）
  - tier_2 = quality secondary（Bloomberg、WSJ、Reuters、known sell-side）
  - tier_3 = commentary（Motley Fool、Seeking Alpha、长文 KOL）
  - tier_4 = skim only（聚合器、generic 总结）
- `Aging characteristic`: short / medium / long / indefinite
- `impact_level`: high / medium / low / none

**触发时机（Option B: 批量在 session 启动时）**：
- 用户保存多个 sources 入 `sources/` 目录
- 启动 session 时，一次性运行 batch annotation prompt 处理所有"未 annotation 的 sources"
- session 流程内的后续 prompts 读取的是 annotations，而不是直接读 sources 全文

### 4.4 Thesis 层规范

**主文件**：`tickers/{TICKER}/thesis.md`

按 8 layer 顺序（v1 跳过 Sentiment/Technical）：

```markdown
# {COMPANY} ({TICKER}) — Investment Thesis

Last updated: {YYYY-MM-DD-HH} by [user|ai]

## 0. Static Info
## 1. Macro Layer (slim)
## 2. Theme Layer
## 3. Narrative Layer
##    - Bull narrative + embedded claims (C1, C2, ...)
##    - Bear narrative + embedded claims (CB1, CB2, ...)
##    - Strength / Momentum / Personal View
## 4. Event Layer (post)
##    - Recent events table (with Targets links)
## 5. Catalyst Layer (forward)
##    - Catalyst table (with Targets links)
## 6. (Reserved for Sentiment, v2)
## 7. (Reserved for Technical, v2)
## 8. Invalidation Conditions
## 9. Update Log
```

**独立文件**：`tickers/{TICKER}/calendar.md`

包含 Calendar 层的全部内容（操作型日历），与 thesis.md 分离避免污染。

具体字段定义参见 `LAYER-FACTORS.md`。

---

## 5. 时间戳约定

### 5.1 精度与时区

- **精度**：精确到小时
- **时区**：UTC-4（New York time）统一时区
- **格式**：`YYYY-MM-DD-HH`（24 小时制）
  - 例：`2026-04-29-09`（New York 上午 9 点）
  - 例：`2026-05-19-22`（New York 晚上 10 点）

### 5.2 v1 必填时间戳

| 时间戳 | 在哪 | v1 必填 |
|-------|------|--------|
| `url` | source frontmatter | ✅ |
| `published_at` | source frontmatter | ✅ |
| `acquired_at` | source frontmatter | ✅ |
| `annotated_at` | annotation | ✅ |

### 5.3 v1 暂缓的时间戳

以下字段后续按需引入：
- `event_at`（文章讨论的事件时间）
- `expiry_hint`（信息保鲜期提示）
- `last_verified_at`（人工复审时间）

### 5.4 时间戳的使用规则

LLM 在 session 中读取 source / annotation 时，必须：
1. 用 `published_at` 评估 source 的"思考时间点"
2. 在结论中暴露关键引用的 source age
3. 优先使用近期 source 处理时效性强的话题（财报、监管、宏观）
4. 老 source 可用于历史背景，但不作为当前判断的主依据

thesis.md 内引用 KPI 时必须带 as-of-date：
- ✅ "Azure growth +40% (as of Q3 FY26, 2026-04-29)"
- ❌ "Azure growth +40%"

---

## 6. Annotation 工作流（Option B: 批量启动）

### 6.1 用户操作流程

```
日常使用：
1. 用户用 Tavily/Brave/Perplexity 搜索/浏览得到相关文章
2. 转换成 markdown，保存到 sources/，命名规范如 §4.2
3. (sources 暂时未做 annotation，OK)

启动 session 时：
1. 用户决定启动一次 Research Session（基于触发条件）
2. 创建 session 目录: sessions/{date}-{trigger}/
3. 跑 "batch annotation" prompt：
   - 输入：sources/ 中所有"未 annotation"的 source 文件
   - 输出：每个 source 一份 annotation 文件
4. 跑 session 流程的后续 prompts（按 LAYER-FACTORS §9 表）
   - 这些 prompts 读取的是 annotations，不直接读 source 全文
   - 仅在需要细节验证时按需读取 source
```

### 6.2 Session 流程内的 prompts（v1 范围）

| Prompt | 输入 | 输出 |
|--------|------|------|
| `annotate-batch` | 未 annotation 的 sources | 每个 source 的 annotation 文件 |
| `theme-update` | annotations + thesis Theme 层 | 更新 Theme 层 |
| `narrative-check` | annotations + thesis Narrative 层 | 更新 Narrative 层 + Event 层条目 |
| `catalyst-review` | annotations + thesis Catalyst 层 | 更新 Catalyst 层 + Calendar |
| `session-brief` | 上述全部输出 | 综合简报 |
| `session-review` | 本 session 全部输出 | 复盘审计（devil's advocate） |
| `thesis-update` | session-review + 当前 thesis | 更新 thesis.md（diff 形式） |

每个 prompt 的具体规范在后续 `prompts/*.md` 文件中开发，本文档仅列范围。

### 6.3 Session 文件结构

```
tickers/{TICKER}/sessions/{YYYY-MM-DD-HH}-{trigger}/
├── session-meta.md       # 触发原因、本次涉及的 sources 清单
├── session-brief.md      # 综合简报
├── session-review.md     # 复盘审计
└── thesis-diff.md        # thesis 变更摘要
```

annotation 文件不在 session 目录内（它们是 source 的伴生，跨 session 共享）。

---

## 7. 评级系统的角色

### 7.1 当前态度

LAYER-FACTORS.md 中定义的 3 级评级判定细则（如"Strength: Strong 需满足 X/Y/Z 中 ≥2 条"）
**作为参考方向，不强制实施**。

理由：
- 严格的判定细则在 LLM 实际执行中难以 100% 一致
- 不同 LLM 模型 / 不同 session 间的评级偏移在合理范围内可接受
- 用户在 review thesis 时，**evidence 描述比 label 更重要**

### 7.2 实际执行规则

- prompt 要求 LLM 输出 **evidence 描述**（具体观察到的证据）
- 评级（Strong/Medium/Weak）作为 evidence 的总结标签
- 不强求评级一致性，**evidence 是真实的就 OK**
- 用户可手动调整评级 label（git commit 记录变更）

### 7.3 后续改进路径

如果实际使用中发现评级飘忽影响判断：
- v1.5: 增加"评级 calibration 检查"（每次 session 末让 LLM 自检本次评级是否符合标准）
- v2: 建立 prompt-level rubric examples（few-shot 校准）

---

## 8. v1 vs v2 边界

### 8.1 v1 范围（本期开发）

✅ 5 个 layer 的 prompt + thesis 模板：Theme / Narrative / Event / Catalyst / Calendar
✅ Macro 简化版（仅 ticker sensitivity）
✅ Source / Annotation / Thesis 三层架构
✅ 基于本地 markdown 文件 + git
✅ Option B 批量入库
✅ MSFT 作为首个完整 ticker
✅ 时间戳精确到小时（NYC time）

### 8.2 v2 候选（明确暂缓）

⏸️ Sentiment 层（待 data source 分析）
⏸️ Technical 层（待 data source 分析）
⏸️ Cross-source 操作的进阶机制（待 markdown 系统达到瓶颈）：
   - 候选方案：LLM-Wiki / 本地知识库 / 向量数据库 / 自建索引脚本
   - 触发条件：sources 数量 > 50-80 且 session prompts token / 检索效率出现瓶颈
⏸️ Annotation 的更结构化形式（YAML / JSON / SQLite）
⏸️ 自动化脚本（auto-acquire sources via RSS / API）

**先简单后扩展原则**：v1 用 markdown filesystem 跑通，验证流程是否工作；遇到具体瓶颈再升级。

---

## 9. 开发阶段建议

### Phase 0: 脚手架 (0.5 天)

- [ ] 创建目录结构：`tickers/MSFT/{sources, annotations, sessions}/`
- [ ] git init + .gitignore
- [ ] 写 5 个 prompt 模板初版（annotate-batch + 4 个 layer-update prompts）
- [ ] 写 thesis-template.md 与 calendar-template.md

### Phase 1: 单 source 入库测试 (1 天)

- [ ] 准备 3-5 个 MSFT 相关 sources（实际网络搜索）
- [ ] 运行 annotate-batch prompt
- [ ] 评估 annotation 质量
- [ ] 调整 prompt

### Phase 2: 第一次完整 session (1 天)

- [ ] 选触发：MSFT Q3 FY26 earnings 复盘 session
- [ ] 跑完整流程
- [ ] 评估每个 prompt 输出
- [ ] 产出 thesis v0

### Phase 3: 第二次 session (1 天)

- [ ] 等候新触发（如 Build conference 或 routine checkin）
- [ ] 跑完整流程，验证 thesis update 机制
- [ ] 评估"自上次 session 以来"的增量处理

### Phase 4: 加 CRCL (1-2 天)

- [ ] 验证框架对 narrative-driven 标的的适应性
- [ ] 调整通用 prompts 使其同时适用于 MSFT 和 CRCL

### Phase 5: 数据源可行性分析 (独立工作)

- [ ] 评估 Sentiment 数据源可获得性
- [ ] 评估 Technical 数据源可获得性
- [ ] 决定是否进入 v2

---

## 10. Open Questions / 待办决策

### 10.1 操作问题（中优先级）

1. **Source 获取工具链**：用户实际从网页转 markdown 用什么？
   - Markdown Web Clipper / Readability / 浏览器插件 / 手工复制
   - 推荐：先用浏览器插件 + 简单清理；不强制工具链

2. **Annotation 重跑机制**：当 prompt 改进后，老 source 的 annotation 是否需要重跑？
   - v1 答：annotation 文件按需手动删除重跑，不做自动版本管理

3. **Session 触发的人工判断**：什么程度的事件值得启动 session？
   - 推荐：先按 FRAMEWORK §4.1 的标准跑，跑 1 个月后调整

### 10.2 设计问题（低优先级，未来再议）

4. **Calendar 自动化**：未来是否从 sources 中自动提取 catalyst 入 calendar？
   - v1 答：手动维护 calendar.md；v2 考虑

5. **多 ticker 共享 annotation**：同一篇文章涉及 MSFT 和 GOOGL，是否复用 annotation？
   - v1 答：不复用，每个 ticker 独立 annotate（独立目录决策）

6. **历史 session 归档**：超过 90 天的 session 文件夹处理？
   - v1 答：暂不归档；v2 考虑 archive/ 机制

---

## 11. 引用文档

- `LAYER-FACTORS.md` — 每个 layer 的具体 factor 定义与判定标准（详细参考）
- `FRAMEWORK.md` — 框架早期设计稿（保留作为思路参考）
- `DEVELOPMENT-PLAN.md` — 早期开发计划（保留作为决策档案）

本文档（REQUIREMENTS.md）是开发阶段的主要参考。

---

*Status: v1 — locked for development*  
*Next milestone: Phase 0 scaffolding*
