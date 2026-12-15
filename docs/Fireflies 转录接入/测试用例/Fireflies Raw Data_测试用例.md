# 测试用例：Fireflies Raw Data

- **需求来源**：`docs/Fireflies 转录接入/需求/Fireflies Raw Data-需求文档.md`；细节补充自 `开发设计/dev-design-doc.md` 4.5、4.8
- **生成时间**：2026-12-15

---

## 需求背景摘要

- Raw Data 页面保存所有已录制会议的逐字原始转录与元数据。
- 列表字段：Meeting ID、Title、Date、Time、Duration、Participants、Ingested at；无实质内容的会议显示灰色 "Invalid" 标签；行末 "Raw transcript" 链接进入原文详情页。
- 搜索：模糊匹配 Meeting ID、Title、Participant。数据按天定时拉取。
- 权限：创始人只看本人参加的会议；PGM、Super Admin 可见全部。

> **测试数据**（租户 GS，均已入库）
>
> | Meeting ID | Title | Date / Time | Duration | Participants | 说明 |
> |---|---|---|---|---|---|
> | FF-1001 | Acme Q4 Board Review | 2026-12-10 14:00 | 60 min | Alice Chen（Acme 创始人）、Bob Lee（GS） | 正常 |
> | FF-1002 | Beta Health Weekly Sync | 2026-12-12 09:30 | 30 min | Carol Wu（Beta Health 创始人）、Bob Lee | 正常 |
> | FF-1003 | Quick test call | 2026-12-13 16:00 | 2 min | Bob Lee | 无实质内容（Invalid） |
> | FF-1004 | Acme Product Roadmap | 2026-12-14 11:00 | 45 min | Dan Park（Acme 联合创始人）、Bob Lee | Alice 未参加 |
>
> 需求文档之外采用开发设计的口径：工具栏另有日期范围、参会人多选、有效性筛选（All tags / Invalid only / Hide invalid）与 Clear filters；默认按 Date 降序；每页默认 10 条（可选 10 / 20 / 50）；待认领会议不在 Raw Data 中列出。

---

## 需求清单

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R1 | UI 需求 | 列表每行一场会议，显示 Meeting ID、Title、Date、Time、Duration、Participants、Ingested at，默认按 Date 降序，支持排序与分页 |
| R2 | 业务规则 | 无实质内容的会议显示灰色 "Invalid" 标签 |
| R3 | 功能需求 | 行末 "Raw transcript" 链接进入详情页：顶部会议名称，元数据 Date、Time、Duration、Participants，带时间戳与发言人的完整逐字转录 |
| R4 | 功能需求 | 搜索框支持模糊查询 Meeting ID、Title、Participant |
| R5 | 功能需求 | 日期、参会人、有效性筛选与 Clear filters（开发设计补充） |
| R6 | 业务规则 | 按天定时拉取，新会议入库后出现在列表，Ingested at 为入库时间 |
| R7 | 业务规则 | 权限：创始人只看本人参加的会议，本公司未参加的人不可见；PGM、Super Admin 可见全部 |

---

## 测试用例

### 一、会议列表

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-001 | 列表字段与默认排序 | 已登录 PGM；测试数据如上 | 打开 Fireflies Management，点击 Raw Data Tab | 表头依次为 Meeting ID、Title、Date、Time、Duration、Participants、Ingested at，行末有 Raw transcript 链接 |
| | | | 查看行顺序 | 按 Date 降序：FF-1004 → FF-1003 → FF-1002 → FF-1001 |
| | | | 查看 FF-1001 行 | Title=Acme Q4 Board Review，Date=2026-12-10，Time=14:00，Duration=60 min，Participants=Alice Chen、Bob Lee，Ingested at 为入库时间 |
| TC-002 | Invalid 标签 | 同 TC-001 | 查看 FF-1003 行 | 显示灰色 "Invalid" 标签；悬停显示说明 |
| | | | 查看其他行 | 不显示 Invalid 标签 |
| TC-003 | 列头排序 | 同 TC-001 | 点击 Duration 列头 | 按时长升序：FF-1003（2）→ FF-1002（30）→ FF-1004（45）→ FF-1001（60） |
| | | | 再次点击 Duration 列头 | 按时长降序 |
| | | | 点击 Meeting ID 列头 | 按 Meeting ID 升序：FF-1001 → FF-1004 |
| TC-004 | 分页 | 租户 GS 下共 23 场会议 | 打开 Raw Data Tab | 每页 10 条，底部显示 "1 - 10 of 23 items" |
| | | | 翻到第 3 页 | 显示 3 条，"21 - 23 of 23 items" |
| | | | 将每页条数改为 50 | 一页显示全部 23 条 |
| TC-005 | 无会议 | 新租户未拉取到任何会议 | 打开 Raw Data Tab | 显示空列表提示，页面不报错 |

### 二、搜索与筛选

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-006 | 按 Meeting ID / Title / Participant 模糊搜索 | 同 TC-001 | 在搜索框输入 "1002" | 只显示 FF-1002 |
| | | | 清空后输入 "board" | 显示 FF-1001（Title 部分匹配、不区分大小写） |
| | | | 清空后输入 "alice" | 显示 FF-1001（按参会人匹配） |
| | | | 清空后输入 "Acme" | 显示 FF-1001、FF-1004 |
| | | | 清空后输入 "zzz" | 无结果，显示 "No meetings match your search." |
| | | | 清空搜索框 | 恢复全部 4 场 |
| TC-007 | 筛选与 Clear filters | 同 TC-001 | 在有效性筛选中选择 Invalid only | 只显示 FF-1003 |
| | | | 切换为 Hide invalid | 显示 FF-1001、FF-1002、FF-1004 |
| | | | 在参会人多选中勾选 Carol Wu、Dan Park | 显示 FF-1002、FF-1004（命中任一参会人） |
| | | | 设置日期范围 From 2026-12-11 To 2026-12-13 | 只显示 FF-1002 |
| | | | 在搜索框输入 "zzz" | 显示 "No meetings match your search and filters." |
| | | | 点击 Clear filters | 日期、参会人、有效性筛选全部清空，按当前搜索词重查 |

### 三、原始转录详情页

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-008 | 详情页内容 | 同 TC-001；FF-1001 有 120 句转录 | 点击 FF-1001 行的 Raw transcript | 进入详情页，顶部显示 "Acme Q4 Board Review" |
| | | | 查看元数据 | Date=2026-12-10，Time=14:00，Duration=60 min，Participants=Alice Chen、Bob Lee，与列表一致 |
| | | | 查看 Full Transcript | 完整显示 120 句，每句带时间戳与发言人（如 "00:01:05 Alice Chen: …"），按时间顺序 |
| TC-009 | 长转录与空转录 | FF-1005 有 1,200 句转录；FF-1003 转录为空 | 打开 FF-1005 的 Raw transcript | 先显示首批内容，底部显示 "Loading the rest of the transcript…"，后续自动加载至全部 1,200 句 |
| | | | 打开 FF-1003 的 Raw transcript | 正文显示 "No transcript content." |
| TC-010 | 返回列表恢复视图 | 在列表中搜索 "Acme"、按 Duration 降序、翻到第 1 页 | 点击 FF-1004 的 Raw transcript，再点击 ← Back | 回到 Raw Data Tab，搜索词、排序、页码保持不变 |
| | | | 刷新浏览器 | 搜索、筛选、排序恢复默认 |

### 四、数据接入

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-011 | 每日拉取后新会议出现 | Fireflies 中新增会议 FF-1006（2026-12-15 10:00，已处理完） | 等待每日定时拉取完成后刷新 Raw Data Tab | FF-1006 出现在列表首行，Ingested at 为本次拉取入库时间 |
| | | | 点击 FF-1006 的 Raw transcript | 显示完整转录 |
| TC-012 | 待认领会议不列出 | 会议 FF-1007 因发起人域名不在名单中进入 Unclaimed Meetings | 打开 Raw Data Tab 并搜索 "1007" | 无结果 |

### 五、权限

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-013 | PGM / Super Admin 可见全部 | 测试数据如上 | 分别使用 PGM、Super Admin 登录并打开 Raw Data Tab | 均可见 FF-1001 ~ FF-1004 全部会议 |
| TC-014 | 创始人只看本人参加的会议 | Alice Chen 与 Dan Park 均为 Acme 公司端用户 | 使用 Alice Chen 登录，点击头像下拉中的 Fireflies Management | 只显示 Raw Data，不显示其他 Tab |
| | | | 查看列表 | 只显示 FF-1001；不显示同公司但未参加的 FF-1004 |
| | | | 在参会人多选中查看选项 | 只来自 FF-1001 的参会人 |
| | | | 使用 Dan Park 登录查看列表 | 只显示 FF-1004 |
| TC-015 | 直接访问未参加会议的详情页 | 已登录 Alice Chen | 在地址栏打开 FF-1004 的原文页地址 | 显示 "Transcript not found"，不显示任何会议内容 |
| TC-016 | 未参加任何会议的公司用户 | Acme 用户 Eve Zhao 未参加任何会议 | 使用 Eve Zhao 登录，打开 Fireflies Management | Raw Data 显示空列表 |



