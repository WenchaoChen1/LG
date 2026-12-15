# 测试用例：Sprint 124（基于 sprint124 分支代码）

> 关联文档: [Fireflies 转录接入设计文档](../Fireflies%20转录接入/设计/design-doc.md) · [Fireflies 转录接入开发设计](../Fireflies%20转录接入/开发设计/dev-design-doc.md) · [docs 目录规范](../CLAUDE.md)

- **用例来源**：三个子仓库 `sprint124` 分支相对 `sprint123` 的代码改动（不是需求文档）。用例里的界面文案、错误码、规则均取自代码与单测。
- **代码基线**：

  | 仓库 | 分支 HEAD | 对比基线（与 `origin/sprint123` 的 merge-base） | 非 merge 提交数 |
  |---|---|---|---|
  | `CIOaas-api` | `5470fd179` | `9f7c4b3c0` | 22 |
  | `CIOaas-web` | `3b9bfc7f2` | `2802dfe0d` | 36 |
  | `CIOaas-python` | `dabacf8d7` | `be32e9b62` | 47 |

- **生成时间**：2026-12-14
- **说明**：本文档由代码静态分析得出，未在任何环境实际执行。凡标「待确认」的预期结果，以实测为准并回填。
- **补充（2026-12-15）**：Manual Sync 的拉取结果由 Redis 改存数据库，并加了拉取统计与识别统计（CIOaas-api `418e616d1`~`dffcc2997`、CIOaas-web `933e06a13`~`6177e98fe`）。发版核对第 3 项、R41 与十一节 TC-109 ~ TC-115、TC-117 已按新代码更新，其余用例的基线不变。

## 阅读说明

### 角色术语

| 简称 | 含义 | 判定方式 |
|---|---|---|
| PGM / SA | Portfolio Group Manager / Super Admin | 管理端用户，且任一角色为超管，或角色菜单含 `seeAllPortfolio` |
| PM | Portfolio Manager | 管理端用户，但不满足上一条 |
| 公司端用户 | Company Admin / Company User | 非管理端用户 |
| 旁听 | silent attendee | Fireflies 出席记录里出席了但没有发言的人 |

### 用例标记

| 标记 | 含义 |
|---|---|
| 【接口】 | 界面上走不到，需用接口工具（带对应角色的 token）直接调用 |
| 【需存量数据】 | 依赖功能屏蔽（见下）之前已经产生的数据；测试环境没有这类数据时跳过并注明 |
| 【视觉】 | 纯样式检查，以浏览器计算样式为准 |
| 【后台】 | 需要查库、看服务日志或看 Redis，需开发 / 运维配合 |

### 本 sprint 最重要的一条背景：三类提取被整体屏蔽

`CIOaas-python` 在 2026-12-09 直接改代码关闭了三类 LLM 提取：**专家证词、跨公司内容、专家标签推测**。没有开关、没有环境变量。影响：

- sprint124 新处理的会议不再产出专家证词行、跨公司内容行、专家建议标签；会议摘要 / 纪要不受影响。
- 同一 sprint 更早开发的几项功能（只补抽证词、证词标题句 `Said by …`、证词 prompt 收紧）在新会议上走不到，只能在屏蔽前的存量数据上验证，对应用例标了【需存量数据】。
- Goldie Base 的 `Cross Company Content`、`Expert Testimony` 两个 Tab 同步隐藏。

### 接口约定

- Java 接口前缀 `/api/web`；业务失败是 **HTTP 200** + `{"success": false, "message": "…"}`；请求体校验失败是 HTTP 422。
- Python 接口前缀 `/api/ai`；业务失败是 **HTTP 200** + `{"success": false, "code": <五位码>, "message": "…"}`；入参校验失败是 HTTP 422。常用码：`40300` 无权限、`40400` 不存在、`40900` 页面过期、`40901` 忙、`42200` 前置条件不满足。

## 测试准备

### 发版核对（先于功能测试）

| 序 | 核对项 | 说明 |
|---|---|---|
| 1 | Java 迁移 `CIOaas-api/deploy/upgrade_doc/sprint124/V1__ff_meeting_organizer_email.sql` 已执行 | **必须先于 Java 发版**。未执行时所有读写 `ff_meeting_meta_info` 的接口都会报错（Raw Data、拉取等） |
| 2 | Python 迁移 `CIOaas-python/sql/migrations/business/V037__sprint123_fireflies_meeting_state_unknown_by_admin.sql` 已**重跑** | sprint123 的文件在本 sprint 被就地追加了第 2~4 段；已执行过旧版的环境要重跑一遍。第 1 段须在 Python 发版前执行 |
| 3 | Java 建表 `CIOaas-api/deploy/upgrade_doc/sprint124/V2__ff_range_sync_run.sql` 已执行 | **先于 Java 发版**。Manual Sync 的结果存 `ff_range_sync_run`（每次按日期范围拉取一行）与 `r_ff_range_sync_run_meeting`（这次新入库、重写的会议）；不执行时 `ddl-auto` 只建表、不建索引与唯一约束。不再用 Redis |
| 4 | Fireflies 回溯配置 | `cio.fireflies.sync.first-lookback-days`（默认 14；uat 7、staging 2、prod 90 且必须显式配置）、`cio.fireflies.sync.lookback-hours`（默认 72；staging 48） |

### 账号

| 账号 | 要求 |
|---|---|
| PGM 或 SA | 角色菜单含 `/devSupport`（进 Dev Support 用）；名下最好有多个组织（验证 `Switch Organizations`） |
| PM | 管理端、角色非超管、角色菜单不含 `seeAllPortfolio`；账号邮箱要出现在若干场会议的 Fireflies 受邀名单里 |
| 公司端用户 | Company Admin 与普通 Company User 各一；账号邮箱出现在若干场会议的受邀名单里 |
| 平台用户（被识别对象） | 至少一个公司端账号、一个管理端账号，账号姓名与邮箱可控（用于说话人绑定与身份判定） |

### 会议数据

- 一个可用的真实 Fireflies API key，已知哪些日期有会议；至少一场会议落在增量回溯窗口之外（验证 Manual Sync）。
- 能控制**受邀邮箱、说话人姓名、出席名单**的会议若干（验证旁听、机器人名、说话人绑定）。可用真实会议或 devSupport 会议导入；导入是否支持出席名单待确认。
- 【需存量数据】屏蔽前留下的：有未处理专家建议标签的会议、证词补抽失败的参会人、已上线的证词与跨公司内容。

---

## 变更清单

### 模块一：PM 的 Raw Data 与原文访问

| # | 类型 | 变更描述 |
|---|---|---|
| R1 | 权限 | PM 打开 `/fireflies` 不再是 403，改为只显示一张 `Fireflies Raw Data` 卡片，列出本人受邀的会议；不显示 Tab 栏与租户下拉 |
| R2 | 权限 | PM 与公司端用户同口径：会议所属租户是「会话机构或其任一上级」，且受邀邮箱包含本人账号邮箱；`organizationId` 入参被忽略；看不到的与不存在的统一返回 `Meeting not found.` |
| R3 | 缺陷修复 | Raw Data 列表排序值并列时追加按行 id 排序，可见范围跨多个租户时翻页不再重复 / 漏行 |
| R4 | 功能 | 原文页页头新增一行 `Invitation emails:` |
| R5 | 功能 | 会议详情页 `Fireflies ID` 后新增 `Raw Data` 链接，新标签页打开，四种状态都有下划线 |
| R6 | 权限 | Goldie Base 的 Knowledge Base `Source` 列：PM 对本人受邀的会议可点 `Fireflies` 链接进原文页 |
| R7 | 样式 | Raw Data 表头与内容左对齐、表头底色、筛选控件外观与 antd Select 对齐 |

### 模块二：Summary Records 列表

| # | 类型 | 变更描述 |
|---|---|---|
| R8 | 功能 | 新增 `Clear filters`：清类型、状态、日期；保留关键词与每页条数；回第 1 页 |
| R9 | 样式 | 搜索框由撑满整行改为定宽 420px |
| R10 | 文案 | 空日期筛选 `All time` 改为 `All dates` |
| R11 | 功能 | 状态徽标去掉 hover 提示 |
| R12 | 样式 | `Pending` 徽标改为金棕字 `#ab7c2e` + 浅米底 `#faecd9`（列表与会议信息卡两处） |
| R13 | 样式 | Summary Records、Cheat Sheet、Raw Data 三个 Tab 的筛选框、表头、表体样式统一 |

### 模块三：Cheat Sheet 与 Configuration

| # | 类型 | 变更描述 |
|---|---|---|
| R14 | 功能 | Cheat Sheet 列表不再显示 `LG user` 标签（编辑弹窗内保留） |
| R15 | 规则 | `Expertise tags` 对所有角色选填（原 LP / Strategic Partner / Exit Partner 必填） |
| R16 | 规则 | 只改专长标签：照常追加新版本，但不再通知 Python 重跑相关会议 |
| R17 | 性能 | 姓名 / 邮箱查重改为窄查询，规则与文案不变（回归） |
| R18 | 样式 | `Needs review` 标签单行；名册弹窗与专家确认弹窗标题到首字段间距 40px → 24px |
| R19 | 文案 | Configuration 新增提示：换 API key 不影响历史数据 |

### 模块四：会议详情页的提示与按钮

| # | 类型 | 变更描述 |
|---|---|---|
| R20 | 功能 | 信息卡的多处提示聚合到左上、合成一句，按固定优先级只显示一条 |
| R21 | 规则 | 存在未处理的专家建议标签时，`Start Extraction` 与 `Confirm & Apply Routing` 都置灰；矩阵上方警告条改为先处理标签 |
| R22 | 规则 | 专长标签变更后不再自动补抽证词，改由 `Start Extraction` 触发（屏蔽期间成功路径不可达） |
| R23 | 功能 | 证词补抽进行中该行 `Save` 置灰（屏蔽期间不可达） |
| R24 | 功能 | 页面过期提示 `This page is out of date. Refresh the page.` 停留 1 秒 → 5 秒 |
| R25 | 文案 | Start Extraction 被未对上的人拦截时的后端文案改为 `Assign or register every unmapped speaker and attendee before starting extraction.` |

### 模块五：参会人识别

| # | 类型 | 变更描述 |
|---|---|---|
| R26 | 功能 | 识别旁听：出席未发言的人落库为特殊说话人（`speakerId` 为 -1、-2…）；与说话人同名、重名、空名、机器人不算 |
| R27 | 功能 | 记录机器人名称识别：先做 Unicode 归一、去不可见字符、形近字母换成拉丁字母，再按关键词判断 |
| R28 | 规则 | 旁听对受邀人的匹配：先走说话人的两步，再多一步「单个英文单词等于邮箱 @ 前的某一段」 |
| R29 | 规则 | 未对上的旁听卡住会议（Pending / To Identify），在会议详情页显示为胶囊，可新建或关联 |
| R30 | 规则 | 旁听不进证词、不参与 AI 推断、不产生名册同名候选；名册变更不因「旁听同名」重跑会议 |
| R31 | 规则 | 说话人绑定优先级：先「姓名完全相同」，无人命中才走「邮箱前缀」（Q99） |
| R32 | 规则 | 按完整邮箱命中的平台用户，角色 / 公司 / 姓名 / 机构全部按 LG 账号，名册只挂关联与专长标签（Q47 修订）；专家确认弹窗里其 `Role` 只读 |
| R33 | 功能 | 参会人邮箱在名册里、但会议当天没有生效版本时，按离会议日期最近的一版预填；登记被拒时弹窗就地切换为编辑弹窗（Q106） |

### 模块六：功能屏蔽

| # | 类型 | 变更描述 |
|---|---|---|
| R34 | 功能下线 | 新会议不再产出专家证词、跨公司内容、专家建议标签 |
| R35 | 功能下线 | Goldie Base 隐藏 `Cross Company Content`、`Expert Testimony` 两个 Tab（含其中的 `Play candidate` 开关） |
| R36 | 功能下线 | 新建 / 编辑公司、公司端用户后，不再触发「只差公司而待识别」会议的自动重新匹配 |

### 模块七：Goldie Base、知识库与 Memory

| # | 类型 | 变更描述 |
|---|---|---|
| R37 | 规则 | 管理端不再请求组织树、不再发送 `organizationId`；数据范围由后端按会话组织解析（Q32） |
| R38 | 规则 | 【接口】Goldie Base contents 在管理端会话无组织时返回空页（原为 `40300`） |
| R39 | 性能 | Knowledge Base、Memory 列表查询移到线程池（回归） |

### 模块八：devSupport

| # | 类型 | 变更描述 |
|---|---|---|
| R40 | 功能 | Dev Support 左侧新增分组 `Fireflies Management`，含 `Participant Analysis`、`Manual Sync` |
| R41 | 新功能 | Manual Sync 页：选租户 + UTC 日期范围（不晚于今天、最多 31 天）拉取会议；不推进 `Last sync`。拉取结果存库，页面以结果卡片显示最近一次的结论、拉取统计与识别统计，识别没处理完时每 10 秒自动刷新 |
| R42 | 新功能 | Participant Analysis 页：按受邀邮箱统计会议数，可展开看该邮箱的会议 |
| R43 | 样式 | Dev Support 下未自带颜色的 hover 提示改为白底 |

### 模块九：Goldie 聊天与知识库召回

| # | 类型 | 变更描述 |
|---|---|---|
| R44 | 缺陷修复 | 知识库命中带 `source_kind`；会议内容不再被称作 uploaded document，找不到时不再建议上传会议转录 |
| R45 | 缺陷修复 | 跨多个知识库空间召回时按相关度排序，不再按空间顺序填满 |

### 模块十：同步、数据与财务

| # | 类型 | 变更描述 |
|---|---|---|
| R46 | 数据 | 拉取会议时入库 Fireflies 的 `organizer_email`（目前没有接口返回该字段） |
| R47 | 缺陷修复 | 财务增长率日期写入前补零为 `yyyy-MM-dd`，预测季节因子不再丢月份 |
| R48 | 缺陷修复 | PDF 的 Futura 字体改从 classpath 读取，不再每页产生临时文件 |

### 模块十一：重构回归

| # | 类型 | 变更描述 |
|---|---|---|
| R49 | 重构 | 前端 `company` dva model 迁到 `src/models` 并清理无调用方的 effect |
| R50 | 重构 | Java `FfAccessSupport` 改为 `FfAccessService`；Python `_claim_meeting` 改写、枚举改名；RAG 删除无调用方的 `recall` |

---

## 测试用例

### 一、PM 的 Raw Data 与原文访问

公共数据：PM 账号邮箱记为 `pm@…`。会议 M1 在 PM 的会话租户且 PM 受邀；M2 在其上级租户且 PM 受邀；M3 在会话租户但 PM 未受邀；M4 PM 受邀但属于无关租户或下级租户。

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-001 | PM 打开 Fireflies Management 只见本人受邀会议的 Raw Data | 公共数据就绪；以 PM 登录 | 打开 `/fireflies` | 不出现 403 页（`Sorry, you are not authorized to access this page.`）；显示面包屑、标题 `Fireflies Management` 和一张 `Fireflies Raw Data` 卡片 |
| | | | 查看页面结构 | 不显示 Tab 栏（Summary Records / Configuration / Cheat Sheet / Raw Data），不显示租户下拉 |
| | | | 查看列表 | 只有 M1、M2；没有 M3、M4 |
| | | | 打开参会人筛选 | 选项只来自 M1、M2 的参会人 |
| | | | 打开浏览器 Network 重新加载页面 | 没有发出组织树请求（`findByTree`）和 `GET /api/ai/fireflies/summary-records`；`GET /api/web/fireflies/meetings` 不带 `organizationId` |
| TC-002 | PM 的地址栏参数与 organizationId 被忽略 | 同 TC-001 | 访问 `/fireflies?tab=cheatSheet&org=<其他租户 id>` | 仍只显示 Raw Data 卡片，列表仍是 M1、M2 |
| | | | 【接口】以 PM 的 token 调 `GET /api/web/fireflies/meetings?organizationId=<其他租户 id>` | 返回结果与不带该参数时一致 |
| TC-003 | PM 打开原文页：受邀可看，其余一律「未找到」 | 同 TC-001 | 在列表点 M1 行末的 `Raw transcript` | 进入 `/fireflies/transcripts/{M1}`（链接不带 `org`），页头与逐句内容正常显示 |
| | | | 把地址栏的 id 改成 M3 | 显示 `Transcript not found`、`No ingested meeting matches this ID.` 和 `Back to Fireflies Meeting Data` |
| | | | 把 id 改成 M4 | 同上 |
| | | | 把 id 改成一个不存在的值 | 同上，与无权时显示一致，不暴露会议是否存在 |
| | | | 【接口】以 PM 调 `GET /api/web/fireflies/meetings/{M3}` 与 `…/{M3}/sentences?fromOrder=0&limit=50` | HTTP 200，`success=false`，`message` 为 `Meeting not found.` |
| TC-004 | PM 仍不能使用其它 Fireflies 管理功能（反向） | 以 PM 登录 | 手输 `/fireflies/meetings/{M1}` | 页面显示 `Meeting not found` |
| | | | 手输某条名册的 Role History 地址 `/fireflies/cheat-sheet/{id}/history` | 页面显示 `Registry entry not found` |
| | | | 【接口】以 PM 调 `GET /api/web/fireflies/connection`、`GET /api/web/fireflies/cheat-sheets`、`GET /api/web/fireflies/connections`、`POST /api/web/fireflies/connection/sync` | 均 `success=false`，`message` 为 `You do not have access to Fireflies.` |
| TC-005 | PM 账号没有邮箱或会话没有机构（边界） | 准备一个账号邮箱为空的 PM（不好构造时跳过并注明） | 打开 `/fireflies` | 列表为空，不报错；参会人筛选项为空 |
| | | | 【接口】按 id 访问任意会议 | `Meeting not found.` |
| TC-006 | 给 PM 加 seeAllPortfolio 后立即成为 PGM | PM 账号 | 给该 PM 的角色勾选 `seeAllPortfolio` 菜单，PM 刷新 `/fireflies` | 显示四个 Tab 与租户下拉，Raw Data 看到所选租户的全部会议 |
| | | | 取消该菜单后刷新 | 回到只有 Raw Data 卡片、只见本人受邀会议 |
| TC-007 | PGM / SA 与公司端用户行为不变（回归） | PGM 账号、受邀的公司端用户账号 | PGM 打开 `/fireflies?tab=rawData` | 四个 Tab 都在；Raw Data 显示所选租户全部会议，包括本人未受邀的 |
| | | | 公司端用户打开 `/fireflies` | 只有 Raw Data 卡片，只见本人受邀、会话机构及其上级租户的会议 |
| | | | 公司端用户手输 `/fireflies/meetings/{id}` | 被重定向到 `/companyOverview?id=…` |
| TC-008 | 管理端权限接口失败时的提示 | 以管理端账号登录；用开发者工具让 `GET /api/web/users/current` 失败 | 打开 `/fireflies` | 不显示 Raw Data；显示错误条 `Could not verify your access. Please try again.` 与 `Retry`（后端给了原因时显示后端原因） |
| | | | 恢复网络后点 `Retry` | 页面正常加载 |
| TC-009 | 可见范围跨租户且会议号重复时翻页稳定 | 上级租户与下级租户各入库了同一个 `firefliesId` 的会议；用下级机构里两场都受邀的用户登录 | 【接口】`GET /api/web/fireflies/meetings?sort=firefliesId,asc&size=1`，从 `page=0` 逐页翻到末页 | 每一行恰好出现一次；行数等于 `totalElements`；没有重复，也没有缺失 |
| | | | 同一请求重复多次 | 每次顺序一致 |
| | | | 以 PGM 查看单个租户的列表（回归） | 顺序与 sprint123 一致 |
| TC-010 | 原文页显示 Invitation emails | 一场有受邀邮箱的会议；一场没有受邀邮箱的会议 | 打开有受邀邮箱的会议原文页 | 页头在 `Date:`、`Time:`、`Duration:`、`Participants:` 下方多出独占一行的 `Invitation emails:`，邮箱以逗号加空格分隔 |
| | | | 核对邮箱内容（Fireflies 侧受邀邮箱含大写、重复、空串） | 全部小写、无重复、无空项，顺序与 Fireflies 原顺序一致 |
| | | | 打开没有受邀邮箱的会议原文页 | 整行不显示，没有空的 `Invitation emails:` 标签 |
| | | | 打开受邀邮箱很多的会议 | 该行按容器宽度自然折行，不截断、不溢出 |
| | | | 分别以 PGM、受邀的公司端用户、受邀的 PM 打开 | 三种角色都能看到这一行（公司端与 PM 是否应看到全部邮箱待产品确认） |
| TC-011 | 会议详情页 Fireflies ID 后的 Raw Data 链接 | 以 PGM 打开任一会议详情页 `/fireflies/meetings/{id}` | 查看信息卡的 `Fireflies ID` | ID 文本右侧有 `Raw Data` 链接 |
| | | | 分别在默认、悬停、键盘聚焦、点击瞬间查看链接 | 四种状态都带下划线 |
| | | | 先在页面上改会议类型（不保存），再点 `Raw Data` | 新标签页打开 `/fireflies/transcripts/{id}?org={会议所属租户 id}`；原标签页的未保存改动还在 |
| | | | 回到原标签页查看链接 | 链接仍带下划线 |
| | | | 在新标签页点面包屑 / Back | 回到 `/fireflies?tab=rawData&org=…` |
| TC-012 | Knowledge Base 的 Source 列：PM 可打开本人受邀会议的原文 | PM 会话组织下有来源为 Fireflies 的知识库行，分别对应 M1（受邀）、M3（未受邀）；另有非 Fireflies 的行 | PM 打开 `/askGoldie/goldieBase` 的 Knowledge Base，查看 `Source` 列 | M1 对应行的 `Fireflies` 是链接；M3 对应行的 `Fireflies` 是纯文字；非 Fireflies 行显示 `Goldie` |
| | | | 点 M1 行的 `Fireflies` | 跳到 `/fireflies/transcripts/{meetingId}`，原文正常显示 |
| | | | 以 PGM / SA 查看同一列表 | 所有 Fireflies 行都是链接 |
| | | | 以受邀的公司端用户查看（回归） | 只有本人受邀会议的行是链接 |
| TC-013 | 【视觉】Raw Data 表头与筛选控件 | 以 PGM 打开 `/fireflies?tab=rawData` | 查看七个可排序列（Meeting ID、Title、Date、Time、Duration、Participants、Ingested at）的表头 | 标题文字左缘与下方内容左缘对齐；表头文字色 `#0d2b56`、底色 `#f7f8fa`；正在排序的列没有额外灰底 |
| | | | 查看工具栏的搜索框、日期、参会人、`All tags` 四个控件 | 文字大小、箭头大小与颜色一致；参会人触发器使用 antd 的下箭头 |
| | | | 选中若干参会人 | 触发器上的数量徽标仍显示 |
| | | | 打开一个非 Fireflies、使用同一多选下拉组件的页面（回归） | 仍是原来的图片箭头 |

### 二、Summary Records 列表

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-014 | Clear filters 的显示条件 | 以 PGM 打开 `/fireflies?tab=summaryRecords` | 不设任何筛选 | 不显示 `Clear filters` |
| | | | 只在搜索框输入关键词并回车 | 仍不显示（关键词不算筛选） |
| | | | 选一个会议类型 | 工具栏末尾（日期筛选之后）出现 `Clear filters` |
| | | | 清掉类型，改选状态 `Pending`；再清掉，改选日期起；再改选日期止 | 四项中任意一项有值时都显示 |
| TC-015 | Clear filters 的清除范围 | 已输入关键词 `board` 并回车；类型、状态、日期起止都已选；每页条数改为 20；翻到第 2 页 | 点 `Clear filters` | 类型回到 `All meeting types`，状态回到 `All statuses`，日期触发框回到 `All dates` |
| | | | 查看搜索框与分页 | 搜索框仍是 `board`；每页仍是 20；回到第 1 页 |
| | | | 查看 Network 里的 `GET /api/ai/fireflies/summary-records` | 不带 `meetingType`、`status`、`dateFrom`、`dateTo`；带 `keyword=board`、`page=1`、`pageSize=20` |
| | | | 查看 `Clear filters` 按钮 | 已消失 |
| TC-016 | 清筛选后进入详情再返回，状态保持 | 接 TC-015 | 点任一会议进入详情页，再用面包屑返回 | 筛选保持已清空状态，关键词与每页条数仍在 |
| TC-017 | 输入关键词后立刻点 Clear filters（边界） | 已选一个状态筛选 | 在搜索框输入新关键词，不回车、不等待，立刻点 `Clear filters` | 筛选被清；约 300 毫秒后新关键词照常生效；最终列表是「无筛选 + 新关键词」的结果 |
| TC-018 | 日期筛选的四种显示文案 | 同 TC-014 | 不选日期 | 触发框显示 `All dates`（不是 `All time`） |
| | | | 只选起始日期 | 显示 `From {date}` |
| | | | 只选结束日期 | 显示 `Until {date}` |
| | | | 两端都选 | 显示 `{From} – {To}` |
| | | | 已选一端后，在另一端尝试选越界日期 | 越界日期不可选（From 不能晚于 To） |
| TC-019 | 状态徽标不再有 hover 提示 | 列表里同时有 `Passed` 与 `Pending` 的会议 | 鼠标悬停在 `✓ Passed` 徽标上 | 不出现任何提示；鼠标是默认箭头 |
| | | | 悬停在 `◷ Pending` 徽标上 | 同上 |
| | | | 全站搜索旧文案 | `AI fully determined the meeting type and participants, and routed all content.` 与 `AI could not determine the meeting type and participants; manual handling is required.` 不再出现 |
| TC-020 | 【视觉】Pending 徽标配色 | 有一场 Pending 会议 | 查看列表 `Status` 列的 `Pending` 徽标 | 字色 `#ab7c2e`、底色 `#faecd9`，不是红色 |
| | | | 进入该会议详情页，查看信息卡的 `Scrub Status` | `Pending` 徽标同色 |
| | | | 查看 `Passed` 徽标 | 配色不变（绿色系） |
| TC-021 | 【视觉】搜索框宽度与三个 Tab 样式统一 | 以 PGM 打开 `/fireflies` | 查看 Summary Records 的搜索框 | 宽 420px，不再撑满整行；窄屏下不超出容器 |
| | | | 在 Summary Records、Cheat Sheet、Raw Data 三个 Tab 间来回切换 | 筛选下拉的文字颜色（`#0d2b56`）、字号、是否加粗看不出差异；表头底色都是 `#f7f8fa`、文字 `#0d2b56` |
| | | | 查看 Cheat Sheet 表体 | 文字色 `#4e5153`；姓名、标签、`History` / `Edit` 链接保留各自的颜色 |

### 三、Cheat Sheet 与 Configuration

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-022 | Cheat Sheet 列表不再显示 LG user 标签 | 名册里有：A 是 LG 用户且来自会议导入；B 是 LG 用户、非会议导入；C 不是 LG 用户、来自会议导入 | 以 PGM 打开 `/fireflies?tab=cheatSheet`，查看 `Name` 列 | A 的姓名下方只有蓝色 `From FF Summary Records`；B 的姓名下方没有任何标签；C 的姓名下方有蓝色 `From FF Summary Records` |
| | | | 全列表查找 `LG user` | 列表中不出现 |
| | | | 点 A 的 `Edit` | 弹窗 `Edit registry entry — {name}` 里 `Name` 标签旁仍有 `LG user` 标签 |
| TC-023 | LP / Strategic Partner / Exit Partner 不选专长标签可保存 | 以 PGM 打开 Cheat Sheet Tab | 点 `Add external party`，Role 选 `LP`，填齐 Name、Email(s)、Organization、Validity period，`Expertise tags` 不选 | `Expertise tags` 标签不带红色 `*`；`Confirm` 可点 |
| | | | 点 `Confirm` 并提交 | 保存成功，列表出现该条，标签为空 |
| | | | 分别用 `Strategic Partner`、`Exit Partner` 各建一条不带标签的名册 | 都保存成功 |
| | | | 全流程留意校验提示 | 不出现 `Please select at least one expertise tag.` |
| TC-024 | 把已有标签删光后保存 | 有一条 Role 为 LP 且带专长标签的名册 | 点 `Edit`，删掉全部专长标签，点保存 | 保存成功；`History` 里多出一个没有标签的新版本 |
| TC-025 | 其余必填项与标签置灰规则不变（回归） | 打开 `Add external party` | 依次只缺 Name、只缺 Email(s)、只缺 Organization、只缺 Role、只缺 Validity period 的 From | 每种情况下 `Confirm` 都置灰 |
| | | | Role 选 `GS staff`（或 `Other`） | `Expertise tags` 置灰 |
| | | | 先选 `LP` 并选两个标签，再改选 `GS staff`，再改回 `LP` | 改到 `GS staff` 时标签被清空；改回 `LP` 后标签不恢复 |
| TC-026 | 会议详情页的各登记弹窗同样选填 | 以 PGM 打开一场有未识别参会人的会议详情页 | 点未识别参会人 → `Create new person`，Role 选 `Exit Partner`，不选标签，有效期包含会议日期 | `Confirm` 可点，可提交成功 |
| | | | 把有效期改成不包含会议日期 | `Confirm` 置灰（该规则未变） |
| TC-027 | 只改专长标签：追加版本但不触发会议重跑 | 名册里有 X；有一场会议因 X 相关而处于 Pending；记录该会议的更新时间 | 编辑 X，只增删专长标签，保存 | 保存成功 |
| | | | 打开 X 的 `History` | 多出一个新版本，标签为新值 |
| | | | 等待数分钟后查看那场 Pending 会议 | 没有被重新识别：更新时间、参会人、状态都没变 |
| | | | 【后台】查看 Java 日志 | 本次保存没有 `Fireflies cheat sheet change notified` |
| | | | 只改 `Area of expertise` 重复上述步骤 | 同样追加新版本、不触发重跑 |
| TC-028 | 改识别相关字段仍触发会议重跑（回归） | 同 TC-027 | 编辑 X，改邮箱（或 Organization、Role、有效期任一），保存 | 新版本落库；相关 Pending 会议随后被重新识别 |
| | | | 同时改标签与邮箱，保存 | 同样触发重跑 |
| | | | 新建一个人（`Add external party`） | 同样触发相关会议重跑 |
| TC-029 | 重名自动加数字后缀（回归） | 租户内已有 `Tom` | 新建 Name 为 `tom`（大小写不同）的人 | 保存后的姓名为 `Tom1` 这类带后缀的形式（取第一个未占用的编号） |
| | | | 再建一个 `Tom` | 得到 `Tom2` |
| | | | 在另一个租户新建 `Tom` | 不加后缀（查重按租户隔离） |
| TC-030 | 邮箱查重（回归） | 租户内 Y 的当前版本邮箱是 `y@new.com`，历史版本里有 `y@old.com` | 新建另一个人，邮箱填 `y@new.com` | 被拒：`This email is already registered to {Y 的姓名} in the Cheat Sheet.` |
| | | | 邮箱改填 `y@old.com`（Y 已经改掉的旧邮箱） | 同样被拒，文案里的人名是 Y |
| | | | 邮箱填 `Y@NEW.COM`（大写） | 同样被拒 |
| | | | 编辑 Y 本人，保留原邮箱保存 | 不报错 |
| | | | 在另一个租户新建邮箱为 `y@new.com` 的人 | 不报错 |
| | | | 在会议详情页走专家确认弹窗，填一个已被别人占用的邮箱 | 同样被拒 |
| TC-031 | 【视觉】Needs review 标签与弹窗间距 | 名册里有一条需复核的记录 | 查看 `Validity period` 列有效期下方的黄色标签 | `Needs review` 在一行内显示，不折行 |
| | | | 打开任一名册弹窗与 `Possible expert — {name}` 弹窗 | 标题到第一个字段 `Name` 的距离约 24px（原 40px） |
| | | | 让弹窗顶部出现错误提示（例如提交一个被占用的邮箱） | 错误条与字段之间的间距正常，不挤压 |
| TC-032 | Configuration 的换 key 提示 | 以 PGM 打开 `/fireflies?tab=configuration` | 查看 `Connection` 区块状态条下方 | 有一行带信息图标的文字：`Replacing the API key does not affect historical data. Meetings already synced stay available.` |
| | | | 分别在已连接、连接失败、未连接（Remove 过 key）三种状态下查看 | 三种状态都显示这一行 |
| | | | Remove 当前 key 后重新 Link 同一个或另一个 key | 之前已同步的会议仍在 Raw Data 与 Summary Records 里（该行为是否有后端保证待确认） |

### 四、会议详情页：提示与按钮

入口：以 PGM / SA 从 Summary Records 进入 `/fireflies/meetings/{meetingId}`。提示指信息卡顶部左侧、`Start Extraction` 按钮左边的那一行金色文字。

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-033 | 提示：必填项未齐时的单条文案 | 分别准备只缺一项的会议 | 打开有未识别参会人的会议 | `Please identify all participants, then re-extract once Start Extraction is active.` |
| | | | 打开有未映射说话人（发过言）的会议 | `Please link all unmapped speakers, then re-extract once Start Extraction is active.` |
| | | | 打开只有未对上旁听的会议 | `Please identify all participants, then re-extract once Start Extraction is active.`（旁听归入 identify all participants） |
| | | | 打开服务端类型本来就是 `Unknown` 的会议 | `Please complete AI Meeting Type, then re-extract once Start Extraction is active.` |
| | | | 把类型选成 GS → Founder 且不选公司 | `Please complete Company, then re-extract once Start Extraction is active.` |
| | | | GS → Founder 且保留两家公司 | `Please keep only one Company for a GS → Founder meeting, then re-extract once Start Extraction is active.` |
| TC-034 | 提示：多项同时缺失时的连接方式 | 一场同时有未识别参会人、未映射说话人、类型为 Unknown 的会议 | 打开会议 | `Please identify all participants, link all unmapped speakers and complete AI Meeting Type, then re-extract once Start Extraction is active.` |
| | | | 把类型改成 GS → LP（类型不再缺） | `Please identify all participants and link all unmapped speakers, then re-extract once Start Extraction is active.` |
| | | | 另找一场既有未识别参会人又有未对上旁听的会议 | `identify all participants` 只出现一次 |
| TC-035 | 提示随草稿实时变化 | 一场信息齐全的 GS → Founder 会议 | 在 Company 里再加一家公司（不保存） | 提示立即变为 `Please keep only one Company for a GS → Founder meeting, …` |
| | | | 删掉多出的那家 | 提示立即消失或回到其它适用的提示 |
| TC-036 | 提示留空的两种情况 | 一场正在提取的会议；一场已识别完整的会议 | 打开正在提取的会议（按钮显示 `Extracting…`） | 提示行为空，按钮仍靠右 |
| | | | 在已识别完整的会议上，把类型**主动改成** `Unknown` | 提示行为空（下一步是 `Confirm & Apply Routing`）；矩阵上方出现警告 `Changing the type to Unknown takes all content below offline when you apply, so editing is paused.` |
| TC-037 | 旧位置的提示已全部移除（反向） | 各类会议 | 查看信息卡底部 | 没有红字 `Please complete: AI Meeting Type, Company.` |
| | | | 查看 Company 字段下方 | 没有红字 `A GS → Founder meeting can keep only one company.` |
| | | | 查看 `Scrub Status` 的 Pending 徽标后面 | 没有问号图标与 `Cross-Company content needs review.` 提示 |
| | | | 全页查找 | 不出现 `Extraction activates once…`、带方括号的 `Please complete [...]`、`link all unmapped attendees` |
| | | | 鼠标悬停在置灰的 `Start Extraction` 与 `Confirm & Apply Routing` 上 | 都没有 hover 提示 |
| TC-038 | 【接口】Start Extraction 的拦截顺序与新文案 | 一场有未对上说话人或旁听的会议；取该会议当前 `updatedAt` | `POST /api/ai/fireflies/meetings/{id}/extraction`，body 带合法 `meetingType`、`companyIds`、`updatedAt` | `code=42200`，`message` 为 `Assign or register every unmapped speaker and attendee before starting extraction.` |
| | | | 换一场只有未对上**说话人**、没有旁听的会议重试 | 同一文案（不区分两者） |
| | | | 换一场既有未识别参会人又有未对上旁听的会议 | 返回排在前面的 `Identify every participant before starting extraction.` |
| | | | `meetingType` 传 `UNKNOWN` | `Select an AI Meeting Type before starting extraction.` |
| TC-039 | 【需存量数据】未处理的专家建议标签阻塞两个按钮 | 一场屏蔽前留下、参会人带 `Possible expert` 徽标（有未处理建议标签）的会议，其它信息齐全 | 打开会议 | `Start Extraction` 与 `Confirm & Apply Routing` 都置灰；提示为 `Please review the participants marked Possible expert first.` |
| | | | 修改会议类型（不保存），查看矩阵上方警告条 | `The meeting type, company or participants have changed. Review the participants marked Possible expert, then click Start Extraction — it regenerates the content below, so editing is paused until then.` |
| | | | 查看矩阵 | 各行内容框、行内 `Save` 与勾选置灰，`Cancel` 可点 |
| | | | 【接口】直接调 Start Extraction | `code=42200`，`message` 为 `{n} suggested expertise tag(s) are still pending review.`，n 为未处理标签数 |
| | | | 逐个打开 `Possible expert` 的参会人处理完标签（保存或删光后保存） | 标签全部处理后按钮按其余规则恢复 |
| TC-040 | 没有未处理标签时的矩阵警告条（回归） | 一场没有建议标签、已提取完成的会议 | 修改会议类型（不保存） | 警告条为 `The meeting type, company or participants have changed. Click Start Extraction first — it regenerates the content below, so editing is paused until then.` |
| | | | 把类型改回原值 | 警告条消失，矩阵恢复可编辑 |
| TC-041 | 专家弹窗保存后不再自动补抽证词 | 一场已提取完成的会议，参会人里有名册中的专家 | 打开该专家的弹窗，修改专长标签并保存 | 保存成功 |
| | | | 观察该参会人胶囊旁 | 不出现 `Testimony backfill in progress` |
| | | | 查看 `Start Extraction` | 不因「只有标签变了」而激活（屏蔽期间） |
| | | | 查看 `Confirm & Apply Routing` | 不因标签变化被置灰 |
| TC-042 | 【接口】只补抽证词的请求在屏蔽期间被拒 | 一场已提取完成的会议，取当前 `updatedAt` | `POST /api/ai/fireflies/meetings/{id}/extraction`，body 带 `testimonyBackfillOnly: true` | `code=42200`，`message` 为 `No expert testimony needs updating. Refresh the page.` |
| | | | `GET /api/ai/fireflies/meetings/{id}` 查看 `testimonyBackfillPending` | 为 `false` |
| TC-043 | 【需存量数据】补抽失败后的 Retry | 一位屏蔽前证词补抽失败的参会人（胶囊旁显示 `Testimony backfill failed ·` 与 `Retry`） | 点 `Retry` | 不调用模型；结束后状态仍是失败；该专家原有的证词行没有被删除或改动 |
| | | | 【接口】对一位状态不是失败的参会人调 `POST /api/ai/fireflies/meetings/{id}/participants/{pid}/testimony-backfill` | `message` 为 `Testimony backfill can only be retried after it has failed.` |
| TC-044 | 页面过期提示停留 5 秒 | 同一场会议开两个标签页 A、B | 在 A 页做一次写操作（例如行内 `Save`） | 成功 |
| | | | 在 B 页（未刷新）点 `Start Extraction` 或行内 `Save` | 顶部出现 `This page is out of date. Refresh the page.`，停留约 5 秒 |
| | | | 观察 B 页 | 不弹框、不自动刷新；手动刷新后可继续操作 |
| | | | 在 B 页（未刷新）打开参会人登记弹窗并提交 | 弹窗关闭，再出现同一条 5 秒提示 |
| | | | 触发一个非过期类错误（例如摘要超过 150 词后保存） | 错误提示仍按默认约 1 秒消失 |
| TC-045 | 行内保存的既有校验（回归） | 一场已提取完成的会议 | 把某行内容清空后点 `Save` | `Content can't be empty.` |
| | | | 把摘要行改成超过 150 个英文单词 | `Save` 置灰，输入框下提示 `Summaries are limited to 150 words (N now).`；【接口】绕过前端直接提交时返回 `A summary can have at most 150 words.` |
| | | | 正常修改一行并 `Save` | 保存成功 |

### 五、旁听（silent attendee）识别

构造方法：准备会议，使 Fireflies 出席名单里有若干没有发言的人。识别在首轮处理、名册变更重跑、定时清扫三处都会重新执行。存量会议不会自动补出旁听，只有再次识别才生成。

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-046 | 出席未发言的人被识别为旁听 | 会议受邀 `shae@gs.com`；说话人 Kelly Moore、Hiedra Castillo；出席名单 Blake Mosher、Hiedra Castillo、Justin Welch、Kelly Moore、Li Wang、Shae VanCleave | 同步并等待该会议处理完成，打开会议详情页 | `Participants` 区在参会人胶囊之后出现旁听胶囊：`Blake Mosher · — (Unidentified)`、`Justin Welch · — (Unidentified)`、`Li Wang · — (Unidentified)` |
| | | | 查看 Shae VanCleave | 不出现在旁听胶囊里（已按姓名绑到 `shae@gs.com`） |
| | | | 查看 Kelly Moore、Hiedra Castillo | 没有对应的旁听胶囊（他们发过言） |
| | | | 【接口】`GET /api/ai/fireflies/meetings/{id}` 查看 `unmappedSpeakers` | 旁听项 `silent: true`、`speakerId` 为负数、`sentenceCount: 0`、`aiSuggestedMatch` 为空、`registryForm.name` 为出席姓名 |
| TC-047 | 与说话人同名、重名、空名不生成旁听 | 说话人 Kelly Moore、`Travis L Johnson`；出席名单含 `Kelly Moore`、`Travis L. Johnson`、`travis l johnson (Unverified)`、`Li Wang`、`li  wang`、`郭振`、`(Unverified)` | 处理该会议后查看旁听 | 没有 Kelly Moore、Travis 的旁听（只差标点、大小写、`(Unverified)` 视为同一人） |
| | | | 查看 Li Wang | 只有一个 `Li Wang` 旁听（重名只留第一个） |
| | | | 查看 `郭振` | 作为旁听出现（中文名有效） |
| | | | 查看只有 `(Unverified)` 的那一项 | 不生成旁听 |
| | | | 把出席名改成 `Li Wang2` 再测 | `Li Wang2` 与 `Li Wang` 是两个人，会各自生成旁听 |
| TC-048 | 记录机器人不成为旁听 | 出席名单含：`Scott's Notetaker`、`Tyce's Fellow Note Taker`、`AI Note-Taker`、`Otter.ai`、`Read.ai`、`Fireflies.ai`、`Fathom`、`SocialLadder - Recorder`、`Meeting Notes`、`Spotlight.ai-Bot`、`Meeting_Bot`、`Wenli's Notetaker Otter.ai` | 处理该会议后查看会议详情页 | 以上名字都不出现在旁听胶囊里 |
| | | | 查看会议状态 | 不因这些机器人而卡在 Pending |
| | | | 打开该会议的原文页 | 出席名单里的原始名字没有被改写 |
| TC-049 | 用形近字母或不可见字符伪装的机器人名仍被识别 | 出席名单含以下名字（肉眼与普通英文无异，造数时按码点替换；本行示例均写成普通英文）：① `Fireflies.ai Notetaker Wenli`，把其中的 i、a、e 换成同形西里尔字母（i→U+0456、a→U+0430、e→U+0435）；② `Eric Penrod's Calendly Notetaker`，把 `Notetaker` 里的 o、e、a 换成西里尔字母（o→U+043E、e→U+0435、a→U+0430）；③ `Acme Notetaker`，在 `Note` 与 `taker` 之间插入零宽空格 U+200B；④ `Boostpoint Notetaker`，在 `Note` 与 `taker` 之间插入变体选择符 U+E0100；⑤ `Notetaker` 全部用数学粗体字母书写（Mathematical Sans-Serif Bold，如 N 为 U+1D5E1） | 处理该会议后查看旁听 | 以上都不成为旁听 |
| TC-050 | 名字里碰巧含关键词的真人不被误判（反向） | 出席名单含：`Abbott Lee`、`Harry Potter.Ai`、`Андрей Иванов`、`Νίκος Παπαδόπουλος`，均未发言、未受邀 | 处理该会议后查看旁听 | 四人都作为旁听出现 |
| TC-051 | 未收录的记录工具名（探索） | 出席名单含 `Gong`、`Zoom AI Companion`、`tl;dv`、`Granola` | 处理该会议后查看 | 按当前代码它们不在识别关键词里，会成为未对上的旁听并卡住会议；是否符合产品预期待确认，记录实际结果 |
| | | | 出席名单含真人 `Bot Smith`、`Jane Fathom` | 按当前代码会被当作机器人、不显示；同样记录实际结果 |
| TC-052 | 旁听按说话人的规则匹配受邀人 | 受邀 `shae@gs.com`，名册里有 Lou Park（邮箱 `lp@fund.com` 也在受邀名单）；出席未发言：`Shae VanCleave`、`Lou Park` | 处理该会议后查看 | 两人都不出现在旁听胶囊里 |
| | | | 【后台】查 `ai_ff_meeting_speaker` | 两行 `speaker_id` 为负；Shae 的 `bind_source=NAME_PREFIX`，Lou Park 的 `bind_source=NAME_EXACT` |
| TC-053 | 旁听的单词名匹配邮箱的一段 | 受邀：`nico.carlson@gs.com`、`filippo_tartari@melboss.com`、`ann.lee@x.com`、`ann-wu@y.com`、`tom.hill@x.com` 与 `tom.h@y.com`（后两个在名册里同属 Tom Hill）；出席未发言：`Nico`、`filippo (Unverified)`、`Ann`、`Tom` | 处理该会议后查看 | `Nico` 绑到 `nico.carlson@gs.com`；`filippo` 绑到 `filippo_tartari@melboss.com`；`Tom` 绑到 `tom.hill@x.com`（两个邮箱同属名册一人，取第一个） |
| | | | 查看 `Ann` | 仍是未对上的旁听（`ann.lee` 与 `ann-wu` 不是同一个名册人） |
| TC-054 | 单词规则不适用的情况（反向） | 受邀 `nico.carlson@gs.com`；`zoe.kim@out.com` 不在受邀名单 | 说话人（发过言）名为 `Carlson` | 不按单词规则绑定（说话人不走这一步），显示为未映射说话人 |
| | | | 旁听名为 `Nico Smith` | 不绑（两个词） |
| | | | 旁听名为 `Zoe` | 不绑（邮箱不在受邀名单） |
| | | | 旁听名为 `郭振`、`Nico 张` | 不绑 |
| | | | 旁听名为 `Nic` | 不绑（必须与邮箱的一段完全相等） |
| TC-055 | 未对上的旁听卡住会议 | 一场会议，参会人与说话人都已识别，只剩一位未对上的旁听 | 查看 Summary Records 列表 | 该会议为 `Pending` |
| | | | 打开会议详情页 | 旁听以 `{name} · — (Unidentified)` 胶囊显示（灰色胶囊带红点、可点击），排在所有参会人胶囊之后；`Start Extraction` 置灰；提示为 `Please identify all participants, …` |
| | | | 观察该会议 | 没有自动提取 |
| | | | 【接口】查看详情的 `identifySubReasons` | 含 `SPEAKER_UNMAPPED` |
| TC-056 | 说话人与旁听的显示顺序 | 一场同时有未映射说话人与未对上旁听的会议 | 查看 `Participants` 区 | 未映射说话人胶囊为 `{name} · {N} sentences (Unmapped speaker)`，旁听胶囊为 `{name} · — (Unidentified)`，二者文案不混用 |
| | | | 【接口】查看 `unmappedSpeakers` 的顺序 | 说话人在前（按 `speakerId` 升序），旁听在后（-1、-2…） |
| | | | 全页查找 | 不出现 `did not speak (Unmapped attendee)`、`this attendee` |
| TC-057 | 为旁听新建人员 | 接 TC-055 | 点旁听胶囊 | 下拉两项：`Create new person`、`Link existing person` |
| | | | 选 `Create new person` | 弹窗标题 `Assign new external party — {旁听姓名}`；`Name` 预填旁听姓名；`Validity period` 的 From 默认会议日期；邮箱不锁定 |
| | | | 填齐后 `Confirm`，在 `Confirm submission` 里确认 | 提示 `External party assigned`；旁听胶囊消失，参会人区多出此人 |
| | | | 查看此人的显示名 | 是名册里的姓名 |
| | | | 查看 `Start Extraction` 与提示 | 若没有其它缺项，按钮按规则恢复、提示更新 |
| TC-058 | 把旁听关联到名册已有的人 | 接 TC-055（另一场），名册里已有对应的人 | 点旁听胶囊 → `Link existing person`，选中名册里的人 | 第二步弹窗标题 `Link existing person — {名册姓名}` |
| | | | 确认提交 | 提示 `Linked to {name}`；旁听胶囊消失 |
| TC-059 | 新建时填的邮箱属于平台用户或已在册 | 接 TC-055（另一场） | `Create new person` 时邮箱填一个 LG 平台用户的邮箱并提交 | 提示 `Identified as an LG platform user — not added to the Cheat Sheet.` |
| | | | 另一场：邮箱填名册里某人当天生效版本的邮箱 | 提示 `Identified as "{name}" from the Cheat Sheet — no new entry was created. To change their details, click their name and edit the entry.` |
| TC-060 | 重复登记同一位旁听（反向） | 一位已登记完成的旁听，记下其 `speakerId` | 【接口】再次以该 `speakerId` 调 `POST /api/ai/fireflies/meetings/{id}/external-parties` | `message` 为 `This speaker is already mapped to a participant.` |
| | | | `speakerId` 传一个不存在的负数 | `Speaker not found.` |
| | | | 同时传 `participantId` 与 `speakerId`，或都不传 | HTTP 422 |
| TC-061 | 登记或同步后，其余未对上的人自动重判 | 受邀 `nico.carlson@gs.com`（已按域名识别）和一个未识别邮箱；旁听 `Nico`、说话人 `Carlson` 都未对上 | 对那位未识别的参会人做名册同步（Link 到名册里的人） | 保存后旁听 `Nico` 自动绑到 `nico.carlson@gs.com`，胶囊消失 |
| | | | 查看说话人 `Carlson` | 仍未对上（说话人不走单词规则） |
| | | | 查看 `nico.carlson@gs.com` 这位参会人的显示名 | 原本没有显示名时，现在显示 `Nico` |
| TC-062 | 只出席未发言的专家不产生证词 | 【需存量数据】或在放开屏蔽后执行：一位名册专家只出现在出席名单、没有发言 | 提取完成后查看矩阵 | 没有该专家的证词行；该专家没有补抽状态 |
| | | | 查看该专家的参会人卡片 | 显示名正常；不会把出席名当作说话人匹配名 |
| TC-063 | 名册新增与旁听同名的人，不触发该会议重跑 | 会议 m-1 有未对上的**旁听** `Jane Doe`；会议 m-2 有未对上的**说话人** `Jane Doe`；记录两场会议的更新时间 | 在 Cheat Sheet 新建 `Jane Doe`（邮箱不在两场会议的受邀名单里） | 保存成功 |
| | | | 等待数分钟后查看 m-2 | 已被重新识别（更新时间变化） |
| | | | 查看 m-1 | 没有重跑，旁听 `Jane Doe` 仍未对上，需要在会议页手工登记或关联 |

### 六、说话人绑定：先姓名完全相同，再邮箱前缀（Q99）

「已知姓名」的来源：按完整邮箱命中的平台用户取 **LG 账号姓名**；名册认出的人取**名册姓名**；按域名认出的人（含 GS 员工）和未识别的人没有已知姓名。页面不直接显示绑定来源，从「说话人挂到了谁」判断；需要精确核对时查 `ai_ff_meeting_speaker.bind_source`。

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-064 | 姓名完全相同优先于邮箱前缀 | 受邀 `john@a.com`（平台用户，账号姓名 John Doe）与 `jsm2024@b.com`（平台用户，账号姓名 John Smith）；说话人 `John Smith` | 处理该会议后打开详情页 | 说话人 `John Smith` 挂在 `jsm2024@b.com` 这位参会人名下，而不是 `john@a.com`（sprint123 会按前缀 `john` 绑到后者） |
| | | | 【后台】查该说话人的 `bind_source` | `NAME_EXACT` |
| TC-065 | 大小写、(Unverified) 与中文名 | 受邀 `lp@fund.com`（名册 Lou Park）、`zw2024@cn.com`（平台用户，账号姓名 张伟）；说话人 `lou park (Unverified)`、`张伟` | 处理后查看 | `lou park (Unverified)` 绑到 Lou Park；`张伟` 绑到 `zw2024@cn.com` |
| TC-066 | 按域名认出的人不参与姓名完全相同（反向） | 受邀 `lw@gs.com`（按 GS 域名识别，名册里挂着 Wei Zhang）、`q1@beta.io`（按公司域名识别，名册里挂着 Dana Wu）；说话人 `Wei Zhang`、`Dana Wu` | 处理后查看 | 两位说话人都没有自动绑定，显示为未映射说话人 |
| TC-067 | 账号没填姓名的平台用户不参与（反向） | 受邀 `n1@z.com`（平台用户，账号没填姓名，名册姓名 Nina Ford）；说话人 `Nina Ford` | 处理后查看 | 说话人 `Nina Ford` 没有自动绑定（不退回使用名册姓名或显示名） |
| TC-068 | 姓名完全相同命中多人 | 受邀 `sam@x.com` 与 `q9@y.com`，两个平台账号都叫 Sam Lee，不是名册里的同一个人；说话人 `Sam Lee` | 处理后查看 | 不绑定；也**不**退回按前缀绑到 `sam@x.com` |
| | | 受邀 `r7@x.com` 与 `zz@y.com`，两个邮箱在名册里同属 Rita Ng；说话人 `Rita Ng` | 处理后查看 | 绑到第一个邮箱 `r7@x.com` 对应的参会人 |
| TC-069 | 邮箱前缀匹配（回归） | 受邀 `jfk@x.com`；说话人 `John F Kennedy`（无人姓名完全相同） | 处理后查看 | 绑到 `jfk@x.com`（前缀可匹配的写法包括 `john`、`kennedy`、`johnkennedy`、`kennedyjohn`、`jkennedy`、`johnk`、`kennedyj`、`johnfkennedy`、`jfk`、`jfkennedy`） |
| | | 受邀 `john@x.com` 与 `smith@y.com`，两个不同的人；说话人 `John Smith`（无人姓名完全相同） | 处理后查看 | 不绑定（命中两个不同的人） |
| | | 受邀 `kelly@acme.io` 与 `kelly@gmail.com`，名册里同属 Kelly Moore；说话人 `Kelly` | 处理后查看 | 绑到第一个邮箱对应的参会人 |
| TC-070 | 名册同步后的重判使用账号姓名 | 平台用户 `ceo@acme.io`，账号姓名 James Wilson，参会人显示名被设成 `Mike`；未映射说话人 `Mike` 与 `James Wilson` | 在会议页对任一参会人做一次登记或名册同步，触发重判 | 说话人 `James Wilson` 绑到该平台用户；说话人 `Mike` 不绑 |
| TC-071 | 标点差异（探索） | 名册姓名 `John F. Kennedy`，说话人 `John F Kennedy` | 处理后查看 | 是否算姓名完全相同没有单测覆盖，记录实际结果并回填 |

### 七、平台用户身份只按 LG 账号（Q47 修订）

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-072 | 公司端平台用户被名册登记成 LP，仍按账号识别为 Founder | `ceo@acme.io` 是公司 Acme 的公司端账号（账号姓名 Carl CEO）；名册里把该邮箱登记为 `LP`；一场受邀名单含该邮箱的新会议 | 处理该会议后打开详情页，查看该参会人 | 角色 `Founder`，公司为 Acme，显示名 `Carl CEO`，机构 `Acme` |
| | | | 查看该参会人的专长标签 | 来自名册的那条记录 |
| | | | 查看会议类型 | 不因名册的 LP 登记而被判成 GS → LP；记录实际判定结果 |
| TC-073 | 管理端平台用户被名册登记成 Founder，仍是 GS staff | `pat@gstvc.com` 是管理端账号；名册把该邮箱登记为 `Founder` / Acme Inc. | 处理一场含该邮箱的新会议并查看 | 角色 `GS staff`，没有公司，机构为本租户的 firm 名称 |
| TC-074 | 登记时填的邮箱是平台用户 | 一场有未识别参会人的会议；`james@techvision.com` 是公司 Acme Inc. 的平台用户（账号姓名 James Wilson）；名册里 `James W` 把它登记为 LP、标签 `Multiples` | 点未识别参会人 → `Create new person`，邮箱填 `james@techvision.com`，提交 | 提示 `Identified as an LG platform user — not added to the Cheat Sheet.` |
| | | | 查看该参会人 | 角色 `Founder`、公司 Acme Inc.、显示名 `James Wilson`、机构 `Acme Inc.`；专长标签 `Multiples` |
| | | | 查看 Cheat Sheet | 没有新增名册条目 |
| | | | 查看会议的 Company 候选 | 多出 Acme Inc. 作为候选（未自动采纳） |
| TC-075 | 名册同步不改平台用户的身份 | 一场已识别的会议里有平台用户 Founder（公司 c-1）；之后在名册里把他改成 `LP` / `Family Office` / 标签 `Pricing` | 在会议页对该参会人做名册同步 | 同步后角色仍 `Founder`、公司仍 c-1、显示名与机构不变；专长标签变为 `Pricing` |
| | | | 查看页面是否提示名册有变需要重新提取 | 只有角色或机构不同不算有变 |
| TC-076 | 平台用户会后换了公司，已识别会议不跟着变 | 一场已识别的会议里有公司 c-1 的平台用户；之后把该账号改挂到公司 c-2 | 在会议页对该参会人做名册同步 | 公司仍是 c-1 |
| TC-077 | 专家确认弹窗里平台用户的 Role 只读 | 【需存量数据】一位带 `Possible expert` 徽标、且是平台用户的参会人 | 点该参会人 | 弹窗 `Possible expert — {name}`；`Name` 与 `Role` 都只读 |
| | | | 查看 `Role` 的值 | 管理端账号为 `GS staff`，公司端账号为 `Founder` |
| | | | 管理端平台用户：查看 `Expertise tags` | 置灰（Role 为 GS staff 时不可选），只能以空标签保存；是否符合预期待确认 |
| | | | 点 `Save` | 不弹 `Confirm submission`；提示 `Expert tags saved` |
| | | | 对比：打开一位已在册、非平台用户的 `Possible expert` | 只有 `Name` 只读，`Role` 可改 |
| | | | 对比：打开一位未入册的 `Possible expert` | 没有只读字段 |
| TC-078 | 会议详情里平台用户的角色预填 | 平台用户 James Wilson（公司端账号）在名册里被登记为 LP | 【接口】`GET /api/ai/fireflies/meetings/{id}`，查看该参会人 | `registryState` 为 `PLATFORM_USER`；`registryForm.role` 为 `FOUNDER`；`clickAction` 为 `NONE` |
| | | | 在页面上点该参会人 | 没有可编辑的登记弹窗 |

### 八、名册当天没有生效版本时按最近一版预填（Q106）

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-079 | 详情页：邮箱在册但会议当天没有生效版本 | 会议日期 2026-07-15，受邀 `p-new@x.com`；名册里 Katherine Moss 只有一个版本，邮箱 `kmoss@pinnacle.com` 与 `p-new@x.com`，有效期从 2026-10-21 起 | 打开会议详情页，点该参会人 | 打开的是编辑弹窗 `Edit external party — Katherine Moss`，而不是新建弹窗 |
| | | | 查看预填 | 邮箱包含 `kmoss@pinnacle.com` 与 `p-new@x.com`；有效期 From 为 2026-07-15（已前移到包含会议日期），To 为空 |
| | | | 直接保存 | 保存成功，该参会人识别为 Katherine Moss |
| TC-080 | 最近版本在会议日期之前 | 会议日期 2026-07-15；名册里 Michael Brown 的版本有效期 2026-01-01 ~ 2026-06-30，邮箱含本场邮箱 | 点该参会人查看预填 | From 仍为 2026-01-01，To 改为 2026-07-15 |
| TC-081 | 前后两版谁更近 | 某人有两个版本：甲 To 为 2026-09-20，乙 From 为 2026-10-04，都含本场邮箱 | 会议日期为 2026-09-25 | 预填取甲 |
| | | | 会议日期为 2026-10-01 | 预填取乙 |
| | | | 会议日期为 2026-09-27（前后各差 7 天） | 预填取乙（一样近时取后面的） |
| | | | 把乙改成不含本场邮箱（只有甲含），会议日期仍为 2026-10-01 | 预填仍取乙，本场邮箱补在邮箱列表最后 |
| TC-082 | 邮箱分属名册里两个人（反向） | 本场邮箱同时出现在 Michael Brown 与 Mike Brown 两个名册人的版本里，会议当天都不生效 | 打开会议详情页，点该参会人 | 仍按未入册处理，打开的是新建流程 |
| TC-083 | 会议日期等于有效期端点（边界） | 名册版本有效期 2026-07-15 ~ 2026-08-15 | 会议日期为 2026-07-15 | 按当天生效处理，正常识别，不走最近版本预填 |
| | | | 会议日期为 2026-08-15 | 同上 |
| TC-084 | 登记被拒时弹窗就地切换为编辑弹窗（参会人来源） | 会议里有一位未识别参会人；`jane@acme.com` 只在 Jane Doe 的旧版本里，Jane Doe 当天生效版本的邮箱是 `jane@new-fund.com` | 点该参会人 → `Create new person`，邮箱填 `jane@acme.com`，`Confirm` → `Yes, submit` | 不显示错误；同一个弹窗的标题变为 `Edit external party — Jane Doe`，没有关闭再打开的动画 |
| | | | 查看表单 | 按 Jane Doe 的那一版预填：`Name` 只读；邮箱含 `jane@new-fund.com` 与 `jane@acme.com`；本场邮箱那一行锁定（不可改、没有删除按钮）；有效期包含会议日期 |
| | | | 点 `Confirm` | 不再弹 `Confirm submission`；提示 `External party updated`；参会人识别为 Jane Doe |
| | | | 打开 Cheat Sheet 里 Jane Doe 的 `History` | 多出一个包含 `jane@acme.com` 的新版本 |
| TC-085 | 同一场景的接口返回 | 同 TC-084 | 【接口】`POST /api/ai/fireflies/meetings/{id}/external-parties`，邮箱填 `jane@acme.com` | `success=false`、`code=42200`；`message` 为 `jane@acme.com is registered to Jane Doe in the Cheat Sheet, but not in the entry effective on the meeting date. Please adjust it in the Cheat Sheet first.`；`data.registryForm` 带 `versionId`、姓名、合并后的邮箱、角色、标签、有效期 |
| | | | 查看 Cheat Sheet | 没有新增条目 |
| TC-086 | 登记被拒（说话人或旁听来源） | 一位未映射说话人；填的邮箱情况同 TC-084 | 点说话人胶囊 → `Create new person`，填该邮箱并提交 | 弹窗切换为 `Edit external party — Jane Doe`；邮箱不锁定 |
| | | | 点 `Confirm` | 提示 `Linked to Jane Doe`；说话人挂到 Jane Doe 名下，弹窗关闭 |
| TC-087 | 被拒但没有可预填的版本（反向） | 表单里填两个邮箱，分别登记在名册的两个人名下 | 提交 | 弹窗不切换；弹窗内红色提示 `These emails are registered to different Cheat Sheet entries ({names}). Please adjust them in the Cheat Sheet first.` |
| TC-088 | 切换后的取消与中途关闭 | 同 TC-084 | 弹窗切换为编辑弹窗后点 `Cancel` | 弹窗直接关闭，不回到新建弹窗；名册没有改动 |
| | | | 重做一次：提交后在请求返回前手动关掉弹窗 | 请求返回后不再弹出编辑弹窗 |
| TC-089 | 切换后把有效期改成不含会议日期（反向） | 同 TC-084，已切换为编辑弹窗 | 把有效期改成不包含会议日期 | 字段下出现提示，`Confirm` 置灰 |

### 九、功能屏蔽：专家证词、跨公司内容、专家标签推测

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-090 | 新会议不再产出证词、跨公司内容与建议标签 | 同步一场此前会产出这三类内容的新会议（有名册专家发言、涉及多家公司） | 等会议处理完成，打开会议详情页的 `Content Routing Matrix` | 会议摘要 / 纪要正常产出；没有专家证词行；没有跨公司内容行 |
| | | | 查看参会人 | 没有人带 `Possible expert` 徽标 |
| | | | 查看 Summary Records 列表 | 该会议不会因「待确认专家」进入 Pending |
| | | | 【接口】`GET /api/ai/fireflies/meetings/{id}` | `testimonyBackfillPending` 为 `false` |
| TC-091 | Goldie Base 隐藏两个 Tab（管理端） | 以管理端账号打开 `/askGoldie/goldieBase` | 查看 Tab 栏 | 只有 `Knowledge Base`、`Memory Settings` |
| | | | 全页查找 | 不出现 `Cross Company Content`、`Expert Testimony` |
| | | | 查看 Network | 没有发出 `GET /api/ai/fireflies/goldie-base/contents` |
| TC-092 | Goldie Base 隐藏两个 Tab（公司端） | Company Admin 与普通 Company User 各一 | Company Admin 打开 Goldie Base | 只有 `Knowledge Base`、`Memory Settings` 两个 Tab |
| | | | 普通 Company User 打开 Goldie Base | 只剩 Knowledge Base 的内容，**不显示 Tab 栏** |
| TC-093 | 旧的 tab 地址回落 | 任一角色 | 访问 `/askGoldie/goldieBase?tab=crossCompany` | 显示 Knowledge Base，不报错、不白屏；地址栏不被改写 |
| | | | 访问 `?tab=expertTestimony` | 同上 |
| | | | 访问 `?tab=abc`（拼错） | 同上 |
| | | | 普通 Company User 访问 `?tab=memorySettings` | 回落到 Knowledge Base |
| | | | 访问旧地址 `/knowledgeBase`、`/memorySettings` | 仍重定向到对应 Tab |
| TC-094 | 新建公司或公司端用户后，待识别会议不再自动匹配公司 | 一场因公司未识别而 Pending 的会议（受邀邮箱域名对应的公司尚未建立） | 新建该公司并保存 | 保存成功 |
| | | | 给该公司新增一个邮箱匹配的公司端用户并保存 | 保存成功 |
| | | | 等待数分钟后查看那场会议 | 仍是 Pending，没有被自动重新匹配公司 |
| | | | 【后台】查看 Java 日志 | 没有 `Fireflies company change notified` |
| | | | 在会议页手工补上公司后走 Start Extraction | 可以正常继续（这类会议现在需要人工处理，替代途径待确认） |
| TC-095 | 【需存量数据】屏蔽前的证词行仍可操作 | 一场屏蔽前已提取、有专家证词行的会议 | 打开会议详情页 | 证词行仍显示 |
| | | | 修改一行证词内容并 `Save` | 保存成功 |
| | | | 调整勾选后点 `Confirm & Apply Routing` | 可以正常应用 |
| TC-096 | 【需存量数据】证词来源句的格式 | 屏蔽前有证词行的会议；会议标题 `GS Monk`，开始时间 2026-11-20 23:30 UTC，专家 Jane Doe（LP，Acme Capital） | 查看署名证词行的来源句 | `Said by Jane Doe (LP at Acme Capital) in the meeting "GS Monk" on 2026-11-20 23:30 UTC` |
| | | | 查看匿名证词行（专家标签 Multiples 与 Pricing） | `Said by an expert in Multiples and Pricing in a meeting on 2026-11-20 23:30 UTC`，不含人名与会议标题 |
| | | | 查看缺机构或缺角色的专家 | 缺的部分连同括号或 `at` 一并省略 |
| | | | 全页查找 | 不出现 `Source: … (Role: …) at …` 这种中间格式（未重新投影的旧条目除外） |
| TC-097 | 【需存量数据】存量证词会议整场重提后的结果（待确认） | 一场屏蔽前有证词行与跨公司行的会议（**不要用仍需保留的数据**） | 修改会议类型后点 `Start Extraction`，等提取完成 | 按代码推断：原有的证词行与跨公司行不再出现；是否为产品预期待确认，记录实际结果 |

### 十、Goldie Base、知识库与 Memory：按会话组织圈定（Q32）

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-098 | 管理端不再请求组织树、不再带 organizationId | 以管理端账号登录 | 打开 `/askGoldie/goldieBase`，查看 Network | 本页没有发起 `findByTree`；`GET /api/ai/file-registry/files/filter-options`、`GET /api/ai/file-registry/files` 的 query 都不含 `organizationId` |
| | | | 切到 Memory Settings | `GET /api/ai/memories` 的 query 不含 `organizationId` |
| | | | 查看公司下拉 | 默认全选，回显 `All Companies`；此时请求不带 `companyIds` |
| | | | 只勾选部分公司 | 请求带 `companyIds`，列表只剩所选公司的数据 |
| TC-099 | 数据范围跟随会话组织 | 一个名下有多个组织的管理端账号；各组织的知识库文件与记忆不同 | 记下当前组织下 Knowledge Base 与 Memory Settings 的数据 | 是当前会话组织的数据 |
| | | | 用头像下拉的 `Switch Organizations` 切到另一个组织，再打开 Goldie Base | 公司下拉、文件列表、记忆列表都变成新组织的数据 |
| | | | 用一个挂在上级组织、名下有多个子组织的管理员登录查看 | 看到的是会话组织的数据，不是组织树第一个子组织的数据（与 sprint123 不同，是否符合预期待确认） |
| TC-100 | 【接口】手工加 organizationId 不改变结果 | 管理端 token；已知另一个组织的 id | `GET /api/ai/file-registry/files?organizationId=<另一个组织>` | 结果与不带该参数时一致，仍是会话组织的数据 |
| | | | `GET /api/ai/memories?organizationId=<另一个组织>` | 同上 |
| TC-101 | 【接口】管理端会话没有组织时返回空页 | 一个会话组织为空的管理端账号（不好构造时跳过并注明） | `GET /api/ai/fireflies/goldie-base/contents` | 返回空页：`items` 为空、`total` 为 0、`canTogglePlaybook` 为 `false`，不是 `40300` |
| | | | `GET /api/ai/memories` | 返回空页，不报错 |
| | | | 不带 token 调 `goldie-base/contents` | 仍返回 `40300` |
| TC-102 | 筛选项接口失败时列表仍可加载 | 管理端；用开发者工具让 `filter-options` 失败 | 打开 Knowledge Base | 公司下拉为空，但文件列表照常查询并显示，不会一直转圈 |
| | | | 让 Memory Settings 的公司集接口失败 | 公司下拉为空，记忆列表照常查询 |
| TC-103 | Knowledge Base 与 Memory 列表（回归） | 管理端与公司端账号各一 | Knowledge Base：按关键词搜索、切换筛选、翻页 | 结果正确；来自聊天上传的文件显示会话标题与上传者；Fireflies 行的 `Source`、Portfolio 显示正常 |
| | | | Memory Settings：切换筛选、翻页 | 结果正确 |
| | | | 一个用户在 Goldie 聊天流式输出时，另一个用户打开大的知识库列表 | 聊天输出不卡顿 |

### 十一、devSupport：菜单与 Manual Sync

入口：管理端头像下拉 `Dev Support`（账号的角色菜单需含 `/devSupport`）。Manual Sync 地址 `/devSupport/fireflies/manualSync`。日期一律按 **UTC** 计算。

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-104 | 新菜单分组与准入 | PGM 账号，角色菜单含 `/devSupport` | 进入 Dev Support，查看左侧菜单 | `RAG Management` 之后、`Tracing` 之前有分组 `Fireflies Management`，下面依次是 `Participant Analysis`、`Manual Sync` |
| | | | 直接访问 `/devSupport/fireflies/manualSync` | `Fireflies Management` 分组自动展开，`Manual Sync` 高亮 |
| | | | 用角色菜单不含 `/devSupport` 的管理端账号直接访问该地址 | 被重定向到 `/company` |
| | | | 用公司端账号直接访问该地址 | 被重定向到 `/companyOverview?id=…` |
| TC-105 | Manual Sync 页面初始状态 | 至少两个租户配了 Fireflies API key | 打开 Manual Sync 页 | 标题 `Manual Sync`；描述 `Pull Fireflies meetings for a chosen date range. Pulled meetings go through the normal identification, extraction and routing flow; meetings already ingested are skipped.` |
| | | | 查看表单 | `TENANT` 下拉占位符 `Select a tenant`，没有默认选中；`DATE RANGE (UTC)` 为空；`Sync` 按钮置灰 |
| | | | 展开 Tenant 下拉 | 每项显示租户名与灰色小字的账号邮箱；Remove 过 key 的租户、从未 Link 的租户不在列表里；key 失效或已断开的租户仍在 |
| | | | 选中一个租户 | 下方出现信息条：`Connected as {邮箱}`、状态（`Connected` / `Failed` / `Disconnected`）、`Last sync` 时间（如 `Jul. 15, 2026 at 10:52 a.m. UTC`，从未成功显示 `—`）、备注 `Manual sync does not change Last sync.` |
| TC-106 | 没有任何租户配 key、以及列表加载失败 | 一个所有租户都没配 key 的环境；或用开发者工具让 `GET /api/web/fireflies/connections` 失败 | 环境里没有配 key 的租户时打开页面 | 显示 `No tenant has a Fireflies API key linked.`，`Sync` 置灰 |
| | | | 让列表接口网络失败后打开页面 | 表单上方错误条 `Failed to load tenants.`；不显示 `No tenant has…` |
| | | | 用有 Dev Support 菜单但不是 PGM / SA 的账号打开页面 | 错误条显示后端原因 `You do not have access to Fireflies.` |
| TC-107 | 日期范围：不能晚于 UTC 今天 | 选中一个租户 | 打开日期选择器 | UTC 今天之后的日期不可选 |
| | | | 在北京时间 00:00–08:00 之间测试（此时 UTC 还是前一天） | 北京时间的「今天」不可选，「昨天」可选 |
| | | | 只选起始日期，不选结束日期 | `Sync` 置灰 |
| TC-108 | 日期范围：最多 31 天（两端都算） | 选中一个租户 | 选 10-01 ~ 10-31 | `Sync` 可点，没有红字 |
| | | | 选 10-01 ~ 11-01（32 天） | 红字 `The range can cover at most 31 days.`，`Sync` 置灰 |
| | | | 起止选同一天 | `Sync` 可点 |
| | | | 换一个租户 | 已选的日期范围保留 |
| TC-109 | 手动同步成功的完整流程 | 一个 key 有效的租户；已知某段日期有会议，其中至少一场在增量回溯窗口之外、尚未入库；记下该租户当前的 `Last sync` | 选该租户与这段日期，点 `Sync` | 按钮变为 `Syncing…` 并置灰；顶部提示 `Sync started.`；表单下方信息条 `Syncing {起} – {止}…`（如 `Syncing Nov. 1, 2026 – Nov. 30, 2026…`） |
| | | | 等待（页面每 5 秒查询一次状态） | 同步结束后 `Syncing…` 信息条消失，表单下方出现结果卡片 `Last date-range sync`：标题旁 `Started {时间} · Finished {时间}`（UTC，格式同 `Last sync`）、`Refresh` 按钮；绿色结论 `Sync finished for {起} – {止}. New meetings appear in Raw Data and are processed automatically.`；下面是 `Pull`、`Identification` 两组计数；按钮恢复为 `Sync` |
| | | | 查看信息条里的 `Last sync` | **与同步前相同** |
| | | | 到 `/fireflies?tab=rawData` 切到该租户 | 该日期范围内的会议已出现，包括回溯窗口之外的那一场 |
| | | | 稍后查看 Summary Records | 新拉到的会议进入正常的识别与提取流程 |
| | | | 核对范围两端 | 开始时间在起始日 00:00 UTC 与结束日 23:59 UTC 的会议都被拉到 |
| | | | 核对 `Pull` 计数 | 共 9 项：`Fetched`、`Filtered out`、`New`、`Rewritten`、`Skipped (already dispatched)`、`Save failed`、`Dispatched`、`Dispatch failed`、`Redispatched (earlier undispatched)`；`New` 等于这次 Raw Data 里新出现的会议数；`Fetched` = `New` + `Rewritten` + `Skipped` + `Save failed` |
| | | | 刚结束时查看 `Identification` | 项目依次为 `Meetings`、`Not dispatched (retried on next sync)`、`Not received yet`、`Processing`、`Passed`、`Invalid`、`Identification failed`、`Pending`（下方小字列出 `To identify` / `To confirm expert` / `To review` 各自的数量与 `A meeting can have several reasons.`）、`Unknown`（下方小字 `Meeting type set by AI, counted apart from the statuses; admin changes excluded.`）；`Meetings` = `New` + `Rewritten`；`Not received yet` 或 `Processing` 大于 0 时，右上角小字带 ` · refreshing every 10 seconds` |
| | | | 停在页面上等待 Python 处理（不点任何按钮） | 计数每 10 秒自动更新；`Not received yet` 与 `Processing` 都变为 0 后，` · refreshing every 10 seconds` 消失、不再自动请求（开发者工具 Network 可见） |
| | | | 识别跑完后与 Summary Records 对照 | 这次新拉会议中 Passed、Pending 的数量一致；`Unknown` 只算首轮识别跑完、AI 判为 Unknown 的会议，不含还在处理的、Invalid 的 |
| | | | 点 `Refresh` | 按钮转圈后计数刷新；让该请求失败时顶部提示 `Could not refresh the sync result.`，卡片保持原样 |
| TC-110 | 已入库的会议不会重复 | 接 TC-109 | 对同一租户、同一日期范围再点一次 `Sync` | 同步成功 |
| | | | 查看 Raw Data | 没有重复的会议 |
| | | | 查看 Summary Records | 已处理的会议没有被重新处理 |
| | | | 查看结果卡片 | `New` 为 0，已入库的会议计入 `Skipped (already dispatched)`；`Identification` 的 `Meetings` 为 0（只统计这次新入库与重写的会议） |
| TC-111 | 与其它同步互斥 | 一个 key 有效的租户 | 在 `/fireflies?tab=configuration` 点 `Sync now`，立刻到 Manual Sync 对同一租户点 `Sync` | 顶部提示 `A sync is already in progress for this tenant.`；不出现表单下方的信息条；按钮保持 `Syncing…` 直到那次同步结束 |
| | | | 等那次同步结束 | 按钮恢复；表单下方不出现完成提示；结果卡片显示的仍是该租户上一次按日期范围同步的结果（`Sync now` 不记结果；从未做过按范围同步时显示 `No date-range sync has run for this tenant yet.`） |
| | | | 页面打开后，在另一个窗口对租户 A 点 `Sync now`，再回本页选中 A | 按钮置灰显示 `Syncing…`、不显示结果卡片，每 5 秒查询状态直到那次同步结束 |
| | | | 反过来：Manual Sync 进行中，到 Configuration 点 `Sync now` | 被拒，提示已有同步在进行 |
| | | | 快速连点两次 `Sync` | 只发起一次（点下后按钮立刻置灰、Tenant 下拉禁用） |
| TC-112 | 租户没有 key 或 key 已失效 | 租户 A 的 key 已失效；租户 B 在页面打开后被 Remove 了 key | 选 B 与一段日期，点 `Sync` | 红色信息条 `This tenant has no Fireflies API key linked.` |
| | | | 选 A 与一段日期，点 `Sync` | 同步结束后红色信息条 `Fireflies rejected the API key. Re-link the key on the Configuration page.`；信息条里的状态变为 `Failed`；结果卡片结论为红色 `Sync failed for {起} – {止}. Check the server log for the reason.` |
| TC-113 | 发起失败与结果不可用 | 选中一个租户与日期范围 | 断网后点 `Sync` | 红色信息条 `Could not start the sync. Please try again.`；按钮恢复可点 |
| | | | 正常发起后，在同步结束前让 `…/sync-range/result` 请求失败 | 结束后蓝色信息条 `Sync ended for {起} – {止}, but its result is unavailable. Check Raw Data or the server log.`；不显示旧的结果卡片；另有提示 `Couldn't load the sync result.` 带 `Retry` |
| | | | 恢复请求后点 `Retry` | 提示消失，显示这次的结果卡片 |
| | | | 让 `…/sync-range/result` 请求失败后选中一个租户 | 先短暂显示 `Loading the last sync result…`，然后是 `Couldn't load the sync result.` 与 `Retry`；不显示 `No date-range sync has run…` |
| | | | 【后台】在同步进行中让后端写不进 `ff_range_sync_run`（需开发配合），同步结束后看页面 | 拉取照常进行；后端返回的是上一次记录，日期范围与这次不同，页面按结果不可用处理（蓝色信息条），不把旧结果当成这次的结论 |
| | | | 同步过程中让状态查询偶尔失败一次 | 页面不提示，5 秒后继续查询 |
| TC-114 | 切换租户时的信息条 | 两个 key 有效的租户 A、B | 对 A 发起同步，进行中切到 B | A 的信息条消失 |
| | | | 对 B 也发起一次同步，再切回 A | 显示 A 自己的 `Syncing {A 的日期范围}…`；结束后显示 A 自己的结果 |
| | | | 两边都结束后再来回切换 | 不再出现「正在同步」 |
| | | | 同步结束后只改日期范围 | 结果卡片仍在；换租户后显示那个租户最近一次的结果；再次点 `Sync` 后卡片隐藏，直到这次同步结束 |
| | | | A 的识别还在自动刷新时切到 B | A 的自动刷新停止；B 的卡片不会被 A 晚到的响应覆盖 |
| TC-115 | 同步中刷新或离开再回来 | 对某租户发起同步 | 同步进行中刷新页面，重新选中该租户 | 按钮置灰并继续等待；结束后结果卡片照样显示这次的结论与计数（结论来自后端记录，不依赖页面是否记得自己发起过）；key 失效时仍会提示被拒 |
| | | | 第二天（超过 24 小时）再打开页面选中该租户 | 仍显示这个租户最近一次按日期范围同步的结果（不再过期） |
| TC-116 | 【接口】日期范围校验 | PGM token；一个配了 key 的租户 | `POST /api/web/fireflies/connection/sync-range?organizationId=…`，body `fromDate` 晚于 `toDate` | `success=false`，`code=FF_SYNC_RANGE_INVALID`，`message` 为 `The date range must end no later than today (UTC) and cover at most 31 days.` |
| | | | `toDate` 为 UTC 明天 | 同上 |
| | | | 范围 32 天 | 同上 |
| | | | 范围恰好 31 天；`fromDate` 等于 `toDate`；`toDate` 为 UTC 今天 | 都受理，返回 `{"syncing": true}` |
| | | | 缺 `fromDate` 或 `toDate` | HTTP 422，`Verification fails` |
| | | | 日期格式写成 `2026/12/01` | 按代码推断会落到通用错误（HTTP 500），记录实际返回 |
| | | | 范围不合法且租户没有 key | 返回 `FF_SYNC_RANGE_INVALID`（范围校验在前） |
| | | | 租户没有 key、范围合法 | `code=FF_NOT_CONNECTED`，`message` 为 `Link a Fireflies API key before syncing.` |
| | | | 以 PM 或公司端 token 调用 | `You do not have access to Fireflies.` |
| TC-117 | 【接口】同步结果查询 | PGM token | 一次成功的范围同步结束后，`GET /api/web/fireflies/connection/sync-range/result?organizationId=…` | `data.status` 为 `SUCCEEDED`；`fromDate` / `toDate` 等于请求的日期（`yyyy-MM-dd`）；`startedAt`、`finishedAt` 有值；`pull` 含 `fetched`、`filtered`、`inserted`、`rewritten`、`skipped`、`writeFailed`、`dispatched`、`dispatchFailed`、`redispatched`；`identification` 含 `total`、`undispatched`、`notReceived`、`processing`、`passed`、`pending`、`toIdentify`、`toConfirmExpert`、`toReview`、`invalid`、`failed`、`unknown`；都是非负整数；不再有 `succeeded` 字段 |
| | | | 用失效的 key 触发一次范围同步，结束后查询 | `status` 为 `FAILED`，已累加的计数照样返回 |
| | | | 新一次范围同步刚开始时查询 | 返回这次的记录：`status` 为 `RUNNING`，`finishedAt` 为 null，计数为 0 |
| | | | 查询一个从未做过范围同步的租户 | `data` 为 null |
| | | | 做一次 `Sync now` 后查询 | 结果不变（`Sync now` 与每日定时不记结果） |
| | | | 查询另一个租户 | 结果互不串 |
| | | | 核对计数关系 | `identification.total` = `pull.inserted` + `pull.rewritten`；`toIdentify` + `toConfirmExpert` + `toReview` 可以大于 `pending`；`unknown` 不和各状态相加 |
| | | | 隔几分钟再查同一次结果 | `pull` 不变；`identification` 随 Python 处理变化（`notReceived`、`processing` 减少，`passed`、`pending` 等增加） |
| | | | 【后台】管理员把这次拉到的某场会议改成 Unknown 后再查 | `identification.unknown` 不变（不含管理员手改） |
| | | | 【后台】查库 | `ff_range_sync_run` 该租户最新一行的状态、日期、各计数与接口一致；`r_ff_range_sync_run_meeting` 中该 `run_id` 的行数 = `inserted` + `rewritten`；Redis 里不再有 `fireflies:range-sync-result:*` |
| TC-118 | 【接口】已连接租户列表 | 租户分别处于已连接、key 失效、已断开、Remove 过 key、从未 Link | PGM 调 `GET /api/web/fireflies/connections` | 只返回前三类；按租户名不区分大小写升序；每项含 `organizationId`、`organizationName`、`accountEmail`、`status`、`lastSuccessSyncAt`、`syncing`；不含 key 原文或掩码 |
| | | | 某租户正在同步时调用 | 该租户 `syncing` 为 `true` |
| | | | 用租户 A 的 PGM 调用 | 能看到其它租户（设计如此） |
| TC-119 | Sync now 与连接状态（回归） | 一个 key 有效的租户 | 在 Configuration 点 `Sync now` | 行为与 sprint123 一致；成功后 `Last sync` 更新为本次时间 |
| | | | 首次 Link 一个新租户 | 回溯拉取的天数等于该环境的配置值 |

### 十二、devSupport：Participant Analysis 与提示样式

地址 `/devSupport/fireflies/participantAnalysis`。统计对象是会议的**受邀名单**，不是说话人或出席名单。

建议数据集（一个租户内）：

| 会议 | 受邀邮箱 | 会议状态 |
|---|---|---|
| m1 | amy、dan | Pending，待识别 |
| m2 | amy、bob、dan | Pending，待识别 |
| m3 | bob、dan、eve | Passed |
| m4 | amy、fay | Invalid（无实质内容） |
| m5 | gil、dan、amy | Pending，待确认专家（被建议为专家的是 gil）+ 待审核【需存量数据】 |
| m6 | gil、cat | Pending，仅待审核 |
| m7 | cat | 刚入库，还没有处理结果 |

维护情况：dan 属于 GS 域名；gil 在名册里；eve 是平台账号（完整邮箱命中）；fay 的域名属于某家平台公司；amy、bob、cat 未维护。

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-120 | 页面初始状态与组织选择 | PGM 账号，有 Dev Support 菜单 | 打开 Participant Analysis | 标题 `Participant Analysis`；描述 `Invited emails ranked by meeting count. Maintain the top unmaintained ones in the Cheat Sheet or as platform users to raise the match rate.` |
| | | | 查看表格 | 没有默认选中的组织；表格空态 `Select an organization first.`；没有发出统计请求 |
| | | | 打开 Organization 下拉（占位符 `Select an organization`） | 组织树全部展开；输入名称可搜索，只留命中的分支；清空搜索词后恢复全部展开 |
| | | | 选一个组织 | 表格加载；`Pending` 列头处于降序状态 |
| | | | 清空组织 | 表格清空，回到 `Select an organization first.`，`Maintained` 下拉里的数量消失 |
| TC-121 | 统计口径 | 建议数据集就绪；选中该组织 | 核对每个邮箱的 `Meetings / Pending / To identify / To confirm expert / Passed / Invalid` | amy `4 / 2 / 2 / 0 / 0 / 1`；bob `2 / 1 / 1 / 0 / 1 / 0`；cat `2 / 0 / 0 / 0 / 0 / 0`；dan `4 / 2 / 2 / 0 / 1 / 0`；eve `1 / 0 / 0 / 0 / 1 / 0`；fay `1 / 0 / 0 / 0 / 0 / 1`；gil `2 / 1 / 0 / 1 / 0 / 0` |
| | | | 核对 `Pending` | 等于 `To identify` + `To confirm expert` |
| | | | 查看 m5 对 amy、dan 的影响 | 只计入 `Meetings`，不计入 `To confirm expert`（只给被建议为专家的 gil 计） |
| | | | 查看 m6、m7 对 cat 的影响 | 只计入 `Meetings`，不进任何分项 |
| | | | 没有 m5 这类存量数据时 | gil 的 `To confirm expert` 为 0，其余不变；在执行记录里注明 |
| TC-122 | Matched by 列 | 同 TC-121 | 查看各邮箱的 `Matched by` | dan `GS domain`；eve `Platform user`；fay `Company domain`；gil `Cheat Sheet`；amy、bob、cat 显示橙色 `Unmaintained` |
| | | | 把 gil 的名册版本有效期改成不含任何会议日期后刷新 | gil 仍是 `Cheat Sheet`（名册不看有效期，任意版本里有这个邮箱就算已维护） |
| TC-123 | Maintained 筛选 | 同 TC-121 | 查看 `Maintained` 下拉 | 选项 `All`、`Unmaintained (3)`、`Maintained (4)`；默认 `All` |
| | | | 选 `Unmaintained` | 只剩 amy、bob、cat；下拉里的两个数量不变；请求带 `maintained=false` |
| | | | 选 `Maintained` | 只剩 dan、gil、eve、fay；请求带 `maintained=true` |
| | | | 选回 `All` | 七个邮箱都在；请求不带 `maintained` |
| | | | 在邮箱很多的租户查看数量 | 千位带逗号，如 `Unmaintained (1,234)` |
| TC-124 | Email 搜索 | 同 TC-121 | 在 `Email` 框（占位符 `Email or domain`）输入 `GS.COM`，不回车 | 表格不变 |
| | | | 回车 | 只剩邮箱里包含 `gs.com` 的行（不分大小写）；`Maintained` 下拉里的两个数量不变 |
| | | | 换一个组织 | 输入框文字与关键词都保留，带着关键词查新组织 |
| | | | 点输入框的清除按钮 | 是否立刻重新查询取决于组件行为，记录实际结果 |
| TC-125 | 排序 | 同 TC-121，筛选为 `All` | 查看默认顺序 | 按 `Pending` 降序；并列时按会议数降序、邮箱升序，即 amy、dan、bob、gil、cat、eve、fay |
| | | | 点 `Meetings` 列头 | 先降序；再点变升序；继续点在降序与升序之间切换，不会回到不排序 |
| | | | 依次点其余数字列 | 同一时间只有一列处于排序状态；排序由服务端完成 |
| | | | 尝试点 `Email`、`Matched by` 列头 | 不可排序 |
| TC-126 | 分页 | 一个受邀邮箱超过 50 个的组织 | 查看分页条 | 默认每页 50；可选 10 / 20 / 50；合计文案如 `1 - 50 of 336 items` |
| | | | 翻到第 2 页后把每页改成 20 | 回到第 1 页 |
| | | | 翻到第 2 页后换筛选、搜索或排序 | 都回到第 1 页 |
| TC-127 | 展开邮箱查看会议 | 同 TC-121 | 点 amy 行左侧的展开图标 | 展开区列 `Date`、`Title`、`Fireflies ID`、`Status`；按会议时间从新到旧 |
| | | | 查看 `Status` | m1、m2 为 `Pending · To identify`；m4 为 `Invalid`；m5 为 `Pending · To confirm expert, To review` |
| | | | 展开 cat | m6 为 `Pending · To review`；m7 为 `Not processed` |
| | | | 查看总数不超过 10 场的展开区 | 不显示分页条，也不显示 `{N} meetings` |
| | | | 展开一个会议超过 10 场的邮箱 | 每页 10 场，合计文案 `{N} meetings`；翻页只影响这个展开区 |
| | | | 同时展开多行 | 可以同时展开 |
| | | | 换排序或翻外层表格的页 | 已展开的行全部收起 |
| TC-128 | 展开区的会议标题链接 | 同 TC-127 | 点一场 `Passed` 或 `Pending` 会议的标题 | 新标签页打开 `/fireflies/meetings/{meetingId}?org={组织 id}` |
| | | | 点一场 `Invalid` 或 `Not processed` 会议的标题 | 新标签页打开 `/fireflies/transcripts/{meetingId}?org={组织 id}` |
| | | | 查看没有标题的会议 | 标题显示 `—`，仍可点击 |
| | | | 回到原标签页 | 筛选与展开状态保持不变 |
| TC-129 | 错误处理 | PGM 账号；另备一个有 Dev Support 菜单但不是 PGM / SA 的账号 | 用非 PGM / SA 账号选组织 | 表格上方错误条显示后端原因 `Only Portfolio Group Managers and Super Admins can do this.`；表格为空 |
| | | | PGM：断网后换一个筛选 | 错误条 `Failed to load participant analysis.` |
| | | | 恢复网络后再改任一查询条件 | 错误条消失，数据恢复 |
| | | | 断网后展开一行 | 展开区红字 `Failed to load meetings.` 与 `Retry`；外层表格不受影响 |
| | | | 恢复网络后点 `Retry` | 展开区加载成功 |
| | | | 快速连续切换组织与筛选 | 只显示最后一次请求的结果，不出现旧数据闪回 |
| TC-130 | 【接口】参数校验 | PGM token | `GET /api/ai/fireflies/participant-analysis`，分别传 `pageSize=201`、`page=0`、`sortBy=EMAIL`、`sortOrder=UP`、`maintained=all` | 均为 HTTP 422 |
| | | | `GET /api/ai/fireflies/participant-analysis/meetings`，分别缺 `email`、`email=`（空）、`page=0`、`pageSize=51` | 均为 HTTP 422 |
| | | | 受邀名单里混有不含 `@` 的值的会议 | 该值不成行，其余邮箱照常统计 |
| | | | 邮箱参数带大写与首尾空格 | 按小写、去空格后的邮箱查询 |
| TC-131 | 【视觉】Dev Support 下的 hover 提示为白底 | 进入任一 Dev Support 页面 | 鼠标悬停左下角用户卡 | 提示 `Back to Portfolio` 为白底、深灰字、白色箭头，清晰可读 |
| | | | 悬停 Participant Analysis 六个数字列的列头 | 排序提示同样是白底深灰字 |
| | | | 抽查 `/devSupport/chatManage` 的时间列、`/devSupport/llm` 的模型名、`/devSupport/tracing` 的提示 | 都是白底深灰字 |
| | | | 抽查本来就自带白底的提示（如 Benchmark Entry 页） | 外观不变 |
| | | | 点用户卡回到 `/company`，悬停业务页面里的提示 | 外观与 sprint123 一致，不受影响 |

### 十三、Goldie 聊天与知识库召回

模型输出不固定，以下聊天类用例用「不出现某些说法」作为判定标准。

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-132 | 会议纪要不被称作上传的文档 | 当前账号可见范围内有已处理的会议纪要，其中有一条只有这场会议提到的信息 | 在 Goldie 聊天里问这条信息 | 回答引用该会议内容，称其为 meeting notes 并带会议条目标题，如 `According to the meeting notes **<标题>**, …` |
| | | | 检查回答全文 | 不出现 `uploaded document`、`uploaded on`、「上传于」；不给会议内容附上传时间 |
| TC-133 | 找不到会议内容时不建议上传转录 | 同上 | 问一个知识库里没有的、与会议相关的问题 | 回答说明没有找到相关内容，如 `I couldn't find anything about this in your knowledge base`；不建议用户上传会议转录 |
| TC-134 | 上传的文档仍按文档引用（回归） | 知识库里有一份上传的文档 | 问这份文档里的内容 | 回答仍以文档名与上传时间的形式引用 |
| TC-135 | 问会议上谈过什么时会去查知识库 | 有已处理的会议纪要 | 问「上次和某某公司的会上谈了什么」或「专家怎么看某个市场」 | 回答基于知识库检索到的会议内容，而不是直接说不知道 |
| TC-136 | 【需存量数据】证词与跨公司内容的称呼 | 屏蔽前已入库的专家证词与跨公司内容 | 问只有某条署名证词能回答的问题 | 回答称其为 expert testimony，说话人取 `Said by` 后面的人；会议标题里出现的其他人名不被当作说话人 |
| | | | 问只有某条匿名证词能回答的问题 | 回答不猜测是谁说的 |
| | | | 问只有跨公司内容能回答的问题 | 回答称其为 cross-company insights，不猜测出自哪家公司或哪场会议 |
| TC-137 | 跨多个知识库空间召回按相关度排序 | 一个可见公司较多的管理端账号（公司知识库空间多）；某场会议纪要里有一条与提问高度相关、而各公司知识库里只有弱相关内容 | 在 Goldie 聊天里问这条内容 | 回答能引用到那条会议内容（sprint123 下可能被排在前面的公司知识库内容挤掉） |
| | | | 在 Dev Support 的 RAG 召回测试页，不选空间或选多个同类型空间，输入同一问题 | 结果按相关度排序，最相关的那条排在前面，而不是「先选的空间的片段排前面」 |
| TC-138 | 单个空间的召回（回归） | 同上 | 在 RAG 召回测试页只选一个空间检索 | 结果顺序与 sprint123 一致 |
| | | | 只有一条命中的检索 | 正常返回，不报错 |

### 十四、同步、数据与财务

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-139 | 【后台】会议发起人邮箱入库 | Java 迁移已执行；一个 key 有效的租户 | 核对表结构 | `ff_meeting_meta_info` 有 `organizer_email` 列 |
| | | | 做一次 `Sync now` 或 Manual Sync 拉到新会议后查库 | 新会议的 `organizer_email` 为小写，与 Fireflies 里的发起人一致；Fireflies 没给时为 NULL |
| | | | 查看 sprint124 之前入库的会议 | 为 NULL（不回填） |
| | | | 用 Manual Sync 覆盖一场已处理过的旧会议后再查 | 仍为 NULL（已投递的会议不更新） |
| TC-140 | 增加拉取字段后同步仍正常（回归） | 真实可用的 Fireflies key | 做一次 `Sync now` | 正常拉到会议；连接状态保持 `Connected` |
| | | | 等一次每日定时拉取 | 同样正常 |
| | | | 【后台】查看日志 | 没有成批的 `Fireflies transcript changed after dispatch` 警告 |
| TC-141 | 【后台】Python 迁移重跑后的索引 | Python 迁移 V037 已重跑 | 在业务库执行 `\d ai_ff_routing_row` | 有索引 `idx_ai_ff_routing_row_company`；没有 `idx_ai_ff_routing_row_tab` |
| | | | 公司端普通用户打开 Knowledge Base、下载文件、在聊天里检索 | 功能正常（该索引只影响性能） |
| TC-142 | 重复点击与重复消息不产生重复处理（回归） | 一个 key 有效的租户 | 短时间内多次点 `Sync now` | 第二次起提示已有同步在进行 |
| | | | 同步完成后查看 Summary Records | 每场会议只有一条记录，没有重复处理的痕迹 |
| | | | 对一场已处理完成的会议再触发一次覆盖它的同步 | 该会议状态与内容不变 |
| TC-143 | 【后台】增长率日期统一为 10 位 | 测试库 `financial_growth_rate` 里有 `date` 不是 10 位的行（如 `2024-9-01`、`2022-09-01 00:00:00`）；记下对应公司 | 触发该公司重算（提交一次财务手工录入，或等每日 23:00 UTC 的定时任务） | 该公司的行全部变为 `yyyy-MM-dd`，例如 `2024-9-01` 变为 `2024-09-01`，`2022-09-01 00:00:00` 变为 `2022-09-01` |
| | | | 执行 `SELECT count(*) FROM financial_growth_rate WHERE date !~ '^[0-9]{4}-[0-9]{2}-[0-9]{2}$'` | 该公司不再有不合格的行 |
| | | | 查看没有 QuickBooks 连接、或有效数据不足 2 个月的公司 | 旧行保留不变（预期） |
| TC-144 | 预测的季节因子不再丢月份 | 一家同行组里包含上述脏日期公司的目标公司；记下重算前的预测值 | 重算后查看该公司的预测，重点看脏日期对应的月份 | 该月的预测值有小幅变化（此前被跳过的月份重新参与计算）；变化幅度的验收口径待产品确认 |
| | | | 【后台】查看日志 | 不再出现 `skip growth rate with unexpected month key` |
| | | | 查看日期本来就规范的公司（回归） | 增长率与预测结果不变 |
| TC-145 | 财务 PDF 的字体 | 一家有财务数据的公司 | 导出财务 PDF（Financial Statements 的导出） | 正常生成；字体与 sprint123 一致（Futura PT Medium），没有回退字体、乱码或版式位移 |
| | | | 查看多页报告（含空财务页、Financial Entry 分页） | 每一页字体都正常 |
| | | | 连续导出多次、并发导出 | 都成功 |
| | | | 【后台】查看服务器临时目录 | 不再新增 `futura-pt-medium*.ttf` 文件 |
| TC-146 | Benchmark 报告 PDF 的字体 | 可生成 Benchmark 报告的公司 | 生成一份 Benchmark 报告 PDF | 正常生成，字体外观与 sprint123 一致 |

### 十五、重构回归

以下提交声明没有行为变化，按范围做回归。

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-147 | 公司相关页面（前端 company model 迁移与清理） | 管理端账号 | 打开 `/company` | 列表正常加载；分组切换、搜索、导出、Benchmarking 都正常 |
| | | | 打开 `/company/sdp?id=…` | 页面正常，含 Products Settings 与趋势对比 |
| | | | 打开 `/companySetting` | Stage、Team 两部分正常 |
| | | | 打开 `/company/companyStage` | 正常 |
| | | | 在 `/projectDocuments` 下载 zip | 下载成功 |
| | | | 冒烟 `/addCompany`、`/scoreConfig`、`/auditTrail`、`/projectNavi`、`/projects/productSettings` | 都能打开，控制台没有 dva 相关报错 |
| TC-148 | Fireflies 管理接口的权限判定（Java 权限类改名） | PGM、PM、公司端账号各一 | PGM 依次使用 Configuration（查看连接、Link、Remove）、Sync now、Cheat Sheet（列表、新建、编辑、History）、Expertise tag（列表、新建、删除）、Raw Data | 全部可用 |
| | | | 【接口】PM 与公司端分别调上述接口（Raw Data 除外） | 都返回 `You do not have access to Fireflies.` |
| | | | PGM 不带 `organizationId` 调用 | 按会话租户处理 |
| TC-149 | 智能解析与 ERL 冒烟 | 常规测试数据 | 走一遍智能解析上传与提取 | 结果与 sprint123 一致（本 sprint 只删了无引用的类，新增的 prompt 文件没有被加载） |
| | | | 打开 ERL 卡片、Benchmark 记录表并新增一条 Benchmark | 正常（本 sprint ERL 只补了单测，生产代码没有改动） |

---

## 屏蔽期间无法从界面执行的功能

以下功能的代码已在 sprint124 内，但因三类提取被屏蔽，成功路径走不到。放开屏蔽后需要补测。

| 功能 | 放开后的验证要点 |
|---|---|
| 只补抽证词 | 专家的专长标签变更后，会议详情提示 `Please click Start Extraction to update the expert testimony.`；`Start Extraction` 激活、`Confirm & Apply Routing` 置灰；点击后提示 `Testimony update started`，只更新这些专家的证词，其他行与页面草稿保留 |
| 证词补抽中锁定该行 | 补抽进行中，该专家证词行的 `Save` 置灰、`Cancel` 可点，行下提示 `Editing is paused while testimony backfill runs.`；其他发言人的证词行不受影响 |
| 跨公司内容授权提示 | Pending 会议存在跨公司内容行时，提示 `Please complete the authorization for the cross-company content.` |
| 证词 prompt 收紧（Q93） | 只讲某一家机构的一次经历、说话人没有表明它不是孤例的内容不再被抽成证词；屏蔽期间只能用 `scripts/compare_testimony_prompt.py` 离线对比 |
| Goldie Base 的 Play candidate 开关 | 放开两个 Tab 后，每条内容右侧不显示 `Play candidate` 开关 |
| 新会议的证词来源句 | 新产出的证词行来源句为 `Said by …` 格式（见 TC-096） |

## 没有单独出用例的提交

| 仓库 | 提交内容 | 原因 |
|---|---|---|
| `CIOaas-api` | 两个 ERL 测试提交、去掉测试类上的 LENIENT、若干台账文档、Fireflies 回溯天数的注释 | 只改测试、文档或注释；回溯天数的实际取值见「发版核对」 |
| `CIOaas-api` | 移除 ai-extract 的 pull-extract row response | 被删的类没有引用，并入 TC-149 冒烟 |
| `CIOaas-python` | `next optimized orc prompts` | 只新增了一个没有任何代码加载的 prompt 文件 |
| `CIOaas-python` | 枚举改名、消费队列列表写法、`_claim_meeting` 改写、一批注释与文档 | 行为等价，并入 TC-142 回归 |
| `CIOaas-python` | 删除无调用方的 `recall`、HNSW 风险入台账 | 无行为变化，并入 TC-137、TC-138 |
| `CIOaas-python` | 定时清扫的日志标签改名（如 `F3` 改为 `extraction_stuck`） | 只影响日志文本；有按旧关键字配置的告警时需同步 |
| `CIOaas-web` | `Needs review` 的 JSX 排版 | 按代码渲染结果相同，并入 TC-031 |

## 待确认事项

执行前建议先与开发 / 产品确认，结论回填到对应用例。

| 序 | 事项 | 影响的用例 |
|---|---|---|
| 1 | 测试环境是否有屏蔽前的存量数据（未处理的专家建议标签、补抽失败的参会人、已上线的证词与跨公司内容） | 所有【需存量数据】用例 |
| 2 | PM 的头像下拉里是否有 `Fireflies Management` 入口（受角色菜单过滤）；没有时只能手输地址 | TC-001 |
| 3 | 公司端用户与 PM 能看到同一场会议的全部受邀邮箱，是否符合产品预期 | TC-010 |
| 4 | 后端是否已同步取消 LP / Strategic Partner / Exit Partner 的专长标签必填 | TC-023、TC-024 |
| 5 | 「换 API key 不影响历史数据」是否有对应的后端保证（前端只加了文字） | TC-032 |
| 6 | 屏蔽自动路由后，因公司缺失而 Pending 的会议由什么途径重新识别 | TC-094 |
| 7 | 存量证词会议整场重提后原证词消失，是否为预期 | TC-097 |
| 8 | 未收录的记录工具名（Gong、Zoom AI Companion 等）会卡住会议，真人名字含 `recorder`、`fathom`、独立的 `bot` 会被当作机器人，是否符合预期 | TC-051 |
| 9 | 会议详情对未对上的旁听没有专属的原因值，与未映射说话人共用，页面是否需要区分 | TC-055 |
| 10 | 存量会议不会自动补出旁听，Q47、Q99 也不回溯已识别的会议，是否需要数据处理 | 第五、六、七节 |
| 11 | 只把旁听绑到已有参会人，是否应让已 Passed 会议的 `Confirm & Apply Routing` 置灰 | TC-057、TC-058 |
| 12 | 管理端平台用户在专家确认弹窗里只能以空标签保存，是否符合预期；Cheat Sheet 编辑弹窗里 LG 用户的 Role 仍可改，后端是否接受 | TC-077 |
| 13 | 挂在上级组织的管理员在 Goldie Base 看不到下级组织的数据，是否为预期；切换组织后是否需要刷新页面 | TC-099 |
| 14 | Manual Sync 的状态查询没有超时：后端一直返回同步中时按钮永久置灰且没有提示，是否符合预期 | TC-109 |
| 15 | 31 天的范围在会议量大的租户上能否在 60 分钟的同步时限内完成 | TC-109 |
| 16 | 各 Fireflies 套餐或账号是否都能查询发起人邮箱字段；不能查询时可能导致整次拉取失败 | TC-139、TC-140 |
| 17 | Dev Support 的准入口径：说明文档写「登录即可访问」，代码按角色菜单拦截；以代码为准，需确认测试账号的菜单配置 | TC-104 |
| 18 | Participant Analysis 的组织树可以选到非租户层级的节点，后端对这类节点返回什么 | TC-120 |
| 19 | Participant Analysis 传入其他租户的组织 id 不校验归属，是否需要作为权限用例 | TC-129 |
| 20 | 预测数值变化的验收口径；测试环境是否有手动触发增长率重算的入口 | TC-143、TC-144 |
| 21 | Python 的 `V037` 是在已发布的迁移文件上就地修改的，各环境是否都已重跑 | 发版核对、TC-141 |
| 22 | devSupport 会议导入是否支持出席名单，决定旁听与机器人名用例的造数方式 | 第五节 |
| 23 | Python 说明文档 `source/rag/ROLE_VISIBILITY.md` 仍写「PM 不可点原文链接」，与代码不一致，以代码为准，需产品确认最终口径 | TC-012 |
| 24 | 新增的财务提取 prompt 文件是否计划在本 sprint 启用；启用的话智能解析需要整套回归 | TC-149 |
