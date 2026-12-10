# Fireflies 按发起人域名过滤会议，其余会议等认领 — 开发设计

> 关联文档: [Fireflies 设计](../设计/design-doc.md) · [Fireflies 开发设计](./dev-design-doc.md) · [会议导入测试页开发设计](./meeting-import-dev-design.md) · [受邀人统计开发设计](./participant-analysis-dev-design.md)

## 0. 概述

**痛点**：一个 Fireflies 工作区里混着不属于本租户业务的会议。Golden Section 的工作区里就有 Whale Song、eSapiens 自己的会。现在拉到的会议全部自动识别、提取，这些会的内容会进本租户的知识库和记忆，也占用待处理列表。

**目的**：只有发起人邮箱域名在名单里的会议自动处理。其余会议照样入库，但先不处理，等管理员在新 Tab 里认领后再走识别和提取。

**范围**：

- Java：发起人域名名单的读写、拉取入库时的判定、待认领列表与认领接口、现有列表排除待认领的会议。
- Web：Cheat Sheet 加一块 Meeting Organizer Domain，Fireflies Management 加第五个 Tab「Unclaimed Meetings」，原文页面包屑。
- Python：只改 devSupport 受邀人统计的三条查询，排除待认领的会议。识别、提取、消息模型都不改。

已定口径（2026-12-09 用户定）：

- **认领不跨租户**：会议认领后归拉取它的租户，`organization_id` 不变。PGM 只看到本租户的 key 拉到的会议。
- **名单为空时不过滤**：拉到的会议都自动处理，和现在一样。
- **待认领的会议能看原文**：PGM / SA 从 Unclaimed Meetings 进原文页。
- **权限**：Unclaimed Meetings 给 PGM / SA，和其余四个 Tab 同一个判定（`pgmOrSuperAdmin`）。PM 进不了 Fireflies Management。
- **批量认领**：勾选当前页的若干行，点一次 Claim。
- **名单变更不追溯**：会议只在首次入库时判一次。
- **认领不可撤销**。
- **Tab 上不显示待认领数量**：列表里多数会议本来就不该进本租户，只有被误伤的才要人工认领，数量没有提示意义。

## 1. 规则

### 1.1 现状

每日拉取、Sync now、devSupport 按日期范围拉取共用一条路：Fireflies 上已处理完的会议全部入库，入库后逐场发 SQS 给 Python 识别。没发出去的会议在本租户下一次拉取开始时补发。

### 1.2 发起人域名名单

每个租户一份，存在连接配置行上（J1 `organizer_domains`），在 Cheat Sheet 页维护。

- 写入规则与 Email Domain 相同：去掉开头的 `@`、转小写，校验格式，拒绝公共邮箱域名，拒绝重复。
- 和 Email Domain 是两份独立的名单，互不影响。同一个域名可以同时在两份里。
- 名单可以为空。

### 1.3 入库时判定

会议首次入库时，按当时的名单给会议表的 `claim_pending` 赋值。发起人邮箱取 J2 `organizer_email`（Fireflies 的 `organizer_email`，日历邀请的组织者）。

| 情况 | `claim_pending` | 之后 |
|---|---|---|
| 名单为空 | `false` | 自动处理 |
| 名单不为空，发起人邮箱的域名在名单里 | `false` | 自动处理 |
| 名单不为空，发起人邮箱的域名不在名单里 | `true` | 等认领 |
| 名单不为空，会议没有发起人邮箱 | `true` | 等认领 |
| devSupport 会议导入 | `false`（不判定） | 自动处理 |
| 本功能上线前已入库的会议 | `false`（列默认值） | 不受影响 |

几点说明：

- **匹配方式**：域名取发起人邮箱第一个 `@` 之后、下一个 `@` 之前的那段，与待认领列表按域名筛选是同一口径。小写后完全相等才算。子域名不算，`mail.goldensection.com` 不匹配 `goldensection.com`。
- **只判一次**：72 小时回看重拉到未投递的会议时会整场重写原文，重写不改 `claim_pending` 和 `claimed_by`。
- **名单变更不追溯**：
  - 加了域名，之前因它待认领的会议不会自动放出来，要在 Unclaimed Meetings 里认领。
  - 删了域名，已入库的会议不受影响。
  - 删掉最后一个域名后名单为空，之后拉到的会议全部自动处理。
- **导入不判定**：导入的会议没有发起人邮箱，判定只在拉取这条路上做。导入的会议 id 撞上一场待认领的会议时，原文照常重写，待认领状态不变，不投递，导入结果记 `SKIPPED`。

### 1.4 待认领的会议

待认领的会议只有原文（会议表和逐句表），没有 Python 侧的任何数据。

| 位置 | 待认领的会议 |
|---|---|
| 投递给 Python | 不投递，所以不识别、不提取，没有会议状态行 |
| 拉取开始时的补发 | 跳过 |
| 卡死清扫的丢失补发 | 不涉及：它只看已投递过的会议 |
| Summary Records | 不出现（没有状态行） |
| Raw Data 列表与参会人筛选项（管理端、公司端） | 不出现 |
| 原文页 | PGM / SA 可以打开；公司端按「不存在」处理，即使本人在受邀名单里 |
| devSupport 受邀人统计 | 不统计 |

### 1.5 认领

- **谁能认领**：PGM / SA。
- **能认领哪些**：列表只列本租户待认领的会议。「本租户」的取法和其余 Tab 一样：默认会话租户，页头组织下拉切换后取所选租户。认领接口按会议 id 执行，不再校验租户（第 8 节 ⑨）。
- **逐场处理，互不影响**。一场会分三步，顺序同现有的投递（先提交再发消息）：
  1. 抢占：`claim_pending` 仍为 `true` 才改成 `false`，同时把认领人写进 `claimed_by`，提交。
  2. 抢到的发 SQS，消息和 Sync now 触发的一样（`trigger = SYNC_NOW`，`triggeredBy` 是认领人）。
  3. 拿到消息 id 后写 `dispatched_at`。
- **每场的结果**：

| 结果 | 含义 |
|---|---|
| `CLAIMED` | 已认领并投递 |
| `SKIPPED` | 没抢到：已被别人认领，或会议不存在 |
| `NOT_DISPATCHED` | 已认领，但消息没发出去或 `dispatched_at` 没写上；本租户下一次拉取开始时补发 |

- **一次最多 50 场**，等于列表的最大页大小。同一批里重复的 id 只处理一次，结果按去重后的顺序返回。
- **消息里的租户是会议自己的**：Python 建状态行时核对消息与会议表的租户，不一致会报错。
- **中途数据库出错**：整批请求报错，前面已经认领并投递的会议不回退，刷新列表即可看到。
- **不可撤销**：没有把会议退回待认领的操作。
- **认领时间不另存**：`dispatched_at` 一般就是认领时间；认领时没投递成功、后来由拉取补发，或认领发出的消息丢了、被卡死清扫补投时，记的是补发的时间。准确的认领时间看应用日志「Fireflies meeting claim processed」。

### 1.6 认领之后

和正常拉到的会议走同一条路：Python 收到消息后建状态行，识别，能提取的自动提取。

- Raw Data 里马上能看到。
- Summary Records 要等 Python 处理到这场会，一般几秒到几分钟。
- 认领人随消息的 `triggeredBy` 传给 Python，记在这场会处理链路的 trace（`ai_trace` 的 `attributes.triggeredBy`）、识别与提取审计的 `triggered_by`，以及会议 Passed 上线时那条投影汇总日志（`fireflies projection online batch finished … triggered_by=`）里；Python 收消息和首轮开始的日志只打触发方式 `SYNC_NOW`。这几处记的不是认领人的情况：与拉取同时投递时（第 8 节第 13 条），可能是拉取那一方；认领时没投递成功、由下一次拉取补发时，是那次拉取的触发方式与触发人（每日定时为 `DAILY`、没有触发人）；认领发出的消息丢了、被卡死清扫补投时，是 `DAILY`、没有触发人。查是谁认领的以会议表的 `claimed_by` 为准。

## 2. 例子

名单是 `goldensection.com`、`gst.com`：

| 发起人邮箱 | 结果 |
|---|---|
| `amy@goldensection.com` | 自动处理 |
| `bob@whalesongproduct.com` | 待认领 |
| `cat@mail.goldensection.com` | 待认领（子域名不算） |
| 空 | 待认领 |
| 任意，会议是 devSupport 导入的 | 自动处理 |

test 环境 Golden Section 工作区的实测（2026-12-09 用 Fireflies 接口导出发起人，会议日期 2026-09-02 ~ 2026-12-01，共 342 场）：

| 发起人 | 场数 |
|---|---|
| `goldensection.com` / `gst.com` | 286 |
| Whale Song 的域名 | 30 |
| eSapiens 的域名 | 23 |
| 没有发起人邮箱 | 3 |

按上面的名单，286 场自动处理，56 场待认领，约占 16%。

## 3. 数据库

Java 加三列、一个索引，迁移文件 `deploy/upgrade_doc/sprint124/V2__ff_organizer_domain_claim.sql`，先于 Java 与 Python 发版执行，可重跑。

| 表 | 列 | 类型 | 可空 | 默认值 | 说明 |
|---|---|---|---|---|---|
| J1 `ff_connection_configuration` | `organizer_domains` | jsonb | 否 | `'[]'` | 发起人域名数组：小写、不带 `@`。空数组 = 不过滤 |
| J2 `ff_meeting_meta_info` | `claim_pending` | boolean | 否 | `false` | `true` = 待认领：不投递、不处理。首次入库时按名单判定，认领后改回 `false` |
| J2 `ff_meeting_meta_info` | `claimed_by` | varchar(36) | 是 | — | 认领人的用户 id；自动处理的会议为空 |

- **索引**：`idx_ff_meeting_meta_info_claim_pending (organization_id, started_at DESC) WHERE claim_pending`，给待认领列表用。
- **存量**：加列时默认值就是 `false`，不用回填。
- **现有的未投递索引不改**：`idx_ff_meeting_meta_info_undispatched` 的条件是 `dispatched_at IS NULL`，待认领的会议会一直留在里面。补发的查询多加一个 `claim_pending = false` 条件，按实测一个租户一年约 200 场待认领，不另建索引。
- **为什么不存租户 id**：认领不跨租户，这一列存租户的话只会是空或者等于 `organization_id`，表里会有两列看起来都是归属租户。
- **为什么不存认领时间**：认领后马上投递，`dispatched_at` 一般就是认领时间（例外见 1.5）。Fireflies 的 Java 代码里 `claimedAt` 已经指「抢到同步占用的时间」，再加一列 `claimed_at` 会混。

Python 的 ORM（`lg/db/models/models.py` 的会议表映射）加 `claim_pending` 一列的映射，只读。

## 4. 页面

页面编号沿用主开发设计第 2 节，新 Tab 编号 PG-01e。

### 4.1 PG-01 Fireflies Management（容器）

Tab 从四个变五个，顺序：Fireflies Summary Records、Fireflies Configuration、Cheat Sheet、Fireflies Raw Data、Unclaimed Meetings。URL 的 `tab` 新增取值 `unclaimedMeetings`。公司端不变，只有 Raw Data。

### 4.2 PG-01c Cheat Sheet：Meeting Organizer Domain 块

放在 Email Domain 块下面，间距、结构、控件样式都和 Email Domain 块相同：标题、一行灰字、域名列表（每行 `@域名` + Edit / Delete）、底部输入框 + Add。

| 位置 | 文案 |
|---|---|
| 标题 | Meeting Organizer Domain |
| 灰字 | Only meetings organized from these domains are processed automatically; others wait in Unclaimed Meetings. Leave empty to process all meetings. |
| 输入框占位 | e.g. goldie.vc |
| 重复提示 | This domain is already added. |
| 填了公共邮箱域名（后端拒绝，原样显示） | "gmail.com" is a public email domain and cannot be used as a meeting organizer domain. |
| 删除确认框标题 | Delete organizer domain? |
| 删除确认框正文（不是最后一个） | Meetings organized from @{domain} will no longer be processed automatically. |
| 删除确认框正文（最后一个） | This is the last domain. After deleting it, all meetings will be processed automatically. |
| 删除确认框按钮 | Cancel / Delete（红色） |
| 加载失败 | Failed to load organizer domains.（带 Retry） |
| 保存失败的兜底 | Failed to save organizer domains. |

交互与 Email Domain 块逐项相同（主开发设计 4.4）：Add 按钮或 Enter 新增；行内 Edit 后 Save / Cancel，Enter 保存、Esc 取消；格式不合法时按钮置灰、不提示；增、改、删都整份提交；后端拒绝的原因原样显示。

### 4.3 PG-01e Unclaimed Meetings

```
┌──────────────────────────────────────────────────────────────┐
│ Unclaimed Meetings                              [Claim (3)]  │
│ [Search …] [All dates ▾] [All organizer domains ▾]           │
│                                               Clear filters  │
├──────────────────────────────────────────────────────────────┤
│ ☐ │ Meeting ID │ Title │ Date │ Time │ Organizer │           │
│   │ Participants │ Raw transcript                            │
├──────────────────────────────────────────────────────────────┤
│                                                     分页      │
└──────────────────────────────────────────────────────────────┘
```

以 Raw Data Tab 为底，差异如下：

| 项 | Unclaimed Meetings |
|---|---|
| 可见 | 只有管理端 PGM / SA |
| 列 | 多一列勾选框、一列 Organizer（发起人邮箱，没有时显示 `—`）；少 Duration、Ingested at 两列，让表格在常见宽度下不出横向滚动条（2026-12-10 用户定，先去掉）；没有 Invalid 徽标 |
| 筛选 | 关键词、日期范围、发起人域名多选；没有参会人、有效性筛选 |
| 行内操作 | Raw transcript，跳原文页 |
| 批量操作 | Claim |

**按钮与交互**

| 操作 | 位置 | 显示 / 可用条件 | 行为 | 调用接口 | 二次确认 | 成功 / 失败反馈 |
|---|---|---|---|---|---|---|
| 加载 | — | — | 列出本租户待认领的会议，默认按 Date 降序 | API-45、API-46 | — | 失败：区域内提示「Failed to load meetings.」加 Retry |
| 搜索 | 工具栏 | — | 匹配会议 id、标题、发起人邮箱、参会人；占位「Search by meeting ID, title, organizer or participant」 | API-45 | 否 | — |
| 日期范围 | 工具栏 | — | 同 Raw Data，空时显示「All dates」 | API-45 | 否 | — |
| 发起人域名多选 | 工具栏 | — | 选项是本租户待认领会议里出现过的域名，显示 `@域名`；命中任一即列出；占位「All organizer domains」 | API-46、API-45 | 否 | — |
| Clear filters | 工具栏 | 有筛选生效时显示 | 清空日期与域名筛选，不清关键词（同 Raw Data） | API-45 | 否 | — |
| 列头排序 | 表头（勾选框与操作列除外） | — | 同 Raw Data | API-45 | 否 | — |
| 分页 | 表格下方 | — | 同 Raw Data：10 / 20 / 50，默认 10 | API-45 | 否 | — |
| 勾选 | 每行、表头 | — | 表头的勾选框选中或取消当前页全部，没有跨页全选。翻页、改每页条数、排序、改筛选、提交关键词、列表重新加载（含 Retry）、切换租户、认领完成（成功或失败）后清空勾选 | — | — | — |
| Claim | 标题右侧 | 勾选了至少一行；没勾选时置灰，文字为「Claim」；勾选后文字为「Claim (N)」 | 提交勾选的会议 | API-47 | 是，见下 | 见下 |
| Raw transcript | 行内 | — | 跳 PG-03 原文页，带 `org` | — | — | — |
| 视图记忆 | — | — | 搜索、筛选、排序、页码存 sessionStorage，规则同 Raw Data；键单独一个；勾选不记 | — | — | — |

**认领确认框**（`Modal.confirm`，样式同其余确认框）

| 位置 | 文案 |
|---|---|
| 标题 | Claim 3 meetings?（一场时为 Claim 1 meeting?） |
| 正文 | They will be identified and extracted, and will appear in Fireflies Summary Records. This can't be undone. |
| 按钮 | Cancel / Claim（主按钮，不是红色）；默认焦点在 Cancel。请求期间 Claim 转圈、Cancel 置灰、按 Esc 不关，完成后弹框自动关闭（2026-12-10 用户定：避免以为点 Cancel 能撤回，也避免关框后把同一批再提交一次） |

**认领结果**（顶部 toast；不论成功失败，之后都刷新列表与发起人域名选项、清空勾选：中途出错时前面的会议可能已被认领，认领掉某个域名的最后一场后选项里也不该再有它）

| 情况 | 文案 |
|---|---|
| 全部 `CLAIMED` 或 `NOT_DISPATCHED`（成功提示） | 3 meetings claimed.（一场时为 1 meeting claimed.） |
| 有 `SKIPPED`（警告提示） | 2 meetings claimed. 1 was already claimed by someone else.（没抢到多于一场时用 were，如 0 meetings claimed. 2 were already claimed by someone else.） |
| 请求失败（错误提示） | Failed to claim meetings.（固定文案，不显示后端原因：这个页面上后端会拒绝的情况触发不了，剩下的多是网络或服务端错误；2026-12-10 用户定） |

`NOT_DISPATCHED` 对用户来说已经认领成功，只是处理会晚到下一次拉取，不单独提示。

**空列表**

| 情况 | 文案 |
|---|---|
| 没有搜索和筛选 | No meetings are waiting to be claimed. |
| 有筛选 | No meetings match your search and filters. |
| 只有搜索 | No meetings match your search. |

### 4.4 PG-03 原文页

- 待认领的会议：面包屑第二级显示「Unclaimed Meetings」，它和 ← Back 都回 Unclaimed Meetings Tab（带 `org`）。
- 其余会议不变，回 Raw Data Tab。
- 按原文页页头接口返回的 `claimPending` 判断，不在 URL 上带来源。所以会议被认领后再刷新原文页，面包屑会变成 Raw Data。

## 5. 接口

接口编号接主开发设计第 3 节。新增 5 个 Java 接口，权限都是 PGM / SA；`organizationId` 的约定同其余接口（可选，走 query 参数，为空取会话租户，不校验调用者是否属于该租户，7 #Q17）。

| 编号 | 方法 路径 | 功能 | 关键入参 | 关键出参 | 读写表 |
|---|---|---|---|---|---|
| API-43 | GET `/organizer-domains` | 本租户发起人域名 | `organizationId?` | `domains[]` | J1 读 |
| API-44 | PUT `/organizer-domains` | 整份提交。校验同 API-11（格式、公共邮箱域名、重复）；没有连接行时先建一行（`UNCONNECTED`）；应用日志记改前、改后两份名单 | `domains[]`、`organizationId?` | `domains[]` | J1 写 |
| API-45 | GET `/meetings/unclaimed` | 待认领列表：服务端过滤后分页，默认会议时间倒序 | `keyword`（会议 id、标题、发起人邮箱、参会人）、`dateFrom`、`dateTo`、`organizerDomains[]`、`sort`（API-15 的各项，另加 `organizer`）、`page`、`size`（1~100）、`organizationId?` | `content[{id, firefliesId, title, startedAt, durationMinutes, organizerEmail, participantNames, ingestedAt}]`、`totalElements` | J2 读 |
| API-46 | GET `/meetings/unclaimed/organizer-domain-options` | 发起人域名筛选项：本租户待认领会议的发起人域名去重，按字母序；不分页 | `organizationId?` | `[{value, label}]`，`value` 为域名，`label` 为 `@域名` | J2 读 |
| API-47 | POST `/meetings/claim` | 认领：逐场抢占、投递（1.5）。不收组织 id，每场按会议自身的租户执行 | `meetingIds[]`（1~50 个） | `results[{meetingId, status}]`，`status` 为 `CLAIMED` / `SKIPPED` / `NOT_DISPATCHED` | J2 写；发 SQS |

现有接口的改动：

| 接口 | 改动 |
|---|---|
| API-03 Sync now、每日拉取、devSupport 按日期范围拉取 | 入库时按 1.3 判定 `claim_pending`；待认领的不投递；拉取开始时的补发跳过待认领的 |
| API-15、API-16 Raw Data 列表与参会人筛选项 | 两端都排除待认领的会议 |
| API-17 原文页页头 | 出参加 `claimPending`；公司端对待认领的会议返回「Meeting not found.」 |
| API-18 逐句 | 公司端对待认领的会议返回「Meeting not found.」 |
| devSupport 会议导入 | 不判定，`claim_pending` 为 `false`；撞上待认领的会议时结果为 `SKIPPED`（1.3） |
| Python devSupport 受邀人统计的两个接口 | 排除待认领的会议 |

错误码：新增 `FF_ORGANIZER_DOMAIN_INVALID`（API-44，域名校验不过，`message` 写明哪一个、什么原因）。API-47 的 `meetingIds` 为空或超过 50 个按参数校验失败返回（HTTP 422）。

SQS 消息体不变。认领发的是 `fireflies-meeting-queue` 上现有的 `FIREFLIES_MEETING` 消息，`trigger` 为 `SYNC_NOW`。不新增 `CLAIM` 取值：Python 的消息模型只接受 `DAILY` / `SYNC_NOW`，别的值会解析失败、消息直接删除；而 Python 拿到 `trigger` 只用来打日志。

## 6. 实现

### 6.1 Java（`gstdev-cioaas-web` 的 `fireflies/`）

类与方法的最终命名按 `standards/`，下表按职责列。

| 位置 | 改动 |
|---|---|
| 迁移 `deploy/upgrade_doc/sprint124/V2__ff_organizer_domain_claim.sql` | 三列、一个索引、列注释（第 3 节） |
| 实体 `FfConnectionConfiguration` | 加 `organizerDomains`（jsonb，`List<String>`） |
| 实体 `FfMeetingMetaInfo` | 加 `claimPending`（非空）、`claimedBy`；加 `@DynamicUpdate`：只更新真正改过的列。默认的全列 UPDATE 会把本事务没改过的列按读出时的旧值写回，拉取重写一场待认领会议的原文时，若认领正好在它「读出」与「提交」之间提交，`claim_pending`、`claimed_by`、`dispatched_at` 会被改回旧值，会议回到待认领列表，而消息已经发出。加注解后重写只写原文列和审计列（Hibernate 6.5.3 反编译核过） |
| `FfConfigurationServiceImpl` / `FfConfigurationController` | 加发起人域名的读与整份保存（API-43、API-44）。规范化与校验复用 Email Domain 的那一段，错误码与提示里的名称按名单区分 |
| `FfSyncServiceImpl.pullMeetings` | 把已读出的连接配置里的发起人域名传给写库的方法；导入传空名单，表示不判定 |
| `FfSyncServiceImpl.writeMeeting` | 新建会议时按 1.3 设 `claimPending`；重写已有会议时不动 `claimPending`、`claimedBy`（`copyMeta` 不带这两个字段）；会议是待认领时返回空，调用方不投递 |
| `FfMeetingMetaInfoRepository.findUndispatchedIds` | 条件加 `claimPending = false` |
| `FfMeetingMetaInfoRepository` 新方法 | 认领的条件更新：`claimPending` 为 `true` 才改成 `false` 并写 `claimedBy`，返回改了几行。方法名不用 `claim` 开头，同一个仓储里的 `claimRedispatch` 是另一个意思，可叫 `clearClaimPending` |
| `FfSyncServiceImpl.claimMeetings`（新）、`FfRawDataController` | API-47，放在导入旁边：一次读出这些会议拿到各自的租户，逐场在单独的事务里调上面的条件更新，抢到的再用同一个类里的私有投递方法（「发消息 → 拿到消息 id 才写 `dispatched_at`」）按 Sync now 的方式投递，不另开公开入口。结果枚举 `FfMeetingClaimStatusEnum`；接口返回 `{results: [{meetingId, status}]}` |
| `FfMeetingListQueryRepositoryImpl` | Raw Data 的两条查询加 `claim_pending = false`；待认领列表复用同一套拼接，条件换成 `claim_pending = true`，另加发起人域名筛选与 `organizer` 排序；加一条发起人域名去重查询 |
| `FfRawDataServiceImpl`、`FfRawDataController` | 公司端能否看这场会的判断加「不是待认领」；原文页页头出参加 `claimPending`；待认领列表与发起人域名筛选项（API-45、API-46）也放这里，与 Raw Data 共用排序解析、日期口径与参会人显示名（排序白名单另一份，多一个 `organizer`） |
| 单测 | 判定的六种情况（1.3 的表）；重写不改待认领状态；补发跳过待认领；认领的抢占、三种结果、超过 50 个；Raw Data 两端排除；公司端原文页对待认领的会议返回不存在 |

读过代码、确认不用改的：

- **卡死清扫的丢失补发**（`findLostDispatches`）：只取 `dispatched_at` 非空的会议。
- **名册、专家确认等按会议取租户的接口**：待认领的会议没有会议页，不会带着它的 id 调进来。
- **删除或更换 API key**：不动会议，待认领状态保留。

### 6.2 Web（`src/pages/fireflies/`、`src/services/`）

| 位置 | 改动 |
|---|---|
| `utils/managementParams.ts` | `ManagementTab` 与 `MANAGEMENT_TABS` 加 `unclaimedMeetings`（标签「Unclaimed Meetings」，排在最后） |
| `home/FirefliesManagementPage.tsx` | Tab 内容的分支加 `unclaimedMeetings`。现在不认识的 key 会落到 Raw Data 的默认分支，要显式加 |
| `home/components/cheatSheet/` | Email Domain 块改成可配置（标题、灰字、确认框文案、读写函数由调用方传入），在 Cheat Sheet Tab 里渲染两次，不复制一份组件。删除确认框的正文要能按「是不是最后一个」取不同文案 |
| `home/components/unclaimedMeetings/`（新） | Unclaimed Meetings Tab：表格、筛选、勾选、Claim 按钮、确认框、结果提示；数据 hook 与视图记忆仿 Raw Data |
| `transcript/` | 面包屑与 ← Back 按 `claimPending` 决定回哪个 Tab |
| `services/api/fireflies/`、`services/service/fireflies/` | API-43 ~ API-47 的请求函数与类型；原文页页头类型加 `claimPending` |
| `src/pages/fireflies/README.md`、`services/api/fireflies/README.md` | 补新 Tab 与新接口 |
| 单测 | 域名块两种删除文案；Tab 列表与分支；勾选在翻页、筛选、认领后清空；Claim 按钮文字与置灰；三种结果提示；原文页面包屑 |

### 6.3 Python

| 位置 | 改动 |
|---|---|
| `lg/db/models/models.py` 的会议表映射 | 加 `claim_pending` 映射 |
| `fireflies/domain/repository/meeting_meta_info_repository.py` | 按租户列会议的三个查询（`list_participants_by_organization`、`count_by_participant`、`page_by_participant`）加 `claim_pending` 为 `false` 的条件 |

消息模型、识别、提取都不改。待认领的会议不会被投递，Python 的其余读取都是按会议 id 取，碰不到它们。

### 6.4 提示词

不改。

## 7. 上线顺序与存量

1. 执行 Java 迁移 `sprint124/V2`。
2. Java 与 Web 同批发版；Python 在迁移之后任意时间发版。
3. 上线后各租户的名单都是空的，行为和现在一样。管理员在 Cheat Sheet 页加了第一个域名之后，新拉到的会议才开始过滤。
4. 存量会议不处理：`claim_pending` 都是 `false`，已处理的照旧。sprint124 之前入库的会议没有发起人邮箱，也不会回头去判。

## 8. 已知问题与已接受的风险

1. **被误伤的会议要有人去 Unclaimed Meetings 里找出来认领**。列表里多数会议本来就不该进本租户，会一直留在那里，只增不减；Tab 上不显示数量（第 10 节）。
2. **认领不可撤销**。认错了没有退回的办法，会议会照常识别、提取。
3. **加域名不追溯**。之前因这个域名待认领的会议要手动认领：筛这个域名、表头全选、点 Claim，一次一页，最多 50 场。
4. **删掉最后一个域名等于关掉过滤**。确认框有专门的文案（4.2）。
5. **名单外的会议原文仍然入库，PGM / SA 能看全文**（用户定）。这些会多半不是本租户的业务，比如别家公司的内部会。
6. **外部人发起的本租户业务会议也会待认领**。比如被投公司创始人发的日历邀请。test 的 342 场里没有这种情况，被过滤的都是 Whale Song 和 eSapiens 的域名。
7. **待认领的会议在 72 小时回看窗口内每次拉取都会整场重写**（逐句先删后插），认领后或过了窗口才停。数据不会错，只是多写。
8. **`NOT_DISPATCHED` 的补发依赖本租户下一次拉取**。补发在每次拉取开始时做，每日拉取只跑 Connected、Disconnected 的租户。key 被移除（Unconnected）的租户，重新 Link 后的第一次拉取补上；key 被拒（Failed）的租户，点 Sync now 补上（先补发再拉取，拉取会因 key 被拒而失败，补发不受影响），或 Remove 后重新 Link。在这之前会议停在「已认领、未投递」。
9. **后端不校验调用者是否属于传入的租户**（7 #Q17），认领接口沿用：按会议自身的租户执行，只校验 PGM / SA 角色。
10. **Python 日志里看不出一场会是认领来的**：认领发的消息 `trigger` 是 `SYNC_NOW`；由下一次拉取补发的，带那次拉取的触发方式（每日定时为 `DAILY`）；被卡死清扫补投的为 `DAILY`。认领人记在哪里见 1.6，查谁认领的看会议表的 `claimed_by`。
11. **Java、Web 要同批上线**。只上 Web 时新 Tab 的接口不存在；只上 Java 时没有入口配名单，行为不变。
12. **devSupport 导入撞上待认领的会议（不改，2026-12-10 用户定）**。导入的会议 id 正好等于一场待认领的会议时：原文被整场重写，发起人邮箱被清空（导入的会议没有这个字段），之后它在 Unclaimed Meetings 里没有发起人、也筛不到域名；导入页的结果显示 `Already exists`，提示写的是「已处理过、没有变化」，与实际不符。只发生在测试用的导入页，上线前会封掉。
13. **认领与拉取同时进行（接受）**。拉取每次都会整场重写回看窗口内的待认领会议（第 7 条），认领可能正好落在它重写某场会的那一小段时间里。认领的结果不会被盖掉（6.1 的 `@DynamicUpdate`），剩下两种情况：① 认领已提交、还没写上投递时间时，拉取把这场会当成普通未投递的会议，也投递一次。Python 按会议去重，只处理一次，但审计里记的触发人可能是拉取那一方。② 认领的消息已经发出，拉取还在重写这场会的原文。删旧句子与插新句子在同一个事务里，Python 不会读到空转录；但它的识别、提取、清洗各读一次原文，可能读到不同版本，不检测也不重跑。只在 Fireflies 上这场会的内容恰好变了时才有差别。已提取过、没有改动的会议，Start Extraction 是灰的，没有现成的办法按新原文重提；落到待识别或提取作废的会议，补齐后可以点 Start Extraction 重提。

## 9. 测试

**test 环境验证**（名单配 `goldensection.com`；用 devSupport 按日期范围拉取造数据）

| # | 操作 | 预期 |
|---|---|---|
| 1 | 名单为空时拉取 | 拉到的会议全部自动处理，Unclaimed Meetings 为空 |
| 2 | 配好名单后拉取，其中有名单内、名单外、没有发起人的会议 | 名单内的自动处理；其余两类出现在 Unclaimed Meetings，不在 Raw Data 和 Summary Records |
| 3 | 再拉取一次（同一窗口） | 待认领的会议仍待认领，没有被投递 |
| 4 | 勾选 3 场，Claim | 提示 3 meetings claimed.；3 场从列表消失，出现在 Raw Data；稍后出现在 Summary Records |
| 5 | 两个浏览器同时认领同一场 | 一个成功，另一个提示已被别人认领 |
| 6 | 待认领的会议点 Raw transcript | 能看原文，面包屑回 Unclaimed Meetings |
| 7 | 受邀的公司端用户看 Raw Data | 看不到待认领的会议；认领后能看到 |
| 8 | 把名单外的域名加进名单 | 已待认领的会议不变；之后拉到的同域名会议自动处理 |
| 9 | 删除域名：不是最后一个、是最后一个 | 确认框正文分别是两种文案 |
| 10 | 用会议导入测试页导入一场会 | 自动处理，不进 Unclaimed Meetings |
| 11 | PM 账号打开 `/fireflies?tab=unclaimedMeetings` | 403 |

## 10. 不做

- 不跨租户认领，不提供目标租户的选择。
- 不做撤销认领。
- 名单变更后不自动补认领，也不重新判定已入库的会议。
- 不做跨页全选和「全部认领」。
- 不做 Tab 上的待认领数量提示（2026-12-09 用户定）：列表里多数会议本来就不该进本租户，只有被误伤的要人工处理；显示总数还是别的数也不好定。
- 不做「忽略」或删除待认领会议的操作，也不按时间清理它们的原文。
- 不为认领新增 SQS 的 `trigger` 取值。
- 不为 Unclaimed Meetings 单独设权限。
- 不改 Email Domain 块的标题与文案。

## 11. 已同步的现有文档

下面几处已随本设计一起改（2026-12-09）。

| 文档 | 位置 |
|---|---|
| 开发设计 `dev-design-doc.md` | 第 7 章新增 #Q104，#Q102 加注；0 概述；1.1 表清单的 J1、J2；1.2 的 J1（新列、建行时机）、J2（新列、`organizer_email` 说明、索引、投递与补投）；1.5 迁移文件；第 2 节 PG-01、PG-01c、PG-03 与新增的 PG-01e；3.1 的 API-15、API-16、API-17 与新增的 API-43 ~ API-47；3.4 对账；3.5 新会议链路；3.6 错误码、SQS 消息体、Java 接口补定；4.1、4.4、4.5、4.8；5.1、5.4 |
| 受邀人统计 `participant-analysis-dev-design.md` | 1 数据库的口径说明、4.1 的仓储行：不统计待认领的会议 |
| 导入测试页 `meeting-import-dev-design.md` | 3 接口的 `SKIPPED` 说明与写库步骤：导入不做待认领判定，撞上待认领的会议记 `SKIPPED` |
| 设计 `design-doc.md` | 新增 9.3.7「按发起人域名过滤与认领」、9.7.8「Meeting Organizer Domain」、第十章 #97；第九章开头与 9.1 的页面清单、租户范围、Tab 顺序、权限（四页改五页）；9.2 连接配置字段；9.3.1 入库门槛、不过滤、幂等；9.3.2 的 `organizer_email` 说明与两个新字段；9.3.3 列表范围；9.3.6 权限表；9.7 开头；9.11 开头的「那五页」；第八章 #32；第十章 #91 |
