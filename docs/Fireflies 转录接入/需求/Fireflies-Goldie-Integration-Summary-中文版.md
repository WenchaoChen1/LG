# Fireflies → Goldie / LookingGlass — 工作流

## 1. 数据接入
在 **GS 组织级 Fireflies workspace** 层面接入,采用 **Mode A(admin-first)**:所有会议全部拉入后端转录库,仅管理员可见、不向创始人暴露,并作为事实来源**永久保留**。"查看完整转录"读取的是这个后台库,不会跳转到 Fireflies。并行的第二路接入是**创始人文档上传**(pitch deck、data room、客户名单等),直接落入上传公司自己的 brain,带时间戳和版本号。

## 2. 分段
AI 扫描内容,检测是否发生**实质性的参会人组成变化**。一旦检测到,就把录音拆成多个逻辑子会议,**每个子会议独立分类、独立分流**。

## 3. 身份识别
用参会人**邮箱域名**匹配各 portfolio 公司的团队名单来确定公司身份(会议标题不可靠,不使用)。外部人员按**严格优先级**解析:**Registry cheat sheet → HubSpot → LLM 从转录推断 → Pending Assignment 队列**。Registry 是一个 `.md` 文件,记录姓名、邮箱、机构、角色(LP / Strategic Partner / Exit Partner / Founder / GS staff / Other)、expertise 标签和最后审阅时间。每条 testimony 都标注参会人**在会议发生日**当时的角色,避免用当前角色重贴历史标签。

## 4. 会议分类
AI **推断**六种类型之一:`GS → Founder`、`GS → Board Call with Founder`、`GS → LP`、`GS Internal`、`GS → Strategic Partner`、`GS → Exit Partner`。处理过程始终保留每个发言人的归属信息。

## 5. 处理与去逐字化
**一个统一的处理任务**读取原始转录并一次性产出所有衍生物——下游流程永远不会为创始人可见目的再次读取原始文本。产出四路:原始转录(管理员端)、**Expert testimony 单元**(脱敏,带角色+时间戳)、**公司要义摘要**(不含原句)、**匿名化 theme / insight**(去除公司标识)。

在 LLM 摘要之上再叠一层**机械擦洗**(实体剥离 + near-verbatim n-gram 与原文比对),拦截任何意外残留的原句。

处理阶段同时执行两道保密过滤:
- **`deal-sensitive` / 活跃交易隔离。** 涉及某具体公司正被出售或估值的抽取单元会被打上标记,**在结构上禁止进入任何跨公司出口**——即便匿名化后也不行。可传播的宏观趋势仍可传播;公司层面的具体交易事实不传播。
- **LP / fund 过滤。** LP 通话的衍生物在标准公司名匿名化之外,再走一道**基金层面与其他 LP 信息的剥离**过滤。

## 6. 分流路由(按会议类型)
两条总纪律:**创始人可见的衍生物,仅在创始人本人在场或洞见已可传播且匿名化时才存在**;**expert testimony 只从 LP / Strategic Partner / Exit Partner(以及有外部董事在场的董事会)产生**。

- **GS → Founder。** 要义写入创始人 memory(1a)和管理员 memory(1b);由本次通话生成一条创始人可见 KB 条目;匿名化 theme 传播到跨公司层。不抽取 testimony。
- **Board Call with Founder。** 创始人在场,按 1:1 处理(要义写 1a + 1b,带 exit-readiness / 战略视角;生成创始人可见 KB 条目)。**仅当外部董事在场时**抽取 testimony。跨公司主题允许传播,但携带 care flag。
- **GS → LP。** 不写 1a。1b 保留基金层面内容。不生成创始人可见 KB。Testimony 覆盖募资 / 市场 / multiples 主题,**必须经过 LP / fund 过滤**。跨公司**仅限市场趋势**。
- **GS Internal。** 不写 1a。1b 保留任何涉及具体公司的内容。不生成创始人可见 KB。不抽取 testimony。匿名化 theme 传播到跨公司层,**同时**喂给 **PM 战略调和回路(strategy-resolution loop)** 和全公司有效战略视图。
- **GS → Strategic Partner。** 不写 1a。1b 只在涉及具体公司时写入。不生成创始人可见 KB。Testimony 覆盖**商业采购行为、软件使用**。匿名化的市场 / 商业趋势可跨公司传播。
- **GS → Exit Partner。** 不写 1a。1b 只在涉及具体公司退出讨论时写入,并带敏感标记。不生成创始人可见 KB。Testimony 覆盖 **multiples、买家行为、退出趋势**。跨公司**只允许可迁移趋势**——活跃交易具体信息被 `deal-sensitive` 隔离。

如果 AI 未抽取出任何有用信号,原始转录仍留在管理员端库,但**不做任何下游路由**。系统不设独立的"未接入"桶——所有会议一律入库,"N/A"仅指"无下游路由",不代表"未存储"。

## 7. Pending Assignment 队列(兜底)
不论识别结果如何,原始转录**始终**落入永久管理员库——只有衍生物的路由会被暂停。无法识别参会人的(子)会议进入 **Pending Assignment 队列**,在后台知识库中以角标呈现,可选按天推送摘要。队列路由给对应 portfolio 的 GS PM;若无法识别则路由给 super-admin。审核人可逐条选择:(a) 指派会议类型 + 公司;(b) 标记为仅管理员可见、不路由;(c) 指派一个新的外部人员——该操作会**回写(write-back)进 Registry**,下次能自动识别同一个人。**人工确认之前,不向任何创始人可见界面路由任何内容。**

## 8. 创始人文档上传(并行路径)
上传文件在 1a 和 1b 中**保留完整原文**(创始人本来就能看自己的文档)。**跨公司传播默认关闭**。客户名单及其它含 PII 材料在**任何情况下都不允许**跨公司传播。文件带时间戳与版本号。

## 分流决策顺序(速查)
1. 原始转录写入管理员事实来源库——始终、永久。
2. 参会人组成实质性变化时,拆分子会议。
3. 通过 Registry → HubSpot → LLM 顺序识别参会人;仍未识别则进入 Pending 队列。
4. 分类为六种类型之一。
5. 一个处理任务同时产出 essence / testimony / theme;应用擦洗 + `deal-sensitive` 隔离 + LP 过滤。
6. 仅分发到该会议类型允许的出口,不多不少。
7. 无信号 → 止步于第 1 步;有未识别参会人 → 衍生物暂存 Pending 队列,人工确认后放行。
