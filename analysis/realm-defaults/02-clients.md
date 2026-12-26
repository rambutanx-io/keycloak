# 02｜内置 Client ID 与 Client Scope 逐项对照

[专题总览](README.md) · [用户与服务账号](01-users.md) · [角色字典](04-roles.md) · [权限判断](05-permissions.md) · [运行验证](06-verification.md)

**本次空库的 `master` 与新建的 `acme` 各有 6 个初始客户端，5 个同名，第 6 个不同。**
在创建 `acme` 的同时，`master` 还多出一个 `acme-realm`，所以后来看见 `master` 有 7 个客户端也是正确的。

## 1. 按 Client ID 盘点

| `clientId` | 初始 `master` | 初始 `acme` | 主要消费者与用途 | 角色定义数 |
| --- | --- | --- | --- | ---: |
| `account` | 有 | 有 | 账户服务、自助操作的角色容器，也可供部分内部系统流程使用 | 8 |
| `account-console` | 有 | 有 | 浏览器账户控制台前端，通过授权码和 PKCE 访问账户服务 | 0 |
| `admin-cli` | 有 | 有 | 管理 CLI 和管理客户端的内置公共客户端，不是管理员用户 | 0 |
| `broker` | 有 | 有 | 身份代理 API v1 的角色容器，定义 `read-token` | 1 |
| `security-admin-console` | 有 | 有 | 管理控制台的浏览器 OIDC 客户端 | 0 |
| `master-realm` | 有 | 无 | `master` 身份管理 `master` 本身使用的管理角色容器 | 21 |
| `realm-management` | 无 | 有 | `acme` 本地管理员的角色容器，包含 `realm-admin` | 22 |
| `acme-realm` | 创建 `acme` 后才出现 | 无 | `master` 身份管理 `acme` 时使用的目标域角色容器 | 21 |

这里的 `clientId` 是协议和角色容器中常用的名称，`id` 才是内部主键，`name` 可能只是 `${client_...}` 国际化显示占位符。
[ClientEntity](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/ClientEntity.java#L54) 的唯一性约束是 `(REALM_ID, CLIENT_ID)`，因此两个 Realm 都能有 `account`，但不会指向同一条记录。

### 1.1 查看客户端时应该用哪个 ID

```text
GET /admin/realms/acme/clients?clientId=account
  → 找到 clientId 精确等于 account 的记录，读取 id
GET /admin/realms/acme/clients/{clientUuid}
  → 读取客户端详情与配置
GET /admin/realms/acme/clients/{clientUuid}/roles
  → 读取该客户端拥有的角色定义
GET /admin/realms/acme/users/{userId}/role-mappings/clients/{clientUuid}/composite
  → 读取指定用户对该客户端的有效角色
```

以上是经典 Admin REST `/admin/realms` 路径，不能将 `account` 字符串直接填进要求内部 ID 的路径。
预览版[客户端管理 API v2](../clustering/10-operator-internals.md#client-controller) 使用另一组 URL 和寻址方式，不能混用。

## 2. 默认配置矩阵

下表是本地管理 REST 返回的布尔字段，所有列都取自初始快照，`是` 相当于 `true`。
各客户端均启用、协议均为 `openid-connect`，且本例没有为任何初始客户端开启服务账号。

| 客户端 | Public | Bearer Only | Standard Flow | Direct Access Grants | Full Scope Allowed | 显式 PKCE |
| --- | --- | --- | --- | --- | --- | --- |
| `account` | 是 | 否 | 是 | 否 | 否 | 未指定 |
| `account-console` | 是 | 否 | 是 | 否 | 否 | S256 |
| `admin-cli` | 是 | 否 | 否 | 是 | 是 | 未指定 |
| `broker` | 否 | 是 | 是 | 否 | 否 | 未指定 |
| `security-admin-console` | 是 | 否 | 是 | 否 | 是 | S256 |
| `master-realm` / `realm-management` | 否 | 是 | 是 | 否 | 否 | 未指定 |

**不能只看 `standardFlowEnabled=true` 就认定可以发起浏览器登录。**
[AuthorizationEndpoint](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L317) 和 [TokenEndpoint](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L223) 还会检查 `isBearerOnly()`，因此 `broker` 和管理角色容器不是可直接替代业务登录的客户端。
同样，`fullScopeAllowed=true` 只影响已有角色的范围计算，不会为任意登录用户创造管理权限。

## 3. 客户端是如何建立和使用的

### 3.1 `account` 与 `account-console`

[setupAccountManagement()](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L508) 分别创建这两个公共客户端，本例二者的 Base URL 都是 `/realms/acme/account/`，回调白名单含 `/realms/acme/account/*`。
`account` 持有 `manage-account`、`view-profile` 等角色，`account-console` 则[配置角色范围、Audience Resolve 和 S256](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L555)。
前端在某个 Scope 中允许使用 `account:view-groups`，不等于用户被授予了这个角色，实际用户授权见[账户角色字典](04-roles.md#account)。

### 3.2 `security-admin-console` 与 `admin-cli`

[setupAdminConsole()](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L198) 将管理页面 Base URL 设为 `/admin/{realm}/console/`，注册回调路径和 S256；[setupAdminCli()](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L233) 关闭标准流程、开启 Direct Access Grants。
两者都配置轻量访问令牌，并通过 [setupAdminApiClientScope()](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L253) 关联 `kc-admin-api`，但它们自己没有管理角色定义。
`admin-cli` 的现有兼容配置不意味着新业务应用应收集用户密码，浏览器应用优先使用[授权码与 PKCE](../application-flows/03-web-code.md)，后台服务另建机密客户端并使用[客户端凭据](../application-flows/49-client-credentials.md)。

### 3.3 `broker`

[setupBrokerService()](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L590) 仅在 `IDENTITY_BROKERING_API_V1` 有效时初始化该客户端和 `read-token`。
当前 [Profile](../../common/src/main/java/org/keycloak/common/Profile.java#L206) 的 v1 默认开启且已弃用，v2 默认关闭，不能把本例角色机制无条件套到新版本或不同功能组合。
`broker` 存在不表示已经接入外部身份源，也不表示任何用户都能读取上游 Token，详见[代理令牌流程](../application-flows/70-broker-token.md)。

### 3.4 `realm-management` 与 `<realm>-realm`

```mermaid
flowchart LR
    M[master 的管理身份] --> MM[master 中的 master-realm]
    M --> MA[master 中的 acme-realm]
    A[acme 的管理身份] --> AA[acme 中的 realm-management]
    MM --> XM[管理 master]
    MA --> XA[管理 acme]
    AA --> XA
```

[setupMasterAdminManagement()](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L399) 在管理域查找或创建 `<目标 Realm 名>-realm`，并将其关联到该目标 Realm。
[命名函数](../../server-spi-private/src/main/java/org/keycloak/models/utils/KeycloakModelUtils.java#L679) 直接追加 `-realm`，不要和默认角色名的转小写逻辑混淆。
[setupRealmAdminManagement()](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L457) 对管理域自身直接返回，仅在业务域创建 `realm-management` 和其本域 `realm-admin`。

## 4. 为什么常量表还有别的名字

| 额外 Client ID | 何时出现 | 是否每个新 Realm 都有 |
| --- | --- | --- |
| `admin-permissions` | 开启 Realm 级细粒度管理权限 v2 后由 [AdminPermissionsSchema.init()](../../server-spi-private/src/main/java/org/keycloak/authorization/fgap/AdminPermissionsSchema.java#L528) 初始化 | 否，本次关闭该开关后客户端仍保留，不能反推开关状态 |
| `_system` | [SystemClientUtil.getSystemClient()](../../server-spi-private/src/main/java/org/keycloak/models/utils/SystemClientUtil.java#L44) 优先返回已启用的 `account`，找不到可用 `account` 时才查找或创建回退客户端 | 否，是特定内部操作触发的回退 |
| `temp-admin` 或指定 ID | 显式使用引导管理服务分支，客户端 ID 省略时使用回退值 | 否，与人类临时管理员不是同一个对象 |
| `orders-web`、`orders-api`、`sync` | 管理员、自动化平台或导入配置创建 | 否，均是本知识库中的业务示例 |

[Constants.defaultClients](../../server-spi-private/src/main/java/org/keycloak/models/Constants.java#L50) 包含条件客户端，但不可能静态枚举所有动态的 `<realm>-realm`，因此它不是初始化顺序或运行时数量的事实来源。

<a id="scopes"></a>

## 5. 另外 16 个名字是 Client Scope，不是 Client ID

[DefaultClientScopes.createDefaultClientScopes()](../../server-spi-private/src/main/java/org/keycloak/models/utils/DefaultClientScopes.java#L40) 遍历登录协议工厂，分别由 [OIDC 工厂](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolFactory.java#L414) 与 [SAML 工厂](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocolFactory.java#L138)建立相应定义。
下表合并了本次实际读取的 `/client-scopes`、`/default-default-client-scopes` 和 `/default-optional-client-scopes` 三个结果集。

| 关联方式 | 协议 | 名称 | 数量 |
| --- | --- | --- | ---: |
| Realm 默认分配 | OIDC | `acr`、`basic`、`email`、`profile`、`roles`、`web-origins` | 6 |
| Realm 默认分配 | SAML | `AuthnContextClassRef`、`role_list`、`saml_organization` | 3 |
| Realm 可选分配 | OIDC | `address`、`microprofile-jwt`、`offline_access`、`organization`、`phone` | 5 |
| 按用途关联 | OIDC | `kc-admin-api`、`service_account` | 2 |

一个 OIDC 客户端不会因 Realm 默认列表里还有 SAML 作用域就自动获得全部 9 项，也不能将作用域定义数当作 Token 的 `scope` 字符串项数。
`kc-admin-api` 通过[管理受众映射器](../../services/src/main/java/org/keycloak/protocol/oidc/mappers/AdminApiAudienceMapper.java#L58)加入管理接口的受众，`service_account` 则由[服务账号启用流程](../../services/src/main/java/org/keycloak/services/managers/ClientManager.java#L192)按需关联。
`offline_access` 同时是 Realm Role 和可选 OIDC Client Scope，前者说明身份资格，后者与请求及授权流程有关，详见[离线访问](../application-flows/39-offline.md)。

测试入口：[AdminApiAudienceTest](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/rbac/AdminApiAudienceTest.java#L54)、[InternalClientManagementTest](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/rbac/InternalClientManagementTest.java#L42)、[RealmAdminMasterRealmTest](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/rbac/RealmAdminMasterRealmTest.java#L26)。
