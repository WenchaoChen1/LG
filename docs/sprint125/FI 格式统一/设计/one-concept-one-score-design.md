# 一个概念一个分数 · 设计文档

> 关联文档: [需求文档](../需求/1.3_一个概念一个分数_需求文档.md) · [需求背景](../需求/1.3_一个概念一个分数_需求背景.md)

本文是功能设计，写清 Portfolio 列表的 Company Score 和 FI 指标什么时候重算、怎么重算、算失败了怎么办，以及上线后各处的表现。实现细节留给开发设计。

## 0. 目标

Portfolio 列表的 Company Score 和 FI 指标改成实时更新（秒级到分钟级），和 Company Overview 显示一致。

只改"什么时候算"，不改"怎么算"：所有指标的名称、定义、显示格式都不变。

## 1. 现状

### 1.1 两边怎么取数

| | Portfolio 列表 | Company Overview |
|---|---|---|
| 取数 | 读快照表 `company_quickbooks_data`，每家公司两行：公司本币一行、USD 一行 | 每次打开页面现算，算完只返回给页面，不入库 |
| 快照什么时候写 | 每天 02:00 UTC 的定时任务，以及保存公司币种时；其他时候都不写 | — |
| 算分方法 | `ScoreServiceImpl#getCompanyOverallHealthScore` | 同一个方法 |

列表的卡片视图、Benchmarking 页签、前端导出、后端 PDF / PNG 导出读的都是这份快照。

### 1.2 Company Score 由什么组成

**Company Score = FI 分 × FI 占比 + DI 分 × DI 占比**

- 占比按公司设置，存在 `company_modules_settings`。某个模块关掉时只算另一个模块，权重按 1。
- DI 分 = KPA + Tech Stack + Documents + ETL：
  - 前三项读最新一条 `score_log`。`score_log` 每天 01:00 全量重算一次，改 KPA、技术栈、文档、项目时也会重算。
  - ETL 在读的时候算。ETL 同步目前实际上写不进数据，所以 ETL 几乎都走兜底公式（按另外三项和组织的 DI 权重折算）。
- FI 分 = Financial Health Score，由 9 个指标按全局权重打分，每次现算。
- 总分的等级和颜色是代码里写死的分段。

### 1.3 为什么两边对不上

| # | 原因 | 例子 |
|---|---|---|
| 1 | **快照每天只写一次**。白天的任何变化，Overview 马上能看到，列表要等到第二天 02:00。夜里 03:00 的 QBO 同步排在快照任务之后，当晚的数据最晚要隔约 23 小时才进列表 | 改了 KPA、录了财务数据、改了占比，Overview 立刻变，列表不变 |
| 2 | **没有财务配置的公司被跳过**。快照任务跳过没有 `company_quickbooks` 记录的公司，列表固定显示 0% 和默认等级 | 本地 102 家公司没有财务配置，其中 38 家有 DI 分，列表都是 0% |
| 3 | **没有占比记录时，快照按 DI 0.9 / FI 0.1 算**。有人打开过公司页面就会建出 DI 100 / FI 0 的记录，Overview 之后都按 DI × 1.0 算 | 本地 99、M_Test 两家：列表 0.63 / 4.95，Overview 0.70 / 5.50 |
| 4 | **算分失败时快照写成 0 / D-**，并保留一整天 | 夜里算分超时，第二天列表一整天是 0% |

## 2. 已定口径

以下都由用户在 2026-12-17 确认。

| # | 口径 |
|---|---|
| 1 | "实时"可以接受秒级到分钟级的延迟 |
| 2 | 只改实时显示，不改任何指标的名称、定义、显示格式。Gross Margin LTM（12 个月平均）和 Overview 的单月 Gross Margin 是两个指标，保持区分 |
| 3 | 数据一致的范围是 Portfolio 列表（包括卡片视图、Benchmarking 页签、导出）和 Company Overview。要对上的是 Company Score，以及 Overview 上有对应值的 7 个 FI 指标：Last Financial Month、ARR、Rule of 40、Sales Efficiency、Cash、Burn Rate、Runway。列表上另外 5 列（Rev Growth LTM、Gross Margin LTM、AR、Delta AR、Long-Term Debt）在 Overview 上没有对应值，只要求实时刷新 |
| 4 | FI 和 DI 两部分的数据都要实时 |
| 5 | Overview 作为基准，不改。DI 读 `score_log`，但改 KPA、技术栈、文档后几秒内就重算，视为实时 |
| 6 | Overview 同一页里，DI 卡片和页头 Company Score 的 DI 部分在 ETL 一项上可能差一点，不处理 |
| 7 | 没有财务配置的公司也写快照：FI 按 0 计，指标列为空 |
| 8 | 重算前先补建占比记录（DI 100 / FI 0），让快照和 Overview 按同一套占比算 |
| 9 | 算分失败时保留上一次的快照，不写 0 / D- |
| 10 | 月份切换、汇率更新这类随时间发生的变化，靠每天 02:00 的任务兜底 |
| 11 | 生产只有一个 Java 实例 |

## 3. 方案概述

快照表和列表的读取方式都不变，新增"按公司刷新快照"：

1. 一家公司的数据变了，就把这家公司放进刷新队列。
2. 队列里同一家公司的多次请求合并成一次。
3. 后台按并发上限逐家重算，写入快照。
4. 每天 02:00 的任务保留，作为兜底，并且和事件触发的刷新走同一套重算逻辑。

列表前端、接口、快照表结构、Overview 都不改。

## 4. 什么时候刷新

### 4.1 单家公司的 FI 数据变化

| 变化 | 入口 | 说明 |
|---|---|---|
| QBO 同步成功 | 每天 03:00 的同步、手动 Refresh、改 Payroll 配置或科目映射后排的同步 | 同步成功后刷新；部分失败时不刷新，和现在不发事件一致 |
| 手动财务数据正式提交 | Financial Statements 录入提交；财务编辑（V2）提交 Actuals | 只有正式提交才刷新；草稿保存只写临时表，列表和 Overview 都不读，不刷新 |
| AI 解析完成 | 冲突处理页点完成 | Actuals 和 Proforma 都刷新（Proforma 会影响 Forecast Predictability 评分） |
| 预测提交 | 预测提交（V1）、财务编辑（V2）提交 Committed / Accept、接受 Committed 预测 | 影响 Forecast Predictability 评分 |
| 模式切换 | Automatic ↔ Manual | 切换会删除或重建这家公司的财务数据 |
| QBO 重新授权换了账户 | OAuth 回调 | 换账户时会清空 QBO 数据 |
| Payroll 比例修改 | 财务设置保存 | Automatic 模式取数时按比例拆分费用 |
| 公司类型修改 | 公司信息编辑 | 影响 Net Profit Margin、Gross Margin、ARR 的打分分段 |
| 收入确认方式修改 | 公司设置 | 影响 ARR 的取数 |
| 币种修改 | 公司设置 | 现在就会刷新，改成走统一入口 |
| 占比或模块开关修改 | 公司设置的 Modules 页签 | 直接改变 Company Score |

### 4.2 单家公司的 DI 数据变化

| 变化 | 说明 |
|---|---|
| 每次写完 `score_log` | 在 `saveCompanyScore` 写完之后刷新，覆盖改 KPA、改技术栈（公司级和组织级）、改文档、改项目、新建公司。**每天 01:00 的全量重算不触发**，交给 02:00 的任务 |
| 公司阶段设置 | 没有阶段的公司 DI 记 0，设置阶段后 Overview 立刻变；这个入口不会重算 `score_log`，要单独刷新 |
| 公司所属组织变化 | DI 权重按组织取，Overview 读的时候立刻生效；和公司类型在同一个编辑入口，一起刷新 |

### 4.3 影响多家公司的配置

| 变化 | 刷新范围 | 延迟 |
|---|---|---|
| Financial Health Score 配置（指标权重） | 所有公司 | 分钟级 |
| DI 评分配置（`saveScoreConfiguration`） | 所有公司。这个接口目前会把配置写到所有组织（台账已记为 P0），所以也按所有公司刷新 | 分钟级 |

所有公司一起放进队列，照样合并、按并发上限逐家算。

### 4.4 靠每天 02:00 的任务兜底

| 变化 | 两边可能对不上的时长 |
|---|---|
| 每月 1 号、15 号取数月份切换（00:00 UTC） | 最多约 2 小时 |
| 汇率每小时更新 | 最多 1 天，只影响换算后的金额和评分档位边界 |
| 每天 01:00 的 DI 全量重算 | 最多约 1 小时 |
| 进程重启时还在排队的刷新（队列在内存里） | 到当晚 02:00 |
| 漏掉的触发点 | 到当晚 02:00 |

### 4.5 不加触发的

| 情况 | 原因 |
|---|---|
| FI 等级配置 `finance_score_level` | 只影响 FI 自己的等级字母，Company Score 的等级是写死的分段，快照里没有字段会变 |
| 财务数据草稿保存、断开 QBO、会计方法修改、系统预测重建、增长率重建 | 不改变列表和 Overview 用到的数据 |
| `score_log` 本身没及时更新的情况 | 例如部分入口在事务提交前就触发算分、KPA 文档删除不触发算分。Overview 和列表读同一份 `score_log`，两边一起滞后，不会对不上。已记 Java 台账 |

不复用现有的 `CloseMonthUpdatedEvent`：它只有 3 个发布点，正式提交、预测、模式切换、占比、公司类型等都不发，草稿保存反而会发。

## 5. 刷新怎么做

### 5.1 统一入口

所有触发点都调用同一个入口："刷新这家公司的快照"。

- 在事务里调用时，等事务提交后才排队，保证重算读到的是新数据；不在事务里调用就直接排队。
- 只排队，不等待，不增加原接口的耗时。
- 入口自己吞掉所有异常，只记日志。原业务不能因为刷新失败而失败，例如 QBO 同步不能因此被判失败、重投。

### 5.2 排队与合并

生产只有一个实例，队列放在内存里。

- **同一家公司**：
  - 排队时又来请求，合并成一次。
  - 正在算的时候又来请求，算完再算一次，保证最后一次变化被算进去。
  - 同一时刻只有一个重算在跑。
- **延迟几秒再开始**，把连续的触发合并掉。例如保存项目权重时会连续触发多次。
- **全局并发上限**：最多同时算几家（具体数值在开发设计里定），用单独的线程，不占页面请求的线程。
  - 03:00 的 QBO 同步、批量配置修改会一次放进很多公司，靠这个上限分摊，避免排队时间算进 25 秒超时、批量出现算分失败。
- 以后如果扩成多实例，要换成跨实例的锁或队列。

### 5.3 重算一家公司

| 步骤 | 做什么 |
|---|---|
| 1 | 已删除的公司跳过 |
| 2 | 补建占比记录：没有就建一条 DI 100 / FI 0，和打开公司页面时建的一样 |
| 3 | 算一次 Company Score，和 Overview 是同一个方法 |
| 4 | 算分失败：保留旧快照，记错误日志，结束 |
| 5 | 写快照：本币一行、USD 一行，内容和现在一样。没有财务配置的公司只写分数、等级、颜色，模式和指标列为空 |

每天 02:00 的任务逐家调用同一套重算，也受"同一家公司同一时刻只有一个重算"的约束，所以不会和事件触发的刷新同时写同一家公司。

### 5.4 算分失败怎么判断

现在算分失败时，返回的是一个看起来正常的 0 / D-，调用方分辨不出来。改成：

- 算分结果带一个"是否算成功"的标记。
- 以下情况算失败：超时、整体出错、DI 或 FI 任一部分出错。
- FI 因为没有财务数据得 0 **不算失败**，这是正常结果。
- Overview 不看这个标记，失败时照旧显示 N/A。
- 第一次算就失败（没有旧快照）时不写，列表显示默认值，等下一次触发或当晚 02:00。

### 5.5 写快照

- 本币行和 USD 行放在同一个事务里写：读的人要么看到旧的两行，要么看到新的两行，不会一新一旧。任一行出错就两行都保留旧值。
- 同一家公司已经串行，不会再并发插出重复行。

## 6. 上线后的表现

### 6.1 Portfolio 列表

| 操作 | 现在 | 上线后 |
|---|---|---|
| 改 KPA、技术栈、文档、项目 | 第二天 02:00 后更新 | 几秒后更新 |
| 录财务数据、AI 解析完成、改占比、改公司类型 | 第二天 02:00 后更新 | 几秒后更新 |
| QBO 夜间同步 | 再隔一天才进列表 | 同步完几秒后更新 |
| 改评分配置 | 第二天 02:00 后更新 | 几分钟内全部公司更新 |
| 没有财务配置的公司 | 固定 0% | 显示 DI 分，和 Overview 一致 |
| 没有占比记录、也没有财务数据的公司 | 按 DI × 0.9 显示 | 按 DI × 1.0 显示，和 Overview 一致 |
| 夜里算分失败 | 当天显示 0% | 保留前一次的分数 |

列表页面本身不改。打开列表时看到的就是快照里的最新值，不需要手动刷新按钮。

### 6.2 跟着一起变的地方

| 地方 | 变化 |
|---|---|
| 卡片视图、Benchmarking 页签、前端导出、后端 PDF / PNG 导出 | 和列表读同一份快照，一起变成实时 |
| ERL 默认期间、同行组里的 Last Financial Month | 读快照的 `last_updated`，从"第二天才更新"变成几秒后更新。ERL 相关的代码注释和文档写的是"次日更新"，开发时一起改 |

### 6.3 不变的

- Company Overview 的显示和计算。
- 列表前端、所有接口、快照表结构。
- 每天 02:00 任务的时间。

### 6.4 计算量

- 现在每天 02:00 的任务平均每家约 0.3 秒（2026-10-26 优化后，用 test 环境数据的本地副本实测）。
- 上线后每次数据变化只重算一家。03:00 的 QBO 同步会让每家 Automatic 公司各重算一次，按并发上限分摊，几分钟内完成。
- 批量配置修改会重算所有公司，频率很低。

## 7. 不在范围（已拍板不改）

| 事项 | 说明 |
|---|---|
| 指标定义和显示格式的差异 | Gross Margin LTM 和单月 Gross Margin、Rule of 40 的小数位、Runway 显示 N/A 的条件 |
| Manual 模式下各处取数月份的规则差异 | 只有手工录了未来月份的数据时才会显出差别 |
| Overview 上 DI 卡片的 ETL 小差异 | 见口径第 6 条 |
| 币种上下文造成的评分档位边界差异 | 快照按公司本币算分，Overview 按查看人的 USD 开关算，理论上结果相同 |
| 算分代码里"没有占比记录按 DI 0.9 / FI 0.1"的默认值 | 只记 Java 台账，不清理；快照这一侧已经由第 5.3 节的补建规避 |
| `score_log` 本身的时效问题、ETL 同步写不进数据 | 两边一起受影响，不会对不上；已记 Java 台账 |
| 其他页面 | FI 页面、DI 页面、Benchmark、Chatbot |

## 8. 上线

- 只改 Java，没有数据库变更，也不改前端。
- 上线当晚 02:00 的任务会把没有财务配置的公司补上快照，同时给没有占比记录的公司补建记录。不需要手动跑全量。
- 已知风险：补建占比记录是新增的一个建记录的地方，而这张表的 `company_id` 没有唯一约束（Java 台账「`GET /invite/modulesSettings` 读接口带写库副作用」）。新建公司后马上有人进它的页面时，理论上可能和页面同时建出两条。本地目前没有重复行，这次不处理。

## 9. 待确认

| # | 问题 | 建议 |
|---|---|---|
| 1 | 每天 01:00 的 DI 全量重算不逐家触发刷新，由 02:00 的任务跟上，中间最多约 1 小时两边可能对不上 | 接受。01:00 重算的结果通常和白天事件触发时一样，只有漏掉的入口才会有差别；逐家触发等于夜里多跑一遍全量 |
| 2 | 队列在内存里，进程重启时还在排队的刷新会丢，到当晚 02:00 才补上 | 接受。只影响重启前几秒内的改动 |

## 附录：涉及位置

Java 代码都在 `java/CIOaas-api/gstdev-cioaas-web` 下。

| 位置 | 说明 |
|---|---|
| `FinancialSummaryServiceImpl#companyDataEveryday`、`#saveCompanyData` | 快照的重算和写入，第 5 节要改的主体 |
| `ScoreServiceImpl#getCompanyOverallHealthScore` | 算 Company Score，第 5.4 节加失败标记 |
| `CompanyServiceImpl#getModulesSettings` | 补建占比记录 |
| `ScheduleProcessor` 的 `SaveCompanyQuickbooksDataEveryday` 分支 | 每天 02:00 的任务 |
| `CompanyServiceImpl#saveCompanyScore`、`#saveAllCompanyScore` | 写 `score_log`；前者结尾触发刷新，后者（01:00 全量）不触发 |
| `QuickbooksSyncService#processSync` | QBO 同步成功 |
| `FinancialStatementServiceImpl#financialEntrySubmit` | 手动财务数据正式提交 |
| `FinancialEditingServiceImpl#submit`（Actuals、Committed、Accept） | 财务编辑提交 |
| `AiFinancialExtractionConflictServiceImpl#completeTask` | AI 解析完成 |
| `FinancialForecastDataServiceImpl#submit`、接受 Committed 预测（`FinancialForecastHistory`） | 预测提交 |
| `FinancialSettingServiceImpl#conversionMode`、`#findById`（OAuth 回调）、`#save`（Payroll 比例） | 模式切换、换账户、Payroll |
| `CompanyServiceImpl#update`（经 `addWithoutEmail`） | 公司类型、所属组织 |
| `CompanyServiceImpl#setRevenueRecognition` | 收入确认方式 |
| `CompanyController` 的 `currencySave` | 币种（现有的刷新，改走统一入口） |
| `CompanyServiceImpl#updateModulesSettings` | 占比、模块开关 |
| `StageServiceImpl#saveCompanyStage` | 公司阶段 |
| `FinanceScoreLevelServiceImpl#saveFinanceScoreSetup` | Financial Health Score 配置 |
| `ScoreServiceImpl#saveScoreConfigurationforAllOrganization` | DI 评分配置 |
| `CompanyServiceImpl#portfolio`、`FolderServiceImpl#buildExportFigures`、`ColleagueCompanyServiceImpl#findLastFinancialMonths`、`ErlPeriodServiceImpl` | 快照的读取方 |
