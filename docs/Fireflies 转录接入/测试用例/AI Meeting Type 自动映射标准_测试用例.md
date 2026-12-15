# 测试用例：AI Meeting Type 自动映射标准（参会人识别与会议分类）

- **需求来源**：https://github.com/WenchaoChen1/LG/blob/master/docs/Fireflies%20%E8%BD%AC%E5%BD%95%E6%8E%A5%E5%85%A5/%E8%B0%83%E7%A0%94/AI%20Meeting%20Type%20%E8%87%AA%E5%8A%A8%E6%98%A0%E5%B0%84%E6%A0%87%E5%87%86-%E9%9C%80%E6%B1%82%E6%96%87%E6%A1%A3.md（origin/master，最后更新 2026-10-19）
- **关联文档**：Fireflies Summary Records-需求文档（结果展示与人工改判）、Cheat Sheet-需求文档（外部人员登记表）
- **生成时间**：2026-10-29

> 观察点说明：本需求为后台识别 / 分类逻辑，测试结果统一在 **Fireflies Summary Records** 列表及详情页观察（AI Meeting Type、Companies、Status、Participants 角色标签、公司关联来源说明、专家推测提示）。
>
> 2026-10-29 修订：测试数据已与 Summary Records、会议内容提取规则两份测试用例统一，配套会议样本见 `Fireflies会议记录样本-测试用例配套版/`（TC → 样本对照见其 README）。

### 测试数据约定

| 类别 | 数据 |
|---|---|
| GS 域名 | @whalesongproduct.com、@goldensection.com、@gst.com |
| LG 管理端用户 | Tom Lee tom@lgcapital.com、Amy Zhou amy@lgcapital.com（管理端用户域名 lgcapital.com） |
| LG 客户端公司（Team 域名 / 状态） | Acme Inc（acme.com / Active）、Beta Labs（beta.io / Thriving）、Gamma AI（gamma.ai / Needs Intervention）、Delta Health（delta.health / Needs Guidance）、Omega Co（omega.co / Churned） |
| LG 客户端用户 | Mark Chen mark@acme.com（Acme Inc，未登记为专家）、Ethan Park ceo@gamma.ai（Gamma AI） |
| Cheat Sheet 登记 | Lisa Wong lisa@northcap.com（LP）、Sara Lin sara@stratx.com（Strategic Partner）、Paul Kim paul@exitco.com（Exit Partner，无专长标签）、Grace Ho grace.ho@gmail.com（GS staff）、Ben Wu ben.wu@outlook.com（Founder，未使用 LG 平台）、Ivy Chen ivy@consultco.com（Other，Area of expertise = "Valuation multiples"，无专长标签）、Ethan Park ceo@gamma.ai（Founder，已登记专家，专长标签 Software usage）、Olivia Grant olivia@brambleend.org（LP） |
| Cheat Sheet 有效期数据 | Rita Fox rita@other.org：v1 LP 2026-01-01 – 2026-06-30；v2 Strategic Partner 2026-07-01 – present。Nina Park nina@parkcap.com：vA LP 2026-03-01 – present（创建于 2026-03-01）；vB Exit Partner 2026-04-01 – present（创建于 2026-04-01） |
| HubSpot 联系人 | Kevin Ng kevin@hubfund.com（LP，未在 Cheat Sheet 登记）、Olivia Grant olivia@brambleend.org（Strategic Partner，故意与 Cheat Sheet 角色不同） |
| 未知人员 | John Smith john.smith@unknownvc.com（所有来源均未登记） |
| 专家标签种子集合 | Multiples、Buyer behavior、Exit trends、Software usage、Commercial buying behavior |

---

## 需求清单

### 模块 A：参会人识别 — GS 人员与 LG 平台用户

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R1 | 业务规则 | 识别链顺序：GS domain → LG user/company Team domain → Cheat Sheet → HubSpot → calendar name match → LLM inference → Pending Assignment，命中即止 |
| R2 | 业务规则 | 明确禁止使用会议标题作为识别依据 |
| R3 | 业务规则 | GS 人员判定：管理端用户 → Cheat Sheet role 为 GS staff → 回退 GS 域名（@whalesongproduct.com、@goldensection.com、@gst.com） |
| R4 | 业务规则 | Email 域名匹配管理端用户 → 识别为 GS 人员 |
| R5 | 业务规则 | Email 域名与客户端公司 Team 域名一致 → 识别为该公司 Founder，并关联该公司 |
| R6 | 边界条件 | 客户端公司仅查 Active、Thriving、Needs Intervention、Needs Guidance 四种状态，其他状态公司不参与匹配 |
| R7 | 业务规则 | Cheat Sheet 中 GS staff / Founder 标签人员（未使用 LG 平台）应分别正确归类为 GS 人员 / Founder |

### 模块 B：参会人识别 — LG 平台外人员

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R8 | 业务规则 | 平台外人员优先匹配 Cheat Sheet，以会议发生日该人员的有效信息为准；同一日身份有重复时取最新一条 |
| R9 | 业务规则 | Cheat Sheet 未命中时匹配 HubSpot 联系人 |
| R10 | 业务规则 | 各登记源先用 Email 匹配，未命中再用姓名匹配 |
| R11 | 业务规则 | 以上均未命中时使用 calendar name match，再由 LLM 从转录内容推断 |
| R12 | 业务规则 | 仍无法解析 → 进入 Pending Assignment 队列（参会人显示 Unidentified，会议 Pending） |
| R13 | 数据需求 | 识别结果（公司、外部人员、角色）传递给下游分类步骤 |
| R14 | 功能需求 | 管理端可追溯会议关联公司的原因（如“通过邮箱域名 acme.com 匹配至 Acme Inc”） |

### 模块 C：专家识别与推测

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R15 | 业务规则 | Founder 被识别为创始人后仍需与注册信息核对，若为专家则显示专家标志；一次会议可同时产生分类结果与专家证词 |
| R16 | 业务规则 | 专家推测触发：未标记为专家的外部参与者在证词类别中提出实质性主张，且可归入专家标签领域时显示专家推断 |
| R17 | 业务规则 | 同一人可被推断为多个专家标签 |
| R18 | 功能需求 | 管理员逐条确认 / 拒绝每个推断标签；拒绝时记录 email + 标签，之后不再就同一标签询问同一人，其他标签仍可推断 |
| R19 | 业务规则 | GS 员工永远不会被标记为专家 |
| R20 | 业务规则 | 五个种子类别固定；仅管理员可新增类别，新增类别自动纳入专家推断范围 |
| R21 | 业务规则 | “专业领域”自由文本字段仅作描述，不用于路由 / 推断 |

### 模块 D：会议分类

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R22 | 业务规则 | 每场会议以起止时间为边界作为单一整体分类；MVP 不做子会议切分（参会人中途变化也不拆分） |
| R23 | 业务规则 | GS → Founder：≥1 位 GS 人员 + ≥1 位 Founder；Board Call 无法区分，默认归此类 |
| R24 | 业务规则 | GS Internal：≥2 位 GS 人员且无外部人员 |
| R25 | 业务规则 | GS → LP：参与人邮箱命中注册表 LP 角色，未命中用姓名回退匹配 |
| R26 | 业务规则 | GS → Partner：参与人命中注册表 Strategic Partner 或 Exit Partner（合并为一类），未命中用姓名回退匹配 |
| R27 | 业务规则 | 规则与 LLM inference 均无法判定时不猜测，进入 Pending Assignment 队列 |
| R28 | 业务规则 | 分类保留发言人级归属（who-said-what）供下游证词抽取 |
| R29 | 功能需求 | 混合成分会议由管理员手动改判类型兜底 |

### 模块 E：流程完整性

| # | 需求类型 | 需求描述 |
|---|---------|---------|
| R30 | 功能需求 | 端到端：拉取原始会议 → 参会人识别 → 公司关联 → 会议分类 → 专家推测 → 结果展示在 Summary Records → 管理员处理 Pending |

---

## 测试用例

### 一、GS 人员识别

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-001 | 管理端用户识别为 GS | 会议参会人：tom@lgcapital.com、amy@lgcapital.com | 定时拉取并分析完成后，在 Summary Records 打开该会议详情 | Tom Lee、Amy Zhou 均识别为 GS 人员（LG 内部角色标签） |
| TC-002 | 管理端域名下新账号识别为 GS | 参会人 new.hire@lgcapital.com 未注册 LG 账号，与管理端用户域名一致 | 打开会议详情查看该参会人 | 通过域名匹配识别为 GS 人员 |
| TC-003 | Cheat Sheet GS staff 识别为 GS | 参会人 grace.ho@gmail.com（Cheat Sheet role=GS staff）+ tom@lgcapital.com | 打开会议详情 | Grace Ho 识别为 GS 人员；会议类型 GS Internal |
| TC-004 | 三个 GS 域名回退识别 | 参会人 a@whalesongproduct.com、b@goldensection.com、c@gst.com，均非管理端用户、未登记 Cheat Sheet | 打开会议详情 | 三人均通过域名回退识别为 GS 人员；会议类型 GS Internal |
| TC-005 | GS 域名大小写不敏感 | 参会人 Tom@GST.COM、tom@lgcapital.com | 打开会议详情 | Tom@GST.COM 识别为 GS 人员 |
| TC-006 | 相似域名不误判 | 参会人 x@gst.co、y@goldensection.com.cn、z@mygst.com + tom@lgcapital.com | 打开会议详情 | x、y、z 均不识别为 GS 人员，继续走后续识别链 |
| TC-007 | 会议标题不作为识别依据 | 会议标题 "GS Internal Weekly with Acme Founder"；参会人仅 john.smith@unknownvc.com、Ivy Chen（Other） | 打开会议详情 | 不因标题判定 GS Internal 或 GS → Founder，也不关联 Acme Inc；按参会人身份分类（进入 Pending） |
| TC-008 | 修改标题不影响结果 | 同一组参会人 tom@lgcapital.com + mark@acme.com 的两场会议，标题分别为 "LP Update" 与 "Acme Board" | 分别打开两场会议详情 | 两场均为 GS → Founder，关联 Acme Inc，结果一致 |

### 二、LG 客户端公司匹配（Founder 识别）

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-009 | 域名匹配公司 Team 识别 Founder | 参会人 tom@lgcapital.com、mark@acme.com | 打开会议详情 | Mark Chen 识别为 Founder；Company 关联 Acme Inc；类型 GS → Founder |
| TC-010 | 公司内未注册账号的同域名人员 | 参会人 tom@lgcapital.com、cto@acme.com（无 LG 账号） | 打开会议详情 | cto@acme.com 通过 Team 域名识别为 Acme Inc Founder |
| TC-011 | 四种有效状态均参与匹配 | 分别创建 4 场会议，各含 tom@lgcapital.com + 以下之一：ceo@acme.com（Active）、ceo@beta.io（Thriving）、ceo@gamma.ai（Needs Intervention）、ceo@delta.health（Needs Guidance） | 分别打开 4 场会议详情 | 均识别为对应公司 Founder，类型 GS → Founder，Company 分别为 Acme Inc、Beta Labs、Gamma AI、Delta Health |
| TC-012 | 非有效状态公司不参与匹配 | 参会人 tom@lgcapital.com、ceo@omega.co（Omega Co 状态 Churned），其他来源均未登记 | 打开会议详情 | ceo@omega.co 不识别为 Founder，不关联 Omega Co；继续走后续识别链，最终为 Unidentified；会议 Pending |
| TC-013 | 公司状态变更后匹配实时生效 | Omega Co 状态由 Churned 改为 Active | 新拉取一场含 tom@lgcapital.com、ceo@omega.co 的会议并完成分析 | ceo@omega.co 识别为 Omega Co Founder，类型 GS → Founder |
| | | | 将 Acme Inc 状态改为 Churned 后新拉取含 mark@acme.com 的会议 | mark@acme.com 不再通过 Team 域名匹配为 Acme Inc Founder |
| TC-014 | 多公司参会关联 | 参会人 tom@lgcapital.com、mark@acme.com、ceo@beta.io | 打开会议详情 | Company 同时关联 Acme Inc、Beta Labs；类型 GS → Founder |
| TC-015 | Cheat Sheet Founder（未用 LG 平台）归类 | 参会人 tom@lgcapital.com、ben.wu@outlook.com（Cheat Sheet role=Founder） | 打开会议详情 | Ben Wu 识别为 Founder；类型 GS → Founder |
| TC-016 | 公司关联原因可追溯 | 会议参会人 tom@lgcapital.com、mark@acme.com | 打开会议详情查看 Company 下方关联来源 | 显示 “通过邮箱域名 acme.com 匹配至 Acme Inc” |
| | | | 打开一场 Pending 会议（ceo@omega.co 未匹配） | 无公司关联来源说明，便于管理员判断 |

### 三、LG 平台外人员识别链

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-017 | Cheat Sheet Email 命中 | 参会人 tom@lgcapital.com、lisa@northcap.com | 打开会议详情 | Lisa Wong 识别为 LP（来源 Cheat Sheet） |
| TC-018 | Cheat Sheet Email 未命中、姓名回退命中 | 参会人 tom@lgcapital.com、显示名 "Lisa Wong" 邮箱 lwong@newmail.com | 打开会议详情 | 通过姓名匹配 Cheat Sheet 识别为 LP |
| TC-019 | Cheat Sheet 优先于 HubSpot | olivia@brambleend.org 同时在 Cheat Sheet（LP）与 HubSpot（Strategic Partner）中登记 | 打开含 tom@lgcapital.com、olivia@brambleend.org 的会议详情 | 按 Cheat Sheet 识别为 LP，类型 GS → LP（命中即止，不使用 HubSpot） |
| TC-020 | HubSpot 匹配 | kevin@hubfund.com 仅在 HubSpot 登记 | 打开含 tom@lgcapital.com、kevin@hubfund.com 的会议详情 | Kevin Ng 通过 HubSpot 联系人识别 |
| TC-021 | HubSpot 姓名回退 | HubSpot 有 Kevin Ng（kevin@hubfund.com）；参会人显示名 "Kevin Ng"，邮箱 kng@gmail.com | 打开会议详情 | 通过姓名匹配 HubSpot 识别为 Kevin Ng |
| TC-022 | Calendar name match | 参会人邮箱 unknown123@gmail.com 在所有登记源无记录，日历邀请显示名 "Paul Kim" | 打开会议详情 | 通过 calendar name match 识别为 Exit Partner Paul Kim |
| TC-023 | LLM 推断 | 参会人 jane.doe@fundx.com 无任何登记；转录中自我介绍 "I'm Jane from Fund X, one of your LPs" | 打开会议详情 | 通过 LLM inference 推断为 LP |
| TC-024 | 全部未命中进入 Pending Assignment | 参会人 tom@lgcapital.com、mark@acme.com、john.smith@unknownvc.com；John 无登记，转录中无身份线索 | 打开会议详情 | John Smith 显示为 Unidentified（红点），进入 Pending Assignment；会议 Status=Pending；类型仍判定为 GS → Founder |
| TC-025 | 按会议发生日的有效信息匹配 | Cheat Sheet 中 Rita Fox：2026-01-01 – 2026-06-30 为 LP，2026-07-01 – present 为 Strategic Partner | 拉取 2026-05-10 的会议（tom@lgcapital.com + rita@other.org） | Rita 识别为 LP，类型 GS → LP |
| | | | 拉取 2026-08-10 的会议（同参会人） | Rita 识别为 Strategic Partner，类型 GS → Partner |
| TC-026 | 有效期边界当天 | 同上一用例 Rita Fox 记录 | 拉取 2026-06-30 的会议 | 识别为 LP（结束日当天仍有效） |
| | | | 拉取 2026-07-01 的会议 | 识别为 Strategic Partner |
| TC-027 | 同日身份重复取最新一条 | Nina Park 两条记录有效期重叠：记录 vA（LP，创建于 2026-03-01）与记录 vB（Exit Partner，创建于 2026-04-01）均覆盖 2026-05-10 | 拉取 2026-05-10 含 tom@lgcapital.com、nina@parkcap.com 的会议 | 取最新记录 vB，识别为 Exit Partner，类型 GS → Partner |
| TC-028 | 会议日不在任何有效期内 | Nina Park 的记录最早从 2026-03-01 起生效 | 拉取 2026-02-10 含 tom@lgcapital.com、nina@parkcap.com 的会议 | Cheat Sheet 不命中，继续走 HubSpot 及后续识别链；均未命中时 Nina 为 Unidentified，会议 Unknown / Pending |
| TC-029 | 识别结果传递给下游 | 会议参会人 tom@lgcapital.com、lisa@northcap.com | 打开会议详情查看 Participants、Company、AI Meeting Type | 角色标签、公司、类型三处结果一致，且 Content Routing Matrix 按该类型生成 |

### 四、专家识别与推测

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-030 | Founder 同时为已登记专家 | ceo@gamma.ai（Ethan Park）为 Gamma AI Founder，且 Cheat Sheet 中登记为专家（Software usage） | 打开含 tom@lgcapital.com、ceo@gamma.ai 的会议详情 | 类型 GS → Founder，Company 为 Gamma AI（LG 平台匹配命中即止）；Ethan Park 另经注册信息核对，同时显示专家标志（Software usage） |
| | | | 查看 Content Routing Matrix | 同时存在 Founder 相关路由行和 Expert testimony 行（一次会议多个衍生结果） |
| TC-031 | 外部参与者专家推测触发 | sara@stratx.com 未标记专家；转录中发言 "Buyers now require SOC2 before any software purchase" | 打开会议详情 | Sara Lin 显示专家推断，标签 Commercial buying behavior |
| TC-032 | 非实质性主张不触发 | ivy@consultco.com 仅寒暄发言 "Thanks, sounds good" | 打开会议详情 | Ivy Chen 无专家推断 |
| TC-033 | 主张无法归入专家领域不触发 | ivy@consultco.com 实质性发言内容为团队招聘经验，不属于五个类别 | 打开会议详情 | 无专家推断 |
| TC-034 | 同一人多个推断标签 | paul@exitco.com 发言同时涉及估值倍数与退出趋势 | 打开会议详情，点击 Paul Kim | 推断标签同时显示 Multiples、Exit trends 两条，可分别处理 |
| TC-035 | 逐条确认与拒绝 | 承上一用例，Paul Kim 有 Multiples、Exit trends 两个推断标签 | 确认 Multiples | Multiples 写入 Cheat Sheet，Paul Kim 显示专家标志 |
| | | | 拒绝 Exit trends | Exit trends 不写入，系统记录 paul@exitco.com + Exit trends 拒绝 |
| TC-036 | 拒绝后同标签不再询问、其他标签仍推断 | 已拒绝 paul@exitco.com + Exit trends | 拉取新会议，Paul 再次讨论退出趋势与买家行为 | 不再推断 Exit trends；仍推断 Buyer behavior |
| TC-037 | 拒绝记录按 email 维度 | 已拒绝 paul@exitco.com + Exit trends | 拉取新会议，Paul 使用 paul.kim@gmail.com 讨论退出趋势 | 仍推断 Exit trends（email 不同） |
| TC-038 | GS 员工永不标记为专家 | tom@lgcapital.com、grace.ho@gmail.com（GS staff）、a@gst.com 均在会议中对估值倍数作实质性主张 | 打开会议详情 | 三人均无专家推断 |
| TC-039 | 种子类别固定 | 管理员进入专家标签维护 | 查看已有类别 | 包含 Multiples、Buyer behavior、Exit trends、Software usage、Commercial buying behavior 五项，均不可删除 |
| TC-040 | 管理员新增类别纳入推断 | 管理员新增类别 "Pricing strategy" | 拉取新会议，ivy@consultco.com 实质性讨论 SaaS 定价策略 | Ivy Chen 推断标签为 Pricing strategy |
| TC-041 | 非管理员不可新增类别 | 以公司端 Founder 账号 mark@acme.com 登录 | 尝试进入专家类别新增入口 | 无新增入口或提示无权限 |
| TC-042 | 专业领域字段不用于推断 | Ivy Chen 的 Area of expertise 填写 "Valuation multiples"，Expertise tags 为空 | 拉取 Ivy 仅讨论招聘话题的会议 | 不因 Area of expertise 推断 Multiples，无专家推断 |

### 五、会议分类

| 编号 | 测试用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---|---|---|---|---|
| TC-043 | GS → Founder 最小条件 | 参会人：tom@lgcapital.com（1 GS）、mark@acme.com（1 Founder） | 打开会议详情 | 类型 GS → Founder（蓝色），Status Passed |
| TC-044 | Board Call 默认归 GS → Founder | 会议标题 "Acme Board Meeting"；参会人 tom@lgcapital.com、amy@lgcapital.com、mark@acme.com、cto@acme.com | 打开会议详情 | 类型 GS → Founder，无独立 Board Call 类型 |
| TC-045 | 仅 Founder 无 GS 不满足 GS → Founder | 参会人 mark@acme.com、cto@acme.com | 打开会议详情 | 不判定为 GS → Founder；类型 Unknown，进入 Pending |
| TC-046 | GS Internal 最小条件 | 参会人 tom@lgcapital.com、grace.ho@gmail.com（GS staff） | 打开会议详情 | 类型 GS Internal |
| TC-047 | 仅 1 位 GS 不满足 GS Internal | 参会人仅 tom@lgcapital.com | 打开会议详情 | 不判定为 GS Internal；进入 Pending（按假设 4） |
| TC-048 | GS Internal 混入外部人员 | 参会人 tom@lgcapital.com、amy@lgcapital.com、ivy@consultco.com（Other） | 打开会议详情 | 不判定为 GS Internal（有外部人员） |
| TC-049 | GS → LP 邮箱命中 | 参会人 tom@lgcapital.com、lisa@northcap.com | 打开会议详情 | 类型 GS → LP |
| TC-050 | GS → LP 姓名回退命中 | 参会人 tom@lgcapital.com、"Lisa Wong" lwong@newmail.com | 打开会议详情 | 类型 GS → LP |
| TC-051 | GS → Partner：Strategic Partner | 参会人 tom@lgcapital.com、sara@stratx.com | 打开会议详情 | 类型 GS → Partner |
| TC-052 | GS → Partner：Exit Partner | 参会人 tom@lgcapital.com、paul@exitco.com | 打开会议详情 | 类型 GS → Partner（与 Strategic 不区分） |
| TC-053 | GS → Partner：Strategic 与 Exit 同场 | 参会人 tom@lgcapital.com、sara@stratx.com、paul@exitco.com | 打开会议详情 | 类型 GS → Partner |
| TC-054 | GS → Partner 姓名回退 | 参会人 tom@lgcapital.com、"Sara Lin" slin@gmail.com | 打开会议详情 | 类型 GS → Partner |
| TC-055 | 多类型同时满足的优先级 | 参会人 tom@lgcapital.com、mark@acme.com、lisa@northcap.com | 打开会议详情 | 类型 GS → Founder（按假设 2 优先级） |
| | | 参会人 tom@lgcapital.com、lisa@northcap.com、sara@stratx.com | 打开会议详情 | 类型 GS → LP（按假设 2 优先级） |
| TC-056 | 无法判定时不猜测 | 参会人 tom@lgcapital.com、ivy@consultco.com（Other），转录无可推断线索 | 打开会议详情 | 类型 Unknown（灰色），Status Pending，进入 Pending Assignment，不出现猜测的类型 |
| TC-057 | 全部参会人未识别 | 参会人 john.smith@unknownvc.com、x9@proton.me | 打开会议详情 | 两人均 Unidentified，类型 Unknown，Status Pending |
| TC-058 | 单一整体分类，不切分子会议 | 60 分钟会议：前 30 分钟 tom@lgcapital.com + mark@acme.com，后 30 分钟 Mark 离场，仅 tom@lgcapital.com + amy@lgcapital.com | 打开会议详情 | 整场只有一个类型 GS → Founder，一条记录，未拆分为两场 |
| TC-059 | 混合会议管理员手动改判兜底 | 承上一用例 | 将 AI Meeting Type 改为 GS Internal，点击 Start Extraction 并 Confirm & Apply Routing | 类型更新为 GS Internal，路由按 GS Internal 规则重算 |
| TC-060 | 保留发言人级归属 | GS → LP 会议中 Lisa Wong 发言 "Exit multiples for vertical SaaS are compressing to 5–6x"，Tom Lee 发言 "Noted" | 完成提取后查看 Expert testimony 行管理端措辞 | 证词归属 Lisa Wong（LP / NorthCap），附时间戳；Tom Lee 的发言不归入证词 |

---


