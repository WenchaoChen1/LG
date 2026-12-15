# 测试用例：Fireflies Configuration

- **需求来源**：`docs/Fireflies 转录接入/需求/Fireflies Configuration-需求文档.md`；细节补充自 `设计/design-doc.md` 9.2 与 `开发设计/dev-design-doc.md` 4.3、5.3
- **生成时间**：2026-12-15

---

## 需求背景摘要

- Fireflies Management 下的 Configuration Tab，仅支持 API Key 一种连接方式；一个租户一条连接。
- Connection 区：连接状态（Connected 绿点 / Unconnected 灰点 / Failed 红点 / Disconnected 灰点）、connected as 账号、最近同步时间、Sync now 手动同步。
- API Key 区：未绑定时显示说明文案、输入框与 Link 按钮；已绑定时显示 key 掩码与 Remove。
- 每日自动拉取数据（每日 03:40 UTC）。

> 需求文档之外采用设计文档的口径：掩码为 8 个圆点 + 后 4 位；没有"更换 key"入口，需先 Remove 再 Link；连续 3 次非鉴权失败转 Disconnected；首次连接回溯 14 天，增量拉取回看 72 小时；Last sync 只记成功的同步。

---

## 需求清单

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R1 | 功能需求 | Configuration Tab 仅 PGM / SA 可见，公司端与 PM 不可见 |
| R2 | UI 需求 | 连接状态四态显示：Connected 绿点、Unconnected 灰点、Failed 红点、Disconnected 灰点；已连接时显示 "connected as <账号邮箱>" |
| R3 | UI 需求 | 显示最近同步时间，格式 "Last sync — Jul 15, 2026 · 10:52 AM"；从未成功同步显示 "—"；只记成功的同步 |
| R4 | 功能需求 | API Key 区：说明文案 "Link your Fireflies API key to enable automatic meeting ingestion."；输入框非空时 Link 激活，点击校验并连接 |
| R5 | 业务规则 | Link 失败（鉴权失败 / 网络不可达）时在输入框下提示原因，不保存、不清空输入、状态不变 |
| R6 | 业务规则 | 已绑定时仅显示掩码（8 个圆点 + 后 4 位），任何接口不返回 key 原文或密文 |
| R7 | 功能需求 | Remove：二次确认后清空 key、状态回 Unconnected、暂停定时拉取；重新 Link 同一账号接着增量拉，换账号按首次连接处理 |
| R8 | 功能需求 | Sync now 手动触发同步：未绑定时置灰；同步中显示 "Syncing…" 并置灰；同步完成刷新 Last sync 与状态；与定时拉取互斥 |
| R9 | 业务规则 | 每日自动拉取；Failed / Unconnected 时跳过；首次连接回溯 14 天，增量回看 72 小时 |
| R10 | 业务规则 | 状态流转：鉴权错误 → Failed；连续 3 次非鉴权失败 → Disconnected；Link 或 Sync 成功 → Connected |

---

## 测试用例

### 一、页面入口与权限

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-001 | PGM / SA 可进入 Configuration | 已登录 PGM 账号 | 点击头像下拉中的 Fireflies Management | 打开 Fireflies Management，显示 Fireflies Configuration Tab |
| | | | 点击 Fireflies Configuration Tab | 显示 Connection 区与 API Key 区 |
| | | | 使用 SA 账号重复以上步骤 | 结果相同 |
| TC-002 | 公司端与 PM 不可见 | Company Admin 账号、PM 账号各一个 | 分别登录并打开 Fireflies Management | 只显示 Raw Data Tab，不显示 Configuration Tab |
| | | | 在地址栏直接打开 `/fireflies?tab=configuration` | 不显示配置内容（跳转到 Raw Data 或提示无权限） |

### 二、连接状态展示

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-003 | 未连接状态 | 租户从未配置过 API Key | 打开 Configuration Tab | 灰点 "Unconnected"；不显示 connected as 行；Last sync 显示 "—"；Sync now 置灰 |
| | | | 查看 API Key 区 | 显示说明文案 "Link your Fireflies API key to enable automatic meeting ingestion."、API Key 输入框与 Link 按钮 |
| TC-004 | 已连接状态 | 已 Link 账号 ops@gst.com 的 key；最近一次成功同步为 2026-12-15 10:52 AM | 打开 Configuration Tab | 绿点 "Connected"；显示 "Fireflies workspace connected as ops@gst.com"；显示 "Last sync — Dec 15, 2026 · 10:52 AM" |
| | | | 查看 API Key 区 | 显示 Current key 掩码与 Remove 按钮，不显示输入框与 Link |
| TC-005 | Failed 与 Disconnected 状态 | 租户 A 连接状态为 Failed；租户 B 连接状态为 Disconnected | 打开租户 A 的 Configuration Tab | 红点 "Failed"，Sync now 可用 |
| | | | 打开租户 B 的 Configuration Tab | 灰点 "Disconnected"，Sync now 可用 |

### 三、API Key 连接（Link）

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-006 | Link 按钮激活条件 | 未连接状态 | 查看 Link 按钮 | 置灰不可点击 |
| | | | 在 API Key 输入框输入 "ff_test_key_a3f9" | Link 按钮激活 |
| | | | 清空输入框 | Link 按钮恢复置灰 |
| | | | 输入 3 个空格 | Link 按钮保持置灰（或点击后提示无效，按确认口径） |
| TC-007 | 有效 key 连接成功 | 未连接状态；有效 key 末 4 位为 a3f9，持有者账号 ops@gst.com | 输入有效 key，点击 Link | 显示成功提示 |
| | | | 查看 Connection 区 | 绿点 "Connected"，显示 connected as ops@gst.com，Sync now 可用 |
| | | | 查看 API Key 区 | 显示掩码 "••••••••a3f9" 与 Remove 按钮 |
| TC-008 | 无效 key 连接失败 | 未连接状态 | 输入无效 key "invalid_key_0000"，点击 Link | 输入框下方显示鉴权失败原因 |
| | | | 查看输入框与 Connection 区 | 输入框内容保留；状态仍为灰点 "Unconnected"；未保存任何 key |
| TC-009 | 网络不可达时连接失败 | 未连接状态；模拟 Fireflies 服务不可达 | 输入有效 key，点击 Link | 输入框下方显示网络不可达原因，输入保留，状态不变 |
| | | | 恢复网络后再次点击 Link | 连接成功，状态为 Connected |
| TC-010 | key 不泄露 | 已连接；key 长度 40 位，末 4 位 a3f9 | 刷新页面，查看掩码 | 显示 "••••••••a3f9"（固定 8 个圆点，不体现真实长度） |
| | | | 打开浏览器开发者工具，查看页面加载接口的响应 | 只有掩码字段，不含 key 原文或密文 |

### 四、移除 API Key（Remove）

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-011 | Remove 确认框与取消 | 已连接 ops@gst.com | 点击 Remove | 弹出确认框：标题 "Remove API key?"，正文 "Fireflies will be disconnected and meetings will stop syncing until a new key is linked."，按钮 Cancel / Remove（红色） |
| | | | 点击 Cancel | 关闭确认框，仍为 Connected，掩码不变 |
| TC-012 | 确认移除 | 已连接 ops@gst.com；Last sync 为 Dec 15, 2026 · 10:52 AM | 点击 Remove，在确认框中点击 Remove | 确认框关闭，页面刷新 |
| | | | 查看 Connection 区 | 灰点 "Unconnected"，不显示 connected as，Sync now 置灰 |
| | | | 查看 API Key 区 | 恢复说明文案、空输入框与 Link 按钮 |
| | | | 等待下一次每日拉取（03:40 UTC）后查看 Raw Data | 没有新增会议（定时拉取已暂停）；已入库的会议保留 |
| TC-013 | 重新 Link 同一账号接着增量拉取 | 已 Remove；原账号 ops@gst.com 的 last sync 为 2026-12-15 | 输入 ops@gst.com 的 key，点击 Link | 状态 Connected |
| | | | 点击 Sync now | 按上次成功同步时间增量拉取（往前回看 72 小时），不按首次连接回溯 14 天，已入库会议不重复 |
| TC-014 | 换账号按首次连接处理 | 已 Remove；新账号 new@gst.com 在 Fireflies 中有 13 天前与 15 天前的会议各一场 | 输入 new@gst.com 的 key，点击 Link | 状态 Connected，connected as new@gst.com，Last sync 显示 "—" |
| | | | 点击 Sync now 并等待完成 | 13 天前的会议入库，15 天前的不入库（首次连接回溯 14 天）；原账号已入库的会议保留 |

### 五、手动同步（Sync now）

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-015 | 同步成功 | 已连接；Last sync 为 Dec 14, 2026 · 03:40 AM；Fireflies 中新增 2 场已处理完的会议 | 点击 Sync now | 按钮变为 "Syncing…" 并置灰 |
| | | | 等待同步完成 | 按钮恢复 "Sync now"；Last sync 更新为本次完成时间；状态保持 Connected |
| | | | 打开 Raw Data Tab | 新增 2 场会议 |
| TC-016 | 同步中不可重复触发 | 每日定时拉取正在进行中 | 打开 Configuration Tab | Sync now 显示 "Syncing…" 并置灰 |
| | | | 通过接口工具再次调用 Sync now 接口 | 被拒绝，提示 "正在同步" |
| TC-017 | 同步遇鉴权错误 | 已连接；在 Fireflies 侧吊销当前 key | 点击 Sync now 并等待完成 | 状态变为红点 "Failed"；Last sync 保持原值，不更新为失败时间 |
| TC-018 | Disconnected 后同步恢复 | 状态为 Disconnected；Fireflies 服务已恢复 | 点击 Sync now 并等待完成 | 状态恢复绿点 "Connected"，Last sync 更新 |

### 六、每日自动拉取与状态流转

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-019 | 每日自动拉取 | 已连接；Fireflies 中新增 1 场已处理完的会议 | 等待每日 03:40 UTC 定时拉取完成后打开 Configuration Tab | Last sync 更新为本次定时拉取完成时间 |
| | | | 打开 Raw Data Tab | 新增会议已入库 |
| TC-020 | Failed / Unconnected 跳过定时拉取 | 租户 A 为 Failed；租户 B 为 Unconnected；两个租户的 Fireflies 中均有新会议 | 等待每日定时拉取后查看两个租户的 Raw Data 与 Last sync | 均无新增会议，Last sync 不变 |
| | | | 为租户 A 先 Remove，再 Link 有效 key | 状态 Connected，下一次定时拉取恢复执行 |
| TC-021 | 连续非鉴权失败转 Disconnected | 已连接；模拟 Fireflies 返回非鉴权错误（如 5xx） | 连续触发 2 次同步（Sync now 或定时） | 状态仍为 Connected |
| | | | 第 3 次触发同步 | 状态变为灰点 "Disconnected" |
| | | | 模拟限流（429）错误并触发同步 | 不计入连续失败次数 |
| | | | 恢复服务后触发同步 | 状态恢复 Connected，连续失败次数清零 |
| TC-022 | 增量拉取 72 小时回看 | 已连接；Last sync 为 2026-12-15 03:40 UTC；Fireflies 中有一场会议在 2026-12-13 结束、上次同步时尚未处理完，现已处理完 | 触发同步 | 该会议被拉取入库（在 72 小时回看窗口内） |

### 七、端到端流程

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-023 | 连接 → 同步 → 失败 → 换 key 恢复 → 移除 | 已登录 PGM；租户未连接；有效 key K1（账号 ops@gst.com，末 4 位 a3f9） | 打开 Configuration Tab | 灰点 Unconnected，Last sync "—"，Sync now 置灰 |
| | | | 输入 K1 并点击 Link | 绿点 Connected，connected as ops@gst.com，掩码 ••••••••a3f9 |
| | | | 点击 Sync now 并等待完成 | Last sync 更新，Raw Data 出现最近 14 天的会议 |
| | | | 在 Fireflies 侧吊销 K1，等待下一次定时拉取 | 状态变为红点 Failed，Last sync 不变，后续定时拉取暂停 |
| | | | 点击 Remove 并确认 | 灰点 Unconnected，恢复输入框 |
| | | | 输入同账号的新 key K2（末 4 位 b7c2）并点击 Link | 绿点 Connected，掩码 ••••••••b7c2 |
| | | | 点击 Sync now 并等待完成 | 增量拉取成功，已入库会议不重复，Last sync 更新 |

---


