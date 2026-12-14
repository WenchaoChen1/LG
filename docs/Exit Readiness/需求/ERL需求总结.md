# ERL 需求总结（Exit Readiness Level）

> 来源文件：`Feature list.xlsx`、`ERL_BPMM_Scoring_Engine_Template.xlsx`
> 整理人视角：产品经理  
> 日期：2026-08-14

---

## 一、背景与目标（PM 视角的真实理解）

Golden Section Ventures（GSV）需要一套「退出准备度评估系统」（Exit Readiness Level, ERL），帮助其投资组合公司（PortCo）系统化衡量距离一次成功 Exit（并购 / 上市）还有多远。该系统同时接入一个更宏观的 **BPMM（Balanced Path Maturity Model）** 成熟度框架，作为 GSV 内部对 PortCo 评级和辅导的统一标尺。

本次要交付的产品能力，实际上包含两条并行的产品线：

1. **ERL 评估与打分体系** —— 入口挂到Company Overview页面上方Company Settings处
2. **Consultative Onboarding（顾问式引导上手）** —— 一套聊天式的引导流程，让 Founder 或潜在投资标的以对话形式完成公司档案、财务连接、文档上传，最终产出第一份 Insight。

两条产品线共享底层数据源：Looking Glass（财务）、Fireflies（会议纪要）、SharePoint（数据室）、Benchmarkit（外部对标），并在 UI 上都强调「Founder 视角 vs GSV 视角」的对照。

---

## 二、Epic 1：Exit Readiness（ERL）评估体系

### 2.1 核心概念（做产品之前必须先对齐的定义）

| 概念 | 说明 |
|---|---|
| **ERL Stage（1–9）** | 公司当前所处的退出准备阶段。1–3 = Founder Era；4–6 = Harvest & Growth Era；7–9 = Exit Era |
| **5 大 Readiness Dimensions** | FRL（Financial）、PRL（Product）、BERL（Brand Equity）、RRL（Risk）、TRL（Talent），每个维度独立打 1–9 分 |
| **BPMM Dimensions（10 项，1–5 分）** | Capital Efficiency、Product Rigor、Customer Centricity、People Leverage、Strategic Clarity、Margin of Safety、Metrics Hygiene、Mistake Avoidance、Growth Quality、Meaningful Exit Readiness |
| **BPMM 成熟度层级** | 1 Survivalist / 2 Builder / 3 Balancer / 4 Integrator / 5 Multiplier |
| **两方打分** | 每题由 Founder 和 GSV Team 各自独立打分，系统计算 **Perception Gap** |
| **外部对标（Benchmarkit + Top GSV Quartile）** | 在打分之上再叠加两条参考线（仅 Stage 7+ 有意义） |

### 2.2 功能需求清单（来自 Feature list.xlsx，PM 补充解读）

| # | 需求点 | 规模 | 备注 / 真实反馈 |
|---|---|---|---|
| F1 | 入口挂到Company Overview页面上方Company Settings处 | L |  |
| F2 | **ERL 评估问卷 —— Founder 流程**：结构化问卷，5 个维度 × 每维度约 10–15 题，Founder 用 1–9 分自评 | M | 题库和 rubric 由 Li 提供（见「三」章节的 Diagnostics 明细） |
| F3 | **ERL 评估问卷 —— GSV Team 流程**：同一份问卷，GSV 团队独立打分。两套打分挂在同一公司 + 同一评估周期 | S | 双套打分必须能同时存储 & 关联 |
| F4 | **ERL 打分卡开发**：基于 Founder & GSV 打分产出综合 Scorecard | S | 见 Company Dashboard 的 UI 结构 |
| F5 | **雷达图 / Spider Chart**：在同一张图上呈现 Founder 分、GSV 分两条曲线，突出 gap；同时兼容 Benchmarkit 与 Top GSV 分位两条参考线 | S | 一共 4 条 series；「Lines only, no fill, hidden center axis」是硬性视觉规范 |
| F6 | **Gap 分析 & 行动建议 —— AI 辅助（Goldie）**：结合评论 / 上下文 + 打分，Goldie 给出闭合 Founder-vs-GSV gap 的建议动作 | L | MVP 阶段只给「建议」，不做正式 deliverable，不强制行动计划 |
| F7 | **组合级评估 Dashboard**：Portfolio Admin 视角，横跨所有 PortCo，看 ERL 得分与 Founder vs GSV gap 分布，帮助 GS 识别组合层面的共性主题与辅导重点 | S | 支持按维度切片 |
| F8 | **组合级时间序列 Dashboard**：按维度追踪 Founder vs GSV gap 在组合内的季度变化 | S | 「时间轴 + 维度切换」组合式图表 |
| F9 | **[可选] AI 自动评分**：Goldie 读取 LG 财务、Fireflies 会议纪要、SharePoint 数据室，自动为两方视角生成初步分数；UI 明示 "insufficient info" 缺口需手工补齐 | XL | ⚠️ 真实反馈：无法评估到底是 +1 个月还是更长，前提是先拿到完整题目列表和 scoring rubric（Li 的框架 Excel） |

### 2.3 UI 设计要点（从 Company Dashboard、Snappy 示例、Workflow tab 提炼）

#### 2.3.1 单公司 Scorecard（Company Dashboard）
- **顶部信息带**：Company Name / Current ERL Stage（1–9）/ Current Era / Assessed By / Fund·Portfolio / Assessment Date。
- **ERL 卡片区（1–9 分制）**：
  - 概览：`Overall ERL Score  ?.? / 9.0`
  - 5 个维度的表格：列头依次为 **Readiness Dimension → Era → Founder Score → GSV Score → Perception Gap → Benchmarkit → Top GSV Quartile → Status → Data Source → Last Updated → Notes**
  - Status 需支持状态徽标：`✓ On Track` / `→ Developing` / `⚠ Gap`（示例 Snappy tab 就是这些标签）
- **BPMM 卡片区（1–5 分制）**：
  - 概览：`Overall BPMM Score  ?.?? / 5.0`
  - 10 项维度表格：列头依次为 **BPMM Dimension → Maturity Level（Survivalist/…/Multiplier）→ Score → Target → Gap → Strengths → Priority Gaps → Evidence Source → Owner → Next Action**
- **Spider Graph 区（4 系列）**：
  - X 轴：5 个 Readiness Dimensions（FRL / PRL / BERL / RRL / TRL）—— 注意：**Spider 只画 ERL 维度，不画 BPMM**。
  - Y 轴：0–9 分。
  - 4 条曲线：Company (Founder)、GSV Perspective、Benchmarkit、Top GSV Quartile。
  - 视觉规范：**只有线，不填充；隐藏中心轴刻度**。
- **打分录入交互**：单元格式打分（Founder Score / GSV Score / Evidence·Notes / Source），字段与 Diagnostics tab 中的问卷保持列结构一致。

#### 2.3.2 Portfolio 视图（对应 F7 / F8）
- **组合分布**：按 5 个维度分列的分数分布图（箱线 / 分位），可切换「Founder / GSV / Gap」三种视图。
- **组合时序**：X 轴时间（季度）、Y 轴 gap 值、按维度多线呈现。
- **筛选**：按基金 / 阶段（Era）/ 数据源完整度筛选。

#### 2.3.3 通用组件建议
- **Perception Gap 徽章**：一眼看到 Founder 与 GSV 的差距（示例中为整数：1、1.5 等），gap ≥ 2 建议强提示色。
- **数据源标注**：每一行都要显示数据来源（LG / Board / SharePoint / CRM / Fireflies / Tech Review 等），点开可跳转原始证据。
- **打分时间戳与打分人**：Last Updated 与 Assessed By 明示。

---

## 三、Diagnostics 明细题库（来自 Diagnostics / ERL Detailed Criteria tab）

题库结构统一为：`Dimension → Era → Diagnostic Question → Founder Score (1–9) → GSV Score (1–9) → Gap → Evidence/Notes → Source → Claude Assessment → Team Assessment`。

以下为各维度题目分布与代表性题目（PM 需在产品里把 Era 作为分组呈现）。

### FRL — Financial Readiness（共约 32 题）
- **Founder Era 1**：是否有会计软件与专职簿记；权责发生制 & 收付实现制并行；是否理解现金 Runway；公私账户完全分离
- **Founder Era 2**：费用分类（R&D / S&M / G&A）；干净的月结流程；单位经济学（CAC / LTV / GM per Customer）；税务结构复核
- **Founder Era 3**：3 年 proforma；13 周现金预测（3 情景）；收入确认一致性；SaaS Capital Flywheel 认知；接入 Looking Glass
- **Harvest & Growth 4–6**：LTV:CAC / Sales Efficiency / Capital Efficiency / Rule of 40 仪表盘；Churn / NRR / LTV:CAC 月度节奏；定价复盘节奏；LG 分位排名；年度预算；模型 vs 实际方差分析；管线加权收入预测；关键盈利杠杆量化；盈利路径
- **Exit Era 7–9**：LTV:CAC 与 Rule of 40 的持久价值；财务画像匹配理想收购方；干净 Cap Table；3 年税表；12 个月银行流水；价格优化文档；完成正式审计；OpEx 改善量化；与投行的周节奏

### PRL — Product Readiness（最终版本请用文档底部 "PRL — Product Readiness" 一节，共 27 题）
- **Founder Era 1–3**：核心产品边界；技术栈可让新人自主上手；MVP vs 完整愿景明确；核心工作流稳定可复；产品可脱离 Founder 演示；IP 归属完整；密钥与访问控制
- **Harvest & Growth 4–6**：技术债盘点；10x 架构压测；模块化便于收购方集成；LLM 抗替代能力（"若 18 个月内被 GPT 重建怎么办"）；AI 产品策略；LLM-ready 架构（模块 API / 向量库 / RAG）；至少 1 个真 AI 特性 + 采用数据；第三方 LLM 依赖风险评估；扩展向量结构化；定价模型与客户价值一致
- **Exit Era 7–9**：AI-native 反制策略；数据飞轮；PLG 信号；可交付新产品负责人的路线图；3 年产品战略；产品团队保留合同；≤ 2 周产品尽调；书面竞品分析；SOC2 Type II；IP 链干净

> ⚠️ 文件中同时存在一份 "PRL — Temporary, please use the one at the bottom" 的旧版 PRL 表，产品上应以底部版本为准，需求文档需消歧义。

### BERL — Brand Equity Readiness（约 34 题 + GTM Checklist 1/2 + GEO Checklist 1/2）
- **Founder Era**：公司名 & 域名；品牌视觉；50+ 客户访谈；LPMF；早期案例（3–5）；ICP 验证
- **Harvest & Growth**：CS 战略；GTM Checklist 1；5–8 CSI 格式案例；ICP L1 + 买家画像；G2/Capterra 结构化（GEO-1）；客户集中度红线；BE Dashboard ≥ BB；S&M 流程映射；KMS；PR / NPS 启动；ICP 覆盖 6–10 stakeholder；AI 生成答案里可见（GEO-2）；小幅试价能力；季度 PR；BE Dashboard ≥ AA；NPS/CSAT 行业对标；NRR ≥ 110% & Churn 阈值；价格优化文档 + 测试；GTM Checklist 2；已实证价格提升
- **Exit Era**：BE ≥ AAA；客户集中度更严（Top-1 ≤ 10% / Top-5 ≤ 25%）；品牌可脱离 Founder 生成 pipeline；NRR ≥ 120% 持续 4Q；≥ 12 个企业级案例；messaging 可交接；AI 引用 ≥ 30%；CIM 中的品牌溢价量化；有机 vs 付费管线拆分；客户 reference 可脱离 Founder

**GTM Checklist 1（Founder Era 附表）**：TAM 定义、客户 Discovery 行动计划、LPMF、社会证明、Marketing（Story / Segmentation / Positioning / SEO/GEO / Paid–Owned–Earned）、Retention、ICP / Persona / 反馈闭环。

**GTM Checklist 2（Harvest & Growth 附表）**：可复制的收入模型、定价优化、扩展收入、销售流程与团队、CRM、需求生成规模化、品牌可测量、CS 团队 + 上手流程 + 流失分析、GTM 指标看板（CAC / LTV / 回本期）。

**GEO Checklist 1（BERL Stage 2–4 门槛）**：G2/Capterra 完备度、≥ 5 条评审、Product Hunt；结构化数据（Organization / Product / FAQ / HowTo schema）；40 词定义、竞品 vs 页、结构化对比表、答案先行博客；实体一致性（LinkedIn / Crunchbase）；AI 搜索基线审计与引用清单。

**GEO Checklist 2（Stage 5+）**：AI 监测工具（Profound / Otterly / Peec / Scrunch）；跨 LLM 引用频率与准确度；Share of Model；答案先行 + 统计事实（+41% 引用提升）+ 来源引用（+30–40%）；季度刷新节奏；Reddit / 客座 / 播客 / 分析师；多 LLM 平台优化；竞品差距；AI 引流分开统计；引用-到-线索相关性；季度 GEO 报告。GATE：Stage 8 目标 AI 引用份额 ≥ 30%。

### RRL — Risk Readiness（约 31 题）
- 主体设立与文件、Cap Table 干净、BMC + 投资 Deck、Dataroom L1；员工登记与离职文件、员工手册、客户信用审核、AR/AP 财务控制；可复制的客户旅程 & TA 流程；独立董事、董事会治理规范（会议记录、AI 记录风险提示、董事资料提前一周、员工上升通道、月度/季度 stakeholder Newsletter）；合规评估；Founder-dependent 检验；GSV Meaningful Exit 表；核心合同 + NDA + 董事会记录入数据室；Cap Table 2；核心流程可脱离 CEO 复制；提前一个月发工资；关键职能无单点故障；预售法律审查、90 天离创验证、Data Room 3.0、退出治理结构、投行签约、每周与 GSV + IB 节奏。

### TRL — Talent Readiness（约 36 题）
- 联合创始股权与 IP；核心知识持有人；Founder 亲自签单 + 异议库；招聘流程；AI 工具与工作流 owner 清单；员工手册 v1 + HR 政策；使命/价值观广播；≥ 1 名非 Founder AE 持续达标；分数 HR/People Ops；首个非 Founder 职能主管（在岗 ≥ 6 个月）；岗位 JD、绩效评估、eNPS、月度自愿离职率；Founder 关单 <70%；一线管理层；领导力梯队；成熟福利与结构薪酬；EOS/OKR 运行 ≥ 2 季；关键人保险；SOP；全职 HR；Top-10 客户 ≥ 2 联系人；CEO 继任者；90 天 CEO 度假测试；核心员工离职韧性；Stay-bonus 池；AI 工作流有 owner；Top-20 客户由非 Founder 掌握；运营 Playbook；AIBOM；COO/President ≥ 6 个月；Top 8–12 关键员工 retention 合约；新员工 ≤ 2 周 ramp；6 个月无 Founder 参与；每个关键角色 2 人深度继任；AI/agent workflow 可交接。

---

## 四、Epic 2：Consultative Onboarding

### 4.1 需求点

| # | 需求点 | 规模 | 备注 |
|---|---|---|---|
| O1 | **对话式 UI 框架**：驱动整个 Onboarding 的 Chatbot 风格界面；最大化复用现有 AI Chatbot UI，仅在其上加内容与逻辑层，避免另起一套 UI 框架 | L | 强调复用，控制成本 |
| O2 | **账号 + 公司档案 —— PM 邀请流**：PM 添加公司并发送邀请链接；用户点击后直接进入顾问式 Onboarding，而不是原来的 Looking Glass 落地页；沿用既有邀请 / 建立公司工作流 | S | 已有基础组件 |
| O3 | **账号 + 公司档案 —— Open Self-Sign-Up 流**：公开链接（如 HubSpot 投资表单 / equity firm 链接），无公司记录时自动即时创建，落到「Diligence Portfolio」暂存区，直到基金决定是否投资 | M | ⚠️ 待确认：① 是否重定向到我方页面完成 Onboarding + 数据入库？② Self-Sign-Up 只在 Diligence Portfolio 建立公司、待 admin 批准后再走完整 Onboarding（含财务 / QBO）；还是像邀请流一样一次性走完整流程 + 建立公司，只是暂存在 Diligence Portfolio？|
| O4 | **智能文档上传（AI + OCR）**：把现有手动上传 + OCR 融进 Onboarding 流程，Founder 在对话里直接上传财务文档 | S | 复用既有 OCR |
| O5 | **连接财务系统（QuickBooks）**：把既有 QBO 集成塞到 Onboarding 里 | S | 复用既有 QBO 集成 |
| O6 | **产出首份 Insight —— 重定向到 Benchmarking Page**：Onboarding 结束后立即跳转到 Benchmarking Page，与手动上传路径同款体验 | S | 「即时 aha 时刻」 |
| O7 | **模块化进度追踪 & 断点续做**：记录用户在 Onboarding 中的位置，中途退出后可从原位继续 | S | 需要状态机 / 步骤模型 |
| O8 | **邮件摘要**：为走过顾问式 Onboarding 的用户，改写既有 join 邮件 | S | 复用邮件模板并做分支 |

### 4.2 UI 设计要点

- **对话流分块**：把 Onboarding 拆成清晰的「章节 / 模块」，用聊天步骤 + 侧栏进度条呈现，让用户随时看得到「我在哪 / 还剩多少」。
- **文档上传交互**：对话中可拖拽 / 点击上传，上传后聊天里立即回显 OCR 抽取结果 + 让用户确认 / 纠错。
- **QBO 连接**：对话内触发 OAuth 弹窗，回落后继续对话。
- **进度状态**：每个模块有 `未开始 / 进行中 / 已完成 / 需补充`；退出再回来时聊天首屏摘要「上次到哪 / 现在开始哪一步」。
- **完成态**：完成 Onboarding → 自动跳转 Benchmarking Page，同时对话尾部给出 "First insights ready" 的引导卡片。
- **Diligence Portfolio 视图**：给基金 admin 一个「候选公司」暂存池，能看到公司来自哪个入口（PM 邀请 vs Self-Sign-Up）、Onboarding 完成度、是否推动投资决策。

---

## 五、数据源与打分自动化（Workflow & Data Sources tab）

### 5.1 数据源映射

| 数据源 | 提供内容 | 主要注入维度 | 自动化潜力 | 频率 |
|---|---|---|---|---|
| **Looking Glass（财务）** | ARR / MRR / Burn / GM / NRR / Churn / Rule of 40 / LTV:CAC / 分位排名 | FRL（主）、BERL（Churn/NRR）、Growth Quality、Capital Efficiency | 高 —— API 自动填 | 月 |
| ⚠️ LG 仅覆盖财务 | 不覆盖 Product / Brand / Risk / Talent | 需另寻数据源 | — | — |
| **Fireflies（Board 会议）** | 董事会讨论、战略决策、行动项、KPI 回顾 | Strategic Clarity、Metrics Hygiene、全部 BPMM | 高 —— 关键词/主题抽取 | 每次会议 |
| **Fireflies（1:1）** | Founder coaching 对话、行动项进度 | Mistake Avoidance、People Leverage、Strategic Clarity | 中 —— 情感抽取 | 每次 |
| ⚠️ Fireflies 只捕获内部讨论 | 不能替代客户声音 | — | 低 | — |
| **SharePoint（投资文档）** | 投资备忘录、可转、条款、Cap Table | RRL（治理）、Margin of Safety | 高 —— 文档在场检测 | 有变更时 |
| **SharePoint（Data Room）** | 法律、合同、IP、HR、董事会记录 | RRL 全部、TRL | 高 —— 清单自动化 | 季度审计 |
| **Founder 直接输入** | 自评、定性上下文、战略意图 | 全部维度 —— Founder 视角 | 低 —— 结构化访谈 / 表单 | 季度 |
| **GSV Team Assessment** | PM 视角、组合对比、辅导笔记 | 全部维度 —— GSV 视角 | 低 —— 专家判断 | 季度 |
| **Benchmarkit（外部）** | 财务对标、销售效率、行业对比 | FRL（主）、BERL（部分） | 中 —— 数据文件导入 | 季度 |

### 5.2 数据源缺口（需要产品决策）

| 维度 | 缺口 | 假设的替代源 | 自动化 | 待决策项 |
|---|---|---|---|---|
| PRL | LG 无产品健康数据 | Tech Review、CTO 访谈、GSV PM 评估 | 低 | 产品数据到底存哪 |
| BERL | LG 无 BE Dashboard | CRM、NPS 问卷、案例追踪 | 中 | 是否自建 BE Dashboard，建在哪 |
| RRL（治理） | 治理无系统化跟踪 | 董事会出席记录、纪要、董事会构成审计 | 低 | 如何形式化治理打分 |
| TRL | LG 无人才 / 组织数据 | HR 系统、组织架构、Founder 访谈 | 低 | 人才数据源在哪 |

### 5.3 评估 Workflow（9 步）

```
Step 1  Data Pull（LG 财务、分位）         Owner: GSV PM     ~30 min   前置
Step 2  Transcript Review（Fireflies 3–6 mo） GSV PM           ~1–2 hr   前置
Step 3  Data Room Audit（SharePoint vs RRL 清单）  GSV Ops    ~30 min   前置
Step 4  GSV Diagnostic 打分（1–9）        GSV PM           ~1 hr     评估日
Step 5  Founder Self-Assessment（1–9）    Founder          ~30 min   会议前
Step 6  BPMM 校准（1–5，参考诊断分 + 定性判断） GSV PM+Partner ~30 min 评估日
Step 7  ERL Stage 赋值 + 识别 Top 3–5 阻塞 GSV Partner       ~15 min   评估日
Step 8  Founder Review（呈现 spider + 卡片） GSV PM+Founder  ~1 hr    1 周内
Step 9  Action Plan（90 天）              GSV PM           ~30 min   1 周内
```

产品需要在 UI 上把这 9 步显性化，让用户（GSV 团队）能看到「我们现在在第几步、下一步 owner 是谁」。

---

## 六、外部对标（External Benchmarking Matrix）

- 汇总了 9 个外部数据源：BenchmarkIT、KeyBanc/Sapphire、High Alpha、First Analysis、SaaS Capital、Windsor Drake、Aventis Advisors、Pitchbook、Breakwater M&A。
- 涵盖 5 大类指标：Financial（YoY ARR 增长、GRR、NRR、GM、EBITDA、Rule of 40、CAC Payback、CAC Ratio、Magic Number、Cash Burn、ARR/FTE、S&M/R&D/G&A%、Expansion %、EV/Revenue、EV/EBITDA、M&A 倍数、Private EV/ARR、AE 配额、Quota 达成、ACV、销售周期）、Product（AI 融入、AI 变现、AI 定价模型、GM by ARR、消耗/结果收入占 ARR）、Brand（GTM 通道、GTM 打法、定价指标、营销策略、合同期）、Risk（客户集中度、经常性收入%、Cash Runway、技术债、市场穿透、最低 ARR 门槛）、Talent（各 ARR 段员工数、部门配比、AI 减员、In-office vs Remote 表现、招聘顾虑、AI 生产力、内部 AI 采用）。
- **PM 反馈**：
  - 待办：Horizontal vs Vertical SaaS 会带来噪音，需要打标签分层。
  - 待办：把外部 benchmark 叠加到 Spider Graph（已在 F5 计划）。
  - 待办：与 Karin / Chunru 讨论历史归一化难题。
  - 待办：为每个指标 **归一化 + 加权**，得到分类下的加权平均分。
  - 待办：调研 benchmark 指标到 Diagnostic 问题的映射（是最大的隐藏工作量）。
  - **明确边界**：External Benchmarking 仅对 Stage 7+ 公司生效，不做全阶段暴露。

---

## 七、真实反馈与风险（PM 视角）

### 7.1 需求上的关键待澄清项（阻塞排期）
1. **DI 是否整体替换**：SDP 打分逻辑怎么处置？初步方案「保留结构 + 权重归零」是权宜之计，长期方向要定。
2. **完整题库 & Scoring Rubric 交付**：F9 的 AI 自动评分是否 XL 全看这个。**在 Li 交付完整框架 Excel 之前，不建议对 F9 承诺工期**。
3. **PRL 版本二义性**：文档同时存在旧 PRL（顶部）与新 PRL（底部）；产品实施必须只用底部版本，需求文档要明确删除旧表引用。
4. **Open Self-Sign-Up 流程边界**（O3 的两个待确认问题）：是暂存后再补 Onboarding，还是一次性走完？影响状态机设计与 Diligence Portfolio 的语义。
5. **数据源缺口如何补**：PRL / BERL / RRL(治理) / TRL 在没有 LG 覆盖时，是否要立项建 BE Dashboard、HR 数据接入？这些是 ERL 落地的前置条件，不是可选项。

### 7.2 UI/UX 上的关键规范
- Spider Graph 强规范：**5 维（不是 10 维 BPMM）+ 4 series + 线条不填充 + 隐藏中心轴** —— 出错的可能性高，需要在设计验收 checklist 里明确列出。
- Founder vs GSV 双视角在整个 ERL 产品里是「一等公民」—— 表格、图表、Portfolio 视图都要保留切换或对比能力。
- Status 徽标（On Track / Developing / Gap）与 Perception Gap 数值必须同时给出，避免只用颜色。
- 顾问式 Onboarding 强调「复用既有 AI Chatbot UI」—— 不新造 UI framework 是硬约束，评审时要拒绝新造轮子的方案。

### 7.3 框架研发进度（来自 4/16/2026 Next Steps）
- 工作组已成立：Li（Founder 问题）、Justin（外部对标）、Blake（沟通策略）
- Beta 内测公司：Snappy、GrowerIQ（SocialLadder 因行业问题不用）
- 阶段目标：内部拉齐外部对标框架 → 应用到上述公司 → 输出 PortCo 需要做的 checklist（用于测算 uplift 空间）

### 7.4 Blake / Dougal 提到的战略讨论点
- 明确每个类别的「上会最低要求」，作为董事会呈现门槛
- 治理准备度可能反过来影响董事会构成
- 呈现给 Founder 本身就是心理干预 —— 让其真正开始思考「exit」
- 研究用 Fireflies 的访谈 Agent 生成访谈链接，让 Founder 分段完成访谈（潜在 F9 的替代方案）

---

## 八、交付节奏建议（PM 视角，非需求方文本）

1. **Sprint 1 — 骨架**：F1 导航结构调整 + F2 Founder 问卷 + F3 GSV 问卷 + F4 Scorecard 数据模型（不含 AI）
2. **Sprint 2 — 可视化**：F5 Spider Graph（4 series + 视觉规范）+ 单公司 Company Dashboard
3. **Sprint 3 — 组合视图**：F7 组合 Dashboard + F8 时间序列
4. **Sprint 4 — AI 辅助**：F6 Gap 分析（MVP 建议模式）
5. **Sprint 5+ — 顾问式 Onboarding**：O1–O8 顺序上；O3 待需求澄清
6. **Sprint N — F9 AI 自动评分**：待完整 rubric 到手后再评估拆分

以上顺序把「产品能立刻用起来」放在最前，把「AI 自动化」放在数据源和题库稳定之后，最大化早期反馈价值。

---

*文档到此结束。所有 UI 结构描述均基于 `Company Dashboard`、`Example — Snappy`、`Workflow & Data Sources` 三个 tab 的真实字段与视觉指令；所有需求排期建议均为 PM 补充解读，可再讨论。*
