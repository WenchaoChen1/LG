# 测试用例：一个概念一个分数（Portfolio list 与 Company Overview 数据口径统一）

- **需求来源**：用户提供（粘贴文本 + Portfolio list 列配置截图）
- **生成时间**：2026-12-14

---

## 需求背景摘要

- 现状：Portfolio list 每日更新一次（非实时），Company Overview 等详情页使用实时或其他频率数据，导致同一公司的"公司分""财务健康分"等在不同入口数值不一致；各模块独立调度刷新任务，缺乏统一刷新触发与快照约束。
- 目标：
  1. 统一数据时间口径 —— 所有页面展示同一指标时，基于同一时间点的快照数据。
  2. 统一更新机制 —— 相关模块共享同一次数据刷新，避免各自调度。
- 验收标准：Portfolio list 中 Company Score 和 FI metrics 改为实时更新，数据与 Company Overview 页面统一。
- FI metrics 列（来自列配置截图）：ARR、Rev Growth LTM、Rule of 40、Gross Margin LTM、Sales Efficiency、Cash、AR、Delta AR、Long-Term Debt、Burn Rate、Runway (mos)。

> 测试口径说明：需求未给出各指标计算公式，本用例以 **Company Overview 同一公司、同一指标的显示值** 作为比对基准；对资产负债表直取类指标（Cash、AR、Long-Term Debt）使用源数据录入值直接校验。"实时"按"源数据变更后刷新 Portfolio list 即可看到新值，无需等待每日定时任务"理解。

---

## 需求清单

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R1 | 功能需求 | Portfolio list 的 Company Score 改为实时更新：源数据变更后，刷新列表即显示最新分数，不再依赖每日一次的定时更新 |
| R2 | 功能需求 | Portfolio list 的 FI metrics（ARR、Rev Growth LTM、Rule of 40、Gross Margin LTM、Sales Efficiency、Cash、AR、Delta AR、Long-Term Debt、Burn Rate、Runway (mos)）改为实时更新 |
| R3 | 业务规则 | 同一公司在 Portfolio list 与 Company Overview 上的 Company Score 数值必须一致 |
| R4 | 业务规则 | 同一公司在 Portfolio list 与 Company Overview 上的每一项 FI metric 数值必须一致（含数值、单位、精度、正负号、N/A 表示） |
| R5 | 业务规则 | 统一数据时间口径：两个页面展示同一指标时基于同一时间点的快照（同一数据期间 / 同一 As of 时间），不得出现一页新数据、一页旧数据 |
| R6 | 业务规则 | 统一更新机制：Portfolio list 与 Company Overview 共享同一次数据刷新；不再存在 Portfolio list 独立的每日调度任务 |
| R7 | 功能需求 | 各类源数据变更（手动编辑财务数据、QBO 同步、文件上传解析导入、数据删除、Financial Health Score 配置变更）均能触发统一刷新并同时反映到两个页面 |
| R8 | 数据需求 | 多公司场景下，各公司数据相互独立、正确对应，不串号；未变更的公司数值保持不变 |
| R9 | 边界条件 | 无数据 / 部分数据缺失 / 0 值 / 负值 / 超大值 / 新建公司等特殊情况下两页面表现一致 |
| R10 | 功能需求 | Portfolio list 列配置（勾选显示/取消勾选隐藏、拖拽排序）后，显示的指标值仍为实时值且与 Company Overview 一致 |
| R11 | 功能需求 | Portfolio list 按 Company Score / FI metric 排序、筛选时，基于实时最新值 |
| R12 | 边界条件 | 刷新过程中或刷新失败时，两页面仍保持同一快照，不出现部分更新、数值不一致 |
| R13 | 数据需求 | 不同用户/不同角色查看同一公司时，看到的是同一快照的一致数值 |
| R14 | 功能需求 | 端到端流程：源数据变更 → 统一刷新 → Portfolio list 与 Company Overview 同步展示一致的新数值 |

---

## 测试用例

### 一、Company Score 一致性与实时更新

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-001 | 初始状态下 Company Score 两页面一致 | 已登录 Portfolio Admin 账号；Portfolio 中存在公司 Acme Robotics，已有完整财务数据 | 导航到 Portfolio list 页面 | 列表正常加载，显示 Acme Robotics 行 |
| | | | 记录 Acme Robotics 的 Company Score 值 | 显示具体分数（如 72） |
| | | | 点击 Acme Robotics 公司名称进入 Company Overview | 进入该公司 Company Overview 页面 |
| | | | 查看 Company Overview 中的 Company Score | 分数与 Portfolio list 显示值完全一致（如均为 72），精度与格式一致 |
| TC-002 | 修改财务数据后 Company Score 实时更新 | Acme Robotics 当前 Company Score=72，Portfolio list 与 Company Overview 均显示 72 | 导航到 Acme Robotics 的 Financial Statements 页面 | 页面正常显示财务数据 |
| | | | 修改 2026-11 月 Cash 由 500,000 为 150,000 并点击保存 | 保存成功提示 |
| | | | 导航到 Company Overview 页面 | Company Score 已按新数据重新计算，显示新值（记为 S1，且 S1≠72） |
| | | | 导航到 Portfolio list 页面并刷新浏览器 | Acme Robotics 的 Company Score 立即显示 S1，无需等待次日定时任务 |
| TC-003 | 当日多次修改，Company Score 每次均实时更新 | Acme Robotics 当前 Company Score=S1 | 在 Financial Statements 中将 2026-11 月 Cash 由 150,000 修改为 800,000 并保存 | 保存成功 |
| | | | 刷新 Portfolio list | Company Score 更新为新值 S2，与 Company Overview 一致 |
| | | | 再将 2026-11 月 Cash 改回 500,000 并保存 | 保存成功 |
| | | | 刷新 Portfolio list，再进入 Company Overview | 两页面 Company Score 均恢复为 72 |
| TC-004 | 先看列表再看详情 / 先看详情再看列表的双向一致 | Acme Robotics 数据刚完成修改 | 先打开 Company Overview 记录 Company Score | 显示最新分数 |
| | | | 返回 Portfolio list（点击浏览器返回 / 左侧导航） | 列表中该公司 Company Score 与刚才值一致，无旧值缓存 |
| | | | 在 Portfolio list 点击另一家公司后再返回 Acme Robotics 的 Company Overview | Company Score 仍保持一致 |
| TC-005 | Company Score 显示格式一致 | Acme Robotics Company Score 为带小数的结果（如 68.5） | 在 Portfolio list 查看 Company Score | 显示格式（取整/保留小数位/颜色等级）记为 F1 |
| | | | 在 Company Overview 查看 Company Score | 显示格式与 F1 完全相同，不出现一边 68、一边 69 或 68.5 的舍入差异 |
| | | | 对比两页面 Company Score 的颜色/等级标识 | 颜色、等级标签（如 Good/Fair/Poor）一致 |

### 二、FI metrics 一致性

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-006 | 全部 11 项 FI metrics 两页面逐项一致 | Portfolio list 列配置中 11 项 FI metrics 全部勾选；Acme Robotics 有完整财务数据 | 导航到 Portfolio list，记录 Acme Robotics 的 ARR | 显示具体金额 |
| | | | 记录 Rev Growth LTM | 显示百分比 |
| | | | 记录 Rule of 40 | 显示数值 |
| | | | 记录 Gross Margin LTM | 显示百分比 |
| | | | 记录 Sales Efficiency | 显示数值 |
| | | | 记录 Cash、AR、Delta AR、Long-Term Debt | 显示金额 |
| | | | 记录 Burn Rate、Runway (mos) | 显示金额与月数 |
| | | | 点击 Acme Robotics 进入 Company Overview，逐项对比上述 11 项指标 | 11 项指标数值全部一致 |
| TC-007 | 资产负债表直取类指标与源数据一致 | Acme Robotics 2026-11 月：Cash=500,000，AR=120,000，Long-Term Debt=300,000 | 在 Portfolio list 查看 Cash、AR、Long-Term Debt | 分别显示 $500,000、$120,000、$300,000（或系统统一的缩写格式如 $500K） |
| | | | 在 Company Overview 查看对应指标 | 数值及格式与 Portfolio list 一致 |
| TC-008 | 修改 Cash 后 Cash 与 Runway 实时更新 | Acme Robotics 2026-11 月 Cash=500,000 | 在 Financial Statements 中将 2026-11 月 Cash 修改为 650,000 并保存 | 保存成功 |
| | | | 刷新 Portfolio list | Cash 立即显示 $650,000；Runway (mos) 同步更新为新值 |
| | | | 进入 Company Overview | Cash=$650,000，Runway (mos) 与 Portfolio list 一致 |
| TC-009 | 修改 AR 后 AR 与 Delta AR 实时更新 | Acme Robotics 2026-10 月 AR=100,000，2026-11 月 AR=120,000 | 在 Financial Statements 中将 2026-11 月 AR 修改为 90,000 并保存 | 保存成功 |
| | | | 刷新 Portfolio list | AR 显示 $90,000；Delta AR 同步更新（若按本月 AR − 上月 AR 口径：90,000−100,000=−10,000） |
| | | | 进入 Company Overview | AR、Delta AR 与 Portfolio list 一致 |
| TC-010 | 修改 Long-Term Debt 后实时更新 | Acme Robotics 2026-11 月 Long-Term Debt=300,000 | 在 Financial Statements 中将 Long-Term Debt 修改为 0 并保存 | 保存成功 |
| | | | 刷新 Portfolio list，再进入 Company Overview | 两页面 Long-Term Debt 均显示 $0（不显示为 N/A 或空） |
| TC-011 | 修改收入后收入类指标联动更新 | Acme Robotics 2026-11 月 Revenue=200,000 | 在 Financial Statements 中将 2026-11 月 Revenue 修改为 250,000 并保存 | 保存成功 |
| | | | 刷新 Portfolio list | ARR、Rev Growth LTM、Rule of 40、Gross Margin LTM、Sales Efficiency 中依赖收入的指标立即变化 |
| | | | 进入 Company Overview，逐项对比上述 5 项指标 | 全部与 Portfolio list 一致 |
| | | | 查看 Company Score | Company Score 同步变化，且两页面一致 |
| TC-012 | 修改费用后 Burn Rate / Runway 联动更新 | Acme Robotics 2026-11 月 Operating Expenses=400,000 | 在 Financial Statements 中将 2026-11 月 Operating Expenses 修改为 300,000 并保存 | 保存成功 |
| | | | 刷新 Portfolio list | Burn Rate 降低、Runway (mos) 增加 |
| | | | 进入 Company Overview | Burn Rate、Runway (mos) 与 Portfolio list 一致 |
| TC-013 | FI metrics 显示格式一致 | Acme Robotics 指标含小数、百分比、负数 | 对比两页面 Rev Growth LTM、Gross Margin LTM 的小数位与 % 符号 | 小数位数、% 符号一致 |
| | | | 对比两页面 ARR、Cash 的货币符号与千分位/K/M 缩写 | 货币符号、缩写规则一致 |
| | | | 对比两页面 Delta AR、Burn Rate 的负数表示（负号或括号） | 负数表示方式一致 |
| | | | 对比两页面 Runway (mos) 的单位与精度 | 单位与小数位一致 |

### 三、数据源变更触发统一刷新

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-014 | QBO 同步后两页面实时更新 | Acme Robotics 已连接 QuickBooks，QBO 中 2026-11 月 Cash 已从 500,000 变更为 700,000 | 在 Company Overview 触发 QuickBooks 手动刷新（Books Are Past Due 弹窗中的刷新入口）或等待自动同步完成 | 同步成功 |
| | | | 刷新 Portfolio list | Cash 显示 $700,000，Company Score 及相关 FI metrics 同步更新 |
| | | | 进入 Company Overview | 数值与 Portfolio list 一致 |
| TC-015 | 文件上传解析导入后两页面实时更新 | Acme Robotics 为手工上传数据公司（未连接 QBO） | 上传包含 2026-11 月财务数据的 Excel 文件，完成映射核对并确认写入 | 数据写入成功 |
| | | | 刷新 Portfolio list | 该公司 Company Score 和 FI metrics 立即反映新导入数据 |
| | | | 进入 Company Overview | 数值与 Portfolio list 一致 |
| TC-016 | 删除某期财务数据后两页面实时更新 | Acme Robotics 最新期为 2026-11 月，前一期为 2026-10 月 | 在 Financial Statements 中删除 2026-11 月数据并确认 | 删除成功 |
| | | | 刷新 Portfolio list | Company Score 与 FI metrics 回退为基于 2026-10 月（或系统规则下的最新有效期）计算的值 |
| | | | 进入 Company Overview | 数值及数据期间与 Portfolio list 一致 |
| TC-017 | Financial Health Score 配置变更后两页面实时更新 | 已登录具有配置权限的账号；Acme Robotics Company Score=72 | 导航到 Financial Health Score Configuration 页面，调整某一类目权重并保存 | 保存成功 |
| | | | 刷新 Portfolio list | 所有受影响公司的 Company Score 立即按新配置重新计算 |
| | | | 进入 Acme Robotics 的 Company Overview | Company Score 与 Portfolio list 一致 |
| | | | 将类目权重恢复为原值并保存，刷新两页面 | Company Score 均恢复为 72 |
| TC-018 | 新增一期财务数据后数据期间同步切换 | Acme Robotics 最新期为 2026-10 月 | 录入 2026-11 月完整财务数据并保存 | 保存成功 |
| | | | 刷新 Portfolio list | 指标切换为基于 2026-11 月计算 |
| | | | 进入 Company Overview | 同样基于 2026-11 月，两页面数值一致 |

### 四、统一数据时间口径（快照）

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-019 | 两页面数据期间 / As of 时间一致 | Acme Robotics 最新数据期为 2026-11 月 | 在 Portfolio list 查看 Acme Robotics 指标对应的数据期间或 As of 标识（列头提示 / 悬停提示） | 显示 2026-11 或对应 As of 时间 |
| | | | 在 Company Overview 查看指标的数据期间或 As of 标识 | 与 Portfolio list 完全相同 |
| TC-020 | 跨期边界：月初新期间数据未到时两页面一致 | 当前为 2026-12-01，Acme Robotics 尚未录入 2026-11 月数据，最新期为 2026-10 月 | 查看 Portfolio list 指标数据期间 | 基于 2026-10 月 |
| | | | 查看 Company Overview 指标数据期间 | 同样基于 2026-10 月，不出现一页 2026-11（空/N/A）一页 2026-10 的情况 |
| TC-021 | 同一指标在不同入口均为同一快照 | Acme Robotics 数据刚更新完成 | 在 Portfolio list 记录 Company Score 与 Burn Rate | 显示值 V1 |
| | | | 在 Company Overview 记录同一指标 | 显示值 V1 |
| | | | 在其他引用 Company Score / 财务健康分的入口（如 Financial Health Score 详情）查看同一指标 | 显示值 V1，口径一致 |
| TC-022 | 跨日无数据变更时数值不跳变 | Acme Robotics 在 2026-12-14 当日无任何数据变更，记录 23:50 时 Company Score=72 | 次日 2026-12-15 00:30 刷新 Portfolio list | Company Score 仍为 72，不因原每日定时任务产生跳变 |
| | | | 进入 Company Overview | 仍为 72，两页面一致 |

### 五、统一更新机制

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-023 | 一次数据变更同时驱动两页面更新 | Acme Robotics 当前 Company Score=72，两页面均已打开在不同浏览器标签页 | 在第三个标签页中修改 2026-11 月 Cash 为 150,000 并保存 | 保存成功 |
| | | | 切换到 Portfolio list 标签页并刷新 | Company Score、Cash、Runway (mos) 已为新值 |
| | | | 切换到 Company Overview 标签页并刷新 | 新值与 Portfolio list 完全一致，不存在一页已更新一页仍待调度的情况 |
| TC-024 | Portfolio list 不再依赖独立每日调度 | 后台可查看定时任务配置 / 日志（测试环境） | 检查调度任务列表中 Portfolio list 原有的每日刷新任务 | 已下线或不再独立计算 Company Score / FI metrics |
| | | | 修改 Acme Robotics 财务数据并保存，查看刷新日志 | 仅触发一次统一刷新，Portfolio list 与 Company Overview 读取同一结果 |
| TC-025 | 短时间内连续多次变更以最后一次为准 | Acme Robotics 2026-11 月 Cash=500,000 | 在 10 秒内依次将 Cash 保存为 600,000、700,000、800,000 | 每次保存成功 |
| | | | 刷新 Portfolio list | Cash 显示 $800,000，Company Score 基于 800,000 计算 |
| | | | 进入 Company Overview | 与 Portfolio list 一致，均为最后一次变更结果 |
| TC-026 | 多家公司同时变更时各自正确更新 | Portfolio 中有 Acme Robotics（Cash=500,000）、Beta Health（Cash=1,000,000）、Gamma Logistics（Cash=200,000） | 将 Acme Robotics Cash 改为 650,000 并保存 | 保存成功 |
| | | | 将 Beta Health Cash 改为 900,000 并保存 | 保存成功 |
| | | | 刷新 Portfolio list | Acme Robotics=$650,000，Beta Health=$900,000，Gamma Logistics 仍为 $200,000，不串号 |
| | | | 分别进入三家公司的 Company Overview | 各公司 Cash 及 Company Score 与 Portfolio list 对应行一致 |

### 六、边界值与特殊数据

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-027 | 新建公司无财务数据 | 新建公司 Delta Foods，未录入任何财务数据 | 刷新 Portfolio list 查看 Delta Foods | Company Score 与 11 项 FI metrics 显示为统一的空态（如 N/A 或 "—"） |
| | | | 进入 Delta Foods 的 Company Overview | 空态表示与 Portfolio list 一致 |
| TC-028 | 新建公司首次录入数据后实时显示 | Delta Foods 无财务数据 | 录入 2026-11 月完整财务数据并保存 | 保存成功 |
| | | | 刷新 Portfolio list | Delta Foods 立即显示 Company Score 和 FI metrics，无需等待次日 |
| | | | 进入 Company Overview | 数值与 Portfolio list 一致 |
| TC-029 | 部分指标缺数据 | Acme Robotics 2026-11 月无 AR、无 Long-Term Debt 数据，其他数据完整 | 查看 Portfolio list 中 AR、Delta AR、Long-Term Debt | 显示统一空态（N/A 或 "—"），其他指标正常 |
| | | | 进入 Company Overview 查看相同指标 | 空态与正常值表现与 Portfolio list 一致 |
| TC-030 | 指标值为 0 | Acme Robotics 2026-11 月 Cash=0，AR=0 | 在两页面查看 Cash、AR | 均显示 $0，不显示为 N/A |
| | | | 查看 Runway (mos) | 两页面一致（按系统规则显示 0 或 N/A，但两页面相同） |
| TC-031 | 负值指标 | Acme Robotics Rev Growth LTM 为负（收入下降），Delta AR 为负 | 在两页面查看 Rev Growth LTM、Delta AR | 均显示负值，负号/括号/颜色表示一致 |
| TC-032 | 超大值指标 | Acme Robotics 2026-11 月 Cash=9,999,999,999 | 在 Portfolio list 查看 Cash | 完整或按缩写规则显示（如 $10.0B），不溢出、不截断 |
| | | | 在 Company Overview 查看 Cash | 与 Portfolio list 显示一致 |
| TC-033 | Burn Rate 为盈利（无烧钱）场景 | Acme Robotics 当月净现金流为正 | 在两页面查看 Burn Rate 与 Runway (mos) | 两页面按同一规则显示（如 Burn Rate=0 / Runway 显示 ∞ 或 N/A），表现一致 |

### 七、列配置交互

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-034 | 取消勾选某列后隐藏，重新勾选后仍为实时值 | Portfolio list 列配置中 11 项 FI metrics 全部勾选 | 打开列配置面板，取消勾选 Cash | Portfolio list 中 Cash 列隐藏 |
| | | | 修改 Acme Robotics 2026-11 月 Cash 为 650,000 并保存 | 保存成功 |
| | | | 打开列配置面板，重新勾选 Cash | Cash 列重新显示，值为 $650,000，与 Company Overview 一致 |
| TC-035 | 多选组合显示 | 列配置中全部勾选 | 取消勾选 ARR、Rule of 40、Burn Rate 三项 | 三列隐藏，其余 8 列正常显示，数值与 Company Overview 一致 |
| | | | 重新勾选 ARR | ARR 列恢复显示，值为实时值 |
| | | | 重新勾选 Rule of 40、Burn Rate | 两列恢复显示，所有列数值与 Company Overview 一致 |
| TC-036 | 拖拽排序后数据对应正确 | 列配置中全部勾选 | 拖拽 Runway (mos) 到第一位 | 列表中 Runway (mos) 列移至首位 |
| | | | 拖拽 Cash 到 ARR 之后 | 列顺序更新 |
| | | | 核对 Acme Robotics 各列数值 | 数值与列头正确对应，与 Company Overview 一致，未因换序错位 |
| TC-037 | 列配置变更后刷新页面保持配置与实时值 | 已隐藏 AR、调整 Runway (mos) 至首位 | 刷新浏览器 | 列配置保持；显示的数值为最新实时值 |

### 八、排序、筛选与多用户

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-038 | 按 Company Score 排序基于实时值 | Acme Robotics Score=72，Beta Health Score=65 | 修改 Beta Health 财务数据使其 Score 升至 80 | 保存成功 |
| | | | 刷新 Portfolio list，点击 Company Score 列头降序排序 | Beta Health（80）排在 Acme Robotics（72）之前 |
| | | | 再次点击列头切换为升序 | Acme Robotics 排在 Beta Health 之前 |
| TC-039 | 按 FI metric 排序基于实时值 | Acme Robotics Cash=500,000，Beta Health Cash=1,000,000 | 将 Acme Robotics Cash 修改为 1,500,000 并保存 | 保存成功 |
| | | | 刷新 Portfolio list，点击 Cash 列头降序排序 | Acme Robotics 排第一，Beta Health 次之 |
| TC-040 | 筛选/搜索结果中显示实时值 | Acme Robotics 数据刚完成修改 | 在 Portfolio list 搜索框输入 "Acme" | 仅显示 Acme Robotics，Company Score 与 FI metrics 为最新值 |
| | | | 清空搜索框 | 恢复完整列表，各公司数值不变且为最新 |
| TC-041 | 不同用户查看同一公司数值一致 | 用户 A（Portfolio Admin）、用户 B（Portfolio Viewer）均有 Acme Robotics 查看权限 | 用户 A 修改 Acme Robotics 2026-11 月 Cash 为 650,000 并保存 | 保存成功 |
| | | | 用户 B 刷新 Portfolio list | 看到 Cash=$650,000 及更新后的 Company Score |
| | | | 用户 B 进入 Company Overview | 数值与用户 A 所见一致 |