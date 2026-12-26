# 05｜默认权限：身份能对哪个对象执行什么操作

[专题总览](README.md) · [内置客户端](02-clients.md) · [完整角色字典](04-roles.md) · [对照实验](06-verification.md#rbac)

**有管理令牌不等于有管理权限，能访问列表也不等于能查看列表里的每个对象。**
以下围绕 `acme` 的 Alice，区分账户自助、管理员授权、细粒度管理权限与应用自己的资源授权。

## 1. 五种常被简称为“权限”的东西

| 问题 | 对应概念 | 例子 | 新用户默认情况 |
| --- | --- | --- | --- |
| 用户属于什么身份集合 | Group、角色映射和组合角色 | `/staff/readers`、`default-roles-acme` | 有默认复合角色，空白域没有预设部门组 |
| 能否操作自己的账户 | `account` 客户端角色及具体自助流程 | `manage-account`、`view-profile` | 普通本地开户可继承这两项，不能据此维护其他人 |
| 能否调用 Admin REST | 管理令牌校验、管理角色、目标域及对象权限 | `realm-management:view-users` | 默认没有 |
| 能否只管理指定用户或组 | Fine-Grained Admin Permissions（FGAP） | 允许帮助台重置某个用户密码 | 功能可用不等于 Realm 已启用，更不表示已经有允许策略 |
| 能否读取某张订单 | 业务 API 的授权逻辑或 Authorization Services | `orders-api:orders.read`，或订单资源及 `read` 作用域 | 示例业务权限并不存在，必须另行配置并执行校验 |

`kc-admin-api` 是管理 API 的 OIDC Client Scope，`view-users` 是管理客户端的角色，`Users:view` 是 FGAP 资源类型上的操作；它们不能在同一个字符串列表里互换。

<a id="admin"></a>

## 2. 一次 `GET /admin/realms/acme/users/{id}` 如何判权

```mermaid
sequenceDiagram
    autonumber
    participant T as 已登录的管理调用方
    participant R as AdminRoot
    participant D as RealmsAdminResource
    participant U as UserResource
    participant P as UserPermissionsV2
    participant I as 管理身份与权限评估器
    T->>R: GET /admin/realms/acme/users/{aliceId}，Bearer Token
    R->>R: authenticateRealmAdminRequest() 验证身份、受众和 Scope
    R->>D: getRealmAdmin() 检查管理域与目标域
    D->>U: 解析目标用户 Alice
    U->>P: getUser() 调用 requireView(user)
    P->>I: 检查 manage-users 或 view-users
    alt 已具备适用的管理角色
        I-->>P: 允许查看
    else 未取得全域查看角色
        P->>I: 检查是否可在本域评估 Users 的 view 权限
        I-->>P: 根据 Realm 开关与策略返回结果
    end
    P-->>U: 放行或抛 ForbiddenException
    U-->>T: 本例用户存在，允许返回 200，否则 403
```

### 2.1 先证明调用者是谁

[AdminRoot.authenticateRealmAdminRequest()](../../services/src/main/java/org/keycloak/services/resources/admin/AdminRoot.java#L192) 使用 Bearer Token 认证，在本基线 [audienceCheckEnabled 默认 true](../../services/src/main/java/org/keycloak/services/resources/admin/AdminRoot.java#L361) 时还会核对管理受众和 `kc-admin-api` Scope。
受众由 [AdminApiAudienceMapper.getAdminApiAudience()](../../services/src/main/java/org/keycloak/protocol/oidc/mappers/AdminApiAudienceMapper.java#L58) 按签发域的管理 API URL 构造，例如本地 `acme` 管理令牌对应 `http://127.0.0.1:{port}/admin/realms/acme`。
跨域管理时签发域可以是 `master`，受众校验与之后选择目标域的管理角色容器是两个步骤。

### 2.2 再确定应该检查哪个管理客户端

[RealmsAdminResource.getRealmAdmin()](../../services/src/main/java/org/keycloak/services/resources/admin/RealmsAdminResource.java#L220) 先解析目标域，普通业务 Realm 的管理员不能直接切换到其他业务域。
[MgmtPermissions.hasOneAdminRole()](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/MgmtPermissions.java#L169) 根据身份来源选择角色容器：

| 身份签发域 | 要操作的域 | 检查位置 |
| --- | --- | --- |
| `master` | `master` | `master` 中的 `master-realm` |
| `master` | `acme` | `master` 中的 `acme-realm` |
| `acme` | `acme` | `acme` 中的 `realm-management` |
| `acme` | `another` | 非管理域且不属于目标域，不能靠同名角色跨域 |

[KeycloakIdentity.hasClientRole()](../../services/src/main/java/org/keycloak/authorization/common/KeycloakIdentity.java#L339) 在持有用户模型时检查角色关系，并考虑发起客户端的范围和相关令牌声明，不能只靠解码 JWT 后在文本中搜索 `admin`。

### 2.3 最后检查具体操作与对象

[AdminPermissions.evaluator()](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/AdminPermissions.java#L40) 按服务器特性选择 `MgmtPermissionsV2` 或旧实现；当前默认 V2 与某个 Realm 的 `adminPermissionsEnabled` 是两个独立条件。
[UserResource.getUser()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L370) 调用 `requireView(user)`，[UserPermissionsV2.canView()](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/UserPermissionsV2.java#L61) 优先检查 `manage-users` 或 `view-users`，再考虑细粒度 `view`。
[FineGrainedAdminPermissionEvaluator](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/FineGrainedAdminPermissionEvaluator.java#L89) 会检查是否为同域管理员、Realm 是否开启细粒度权限以及资源服务器是否存在。
因此不能期望用一条狭窄的 FGAP 允许规则自动缩小已经通过广泛管理角色得到的权限。

## 3. 用五种身份调用同样的四个接口

以下结果来自本机构建的真实服务端，五个测试账号均有普通默认角色，另外只授予表中指定的一个 `realm-management` 角色，Realm 级 FGAP 未启用。
所有请求都有有效 `acme` 令牌，目标 Alice 存在，创建请求使用互不冲突的新名字。

| 额外角色 | 精确搜索 Alice | Alice 详情 | 新建用户 | 管理 REST 新建客户端 |
| --- | --- | --- | --- | --- |
| 无 | 403 | 403 | 403 | 403 |
| `query-users` | **200，0 条** | 403 | 403 | 403 |
| `view-users` | 200，1 条 | 200 | 403 | 403 |
| `manage-users` | 200，1 条 | 200 | 201 | 403 |
| `create-client` | 403 | 403 | 403 | **403** |

查询入口 [UsersResource.getUsers()](../../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L286) 先要求 `requireQuery()`，后续会按可见性筛选用户；在本例关闭 Realm 级 FGAP 的路径上可看到[逐个 canView 过滤](../../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L573)。
因此 `query-users` 能通过查询入口，但对 Alice 没有查看权，搜索返回空数组并不表示 Alice 不存在。
`create-client` 在[客户端动态注册认证](../../services/src/main/java/org/keycloak/services/clientregistration/ClientRegistrationAuth.java#L170)中被识别，但 [ClientsResource.createClientModel()](../../services/src/main/java/org/keycloak/services/resources/admin/ClientsResource.java#L221) 调用的是 `auth.clients().requireManage()`，不能把不同协议入口的检查合并。

### 3.1 其他高频操作的断点

| HTTP 操作 | 关键检查与注意事项 |
| --- | --- |
| `POST /admin/realms` | [canCreateRealm()](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/MgmtPermissions.java#L430) 要求管理域身份及 `create-realm`，业务域 `realm-admin` 不等价 |
| `POST /admin/realms/acme/users` | [createUser()](../../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L143) 校验管理能力，若指定组或凭据还有相应检查 |
| `PUT /admin/realms/acme/users/{id}/reset-password` | [requireResetPassword](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L928) → [canResetPassword()](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/UserPermissionsV2.java#L182)，区分 `reset-password`、`manage` 和管理角色 |
| `PUT /admin/realms/acme/users/{id}/groups/{groupId}` | [joinGroup()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1360) 同时涉及用户成员关系和目标组管理能力，管理组还有额外限制 |
| `POST /admin/realms/acme/users/{id}/role-mappings/realm` | [addRealmRoleMappings()](../../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L281) 检查可管理目标、角色 ID 与名称匹配、是否可映射该角色 |
| `POST /admin/realms/acme/users/{id}/impersonation` | [canImpersonate()](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/UserPermissionsV2.java#L125) 有专门的模拟权限及目标权限层级判断，不由 `manage-users` 一概替代 |
| `GET /admin/realms/acme/groups` | [GroupsResource.getGroups()](../../services/src/main/java/org/keycloak/services/resources/admin/GroupsResource.java#L94) 检查列表访问，具体组查看还要经过 [GroupPermissionsV2](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/GroupPermissionsV2.java#L41) |
| `PUT /admin/realms/acme/default-groups/{groupId}` | [addDefaultGroup()](../../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1272) 检查 `manage-realm`，不是普通组成员管理接口 |

[RolePermissionsV2.canMapRole()](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/RolePermissionsV2.java#L52) 会检查受保护的管理角色和包含管理角色的复合角色，不能把 `manage-users` 解释成能任意分配 `realm-admin`。

<a id="fgap"></a>

## 4. 开启细粒度管理权限后多出什么

新建空白 `acme` 时，服务器特性 [ADMIN_FINE_GRAINED_AUTHZ_V2](../../common/src/main/java/org/keycloak/common/Profile.java#L70) 默认可用，但 [RealmAdapter.isAdminPermissionsEnabled()](../../model/jpa/src/main/java/org/keycloak/models/jpa/RealmAdapter.java#L1317) 缺省返回 `false`。
通过 Realm 设置开启后，JPA 路径通过 [JpaClientProviderFactory.postInit()](../../model/jpa/src/main/java/org/keycloak/models/jpa/JpaClientProviderFactory.java#L75) 注册的监听器调用 [AdminPermissionsSchema.init()](../../server-spi-private/src/main/java/org/keycloak/authorization/fgap/AdminPermissionsSchema.java#L528)。
新建时若明确传入相应开关，另有 [RealmManager 导入路径](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L664)。

| [资源类型](../../server-spi-private/src/main/java/org/keycloak/authorization/fgap/AdminPermissionsSchema.java#L155) | 该类型声明的操作 Scope |
| --- | --- |
| `Users` | `manage`、`view`、`impersonate`、`delegate`、`map-roles`、`manage-group-membership`、`reset-password` |
| `Groups` | `manage`、`view`、`manage-membership`、`manage-membership-of-members`、`manage-members`、`view-members`、`impersonate-members`、`delegate-members` |
| `Clients` | `manage`、`view`、`map-roles`、`map-roles-client-scope`、`map-roles-composite` |
| `Roles` | `map-role`、`map-role-client-scope`、`map-role-composite` |
| `Organizations` | `manage`、`view` |

本次开启后实测 `admin-permissions` 有 5 个资源类型对应的资源、18 个去重 Scope、0 条 Policy、0 条 Permission、0 个客户端角色。
一次性建好资源与操作词表，是为了将来定义授权规则，不表示已经给帮助台或普通用户授予能力。
另一个隔离域关闭开关后客户端仍保留，应检查 `adminPermissionsEnabled` 的实际值，而不是仅检查是否存在同名客户端。

## 5. 业务应用的权限不是管理员权限

假设业务仅要求 Alice 读取订单，可在自建 `orders-api` 下定义 `orders.read` 并映射给业务组，再为调用客户端配置合适的范围和 Token Mapper。
[TokenManager.getAccess()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L601) 展开用户直接、组及组合角色，未启用 Full Scope 时再和有效角色范围求交；是否输出到指定 Token 还取决于映射器和令牌类型。
业务 API 仍应验证令牌、目标受众、租户边界和具体订单归属，不能把 `realm-management:view-users` 当作订单读取权限。

如果改用 Authorization Services，资源、Scope、Policy、Permission 和执行点是另一组概念，见 [UMA 流程](../application-flows/53-uma.md)与[业务授权领域](../business-domains/02-authorization.md)。
本次通过管理 REST 创建开启服务账号和授权服务的 `orders-api` 后，关联服务账号有 `uma_protection`，但该客户端的资源、Scope、Policy 与 Permission 查询均为空，不能把其他版本或管理 UI 提供的演示对象当成该创建路径的默认值。

测试入口：[管理受众和 Scope](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/rbac/AdminApiAudienceTest.java#L113)、[普通管理角色的映射限制](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/rbac/RealmAdminAccessTest.java#L600)、[用户可见性过滤](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/fgap/FineGrainedPermissionsUsersTest.java#L109)。
