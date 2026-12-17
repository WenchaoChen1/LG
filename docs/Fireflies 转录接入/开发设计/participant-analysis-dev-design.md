# Fireflies 受邀人统计（devSupport · Participant Analysis）— 开发设计

> 关联文档: [Fireflies 设计](../设计/design-doc.md) · [Fireflies 开发设计](./dev-design-doc.md)

## 0. 概述

**痛点**：大量会议停在 Pending，没法自动提取和入库。会议能不能自动提取，主要看参会人认不认得出来。GS → 创始人会议除外：它不再因参会人认不出而停在待识别（[开发设计](./dev-design-doc.md) 7 #Q101），这类会议的待识别数会下降。

**目的**：按受邀邮箱统计参加的会议数，找出"开会多、但规则认不出来"的邮箱（筛 Unmaintained 后它们按会议数排在最前面），管理员照着去维护 Cheat Sheet 或平台用户。

**范围**：只读统计页。不建表、不加定时任务、不改 Java。

已定口径（2026-11-30 用户定）：

- **实时统计**：每次打开或翻页现算（耗时见第 5 节）。维护完一个人，刷新页面他的 Matched by 就变成命中的规则，筛 Unmaintained 时不再出现。
- **已维护 = 规则识别链 ①~④ 认得出**：GS 自己的域名、平台用户完整邮箱、某家公司独占的域名、Cheat Sheet 邮箱，任一命中即算已维护。
- **Cheat Sheet 忽略有效期**：邮箱在名册任一版本里出现过就算已维护。
- **Pending = 待识别 + 待确认专家**，并各自单列一列：两类都能靠维护人员名单推进（待识别补身份；待确认专家把建议的专长标签维护进此人的 Cheat Sheet，会议重跑后不再需要确认）。待审核等的是管理员在详情页确认，不计入 Pending 列（仍计入会议总数）。
- **待确认专家只给被建议为专家的那位计数**：同场的其他受邀人不计，因为要维护的是他的名册。待识别仍按会议数（会议里有这个邮箱就算）。
- **合成一张表，默认 All**（2026-12-01 用户定）：已维护与未维护的邮箱不再分两个 Tab，同一张表里用 Matched by 列区分，另给 Maintained 下拉筛其中一类，默认 All。已知：默认 All 时已维护的邮箱也参加排序，待识别是「会议里有这个邮箱就算」，GS 自己的人几乎每场都在，按 Pending 排时前排会有不少 `GS domain` 行；要找该维护的人先筛 Unmaintained。
- **展开看会议**（2026-12-01 用户定）：每行邮箱可展开，列出他受邀的会议（时间、标题、Fireflies ID、状态）。加 Status 列；标题带跳转链接；展开区不加状态筛选。

流程：

```
devSupport · Fireflies Management · Participant Analysis
  按组织树选租户 → 筛是否已维护（All / Unmaintained / Maintained）→ 搜索、排序、翻页
        │ GET /api/ai/fireflies/participant-analysis
        ▼
Python participant_analysis_service
  ① 几个单表查询取数，在内存里按邮箱数会议：会议总数 / 待识别 / 待确认专家 / Passed / Invalid
  ② 用识别链的现成匹配把邮箱分成已维护、未维护
  ③ 按是否已维护筛（不筛即全部）→ 搜索 → 排序 → 分页

  点某行邮箱前的 + 展开
        │ GET /api/ai/fireflies/participant-analysis/meetings
        ▼
  按邮箱查受邀名单取一页会议（走索引）→ 补这几场会的状态。不重算上面的统计
```

## 1. 数据库

不新增表，不改表，不加索引（展开行按邮箱查会议用现成的 `idx_ff_meeting_meta_info_participants_gin`）。只读下面这些：

| 数据 | 来源 |
|---|---|
| 受邀邮箱 | `ff_meeting_meta_info.participants`（jsonb 字符串数组；Java 入库时已去空白、转小写、去重） |
| 会议状态 | `ai_ff_meeting_state`，按 `meeting_id = ff_meeting_meta_info.id` 关联 |
| GS 域名 | `ff_connection_configuration` 的邮箱域名（`connection_repo.get_email_domains`） |
| 建议标签 | `ai_ff_expert_candidate`（未软删、`status = 'PENDING'`），经 `participant_id` 关联 `ai_ff_meeting_participant.email` |
| 平台用户 | 本租户及下级机构的管理端用户 + 在营公司的公司端用户（`match_lg_platform`） |
| Cheat Sheet 邮箱 | `ff_cheat_sheet.emails`，本租户全部版本 |

状态列的算法：

| 列 | 条件 |
|---|---|
| Meetings | 该邮箱出现在受邀名单里的会议数 |
| To identify | `meeting_status = 'PENDING'` 且 `pending_reasons` 含 `TO_IDENTIFY` |
| To confirm expert | 会议 `meeting_status = 'PENDING'` 且 `pending_reasons` 含 `TO_CONFIRM_EXPERT`，并且这个邮箱对应的参会人在该会议里有未处理的建议标签；按会议去重 |
| Pending | 上面两列之和（待识别不与其他原因并存，不会重复计数） |
| Passed | `meeting_status = 'PASSED'` |
| Invalid | `meeting_status` 为空且 `identification_result = 'NO_SUBSTANCE'` |

Meetings 可能大于 Pending + Passed + Invalid，差的是：首轮还在处理（没有状态）的会议，以及只剩待审核的 Pending 会议。

待认领的会议（发起人域名不在名单里、还没认领，开发设计 7 #Q104）不统计，也不出现在展开行里：它们不会被处理，里面的受邀人不需要维护。

两个分项口径不同：To identify 按会议数，会议里只要有这个受邀邮箱就计 1，不区分卡住的是不是他本人；To confirm expert 只算他本人被建议为专家的会议。被建议的人不在那场会的受邀名单里（没有邮箱，或邮箱是 AI 对上名册得来的）时不计，也不出现在本页。待确认专家与待审核并存的会议照常计入，确认专家后它仍要等审核。

## 2. 页面

| 编号 | 页面 | 路由 | 入口 | 访问 |
|---|---|---|---|---|
| PG-D2 | Participant Analysis | `/devSupport/fireflies/participantAnalysis` | devSupport 左侧导航：一级 **Fireflies Management**，二级 **Participant Analysis** | 与其他 devSupport 页相同；接口另外要求 PGM / SA |

布局（自上而下）：

1. 页头：标题 Participant Analysis，一句说明。
2. 筛选行：
   - Organization：组织树下拉（同 Portfolio Companies 首页右上角那棵树，数据是登录用户看得到的组织，存量接口 `findByTree`），默认全部展开，可按名称搜索、可清空；必选，进页面不默认选中（统计是整租户现算，不一进来就对树根算一遍）。
   - Email 搜索框（邮箱或域名的一段，不分大小写）。
   - Maintained 下拉：`All`（默认）/ `Unmaintained (n)` / `Maintained (n)`，括号里是该租户各自的邮箱数。
3. 表格 + 分页：已维护与未维护的邮箱在同一张表里（原先分两个 Tab，用户决定 2026-12-01 合并）。分页条同 Fireflies Management 的 Summary Records 列表（用户决定 2026-12-01）：左边范围与总数 `1 - 20 of 336 items`，中间页码，右边每页条数；默认每页 20，可选 20 / 50 / 100（2026-12-17 devSupport 分页统一），不带输入页码跳转。每行最左边有展开按钮，见下「展开行」。

表格列：

| 列 | 说明 | 排序 |
|---|---|---|
| Email | 受邀邮箱 | — |
| Matched by | 认出这个邮箱的那条规则：`GS domain` / `Platform user` / `Company domain` / `Cheat Sheet`；规则认不出的显示橙色 `Unmaintained` | — |
| Meetings | 会议总数 | 可点 |
| Pending | 待识别 + 待确认专家的会议数 | 可点 |
| To identify | 待识别的会议数 | 可点 |
| To confirm expert | 此人被建议为专家、等确认的会议数 | 可点 |
| Passed | Passed 会议数 | 可点 |
| Invalid | Invalid 会议数 | 可点 |

默认排序：Pending 降序，相同再按 Meetings 降序、Email 升序。点列头换排序列，只支持降序 / 升序两态。

状态：没选租户时表格空态提示先选 Organization；加载中表格 loading；接口失败在表格上方显示错误条，不弹全局错误。

**展开行**（API-D3）：

- 展开按钮在 Email 左边，`+` 展开、`−` 收起；可以同时展开多行。
- 第一次展开才请求，带加载中状态；收起再展开不重新请求。
- 翻页、换每页条数、换排序、搜索、换筛选、换租户后，展开的行全部收起。换每页条数、排序、搜索、筛选、租户都回到第 1 页。
- 请求失败在展开区内显示错误和 Retry，不影响外层表格。
- 展开区自己分页：默认每页 20 场，可选 20 / 50 / 100（2026-12-17 devSupport 分页统一），会议时间从新到旧，右下角小号页码和总场数；不超过 20 场不显示分页条。

展开区的列：

| 列 | 说明 |
|---|---|
| Date | 会议开始时间，UTC，格式同 Summary Records 列表（`Jul. 15, 2026 at 10:52 a.m. UTC`） |
| Title | 会议标题，新标签页打开：Passed / Pending 的会议去会议详情页（`/fireflies/meetings/:meetingId`）；Invalid 与还没处理完的会议没有详情页，去原文页（`/fireflies/transcripts/:meetingId`）。没有标题显示 `—` |
| Fireflies ID | 原样显示，不带链接 |
| Status | `Passed` / `Pending · 原因`（`To identify`、`To confirm expert`、`To review`，可以有多个）/ `Invalid` / `Not processed`（首轮没跑完或还没有状态） |

Status 是会议本身的状态，和外层的数字不是一一对应：外层 To confirm expert 只数此人本人被建议为专家的会议，展开区里待确认专家的会议可能更多；只剩待审核的 Pending 会议外层不计入 Pending 列，展开区照常显示。

## 3. 接口

### API-D2 受邀人统计

`GET /api/ai/fireflies/participant-analysis`

**权限**：`require_pgm_or_sa`；租户取 `resolve_tenant(organizationId, 会话租户)`，与 Summary Records 相同。

**查询参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `organizationId` | string | 页面总会传；为空取会话租户 |
| `maintained` | bool，可省 | 不传 = 全部邮箱（页面默认）；`false` = 只要未维护的，`true` = 只要已维护的；空串或其他取值是 HTTP 422 |
| `keyword` | string | 可空；邮箱包含这段文字（不分大小写） |
| `sortBy` | string | `PENDING`（默认）/ `TOTAL` / `TO_IDENTIFY` / `TO_CONFIRM_EXPERT` / `PASSED` / `INVALID` |
| `sortOrder` | string | `DESC`（默认）/ `ASC` |
| `page` / `pageSize` | int | 默认 1 / 50，`pageSize` 上限 200（页面只用 20 / 50 / 100，总是带上） |

**响应** `data`：

| 字段 | 类型 | 说明 |
|---|---|---|
| `unmaintainedCount` | int | 该租户未维护的邮箱数（不受 `keyword` 影响） |
| `maintainedCount` | int | 该租户已维护的邮箱数（不受 `keyword` 影响） |
| `total` | int | 按 `maintained`、`keyword` 筛选后的行数 |
| `items[].email` | string | 受邀邮箱 |
| `items[].matchedBy` | string \| null | 已维护时：`GS_DOMAIN` / `LG_USER_EMAIL` / `LG_USER_DOMAIN` / `CHEAT_SHEET_EMAIL`；未维护为 null |
| `items[].total` / `pending` / `toIdentify` / `toConfirmExpert` / `passed` / `invalid` | int | 第 1 节的六个数 |

错误码沿用 Fireflies 现有口径：没有 token 或不是 PGM / SA `40300`，调 Java 取当前用户失败 `50200`。

### API-D3 某个邮箱受邀的会议

`GET /api/ai/fireflies/participant-analysis/meetings`

**权限**与租户口径同 API-D2。

**查询参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `organizationId` | string | 页面总会传；为空取会话租户 |
| `email` | string | 必填；受邀邮箱，服务端去空白、转小写后按整个邮箱匹配 |
| `page` / `pageSize` | int | 默认 1 / 10，`pageSize` 上限 100（页面默认 20，可选 20 / 50 / 100，总是带上） |

**响应** `data`：

| 字段 | 类型 | 说明 |
|---|---|---|
| `total` | int | 受邀名单里有这个邮箱的会议数 |
| `items[].meetingId` | string | 会议 id，前端拼跳转链接用 |
| `items[].firefliesId` | string | Fireflies ID |
| `items[].title` | string \| null | 会议标题 |
| `items[].startedAt` | string | 会议开始时间，`yyyy-MM-dd HH:mm:ss`，UTC（同 Summary Records） |
| `items[].status` | string \| null | `PASSED` / `PENDING` / `INVALID`；首轮没跑完或还没有状态行为 null |
| `items[].pendingReasons` | string[] | `TO_IDENTIFY` / `TO_CONFIRM_EXPERT` / `TO_REVIEW`，按这个顺序；只在 `PENDING` 时有值 |

按会议时间从新到旧，时间相同按会议 id。错误码同 API-D2；缺 `email` 或分页参数越界是 HTTP 422。

## 4. 实现

### 4.1 Python（`source/fireflies/`）

| 层 | 文件 | 内容 |
|---|---|---|
| 路由 | `interfaces/routes/participant_analysis_routes.py`（新），在 `routes/__init__.py` 挂上 | API-D2、API-D3，只做参数接收与信封 |
| VO | `interfaces/vo/participant_analysis/response.py`（新） | 响应模型（GET，查询参数在路由上声明） |
| DTO | `application/dto/participant_analysis_dto.py`（新） | 查询入参（含排序取值）、行、分页结果 |
| 服务 | `application/service/participant_analysis_service.py`（新） | 主方法只做鉴权、定租户；统计在 `_build_page` 里平铺，见下 |
| 仓储 | `meeting_meta_info_repository.list_participants_by_organization`（新方法） | 本租户全部会议（待认领的除外，7 #Q104）的 `(meeting_id, participants)` |
| 仓储 | `meeting_state_repository.list_statuses`（新方法） | 本租户全部会议的状态、Pending 原因、识别结论 |
| 仓储 | `meeting_meta_info_repository.count_by_participant` / `page_by_participant`（新方法，API-D3） | 受邀名单里有某个邮箱的会议数、其中一页（`participants @> '["邮箱"]'`，会议时间倒序） |
| 仓储 | `meeting_state_repository.list_by_meeting_ids`（已有，API-D3） | 这一页会议的状态 |
| 仓储 | `expert_candidate_repository.list_pending_meeting_participants`（新方法） | 本租户未处理的建议标签落在哪些 `(meeting_id, participant_id)` 上 |
| 仓储 | `meeting_participant_repository.list_by_ids`（已有） | 被建议的参会人的邮箱 |
| 仓储 | `cheat_sheet_repository.list_all_emails`（新方法） | 本租户全部版本的邮箱集合（小写） |
| 复用 | `identification_service.match_lg_platform`、`connection_repo.get_email_domains` | 平台用户与 GS 域名匹配；只把 `_normalize_emails` 的去重从查列表改成查字典（结果不变），一次传入全租户邮箱时不至于慢到平方级 |

服务主方法 `list_participant_analysis(query, *, auth_token)`：

1. 鉴权、定租户，然后把下面几步整个交给 `asyncio.to_thread(_build_page, …)`：全租户的邮箱都要在内存里过一遍，不能占事件循环。
2. 读库：受邀名单、会议状态、被建议为专家的人（`_suggested_experts_by_meeting`：只认现在还待确认专家的会议）、GS 域名、Cheat Sheet 邮箱。
3. `_count_by_email`：逐场会议按状态定类别，给名单里每个邮箱累加；被建议为专家的人在这场会的受邀名单里才给他计待确认专家。
4. `_matched_by`：按识别链顺序给每个邮箱定 `matched_by`——域名在 GS 域名里 → `GS_DOMAIN`；`match_lg_platform` 命中 → 它给的 `match_step`；在 Cheat Sheet 邮箱集合里 → `CHEAT_SHEET_EMAIL`；都不中 → 未维护。
5. 按 `maintained` 筛（不传不筛）→ `keyword` 过滤 → 排序 → 切页，只给切出来的这一页建 DTO，连同未维护 / 已维护各自的邮箱数返回。

不在仓储里写跨表关联：`standards/architecture.md` 1.4 规定仓储只做单表访问，关联在 service 里做。代价见第 5 节。

服务方法 `list_participant_meetings(query, *, auth_token)`（API-D3）：鉴权、定租户，然后在工作线程里 `_load_meetings`——邮箱去空白转小写 → 数总数 → 取一页会议 → 按这一页的会议 id 取状态 → `_meeting_dto` 定每场的状态（有 `meeting_status` 用它，Pending 带排好序的原因；没有状态且识别结论是 `NO_SUBSTANCE` 为 `INVALID`；其余为空）。Invalid 的判定与统计共用 `_is_invalid`。

### 4.2 Web

| 位置 | 改动 |
|---|---|
| `config/routes.ts` | 新增 `/devSupport/fireflies/participantAnalysis`（`hideInMenu: true`，同其他 devSupport 页） |
| `pages/devSupport/_shell/DevSupportShell.tsx` | `NAV_GROUPS` 加一组 `fireflies`（Fireflies Management），含一项 Participant Analysis |
| `pages/devSupport/fireflies/participantAnalysis/`（新） | `index.tsx`、页面组件、`hooks/useParticipantAnalysis.ts`（筛选、排序、分页与每页条数、请求）、`components/OrganizationTreeSelect.tsx`（组织树下拉）、`index.less` |
| 同上目录（API-D3） | `components/ParticipantMeetings.tsx`（展开区的小表格）、`hooks/useParticipantMeetings.ts`（展开区的请求与分页）、`utils/participantMeetings.ts`（状态文字、标题链到哪一页）；页面组件给表格加 `expandable`，展开状态受控 |
| `services/api/fireflies/firefliesAiApi.ts`、`request.ts`、`response.ts`、`dto.ts` | API-D2、API-D3 的请求函数与类型 |
| `services/service/fireflies/firefliesService.ts` | `listParticipantAnalysis`、`listParticipantMeetings`，`assertOk` 后返回 `data` |

页面复用 devSupport 现成的 `PageHeader`、`FilterField`。组织树下拉是本页私有组件：树的取数走 `erlService.fetchErlOrganizationTree`、归一与加载状态复用公共 `components/OrganizationSelect/useOrganizationTree`（同业务端 Fireflies Management 页），不改公共的 `OrganizationSelect` 组件；原先的平铺目录选择器（devSupport `DirectorySelect`，可直接填组织 id）本页不再用。

**发版顺序**（2026-12-01 这次改动）：Python 先于 Web，或同时发——新前端默认不带 `maintained`，旧后端会按「未维护」返回，页面显示 All 实际只有未维护的；Python 先发无害（旧前端总是带 `maintained`）。

### 4.3 Java

不改。

## 5. 性能

本地库合成数据实测（每场 3~7 个受邀邮箱、邮箱几乎不重复，偏坏的情况；实际同一批人反复开会，邮箱数远少于此）：

| 会议数 | 受邀记录数 | 不重复邮箱 | 读库 | 内存里计数、排序 | 合计 |
|---|---|---|---|---|---|
| 1 万 | 5 万 | 3.7 万 | 约 0.1 秒 | 约 0.15 秒 | 约 0.3 秒 |
| 5 万 | 25 万 | 18 万 | 约 0.6~1.2 秒 | 约 0.9~1.4 秒 | 约 1.5~2.6 秒 |
| 20 万 | 100 万 | 74 万 | 约 3.5~4.2 秒 | 约 4.6~5 秒 | 约 8~9 秒 |

5 万场以内实时统计够用；到 20 万场以上再考虑缓存或定时。

对照：同样的数据用一条跨表聚合 SQL（展开受邀名单、左连状态表、按邮箱分组）是 0.13 / 0.8 / 3.9 秒，大约快一倍，但仓储里不允许跨表关联，没有采用。

展开行（API-D3）不走上面的统计：按邮箱查受邀名单命中 GIN 索引，再按主键取一页会议的状态，耗时与租户的会议总数基本无关。

## 6. 测试

| 端 | 文件 | 覆盖 |
|---|---|---|
| Python | `tests/fireflies/test_participant_analysis_service.py` | 各项会议数的口径（含待确认专家只算被建议的人）；分类按识别链顺序（GS 域名 > 平台用户 > 公司域名 > Cheat Sheet）；不筛返回全部、按 `maintained` 筛出的两类互补；keyword、排序、分页；不是 PGM / SA 40300 |
| Python | `tests/fireflies/test_participant_analysis_repositories.py` | 几个新单表查询的条件与绑定参数（只编译 SQL，不连库） |
| Python | `tests/fireflies/test_participant_analysis_routes.py` | 参数默认值与透传、信封、`pageSize` 上限；API-D3 另测缺 `email` 422 |
| Python | 以上三份（API-D3） | 会议从新到旧、各种状态的判定、Passed 不带 Pending 原因、邮箱去空白转小写、分页、租户与权限；两个新查询的条件与排序 |
| Web | `firefliesService.test.ts` | `listParticipantAnalysis`、`listParticipantMeetings` 的参数与失败抛错 |
| Web | `participantAnalysis/hooks/useParticipantMeetings.test.tsx`、`utils/participantMeetings.test.ts` | 展开区的请求、翻页、失败重试、丢弃过期响应；状态文字与标题链接 |
| Web | `participantAnalysis/hooks/useParticipantAnalysis.test.tsx` | 换租户、换筛选、搜索、换排序、翻页、换每页条数后展开的行全部收起；默认不带 `maintained`、每页 20；Maintained 下拉三个选项各自发出的 `maintained`；换每页条数回到第 1 页 |
| Web | `fireflies/components/OrganizationTreeSelect.test.tsx` | 用真的 antd 组件：打开即全部展开；按名称搜索、清空搜索后仍全部展开；点选回调组织 id、清空回调 undefined；组织树还在取时点不开 |

## 7. 不做

- 不在页面上直接维护人员（去 Cheat Sheet 或用户管理页维护）。
- 不加"本人未识别"列（这个邮箱自己在多少场 Pending 里没被认出）：讨论过，暂不做。
- 不做导出、不按域名汇总。
- 展开区不加状态筛选、Fireflies ID 不带链接（2026-12-01 用户定）。
