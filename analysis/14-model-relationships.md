# 14｜Keycloak 模型关系图：从 Realm 到一次授权决策

[阅读总览](README.md) · [HTTP 路径](12-http-paths.md) · [内置页面](13-default-pages.md) · [Session 专题](11-session-models.md)

**先分清三件事：Realm 中配置了什么，用户这次登录留下什么，以及应用访问某个资源时如何判断权限。**
本章以 `f6404f22b0` 的服务端模型为基线，先画核心对象，再按领域拆到接口、实体和关键连接表。
图中省略普通标量字段、缓存副本、所有者以外的部分反向引用和第三方 SPI 自定义模型，不是数据库全部表的反向工程。

## 总图：以 Realm 为边界

```mermaid
flowchart TB
    Realm[Realm 管理域] -->|管理| User[User 用户]
    Realm -->|注册| Client[Client 应用]
    Realm -->|定义| Flow[Authentication Flow 认证流程]
    Realm -->|管理| Org[Organization 组织]
    Realm -->|配置| IdP[Identity Provider 外部身份源]
    User -->|加入| Group[Group 组]
    User -->|直接获授| Role[Role 角色]
    Group -->|获授| Role
    Org -->|通过组织组维护成员| Group
    IdP -->|外部身份关联| User
    Client -->|选用| CS[Client Scope 客户端作用域]
    CS -->|携带| Mapper[Protocol Mapper 声明映射器]
    Flow -.->|运行进度| Auth[Authentication Session 认证会话]
    Auth -.->|完成后创建或复用| US[User Session 用户会话]
    User -->|拥有| US
    US -->|挂接| ACS[Authenticated Client Session]
    Client -->|参与| ACS
    Client -->|可启用| RS[Resource Server 资源服务器]
    RS -->|定义| Resource[Resource 资源]
    RS -->|定义| Policy[Policy 授权策略]
    Policy -->|约束| Resource
```

总图实线表示业务关联，虚线表示运行时衔接，均不直接表示外键。
分图使用 Mermaid ER 记法：`||` 恰好一个，`o|` 或 `|o` 零或一个，`o{` 或 `}o` 零到多个。
例如 `USER ||--o{ CREDENTIAL` 表示一个本地用户可以没有或拥有多个凭据，每条凭据属于一个用户。
分图的实体名优先使用表名；会话等运行时分图使用模型名，关系基数描述正常业务状态，不是约束存在性的证明。

| 要回答的问题 | 分图 |
| --- | --- |
| 用户、凭据、服务账号和默认值是什么关系？ | [01 用户与应用](#domain-1) |
| 用户为什么有一个没有直接分配的角色？ | [02 组和角色](#domain-2) |
| 用户拥有角色，为什么令牌里没有？ | [03 作用域、映射器和同意](#domain-3) |
| 登录流程如何嵌套，进度保存在哪里？ | [04 认证定义](#domain-4) · [05 会话](#domain-5) |
| 外部登录、LDAP 用户和组织成员如何关联？ | [06 联邦与代理](#domain-6) · [07 组织](#domain-7) |
| 如何从应用追到资源、策略和票据？ | [08 细粒度授权](#domain-8) |
| 钱包凭证与密码凭据是不是同一组数据？ | [09 可验证凭证](#domain-9) |
| 自动化任务和操作记录如何关联到资源？ | [10 工作流](#domain-10) · [11 审计与投递](#domain-11) |

### 三层代码与三种标识

| 层次 | 用户示例 | 作用 |
| --- | --- | --- |
| API 数据 | [UserRepresentation](../core/src/main/java/org/keycloak/representations/idm/UserRepresentation.java) | 输入、输出或导入导出的字段，可能聚合多种模型 |
| 业务模型 | [UserModel](../server-spi/src/main/java/org/keycloak/models/UserModel.java) | 业务读写接口，可以来自缓存、JPA 或外部用户存储 |
| JPA 实现 | [UserAdapter](../model/jpa/src/main/java/org/keycloak/models/jpa/UserAdapter.java) 和 [UserEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserEntity.java) | 把模型操作映射到持久化数据 |

| 对象 | 在 URL 或协议中常见 | 在内部关联中常见 |
| --- | --- | --- |
| Realm | `/realms/{realm}` 使用 `REALM.NAME` | `REALM.ID` |
| Client | OIDC `client_id` 是 `CLIENT.CLIENT_ID` | 管理 REST 的 `{client-uuid}` 通常是 `CLIENT.ID` |
| 身份提供商 | Broker URL 中的 `provider_alias` 是域内别名 | `IDENTITY_PROVIDER.INTERNAL_ID`；部分模型按 Realm 和别名关联 |

<a id="domain-1"></a>

## 01｜用户、凭据与服务账号

```mermaid
erDiagram
    REALM ||--o{ USER_ENTITY : users
    REALM ||--o{ CLIENT : clients
    REALM ||--o{ REALM_ATTRIBUTE : settings
    USER_ENTITY ||--o{ USER_ATTRIBUTE : attributes
    USER_ENTITY ||--o{ CREDENTIAL : credentials
    USER_ENTITY ||--o{ USER_REQUIRED_ACTION : pendingActions
    CLIENT |o--o| USER_ENTITY : serviceAccount
    CLIENT ||--o{ CLIENT_ATTRIBUTES : attributes
    CLIENT ||--o{ REDIRECT_URIS : callbacks
    CLIENT ||--o{ WEB_ORIGINS : origins
```

[RealmModel](../server-spi/src/main/java/org/keycloak/models/RealmModel.java) 划分用户、应用及配置的作用范围，别把 Realm 看作直接加载所有子对象的 Java 大集合。
读取用户一般通过 `session.users()`，读取客户端通过 `session.clients()` 或 `realm.getClientByClientId()`。

- [UserEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserEntity.java#L95) 以 `REALM_ID` 指定管理域，属性与认证凭据分别在 [UserAttributeEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserAttributeEntity.java) 和 [CredentialEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/CredentialEntity.java) 中。
- [ClientEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/ClientEntity.java#L54) 按 `REALM_ID + CLIENT_ID` 约束应用标识，回调地址和 Web Origin 则是两组独立集合。
- 服务账号是关联到某个客户端的用户，`USER_ENTITY.SERVICE_ACCOUNT_CLIENT_LINK` 保存客户端内部 ID；普通用户和未开启服务账号的客户端都可以没有这条关系。
- [ClientCredentialsGrantType](../services/src/main/java/org/keycloak/protocol/oidc/grants/ClientCredentialsGrantType.java#L63) 展示了服务账号参与签发令牌的过程，不能据此推断存在浏览器 SSO 会话。

<a id="domain-2"></a>

## 02｜组、角色、继承与组合

```mermaid
erDiagram
    REALM ||--o{ KEYCLOAK_GROUP : groups
    KEYCLOAK_GROUP |o--o{ KEYCLOAK_GROUP : parentOf
    USER_ENTITY ||--o{ USER_GROUP_MEMBERSHIP : joins
    KEYCLOAK_GROUP ||--o{ USER_GROUP_MEMBERSHIP : members
    USER_ENTITY ||--o{ USER_ROLE_MAPPING : direct
    KEYCLOAK_ROLE ||--o{ USER_ROLE_MAPPING : grantedToUser
    KEYCLOAK_GROUP ||--o{ GROUP_ROLE_MAPPING : assigned
    KEYCLOAK_ROLE ||--o{ GROUP_ROLE_MAPPING : grantedToGroup
    KEYCLOAK_ROLE ||--o{ COMPOSITE_ROLE : composite
    KEYCLOAK_ROLE ||--o{ COMPOSITE_ROLE : childRole
    CLIENT |o--o{ KEYCLOAK_ROLE : clientRoles
    REALM ||--o{ KEYCLOAK_ROLE : roleNamespace
```

[UserModel](../server-spi/src/main/java/org/keycloak/models/UserModel.java#L33) 与 [GroupModel](../server-spi/src/main/java/org/keycloak/models/GroupModel.java#L31) 都继承 `RoleMapperModel`，因此用户和组都可以获得角色。
[RoleEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/RoleEntity.java#L81) 用 `CLIENT_ROLE` 及 `CLIENT` 区分 Realm 角色与客户端角色，两种角色并不分表存储。

| 要查的关系 | 关联位置 | 解释 |
| --- | --- | --- |
| 用户所属组 | [USER_GROUP_MEMBERSHIP](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserGroupMembershipEntity.java#L48) | `USER_ID + GROUP_ID`，还包含成员类型 |
| 组树 | [GroupAdapter.getParentId](../model/jpa/src/main/java/org/keycloak/models/jpa/GroupAdapter.java#L149) | `PARENT_GROUP` 指向上级，顶级组在该 JPA 实现中使用哨兵值，适配器对外返回 `null` |
| 直接和间接角色 | [USER_ROLE_MAPPING](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserRoleMappingEntity.java)、[GROUP_ROLE_MAPPING](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/GroupRoleMappingEntity.java) | 组授予的角色不必复制到每个用户的直接映射中 |
| 复合角色 | [COMPOSITE_ROLE](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/CompositeRoleEntity.java#L48) | `COMPOSITE` 包含 `CHILD_ROLE`，同一角色可被多个复合角色引用 |

例如 Alice 属于 `研发组`，该组拥有复合角色 `项目成员`，后者包含 `文档只读`。
即便 Alice 的直接角色列表没有 `文档只读`，检查有效角色时仍要沿 [RoleUtils.hasRoleFromGroup](../server-spi/src/main/java/org/keycloak/models/utils/RoleUtils.java#L105) 与 [expandCompositeRoles](../server-spi/src/main/java/org/keycloak/models/utils/RoleUtils.java#L137) 追踪组继承和组合展开。

<a id="domain-3"></a>

## 03｜Client Scope、角色范围、协议映射与同意

```mermaid
erDiagram
    REALM ||--o{ DEFAULT_CLIENT_SCOPE : defaults
    CLIENT_SCOPE ||--o{ DEFAULT_CLIENT_SCOPE : selected
    CLIENT ||--o{ CLIENT_SCOPE_CLIENT : assigned
    CLIENT_SCOPE ||--o{ CLIENT_SCOPE_CLIENT : reusable
    CLIENT ||--o{ SCOPE_MAPPING : directScope
    KEYCLOAK_ROLE ||--o{ SCOPE_MAPPING : allowedRole
    CLIENT_SCOPE ||--o{ CLIENT_SCOPE_ROLE_MAPPING : sharedScope
    KEYCLOAK_ROLE ||--o{ CLIENT_SCOPE_ROLE_MAPPING : allowedRole
    CLIENT |o--o{ PROTOCOL_MAPPER : clientMapper
    CLIENT_SCOPE |o--o{ PROTOCOL_MAPPER : scopeMapper
    USER_ENTITY ||--o{ USER_CONSENT : grants
    CLIENT ||--o{ USER_CONSENT : receives
    USER_CONSENT ||--o{ USER_CONSENT_CLIENT_SCOPE : details
    CLIENT_SCOPE ||--o{ USER_CONSENT_CLIENT_SCOPE : approved
```

这里的 `CLIENT` 指本地注册客户端，外部存储客户端的同意模型另有存储提供商和外部标识字段。
[ClientModel](../server-spi/src/main/java/org/keycloak/models/ClientModel.java#L32) 在 Java 中扩展 `ClientScopeModel`，但持久化的 `CLIENT` 与 `CLIENT_SCOPE` 是两类实体，不是同表继承。

1. [DEFAULT_CLIENT_SCOPE](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/DefaultClientScopeRealmMappingEntity.java) 描述域级的默认分配规则，[CLIENT_SCOPE_CLIENT](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/ClientScopeClientMappingEntity.java#L48) 才是某应用实际关联的作用域，`DEFAULT_SCOPE` 区分默认和可选。
2. [ClientEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/ClientEntity.java#L164) 与 [ClientScopeEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/ClientScopeEntity.java#L78) 分别维护角色范围，影响哪些已授予的角色可以用于该应用，不会给用户新增角色。
3. [ProtocolMapperEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/ProtocolMapperEntity.java#L62) 可挂在客户端或共享作用域上，映射器决定如何把模型信息写入实际声明。
4. 需要用户同意时，再看 [UserConsentEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserConsentEntity.java#L63) 与 [UserConsentClientScopeEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserConsentClientScopeEntity.java#L54)，后者还能记录请求参数。

**排查角色未出现在令牌中**：依次检查用户有效角色、应用的 `Full Scope Allowed` 与角色范围、请求激活的 Client Scope、是否仍有相应同意、映射器是否作用于当前令牌类型。
最终在 [TokenManager.transformAccessToken](../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L937) 核对参与本次签发的映射器。

<a id="domain-4"></a>

## 04｜认证流程定义与必需动作

```mermaid
erDiagram
    REALM ||--o{ AUTHENTICATION_FLOW : defines
    AUTHENTICATION_FLOW ||--o{ AUTHENTICATION_EXECUTION : parentFlow
    AUTHENTICATION_FLOW |o--o{ AUTHENTICATION_EXECUTION : referencedSubflow
    AUTHENTICATOR_CONFIG |o--o{ AUTHENTICATION_EXECUTION : configuration
    CLIENT ||--o{ CLIENT_AUTH_FLOW_BINDINGS : overrides
    AUTHENTICATION_FLOW ||--o{ CLIENT_AUTH_FLOW_BINDINGS : target
    REALM ||--o{ REQUIRED_ACTION_PROVIDER : availableActions
    USER_ENTITY ||--o{ USER_REQUIRED_ACTION : pendingActions
```

[RealmEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/RealmEntity.java#L208) 有浏览器、注册、直接授权、重置凭据等流程绑定，客户端还可覆盖部分绑定。
[AuthenticationFlowResolver.resolveBrowserFlow](../server-spi-private/src/main/java/org/keycloak/models/utils/AuthenticationFlowResolver.java#L36) 展示了实际选取顺序。

[AuthenticationExecutionEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/AuthenticationExecutionEntity.java#L53) 中最容易看反的是两个 Flow 字段：

| 字段 | 意义 |
| --- | --- |
| `FLOW_ID` | 当前执行项所在的父流程，对应 `parentFlow` |
| `AUTH_FLOW_ID` | 该执行项作为子流程入口时引用的目标流程，对应 `flowId` |
| `AUTHENTICATOR`、`AUTH_CONFIG` | 认证器实现 ID 和可选的 [AuthenticatorConfig](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/AuthenticatorConfigEntity.java) 标识 |
| `REQUIREMENT`、`PRIORITY` | 执行要求和排序，不是一次登录的成功或失败状态 |

[REQUIRED_ACTION_PROVIDER](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/RequiredActionProviderEntity.java) 是 Realm 可用的动作定义，[USER_REQUIRED_ACTION](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserRequiredActionEntity.java) 是用户待完成的动作标识。
它们还不同于认证子会话中仅针对当前流程安排的动作，见 [浏览器登录流程](06-browser-flow.md)。

<a id="domain-5"></a>

## 05｜认证会话、用户会话与应用会话

```mermaid
erDiagram
    RealmModel ||--o{ RootAuthenticationSessionModel : holds
    RootAuthenticationSessionModel ||--o{ AuthenticationSessionModel : tabId
    ClientModel ||--o{ AuthenticationSessionModel : loginAttempt
    UserModel |o--o{ AuthenticationSessionModel : identifiedUser
    UserModel ||--o{ UserSessionModel : logins
    UserSessionModel ||--o{ AuthenticatedClientSessionModel : clientUUID
    ClientModel ||--o{ AuthenticatedClientSessionModel : application
```

上半部分记录认证进度，下半部分记录登录结果，中间是 [attachSession](../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1159) 执行的创建或复用操作，不是一条永久外键。
同一浏览器的两个标签页可以有独立认证进度，但成功后复用同一个 SSO 会话，两个不同客户端则各自挂接应用会话。

- `session.authenticationSessions()` 管根认证会话和子会话，JPA 分支使用 [ROOT_AUTH_SESSION](../model/jpa/src/main/java/org/keycloak/authentication/jpa/RootAuthenticationSessionEntity.java#L83) 和 [AUTH_SESSION](../model/jpa/src/main/java/org/keycloak/authentication/jpa/AuthenticationSessionEntity.java#L44)，其他部署也可由 Infinispan 维护。
- `session.sessions()` 管用户与客户端会话，JPA 分支涉及 [OFFLINE_USER_SESSION](../model/jpa/src/main/java/org/keycloak/models/jpa/session/PersistentUserSessionEntity.java#L132) 和 [OFFLINE_CLIENT_SESSION](../model/jpa/src/main/java/org/keycloak/models/jpa/session/PersistentClientSessionEntity.java#L83)，关联时还需区分 `OFFLINE_FLAG`。
- `KeycloakSession` 只管理一次工作，不是图里另一条持久关系，临时用户会话和离线访问的区别见 [Session 专题](11-session-models.md)。

<a id="domain-6"></a>

## 06｜身份代理与用户联邦

```mermaid
erDiagram
    REALM ||--o{ IDENTITY_PROVIDER : upstream
    IDENTITY_PROVIDER ||--o{ IDENTITY_PROVIDER_MAPPER : mapsClaims
    IDENTITY_PROVIDER ||--o{ FEDERATED_IDENTITY : externalAccounts
    USER_ENTITY ||--o{ FEDERATED_IDENTITY : linkedAccounts
    REALM ||--o{ COMPONENT : configures
    COMPONENT ||--o{ COMPONENT_CONFIG : properties
    COMPONENT |o--o{ COMPONENT : parentComponent
    COMPONENT |o--o{ USER_ENTITY : importedFrom
```

| 场景 | 核心关系 | 具体实现 |
| --- | --- | --- |
| 用户使用外部 OIDC 或 SAML 登录 | 本地用户可以关联多个上游身份，链接中记录提供商别名及外部用户标识 | [FederatedIdentityEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/FederatedIdentityEntity.java#L52)、[JpaUserProvider](../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProvider.java#L188) |
| 上游字段映射为本地属性 | `REALM_ID + IDP_ALIAS` 定位域内 IdP，`IDP_MAPPER_NAME` 标识映射器实现 | [IdentityProviderMapperEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/IdentityProviderMapperEntity.java#L49) |
| LDAP 等提供用户存储 | `COMPONENT` 存配置实例，`PROVIDER_TYPE` 是能力类型，`PROVIDER_ID` 指定实现，`PARENT_ID` 可指向父组件或域 | [ComponentEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/ComponentEntity.java#L48)、[UserStorageManager](../model/storage-private/src/main/java/org/keycloak/storage/UserStorageManager.java) |
| 外部用户导入本地 | 本地 `FEDERATION_LINK` 关联存储组件，而非上游登录的 `FEDERATED_IDENTITY` | [UserEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserEntity.java#L121) |

不导入的外部用户也可能通过 [StorageId](../server-spi/src/main/java/org/keycloak/storage/StorageId.java) 寻址，并由 [JpaUserFederatedStorageProvider](../model/jpa/src/main/java/org/keycloak/storage/jpa/JpaUserFederatedStorageProvider.java) 保存补充属性、角色等数据。
因此只查询 `USER_ENTITY` 不等于列出 Keycloak 能解析的所有用户。

<a id="domain-7"></a>

## 07｜组织、成员、域名、IdP 与邀请

```mermaid
erDiagram
    REALM ||--o{ ORG : organizations
    ORG ||--o{ ORG_DOMAIN : domains
    ORG ||--o{ ORG_INVITATION : invites
    ORG ||--o{ ORG_IDENTITY_PROVIDER : links
    IDENTITY_PROVIDER ||--o{ ORG_IDENTITY_PROVIDER : linkedTo
    IDENTITY_PROVIDER |o--o{ ORG_DOMAIN : domainRouting
    ORG |o--o{ KEYCLOAK_GROUP : organizationalGroups
    KEYCLOAK_GROUP ||--o{ USER_GROUP_MEMBERSHIP : memberships
    USER_ENTITY ||--o{ USER_GROUP_MEMBERSHIP : participates
```

[OrganizationModel](../server-spi/src/main/java/org/keycloak/models/OrganizationModel.java) 表达 Realm 内的组织，不是再创建一个子 Realm。
[JPA 组织创建逻辑](../model/jpa/src/main/java/org/keycloak/organization/jpa/JpaOrganizationProvider.java#L135) 建立组织组，`ORG.GROUP_ID` 标识这个锚点；[GroupEntity.ORG_ID](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/GroupEntity.java#L94) 表示组织类型的组归属哪个组织。

- 成员加入最终走 [user.joinGroup(group, metadata)](../model/jpa/src/main/java/org/keycloak/organization/jpa/JpaOrganizationProvider.java#L265)，并记录 `MEMBERSHIP_TYPE`，托管成员还有额外归属限制。
- [组织与 IdP 连接](../model/jpa/src/main/java/org/keycloak/organization/jpa/JpaOrganizationProvider.java#L822) 使用 IdP 的 `INTERNAL_ID`，还记录自动入组与成员类型，这是配置关系，不表示已有用户绑定。
- [组织域名](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/OrganizationDomainEntity.java#L60) 可另选 IdP 做路由，[组织邀请](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/OrganizationInvitationEntity.java#L43) 保存邮箱与过期时间，发出邀请不等于成员已加入。

<a id="domain-8"></a>

## 08｜细粒度授权：资源、操作、策略与票据

```mermaid
erDiagram
    CLIENT ||--o| RESOURCE_SERVER : enables
    RESOURCE_SERVER ||--o{ RESOURCE_SERVER_RESOURCE : protects
    RESOURCE_SERVER ||--o{ RESOURCE_SERVER_SCOPE : actions
    RESOURCE_SERVER ||--o{ RESOURCE_SERVER_POLICY : rules
    RESOURCE_SERVER_RESOURCE }o--o{ RESOURCE_SERVER_SCOPE : RESOURCE_SCOPE
    RESOURCE_SERVER_POLICY }o--o{ RESOURCE_SERVER_RESOURCE : RESOURCE_POLICY
    RESOURCE_SERVER_POLICY }o--o{ RESOURCE_SERVER_SCOPE : SCOPE_POLICY
    RESOURCE_SERVER_POLICY }o--o{ RESOURCE_SERVER_POLICY : ASSOCIATED_POLICY
    RESOURCE_SERVER ||--o{ RESOURCE_SERVER_PERM_TICKET : manages
    RESOURCE_SERVER_RESOURCE ||--o{ RESOURCE_SERVER_PERM_TICKET : target
    RESOURCE_SERVER_SCOPE |o--o{ RESOURCE_SERVER_PERM_TICKET : action
    RESOURCE_SERVER_POLICY |o--o{ RESOURCE_SERVER_PERM_TICKET : linkedPolicy
```

[JPAResourceServerStore.create](../model/jpa/src/main/java/org/keycloak/authorization/jpa/store/JPAResourceServerStore.java#L50) 把客户端内部 ID 赋给资源服务器的 ID，不能用协议中的字符串 `client_id` 直接连接。

| 概念 | 示例 | 定位 |
| --- | --- | --- |
| Resource | 一份发票、一个项目，或一组 URI 对应的资源 | [ResourceEntity](../model/jpa/src/main/java/org/keycloak/authorization/jpa/entities/ResourceEntity.java#L95) |
| Scope | `view`、`approve` 等针对资源的操作 | [ScopeEntity](../model/jpa/src/main/java/org/keycloak/authorization/jpa/entities/ScopeEntity.java#L64) |
| Policy 与 Permission | “财务角色”策略被“允许审批发票”权限引用，权限也是特定类型的策略 | [PolicyEntity](../model/jpa/src/main/java/org/keycloak/authorization/jpa/entities/PolicyEntity.java#L107)、[PermissionService](../services/src/main/java/org/keycloak/authorization/admin/PermissionService.java#L37) |
| Permission Ticket | 针对具体资源的请求或授予记录，范围与关联策略可以为空 | [PermissionTicketEntity](../model/jpa/src/main/java/org/keycloak/authorization/jpa/entities/PermissionTicketEntity.java#L70) |

`RESOURCE_SERVER_SCOPE` 描述资源可执行的操作，`CLIENT_SCOPE` 描述协议请求和令牌映射配置，即使名字相同也不是同一个模型。
从应用请求进入授权服务可继续看 [UMA](standards/uma-grant.md) 和 [AuthZEN](standards/authzen.md)，不要把权限配置本身与运行时授权结果混为一谈。

<a id="domain-9"></a>

## 09｜可验证凭证与签发记录

```mermaid
erDiagram
    USER_ENTITY ||--o{ USER_VER_CREDENTIAL : eligibleCredentials
    CLIENT_SCOPE ||--o{ USER_VER_CREDENTIAL : credentialConfiguration
    USER_VER_CREDENTIAL ||--o{ ISSUED_VER_CREDENTIAL : issuances
    USER_ENTITY ||--o{ ISSUED_VER_CREDENTIAL : subject
    CLIENT ||--o{ ISSUED_VER_CREDENTIAL : requestingClient
```

本地 [USER_VER_CREDENTIAL](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserVerifiableCredentialEntity.java#L18) 对 `USER_ID + CLIENT_SCOPE_ID` 有唯一约束，记录属性与修订信息。
[ISSUED_VER_CREDENTIAL](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/IssuedVerifiableCredentialEntity.java#L33) 另记签发时间、到期时间、客户端与修订版本，通过 `VER_CREDENTIAL_ID` 关联来源。
外部用户另有联邦存储实现；这些记录不等同于验证密码或 OTP 所用的 `CREDENTIAL`，也不是钱包中凭证文件的直接副本。
签发与出示是两个不同角色，分别见 [OID4VCI](standards/oid4vci.md) 和 [OID4VP](standards/oid4vp.md)。

<a id="domain-10"></a>

## 10｜工作流定义、步骤与运行状态

```mermaid
erDiagram
    RealmModel ||--o{ Workflow : configuredIn
    Workflow ||--o{ WorkflowStep : orderedSteps
    Workflow ||--o{ WORKFLOW_STATE : executions
    WorkflowStep |o--o{ WORKFLOW_STATE : scheduledStep
    TargetResource ||--o{ WORKFLOW_STATE : target
```

`TargetResource` 是图中的抽象占位符，表示工作流处理的用户、客户端等资源，并非一张名为 `TARGET_RESOURCE` 的表。
[Workflow.getSteps](../server-spi-private/src/main/java/org/keycloak/models/workflow/Workflow.java#L142) 通过组件父 ID 与 `WorkflowStepProvider` 类型查找步骤，定义和步骤都能落到 `COMPONENT` 体系。
[WORKFLOW_STATE](../model/jpa/src/main/java/org/keycloak/models/workflow/WorkflowStateEntity.java#L31) 用 `EXECUTION_ID` 标记执行，另存 `WORKFLOW_ID`、`RESOURCE_TYPE`、`RESOURCE_ID`、`SCHEDULED_STEP_ID` 与计划时间。
因此工作流处理某个用户时，不应把这里的 `EXECUTION_ID` 与浏览器表单 URL 的认证执行项 ID 连接起来。

<a id="domain-11"></a>

## 11｜用户事件、管理事件与异步投递

```mermaid
flowchart LR
    Login[用户操作] --> E[Event]
    Admin[管理操作] --> A[AdminEvent]
    E --> Store[JpaEventStoreProvider]
    A --> Store
    Store --> ET[EVENT_ENTITY]
    Store --> AT[ADMIN_EVENT_ENTITY]
    E -.-> Listener[启用的 SSF 事件监听器]
    A -.-> Listener
    Listener --> SET[Security Event Token]
    SET -.-> Queue[OUTBOX_ENTRY 投递队列]
```

[用户事件](../model/jpa/src/main/java/org/keycloak/events/jpa/EventEntity.java#L44) 可包含域、客户端、用户和会话标识；[管理事件](../model/jpa/src/main/java/org/keycloak/events/jpa/AdminEventEntity.java#L41) 分开记录被操作的目标域和管理员认证所在域。
在 [EventBuilder.client(ClientModel)](../server-spi-private/src/main/java/org/keycloak/events/EventBuilder.java#L129) 中，写入的是 `client.getClientId()` 而非内部 UUID，这也说明名字叫 `CLIENT_ID` 的列不总能直接相连。
启用 [SSF](standards/ssf.md) 后，符合条件的操作可经 [SsfTransmitterEventListener](../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/event/SsfTransmitterEventListener.java) 生成安全事件；[OutboxEntryEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/OutboxEntryEntity.java#L273) 用记录种类、所有者、状态和尝试次数描述待投递数据。
事件存储和监听器投递是不同职责，不存在每条审计记录必须对应一条队列记录的关系。

## 回到数据库：哪些边有外键证据？

图中的关联不自动等于 SQL 外键，`@JoinColumn` 描述 JPA 映射，最终约束要沿 [主变更日志](../model/jpa/src/main/resources/META-INF/jpa-changelog-master.xml) 和 [授权变更日志](../model/jpa/src/main/resources/META-INF/jpa-changelog-authz-master.xml) 检查增加、删除和重建记录。

| 关系 | 迁移或实现证据 | 结论 |
| --- | --- | --- |
| `COMPOSITE_ROLE` → `KEYCLOAK_ROLE` | [COMPOSITE](../model/jpa/src/main/resources/META-INF/jpa-changelog-1.0.0.Final.xml#L427)、[CHILD_ROLE](../model/jpa/src/main/resources/META-INF/jpa-changelog-1.0.0.Final.xml#L432) | 两端都有明确建外键记录 |
| `AUTHENTICATION_EXECUTION.FLOW_ID` → `AUTHENTICATION_FLOW.ID` | [认证流程迁移](../model/jpa/src/main/resources/META-INF/jpa-changelog-1.3.0.xml#L190) | 父流程有外键证据，不能据此把 `AUTH_FLOW_ID` 当成同一列 |
| `ORG_IDENTITY_PROVIDER` → 组织、IdP | [组织关联迁移](../model/jpa/src/main/resources/META-INF/jpa-changelog-26.8.0.xml#L358) | 复合主键，两条外键使用组织 ID 和 IdP 内部 ID |
| `CLIENT_SCOPE_CLIENT` → 客户端、作用域 | [早期建立](../model/jpa/src/main/resources/META-INF/jpa-changelog-4.0.0.xml#L171)，[后续移除](../model/jpa/src/main/resources/META-INF/jpa-changelog-13.0.0.xml#L47) | 逻辑多对多仍在，不能拿早期 DDL 断言当前外键存在 |
| 根认证会话 → 用户会话 | [登录挂接逻辑](../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1200) | 可能复用相同 ID，仍是生命周期不同的对象 |

分析具体部署时，先用本图找到业务关联，再按所选存储 Provider、迁移版本及数据库实际约束核实物理关系。
