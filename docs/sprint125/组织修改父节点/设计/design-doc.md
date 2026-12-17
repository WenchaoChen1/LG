# 组织修改父节点 · 设计文档

> 关联文档: 无。本功能没有单独的需求文档，业务规则由产品在 2026-12-16 逐条确认，记录在第 1 节。

本文是功能设计：写清谁能移动组织、能移到哪里、页面怎么操作、接口长什么样，以及移动之后各处会有什么变化。实现方案留给开发设计。

## 0. 目标

在 Portfolio Group Management 页面（`/devSupport/portfolio`）增加"修改父节点"：平台超管可以把一个组织连同它下面的整棵子树，移到另一个组织下面。

组织树只用 `pid` 字段记父节点，没有路径、层级之类的派生字段。所以移动的核心只是改一行 `pid`，不需要迁移数据，也不改表结构。工作量主要在校验、菜单裁剪和权限上。

下文用本地库的组织树举例（生产上名字不同，结构类似）：

```
Background development organization    ← 根节点，pid = "0"
├─ Global Authority                    ← 第二层：各个租户
│   └─ Golden Section
├─ google
├─ Helen Org
└─ …
```

## 1. 业务规则

### 1.1 谁能操作

只有**平台超管**能移动组织。平台超管要同时满足三条：

| 条件 | 说明 |
|---|---|
| 是管理端用户 | `roleType = 1` |
| 角色勾了 `seeAllPortfolio` | 任一角色的菜单里有它即可 |
| 登录的组织是根节点 | 用户所在组织的 `pid = "0"` |

- 第三条用来排除各租户自己的管理员（PGM）。他们也有 `seeAllPortfolio`，也能打开这个页面，但所在组织不是根节点。
- 不看角色上遗留的"超管"标记。带这个标记的角色没有挂任何组织，也没有人在用。
- 不按角色名判断，角色名可以在页面上改。

租户管理员照常使用页面上已有的新增、改名、删除和菜单授权，只是看不到移动入口，直接调接口也会被拒绝。

### 1.2 可以移到哪里

在操作者能看到的这棵树里，除了下面 1.3 禁止的情况，任何节点都可以作为新的父节点。

- 可以跨租户移动。例如把 Golden Section 从 Global Authority 下面移到 google 下面，或者提到根节点下面、和 Global Authority 平级。
- 不限制层级深度。
- 平台超管挂在根节点上，能看到的是这个根下面的整棵树。另一个根（例如空的 GSTDev）不在他的树里，所以选不到，也移不过去。

### 1.3 不允许的情况

| 情况 | 原因 |
|---|---|
| 移动根节点 | 根节点是平台自己的组织，页面和代码都把它当作固定的起点 |
| 把节点移成顶级（没有父节点） | 同上；新父节点必须是树里一个真实存在的组织 |
| 移到自己或自己的子孙下面 | 会成环。查子树的 SQL 遇到环会无限递归，服务会被拖垮 |
| 新父节点下已有同名组织 | 沿用现有规则：同一个父节点下不能重名（区分大小写） |
| 新父节点就是现在的父节点 | 没有变化，直接提示 |

### 1.4 跟着节点一起走的

下面这些都挂在节点自己的 id 上，移动后不需要任何迁移：

- 整棵子树（所有下级组织）
- 公司、Portfolio（company group）、用户、角色
- 各项按组织存的配置：评分权重、KPA、Tech Stack、ERL 配置、Fireflies 连接和名册等

新建组织时这些配置是从模板初始化的，不从父节点继承，所以换父节点也不会变。

### 1.5 菜单自动裁剪

现有规则：子组织能选的菜单，不能超出父组织已有的菜单。移动之后新父节点的菜单可能更少，这时自动裁剪：

1. 算出"被移动节点现在有、新父节点没有"的那些菜单。
2. 从被移动节点和它所有下级组织的菜单里删掉这些菜单。
3. 从这些组织下所有角色的菜单里也删掉。

补充说明：

- 只删不加。新父节点菜单更多时，被移动的组织不会自动多出菜单，需要的话在页面上手动勾选。
- **裁剪不可逆**。再移回原来的父节点，删掉的菜单不会恢复，要手动重新勾选。
- 新父节点是根节点时，按根节点自己已勾选的菜单比较。根节点的菜单接近全选（本地库 62 个菜单里勾了 60 个），一般不会发生裁剪。
- 裁剪逻辑和现在"保存组织菜单时向下级联删除"是同一套做法。

## 2. 页面交互

### 2.1 入口

左侧组织树里，选中一个节点时会在这一行显示操作图标。现在是新增、改名、删除三个，这次在改名和删除之间加一个 **Move** 图标。

| 节点 | 平台超管 | 其他用户 |
|---|---|---|
| 根节点 | 不显示 Move（现在也只有新增） | 不显示 |
| 其他节点 | 显示 Move | 不显示 |

是否平台超管由后端告诉前端（见 3.2），前端不自己推断。

### 2.2 Move 弹窗

弹窗样式沿用本页的新增/改名弹窗：自绘标题和关闭图标，底部 Cancel / Save 两个按钮。

| 元素 | 内容 |
|---|---|
| 标题 | Move Portfolio Group |
| 第一行（只读） | 被移动的组织名，以及它现在的父节点名 |
| Move to（必选） | 组织树选择器，数据用页面已经加载的这棵树，不另外请求 |
| Save | 没选新父节点时置灰 |

组织树选择器：

- 默认全部展开，支持按名称搜索。
- 下面三类节点置灰不可选：被移动的节点自己、它的所有子孙、它现在的父节点。
- 根节点可以选（表示提到最上面一层）。

### 2.3 确认

点 Save 后先弹确认框，说明后果，确认后才调接口：

> Move "**{name}**" under "**{new parent}**"?
>
> Its sub-groups, companies, users and roles will move with it. Menus that "{new parent}" does not have will be removed from "{name}", its sub-groups and their roles, and will not be restored if you move it back.

按钮：Cancel / Move。

### 2.4 结果

| 结果 | 页面表现 |
|---|---|
| 成功，没有裁剪菜单 | 提示 `Moved successfully`；关闭弹窗；刷新组织树和菜单；保持选中被移动的节点 |
| 成功，裁剪了菜单 | 同上，提示改为 `Moved successfully. {N} menus were removed: {menu names}` |
| 失败 | 显示后端返回的提示（见 3.1 的提示表），弹窗不关闭 |

### 2.5 不做拖拽

左侧树是手写的列表，不是可拖拽的树组件。拖拽要重写这棵树，这次用弹窗选择新父节点。

## 3. 接口

### 3.1 新增：移动组织

`PUT /api/web/organization/change-parent`

请求：

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | string，必填 | 被移动的组织 id |
| `parentId` | string，必填 | 新父节点的组织 id |

响应（成功时）：

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | string | 被移动的组织 id |
| `parentId` | string | 新父节点 id |
| `removedMenuNames` | string[] | 被裁剪掉的菜单名；没有裁剪时是空数组 |

失败时和本页现有接口一样：HTTP 状态仍是 200，响应体里 `success` 为 false，`message` 是下面的提示（界面语言是英文）：

| 情况 | 提示 |
|---|---|
| 不是平台超管 | Only platform super admins can move a portfolio group. |
| 被移动的组织不存在，或不在操作者的树里 | The portfolio group does not exist. |
| 被移动的是根节点 | The top-level organization cannot be moved. |
| 新父节点不存在，或不在操作者的树里（含传 `"0"`） | The new parent does not exist. |
| 新父节点是自己或自己的子孙 | A portfolio group cannot be moved under itself or its own sub-groups. |
| 新父节点就是现在的父节点 | The portfolio group is already under this parent. |
| 新父节点下有同名组织 | The organization name already exists（沿用现有文案） |

`id` 或 `parentId` 为空是另一种情况：它在参数校验这一步就被拒绝，和其他接口的参数校验一样返回 HTTP 422 和字段级的提示，不走上面这张表。页面上不会出现，因为没选新父节点时 Save 是置灰的。

### 3.2 改动：当前用户接口增加标志位

`GET /api/web/users/current` 的返回里增加 `platformSuperAdmin`（布尔）。

- 判定规则就是 1.1 的三条，和移动接口的权限校验用同一个判断，保证"看得到按钮"和"调得通接口"一致。
- 这个接口已经有类似的 `pgmOrSuperAdmin`（Fireflies 在用），做法一致：角色判断放在后端，前端只读标志位。
- 页面进入时读一次，决定是否显示 Move 图标。

### 3.3 改动：现有修改接口不再接受父节点

`PUT /api/web/organization` 现在的入参里有 `pid`，传了就会写入，而且不做任何校验。前端目前只传 `id` 和 `name`，所以一直没出问题。

这次把它改成**忽略 `pid`**：改名接口只改名字，换父节点只能走 3.1 的新接口。前端调用方只有本页的改名弹窗，不受影响。

顺带修一个原有问题：`id` 为空或查不到组织时，这个接口以前会拿一个空对象去保存，等于新建了一条组织；忽略 `pid` 之后这条记录的 `pid` 会是 NULL，查组织树时会报错。现在这两种情况都直接返回失败，提示 `The portfolio group does not exist.`，不写库。

## 4. 后端处理流程

移动接口在一个事务里按下面的顺序处理，任何一步不通过就整体不生效：

1. **权限**：按 1.1 判断操作者是不是平台超管。
2. **加锁**：锁住操作者所在的根节点那一行。同一棵树上的移动因此一个一个执行，避免两个方向相反的移动同时通过校验后成环。
3. **取树**：查出根节点下的整棵树，后面的校验都基于这一份数据。
4. **校验**：按 3.1 提示表的顺序逐条检查（存在、不是根节点、新父节点存在、不成环、父节点有变化、不重名）。
5. **裁剪菜单**：按 1.5 计算并删除。
6. **改父节点**：把被移动组织的 `pid` 改成新父节点 id。
7. **记日志**：操作者、被移动的组织、原父节点、新父节点、裁剪了哪些菜单。组织目前没有操作审计表，这次只写应用日志。

说明：

- 顶级节点的 `pid` 一律按 `"0"` 处理。数据库注释里写的是 NULL，但代码和现有数据都是 `"0"`；写成 NULL 会让查组织树的接口报空指针。
- 移动不发任何消息给 Python，也不触发 Fireflies 的任何处理（见第 6.4 节）。
- 改名和移动可能同时提交。保存组织时只写真正改过的列，改名只写名字、移动只写 `pid`，所以谁也不会把对方刚改的值覆盖回去。
- 删除组织不拿根节点的锁，和移动同时发生时有极小概率留下父节点已不存在的子树。这次不处理，已记进 Java 待优化项。

## 5. 数据模型

不新增表，不改字段，没有迁移脚本。移动只更新 `organization.pid`，裁剪只删除 `r_organization_menu` 和 `r_role_menu` 里的行。

## 6. 移动之后各处的表现

这些是移动带来的预期变化，测试和上线沟通时要知道。

### 6.1 立即生效

组织树和各种"能看到哪些公司/用户"都是每次请求按 `pid` 现查的，没有缓存，不需要重新登录。

| 功能 | 变化 |
|---|---|
| 组织下拉、组织树（约 20 个页面） | 新上级的用户能看到移进来的子树，旧上级的用户看不到了 |
| 公司列表、项目列表、用户搜索、角色管理 | 同上 |
| ERL 管理端的可见范围和回退审批人 | 按新的上下级关系计算 |
| SDP 排名、ETL 分数的同行范围 | 同行取的是公司所在组织的子树，移动后比较范围会变。已经算好存下的历史分数不重算 |

### 6.2 有延迟

| 功能 | 延迟 |
|---|---|
| Ask Goldie 管理端可访问的公司 | 最多 5 分钟（Python 进程内缓存，按用户） |
| 知识库面板、Memory 面板的公司列表 | 最多 2 分钟（Python 进程内缓存） |
| 其他用户已经打开的页面 | 不会自动刷新，要等用户刷新页面 |
| 被裁剪菜单的用户 | 前端把菜单权限存在本地，刷新页面或重新登录后才更新 |

### 6.3 界面上的连带变化

约 15 个页面用"自己的组织有没有下级"来决定显不显示组织下拉：

- 一个组织的下级全部被移走后，它的用户不再看到组织下拉，用户详情页也切换成单组织模式。
- 反过来，一个原本没有下级的组织被挂上子节点后，它的用户会开始看到组织下拉。

Fireflies 管理页和 ERL 配置页的地址里带着 `?org=` 参数。用户如果收藏了地址，而那个组织已经被移出他能看到的范围，下拉里会显示不出这个组织。

### 6.4 Fireflies（已确认不处理）

Fireflies 的租户是"配了连接的组织和它的所有下级"。移动对它的影响分四种：

| 情况 | 影响 |
|---|---|
| 被移动节点原来的各级上级、新的各级上级都没配连接 | 没有影响 |
| 被移动节点自己或它的下级配了连接 | 没有影响，会议、公司、用户整体一起搬 |
| 新的上级里有配了连接的组织 | 被移动的子树从此算作那个租户的一部分：以后的新会议会识别它的人和公司，历史会议不回溯 |
| 原来的上级里有配了连接的组织（从配了连接的组织下面把子节点移走） | 历史会议和新的组织树对不上，表现见下 |

第四种情况下的表现，产品已确认接受，接口不拦截、不提示：

- 原租户的历史会议仍然关联着被移走的公司，但这些公司已不在原租户范围内：在这些会议上点 Start Extraction 会被拒绝；Company 下拉里看不到原公司；按公司名搜不到这些会议。
- 被移走公司的创始人仍能在知识库里看到原租户的会议内容（内容按公司存），但"跳转原文"的权限失效。
- 新租户的连接不会回溯这些公司的历史会议。

目前配了连接的组织没有下级，第四种情况暂时不会发生。

## 7. 不在范围

- **拖拽移动**：见 2.5。
- **Fireflies 历史会议的迁移或拦截**：见 6.4。
- **历史分数重算**：SDP、ETL 的历史分数不重算。
- **层级深度限制**：不限制。
- **现有新增、改名、删除接口的权限校验**：这三个接口目前不校验操作者身份，这次不动，另行处理。
- **操作审计表**：只写应用日志。
- **移动后通知受影响的用户**：不做。

## 8. 上线

### 8.1 顺序

没有数据库变更，Java 和前端谁先上都可以，不会出错：

- 只上了 Java：页面还没有 Move 入口，功能不可见。
- 只上了前端：当前用户接口还没有 `platformSuperAdmin`，前端读不到就不显示 Move 入口。

Python 不需要改动。

### 8.2 上线前在生产库确认

1. **根节点下挂了哪些角色**。如果根节点下有不该移动组织的角色，而它又勾了 `seeAllPortfolio`，需要先调整。
   - **生产已确认（2026-12-16）**：根节点名为 `super`，下面只有 `super` 一个角色，勾了 `seeAllPortfolio`，共 7 人。按 1.1 的判定，能移动组织的就是这 7 人。
   - 本地库同样只有 `super` 一个角色（16 人）。test、uat、staging 上线前各跑一次。

```sql
select o.name as org, r.name as role,
  exists(select 1 from r_role_menu rm join menu m on m.id = rm.menu_id
         where rm.role_id = r.id and m.code = 'seeAllPortfolio') as see_all,
  (select count(*) from r_user_role ur where ur.role_id = r.id) as users
from organization o
join r_organization_role ro on ro.organization_id = o.id
join role r on r.id = ro.role_id and coalesce(r.is_deleted, false) = false
where o.pid = '0'
order by o.name, r.name;
```

2. **顶级节点的 `pid` 取值**。应该全部是 `"0"`，不能有 NULL 或空串。

```sql
select coalesce(pid, '<NULL>') as pid, count(*)
from organization
where pid is null or pid in ('', '0')
group by 1;
```

3. **现有数据里有没有环，或者父节点已不存在的组织**。从所有顶级节点往下能走到的组织数，应该等于组织总数。

```sql
with recursive t as (
  select id from organization where pid = '0'
  union
  select o.id from organization o join t on o.pid = t.id
)
select (select count(*) from organization) as total,
       (select count(*) from t) as reachable;
```

4. **有没有管理端用户挂了多个组织**。平台超管的判定和登录会话一样，都只看用户挂的第一个组织，而这个查询没有固定顺序；一个用户挂了多个组织时，判定结果就不确定。页面上的增改都是先删后加一行，正常不会出现，结果应该是 0（本地库是 0）。

```sql
select count(*) as admin_users_with_several_orgs from (
  select u.user_id
  from "user" u
  join r_organization_user ro on ro.user_id = u.user_id
  where coalesce(u.is_deleted, false) = false and u.role_type = 1
  group by u.user_id
  having count(*) > 1
) t;
```

5. **数据库的默认隔离级别**。应该是 `read committed`（PostgreSQL 默认值，本地库也是）。防成环靠"先锁根节点、再查树"，拿锁之后查树必须能看到前一次移动已经提交的结果；如果是 `repeatable read`，查到的还是事务开始时的旧数据，这把锁就防不住成环。代码和 Nacos 配置里都没有改隔离级别，但 RDS 参数组里的值从代码看不到。

```sql
show default_transaction_isolation;
```

## 9. 待确认

每条都给了默认做法，没有意见就按默认做。

| # | 问题 | 默认做法 |
|---|---|---|
| 1 | Move 图标素材。现有三个图标是 `/icons/` 下的黄色 PNG | 没有设计稿时，先用 antd 的图标并调成同样的颜色 |
| 2 | 确认前要不要先列出"将被裁剪的菜单" | 不列。确认框里只做文字说明，成功后提示裁剪了哪些。要在确认前列出的话，需要多做一个预览接口 |
| 3 | 2.3、2.4 和 3.1 里的英文文案 | 按本文的写法 |

## 附录：涉及位置

**Java**（`gstdev-cioaas-web/src/main/java/com/gstdev/cioaas/web/system/`）

| 位置 | 内容 |
|---|---|
| `controller/OrganizationController.java` | 新增移动接口；现有 `PUT /organization` 在 `:67` |
| `service/OrganizationServiceImpl.java` | `modify` `:292`（改成忽略 `pid`）；`modifyOrganizationMenu` `:314`（现有的菜单向下裁剪）；`findByTree` `:351`；`resolveSessionOrganizationId` `:512` |
| `repository/OrganizationRepository.java` | `findByTreeInId` `:43`（查子树）；`countAllByPidAndName` `:61`（同级重名） |
| `repository/ROrganizationMenuRepository.java` | `:32`、`:37` 按组织、按角色删菜单 |
| `repository/RoleRepository.java` | `findAllByOrganizationIds` `:72` |
| `repository/MenuRepository.java` | `findOrganizationMenuByOrganization` `:56` |
| `vo/organization/OrganizationModifyInput.java` | 现有修改入参，含 `pid` `:23` |
| `contract/user/AuthenticatedUserDto.java` | 当前用户返回，`pgmOrSuperAdmin` `:44`，新标志位加在这里 |
| `service/UserServiceImpl.java` | `:1890` 组装当前用户返回 |
| `service/CompanyGroupServiceImpl.java` | `getIsGroupManagerByRole` `:562`（判断角色有没有 `seeAllPortfolio`） |

**前端**（`src/`）

| 位置 | 内容 |
|---|---|
| `pages/devSupport/portfolioGroupManagement/PortfolioGroupManagementPage.tsx` | 节点操作图标 `:248-283`；刷新数据 `initData` |
| `pages/devSupport/portfolioGroupManagement/components/PortfolioGroupAddModal.tsx` | 新增/改名弹窗，Move 弹窗参照它的样式 |
| `services/api/portfolioCompanies/portfolioService.ts` | 组织相关接口封装，新增移动接口 |
| `services/api/common/userService.ts` | `:24` 当前用户接口 |

**Python**：不需要改动。
