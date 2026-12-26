# 04｜内置角色字典：Realm Role、Client Role 与复合继承

[专题总览](README.md) · [用户](01-users.md) · [客户端](02-clients.md) · [组继承](03-groups.md) · [权限与操作](05-permissions.md)

**角色定义存在、用户直接拥有、用户通过组合或组继承、客户端能将角色写进令牌，是四个不同的问题。**
本页使用 `Realm / clientId : role` 表示客户端角色的完整归属，只有 Realm Role 才直接属于 Realm。

## 1. Realm Role：`master` 有五个，业务域有三个

| Realm Role | `master` | `acme` | 普通本地用户的来源 | 实际意义 |
| --- | --- | --- | --- | --- |
| `default-roles-master` | 有 | 无 | 在 `master` 开户时直接映射 | 管理域默认复合角色，本身不包含 `admin` |
| `default-roles-acme` | 无 | 有 | 在 `acme` 开户时直接映射 | 业务域默认复合角色，可包含 Realm Role 和 Client Role |
| `offline_access` | 有 | 有 | 从各自默认角色继承 | 离线访问的角色资格，不会自动发放离线令牌 |
| `uma_authorization` | 有 | 有 | 从各自默认角色继承 | UMA 授权相关的内置角色，不是对所有资源的授权许可 |
| `admin` | 有 | 无 | 显式授予管理主体 | 管理域跨 Realm 的高权限复合角色 |
| `create-realm` | 有 | 无 | 经 `admin` 继承或显式委派 | 允许符合条件的 `master` 身份创建 Realm |

[setupDefaultRole()](../../server-spi-private/src/main/java/org/keycloak/models/utils/KeycloakModelUtils.java#L722) 建立角色并将其设为 Realm 的默认角色，[RealmModel.addToDefaultRoles()](../../server-spi/src/main/java/org/keycloak/models/RealmModel.java#L848) 实际是向这个角色追加组合边。
[setupOfflineRole()](../../server-spi-private/src/main/java/org/keycloak/models/utils/KeycloakModelUtils.java#L728) 与 [setupAuthorizationServices()](../../server-spi-private/src/main/java/org/keycloak/models/utils/KeycloakModelUtils.java#L1383) 分别加入 `offline_access`、`uma_authorization`。
常规名称为 `default-roles-` 加小写 Realm 名，但导入时可指定 `defaultRole`，发生重名还有[追加数字的回退逻辑](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L782)，程序应读实际 `defaultRole.name`。

<a id="composites"></a>

## 2. 普通用户的六个有效角色从哪里来

```mermaid
flowchart LR
    U[Alice] -->|直接映射| D[default-roles-acme]
    D --> O[offline_access]
    D --> A[uma_authorization]
    D --> V[account:view-profile]
    D --> M[account:manage-account]
    M --> L[account:manage-account-links]
```

Alice 只有 1 个直接 Realm Role，默认角色有 4 条直接组合边，再由 `manage-account` 引入 1 个间接角色，合计 3 个有效 Realm Role 和 3 个有效 `account` Client Role。
这个合计包含默认复合角色自身，不表示每个 Token 都会输出这六项。

| 关系 | 代码与存储 | 变更影响 |
| --- | --- | --- |
| Realm 指向默认角色 | [REALM.DEFAULT_ROLE](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/RealmEntity.java#L193) | 指定普通开户时映射哪一个角色 |
| 用户直接得到默认角色 | [JpaUserProvider.addUser()](../../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProvider.java#L123) 与 [USER_ROLE_MAPPING](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserRoleMappingEntity.java#L48) | 存量用户若没有这条映射，不会仅因默认角色存在而自动拥有它 |
| 默认角色包含其他角色 | [COMPOSITE_ROLE](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/CompositeRoleEntity.java#L39) 的 `COMPOSITE` 与 `CHILD_ROLE` | 修改组合内容会影响已持有父角色的用户再求值，不需要逐人补写映射 |
| 组和复合角色展开 | [RoleUtils.getDeepUserRoleMappings()](../../server-spi/src/main/java/org/keycloak/models/utils/RoleUtils.java#L237) | 收集直接角色、所属组及祖先组角色，再展开复合关系 |

本次将测试角色 `basic-staff` 加入 `default-roles-acme` 后，早已存在的 Alice 在有效 Realm Role 查询中获得该角色，移除组合边后它随之消失。
这与[设置默认组不会追加入组](03-groups.md)形成对照：一个改变现有权限图，一个只改变后续本地开户时的成员写入。

<a id="account"></a>

## 3. `account`：八个账户自助角色

[AccountRoles.DEFAULT](../../server-spi-private/src/main/java/org/keycloak/models/AccountRoles.java#L36) 只有 `view-profile` 和 `manage-account` 两项，其余六个由[账户初始化代码](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L526)和 [setupDeleteAccount()](../../server-spi-private/src/main/java/org/keycloak/models/utils/KeycloakModelUtils.java#L740) 建立。

| 角色 | 普通用户默认有效 | 作用及可核对入口 |
| --- | --- | --- |
| `view-profile` | 是 | 查询本人资料等自助信息，见 [AccountRestService](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L139) |
| `manage-account` | 是 | 修改本人资料、管理部分凭据、会话和授权同意，不是管理其他用户 |
| `manage-account-links` | 是，间接 | `manage-account` 的子角色，参与[身份关联检查](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L311) |
| `view-applications` | 否 | 查看本人的应用；对应接口也接受 `manage-account` |
| `view-groups` | 否 | 查看本人的组；对应接口也接受 `manage-account`，不是全 Realm 的查组权限 |
| `view-consent` | 否 | 查看本人授权同意，`manage-consent` 包含此角色 |
| `manage-consent` | 否 | 管理本人同意，接口也可接受 `manage-account` |
| `delete-account` | 否 | 自助删除账号的专门角色，仍受 Required Action 是否启用和流程检查约束 |

**没有 `view-groups` 角色不等于不能查看自己的组。**
[AccountRestService](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L567) 使用 `requireOneOf` 判断 `manage-account` 或 `view-groups`，这是接口的任选条件，不是 `manage-account → view-groups` 的角色组合边。
相反，[DeleteAccount](../../services/src/main/java/org/keycloak/authentication/requiredactions/DeleteAccount.java#L145) 明确检查用户是否具有 `account:delete-account`，不能把所有账户动作都推成持有 `manage-account` 即可执行。

## 4. `broker`：一个上游令牌角色

`broker:read-token` 是 [BROKER_SERVICE_ROLES](../../server-spi-private/src/main/java/org/keycloak/models/Constants.java#L54) 中的唯一角色，不在 `default-roles-acme` 的组合中。
它参与[读取外部身份提供方 Token 的授权](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L627)，还要满足实际代理、令牌存储、用户绑定和对应 API 版本等条件。
该权限不是读取本域所有用户 Token 的能力，也不是允许任意应用访问其他用户会话的通行证。

<a id="admin-roles"></a>

## 5. 管理容器：20 个基础角色逐项说明

[AdminRoles.ALL_REALM_ROLES](../../server-spi-private/src/main/java/org/keycloak/models/AdminRoles.java#L66) 是 20 个角色名组成的初始化数组，**虽然常量名含 REALM，这 20 项实际创建在管理客户端下**。
普通 `acme` 用户默认没有其中任意一项，以下按职责给出查找入口；实际请求还可能检查目标、客户端范围、委派限制和授权策略。

| 分类 | 管理 Client Role | 主要用途和边界 |
| --- | --- | --- |
| 创建 | `create-client` | 参与[客户端动态注册授权](../../services/src/main/java/org/keycloak/services/clientregistration/ClientRegistrationAuth.java#L170)，不能直接等同于 `POST /admin/realms/{realm}/clients` 的管理权限 |
| 查询 | `query-realms` | Realm 查询相关角色；[Realm 列表检查](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/RealmPermissions.java#L67)还使用管理员身份判断，不等于读取所有配置 |
| 查询 | `query-users` | 可进入用户搜索，返回哪些用户还要检查可见性 |
| 查询 | `query-groups` | 可进入组列表，不能据此修改组或成员 |
| 查询 | `query-clients` | 参与客户端列表检查，不授予任意客户端写入权限 |
| 查询 | `query-organizations` | 参与组织查询，业务域还需启用所需组织功能 |
| 查看 | `view-realm` | 读取 Realm 配置，不能替代修改权限 |
| 查看 | `view-users` | 查看用户及组，组合包含 `query-users` 和 `query-groups` |
| 查看 | `view-clients` | 查看客户端配置，组合包含 `query-clients` |
| 查看 | `view-events` | 查看事件和相关配置，实际事件是否存在另取决于记录设置 |
| 查看 | `view-identity-providers` | 查看身份提供方配置，不等于读取代理用户令牌 |
| 查看 | `view-authorization` | 查看授权服务相关配置，不是业务资源访问权 |
| 查看 | `view-organizations` | 查看组织，组合包含 `query-organizations` |
| 管理 | `manage-realm` | 修改 Realm 级配置，例如默认组；不是 `realm-admin` 的同义词 |
| 管理 | `manage-users` | 管理用户与组，角色映射、高权限组和模拟登录仍有额外判断 |
| 管理 | `manage-clients` | 管理客户端，内部管理容器及敏感 Mapper 仍有保护 |
| 管理 | `manage-events` | 管理事件配置与相关操作 |
| 管理 | `manage-identity-providers` | 管理身份代理配置，不授予外部目录中的管理员权限 |
| 管理 | `manage-authorization` | 管理授权服务配置，管理权限专用客户端另有检查 |
| 管理 | `manage-organizations` | 管理组织，具体范围由[组织权限评估器](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/OrganizationPermissions.java#L43)判断 |

管理角色的组合边由 [addQueryCompositeRoles()](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L277) 建立，不能按 `manage-*`、`view-*`、`query-*` 的命名自行推断完整继承关系。
例如 `manage-users` 在常见用户查看检查中也被接受，但本次快照中没有 `manage-users → view-users` 这条组合边。

### 5.1 额外的 `impersonation`、`realm-admin` 与 `admin`

| 容器 | 定义组成 | 直接组合规则 |
| --- | --- | --- |
| `master / master-realm` | 20 个基础角色 + `impersonation` | 这 21 项加入 `master` 的 Realm Role `admin` |
| `master / acme-realm` | 20 个基础角色 + `impersonation` | 新建业务 Realm 时，这 21 项再加入同一个 `master:admin` |
| `acme / realm-management` | 20 个基础角色 + `impersonation` + `realm-admin` | 客户端角色 `realm-admin` 包含前面 21 项，只面向本域 |

[ImpersonationConstants](../../server-spi-private/src/main/java/org/keycloak/models/ImpersonationConstants.java#L31) 单独创建 `impersonation` 并关联管理父角色，它不在 `ALL_REALM_ROLES` 数组中。
[管理域初始化](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L411) 还把 `create-realm` 加入 `admin`，所以本次只存在 `master` 时 `admin` 有 22 个直接子角色，新增 `acme` 后为 43 个。
[创建 Realm 后给创建者补权](../../services/src/main/java/org/keycloak/services/resources/admin/RealmsAdminResource.java#L203) 对非全局 `admin` 走的是 `ALL_REALM_ROLES` 循环，不能将其表述为直接授予全局 `admin` 或自动附带 `impersonation`。

## 6. 哪些角色要满足条件才有

| 角色 | 触发条件与位置 |
| --- | --- |
| `account:view-verifiable-credentials`、`account:manage-verifiable-credentials` | [OID4VC_VCI](../../common/src/main/java/org/keycloak/common/Profile.java#L148) 为预览，启用后账户初始化可[额外创建两项并建立组合](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L545) |
| `credential-offer-create` | [凭据 Offer 角色名](../../server-spi-private/src/main/java/org/keycloak/constants/OID4VCIConstants.java#L48) 与[实验特性初始化条件](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L323)，不是普通业务域的默认角色 |
| `<业务客户端>:uma_protection` | 为业务资源服务器创建授权设置时，在 `addDefaultRoles=true` 分支创建；若存在服务账号则授予它，见 [createResourceServer()](../../server-spi-private/src/main/java/org/keycloak/models/utils/RepresentationToModel.java#L1916) |

本次额外建立带服务账号和授权服务的 `orders-api`，观察到 `orders-api:uma_protection` 授给该服务用户，Realm 默认角色的四个直接子角色没有变化。
`admin-permissions` 初始化则向同一方法传 `false`，不能据此预期它也有 `uma_protection`。

测试入口：[默认组合中的角色删除](../../tests/base/src/test/java/org/keycloak/tests/admin/realm/RealmDefaultConfigTest.java#L173)、[委派创建 Realm](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/rbac/CreateRealmRoleTest.java#L35)、[跨域角色判断](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/rbac/RealmAdminMasterRealmTest.java#L26)。
