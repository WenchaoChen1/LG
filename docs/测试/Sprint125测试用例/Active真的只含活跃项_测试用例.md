# 测试用例：Portfolio 页面 Company Status 过滤器默认隐藏 Shut down / Exited

- **需求来源**：用户提供（粘贴文本 + Company Status 过滤器 UI 图）
- **生成时间**：2026-12-15（同日按 UI 图修订）

---

## 需求背景摘要

- 现状：Portfolio 页面的 "Active" 口径包含关闭（Closed）与已退出（Exited）公司，卡片视图与列表视图都把非活跃公司混在活跃公司中展示。
- 需求：Closed 与 Exited 默认隐藏，需在过滤器中勾选才显示；卡片视图与列表视图结果一致；进入、刷新页面时恢复默认，不记忆上次勾选。
- **UI 口径（以 UI 图为准）**：
  - 过滤器为 **Company Status** 下拉框，按钮上的数字徽标显示已选状态数量，底部有 **Clear filter** 链接。
  - 共 7 个状态：Thriving、Needs Intervention、Shut down、Needs Guidance、Exited、Off journey、Achieving。
  - 需求中的 Closed 对应 UI 上的 **Shut down**。
  - 默认：**Shut down、Exited 不勾选**，其余 5 个状态（即"活跃"口径）默认勾选。

> **测试数据**：Portfolio GS Fund I 下共 8 家公司
>
> | 公司 | Company Status |
> |---|---|
> | Acme Robotics | Thriving |
> | Beta Health | Needs Intervention |
> | Gamma Logistics | Needs Guidance |
> | Kappa Cloud | Off journey |
> | Lambda Bio | Achieving |
> | Delta Foods | Shut down |
> | Epsilon AI | Exited |
> | Zeta Labs | Exited |

---

## 需求清单

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R1 | 业务规则 | 活跃口径 = Thriving、Needs Intervention、Needs Guidance、Off journey、Achieving，不包含 Shut down 与 Exited |
| R2 | UI 需求 | Company Status 过滤器默认勾选 5 个活跃状态，Shut down、Exited 不勾选，徽标显示 5 |
| R3 | 功能需求 | 默认进入 Portfolio 页面时 Shut down 与 Exited 公司不展示 |
| R4 | 功能需求 | 过滤器保留全部 7 个状态，勾选后显示对应公司，取消勾选后立即隐藏；徽标数字同步变化 |
| R5 | 业务规则 | 卡片视图与列表视图规则相同，默认结果集与筛选结果集一致；视图间切换时勾选与结果一致 |
| R6 | 功能需求 | 初始进入、刷新页面时恢复默认勾选，不记忆上次勾选；Clear filter 恢复默认 |
| R7 | 业务规则 | 搜索、排序、分页不绕过默认隐藏规则 |
| R8 | 数据需求 | 公司计数等统计与当前筛选结果一致，默认不计入 Shut down、Exited |

---

## 测试用例

### 一、默认展示

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-001 | 过滤器默认勾选状态 | 已登录 Portfolio Manager；测试数据如上 | 导航到 GS Fund I 的 Portfolio 页面 | Company Status 按钮徽标显示 5 |
| | | | 点击 Company Status 展开下拉框 | Thriving、Needs Intervention、Needs Guidance、Off journey、Achieving 已勾选；Shut down、Exited 未勾选 |
| TC-002 | 卡片视图默认结果 | 同 TC-001 | 选择卡片视图 | 显示 Acme Robotics、Beta Health、Gamma Logistics、Kappa Cloud、Lambda Bio 5 张卡片，不含 Delta Foods、Epsilon AI、Zeta Labs |
| | | | 查看公司计数 | 显示 5，不是 8 |
| TC-003 | 列表视图默认结果 | 同 TC-001 | 切换到列表视图 | 显示同样 5 家公司 |
| TC-004 | 全部公司为 Shut down / Exited | Portfolio GS Fund II 下只有 Shut down 公司 Omega Retail 与 Exited 公司 Sigma Health | 导航到 GS Fund II 的 Portfolio 页面 | 卡片视图与列表视图均显示空状态提示，无报错 |

### 二、过滤器勾选与取消

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-005 | 勾选 / 取消 Shut down | 卡片视图，默认勾选 | 在 Company Status 下拉框中勾选 Shut down | 新增显示 Delta Foods，共 6 家；徽标显示 6 |
| | | | 取消勾选 Shut down | Delta Foods 立即隐藏，恢复 5 家；徽标显示 5 |
| TC-006 | 勾选 / 取消 Exited | 卡片视图，默认勾选 | 勾选 Exited | 新增显示 Epsilon AI、Zeta Labs，共 7 家；徽标显示 6 |
| | | | 取消勾选 Exited | 两家立即隐藏，恢复 5 家 |
| TC-007 | 同时勾选 Shut down 与 Exited | 列表视图，默认勾选 | 勾选 Shut down 与 Exited | 显示全部 8 家；徽标显示 7 |
| TC-008 | 取消勾选活跃状态 | 列表视图，默认勾选 | 取消勾选 Thriving | Acme Robotics 隐藏，显示 4 家；徽标显示 4 |
| | | | 再取消勾选 Achieving | Lambda Bio 隐藏，显示 3 家；徽标显示 3 |
| | | | 重新勾选 Thriving | Acme Robotics 恢复显示，共 4 家 |
| TC-009 | 只看非活跃公司 | 列表视图，默认勾选 | 取消勾选 5 个活跃状态，勾选 Shut down 与 Exited | 仅显示 Delta Foods、Epsilon AI、Zeta Labs；徽标显示 2 |
| | | | 取消勾选 Shut down | 仅显示 Epsilon AI、Zeta Labs；徽标显示 1 |
| TC-010 | 全部取消勾选 | 列表视图 | 取消勾选全部 7 个状态 | 按确认口径显示空状态（或显示全部 / 不允许全部取消），页面不报错 |
| TC-011 | Clear filter | 已勾选 Shut down 与 Exited，并取消勾选 Thriving | 点击 Clear filter | 恢复默认：5 个活跃状态勾选、Shut down 与 Exited 未勾选，徽标显示 5，显示 5 家公司（按确认口径） |

### 三、视图一致性

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-012 | 卡片 → 列表切换保持勾选 | 卡片视图，在默认基础上勾选 Shut down（显示 6 家） | 切换到列表视图 | 徽标仍为 6，勾选状态不变，显示相同的 6 家公司 |
| TC-013 | 列表 → 卡片切换保持勾选 | 列表视图，仅勾选 Exited（显示 2 家） | 切换到卡片视图 | 勾选状态不变，显示 Epsilon AI、Zeta Labs 两张卡片 |
| TC-014 | 两视图状态标签样式一致 | 已勾选全部 7 个状态 | 分别在卡片视图与列表视图查看各公司的状态标签 | 两视图中状态文字与颜色一致，且与下拉框中的标签颜色一致（如 Thriving 绿色、Needs Intervention 红色） |

### 四、恢复默认（不记忆勾选）

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-015 | 刷新、重新进入、重新登录恢复默认 | 已勾选全部 7 个状态（显示 8 家） | 刷新浏览器 | 徽标恢复为 5，Shut down、Exited 未勾选，显示 5 家 |
| | | | 再次勾选全部状态，导航到其他页面后返回 Portfolio 页面 | 恢复默认，显示 5 家 |
| | | | 再次勾选全部状态，退出登录后重新登录进入 Portfolio 页面 | 恢复默认，显示 5 家 |

### 五、搜索、排序、分页

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-016 | 搜索不绕过隐藏规则 | 默认勾选 | 在搜索框输入 "Delta" | 无结果（Delta Foods 为 Shut down） |
| | | | 勾选 Shut down | 搜索结果显示 Delta Foods |
| | | | 取消勾选 Shut down | Delta Foods 隐藏 |
| | | | 清空搜索框 | 恢复显示 5 家 |
| TC-017 | 排序不绕过隐藏规则 | 列表视图，默认勾选 | 点击公司名列头升序排序，再切换为降序 | 两次排序结果均只含 5 家活跃公司，顺序正确 |
| TC-018 | 分页不绕过隐藏规则 | GS Fund III 下有 30 家活跃状态公司、5 家 Shut down、5 家 Exited；每页 25 条 | 进入列表视图 | 共 2 页，总数 30，第 2 页 5 家 |
| | | | 翻到第 2 页 | 不出现 Shut down、Exited 公司 |
| | | | 勾选 Shut down | 总数变为 35，第 2 页为 10 家 |

### 六、状态变更与端到端流程

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-019 | 公司状态变更后展示同步 | 默认勾选；Gamma Logistics 为 Needs Guidance | 将 Gamma Logistics 状态修改为 Exited 并保存 | 保存成功 |
| | | | 返回 Portfolio 页面 | Gamma Logistics 不再显示，计数变为 4 |
| | | | 勾选 Exited | Gamma Logistics 显示 |
| | | | 将 Gamma Logistics 状态改回 Needs Guidance 并刷新页面 | 默认勾选下重新显示，计数恢复 5 |
| TC-020 | 完整操作流程 | 已登录 Portfolio Manager；测试数据如上 | 进入 Portfolio 页面（卡片视图） | 徽标 5，显示 5 家活跃公司 |
| | | | 勾选 Shut down，切换到列表视图 | 勾选保持，显示 6 家 |
| | | | 勾选 Exited，在搜索框输入 "Zeta" | 显示 Zeta Labs |
| | | | 清空搜索框，按公司名排序 | 显示 8 家，徽标 7，排序正确 |
| | | | 点击 Clear filter | 恢复默认，显示 5 家 |
| | | | 再勾选 Exited 后刷新浏览器 | 恢复默认：徽标 5，显示 5 家 |

---

