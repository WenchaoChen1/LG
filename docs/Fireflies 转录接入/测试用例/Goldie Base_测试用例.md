# 测试用例：Goldie Base

- **需求来源**：`docs/Fireflies 转录接入/需求/Goldie Base需求文档.md`；角色与交互细节补充自 `开发设计/dev-design-doc.md` 4.9、第 3 节接口说明
- **生成时间**：2026-12-15

---

## 需求背景摘要

- Goldie Base 页面展示 Goldie 回答的全部数据源，共 4 个 Tab：Knowledge Base、Memory Settings、Cross Company Content、Expert Testimony。
- Knowledge Base、Memory Settings 由原独立页面改为 Tab，原有业务不变，新增 Fireflies 数据源。
- Cross Company Content、Expert Testimony 为新增 Tab，展示会议中归类为跨公司内容与专家证词的条目，支持搜索、时间过滤与 Play candidate 开关。

> **测试数据**
>
> | 类型 | 内容 | 关联 |
> |---|---|---|
> | Knowledge Base 文件 | Acme Q4 Board Review（来自会议 FF-1001） | 公司 Acme Robotics，Portfolio GS Fund I |
> | Knowledge Base 文件 | GS Internal Strategy（来自会议 FF-1009） | 无公司、无 Portfolio |
> | Knowledge Base 文件 | Pitch_deck.pdf（Chat 上传） | 公司 Acme Robotics |
> | 跨公司内容 | "SaaS 定价从按席位改为按用量后，续约率明显提升" | 会议 FF-1002 Beta Health Weekly Sync，2026-12-12 |
> | 专家证词 | "FDA 510(k) 路径平均需要 6~9 个月" | 会议 FF-1010 Expert Call – FDA Pathway，2026-11-20；说话人 Dr. Lin Zhou；标签 Healthcare Regulation、FDA |

---

## 需求清单

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R1 | 功能需求 | Goldie Base 页面含 4 个 Tab，各角色按权限显示；原 Knowledge Base、Memory Settings 地址跳转到对应 Tab |
| R2 | 功能需求 | Knowledge Base 原有业务不变（搜索、筛选、下载、删除等） |
| R3 | UI 需求 | Knowledge Base 新增 Source 栏：Goldie（来自 Chat）/ Fireflies（来自 Fireflies），Fireflies 可点击跳转到关联会议的 Raw Data 原文页 |
| R4 | 业务规则 | Knowledge Base 文件未关联公司和 Portfolio 时，两栏均显示 "—" |
| R5 | 功能需求 | Memory Settings 原有业务不变，新增 Fireflies Memory、Meeting Summary 标签展示来自 Fireflies 的记忆 |
| R6 | 业务规则 | 会议摘要 1000 字符以内（实际不超过 150 词）；未关联公司时显示 "—" |
| R7 | 功能需求 | Cross Company Content 展示已归类为跨公司的内容，每条附会议名称与元数据 |
| R8 | 功能需求 | Expert Testimony 展示已归类为专家证词的内容，每条附会议名称、元数据、说话人姓名与专家标签 |
| R9 | 业务规则 | 会议名称链接跳转到该会议的 Fireflies Summary Records 页面；无该页面权限的角色（PM）不可点击 |
| R10 | 功能需求 | Play candidate 开关：管理员打开后内容进入 Playbook candidate |
| R11 | 功能需求 | Cross Company Content、Expert Testimony 支持模糊查询会议内容与名称，时间过滤器按所选时间段过滤 |

---

## 测试用例

### 一、页面入口与 Tab 权限

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-001 | 管理端 Tab 显示 | 已登录 PGM | 点击 Ask Goldie 侧栏的 Goldie Base 入口 | 进入 Goldie Base，默认 Knowledge Base Tab，Tab 栏显示 Knowledge Base、Memory Settings、Cross Company Content、Expert Testimony |
| | | | 依次点击 4 个 Tab | 内容切换，地址栏 `?tab=` 同步变化 |
| TC-002 | 公司端 Tab 显示 | Company Admin、Company User 账号各一个 | 使用 Company Admin 登录进入 Goldie Base | 显示 4 个 Tab |
| | | | 使用 Company User 登录进入 Goldie Base | 不显示 Memory Settings，显示其余 3 个 Tab |
| | | | Company User 在地址栏输入 `?tab=memorySettings` | 回落到 Knowledge Base Tab |
| TC-003 | 旧地址跳转 | 已登录 PGM | 在地址栏打开 `/knowledgeBase` | 跳转到 Goldie Base 的 Knowledge Base Tab |
| | | | 在地址栏打开 `/memorySettings` | 跳转到 Goldie Base 的 Memory Settings Tab |
| TC-004 | 当前版本屏蔽新 Tab | 当前版本（开发设计 #Q103 屏蔽中）；已登录 PGM | 查看 Goldie Base 的 Tab 栏 | 不显示 Cross Company Content、Expert Testimony |
| | | | 在地址栏输入 `?tab=crossCompany` | 回落到 Knowledge Base Tab |
| | | | 使用 Company User 登录进入 Goldie Base | 只有 Knowledge Base，不显示 Tab 栏 |

### 二、Knowledge Base 与 Memory Settings

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-005 | Source 栏显示 | 已登录 PGM；测试数据如上 | 打开 Knowledge Base Tab | 列表新增 Source 栏 |
| | | | 查看 Pitch_deck.pdf 行 | Source 显示 Goldie |
| | | | 查看 Acme Q4 Board Review 行 | Source 显示 Fireflies；Company=Acme Robotics，Portfolio=GS Fund I；From Chat、Uploaded By 显示 "—" |
| TC-006 | Fireflies 来源跳转原文页 | 同 TC-005 | 点击 Acme Q4 Board Review 行的 Source "Fireflies" | 跳转到会议 FF-1001 的 Raw Data 原文页，显示标题 "Acme Q4 Board Review" 与完整转录 |
| | | | 使用未参加 FF-1001 的 Acme 公司端普通用户登录查看 Knowledge Base | 列表中不出现 Acme Q4 Board Review |
| TC-007 | 未关联公司与 Portfolio 显示 "—" | 同 TC-005 | 查看 GS Internal Strategy 行 | Company、Portfolio 两栏均显示 "—" |
| TC-008 | 原有业务不变 | 同 TC-005 | 在搜索框输入 "Pitch" | 按文件名匹配，显示 Pitch_deck.pdf |
| | | | 点击 Pitch_deck.pdf 行的下载 | 正常下载 |
| | | | 点击 Acme Q4 Board Review 行的下载 | 正常下载该会议文件 |
| | | | 查看 Fireflies 行的操作列 | 不显示删除按钮；Goldie 行仍显示删除，删除行为与改版前一致 |
| TC-009 | Fireflies Memory 展示 | 已登录 PGM；会议 FF-1001 已生成会议摘要 | 打开 Memory Settings Tab | 列表中出现 FF-1001 的会议摘要，标签为 Fireflies Memory 与 Meeting Summary |
| | | | 在 File Scope 中选择 Fireflies Memory | 只显示会议摘要 |
| | | | 切换为 Company Memory | 不显示会议摘要，只显示上传文件的摘要 |
| | | | 切换回 All Files | 会议摘要与文件摘要都显示 |
| TC-010 | 会议摘要长度与未关联公司 | 会议 FF-1011 时长 120 分钟、转录约 18,000 词；会议 FF-1009 未关联公司 | 点击 FF-1011 会议摘要查看详情 | 摘要不超过 1000 字符、不超过 150 词 |
| | | | 查看 FF-1009 会议摘要行的公司栏 | 显示 "—" |
| TC-011 | Memory Settings 原有业务不变 | 已登录 PGM | 在搜索框输入摘要中的关键词 "board" | 按摘要全文与文件名匹配，结果包含 FF-1001 会议摘要 |
| | | | 使用 Company Admin 登录打开 Memory Settings | 不显示 File Scope 与公司筛选，其余功能与改版前一致 |

### 三、Cross Company Content

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-012 | 跨公司内容列表 | Tab 已开放；已登录 PGM；测试数据如上 | 打开 Cross Company Content Tab | 显示条目 "SaaS 定价从按席位改为按用量后，续约率明显提升" |
| | | | 查看条目附带信息 | 显示会议名称 "Beta Health Weekly Sync" 与会议日期 2026-12-12 等元数据 |
| | | | 确认未归类为跨公司的内容 | 不出现在列表中 |
| TC-013 | 会议名称跳转与 PM 权限 | 同 TC-012 | 点击会议名称 "Beta Health Weekly Sync" | 跳转到该会议的 Fireflies Summary Records 详情页 |
| | | | 使用 PM 登录打开 Cross Company Content | 会议名称为纯文字，不可点击 |
| | | | 使用 Company User 登录打开 Cross Company Content | 只显示正文，不显示会议名称与元数据 |
| TC-014 | 模糊搜索 | 同 TC-012 | 在搜索框输入 "按用量" | 命中该条目（匹配内容） |
| | | | 清空后输入 "beta health" | 命中该条目（匹配会议名称，不区分大小写） |
| | | | 清空后输入 "zzz" | 显示空态 |
| TC-015 | 时间过滤 | 同 TC-012；另有跨公司内容来自 2026-11-05 的会议 FF-1012 | 设置时间范围 2026-12-01 ~ 2026-12-31 | 只显示 FF-1002 的条目 |
| | | | 设置时间范围 2026-12-12 ~ 2026-12-12 | 显示 FF-1002 的条目（起止日期包含当天） |
| | | | 清除时间范围 | 两条都显示 |
| | | | 使用 Company User 登录查看工具栏 | 不显示时间过滤器 |

### 四、Expert Testimony

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-016 | 专家证词列表 | Tab 已开放；已登录 PGM；测试数据如上 | 打开 Expert Testimony Tab | 显示证词 "FDA 510(k) 路径平均需要 6~9 个月" |
| | | | 查看条目附带信息 | 显示会议名称 "Expert Call – FDA Pathway"、日期 2026-11-20、说话人 Dr. Lin Zhou、专家标签 Healthcare Regulation、FDA |
| TC-017 | 会议名称跳转与角色差异 | 同 TC-016 | 点击会议名称 | 跳转到该会议的 Fireflies Summary Records 详情页 |
| | | | 使用 PM 登录查看 | 会议名称不可点击，说话人与标签正常显示 |
| | | | 使用 Company User 登录查看 | 只显示正文与专家标签，不显示会议信息与说话人姓名 |
| TC-018 | 搜索与时间过滤 | 同 TC-016 | 在搜索框输入 "510(k)" | 命中该证词（匹配内容） |
| | | | 清空后输入 "FDA Pathway" | 命中该证词（匹配会议名称） |
| | | | 清空后输入 "Lin Zhou" | 命中该证词（匹配说话人姓名） |
| | | | 清空搜索，设置时间范围 2026-12-01 ~ 2026-12-31 | 该证词不显示 |
| | | | 设置时间范围 2026-11-20 ~ 2026-11-20 | 该证词显示 |

---
