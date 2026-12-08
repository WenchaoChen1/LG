# Fireflies 出席未发言的人（旁听）也算参会人 — 开发设计

> 关联文档: [Fireflies 设计](../设计/design-doc.md) · [Fireflies 开发设计](./dev-design-doc.md) · [提取提示词](../设计/extraction-prompts.md)

## 0. 概述

**痛点**：Raw Data 页的 Participants 显示 Fireflies 的出席记录，会议页的参会人只有受邀的人和发过言的人。同一场会两边人数对不上（例：Raw Data 7 人，会议页 4 人），用户会困惑。

**目的**：出席了但没发言的人（下称**旁听**）也进会议页的参会人区。能按名字对上受邀人的并到那位受邀人名下，对不上的由管理员关联或登记，做法同未对上的说话人。

**范围**：改 Python 的识别、会议详情接口和提取时取说话人的几处；改前端会议页的胶囊与提示。不建表、不加列、不加接口、不改提示词、不改 Java。

已定口径（2026-12-07 用户定）：

- **对不上的旁听算参会人，并卡住会议**：会议进 Pending（待识别），管理员像处理 Unmapped speaker 一样把他关联或登记到某个人。（GS → 创始人会议后来不再因他卡住，见第 8 节末条。）
- **记录机器人不显示**：按关键词从旁听里去掉。
- **单个词的名字多一条匹配规则**（1.2 第 4 步），只给旁听用。
- **对上受邀人后，胶囊显示出席姓名**；这个名字只管显示，不用来按同名去名册取专长标签。
- **不是人的出席名不加「忽略」操作**：会议室账号、关键词没覆盖到的记录机器人，由管理员关联到会上某个人；漏掉的机器人名补进关键词。
- **存量会议不补**：只对上线后识别的会议生效。
- **会议页不为旁听新增文案**：胶囊照未识别的参会人写，左上角提示算进现有的 `identify all participants`，弹框沿用说话人的（第 4 节）。
- **名册变更重跑不看旁听的名字**（1.3）。
- **改掉的原口径**：设计第十章 #92「没发言、又对不上受邀邮箱的出席者忽略，不算参会人」、#59「不卡会议」。

## 1. 规则

### 1.1 现状

三份名单没有关联字段：受邀名单只有邮箱，出席记录和说话人只有会议软件里的显示名。

- 参会人 = 受邀邮箱（一个邮箱一位）+ 对上名册或人工登记的非受邀说话人。
- 说话人按姓名配到受邀邮箱；配不上的是 Unmapped speaker，卡住会议。
- 出席记录只在 Raw Data 显示、给参会人推断当线索、进姓名剥离清单。没发言又对不上受邀邮箱的出席者被忽略。

### 1.2 改后：出席姓名怎么对

识别时，对出席记录里的每个姓名按下面的顺序处理，前一步有结论就不再往下。

| 步骤 | 做什么 | 结果 |
|---|---|---|
| 1 去重、去机器人 | 姓名按比较键去重；命中机器人关键词的丢掉 | 丢掉的不建行 |
| 2 比说话人 | 比较键与本场任一说话人名相同 | 不建行。这个人就是那位说话人，跟着他走 |
| 3 比受邀人（现有规则） | 剩下的每个姓名建一行旁听，用说话人那两步去对受邀参会人：先比已知姓名（账号姓名或名册姓名），一个都没对上再比邮箱前缀 | 对上：挂到这位受邀人名下 |
| 4 比受邀人（单词规则） | 第 3 步没对上、姓名只有一个词时：把邮箱 `@` 前面按 `.`、`_`、`-` 拆段，姓名等于其中一段 | 对上：挂到这位受邀人名下 |
| 5 都没对上 | — | 未对上的旁听，卡住会议（1.3） |

各步的口径：

- **比较键**：去掉 `(Unverified)`，只留字母和数字，忽略大小写。比现有的姓名完全匹配多去一层标点，因为 Fireflies 会去掉说话人名里的标点（出席 `Travis L. Johnson`，说话人 `Travis L Johnson`）。只用在第 1、2 步。
- **机器人关键词**（不分大小写）：`notetaker`（含 `note taker`、`note-taker` 写法）、从词头开始的 `otter.ai` 与 `read.ai`（`Harry Potter.Ai` 不算）、`fireflies`、`fathom`、`recorder`、`meeting notes`，以及前后不挨着字母的 `bot`（`Spotlight.ai-Bot`、`Meeting_Bot` 算，`Abbott` 不算）。只影响建不建旁听行，Raw Data、参会人推断的线索、姓名剥离清单照旧用完整的出席记录。
- **第 4 步的「只有一个词」**：姓名去掉 `(Unverified)` 后只有一段，且是英文（`Nico`、`Nico2` 算，`David 张`、`Nico Smith` 不算）。
- **第 3、4 步对上多位受邀人**：同现有规则，只有这几位都是名册里的同一个人才挂到第一位，否则不采纳，落到第 5 步。
- **第 4 步不给说话人用**：说话人配错，他说的话会算到别人头上。

先比说话人的原因：说话人挂给谁已经定过，管理员还可能手工改挂。旁听跟着同名说话人走，两边不会挂到不同的人。

### 1.3 未对上的旁听

和未对上的说话人同样对待：

- **卡住会议**：识别结论为 Pending（待识别）；Start Extraction 置灰；公司增改后的自动路由也不放行。（GS → 创始人后来除外，自动路由也不再看这一项，见第 8 节末条。）
- **管理员处理**：在会议页点胶囊，Create new person 或 Link existing person，流程和 Unmapped speaker 相同。
  - 填的邮箱是本场已有的参会人：直接挂到他名下，不新增参会人。
  - 否则：并入一位非受邀参会人，参与类型判定。判出的类型与当前不同时照旧给出建议，不静默改判。
- **登记 / 关联 / 名册同步保存后的重判**：本场还没挂上的旁听和说话人一起按第 3、4 步再判一次。
- **名册变更重跑不看旁听的名字**（2026-12-07 用户定）：名册新增或改了人之后，系统按「未对上的说话人姓名」找其它 Pending 会议重跑，未对上的旁听不算在内。旁听不交参会人推断、只按姓名对受邀人，名册里多一个同名的人帮不上它，重跑只会清掉那场会已有的人工关联。
- **参会人推断（提示词 6.13）不处理旁听**：它靠会上说的话核对身份，旁听的人没有发言可核对，名字层面的匹配已由第 3、4 步做完。只有旁听没对上、别的都齐时，不为此调用模型。

### 1.4 显示名

旁听挂到受邀人名下后，这位受邀人如果没有账号姓名、名册姓名，也没有发过言的说话人，胶囊从显示邮箱改为显示出席姓名（例：`shae@goldensection.com` 显示成 Shae VanCleave）。

这个名字只管显示：

- 识别里「按姓名查名册取专长标签」（设计 1.11）只对有发过言的说话人的参会人做，只挂了旁听的人不做。
- 显示名字不等于认出身份：原来未识别的受邀人，改显示名字后仍是未识别。

### 1.5 旁听不参与提取

旁听没有发言。下面三处按「挂了说话人」判断「发过言」的地方要把旁听行排除：

- 证词说话人与候选专家的名单（提取、按人补抽）。
- 专长标签变更后要不要补抽证词。
- 提示词里每位参会人的 `speaker_ids`。

## 2. 例子

| 会议 | 受邀 | 出席（未发言的） | 改后 |
|---|---|---|---|
| A | `shae@goldensection.com` | Shae VanCleave、Li Wang、Kristen Phillips、Justin Welch、Blake Mosher | Shae 对上 `shae@`（第 3 步），胶囊显示 Shae VanCleave；其余 4 位是未对上的旁听，会议卡住，逐个关联或登记 |
| B | 6 个 GS 邮箱，含 `nico.carlson@` | Nico | 第 3 步对不上（`nico` 不等于 `nicocarlson`），第 4 步对上，挂到 `nico.carlson@` 名下 |
| C | `hiedra@whalesongproduct.com`、`hiedra@goldensection.com` 等 4 个 | Hiedra Castillo | 对上两位受邀人、又不是名册里的同一个人，不采纳；未对上的旁听，管理员关联时填其中一个邮箱 |
| D | 5 个邮箱 | Wenli's Notetaker Otter.ai | 机器人，不建行 |
| E | 任意 | Kelly Moore（出席记录 1 条，说话人 2 个同名） | 第 2 步：就是说话人，不建行 |

## 3. 数据库

不建表、不加列。旁听存在说话人表 `ai_ff_meeting_speaker`，每个旁听姓名一行：

| 列 | 旁听行的值 |
|---|---|
| `speaker_id` | 负数，按出席记录里的出现顺序取 -1、-2…（Fireflies 的说话人 id 从 0 起） |
| `speaker_name` | 出席姓名原样 |
| `participant_id` | 对上的参会人；空 = 未对上 |
| `bind_source` | 第 3 步同说话人（`NAME_EXACT` / `NAME_PREFIX`）；第 4 步记 `NAME_PREFIX`；人工处理记 `MANUAL_CHEAT_SHEET` |
| `ai_speaker_match` | 空 |

为什么不另建一张表：旁听要的行为——未对上就卡会议、会议页关联 / 登记、保存后按姓名重判、名册变更重跑——说话人表的现有逻辑和接口都已具备，接口按 `speakerId` 定位，传负数即可。另建表要把这几处各复制一份。代价是提取那三处要排除旁听行（1.5）。

`speaker_id` 的库表列注释（现为 `Fireflies speaker id`）不单独出迁移，随下一次有结构改动的迁移一并更新；本次只改 ORM 注释。

## 4. 页面

只改会议页（PG-02）的参会人区。Summary Records 列表不显示参会人，Raw Data 页不变。

| 位置 | 改动 |
|---|---|
| 受邀人胶囊 | 只挂了旁听的受邀人显示出席姓名（接口返回的显示名已变，前端不用改） |
| 未对上的旁听胶囊 | 新增。文字照未识别的参会人写：`{name} · — (Unidentified)`，不另起文案（2026-12-07 用户定）；灰底红点、下拉菜单与 Unmapped speaker 相同 |
| 胶囊顺序 | 参会人、未对上的说话人、未对上的旁听 |
| 左上角提示 | 不新增短语：有未对上的旁听时出现有的 `identify all participants`，和未识别的参会人共用，两者都有也只说一次（2026-12-07 用户定） |
| Start Extraction | 有未对上的旁听时置灰（与未对上的说话人同一规则） |
| 弹框 | 标题、名字为空时的兜底称呼、Link 失败提示都沿用未对上的说话人的，不新增文案 |

## 5. 接口

| 接口 | 改动 |
|---|---|
| API-21 `GET /api/ai/fireflies/meetings/{id}` | `unmappedSpeakers[]` 每项加 `silent: boolean`。旁听项 `speakerId` 为负数、`sentenceCount` 为 0、`aiSuggestedMatch` 为空、`registryForm.name` 为出席姓名。数组里说话人在前、旁听在后 |
| API-25 `POST /api/ai/fireflies/meetings/{id}/external-parties` | 不变。`speakerId` 传旁听项的负数 |
| Start Extraction | 报错文案改为 `Assign or register every unmapped speaker and attendee before starting extraction.` |
| Java 全部接口 | 不变 |

## 6. 实现

### 6.1 Python（`source/fireflies/`）

- `application/service/identification_service.py`
  - 新增「从出席记录建旁听行」：1.2 第 1、2 步，在按姓名对说话人之前调用，产出的行和说话人一起走第 3 步。
  - `speaker_name_target` 加一个参数表示是否旁听，旁听时多做第 4 步。机器人关键词常量与 `PUBLIC_EMAIL_DOMAINS` 放一处。
  - 要不要调参会人推断、传给它的未对上说话人和每位参会人的 `speaker_ids`：只算发过言的说话人。识别前置提示词里每位参会人的 `speaker_ids`、记进审计的名册同名候选也一样。
  - 参会人「对上的说话人名」（`matched_name`）只取发过言的说话人，所以参会人推断收到的姓名、按姓名查名册取专长都不变；只挂了旁听的人，出席姓名只写进显示名（`display_name`）兜底。
  - 识别结论：未对上的旁听另记一个阻断原因 `UNMAPPED_ATTENDEE`（进审计和日志，便于统计只因旁听卡住的会议）；汇总日志加旁听行数与未对上数。
- `application/service/participant_service.py`：保存后的重判给旁听行带上第 4 步。
- `application/service/summary_record_service.py`、`application/converter/summary_record_converter.py`、`application/dto/summary_record_dto.py`、`interfaces/vo/summary_record/response.py`：`silent` 字段、数组顺序、Start Extraction 文案。
- 排除旁听行（1.5）：`extraction_service._speaker_ids_by_participant`、`extraction_input_service.experts_to_backfill`、`meeting_context_service` 组提示词参会人处。
- `domain/models/meeting_speaker_model.py`：注释说明负数 id 是旁听。
- `application/service/registry_change_service.py`：按姓名找相关会议时跳过旁听行（1.3）。
- 不用改：`auto_route_service`、`meeting_pipeline_service`、`content_cleaning_service`。提取输入快照照常包含旁听行的绑定。

### 6.2 Web（`src/pages/fireflies/review/`、`src/services/`）

- `services/api/fireflies/response.ts`、`dto.ts`、`services/service/fireflies/firefliesService.ts`：`silent` 字段与映射。
- `components/ParticipantChips.tsx`：旁听胶囊的文字。
- `utils/reviewRules.ts`：`requiredActions` 里有未对上的旁听时算进 `identify all participants`。
- 弹框（`MeetingReviewPage.tsx`、`hooks/useParticipantActions.ts`）不用改，旁听走说话人的流程和文案。

### 6.3 Java

不改。Java 不读说话人表；Raw Data 的 Participants 仍取出席记录。

### 6.4 提示词

不改，版本号不动。6.13 的输入里，出席名单照旧完整传入。

## 7. 测试库里的情况

本地库 2026-12-07 的数据：74 场会，68 场有出席记录，共 227 个出席姓名。

| 去向 | 数量 |
|---|---|
| 就是说话人（第 2 步） | 187 |
| 记录机器人（第 1 步） | 18 |
| 对上受邀人（第 3 步） | 10 |
| 对上受邀人（第 4 步） | 2 |
| 未对上的旁听 | 10，分布在 4 场会 |

未对上的 10 位：7 位没受邀（集中在受邀名单只有 `shae@` 的两场会）、1 位同一人有两个受邀邮箱、1 个会议室账号 `eSapiens`、1 个中文名。

说话人名几乎都能在出席记录里找到，只有一处例外：一场会的逐句转录里有个没有名字的 `Speaker 1`。

上面的数字在第 4 步完成后用已提交的识别代码对本地库只读试跑过一遍（不调大模型、不写库），结果一致。

## 8. 已知问题

都按现状接受：

- **不是人的出席名没有「忽略」出口**（2026-12-07 用户定）。会议室账号（`eSapiens`）、关键词没覆盖到的记录机器人会成为未对上的旁听并卡住会议，管理员只能把它关联到会上某个人。它没有发言，关联后不产生内容；漏掉的机器人名补进关键词。
- **存量会议不补**（2026-12-07 用户定）。上线前识别过的会议没有旁听行；之后被名册变更触发重跑的 Pending 会议会带上。
- **Pending 会议被重跑后，人工关联的、没受邀的旁听会变回未对上**（2026-12-07 用户定先不补）。重跑会清空本场的识别结果，包括人工关联；旁听不交参会人推断、规则又只对受邀人，所以找不回，要再关联一次。说话人同样被清空，但参会人推断有机会按名册里的同名人认回。要补就得让旁听按名册同名自动关联，可能认错同名的人。
- **Pending 会变多**。受邀名单不全的会议，没发言的出席者每位都要人工处理（例 A 要处理 4 位）。
- **同一人多个受邀邮箱**（例 C）对上两位时不采纳，要人工关联。
- **显示名相同的两个人**：出席记录按名字去重，两位同名的旁听只算一位；旁听与某位说话人同名时算作那位说话人，不单独显示。
- **用设备名进会的人**（如 `iPhone 314`）没发言时也是未对上的旁听。
- **与「GS → 创始人未识别不阻断」的关系**：那份设计已实施（2026-12-08，[开发设计](./dev-design-doc.md) 7 #Q101）。GS → 创始人会议里未对上的旁听和未对上的说话人一样不再卡住会议，也不挡 Start Extraction 和自动路由。本文其余各处说的"卡住会议"、Start Extraction 置灰、左上角 `identify all participants` 提示，对 GS → 创始人都不成立：识别结论按会议类型判，Start Extraction 与提示按页头当前选的类型判。

## 9. 测试

单元测试（Python）：

- 1.2 各步各一例：标点不同的同名说话人、机器人关键词（含 `Abbott` 不误伤）、已知姓名对上、邮箱前缀对上、单词规则对上、单词规则对上两位不采纳、都没对上。
- 只有旁听没对上时不调参会人推断；识别结论为 Pending，阻断原因含 `UNMAPPED_ATTENDEE`。
- 只挂了旁听的专家不进证词说话人、不触发补抽；有发过言的说话人的不受影响。
- 会议详情接口：`silent`、顺序、显示名。

前端：胶囊文字；`requiredActions` 里旁听算进 `identify all participants`、与未识别的参会人不重复、说话人仍单独一条。

手工（会议导入测试页）：例 A、B、D 各导一场，核对胶囊、提示、关联后能否 Start Extraction。

## 10. 不做

- Raw Data 页不改。
- 不标「受邀未出席」：部分会议没有出席记录，还有人共用会议室设备。
- 没受邀的旁听不按同名自动认成 LG 账号或名册里的人。
- 单词规则不给说话人用。
- 列表页不加参会人。

## 11. 已同步的现有文档

2026-12-07 已同步：

- 设计 1.9「三份名单怎么对上」、9.5.5、9.5.9 的参会人表与说话人表说明；第十章 #59、#92。#66 讲的是说话人，没有改。
- 开发设计：说话人表 `speaker_id` 等三列、API-21 响应、4.6 PG-02 左上角提示，第 7 章新增 #Q100。
- 提取提示词 6.13 的输入说明（「只出席、没发言……」一句）。
- 测试用例 `meeting-import-format.md` 关于出席名单与记录机器人的两条说明。

没有同步的：`设计/Fireflies-单独抽取提示词版.md` 是提示词的摘录版，里面对出席名单的说法（只作线索）仍然成立，没有改。
