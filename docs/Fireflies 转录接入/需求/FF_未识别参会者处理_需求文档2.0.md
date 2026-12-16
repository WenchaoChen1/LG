当前问题
当前系统在遇到未识别参会者时，选择Link to an Existing person时没有LG平台用户选项。无法表达"这是平台已注册的人"这一事实。结果是：凡是 cheat sheet 中未登记的人，都会被视为一个新个体,而忽略了平台注册用户这个群体。
还有一种情况：姓名识别为连写的 "dougalcameron"，系统将其视为另一个人且无法与系统已有信息"Dougal Cameron"关联；一间会议室只有一支开启的麦克风时，Fireflies 的参会人列表来自日历、发言人列表来自音频，两者无法对齐，一个人常以两条记录出现——一位无发言内容的参会者，加一位不在参会名单上却承担大部分发言的说话人。
该需求将参会者解析从单一路径扩展为三条路径，其中 Create 为已有功能，Link 与 Merge 为本次重点。

功能描述

一、Link to an existing person — 关联已有人员
- 弹窗列出系统已知的所有人，分三组展示：
  - Looking Glass 用户 — Founder 侧
  - Looking Glass 用户 — Admin 侧
  - Cheat Sheet 条目（当前已有）
- 支持按姓名、邮箱、组织名称搜索
- 可关联到上述三组中的任何一个
- 关联后，会议邮箱写入该人员 Cheat Sheet 记录的 Email(s) 字段，下次自动解析
- 此处添加的邮箱仅用于会议解析，不作为登录凭证，不创建账号、不授予任何访问权限
- 不允许在此处新建 Looking Glass 用户，只能新建 Cheat Sheet 条目
- Cheat Sheet 中 Role = GS staff / Founder 的条目与对应侧的 Looking Glass 用户是不同实体，两者均可作为关联目标
- 关联本身不触发重新路由，需管理员在会议详情页手动 Start Extraction 并 Apply Routing

二、Merge entries on the same meeting — 同一会议内合并
- 自动合并条件（严格）：忽略大小写、空格、标点后名称完全相同
  - 示例：Dougal Cameron ↔ dougalcameron；Travis L. Johnson ↔ Travis L Johnson
- 自动合并仅限单次会议内，不跨会议
- 不自动合并仅相似的名字（如名 vs 全名、首字母+姓、转写差异等），避免错误合并
- 存在多个候选时不自动合并，交由管理员从候选中选择
- 管理员可手动选中两条或多条进行合并，覆盖 Fireflies 无法命名的 "Speaker 1" "Speaker 2" 场景

三、Cheat Sheet 页面三组展示（新增 · 重点）

- 页面按三组展示：Founder 侧 LG 用户 / Admin 侧 LG 用户 / Cheat Sheet 条目
- 列表支持按该分组进行分组与筛选
- 不允许从该页面新建 Looking Glass 用户

四、审计日志（新增 · 重点）

- 所有 Link 与 Merge 操作写入审计日志，记录：关联/合并了什么 + 操作人
- 自动合并与人工合并在日志中可区分，便于追溯决策来源


五、UX 设计要点

- 合并后的条目在会议详情页仍需显示其合并来源，不能静默折叠为一条

七、待确认（Open）

1. 已关联的邮箱是否支持解除关联
2. 合并操作是否支持撤销
3. 重新路由是否可以撤回已被 Founder 看到的内容，还是仅能替换

八、范围说明

Goldie 自动建议匹配结果并由管理员确认的能力属于另一独立需求（FF: Goldie-Proposed Participant Identification with Administrator Ratification），不在本需求范围内。