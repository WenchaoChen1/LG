# 未识别参会者处理 — 需求点总结

## 一、核心变化

将未识别参会者的处理从当前**单一路径**（仅能创建新 Cheat Sheet 记录）扩展为**三条路径**：
1. **Link** — 关联到系统已有人员
2. **Create** — 新建 Cheat Sheet 记录（沿用现有）
3. **Merge** — 合并同一会议内指向同一人的多条记录

---

## 二、需求点

### 1. Link to an existing person（关联已有人员）

- 弹窗列出系统已知的所有人，分三组展示：
  - Looking Glass 用户 — Founder 侧
  - Looking Glass 用户 — Admin 侧
  - Cheat Sheet 条目
- 支持按姓名、邮箱、组织名称搜索
- 可关联到以上三组中的任何一个
- 关联后，会议邮箱将被写入该人员 Cheat Sheet 记录的 Email(s) 字段，下次自动解析
- 此处添加的邮箱**仅用于会议解析**，不作为登录凭证，不创建账号、不授予任何访问权限
- **不允许**在此处新建 Looking Glass 用户，只能新建 Cheat Sheet 条目
- Cheat Sheet 中 Role = GS staff / Founder 的条目与对应侧的 Looking Glass 用户是不同实体，两者均可作为关联目标
- 关联本身**不触发重新路由**，需管理员在会议详情页手动 Start Extraction 并 Apply Routing

### 2. Cheat Sheet 页面展示

- 页面同样按三组展示：Founder 侧 LG 用户 / Admin 侧 LG 用户 / Cheat Sheet 条目
- 列表支持按该分组进行分组与筛选
- 管理员可以在此全面 QC 系统中所有可用于解析匹配的记录
- **不允许**从该页面新建 Looking Glass 用户

### 3. Create a new record（新建记录）

- 保留现有逻辑：Assign New External Party 弹窗创建 Cheat Sheet 条目
- 提交后 Name 不可修改
- 仅在人员确实不存在时使用

### 4. Merge entries on the same meeting（同一会议内合并）

- **自动合并条件**（严格）：忽略大小写、空格、标点后名称完全相同
  - 示例：`Dougal Cameron` ↔ `dougalcameron`；`Travis L. Johnson` ↔ `Travis L Johnson`
- 自动合并**仅限单次会议内**，不跨会议
- **不自动合并**仅相似的名字（如名 vs 全名、首字母+姓、转写差异等），避免错误合并
- 存在多个候选时**不自动合并**，由管理员从候选中选择
- 管理员可手动选中两条或多条进行合并（覆盖 Fireflies 无法命名的"Speaker 1""Speaker 2"场景）

### 5. Audit（审计日志）

- 所有关联（Link）和合并（Merge）操作写入审计日志，记录：关联/合并了什么 + 操作人
- **自动合并与人工合并可区分**，便于后续追溯决策来源

---

## 三、UX 设计要点

- Link 与 Create 置于同一弹窗，**Link 优先展示**，避免再次制造重复记录
- 合并后的条目在会议详情页仍需显示其合并来源，不能静默折叠为一条

---

## 四、待确认（Open）

1. 已关联的邮箱是否支持**解除关联**
2. 合并操作是否支持**撤销**
3. 重新路由是否可以**撤回**已被 Founder 看到的内容，还是仅能替换

---

## 五、范围说明

Goldie 自动建议匹配结果并由管理员确认的能力属于另一独立需求（**FF: Goldie-Proposed Participant Identification with Administrator Ratification**），**不在本需求范围内**。
