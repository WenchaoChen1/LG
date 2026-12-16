# 未识别参会者的处理扩展

## 当前问题

当前系统在遇到未识别参会者时，只有一条路径——打开 "Assign New External Party" 弹窗并新建一条 Cheat Sheet 记录。无法表达"这是系统已有的人"这一事实，对应已存在的 Looking Glass 用户时更是无任何可操作入口。结果是：凡是以 registry 中未登记的地址出席的人，都会被视为一个新个体，registry 中大量堆积本就已经存在的人员的重复记录。

一个典型案例来自客户自身：他的邮箱位于 GS 域名并可在第一层匹配成功，但 Fireflies 将其姓名识别为连写的 "dougalcameron"，系统将其视为另一个人且无法与原记录关联；即便新建 Cheat Sheet 记录也无济于事，因为他以正常形式填写 "Dougal Cameron"，而匹配是按原样进行的。

另一类高发场景是：一间会议室只有一支开启的麦克风时，Fireflies 的参会人列表来自日历、发言人列表来自音频，两者无法对齐，一个人常以两条记录出现——一位无发言内容的参会者，加一位不在参会名单上却承担大部分发言的说话人。

该需求将参会者解析从单一路径扩展为三条路径，其中 Create 为已有功能，Link 与 Merge 为本次新增重点。

---

## 功能描述

### 一、Link to an existing person — 关联已有人员（新增 · 重点）

- 弹窗列出系统已知的所有人，分三组展示：
  - Looking Glass 用户 — Founder 侧
  - Looking Glass 用户 — Admin 侧
  - Cheat Sheet 条目
- 支持按姓名、邮箱、组织名称搜索
- 可关联到上述三组中的任何一个
- 关联后，会议邮箱写入该人员 Cheat Sheet 记录的 Email(s) 字段，下次自动解析
- 此处添加的邮箱仅用于会议解析，不作为登录凭证，不创建账号、不授予任何访问权限
- 不允许在此处新建 Looking Glass 用户，只能新建 Cheat Sheet 条目
- Cheat Sheet 中 Role = GS staff / Founder 的条目与对应侧的 Looking Glass 用户是不同实体，两者均可作为关联目标
- 关联本身不触发重新路由，需管理员在会议详情页手动 Start Extraction 并 Apply Routing

### 二、Merge entries on the same meeting — 同一会议内合并（新增 · 重点）

- 自动合并条件（严格）：忽略大小写、空格、标点后名称完全相同
  - 示例：Dougal Cameron ↔ dougalcameron；Travis L. Johnson ↔ Travis L Johnson
- 自动合并仅限单次会议内，不跨会议
- 不自动合并仅相似的名字（如名 vs 全名、首字母+姓、转写差异等），避免错误合并
- 存在多个候选时不自动合并，交由管理员从候选中选择
- 管理员可手动选中两条或多条进行合并，覆盖 Fireflies 无法命名的 "Speaker 1" "Speaker 2" 场景

### 三、Cheat Sheet 页面三组展示（新增 · 重点）

- 页面按三组展示：Founder 侧 LG 用户 / Admin 侧 LG 用户 / Cheat Sheet 条目
- 列表支持按该分组进行分组与筛选
- 管理员可在此全面 QC 系统中所有可用于解析匹配的记录
- 不允许从该页面新建 Looking Glass 用户

### 四、审计日志（新增 · 重点）

- 所有 Link 与 Merge 操作写入审计日志，记录：关联/合并了什么 + 操作人
- 自动合并与人工合并在日志中可区分，便于追溯决策来源

### 五、Create a new record — 新建记录（已做）

- 沿用现有逻辑：Assign New External Party 弹窗创建 Cheat Sheet 条目
- 提交后 Name 不可修改
- 仅在人员确实不存在时使用

### 六、UX 设计要点

- Link 与 Create 置于同一弹窗，Link 优先展示，避免再次制造重复记录
- 合并后的条目在会议详情页仍需显示其合并来源，不能静默折叠为一条

### 七、待确认（Open）

1. 已关联的邮箱是否支持解除关联
2. 合并操作是否支持撤销
3. 重新路由是否可以撤回已被 Founder 看到的内容，还是仅能替换

### 八、范围说明

Goldie 自动建议匹配结果并由管理员确认的能力属于另一独立需求（FF: Goldie-Proposed Participant Identification with Administrator Ratification），不在本需求范围内。

---

## 验收标准

### Link to an existing person（新增）

1. 打开未识别参会者的处理弹窗时，Link 入口优先展示，且与 Create 位于同一弹窗。
2. 弹窗中按 "Founder 侧 LG 用户 / Admin 侧 LG 用户 / Cheat Sheet 条目" 三组列出候选，支持按姓名、邮箱、组织名称搜索。
3. 可将未识别参会者关联到三组中的任意一个目标。
4. 关联成功后，会议邮箱被写入目标人员 Cheat Sheet 记录的 Email(s) 字段，下次同一邮箱出席可自动解析，无需再次关联。
5. 关联行为不创建任何 Looking Glass 账号、不授予任何访问权限；所添加邮箱不可作为登录凭证。
6. 弹窗不提供新建 Looking Glass 用户的入口，仅可新建 Cheat Sheet 条目。
7. 关联本身不触发自动重新路由；管理员需在会议详情页手动 Start Extraction 并 Apply Routing。

### Merge entries on the same meeting（新增）

8. 同一会议内，两条记录在忽略大小写、空格、标点后名称完全一致时，自动合并。
9. 自动合并作用域仅限单次会议，不跨会议。
10. 名字仅相似而非完全一致时，不自动合并。
11. 存在多个候选时不自动合并，提示管理员从候选中选择。
12. 管理员可手动选中同一会议下两条或以上记录进行合并（包括 Speaker 1、Speaker 2 这类无法自动匹配的场景）。
13. 合并后的条目在会议详情页仍显示其合并来源，不出现静默折叠为一条的情况。

### Cheat Sheet 页面三组展示（新增）

14. Cheat Sheet 页面按 Founder 侧 LG 用户 / Admin 侧 LG 用户 / Cheat Sheet 条目 三组展示。
15. 列表支持按该分组进行分组与筛选。
16. 页面不提供新建 Looking Glass 用户入口。

### 审计日志（新增）

17. 每一次 Link 操作写入审计日志，记录关联对象与操作人。
18. 每一次 Merge 操作写入审计日志，记录被合并的记录与操作人。
19. 审计日志中可明确区分自动合并与人工合并。

### Create a new record（已做）

20. Assign New External Party 弹窗可创建 Cheat Sheet 条目，Name 在提交后不可修改。
