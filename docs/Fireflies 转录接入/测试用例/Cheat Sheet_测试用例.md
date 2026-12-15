# 测试用例：Cheat Sheet（External Parties Registry 外部人员登记表）

- **需求来源**：https://github.com/WenchaoChen1/LG/blob/master/docs/Fireflies%20%E8%BD%AC%E5%BD%95%E6%8E%A5%E5%85%A5/%E8%B0%83%E7%A0%94/Cheat%20Sheet-%E9%9C%80%E6%B1%82%E6%96%87%E6%A1%A3.md
- **设计稿**：Cheat Sheet 列表页、Add external party 弹窗
- **适用页面**：Fireflies Management → Cheat Sheet Tab、Add/Edit external party 弹窗、Role History 历史详情页
- **生成时间**：2026-09-28
---

## 需求清单

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R1 | UI 需求 | 页面标题 Fireflies Management，Tab 依次为 Fireflies Summary Records、Fireflies Configuration、Cheat Sheet、Fireflies Raw Data；Cheat Sheet 下展示 External Parties Registry 卡片与 Add external party 按钮 |
| R2 | 功能需求 | 列表展示 6 列：Name、Email(s)、Organization、Role、Expertise tags、Validity period，行尾为 History / Edit 操作链接 |
| R3 | UI 需求 | 顶部统计条展示当前被标记 needs review 的条数，文案形如「2 entries are overdue and flagged "needs review".」 |
| R4 | 业务规则 | 姓名为唯一识别符，不可重复 |
| R5 | UI 需求 | Email(s) 可多个，多个时全部换行展示；显示不开时以省略号截断 |
| R6 | UI 需求 | Expertise tags 以灰色小标签展示，可多个；显示不开时以省略号截断 |
| R7 | UI 需求 | Role 以蓝色标签展示 |
| R8 | UI 需求 | Validity period 格式如 "Aug 2, 2026 – Dec 5, 2026"；开放式条目以 present 结尾 |
| R9 | 业务规则 | 超过 90 天未复核的记录，在 Validity period 下方展示琥珀色 "Needs review" 标签 |
| R10 | 业务规则 | 管理员审核会议总结时导入的条目，在 Name 下方展示蓝色 "From FF Summary Records" 标签；手动新增条目无该标签 |
| R11 | 功能需求 | 角色下拉筛选，默认值 "All roles" |
| R12 | 功能需求 | 搜索框支持模糊搜索，placeholder 为 "Search name, email, organization or expertise"，检索 Name、Email(s)、Organization、Expertise 四个字段 |
| R13 | 功能需求 | 点击 Add external party 弹出新增弹窗，字段依次为 Name、Email(s)、Organization、Role、Expertise tags、Validity period |
| R14 | 业务规则 | Name 提交后不可更改，作为唯一识别符 |
| R15 | 功能需求 | Email(s) 通过 "+ Add another email" 添加多个 |
| R16 | 业务规则 | Role 为固定下拉选项：LP、Strategic Partner、Exit Partner、Founder、GS staff、Other，弹窗默认值为 LP |
| R17 | 业务规则 | Founder 与 GS staff 并非都有 LG 账户，Cheat Sheet 仍保留这两个角色标签 |
| R18 | 功能需求 | Expertise tags 支持输入标签（placeholder "Type a tag"），通过 "+ Add another tag" 添加多个 |
| R19 | 业务规则 | Validity period 用两个日历选择器：From 必填，To 可留空代表开放式；弹窗内有辅助文案说明该规则 |
| R20 | 业务规则 | 会议发生时间落在的区间若与其他历史记录重合，以最后一个覆盖该时间的记录为准 |
| R21 | 功能需求 | Confirm 按钮在必填项未满足时置灰禁用；点击提交后弹出确认弹框，告知姓名不可编辑 |
| R22 | 功能需求 | Cancel 按钮关闭弹框，不保存任何输入 |
| R23 | 功能需求 | 点击 Edit 弹出编辑弹窗，内容与新增弹窗相同，Name 置灰不可编辑 |
| R24 | 功能需求 | 点击 History 进入该人员的 Role History 独立页面 |
| R25 | UI 需求 | History 页面含可点击面包屑 Fireflies / Cheat Sheet / Role History，前两级可跳回对应页面 |
| R26 | UI 需求 | History 为独立页面表格展示，不做行内展开 |
| R27 | 数据需求 | History 每个版本保留完整快照：Name、Email(s)、Role、Organization、Expertise tags、Validity period、Updated by（含更新日期） |
| R28 | UI 需求 | History 中 Role 以蓝色标签、Expertise tags 以灰色小标签展示 |
| R29 | 业务规则 | History 按生效日期排序，可追溯每个人在每个时期的完整登记状态 |
| R30 | 边界条件 | 空列表、无 Expertise tags、搜索/筛选无结果、日期非法等边界场景 |

---

## 测试用例

### 一、页面框架与列表展示

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-001 | 页面框架与 Tab 导航 | 已登录并进入 Fireflies Management 页面 | 观察页面标题与 Tab 栏 | 标题为 "Fireflies Management"；Tab 依次为 Fireflies Summary Records、Fireflies Configuration、Cheat Sheet、Fireflies Raw Data |
| | | | 点击 "Cheat Sheet" Tab | 该 Tab 文字高亮并带橙色下划线；下方展示 "External Parties Registry" 卡片，卡片右上角为橙色 "Add external party" 按钮 |
| TC-002 | 列表表头与操作列 | 已进入 Cheat Sheet 且列表有数据 | 观察表格表头与行尾 | 表头依次为 Name、Email(s)、Organization、Role、Expertise tags、Validity period；行尾为无表头操作列，展示 History、Edit 两个橙色文字链接 |
| TC-003 | Needs review 统计条数与文案 | 采用设计稿基准数据；Priya Raghunathan 与 Sofia Lindqvist 最后复核日期早于 2026-06-29（距今 > 90 天），其余 4 条均在 90 天内 | 观察表格上方提示条 | 展示「2 entries are overdue and flagged "needs review".」，条数与实际标记行数一致 |
| | | | 点击 Priya Raghunathan 行的 Edit 并保存（完成一次复核），返回列表 | 提示条更新为 1 条（单数文案正确，如 "1 entry is overdue…"），Priya 行的 Needs review 标签消失 |
| | | 列表中无任何记录被标记 needs review | 进入 Cheat Sheet 页面 | 不展示该提示条，表格正常展示 |
| TC-004 | From FF Summary Records 来源标签 | Michael Brown 为管理员审核会议总结时导入；Eleanor Whitfield 为手动新增 | 查看 Michael Brown 行的 Name 列 | 姓名下方展示蓝色小标签 "From FF Summary Records" |
| | | | 查看 Eleanor Whitfield 行的 Name 列 | 仅展示姓名，无来源标签 |
| TC-005 | 姓名唯一识别符 | 列表存在多条记录 | 浏览全部记录的 Name 列 | 不存在两条姓名完全相同的记录 |
| TC-006 | 单个与多个 Email 展示 | 采用设计稿基准数据 | 查看 Michael Brown 行 Email(s) 列 | 单行展示 m.brown@atlas-exit.com |
| | | | 查看 Eleanor Whitfield 行 Email(s) 列 | eleanor@northbridge-cap.com 与 e.whitfield@gmail.com 分两行完整展示，均不丢失 |
| TC-007 | 超长 Email 换行不撑破布局 | Eleanor Whitfield 的 eleanor@northbridge-cap.com 长度超出列宽 | 查看该单元格 | 单元格内自动换行展示完整地址，不撑破表格、不产生横向滚动条 |
| TC-008 | Email 数量过多时省略号截断 | 存在一条记录含 6 个 Email，超出单元格可展示范围 | 查看该行 Email(s) 列 | 展示可容纳的 Email，末尾以省略号（…）标识；悬停或点击可查看全部 6 个 |
| TC-009 | Role 蓝色标签展示 | 采用设计稿基准数据 | 查看各行 Role 列 | LP、Exit Partner、Strategic Partner、Other 均以**蓝色标签**形式展示，非纯文本 |
| TC-010 | Expertise tags 灰色小标签与换行 | Priya Raghunathan 含 3 个标签：Semiconductors、Supply chain、Manufacturing scale-up | 查看该行 Expertise tags 列 | 3 个标签均以**灰色小标签**展示；一行放不下时换行展示，全部可见 |
| | | 存在一条记录含 8 个标签，超出单元格可展示范围 | 查看该行 Expertise tags 列 | 展示可容纳的标签，末尾以省略号（…）标识；悬停或点击可查看全部 |
| | | 存在一条记录未填写任何 Expertise tags | 查看该行 Expertise tags 列 | 展示空值占位，不显示 undefined/null、不报错 |
| TC-011 | Validity period 闭区间格式 | Michael Brown 有效期 From=2026-09-04、To=2026-12-05 | 查看该行 Validity period 列 | 展示 "Sep 4, 2026 – Dec 5, 2026"，格式为「月缩写 日, 年 – 月缩写 日, 年」 |
| TC-012 | Validity period 开放式以 present 结尾 | Eleanor Whitfield 有效期 From=2026-08-02、To 为空 | 查看该行 Validity period 列 | 展示 "Aug 2, 2026 – present" |
| TC-013 | Needs review 标签位置与样式 | 承接 TC-003 基准数据 | 查看 Priya Raghunathan、Sofia Lindqvist 两行 | 两行均在 Validity period **下方**展示琥珀色 "Needs review" 标签，与日期文本分行显示 |
| | | | 查看 Eleanor Whitfield、Michael Brown、Daniel Okafor、Tingting Song 四行 | 均不展示 Needs review 标签 |
| TC-014 | Needs review 90 天边界 | 当前日期 2026-09-28 | 查看最后复核日期为 2026-06-29（距今 91 天）的记录 | 展示 "Needs review"（91 > 90，满足"超过 90 天"） |
| | | | 查看最后复核日期为 2026-06-30（距今恰好 90 天）的记录 | **不**展示 "Needs review"（90 天不算超过） |
| | | | 查看最后复核日期为 2026-07-01（距今 89 天）的记录 | 不展示 "Needs review" |
| TC-015 | 空列表状态 | 登记表中无任何外部人员记录 | 进入 Cheat Sheet Tab | 展示空态提示与 Add external party 按钮，表格不报错、不展示空白行，不展示 needs review 统计条 |

### 二、搜索与角色筛选

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-016 | 搜索框与角色下拉默认态 | 已进入 Cheat Sheet Tab | 观察表格上方的搜索框与下拉框 | 搜索框 placeholder 为 "Search name, email, organization or expertise"；右侧下拉框默认显示 "All roles" |
| | | | 展开角色下拉 | 选项含 All roles 及 LP、Strategic Partner、Exit Partner、Founder、GS staff、Other |
| TC-017 | 按 Name 模糊搜索 | 采用设计稿基准数据 | 在搜索框输入 "So" | 命中 Sofia Lindqvist、Tingting Song（Song 含 "So"），其余记录不展示 |
| TC-018 | 按 Email 模糊搜索 | 采用设计稿基准数据 | 在搜索框输入 "atlas-exit" | 仅展示 Michael Brown 一条记录 |
| TC-019 | 按 Organization 模糊搜索 | 采用设计稿基准数据 | 在搜索框输入 "Capital" | 展示 Eleanor Whitfield（Northbridge Capital）、Tingting Song（Goldie Capital）两条 |
| TC-020 | 按 Expertise 模糊搜索 | 采用设计稿基准数据 | 在搜索框输入 "Healthcare" | 仅展示 Eleanor Whitfield 一条记录 |
| TC-021 | 搜索大小写不敏感与清空恢复 | 采用设计稿基准数据 | 在搜索框输入 "semiforge" | 命中 Priya Raghunathan，验证不区分大小写 |
| | | | 清空搜索框 | 列表恢复展示全部 6 条记录 |
| TC-022 | 搜索不检索 Role 字段（负向） | 采用设计稿基准数据，无记录的 Name/Email/Organization/Expertise 含 "Exit Partner" 字样 | 在搜索框输入 "Exit Partner" | 返回无匹配结果（搜索范围不含 Role 字段） |
| TC-023 | 搜索无结果与异常输入 | 已进入 Cheat Sheet Tab | 输入 "zzzzz" | 展示无匹配结果空态，不展示任何数据行 |
| | | | 清空后输入 `<script>@#$%^&*` | 页面不报错、不执行脚本，返回无匹配结果 |
| | | | 清空后输入 300 个字符的超长字符串 | 输入框不崩溃，返回无匹配结果，页面布局正常 |
| TC-024 | 按角色筛选与取消筛选 | 采用设计稿基准数据（LP×2、Exit Partner×1、Strategic Partner×1、Other×2） | 在角色下拉选择 "LP" | 仅展示 Eleanor Whitfield、Sofia Lindqvist 两条 |
| | | | 改选 "Other" | 仅展示 Daniel Okafor、Tingting Song 两条，原 LP 结果被替换 |
| | | | 改回 "All roles" | 列表恢复展示全部 6 条记录 |
| | | 登记表中无 Founder 角色记录 | 选择 "Founder" | 展示无匹配结果空态，筛选条件保持可见可清除 |
| TC-025 | 搜索与角色筛选组合联动 | 采用设计稿基准数据 | 先选择角色 "LP"，再在搜索框输入 "Nordics" | 仅展示 Sofia Lindqvist 一条（同时满足角色为 LP 且字段含 Nordics） |
| | | | 保持搜索词不变，将角色改为 "Other" | 列表实时刷新为无匹配结果，验证两个条件同步联动 |
| | | | 将角色改回 "All roles"，保留搜索词 "Nordics" | 展示 Sofia Lindqvist 一条 |

### 三、Add external party 弹窗

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-026 | 打开弹窗与字段结构 | 已进入 Cheat Sheet Tab | 点击 "Add external party" 按钮 | 弹出标题为 "Add external party" 的弹窗 |
| | | | 观察弹窗字段与文案 | 字段依次为 Name（placeholder "Full name"）、Email(s)（placeholder "name@example.com" + "+ Add another email" 链接）、Organization（placeholder "Organization"）、Role（下拉）、Expertise tags（placeholder "Type a tag" + "+ Add another tag" 链接）、Validity period（From / To 两个日历输入框，中间以 – 分隔）；底部为 Cancel 与 Confirm 按钮 |
| | | | 观察 Validity period 下方辅助文案 | 展示「"From" is required. Leave "To" empty to show the period as open-ended — e.g. "Aug 2, 2025 – present".」 |
| TC-027 | Confirm 按钮禁用与启用 | 新增弹窗刚打开，所有字段为空 | 观察 Confirm 按钮 | Confirm 呈置灰禁用态，不可点击 |
| | | | 仅填写 Name = "Alice Chen" | Confirm 仍为禁用态（From 未填） |
| | | | 继续将 Validity period 的 From 选择为 2026-09-01 | Confirm 变为可点击的启用态 |
| | | | 清空 Name | Confirm 回到禁用态，验证启用条件双向生效 |
| TC-028 | Name 重复校验 | 列表中已存在 "Eleanor Whitfield" | 在 Name 输入 "Eleanor Whitfield"，填写 From 后点击 Confirm | 提示姓名已存在/不可重复，阻止提交，保证姓名的唯一识别符属性 |
| TC-029 | 添加与删除多个 Email | 新增弹窗已打开 | 在 Email(s) 输入 alice@vc-fund.com，点击 "+ Add another email" | 新增一个空 Email 输入行，原输入保留 |
| | | | 在第二行输入 alice.chen@gmail.com，再次点击 "+ Add another email" 并输入 a.chen@backup.com | 三个 Email 输入行并存，内容分别正确保留 |
| | | | 删除第二行 | 第二行被移除，剩余 alice@vc-fund.com、a.chen@backup.com，顺序与内容不乱 |
| TC-030 | Email 格式校验 | 新增弹窗已打开 | 在 Email(s) 输入 "abc@@@"，填写 Name 与 From 后点击 Confirm | 提示 Email 格式不正确，阻止提交 |
| TC-031 | Role 默认值与选项切换 | 新增弹窗已打开 | 观察 Role 字段默认值 | 默认显示 "LP" |
| | | | 展开 Role 下拉 | 展示且仅展示 6 个选项：LP、Strategic Partner、Exit Partner、Founder、GS staff、Other，不可自由输入 |
| | | | 选择 "Strategic Partner" | Role 字段更新为 Strategic Partner，原 LP 被替换（单选互斥） |
| TC-032 | 保留 Founder 与 GS staff 角色 | 新增弹窗已打开；对应人员在 LG 系统中无账户 | Role 选择 "Founder"，填写 Name = "Jack Wu"、From = 2026-09-01，提交 | 提交成功，列表新增该记录，Role 标签为 Founder，不因无 LG 账户而拦截 |
| | | | 重复上述操作，Role 选择 "GS staff"，Name = "Lily Ma" | 提交成功，Role 标签为 GS staff |
| TC-033 | 添加与删除多个 Expertise tag | 新增弹窗已打开 | 在 Expertise tags 输入 "Fintech"，点击 "+ Add another tag" | 新增一个空标签输入行，已输入的 Fintech 保留 |
| | | | 依次输入 "SaaS"、"AI"，共 3 个标签 | 三个标签并存，内容正确 |
| | | | 删除 "SaaS" 标签 | 仅剩 Fintech、AI，未误删其他标签 |
| | | | 重新添加 "SaaS" | 恢复为 Fintech、AI、SaaS，验证重加路径可用 |
| | | | 提交后在列表查看该行 | Expertise tags 列以灰色小标签展示 Fintech、AI、SaaS 三个标签 |
| TC-034 | To 留空提交为开放式有效期 | 新增弹窗已打开 | 填写 Name = "Alice Chen"，From 选择 2026-08-02，To 不选择，提交 | 提交成功；列表该行 Validity period 展示 "Aug 2, 2026 – present" |
| TC-035 | From 与 To 同时填写 | 新增弹窗已打开 | Name = "Bob Lin"，From = 2026-08-02，To = 2026-12-31，提交 | 提交成功；列表展示 "Aug 2, 2026 – Dec 31, 2026" |
| TC-036 | 边界：To 早于 From 与 From 等于 To | 新增弹窗已打开 | From 选择 2026-12-31，To 选择 2026-08-02，点击 Confirm | 提示结束日期不得早于起始日期，阻止提交 |
| | | | 将 From 与 To 均改为 2026-08-02，提交 | 提交成功，列表展示 "Aug 2, 2026 – Aug 2, 2026"（单日有效期合法） |
| TC-037 | Confirm 触发二次确认弹框 | 新增弹窗必填项已满足，Confirm 为启用态 | 点击 Confirm | 弹出确认弹框，文案明确告知"提交后姓名不可编辑" |
| | | | 点击确认弹框中的"取消" | 关闭确认弹框返回新增弹窗，已填内容全部保留，记录未写入列表 |
| | | | 重新点击 Confirm，在确认弹框点击"确定" | 提交成功，弹窗关闭，列表新增该行，各列数据与填写一致 |
| TC-038 | Cancel 取消不保存 | 新增弹窗已打开，已填写 Name = "Tom Zhao" 及其他字段 | 点击 Cancel | 弹窗关闭，列表中不新增 "Tom Zhao" 记录 |
| | | | 重新点击 Add external party | 弹窗为全新空白状态，Role 回到默认 LP，不残留上次输入内容 |

### 四、有效期区间重合与取值规则

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-039 | 区间重合时以最后一条记录为准 | 外部人员 "Eleanor Whitfield" 存在两条记录：A（先创建）Role=LP，有效期 2026-01-01 – 2026-12-31；B（后创建）Role=Exit Partner，有效期 2026-06-01 – present。待判定会议时间为 2026-08-15（同时落入 A、B） | 按会议时间 2026-08-15 取该人员登记信息 | 采用记录 B，Role 取值为 **Exit Partner**，不取记录 A 的 LP |
| TC-040 | 会议时间仅落入较早区间时取该区间 | 同 TC-039 数据；待判定会议时间为 2026-03-10（仅落入 A，不在 B 的 2026-06-01 起区间内） | 按会议时间 2026-03-10 取该人员登记信息 | 采用记录 A，Role 取值为 **LP** |
| TC-041 | 边界：会议时间恰好等于后一记录起始日 | 同 TC-039 数据；待判定会议时间为 2026-06-01（恰好等于 B 的 From） | 按会议时间 2026-06-01 取值 | 记录 B 已生效，Role 取值为 **Exit Partner** |
| TC-042 | 边界：会议时间恰好等于记录结束日 | "Priya Raghunathan" 仅有一条记录：Role=Strategic Partner，有效期 2026-02-18 – 2026-05-21 | 按会议时间 2026-05-21 取值 | 该记录覆盖当天，Role 取值为 **Strategic Partner**（结束日含当天） |
| TC-043 | 会议时间落在所有区间之外 | 同 TC-042 数据；待判定会议时间为 2026-09-15 | 按会议时间 2026-09-15 取值 | 不匹配该人员的任何有效期记录，不以过期记录身份参与取值 |
| TC-044 | 三条区间重合取最后一条 | "Daniel Okafor" 按创建先后存在三条记录：C（Other，2026-01-01 – present）、D（Founder，2026-03-01 – 2026-09-30）、E（GS staff，2026-05-01 – present）；待判定会议时间为 2026-07-20（三条均覆盖） | 按会议时间 2026-07-20 取值 | 采用最后一条记录 E，Role 取值为 **GS staff** |
| TC-045 | 开放式区间与闭区间重合 | "Sofia Lindqvist" 存在记录 F（LP，2025-12-09 – 2026-03-11，先创建）与记录 G（Other，2026-01-01 – present，后创建）；待判定会议时间为 2026-09-20 | 按会议时间 2026-09-20 取值 | 仅记录 G（开放式）覆盖该日期，Role 取值为 **Other** |

### 五、Edit 编辑弹窗

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-046 | 打开编辑弹窗并回填原值 | 列表存在 Eleanor Whitfield：2 个 Email、Organization=Northbridge Capital、Role=LP、Expertise tags=Fund-of-funds/Healthcare/LPAC、有效期 2026-08-02 – present | 点击该行 Edit 链接 | 弹出编辑弹窗，字段结构与新增弹窗一致；各字段回填原有值，与列表数据完全一致（含 2 个 Email、3 个标签、From 与空 To） |
| TC-047 | Name 置灰不可编辑 | 承接 TC-046，编辑弹窗已打开 | 点击 Name 输入框并尝试输入 "Eleanor W." | Name 字段呈置灰（disabled）样式，不可聚焦、不可修改，始终显示 "Eleanor Whitfield" |
| TC-048 | 编辑各字段并保存生效 | 承接 TC-046 | 追加 Email = e.whitfield@nb.com；Organization 改为 "Northbridge Capital LLP"；Role 改为 "Strategic Partner"；删除 LPAC 标签并添加 "Secondaries"；To 选择 2026-11-30；提交保存 | 保存成功；列表该行 Email(s) 展示 3 个、Organization 为 Northbridge Capital LLP、Role 蓝标签为 Strategic Partner、Expertise tags 为 Fund-of-funds/Healthcare/Secondaries、Validity period 由 "Aug 2, 2026 – present" 变为 "Aug 2, 2026 – Nov 30, 2026" |
| TC-049 | 编辑弹窗 Cancel 不保存 | 承接 TC-046 | 将 Organization 改为 "Changed Org"，点击 Cancel | 弹窗关闭，列表该行 Organization 仍为原值 "Northbridge Capital"，修改未保存 |
| TC-050 | 编辑保存后刷新复核状态 | Priya Raghunathan 行当前展示 Needs review，顶部统计条为 2 条 | 点击该行 Edit，不改内容直接保存 | 该行 Needs review 标签消失，顶部统计条更新为 1 条，复核日期刷新为 2026-09-28 |

### 六、History 历史记录详情页

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-051 | 进入历史详情页与面包屑 | Eleanor Whitfield 已发生至少一次编辑 | 点击该行 History 链接 | 跳转至独立的 Role History 页面，展示该人员的历史记录表格 |
| | | | 观察页面顶部面包屑 | 展示三级面包屑 Fireflies / Cheat Sheet / Role History；前两级为可点击链接样式，当前级 Role History 不可点击 |
| | | | 点击面包屑中的 "Cheat Sheet" | 返回 Cheat Sheet 列表页 |
| | | | 重新进入 Role History，点击面包屑中的 "Fireflies" | 跳转至 Fireflies 页面 |
| TC-052 | 不做行内展开（负向） | 已在 Cheat Sheet 列表页 | 观察列表每一行是否存在展开箭头/折叠图标 | 列表行内**无**展开控件；历史信息仅能通过 History 链接进入独立页面查看 |
| TC-053 | 历史版本完整快照字段 | 承接 TC-051，Eleanor Whitfield 已有 2 个版本 | 观察 Role History 表格表头与任一版本行 | 每个版本完整展示 7 项快照：Name、Email(s)、Role、Organization、Expertise tags、Validity period、Updated by（含更新日期），无缺项 |
| TC-054 | 历史快照记录编辑前后差异 | 承接 TC-048，Eleanor Whitfield 由 LP / Northbridge Capital 编辑为 Strategic Partner / Northbridge Capital LLP | 进入 Role History 查看两个版本 | 早期版本快照为 LP / Northbridge Capital / 含 LPAC 标签；最新版本为 Strategic Partner / Northbridge Capital LLP / 含 Secondaries 标签；两版本互不覆盖，可完整追溯各时期状态 |
| TC-055 | Role 蓝标签与 Expertise tags 灰标签 | 承接 TC-051，已在 Role History 页面 | 观察 Role 列与 Expertise tags 列的样式 | Role 以**蓝色标签**展示；每个 Expertise tag 以**灰色小标签**展示，尺寸小于 Role 标签，两者颜色明确区分 |
| TC-056 | 视觉一致性：列表页与历史页标签样式一致 | 已分别打开 Cheat Sheet 列表页与 Role History 页面 | 对比同一人的 Role 标签与 Expertise tags 样式 | 蓝色 Role 标签与灰色 Expertise 小标签的配色、圆角、字号在两个页面保持一致，无视觉差异 |
| TC-057 | 历史记录按生效日期排序 | Daniel Okafor 存在三个版本，生效日期分别为 2026-01-01、2026-03-01、2026-05-01 | 进入 Role History 页面观察行顺序 | 三条记录按生效日期有序排列（升序或降序保持统一规则），顺序稳定不随机 |
| TC-058 | 多值字段在历史页的展示 | Eleanor Whitfield 某版本含 3 个 Email、3 个 Expertise tags | 查看该版本行的 Email(s) 与 Expertise tags 列 | 多值均换行完整展示；超出列宽时以省略号截断且可查看全部，展示规则与列表页一致 |
| TC-059 | 仅一个版本与 Updated by 内容 | 新增外部人员 "Alice Chen" 后未做任何编辑，由当前账号于 2026-09-28 创建 | 点击该行 History 链接 | 历史页面展示 1 条初始版本记录，快照字段完整，页面不报错、不显示空态 |
| | | | 查看该版本的 Updated by 列 | 展示操作人标识与更新日期 2026-09-28，二者均可见 |

---