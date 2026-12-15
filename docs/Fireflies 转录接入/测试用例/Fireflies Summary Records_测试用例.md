# 测试用例：Fireflies Summary Records（会议摘要查看与手动分配）

- **需求来源**：https://github.com/WenchaoChen1/LG/blob/master/docs/Fireflies%20%E8%BD%AC%E5%BD%95%E6%8E%A5%E5%85%A5/%E8%B0%83%E7%A0%94/Fireflies%20Summary%20Records-%E9%9C%80%E6%B1%82%E6%96%87%E6%A1%A3.md（origin/master，最后更新 2026-10-19）
- **关联文档**：会议内容提取规则-需求文档（路由规则、去逐字化、管理员干预）、Cheat Sheet-需求文档（外部人员登记表）
- **生成时间**：2026-10-29

### 测试数据约定

| 数据项 | 取值 |
|---|---|
| 当前登录用户 | 租户管理员 admin@lgcapital.com（仅有 Fund I、Fund II 权限，可访问 Acme Inc、Beta Labs、Gamma AI；无 Fund III 权限，不可访问 Delta Health） |
| 有权限 Portfolio | Fund I（含 Acme Inc、Beta Labs）、Fund II（含 Gamma AI） |
| 会议 M1（F01） | "Acme Q3 Board Sync"，Fireflies ID 01JC8XK2Q7，2026-10-20 10:00，45 min，Tom Lee + Mark Chen，GS → Founder，Company=Acme Inc，Passed |
| 会议 M2（F02） | "Weekly Catch-up"，Fireflies ID 01JC9AB3R1，2026-10-21 15:30，30 min，Tom Lee + Ivy Chen + John Smith，Unknown，Company 为空，Pending |
| 会议 M3（F03） | "LP Quarterly Update"，Fireflies ID 01JCAQ55T9，2026-10-22 09:00，60 min，Tom Lee + Lisa Wong，GS → LP，Passed；LP 会议无 Founder 邮箱，AI 不会自动关联公司，Company 初始为空 |
| 会议 M4（F04） | "Beta Labs Intro"，Fireflies ID 01JCB7M0P4，2026-10-23 14:00，25 min，Tom Lee + Leo Grant（leo@newco.ai，LLM 推断为 Founder），GS → Founder，Company 未识别（NewCo AI 未登记，且不得按标题关联 Beta Labs），Pending |
| 参会人 | Tom Lee（LG 平台内部用户，tom@lgcapital.com）、John Smith（Unidentified，john.smith@unknownvc.com）、Ivy Chen（Cheat Sheet 已登记，Role=Other，ivy@consultco.com）、Lisa Wong（Cheat Sheet 已登记 LP，2026-10-22 起专长标签 Multiples，lisa@northcap.com）、Mark Chen（Acme Inc 创始人，未登记为专家，被 AI 推测为 Multiples、Software usage 专家，mark@acme.com）、Paul Kim（Cheat Sheet 已登记 Exit Partner，无专长标签，paul@exitco.com） |

---

## 需求清单

### 模块 A：Records 列表

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R1 | 功能需求 | 列表字段：Meeting（会议名 + ID · 时长）、Time、AI Meeting Type、Companies、Status，行内含 Review 链接 |
| R2 | 功能需求 | 会议名与 Review 链接均可点击，跳转到对应会议详情页 |
| R3 | 功能需求 | Search bar 支持对 Meeting、Companies 模糊查询 |
| R4 | 功能需求 | Filter 支持按 AI Meeting Type、Status、Period 过滤，可与搜索组合使用 |
| R5 | 业务规则 | Status 规则：Passed = AI 100% 判断会议类型与参会人员并路由全部内容；Pending = AI 无法判定会议类型或参会人员，需人工处理 |
| R6 | 数据需求 | Raw data 每日定时拉取，分析完成后展示在本页；未分析完成的不展示 |

### 模块 B：会议信息卡

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R7 | 功能需求 | 点击 Review 进入会议摘要详情页，可查看详情或修改 |
| R8 | 数据需求 | Date、Duration、Fireflies ID 来自拉取数据，只读展示 |
| R9 | UI 需求 | Scrub Status 徽章：✓ Passed 绿色 / ◷ Pending 红色；人员 Unidentified 或会议类型未判断成功 → Pending |
| R10 | 功能需求 | AI Meeting Type 为标签 + 下拉，选项：GS → Founder、GS → LP、GS Internal、GS → Partner、Unknown；切换时标签实时更新 |
| R11 | UI 需求 | AI Meeting Type 标签颜色：Unknown 灰色，其他蓝色 |
| R12 | 业务规则 | 必填校验：AI Meeting Type 必填（Unknown 视为未填）；GS → Founder 时 Company 必填；所有 Unidentified 人员必须被处理 |
| R13 | 功能需求 | Company 展示已识别公司，可点 × 移除，可多选，可通过搜索下拉添加 |
| R14 | 业务规则 | Company 搜索下拉仅可搜到当前用户有权限的公司 |
| R15 | 功能需求 | Portfolio 仅列出有权限的 Portfolio，可多选，默认不选，非必选；选择后激活 Confirm 按钮；仅为标记，不作为任何权限依据 |
| R16 | 业务规则 | GS → Founder 会议的 Portfolio 默认实时获取所选公司关联的 Portfolio，只读不可手动修改，无其他业务逻辑 |

### 模块 C：Participants 与专家识别

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R17 | UI 需求 | Participants 以姓名标签展示，不同角色不同颜色；Unidentified 标签带红点 |
| R18 | 功能需求 | 点击 Unidentified 人员弹出 "Assign New External Party" 弹框（Name、Email、Organization、Role、Expertise Tags、Validity period），保存后回流 Cheat Sheet，红点消失 |
| R19 | 功能需求 | 点击其他 LG 外部人员同样打开弹框；已识别者 Name 只读，其余字段可编辑，保存后回流 Cheat Sheet |
| R20 | 功能需求 | 点击 LG 平台内部人员无弹框 |
| R21 | 业务规则 | 外部参与者（未标记为专家）在证词类别中提出实质性主张时，姓名标签提示“可能为专家”，并携带 AI 推测的 Expertise tags（取自 Cheat Sheet 标签库） |
| R22 | 功能需求 | 点击潜在专家弹出详情弹框，可同意或拒绝；同意则存入 Cheat Sheet；同意/拒绝针对 邮箱 + Expertise tags 维度 |

### 模块 D：Start Extraction 与管理员干预

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R23 | 业务规则 | Start Extraction 激活规则：无未识别信息时默认置灰，修改后且必填完整才激活；有未识别信息时默认置灰，所有必填填好后激活；变更导致信息不完整时置灰 |
| R24 | 功能需求 | 点击 Start Extraction 重新进行提取分类，执行完成后按钮置灰 |
| R25 | 业务规则 | 重新分类会议类型 → 自动重新计算路由（Routing Matrix 行随会议类型路由规则变化）；更改公司 → 内容路由至新公司 |
| R26 | 功能需求 | Discard Changes 撤销所有未应用变更；Confirm & Apply Routing 应用新路由，并实时更新到 AI 聊天机器人 |
| R27 | 业务规则 | 新增公司或公司人员变更（新增、编辑）时，自动对 Pending 列表中 GS → Founder 会议重新匹配，匹配成功则自动路由到该公司 |
| R28 | 业务规则 | 所有路由决策与覆写操作写入审计日志 |

### 模块 E：Content Routing Matrix

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R29 | 功能需求 | Content 列展示处理后内容；单元格可编辑，每行一条 bullet；改动后该格出现琥珀色高亮边框 |
| R30 | 功能需求 | 每行底部 Cancel / Save：Save 仅保存该行，Cancel 仅还原该行 |
| R31 | 业务规则 | 点击 Save 时再次执行去逐字化与脱敏流程，完成后再保存 |
| R32 | 功能需求 | Visible to 展示可见角色；不同角色看到的内容相同时合并为一行展示 |
| R33 | 业务规则 | Expert testimony 分别展示管理端与 Founder 端措辞（管理端含来源信息，Founder 端仅内容摘要与专长标签） |
| R34 | 功能需求 | Authorize 勾选即授权，Visible to 中的角色可见该行；取消勾选则不可见 |

### 模块 F：流程完整性

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R35 | 功能需求 | 端到端：定时拉取 → AI 分析 → Pending 进入列表 → 管理员补全类型/公司/人员 → Start Extraction → 编辑内容并授权 → Confirm & Apply Routing → Status 变为 Passed，角色侧可见 |

---

## 测试用例

### 一、Records 列表展示与跳转

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-001 | 列表字段完整展示 | 已存在会议 M1~M4；以租户管理员登录 | 导航到 Fireflies Summary Records 页面 | 列表表头依次为 Meeting、Time、AI Meeting Type、Companies、Status，每行有 Review 链接 |
| | | | 查看 M1 所在行 Meeting 列 | 显示会议名 "Acme Q3 Board Sync"，下方显示 "01JC8XK2Q7 · 45 min" |
| | | | 查看 M1 所在行其余列 | Time 显示 2026-10-20 10:00；AI Meeting Type 显示蓝色标签 GS → Founder；Companies 显示 Acme Inc；Status 显示绿色 ✓ Passed |
| | | | 查看 M2 所在行 | AI Meeting Type 显示灰色 Unknown 标签；Companies 为空（显示 "—"）；Status 显示红色 ◷ Pending |
| TC-002 | 多公司会议 Companies 列展示 | 已在 M3 详情页手动添加 Acme Inc、Beta Labs 并点击 Confirm & Apply Routing | 查看 M3 所在行 Companies 列 | 同时显示 Acme Inc、Beta Labs，无截断错乱 |
| TC-003 | 点击会议名跳转详情 | 列表中存在 M1 | 点击 M1 的会议名 "Acme Q3 Board Sync" | 跳转到 M1 的会议摘要详情页，Fireflies ID 显示 01JC8XK2Q7 |
| | | | 点击浏览器返回 | 返回 Records 列表 |
| TC-004 | 点击 Review 跳转详情 | 列表中存在 M2 | 点击 M2 所在行的 Review 链接 | 跳转到 M2 的会议摘要详情页，Fireflies ID 显示 01JC9AB3R1 |
| TC-005 | 每日定时拉取后展示 | Fireflies 中 2026-10-28 新增会议 "Gamma Pricing Review"；定时任务执行时间为每日 02:00 | 2026-10-29 02:00 定时任务执行完成且 AI 分析完成后，刷新 Records 列表 | 列表新增 "Gamma Pricing Review" 记录，各字段有值 |
| TC-006 | 分析未完成的记录不展示 | 新拉取会议 "Delta Kickoff" 已入库但 AI 分析仍在进行 | 刷新 Records 列表 | 列表中不出现 "Delta Kickoff" |
| | | | 等待分析完成后再次刷新 | "Delta Kickoff" 出现在列表中 |
| TC-007 | 空列表 | 当前租户无任何已分析会议 | 导航到 Fireflies Summary Records 页面 | 列表显示空状态提示，无报错 |

### 二、搜索与筛选

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-008 | 按会议名模糊搜索 | 已存在会议 M1~M4 | 在 Search bar 输入 "board" | 仅显示 "Acme Q3 Board Sync"（大小写不敏感） |
| | | | 清空 Search bar | 恢复显示全部 4 条记录 |
| TC-009 | 按会议 ID 搜索 | 已存在会议 M1~M4 | 在 Search bar 输入 "01JCAQ" | 显示 "LP Quarterly Update" |
| TC-010 | 按公司名模糊搜索 | M1 关联 Acme Inc；M3 已手动关联 Acme Inc、Beta Labs 并应用 | 在 Search bar 输入 "acme" | 显示 M1、M3 两条 |
| | | | 将输入修改为 "Labs" | 显示 M3（Companies 含 Beta Labs） |
| TC-011 | 搜索无结果与特殊字符 | 已存在会议 M1~M4 | 在 Search bar 输入 "zzz-no-match" | 列表显示空状态提示 |
| | | | 输入首尾带空格的 "  acme  " | 按 "acme" 匹配，显示 M1、M3 |
| TC-012 | 按 AI Meeting Type 筛选 | 已存在会议 M1~M4 | 在 AI Meeting Type 筛选中选择 GS → Founder | 仅显示 M1、M4 |
| | | | 将筛选改为 Unknown | 仅显示 M2 |
| | | | 将筛选恢复为全部 | 显示全部 4 条 |
| TC-013 | AI Meeting Type 筛选选项完整 | 无 | 展开 AI Meeting Type 筛选下拉 | 选项含 GS → Founder、GS → LP、GS Internal、GS → Partner、Unknown 及全部选项 |
| TC-014 | 按 Status 筛选 | 已存在会议 M1~M4 | 在 Status 筛选中选择 Pending | 仅显示 M2、M4 |
| | | | 将筛选改为 Passed | 仅显示 M1、M3 |
| | | | 将筛选恢复为全部 | 显示全部 4 条 |
| TC-015 | 按 Period 筛选及边界 | 已存在会议 M1(10-20)、M2(10-21)、M3(10-22)、M4(10-23) | 在 Period 中选择 2026-10-21 ~ 2026-10-22 | 显示 M2、M3（起止日期当天均包含） |
| | | | 将 Period 改为 2026-10-24 ~ 2026-10-31 | 列表为空，显示空状态提示 |
| | | | 清除 Period | 显示全部 4 条 |
| TC-016 | 多筛选条件组合 | 已存在会议 M1~M4 | 在 AI Meeting Type 选择 GS → Founder | 显示 M1、M4 |
| | | | 在 Status 选择 Pending | 仅显示 M4 |
| | | | 在 Period 选择 2026-10-20 ~ 2026-10-22 | 列表为空 |
| | | | 将 Period 清除 | 恢复仅显示 M4 |
| TC-017 | 搜索与筛选组合 | 已存在会议 M1~M4 | 在 Status 选择 Passed | 显示 M1、M3 |
| | | | 在 Search bar 输入 "LP" | 仅显示 M3 |
| | | | 清空 Search bar | 显示 M1、M3，筛选条件保持 Passed |

### 三、会议信息卡基础信息与 Scrub Status

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-018 | 拉取信息只读展示 | 进入 M1 详情页 | 查看会议信息卡 | Date 显示 2026-10-20，Duration 显示 45 min，Fireflies ID 显示 01JC8XK2Q7，与 Fireflies 原数据一致 |
| | | | 尝试点击 Date、Duration、Fireflies ID | 均不可编辑 |
| TC-019 | Passed 徽章样式 | 进入 M1 详情页（类型已识别、无 Unidentified） | 查看 Scrub Status 徽章 | 显示绿色 "✓ Passed" |
| TC-020 | 有 Unidentified 人员 → Pending | 会议 M5：类型 GS → LP 已识别，参会人含 Unidentified 的 John Smith | 进入 M5 详情页查看 Scrub Status | 显示红色 "◷ Pending" |
| TC-021 | 会议类型未判定 → Pending | 会议 M6：类型 Unknown，参会人全部已识别 | 进入 M6 详情页查看 Scrub Status | 显示红色 "◷ Pending" |
| TC-022 | 类型与人员均未识别 → Pending | 进入 M2 详情页（Unknown + 1 名 Unidentified） | 查看 Scrub Status | 显示红色 "◷ Pending" |
| TC-023 | 列表与详情状态一致 | M1 为 Passed，M2 为 Pending | 对比列表 Status 列与对应详情页 Scrub Status | 颜色、图标、文案完全一致 |

### 四、AI Meeting Type

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-024 | 下拉选项完整 | 进入 M2 详情页 | 点击 AI Meeting Type 下拉 | 选项依次为 GS → Founder、GS → LP、GS Internal、GS → Partner、Unknown，当前选中 Unknown |
| TC-025 | 切换类型标签实时更新与颜色 | 进入 M2 详情页，当前为灰色 Unknown 标签 | 在下拉中选择 GS → LP | 标签立即变为蓝色 "GS → LP"，无需刷新 |
| | | | 再选择 GS Internal | 标签立即变为蓝色 "GS Internal" |
| | | | 再选择 GS → Partner | 标签立即变为蓝色 "GS → Partner" |
| | | | 再选择 Unknown | 标签变回灰色 "Unknown" |
| TC-026 | 列表与详情标签颜色一致 | M1 为 GS → Founder，M2 为 Unknown | 对比列表 AI Meeting Type 列与详情页标签 | GS → Founder 两处均为蓝色，Unknown 两处均为灰色 |
| TC-027 | 选择 GS → Founder 时 Company 变为必填 | 进入 M2 详情页，Company 为空 | 在 AI Meeting Type 选择 GS → Founder | Company 字段出现必填标识 * |
| | | | 将类型改为 GS → LP | Company 必填标识消失 |
| | | | 再改回 GS → Founder | Company 必填标识重新出现 |

### 五、Company

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-028 | 展示已识别公司 | 进入 M1 详情页 | 查看 Company 字段 | 显示 Acme Inc 标签，标签带 × |
| TC-029 | 搜索添加公司 | M3 已手动关联 Acme Inc 并应用；进入 M3 详情页 | 点击 Company 搜索下拉，输入 "beta" | 下拉显示 Beta Labs |
| | | | 选择 Beta Labs | Company 显示 Acme Inc、Beta Labs 两个标签 |
| | | | 继续搜索并选择 Gamma AI | Company 显示 3 个标签（多选） |
| TC-030 | 移除公司 | 进入 M3 详情页，Company=Acme Inc、Beta Labs | 点击 Beta Labs 标签上的 × | Beta Labs 标签移除，仅剩 Acme Inc |
| | | | 再次搜索并选择 Beta Labs | Beta Labs 重新添加成功 |
| TC-031 | 已选公司不重复添加 | Company 已选 Acme Inc | 搜索 "acme" | Acme Inc 在下拉中显示为已选或不出现，无法重复添加 |
| TC-032 | 仅可搜索有权限公司 | 当前用户无 Delta Health 权限 | 在 Company 搜索框输入 "Delta" | 下拉无结果，Delta Health 不出现 |
| | | | 输入 "a" | 下拉仅包含 Acme Inc、Beta Labs、Gamma AI |
| TC-033 | 搜索无匹配 | 进入任一详情页 | 在 Company 搜索框输入 "NoSuchCo" | 下拉显示无结果提示 |
| TC-034 | GS → Founder 移除全部公司触发必填 | 进入 M1 详情页（GS → Founder，Company=Acme Inc） | 点击 Acme Inc 上的 × | Company 为空，显示必填校验提示；Start Extraction 置灰 |
| | | | 重新添加 Acme Inc | 校验提示消失 |

### 六、Portfolio

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-035 | 默认不选且非必填 | 进入 M3 详情页（GS → LP） | 查看 Portfolio 字段 | 默认未选任何值，无必填标识 * |
| TC-036 | 仅显示有权限 Portfolio | 用户有权限 Fund I、Fund II；租户另有无权限 Fund III | 展开 Portfolio 下拉 | 仅显示 Fund I、Fund II |
| TC-037 | 多选、取消选择与 Confirm 激活 | 进入 M3 详情页，无其他修改，Confirm & Apply Routing 置灰 | 勾选 Fund I | Portfolio 显示 Fund I；Confirm & Apply Routing 按钮激活 |
| | | | 勾选 Fund II | 显示 Fund I、Fund II（多选） |
| | | | 取消勾选 Fund I、Fund II | Portfolio 为空；Confirm & Apply Routing 恢复置灰 |
| TC-038 | Portfolio 仅为标记不影响权限 | 用户 ceo@beta.io 仅有 Beta Labs 权限；M3 Portfolio 未选 | 在 M3 勾选 Fund I，点击 Confirm & Apply Routing | 保存成功，Portfolio 显示 Fund I |
| | | | 以 ceo@beta.io 登录查看 AI 聊天机器人可访问内容 | 可访问内容与修改 Portfolio 前完全一致，不因 Fund I 新增任何权限 |
| TC-039 | GS → Founder 自动带出关联 Portfolio 且只读 | Acme Inc 属于 Fund I；进入 M1 详情页 | 查看 Portfolio 字段 | 自动显示 Fund I，处于只读状态，无法展开下拉或移除 |
| TC-040 | GS → Founder 更换公司后 Portfolio 实时更新 | 进入 M1 详情页，Company=Acme Inc，Portfolio=Fund I | 移除 Acme Inc，添加 Gamma AI | Portfolio 实时变为 Fund II |
| | | | 再添加 Beta Labs | Portfolio 显示 Fund II、Fund I |
| TC-041 | 切换会议类型时 Portfolio 编辑状态变化 | 进入 M3 详情页（GS → LP），Portfolio 可编辑 | 将 AI Meeting Type 改为 GS → Founder，Company 选择 Acme Inc | Portfolio 变为只读，显示 Fund I |
| | | | 将 AI Meeting Type 改回 GS → LP | Portfolio 恢复可编辑多选 |
| TC-042 | 公司无关联 Portfolio | 公司 Beta Labs 移出所有 Portfolio；GS → Founder 会议 Company=Beta Labs | 查看 Portfolio 字段 | 显示为空（"—"），只读，不报错 |

### 七、Participants

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-043 | 角色颜色与 Unidentified 红点 | 进入 M2 详情页，参会人：Tom Lee（LG 内部）、Ivy Chen（Other）、John Smith（Unidentified） | 查看 Participants 区域 | 3 个姓名标签按角色显示不同颜色；仅 John Smith 标签带红点 |
| TC-044 | 同角色颜色一致 | 会议含 2 名 LP：Lisa Wong、Ken Park | 查看两人标签 | 两人标签颜色相同 |
| TC-045 | 点击 Unidentified 打开弹框 | 进入 M2 详情页 | 点击 John Smith 标签 | 弹出 "Assign New External Party" 弹框，含 Name、Email、Organization、Role、Expertise Tags、Validity period |
| | | | 查看 Email 字段 | 预填 john.smith@unknownvc.com |
| TC-046 | 分配 Unidentified 并回流 Cheat Sheet | 弹框已打开（John Smith） | 输入 Organization "Unknown VC"，Role 选择 LP，Expertise Tags 选择 Multiples，Validity period From 选 2026-10-01，To 留空 | 字段填写正常 |
| | | | 点击保存 | 弹框关闭；John Smith 标签红点消失，颜色变为 LP 角色色 |
| | | | 导航到 Cheat Sheet 页面搜索 "John Smith" | 存在该记录：Unknown VC、LP、Multiples、"Oct 1, 2026 – present"，带 "From FF Summary Records" 来源标识 |
| TC-047 | 弹框必填校验 | 弹框已打开（John Smith） | 清空 Organization，不选 Role，点击保存 | 保存失败，Organization、Role 显示必填提示，弹框不关闭 |
| | | | 补全必填字段后点击保存 | 保存成功 |
| TC-048 | 取消弹框不保存 | 弹框已打开（John Smith），已填写 Organization | 点击 Cancel 或关闭图标 | 弹框关闭，John Smith 仍带红点，Cheat Sheet 无新增记录 |
| TC-049 | 弹框异常输入 | 弹框已打开（John Smith） | Email 输入 "john@@abc" 并保存 | 提示邮箱格式不正确 |
| | | | Organization 输入 300 个字符 | 按字段长度上限截断或提示超长 |
| | | | Validity period To 选择早于 From 的日期 | 提示结束日期不能早于开始日期 |
| TC-050 | 已识别外部人员 Name 只读、其他可编辑 | 进入 M3 详情页，Lisa Wong 为 Cheat Sheet 已登记 LP（Organization=NorthCap） | 点击 Lisa Wong 标签 | 打开弹框，Name 显示 "Lisa Wong" 且置灰不可编辑，其余字段带出已登记值 |
| | | | 将 Organization 改为 "NorthCap Partners"，点击保存 | 保存成功，弹框关闭 |
| | | | 导航到 Cheat Sheet 查看 Lisa Wong | Organization 更新为 NorthCap Partners；History 中新增一条版本快照 |
| TC-051 | LG 内部人员无弹框 | 进入 M2 详情页，Tom Lee 为 LG 平台内部用户 | 点击 Tom Lee 标签 | 不弹出任何弹框，页面无变化 |
| TC-052 | 多名 Unidentified 需全部处理 | 会议 M7 类型为 GS → LP，含 2 名 Unidentified：John Smith、Amy Fox | 仅处理 John Smith 并保存 | John Smith 红点消失，Amy Fox 仍带红点；Scrub Status 仍为 Pending；Start Extraction 置灰 |
| | | | 处理 Amy Fox 并保存 | 所有红点消失；Start Extraction 激活 |

### 八、潜在专家识别与审核

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-053 | 潜在专家标签提示 | Mark Chen 未在 Cheat Sheet 标记为专家，在 M1 中对估值倍数提出实质性主张；AI 推测标签为 Multiples | 进入 M1 详情页查看 Participants | Mark Chen 标签显示“可能为专家”提示 |
| TC-054 | 未提出实质性主张者无提示 | M1 中 Tom Lee 等参会人未在证词类别中提出实质性主张 | 查看其他参会人标签 | 无“可能为专家”提示 |
| TC-055 | 已标记专家不重复提示 | Lisa Wong 已在 Cheat Sheet 标记为专家（Multiples），在 M3 中再次发表估值观点 | 进入 M3 详情页查看 Lisa Wong | 不显示“可能为专家”提示 |
| TC-056 | 专家详情弹框内容 | 进入 M1 详情页 | 点击 Mark Chen 标签 | 弹出详细信息弹框，显示姓名、邮箱 mark@acme.com、AI 推测 Expertise tags "Multiples"、"Software usage"（逐条列出），每条含同意、拒绝按钮 |
| | | | 核对 Expertise tags 来源 | 标签值均存在于 Cheat Sheet 标签库中 |
| TC-057 | 同意专家并写入 Cheat Sheet | 专家详情弹框已打开（Mark Chen） | 点击同意 | 弹框关闭，"可能为专家" 提示消失 |
| | | | 导航到 Cheat Sheet 搜索 mark@acme.com | 存在 Mark Chen 记录，Expertise tags 含 Multiples，带 "From FF Summary Records" 来源标识 |
| TC-058 | 拒绝专家不写入 Cheat Sheet | 专家详情弹框已打开（Mark Chen） | 点击拒绝 | 弹框关闭，提示消失 |
| | | | 导航到 Cheat Sheet 搜索 mark@acme.com | 无新增专家记录 / 专长标签 |
| TC-059 | 同意/拒绝按 邮箱 + 标签维度生效 | 已拒绝 mark@acme.com + Multiples；会议 M8 中 Mark Chen 再次被推测为 Multiples 专家，且同时被推测为 Exit trends 专家 | 进入 M8 详情页，点击 Mark Chen | 弹框仅提示 Exit trends（Multiples 已拒绝不再提示） |
| | | | 使用另一邮箱 mark.chen@gmail.com 参会且被推测为 Multiples | 仍提示“可能为专家”（邮箱不同视为不同组合） |

### 九、Start Extraction 按钮

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-060 | 信息完整、无修改时默认置灰 | 进入 M1 详情页（Passed，无未识别信息） | 查看 Start Extraction 按钮 | 按钮置灰不可点击 |
| TC-061 | 信息完整、修改后激活 | 进入 M1 详情页 | 将 Company 新增 Beta Labs | Start Extraction 激活 |
| | | | 移除 Beta Labs 恢复原值 | Start Extraction 恢复置灰（无实际变更） |
| TC-062 | 修改导致信息不完整时置灰 | 进入 M1 详情页（GS → Founder） | 将 AI Meeting Type 改为 GS → LP | Start Extraction 激活 |
| | | | 将 AI Meeting Type 改为 Unknown | Start Extraction 置灰 |
| | | | 将类型改回 GS → Founder 并移除 Acme Inc | Company 为空，Start Extraction 置灰 |
| TC-063 | Pending：仅补全类型不激活 | 进入 M2 详情页（Unknown，Company 空，John Smith 未识别） | 将 AI Meeting Type 选择 GS → Founder | Start Extraction 仍置灰（Company 空、人员未识别） |
| | | | Company 选择 Acme Inc | 仍置灰（John Smith 未处理） |
| | | | 处理 John Smith 并保存 | Start Extraction 激活 |
| TC-064 | Pending：非 Founder 类型无需 Company | 进入 M2 详情页 | AI Meeting Type 选择 GS Internal，处理 John Smith，Company 保持为空 | Start Extraction 激活 |
| TC-065 | Pending：仅类型未知 | 进入 M6 详情页（Unknown，参会人全部已识别） | AI Meeting Type 选择 GS → LP | Start Extraction 激活 |
| TC-066 | 点击后执行提取并置灰 | M2 已补全：GS → Founder、Acme Inc、John Smith 已处理 | 点击 Start Extraction | 显示提取中状态；完成后 Content Routing Matrix 按 GS → Founder 路由规则刷新；按钮置灰 |
| | | | 查看 Scrub Status 徽章 | 变为绿色 ✓ Passed |
| TC-067 | 防重复提交 | M2 已满足激活条件 | 快速连续点击 Start Extraction 两次 | 仅触发一次提取任务 |

### 十、重新分类与路由

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-068 | GS → Founder 路由结果 | M1 已完成提取（GS → Founder） | 查看 Content Routing Matrix | 包含 Founder Memory 1a、Admin Memory 1b、Founder Knowledge Base（Fireflies Essence Summary）、Portfolio Knowledge Base、Cross Company 对应内容行 |
| TC-069 | 重新分类为 GS → LP 自动重算路由 | 进入 M1 详情页 | 将 AI Meeting Type 改为 GS → LP，点击 Start Extraction | Matrix 不再包含 Founder Memory 1a、Founder Knowledge Base 行；包含 Admin Memory 1b（组合级摘要）、Portfolio Knowledge Base、Cross Company、Expert testimony（Fundraising / Market / Multiples）行 |
| TC-070 | 重新分类为 GS Internal / GS → Partner | 进入 M3 详情页（GS → LP） | 将类型改为 GS Internal，点击 Start Extraction | Matrix 显示涉及具体公司的 Admin Memory 1b、Portfolio KB 摘要，无 Founder 相关行 |
| | | | 将类型改为 GS → Partner，点击 Start Extraction | Matrix 显示涉及具体公司退出的摘要，Expert testimony 行涵盖商业购买行为、软件使用、估值倍数、买家行为、退出趋势 |
| TC-071 | 更改公司后路由到新公司 | M1 Company=Acme Inc 已路由 | 将 Company 改为 Gamma AI，点击 Start Extraction 后点击 Confirm & Apply Routing | Founder Memory 1a 等内容路由至 Gamma AI；Acme Inc 侧不再包含该会议内容 |
| TC-072 | 进行中交易信息不进入 Cross Company | M1 转录中讨论了 Acme 正在谈判的并购条款 | 完成提取后查看 Cross Company 行 | 不包含进行中交易信息，该信息仅出现在 Admin Memory 1b 行 |

### 十一、Content Routing Matrix — Content 编辑

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-073 | 内容展示为 bullet | M1 已完成提取 | 查看 Admin Memory 1b 行 Content 单元格 | 内容为处理后的摘要，每行一条 bullet，无原始逐字转录 |
| TC-074 | 编辑出现琥珀高亮边框 | M1 已完成提取 | 点击 Admin Memory 1b 的 Content 单元格，在末尾新增一行 "Pricing pilot planned for Q1" | 该单元格出现琥珀色高亮边框，新增内容显示为一条新 bullet |
| | | | 查看未修改的其他行 | 无高亮边框 |
| TC-075 | Save 仅保存当前行 | Admin Memory 1b 与 Portfolio KB 两行均已修改且均显示琥珀边框 | 点击 Admin Memory 1b 行底部 Save | 该行保存成功，琥珀边框消失 |
| | | | 查看 Portfolio KB 行 | 仍保持琥珀边框与未保存内容 |
| | | | 刷新页面 | Admin Memory 1b 为新内容；Portfolio KB 恢复为原内容 |
| TC-076 | Cancel 仅还原当前行 | Admin Memory 1b 与 Portfolio KB 两行均已修改 | 点击 Portfolio KB 行底部 Cancel | 该行还原为修改前内容，琥珀边框消失 |
| | | | 查看 Admin Memory 1b 行 | 修改内容和琥珀边框仍保留 |
| TC-077 | 改回原值的边框表现 | Admin Memory 1b 原内容为 "Revenue grew steadily" | 修改为 "Revenue grew fast"，再手动改回 "Revenue grew steadily" | 琥珀边框消失（或 Save 后无实际变更），不产生多余保存记录 |
| TC-078 | Save 时重新去逐字化与脱敏 | M1 Founder KB 行可编辑；原转录含原句 "We closed $4.2M ARR with Walmart last quarter" | 在 Founder KB 行新增 bullet "Acme closed $4.2M ARR with Walmart, contact mark@acme.com"，点击 Save | 显示处理中状态，完成后保存 |
| | | | 查看保存后的内容 | 公司名 Acme、客户名 Walmart、邮箱 mark@acme.com、具体数字 $4.2M 被剥离（可保留 ARR 区间大致轮廓，如 "low single-digit $M ARR"）；与原转录近逐字匹配的句子被移除 |
| TC-079 | 脱敏失败不保存 | 模拟脱敏服务超时 | 修改某行内容并点击 Save | 提示保存失败，内容不入库，该行保持编辑态与琥珀边框 |
| TC-080 | 清空单元格保存 | M1 Cross Company 行有 3 条 bullet | 清空全部内容并点击 Save | 按规则提示内容不能为空，或保存为空且该行对所有角色无可见内容（以实现为准，需与产品确认） |
| TC-081 | 超长与特殊字符内容 | 任一可编辑行 | 输入 5000 字符内容及 "<b>test</b>&emoji😀"，点击 Save | 保存后按纯文本显示，无 XSS，无乱码；超长按上限提示 |

### 十二、Visible to 与 Authorize

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-082 | Visible to 展示可见角色 | M1 已完成提取 | 查看各行 Visible to 列 | Founder Memory 1a 行显示 Founder；Admin Memory 1b 行显示 Admin；Portfolio KB 行显示 Portfolio 相关角色 |
| TC-083 | 相同内容合并展示 | M1 中 Founder Memory 1a 与 Admin Memory 1b 生成的摘要文本完全相同 | 查看 Content Routing Matrix | 两者合并为一行，Visible to 同时显示 Founder、Admin |
| | | | 修改合并行内容并 Save | 合并行内容对 Founder、Admin 同时生效 |
| TC-084 | 内容不同则分行展示 | M1 中 1a 与 1b 摘要文本不同 | 查看 Content Routing Matrix | 分为两行，各自 Visible to 仅显示对应角色 |
| TC-085 | Expert testimony 双端措辞 | M3（GS → LP）中 Lisa Wong 提出 Multiples 证词，已完成提取 | 查看 Expert testimony 行 | 分别展示管理端措辞（含提供者 Lisa Wong、角色 LP、组织 NorthCap、时间戳、专长标签）和 Founder 端措辞 |
| | | | 核对 Founder 端措辞 | 仅含内容摘要与专长标签 Multiples，不含姓名、组织、角色等任何来源信息 |
| TC-086 | GS → Founder 会议专家证词限制 | M1 中 Mark Chen 已确认为专家，发言涉及市场趋势与 Acme 自身客户数据 | 完成提取后查看 Expert testimony 行 | 仅包含市场情况相关证词；Acme 自身数据、客户、计划不出现在 Expert testimony 中 |
| TC-087 | 勾选授权后角色可见 | M1 Founder Memory 1a 行 Authorize 未勾选；Acme 创始人账号 mark@acme.com | 勾选该行 Authorize，点击 Confirm & Apply Routing | 保存成功 |
| | | | 以 mark@acme.com 登录，在 AI 聊天机器人提问 "What was discussed in the Q3 board sync?" | 回答包含该行内容 |
| TC-088 | 取消授权后角色不可见 | 上一用例已授权 | 以管理员取消勾选该行 Authorize，点击 Confirm & Apply Routing | 保存成功 |
| | | | 以 mark@acme.com 再次提问相同问题 | 回答不再包含该行内容 |
| TC-089 | 多行授权组合 | M1 共 5 行内容 | 仅勾选第 1、3 行 | 仅这 2 行对相应角色可见 |
| | | | 全部勾选 | 5 行全部对相应角色可见 |
| | | | 全部取消勾选 | 所有角色均不可见任何内容 |
| TC-090 | Founder 侧不呈现逐字原文 | M1 已授权 Founder 相关行 | 以 mark@acme.com 在 AI 聊天机器人查询会议内容 | 返回内容中无原始转录逐字句子 |

### 十三、Discard Changes / Confirm & Apply Routing / 审计日志

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-091 | Discard Changes 撤销所有变更 | 进入 M1 详情页 | 修改 AI Meeting Type 为 GS → LP、新增 Company Beta Labs、取消一行 Authorize | 页面显示变更 |
| | | | 点击 Discard Changes | 所有字段恢复为 GS → Founder、Acme Inc、原授权状态；Start Extraction 置灰 |
| TC-092 | 无变更时 Confirm & Apply Routing 置灰 | 进入 M1 详情页，无任何修改 | 查看 Confirm & Apply Routing | 按钮置灰 |
| TC-093 | Confirm & Apply Routing 实时生效 | M1 已修改 Founder Memory 1a 内容并保存、已授权 | 点击 Confirm & Apply Routing | 提示应用成功 |
| | | | 立即以 mark@acme.com 在 AI 聊天机器人查询 | 返回最新内容，无需等待下一次定时任务 |
| TC-094 | 离开页面未保存提示 | 进入 M1 详情页并修改 AI Meeting Type | 点击面包屑返回列表 | 提示存在未应用变更，可选择留下或放弃 |
| TC-095 | 审计日志记录 | 管理员 admin@lgcapital.com 在 M1 将类型从 GS → Founder 改为 GS → LP，取消一行授权并 Confirm & Apply Routing | 查看审计日志 | 新增记录：操作人 admin@lgcapital.com、时间、会议 01JC8XK2Q7、类型 GS → Founder → GS → LP、授权变更明细 |
| | | | 查看 AI 自动路由的 M3 记录 | 存在系统自动路由决策日志 |

### 十四、公司变更触发 Pending 自动匹配

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-096 | 新增公司触发自动匹配 | M4 为 Pending 的 GS → Founder 会议，参会人 leo@newco.ai 未匹配公司 | 在公司管理中新增公司 NewCo AI（Team 域名 newco.ai，状态 Active） | 系统自动匹配 M4，Company 设置为 NewCo AI，自动路由；Status 变为 Passed |
| TC-097 | 编辑公司人员触发自动匹配 | M4 为 Pending，参会人 leo@newco.ai 未匹配；NewCo AI 未登记 | 编辑 Beta Labs，新增人员邮箱 leo@newco.ai | M4 自动匹配到 Beta Labs 并路由 |
| TC-098 | 匹配失败保持 Pending | M4 为 Pending，参会人 leo@newco.ai | 新增公司 Zeta Inc（Team 域名 zeta.com，人员 cfo@zeta.com） | M4 仍为 Pending，Company 仍为空 |
| TC-099 | 非 GS → Founder 的 Pending 不触发 | M2 为 Pending 的 Unknown 会议 | 新增公司并添加 M2 中某参会人邮箱 | M2 不会被自动路由，仍为 Pending |

### 十五、端到端流程

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-100 | Pending 会议人工处理全流程 | Fireflies 中存在 2026-10-28 会议 "Acme Strategy Call"，参会人 Tom Lee、mark@acme.com、John Smith（未登记）；对应样本 F23 | 等待每日定时任务执行并完成分析 | Records 列表出现该会议，AI Meeting Type=GS → Founder（蓝，Tom + Mark 已满足规则），Companies=Acme Inc，Status=◷ Pending（红，因 John Smith 未识别） |
| | | | 在 Status 筛选选择 Pending，点击该行 Review | 进入详情页，Start Extraction 置灰，John Smith 带红点；Company 下显示 “通过邮箱域名 acme.com 匹配至 Acme Inc” |
| | | | 查看 Portfolio 字段 | 自动显示 Fund I 且只读 |
| | | | 点击 John Smith，填写 Organization "Unknown VC"、Role LP、Expertise Tags Multiples、Validity From 2026-10-01，保存 | 红点消失；Start Extraction 激活 |
| | | | 点击 Start Extraction | 提取完成，Matrix 按 GS → Founder 规则生成；按钮置灰；Scrub Status 变为 ✓ Passed |
| | | | 编辑 Founder Memory 1a 新增一条 bullet，点击该行 Save | 重新脱敏后保存，琥珀边框消失 |
| | | | 勾选 Founder Memory 1a 的 Authorize，点击 Confirm & Apply Routing | 应用成功 |
| | | | 以 mark@acme.com 在 AI 聊天机器人查询本次会议 | 可看到 1a 脱敏内容，无逐字原文 |
| | | | 返回 Records 列表 | 该会议 Status=✓ Passed，AI Meeting Type=GS → Founder，Companies=Acme Inc |
| | | | 导航到 Cheat Sheet 搜索 John Smith | 存在记录且带 "From FF Summary Records" 标识 |
| | | | 查看审计日志 | 记录人员指派、内容修改、授权与路由应用全部操作 |
| TC-101 | Passed 会议复核与修正全流程 | 会议 "Exit Options Call"（样本 F06，GS → Partner，Passed），Paul Kim 未标记专家，被提示“可能为专家” | 从列表点击 "Exit Options Call" 会议名进入详情 | 显示 ✓ Passed，Start Extraction 置灰 |
| | | | 点击 Paul Kim，同意推测标签 Multiples | Cheat Sheet 中 paul@exitco.com 新增专长标签 Multiples，带 "From FF Summary Records" 来源标识 |
| | | | Portfolio 勾选 Fund I | Confirm & Apply Routing 激活 |
| | | | 将 Expert testimony 行管理端措辞修改后 Save，勾选 Authorize | 保存成功，Founder 端措辞不含来源信息 |
| | | | 点击 Confirm & Apply Routing | 应用成功，审计日志记录本次覆写 |

---

