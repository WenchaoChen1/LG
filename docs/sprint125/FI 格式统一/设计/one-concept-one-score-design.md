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

以下都由用户在 2026-12-17、12-18 确认。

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
| 10 | 月份切换、汇率更新这类随时间发生的变化，靠夜间任务兜底（12-18 起为 01:00、02:00 两轮，见第 12 条） |
| 11 | 生产只有一个 Java 实例 |
| 12 | 每天 01:00 的 DI 全量重算也逐家刷新快照，不等 02:00 的任务 |
| 13 | 刷新队列放在 Redis，进程重启不丢 |
| 14 | 算分时 DI 或 FI 某一部分出错，快照照样写入和 Overview 一样的结果（出错的部分按 0），要错两边一起错；只有超时和整体出错才保留旧快照（12-18 由"一部分出错也保留旧快照"改定） |

## 3. 方案概述

快照表和列表的读取方式都不变，新增"按公司刷新快照"：

1. 一家公司的数据变了，就把这家公司放进刷新队列。队列放在 Redis。
2. 队列里同一家公司的多次请求合并成一次。
3. 后台按并发上限逐家重算，写入快照。
4. 每天 01:00 的 DI 全量重算每算完一家就刷新一家；02:00 的任务保留作兜底，改成把所有公司放进同一个队列。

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
| 每次写完 `score_log` | 在 `saveCompanyScore` 写完之后刷新，覆盖改 KPA、改技术栈（公司级和组织级）、改文档、改项目、新建公司。**每天 01:00 的全量重算也一样**：重算完一家就刷新一家，不等 02:00 |
| 公司阶段设置 | 没有阶段的公司 DI 记 0，设置阶段后 Overview 立刻变；这个入口不会重算 `score_log`，要单独刷新 |
| 公司所属组织变化 | DI 权重按组织取，Overview 读的时候立刻生效；和公司类型在同一个编辑入口，一起刷新 |

### 4.3 影响多家公司的配置

| 变化 | 刷新范围 | 延迟 |
|---|---|---|
| Financial Health Score 配置（指标权重） | 所有公司 | 分钟级 |
| DI 评分配置（`saveScoreConfiguration`） | 所有公司。这个接口目前会把配置写到所有组织（台账已记为 P0），所以也按所有公司刷新 | 分钟级 |

事务提交后查一次所有未删除的公司，整批放进队列，照样合并、按并发上限逐家算。Financial Health Score 的保存接口同时保存 FI 等级和指标权重，所以只改等级也会全量刷新一次，结果不变，频率很低，接受。

### 4.4 靠夜间任务兜底

夜里有两轮全量刷新：01:00 的 DI 全量重算逐家触发刷新（见 4.2），02:00 的任务再把所有公司放进队列。下面这些变化靠这两轮补上：

| 变化 | 两边可能对不上的时长 |
|---|---|
| 每月 1 号、15 号取数月份切换（00:00 UTC） | 最多约 1 小时，01:00 那一轮就会刷新 |
| 汇率每小时更新 | 最多 1 天，只影响换算后的金额和评分档位边界 |
| 漏掉的触发点 | 到当晚 01:00 |
| Redis 暂时不可用时没排上队的刷新 | 到当晚 01:00 |

02:00 的任务本身不会因为一次重启或出错就多等一天：它由 EventBridge 定时往 SQS 发消息，服务没起来时消息留在队列里；处理到一半重启，或者查公司列表、往 Redis 放公司时出错，消息都会重新投递（最多 3 次）。放进 Redis 队列之后才确认消息，后面的重算由 Redis 队列保证不丢。

### 4.5 不加触发的

| 情况 | 原因 |
|---|---|
| FI 等级配置 `finance_score_level` | 只影响 FI 自己的等级字母，Company Score 的等级是写死的分段，快照里没有字段会变。但它和指标权重在同一个保存接口里，实际会随权重一起触发全量刷新（见 4.3） |
| 财务数据草稿保存、断开 QBO、会计方法修改、系统预测重建、增长率重建 | 不改变列表和 Overview 用到的数据 |
| 旧版创始人审核通过（`FinanceManualDataTempServiceImpl#reviewFinanceManualData`） | 自 sprint96 起提交时不再产生待审核数据，已经走不到；真走到了由夜间任务补上 |
| 通过 `/invite/addWithoutEmail` 新建、没设阶段的公司 | 两边都是 0，不需要刷新 |
| `score_log` 本身没及时更新的情况 | 例如部分入口在事务提交前就触发算分、KPA 文档删除不触发算分。Overview 和列表读同一份 `score_log`，两边一起滞后，不会对不上。已记 Java 台账 |

不复用现有的 `CloseMonthUpdatedEvent`：它只有 3 个发布点，正式提交、预测、模式切换、占比、公司类型等都不发，草稿保存反而会发。改用新事件 `CompanyScoreInputsChangedEvent`（见 5.1）。

## 5. 刷新怎么做

### 5.1 统一入口

所有刷新都经过同一个入口 `CompanySnapshotRefreshService`："刷新这家公司的快照"（`request`）和"刷新全部未删除公司"（`requestAllCompanies`）。触发点怎么调用它：

| 触发点 | 调用方式 |
|---|---|
| 各业务域 service 里的触发点（第 4 节表格里的写入口） | 发布事件 `CompanyScoreInputsChangedEvent`（放在 common 模块）：一家公司用 `of(companyId)`，全部公司用 `forAllCompanies()`。fi 的 `CompanyScoreInputsChangedEventListener` 用普通的 `@EventListener`，在发布方的线程里同步转给刷新入口 |
| 改币种（`CompanyController#currencySet`） | 直接调 `request` |
| 02:00 定时任务（`ScheduleProcessor`） | 直接调 `enqueueAllCompaniesNow`：出错往外抛，让 SQS 重新投递（见 4.4） |

用事件的原因：发布方分布在 system / di / quickbooks / ai / fi 多个业务域，直接注入 fi 的刷新服务会形成循环依赖（刷新服务依赖 `FinancialSummaryServiceImpl`，后者又依赖 `CompanyService` 等）。按 coding.md §4.1 用事件解耦，不用 `@Lazy`。

入口的规则：

- 在事务里调用时，等事务结束、确认没有回滚后才排队，保证重算读到的是新数据；回滚就不排队；不在事务里调用就直接排队。
  - 用"事务结束"而不是"提交后"的回调，是防御性的：如果以后有人在别的"提交后"回调里调用，在那里面再登记的"提交后"回调永远不会执行，前面的回调抛异常也会把后面的跳过。
  - "全部公司"在事务里调用时，公司列表也等事务结束后才查。
- 只排队，不等待，不增加原接口的耗时。
- 除了 02:00 任务专用的 `enqueueAllCompaniesNow`，排队和查库出错都只记日志，不往外抛。原业务不能因为刷新失败而失败，例如 QBO 同步不能因此被判失败、重投。
- 刷新过程中调用的方法（补建占比、算分、写快照）都不发布这个事件，不会自己触发自己。

### 5.2 排队与合并

队列放在 Redis（项目里已有 Redis 配置和分布式锁），进程重启不丢。

| 规则 | 做法 |
|---|---|
| 排队 | Redis 有序集合：一家公司一个成员，分值是最早可以开始算的时间（请求时刻加几秒） |
| 合并 | 已经在排队的公司不重复加，开始时间保持第一次请求时定的。几秒内的连续触发（例如保存项目权重时会连续触发多次）合并成一次 |
| 同一家公司只有一个在算 | 开始算时把公司从队列移到 Redis 里的"正在算"记录，算完删掉。轮询时跳过正在算的公司 |
| 正在算时又来请求 | 请求照常进队，等这一轮算完再开始，保证最后一次变化被算进去 |
| 取任务 | 后台每秒轮询一次，取出到期的公司，交给单独的线程去算，不占页面请求的线程 |
| 全局并发上限 | 最多同时算 2 家。03:00 的 QBO 同步、批量配置修改、夜间全量都会一次放进很多公司，靠这个上限分摊，避免排队时间算进 25 秒超时、批量出现算分失败 |
| 残留的"正在算" | 每次取任务前，先把开始超过 10 分钟的"正在算"放回队列。正常一家远低于 25 秒就算完，超过 10 分钟说明没算完就中断了（进程崩溃、重启，或算完后删除记录时 Redis 出错） |
| 进程重启 | 排队中的还在 Redis 里，启动后接着处理；重启那一刻正在算的公司，最多 10 分钟后被上一条放回队列重算 |
| 线程池拒绝 | 先把公司放回队列，再删"正在算"，中间 Redis 出错也不会丢 |
| Redis 不可用 | 排队失败记错误日志；轮询取任务失败只记警告（每秒都会重试，避免刷屏）。不影响原业务，漏掉的由夜间任务补上 |

以后扩成多实例也不会写出错误数据：取任务是原子的，写快照还有按公司的数据库锁（见 5.5）。最坏情况只是同一家公司多算一遍。

### 5.3 重算一家公司

| 步骤 | 做什么 |
|---|---|
| 1 | 已删除的公司跳过 |
| 2 | 补建占比记录：没有就建一条 DI 100 / FI 0，和打开公司页面时建的一样 |
| 3 | 算一次 Company Score，和 Overview 是同一个方法 |
| 4 | 算分失败：保留旧快照，记错误日志，结束 |
| 5 | 写快照：本币一行、USD 一行，内容和现在一样。没有财务配置的公司只写分数、等级、颜色和算分公式，模式和指标列为空 |

每天 02:00 的任务不再自己逐家算，改成一次查出所有未删除公司的 id、整批放进同一个队列，由队列按上面的规则去算。批量配置修改也一样。所有重算都经过同一个队列。

### 5.4 算分失败怎么判断

现在算分失败时，返回的是一个看起来正常的 0 / D-，调用方分辨不出来。改成：

- 算分结果带一个"是否算出了分数"的标记，只给快照用，不出现在接口返回里。
- **只有超时和整体出错算失败**：这两种情况返回的 0 / D- 不是真算出来的分数，Overview 此时显示 N/A，快照保留旧值。
- **DI 或 FI 某一部分出错不算失败**（口径第 14 条）：Overview 会把出错的部分按 0、照样算出一个分数显示，快照也写入同样的结果，两边一致。同样算正常结果的还有：
  - FI 因为没有财务数据得 0。
  - 公司缺所属组织，DI 按 0 算（数据不完整，现在就是这样处理的）。
- Overview 不看这个标记，失败时照旧显示 N/A。
- 第一次算就失败（没有旧快照）时不写，列表显示默认值，等下一次触发或当晚的夜间刷新。
- 某一部分出错时会记错误日志（会进 Sentry），靠它发现并修数据。偶发出错时，列表会短暂显示那次按 0 算出的分数（和当时 Overview 显示的一样），下一次刷新恢复。

### 5.5 写快照

- 本币行和 USD 行放在同一个事务里写：读的人要么看到旧的两行，要么看到新的两行，不会一新一旧。任一行出错就两行都保留旧值。
- 写之前先给这家公司加一把数据库锁（PostgreSQL 事务级 advisory lock，事务结束自动释放）。同一家公司同时被算两遍时（滚动部署新旧实例并存、残留的"正在算"被放回），写入会排队，不会插出重复行。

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
- 每天 01:00、02:00 两个任务的时间。

### 6.4 计算量

- 现在每天 02:00 的任务平均每家约 0.3 秒（2026-10-26 优化后，用 test 环境数据的本地副本实测）。
- 上线后每次数据变化只重算一家。03:00 的 QBO 同步会让每家 Automatic 公司各重算一次，按并发上限分摊，几分钟内完成。
- 夜里比现在多一轮全量：01:00 的 DI 全量重算逐家刷新一遍，02:00 再全量放进队列一遍，各几分钟。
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

- 只改 Java，没有数据库变更，也不改前端。刷新队列用现有的 Redis，不需要新增基础设施。
- 开发步骤第 1–8 步同一版上线：第 1–4 步单独上线时，02:00 任务和改币种还是直接重算、不经过队列。
- 建议上线前在生产查一遍"所在组织缺 DI 权重配置"的公司（不是必须）。这些公司每次算 DI 都会出错，DI 一直按 0 算，列表和 Overview 一致，但分数不对，最好先补配置：

```sql
select distinct c.company_id, c.company_name
from company c
join r_organization_company r on r.company_id = c.company_id
where c.is_deleted = false
  and (not exists (select 1 from score_weight w where w.organization_id = r.organization_id and w.category = 1)
    or not exists (select 1 from score_weight w where w.organization_id = r.organization_id and w.category = 2)
    or not exists (select 1 from score_weight w where w.organization_id = r.organization_id and w.category = 4));
```
- 上线当晚 01:00 那一轮会把没有财务配置的公司补上快照，同时给没有占比记录的公司补建记录（没有所属组织的公司在 02:00 那一轮补上）。不需要手动跑全量。
- 已知风险：补建占比记录是新增的一个建记录的地方，而这张表的 `company_id` 没有唯一约束（Java 台账「`GET /invite/modulesSettings` 读接口带写库副作用」）。新建公司后马上有人进它的页面时，理论上可能和页面同时建出两条。本地目前没有重复行，这次不处理。

## 9. 待确认

目前没有待确认项。原来的两项已于 2026-12-18 定下：01:00 的 DI 全量重算也逐家刷新（口径第 12 条），刷新队列放 Redis（口径第 13 条）。

## 附录：涉及位置

Java 代码都在 `java/CIOaas-api/gstdev-cioaas-web` 下。

| 位置 | 说明 |
|---|---|
| `FinancialSummaryServiceImpl#refreshCompanySnapshot`、`#saveSnapshot` | 快照的重算和写入（原 `companyDataEveryday` 已删除） |
| `CompanySnapshotRefreshService`（`Impl`） | 统一刷新入口（`request`、`requestAllCompanies`、02:00 专用的 `enqueueAllCompaniesNow`）、每秒轮询、执行重算 |
| `gstdev-cioaas-common` 的 `common/event/CompanyScoreInputsChangedEvent` | 触发点发布的事件 |
| `fi/event/CompanyScoreInputsChangedEventListener` | 收到事件转给刷新入口 |
| `CompanyService#findAllUndeletedCompanyIds`、`CompanyRepository#findAllIdsByDeletedFalse` | "全部公司"用的公司 id |
| `fi/infrastructure/redis/CompanySnapshotRefreshQueue` | Redis 刷新队列（排队、取任务、残留放回） |
| `CompanyQuickbooksDataRepository#lockCompanySnapshot` | 写快照前按公司加的数据库锁 |
| `AsyncConfig` 的 `snapshotRefreshExecutor` | 重算用的线程池，并发上限 2 |
| `ScoreServiceImpl#getCompanyOverallHealthScore` | 算 Company Score，第 5.4 节加失败标记 |
| `CompanyServiceImpl#getModulesSettings` | 补建占比记录 |
| `ScheduleProcessor` 的 `SaveCompanyQuickbooksDataEveryday` 分支 | 每天 02:00 的任务，改成把所有公司放进队列 |
| `CompanyServiceImpl#saveCompanyScore`、`#saveAllCompanyScore` | 写 `score_log`；每写完一家就触发刷新，包括 01:00 的全量重算 |
| `RedisConfiguration`、`RedisDistributedLock` | 现有的 Redis 配置和分布式锁，刷新队列复用 |
| `QuickbooksSyncService#processSync` | QBO 同步成功 |
| `FinancialStatementServiceImpl#financialEntrySubmit` | 手动财务数据正式提交 |
| `FinancialEditingServiceImpl#submit`（Actuals、Committed、Accept） | 财务编辑提交 |
| `AiFinancialExtractionConflictServiceImpl#completeTask` | AI 解析完成 |
| `FinancialForecastDataServiceImpl#submit`、接受 Committed 预测（`FinancialForecastHistory`） | 预测提交 |
| `FinancialSettingServiceImpl#conversionMode`、`#findById`（OAuth 回调）、`#save`（Payroll 比例） | 模式切换、换账户、Payroll |
| `CompanyServiceImpl#update`（经 `addWithoutEmail`） | 公司类型、所属组织 |
| `CompanyServiceImpl#setRevenueRecognition` | 收入确认方式 |
| `CompanyController#currencySet`（接口 `/invite/currencySave`） | 币种（直接调刷新入口） |
| `CompanyServiceImpl#updateModulesSettings` | 占比、模块开关 |
| `StageServiceImpl#saveCompanyStage` | 公司阶段 |
| `FinanceScoreLevelServiceImpl#saveFinanceScoreSetup` | Financial Health Score 配置 |
| `ScoreServiceImpl#saveScoreConfigurationforAllOrganization` | DI 评分配置 |
| `CompanyServiceImpl#portfolio`、`FolderServiceImpl#buildExportFigures`、`ColleagueCompanyServiceImpl#findLastFinancialMonths`、`ErlPeriodServiceImpl` | 快照的读取方 |
