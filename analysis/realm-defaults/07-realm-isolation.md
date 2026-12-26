# 07｜`master` 管理域与 `acme` 业务域：用户隔离、跨域委派和最小权限

[默认对象总览](README.md) · [内置客户端](02-clients.md) · [角色字典](04-roles.md) · [权限评估](05-permissions.md) · [多租户选型](../business-domains/08-multi-tenancy.md)

**把员工和业务应用放在 `acme`，把需要跨域运维的身份放在 `master`，再按目标域和操作分别授权。**
`master` 是一个有特殊管理能力的 Realm，不是所有业务域共享的用户目录；`acme` 只是本文创建的普通业务 Realm，不是产品内置的固定名称。
普通 `master` 用户不能因为登录了管理域就读取 `acme` 的用户，而拥有 `master` 全局 `admin` 的管理员可以管理所有业务域。
如果要求连平台超级管理员也不能管理客户身份，单实例内拆分 Realm 不够，需要单独设计独立部署和运维信任边界。

[实测矩阵](#matrix) · [登录和数据隔离](#identity) · [两条管理授权路径](#delegation) · [管理请求源码](#source) · [按部门限制用户权限](#fgap) · [业务 API 隔离](#business) · [验收与撤权](#verify)

<a id="matrix"></a>

## 1. 先看结果：谁能读取或创建哪个域的用户

想象一个 IAM 平台为 Acme 和 Beta 两家公司提供身份服务。
平台值班人员在 `master`，Acme 的员工与本地管理员在 `acme`，Beta 的员工与本地管理员在 `beta`。
`beta` 只用作对照，防止把“只能管 Acme”和“能管所有业务域”误判为相同的授权。

本次在本地临时实例创建三个同名 `alice`，分别由 9 种身份对三个目标域执行下列两项请求，合计 54 次管理请求。

- **读**：`GET /admin/realms/{target}/users/{aliceId}`，使用目标域内确定存在的 Alice 的用户 ID。
- **建**：`POST /admin/realms/{target}/users`，使用唯一用户名创建禁用的测试账号，不设置凭据、组或角色。

表格中 `200 / 201` 表示读取、创建均成功，`200 / 403` 表示只读，`403 / 403` 表示两者均被拒绝。
每个账号保留正常开户的默认角色，表中仅列额外管理角色，`客户端:角色` 的容器位于**登录域**。

| 登录域 | 测试账号 | 额外角色 | 目标 `master` 读 / 建 | 目标 `acme` 读 / 建 | 目标 `beta` 读 / 建 |
| --- | --- | --- | --- | --- | --- |
| `master` | `probe-admin` | Realm Role `admin` | 200 / 201 | 200 / 201 | 200 / 201 |
| `master` | `alice` | 无 | 403 / 403 | 403 / 403 | 403 / 403 |
| `master` | `master-reader` | `master-realm:view-users` | 200 / 403 | 403 / 403 | 403 / 403 |
| `master` | `support` | `acme-realm:view-users` | 403 / 403 | **200 / 403** | 403 / 403 |
| `master` | `ops` | `acme-realm:manage-users` | 403 / 403 | **200 / 201** | 403 / 403 |
| `acme` | `alice` | 无 | 403 / 403 | 403 / 403 | 403 / 403 |
| `acme` | `acme-reader` | `realm-management:view-users` | 403 / 403 | **200 / 403** | 403 / 403 |
| `acme` | `acme-owner` | `realm-management:realm-admin` | 403 / 403 | **200 / 201** | 403 / 403 |
| `beta` | `beta-owner` | `realm-management:realm-admin` | 403 / 403 | 403 / 403 | 200 / 201 |

表中 `support` 与 `acme-reader` 对这两项操作的结果相同，但一个由平台管理凭据与任职关系，另一个由客户域管理。
`ops` 与 `acme-owner` 都能新建用户，也不代表权限相同：后者还拥有本域广泛的客户端、身份源、事件和 Realm 配置权限。
`master` 中创建普通 `alice` 只是对照实验，[官方建议](../../docs/guides/server-admin/partials/configuring-realms/master.adoc#L5)只用 `master` 创建和管理其他 Realm。

<a id="identity"></a>

## 2. 登录域决定“你是谁”，不是“你能管理谁”

### 2.1 相同域名、三组独立入口

| 目的 | `master` | `acme` |
| --- | --- | --- |
| 管理控制台入口 | `/admin/master/console/` | `/admin/acme/console/` |
| OIDC 发行者 `iss` | `https://auth.example.com/realms/master` | `https://auth.example.com/realms/acme` |
| OIDC 配置发现 | `GET /realms/master/.well-known/openid-configuration` | `GET /realms/acme/.well-known/openid-configuration` |
| 浏览器授权 | `GET /realms/master/protocol/openid-connect/auth` | `GET /realms/acme/protocol/openid-connect/auth` |
| 获取令牌 | `POST /realms/master/protocol/openid-connect/token` | `POST /realms/acme/protocol/openid-connect/token` |
| 本域账户中心 | `/realms/master/account/` | `/realms/acme/account/` |
| 管理目标用户的 API | `/admin/realms/master/users` | `/admin/realms/acme/users` |

前三类路径中，管理控制台选择登录入口，OIDC 端点选择身份域，而 `/admin/realms/{target}` 选择正在被管理的资源域。
例如平台支持人员先在 `master` 认证，再调用 `GET /admin/realms/acme/users/{id}`，不需要在 `acme` 再创建一份支持人员账号。

[RealmsResource.resolveRealmAndUpdateSession()](../../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L184) 从认证路径解析 Realm 并写入本次请求的上下文，[OIDCWellKnownProvider](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCWellKnownProvider.java#L116) 用前端地址和 Realm 名生成 issuer。
当前请求使用的 `KeycloakSession` 是工作上下文，不能把它和长期用户登录会话混为一谈，见[会话模型](../11-session-models.md)。

### 2.2 同名 Alice 不等于同一个用户

本次在三个域分别创建 `alice`，用户名和邮箱相同、密码独立生成，得到三个不同的本地用户 ID。
又在三个域分别建立同名测试客户端 `iso-claims`，向各域请求 OIDC ID Token，验证三个 `iss` 分别指向各自域，各自 `sub` 在本例默认映射下等于对应本地用户 ID，而三个 `aud` 都是 `iso-claims`。

| 校验层 | 当前源码 | 对隔离的意义 |
| --- | --- | --- |
| 按用户名查找 | [JpaUserProvider.getUserByUsername()](../../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProvider.java#L719) 同时绑定 `username` 和 `realmId` | `acme` 中输入 `alice` 不会自动解析成 `master` 的 Alice |
| 数据库唯一性 | [UserEntity](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserEntity.java#L61) 使用 `(REALM_ID, USERNAME)` 与 `(REALM_ID, EMAIL_CONSTRAINT)` | 用户名按域唯一，域内邮箱规则仍受该 Realm 的重复邮箱配置影响 |
| 按用户 ID 查找 | [JpaUserProvider.getUserById()](../../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProvider.java#L712) 取实体后校验所属 Realm | 知道另一个域的 UUID 并不意味着可以通过本域读取该用户 |
| 缓存命中 | [UserCacheSession.getUserById()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/UserCacheSession.java#L220) 和[缓存域检查](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/UserCacheSession.java#L395) | 请求上下文和缓存都需要保留域边界，不能理解成每个域必须部署一套缓存进程 |
| 客户端 | [ClientEntity](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/ClientEntity.java#L54) 约束 `(REALM_ID, CLIENT_ID)` | 不同域可有同名客户端，单看 `aud` 或 `client_id` 不能识别租户 |
| 组与角色 | [GroupEntity](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/GroupEntity.java#L50)、[RoleEntity](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/RoleEntity.java#L47) | 同名组、Realm Role、Client Role 不是全局同一个授权对象，应先定位域，再定位容器 |

业务系统识别 OIDC 主体应使用已验证的 `(iss, sub)`，而不是单独依赖邮箱、用户名或裸 `sub`。
本例 [SubMapper](../../services/src/main/java/org/keycloak/protocol/oidc/mappers/SubMapper.java#L80) 的结果不代表所有客户端都直接暴露数据库 ID，Pairwise Subject 等配置可能改写它，见[用户标识专题](../custom-development/01-user-id-generation.md)。
本次 `admin-cli` 的轻量访问令牌中没有 `sub`，因此身份对照使用单独的 OIDC ID Token，管理请求仍使用管理 Access Token，二者不可互换。

### 2.3 登录会话、凭据与外部身份源

`AUTH_SESSION_ID`、`KEYCLOAK_IDENTITY` 和 `KEYCLOAK_SESSION` 等 [Cookie 定义](../../server-spi-private/src/main/java/org/keycloak/cookie/CookieType.java#L27) 默认使用 [REALM 路径类型](../../server-spi-private/src/main/java/org/keycloak/cookie/CookieType.java#L91)，[CookiePathResolver](../../services/src/main/java/org/keycloak/cookie/CookiePathResolver.java#L17) 用当前 Realm 构造路径。
在默认根路径下，主身份 Cookie 分别以 `/realms/master/` 和 `/realms/acme/` 为路径，登录一个 Realm 不会自动给另一个 Realm 建立相同 SSO 会话。
Cookie Path 只是浏览器发送范围，不是服务端权限边界，后端仍须校验会话与 Realm；[会话读取实现](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanUserSessionProvider.java#L327)也会检查 Realm ID。

两个 Realm 若都连接到同一企业 LDAP 或同一个外部 IdP，可能共享上游口令、停用状态或上游 SSO，用户也可能感觉“没有再次输入密码”。
这不等于两个 Realm 自动共享管理角色，仍需分别核对[联邦映射](../15-user-federation.md)、[首次代理登录和绑定](../application-flows/17-identity-broker.md)、组映射及各自退出策略。
如果目标是隔离管理身份与员工身份，还应分别约束上游目录范围、认证强度和账户恢复渠道，不能只创建两个同名登录页。

<a id="delegation"></a>

## 3. 两条合法的管理授权路径

```mermaid
flowchart TB
    subgraph M[master：管理身份所在域]
        Root[全局管理员] --> Admin[Realm Role: admin]
        Admin --> CR[create-realm]
        Admin --> MM[master-realm 的管理角色]
        Admin --> MA[acme-realm 的管理角色]
        Admin --> MB[beta-realm 的管理角色]
        Support[平台支持 support] --> Read[acme-realm:view-users]
    end
    subgraph A[acme：客户身份所在域]
        Local[客户管理员 acme-owner] --> RA[realm-management:realm-admin]
        Reader[本域只读 acme-reader] --> RV[realm-management:view-users]
        Alice[员工 alice] --> Default[default-roles-acme]
    end
    MM --> MasterUsers[master 用户]
    MB --> BetaUsers[beta 用户]
    MA --> Users[acme 用户]
    Read -->|只读| Users
    RA --> Users
    RV -->|只读| Users
    Default --> Self[本人账户自助]
```

### 3.1 路径 A：平台运维在 `master` 管理被委派的域

当 `acme` 被创建时，[RealmManager.setupMasterAdminManagement()](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L399) 在 `master` 获取或创建 `acme-realm`，再把它关联到目标 Realm 的 `masterAdminClient`。
此客户端是管理角色容器，不是 Acme 的业务登录应用，也没有把 Acme 员工复制进 `master`。
[createMasterAdminManagement()](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L411) 将目标管理角色加入 `master` 的 `admin` 复合角色，[模拟登录角色](../../server-spi-private/src/main/java/org/keycloak/models/ImpersonationConstants.java#L31)另行加入。

**给平台支持人员只读 Acme 用户的配置示例：**

1. 在 `master` 打开 `Users → support → Role mapping → Assign role`，按客户端角色筛选。
2. 选择客户端 **`acme-realm`** 下的 `view-users`，不要选择 `master-realm`，也不要选 Realm Role `admin`。
3. 检查已有直接角色、复合角色、组及父组，没有从其他路径获得 `admin`、`manage-users` 或其他租户管理角色。
4. 让 `support` 从 `/admin/master/console/` 登录，验证 Acme 用户可读、创建用户被拒，`master` 和 `beta` 的用户也不可读。

这是一种全域用户只读授权，并非只读某个部门；其账户与登录策略由平台掌控，Acme 本地管理员不能直接在 `acme` 的用户列表里禁用这个 `master` 用户。
如果确实需要同时服务 Beta，再独立授予 `beta-realm` 下必要的角色，不能把全局 `admin` 当成批量授权的快捷方式。

### 3.2 路径 B：客户在 `acme` 内管理自己的用户

[RealmManager.setupRealmAdminManagement()](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L457) 对管理域直接返回，只在业务域建立 `realm-management` 和本域复合角色 `realm-admin`。

1. 在 `acme` 创建 `acme-reader`，选择 `Users → acme-reader → Role mapping → Assign role`。
2. 选择 **`realm-management`** 客户端下的 `view-users`，需要读写整个域的用户时再评估 `manage-users`。
3. 用户从 `/admin/acme/console/` 登录，身份、MFA、会话和离职停用都归 `acme` 管理，不必在 `master` 建第二个账户。
4. 只有明确需要整个业务域管理权时，才授予 `realm-management:realm-admin`，它不具备其他域的管理入口资格。

`realm-admin` 允许修改本域重要的认证及客户端配置，不能因为它不能跨域就把它发给所有客户客服。
对于共享 IAM 平台，若不希望租户管理员修改受托管的身份源、应用密钥或登录安全设置，应只授予必要角色，或通过受限的自研管理门户提供操作。

### 3.3 REST 自动化：授权路径里的 Realm 是谁的

给一个主体分配客户端角色时，URL 中的 `{source}` 是**被授予角色的用户和角色容器所在域**；该主体之后管理用户时 URL 中才是 `{target}`。
以下步骤要求由有权映射该角色的现有管理员执行，每次按名称精确匹配并核对返回的内部 ID。

| 步骤 | 管理 REST 调用 | 本例 `support` 的值 |
| --- | --- | --- |
| 1. 查用户 | `GET /admin/realms/{source}/users?username=support&exact=true` | `source=master`，取得 `support` 的用户 ID |
| 2. 查角色容器 | `GET /admin/realms/{source}/clients?clientId=acme-realm` | `source=master`，取得 `acme-realm` 内部 UUID |
| 3. 查角色 | `GET /admin/realms/{source}/clients/{clientUuid}/roles/view-users` | 取得角色表示，核对 `id`、`name` 与容器 |
| 4. 直接授予 | `POST /admin/realms/{source}/users/{userId}/role-mappings/clients/{clientUuid}` | 请求体为上一步角色表示组成的数组，处理入口 [addClientRoleMapping()](../../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L175) |
| 5. 验证 | `GET /admin/realms/{target}/users/{aliceId}` | 换成 `support` 自己的新令牌，`target=acme`，`aliceId` 取自 `acme` |
| 6. 撤销直接映射 | `DELETE /admin/realms/{source}/users/{userId}/role-mappings/clients/{clientUuid}` | 指定同一角色数组，处理入口 [deleteClientRoleMapping()](../../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L210) |

给本域 `acme-reader` 授权时，前四步改用 `source=acme`、用户名 `acme-reader` 和 `clientId=realm-management`，第 5 步仍访问 `target=acme`。
若权限来自组，应修改授予来源并重新检查有效角色，删除用户的直接映射不会取消其他路径的继承。

<a id="source"></a>

## 4. 源码如何把登录域、目标域和目标用户串起来

```mermaid
sequenceDiagram
    autonumber
    participant S as 平台支持 support
    participant T as master Token 端点
    participant R as AdminRoot
    participant A as RealmsAdminResource
    participant U as 用户资源与存储
    participant P as MgmtPermissions 与用户权限评估器
    S->>T: POST /realms/master/protocol/openid-connect/token
    T-->>S: 管理 Access Token，iss 属于 master
    S->>R: GET /admin/realms/acme/users/{aliceId}
    R->>R: authenticateRealmAdminRequest() 验证 master 身份及管理受众
    R->>A: getRealmAdmin() 解析目标 acme
    alt 非管理域身份且目标不是本域
        A-->>S: 403，不进入目标用户查询
    else master 身份或同域身份
        A->>U: 使用 acme 上下文查找 aliceId
        U->>P: getUser() 要求 requireView(user)
        P->>P: 按登录域选择管理角色容器
        alt 具备 acme-realm 的 view-users
            P-->>U: 允许查看目标用户
            U-->>S: 200，acme 的 Alice
        else 没有适用权限
            P-->>S: 403
        end
    end
```

### 4.1 同一请求先后使用两个 Realm

| 断点 | 本例看什么 | 阻止哪种混淆 |
| --- | --- | --- |
| [AdminRoot.authenticateRealmAdminRequest()](../../services/src/main/java/org/keycloak/services/resources/admin/AdminRoot.java#L192) | 从 `iss` 定位候选签发域，在该域中验证 Bearer Token，再生成 `AdminAuth` | 读取未验证的 `iss` 只是选择验证上下文，不是直接信任令牌内容 |
| [RealmsAdminResource.getRealmAdmin()](../../services/src/main/java/org/keycloak/services/resources/admin/RealmsAdminResource.java#L220) | `auth.getRealm()` 保留 `master`；路径解析得到 `acme`，通过域检查后将目标写入当前上下文 | 不能将 `session.getContext().getRealm()` 一律视为最初登录域 |
| [MgmtPermissions 构造器](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/MgmtPermissions.java#L89) | `adminsRealm` 保存调用者来源，`realm` 是被管理对象所在域 | 即使换了上下文，仍保留并再次检查来源与目标关系 |
| [UsersResource.user()](../../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L235) | 以 `realm=acme` 和路径中的 ID 读取用户 | 即便管理员有权查看两个 Realm，也不能让 `acme` 的 URL 返回 `master` 用户 |
| [UserResource.getUser()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L370) | 对找到的用户执行 `requireView(user)` | 找到一条用户记录不等于能将它返回给调用方 |
| [MgmtPermissions.hasOneAdminRoleUnfiltered()](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/MgmtPermissions.java#L174) | 来源是管理域时用 `realm.getMasterAdminClient()`，同业务域用 `realm-management`，其余返回 `false` | `master-realm:view-users`、`acme-realm:view-users` 和 `realm-management:view-users` 不能混用 |
| [KeycloakIdentity.hasClientRole()](../../services/src/main/java/org/keycloak/authorization/common/KeycloakIdentity.java#L339) | 有用户模型时核对实际角色关系与请求客户端有效范围 | 不能通过给 JWT 拼接同名字符串，或仅凭客户端启用 Full Scope 就取得用户原本没有的管理权限 |

本版本默认要求管理令牌具备 `kc-admin-api` Scope 和相应管理受众，内置 `admin-cli`、`security-admin-console` 已默认关联该 Scope，见[管理 API 令牌要求](../../docs/guides/server-admin/partials/realm-access/admin-api-audience.adoc#L5)。
例如 `support` 使用 `master` 签发的管理令牌时，`aud` 对应 `/admin/realms/master`，但有权操作的具体目标仍由 `acme-realm` 等角色决定。
这与业务 API 验证 `aud=orders-api` 的规则不是同一件事，不应给普通业务客户端普遍追加管理 API Scope。

### 4.2 为什么有时是 401、403、404 或空数组

| 现象 | 本例中的解释 | 下一步排查 |
| --- | --- | --- |
| 401 | 令牌缺失、无效，或未满足管理受众与 Scope 校验 | 先核对签发域、令牌类型、有效期和管理客户端配置 |
| 403 | 身份有效，但非管理域跨域请求或缺少该对象的操作权限 | 确认来源域、目标域、角色容器及是否有适用策略 |
| 404 | 有查询权，但当前目标 Realm 中不存在该用户 ID | 核对用户 ID 是否从另一个 Realm 拿来，不要自动退回全局查询 |
| `200 []` | 列表入口允许，但没有匹配且可见的用户 | 比较 `query-users`、`view-users` 与细粒度过滤，不能直接断言全域不存在此用户 |

本次让 `acme-owner` 和撤权前的 `master/support` 都访问 `GET /admin/realms/acme/users/{masterAliceId}`，两次均为 404。
[UsersResource](../../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L246) 还会依据 `canQuery()` 决定找不到目标时返回 404 还是 403，不能把错误码当成用户是否存在的通用判断器。

<a id="fgap"></a>

## 5. 域内进一步隔离：只让东区客服查看东区员工

**需要按部门限制时，优先在 `acme` 建本地委派管理员，而不是给 `master` 账号授予 `acme-realm:view-users` 再尝试缩小权限。**
对于本文的 Admin REST 路径，[isAdminSameRealm()](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/MgmtPermissions.java#L211) 对比来源与目标，[FineGrainedAdminPermissionEvaluator](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/FineGrainedAdminPermissionEvaluator.java#L89) 在非同域时不会继续按本域细粒度策略授权。
[UserPermissionsV2.canView()](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/UserPermissionsV2.java#L61) 对适用的 `view-users`、`manage-users` 直接放行，细粒度权限不能作为已授全域查看权之上的通用收窄层。

### 5.1 可复核的配置步骤

1. 在 `acme` 创建普通组 `/east`，把 Alice 加入，将 Bob 留在组外，确认二人的其他组与父组不会带来附加授权。
2. 创建独立客服账号 `east-helper`，初始只授予 `realm-management:query-users`，不要授予 `view-users`、`manage-users`、`realm-admin`，也不要从上级组继承这些角色。
3. 在 `Realm settings → Admin Permissions` 打开开关并保存，进入 `Permissions`，参见[官方开启步骤](../../docs/guides/server-admin/partials/realm-access/fine-grain-v2.adoc#L311)。
4. 创建一条正向 `User` Policy `allow-east-helper`，选择 `east-helper` 作为**操作人**；不要把被查看的员工 Alice 误选为授权主体。
5. 创建 `Groups` 类型 Permission `see-east-members`，选择 `Specific Groups → east`，授权 Scope 只选 `view-members`，关联上一步 Policy，不选所有组。
6. 用客服自己的新令牌验证 Alice 与 Bob 的列表和详情，并验证修改 Alice 被拒绝，不能只检查管理员自己的控制台。

如果还要进入组管理页面，可按实际需要另外评估 `query-groups` 及组对象的 `view`，它们和查看成员的 `view-members` 不是同一权限。
[官方组成员作用域说明](../../docs/guides/server-admin/partials/realm-access/fine-grain-v2.adoc#L161)指出成员类权限会沿组层级影响下级，存在重叠成员、子组或拒绝策略时应增加对应对照用例。

### 5.2 同一客服账号的四轮实测

本次通过 `admin-permissions` 资源服务器的 `policy/user` 与 `permission/scope` 管理接口建立上述配置；每轮重新获取客服令牌。
精确搜索分别使用 `GET /admin/realms/acme/users?username=alice&exact=true` 与 `username=bob`，修改操作是 `PUT /admin/realms/acme/users/{aliceId}`。

| 当前授权 | Alice 详情 | Bob 详情 | 精确搜索条数 Alice / Bob | 修改 Alice |
| --- | ---: | ---: | ---: | ---: |
| 仅 `query-users` | 403 | 403 | 0 / 0 | 403 |
| 再给 `/east` 的 `view-members` | **200** | **403** | **1 / 0** | 403 |
| 保留策略，额外授予 `view-users` | 200 | **200** | 1 / 1 | 403 |
| 移除 `view-users`，保留组级权限 | 200 | **403** | 1 / 0 | 403 |

第二行是目标状态，第三行说明只要另一路获得广泛查看权，Bob 就会变得可见。
若业务只需给指定用户重置密码，应另外评估 `Users:reset-password`，不要用 `manage-users` 代替；[当前实现](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/UserPermissionsV2.java#L182) 在缺少专门重置权限时还可能回退检查 `manage`。
调整成员关系则需分别检查用户侧 `manage-group-membership` 和目标组侧 `manage-membership`，见[官方操作说明](../../docs/guides/server-admin/partials/realm-access/fine-grain-v2.adoc#L102)。

<a id="business"></a>

## 6. 业务权限：能管理 Alice 不等于能读取她的订单

建议把业务应用 `orders-web`、资源服务器 `orders-api` 和角色 `orders.read` 定义在 `acme`，普通员工通过业务组取得该角色。
`acme-realm:view-users` 或 `realm-management:manage-users` 是身份管理权限，不应被业务系统直接翻译成“可以查看订单”。
反过来，持有 `orders-api:orders.read` 也不表示能够查阅 Keycloak 中的全部员工资料。

```mermaid
flowchart TD
    Req[请求 Acme 的订单 API] --> Conf[从受信配置定位租户 acme 及允许的 issuer]
    Conf --> JWT{Access Token 的签名、iss、时效和 aud 是否正确}
    JWT -->|否| Reject[拒绝请求]
    JWT -->|是| Action{是否具有 orders.read 或等效业务授权}
    Action -->|否| Reject
    Action -->|是| Tenant{目标订单是否属于当前租户且满足对象级规则}
    Tenant -->|否| Reject
    Tenant -->|是| OK[返回授权范围内的订单]
```

| 隔离要求 | 应采取的措施 |
| --- | --- |
| 同名业务客户端 | 对目标租户匹配可信 `iss`，再匹配该 API 的 `aud`，不能因 Beta 也叫 `orders-api` 就接受其令牌 |
| 同一员工跨企业任职 | 以 `(iss, sub)` 识别主体，另建受控的自然人关联，不按邮箱自动合并账号和权限 |
| 数据、缓存与异步任务 | 数据库查询、缓存键、消息和审计都带可信租户上下文；不能只在前端隐藏其他租户菜单 |
| 自动化开户 | 每个业务域使用单独的机密客户端和服务账号，仅给必要的管理客户端范围与角色，不在所有客户应用中共享 `master:admin` 凭据 |
| 管理身份的间接影响 | 能管理客户端、凭据、IdP 或映射的人可能改变后续访问资格，敏感操作需独立审计、复核和强认证 |
| 物理或强运营隔离 | 如果不允许共享全局管理员、数据库或密钥运维者，应拆分实例、数据库权限、密钥、备份、网络和运维账号；同一实例中的 Realm 不提供这些独立边界 |

本节为应用与运维设计建议，订单 API 并非本次 Keycloak 实验的一部分。
业务令牌验收见[调用受保护 API](../application-flows/36-api-access.md)，多租户架构比较见[每租户一个 Realm 与共用 Organization](../business-domains/08-multi-tenancy.md)。

<a id="verify"></a>

## 7. 上线检查和撤权

1. 盘点 `master` 中拥有 `admin`、`create-realm`、各 `<realm>-realm` 管理角色的用户、服务账号和组，包含间接组合及父组继承。
2. 分别核对业务域 `realm-management` 的 `realm-admin`、`manage-users`、`view-users` 和 `impersonation`，确认没有通过默认组或默认角色普遍授予。
3. 每个管理员至少验证一项预期允许和一项预期拒绝，同时用另一个业务域做反向验证，确认令牌是这个账号自己的。
4. 撤权时先移除所有授权来源，处理上游目录和映射，按风险关闭会话、处理离线访问与应用缓存，重新获取令牌执行同一组检查。
5. 对跨域支持操作记录登录域、操作主体、发起客户端、目标域、目标用户和动作结果，避免只按 `username` 汇总审计。

本次撤掉 `master/support` 的 `acme-realm:view-users` 直接映射后，重新获取令牌读取原 Acme 用户，结果从 200 变为 403。
该结果不等于所有已签发令牌、业务会话及第三方缓存都已即时失效，旧令牌、刷新和离线会话应另行验证。

### 验证范围与回归测试入口

使用 [06 的本地构建与运行条件](06-verification.md)，新起回环地址上的 `start-dev`、H2 内存库、`cache=local`，没有使用外部客户环境。
本次通过本机 REST 完成同名用户与 ID Token 对照、54 项跨域读写、2 次异域 ID 查询、1 次直接撤权复查以及 4 轮组级权限验证，临时实例在验证后关闭。
实验中的测试客户端及密码方式只用于一次性本地验证，正式浏览器接入使用[授权码与 PKCE](../application-flows/03-web-code.md)。
未实测浏览器跨域登录、外部目录、旧令牌即时撤销或业务数据库隔离；以下仓库测试为源码阅读入口，没有计入本轮已执行的 REST 检查。

| 验证主题 | 测试入口 |
| --- | --- |
| `master` 身份获授某个业务域管理角色前后的差别 | [RealmAdminMasterRealmTest.testAccessIfRoleGrantedInMasterRealmClient()](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/rbac/RealmAdminMasterRealmTest.java#L26) |
| 在错误 Realm 使用另一个域的用户 ID | [CrossRealmPermissionsTest.users()](../../tests/base/src/test/java/org/keycloak/tests/admin/CrossRealmPermissionsTest.java#L54) |
| 已缓存的管理域用户不能通过本域读回 | [CrossRealmCacheIsolationTest.testCannotReadMasterUserThroughOwnRealm()](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/rbac/CrossRealmCacheIsolationTest.java#L60) |
| 管理客户端受众和 Scope | [AdminApiAudienceTest](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/rbac/AdminApiAudienceTest.java#L54) |
| 委派权限下的列表和计数 | [FineGrainedPermissionsUsersTest](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/fgap/FineGrainedPermissionsUsersTest.java#L45) |
