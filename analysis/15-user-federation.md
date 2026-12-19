# 15｜User Federation：从接入 LDAP / AD 到应用授权

[源码阅读总览](README.md) · [会话模型](11-session-models.md) · [HTTP 路径](12-http-paths.md#routes-20) · [控制台页面](13-default-pages.md#admin) · [模型关系](14-model-relationships.md#domain-6)

**用户联邦解决的是“Keycloak 到哪里找用户、由谁验证凭据、从哪里读成员关系”，并不直接决定“这个用户能否读取某笔订单”。**
外部目录可以提供身份和组，Keycloak 把这些数据映射为用户、组与角色，并向应用签发令牌或断言；业务 API 仍要验证令牌并执行授权规则。

本篇基于当前仓库 `d2a25af645`，以只读 LDAP/AD、浏览器 OIDC 授权码流程和独立业务 API 为主线。
文中的域名、目录条目、用户和业务权限都是示例，不是 Keycloak 内置数据。

| 想解决的问题 | 阅读位置 |
| --- | --- |
| 该用用户联邦、身份代理还是 SCIM？ | [一、职责与选型](#selection) |
| 如何配通 LDAP 或 AD？ | [二、配置提供商](#configuration) |
| LDAP 组如何变成应用角色？ | [三、组和角色映射](#mapping) |
| 客户端和 API 各自如何配置？ | [四、应用授权](#authorization) |
| 保存配置、查人、验密、发令牌时实际调用谁？ | [五、源码流程](#runtime) |
| 同步、改密、离职和撤权何时生效？ | [六、生命周期](#lifecycle) |
| 如何验收和定位故障？ | [七、验收与测试](#verification) |
| 自研用户库怎么接？ | [八、User Storage SPI](#spi) |

<a id="selection"></a>

## 一、职责与选型

### 1. 三种经常被叫作“联邦”的机制

| 需求 | 选择 | 谁负责认证，数据怎么流动 |
| --- | --- | --- |
| 员工账号与密码在企业目录，应用使用 Keycloak 登录页 | **User Federation** | Keycloak 调用 User Storage Provider 查人及验证凭据，LDAP/AD 是外部用户存储 |
| 员工已经有企业 OIDC/SAML 登录站，希望浏览器跳到该站认证 | **Identity Brokering** | 上游 IdP 登录，Keycloak 接收协议回调并关联用户，见 [IdentityBrokerService](../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java) |
| HR 或身份治理系统需要主动创建、更新、禁用账号 | **SCIM** | 外部系统通过标准资源接口管理账号与组，见 [RFC 7644](standards/rfc-7644.md)，它本身不是登录协议 |

同一 Realm 可以组合这些机制，但 `UserModel.getFederationLink()` 指向用户存储组件，不是 Broker 的 `FEDERATED_IDENTITY` 账号关联。
应用接入时通常只需要认识 Keycloak 的发行者和本应用的权限模型，无需知道用户来自本地、LDAP 还是其他存储。

### 2. 仓库中有哪些提供商？

| 实现 | 适用场景 | 源码与边界 |
| --- | --- | --- |
| LDAP / Active Directory | 目录查询、密码验证、用户及组角色映射 | [LDAPStorageProvider](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java)，AD 是此提供商的一种 Vendor |
| Kerberos | 域内桌面单点登录，或用 Kerberos 验证凭据 | [KerberosFederationProvider](../federation/kerberos/src/main/java/org/keycloak/federation/kerberos/KerberosFederationProvider.java)，也可由 LDAP 提供用户资料并配合 [SPNEGO](standards/rfc-4559.md) |
| SSSD / FreeIPA | 通过系统已有 SSSD 集成获取用户信息并认证 | [SSSDFederationProvider](../federation/sssd/src/main/java/org/keycloak/federation/sssd/SSSDFederationProvider.java)，依赖主机环境，组的导入边界见 [SSSD 指南](../docs/guides/server-admin/partials/user-federation/sssd.adoc) |
| IPA Tuura | 特定 IPA 集成 | [IpatuuraUserStorageProvider](../federation/ipatuura/src/main/java/org/keycloak/ipatuura_user_spi/IpatuuraUserStorageProvider.java)，[实验特性](../common/src/main/java/org/keycloak/common/Profile.java#L167) |
| 自定义 Provider | 接已有数据库、内部用户服务等 | [User Storage SPI](../docs/guides/extensions/user-storage-spi.adoc)，能力由实现的接口决定 |

代码存在不代表当前发行版与运行环境一定向管理控制台提供该选项。
[UserFederationSection](../js/apps/admin-ui/src/user-federation/UserFederationSection.tsx#L57) 按 `org.keycloak.storage.UserStorageProvider` 查询可用提供商和已配置的组件实例。

### 3. 贯穿全文的案例

公司已有目录，员工 Alice 和 Bob 均可登录，只有 Alice 属于 `order-readers` 组。
我们要让两人都能进入 `orders-web`，只有 Alice 可以通过 `orders-api` 读取订单，且两人默认都不能审批订单。

```mermaid
flowchart LR
    U[员工浏览器] -->|访问| Web[orders-web]
    Web -->|发起 OIDC 授权| KC[Keycloak / corp]
    KC -->|查用户、验密、读组| LDAP[企业 LDAP 或 AD]
    LDAP -->|目录属性、成员关系、验证结果| KC
    KC -->|授权码换取访问令牌| Web
    Web -->|Bearer Access Token| API[orders-api]
    API -->|校验发行者、受众、角色与业务条件| D{允许读取订单吗}
```

这里有三种不同身份：**Keycloak 查询目录的服务账号、正在登录的员工、向 Keycloak 请求令牌的应用客户端**。
服务账号能读目录，不意味着员工有应用权限；应用能完成换码，也不意味着用户能访问所有 API。

<a id="configuration"></a>

## 二、配置提供商：先让 Keycloak 找到正确的用户

### 第 1 步：明确目录结构与权限

在非生产 Realm `corp` 验证，保留一个不依赖 LDAP 的本地管理账号，避免目录故障时无法维护配置。
示例目录如下，组使用 `member` 保存成员的完整 DN。

```text
dc=example,dc=org
├── ou=services
│   └── uid=kc-reader                  只读查询账号
├── ou=people
│   ├── uid=alice                      订单组成员
│   └── uid=bob                        非订单组成员
└── ou=groups
    └── cn=order-readers               objectClass: groupOfNames
        member: uid=alice,ou=people,dc=example,dc=org
```

- **网络与信任**：从运行 Keycloak 的容器或主机确认目录地址可达、证书主机名匹配，并配置 [Keycloak 信任库](../docs/guides/server/keycloak-truststore.adoc)。
- **查询账号**：只授予所需用户、组及相关属性的读取权限，包括唯一标识、成员关系和增量同步时间属性，不使用域管理员作为 Bind DN。
- **身份唯一性**：确认用户登录名和邮箱在目标范围内不会与本地账号或其他目录冲突，同时确定目录永久标识属性。
- **权限归属**：本例让目录管理谁属于哪个组，让 Keycloak 管理组对应什么应用角色，让 API 管理订单的归属和业务规则。

### 第 2 步：进入控制台，建立 LDAP 连接

登录 Admin Console，切换到目标 Realm `corp`，选择 **User federation → Add LDAP providers**。
例如从 `master` 管理 `corp` 时，新建页是 `/admin/master/console/corp/user-federation/ldap/new`，而不是管理 REST 的 `/admin/realms/corp/components`。
参考 [新建页面](../js/apps/admin-ui/src/user-federation/CreateUserFederationLdapSettings.tsx#L25) 和 [分区表单](../js/apps/admin-ui/src/user-federation/UserFederationLdapForm.tsx#L44)。

| 控制台设置 | 本例取值 | 作用与检查点 |
| --- | --- | --- |
| UI display name | `corp-directory` | 用于区分多个实例，不是认证协议里的客户端 ID |
| Vendor | OpenLDAP 示例选 `Other`，AD 选 `Active Directory` | 先选厂商再检查字段，切换厂商会填入一批缺省值 |
| Connection URL | `ldaps://directory.example.org:636` | 本例使用 LDAPS，不能直接照搬示例地址 |
| StartTLS | `Off` | 若改用 `ldap://…:389`，应启用 StartTLS 并关闭连接池，不能以明文传输密码 |
| Bind type / Bind DN | `simple` / `uid=kc-reader,ou=services,dc=example,dc=org` | 用查询账号执行目录搜索，不是 Alice 的用户 DN |
| Bind credential | 部署环境提供的密钥 | 可按 [Vault 指南](../docs/guides/server/vault.adoc#L80) 引用 `${vault.ldapBc}`，前提是已配置 Vault 和对应密钥 |
| Connection timeout / Read timeout | 按链路配置有限的毫秒值 | 分别限制建连等待和读取等待，避免目录故障长时间占用请求线程 |

按顺序执行两个测试，并注意它们**没有验证员工能登录**：

1. `Test connection` 测试连接，当前实现把测试的认证类型设为 `none`。
2. `Test authentication` 使用配置的 Bind DN 和凭据执行绑定，证明查询账号能通过认证，不证明它能搜索目标 OU 或读取 `member`。
3. 保存后还要用 **Users** 查找测试用户，并经实际应用执行一次登录才能验证用户查找和员工密码。

对应 [LdapSettingsConnection](../js/apps/admin-ui/src/user-federation/ldap/LdapSettingsConnection.tsx#L76) → [TestLdapConnectionResource](../federation/ldap/src/main/java/org/keycloak/services/resources/admin/TestLdapConnectionResource.java#L90) → [LDAPServerCapabilitiesManager.testLDAP](../federation/ldap/src/main/java/org/keycloak/services/managers/LDAPServerCapabilitiesManager.java#L166)。

### 第 3 步：设置用户搜索规则

| 设置 | 示例 OpenLDAP | AD 常见配置与差异 |
| --- | --- | --- |
| Users DN | `ou=people,dc=example,dc=org` | 选择真实用户 OU，例如 `OU=Employees,DC=corp,DC=example,DC=org` |
| Username LDAP attribute | `uid` | 可按登录习惯选择 `sAMAccountName` 或 `userPrincipalName`，本版本 UI 选 AD 时预填的是 `cn` |
| RDN LDAP attribute | `uid` | 常为 `cn`，对应条目 DN 最左端的命名属性，不要求和登录名相同 |
| UUID LDAP attribute | `entryUUID` | 通常为 `objectGUID`，必须可读且稳定，不能用会变化的显示名替代 |
| User object classes | `inetOrgPerson, organizationalPerson` | UI 预填 `person, organizationalPerson, user`，以目录 Schema 为准 |
| Search scope | 用户在直属层选 `One Level`，分布在子 OU 时选 `Subtree` | 只覆盖所需树，控制搜索和同步范围 |
| User LDAP filter | 首次核对时先留空，再按目录规则限制目标人群 | 额外过滤条件会影响查询和后续已导入用户校验，先在测试范围验证 |
| Pagination | 目录支持时启用并检查结果数量 | 用大于目录单页上限的测试集核对是否漏人 |

界面默认值见 [LdapSettingsGeneral](../js/apps/admin-ui/src/user-federation/ldap/LdapSettingsGeneral.tsx#L35)，字段与搜索层级见 [LdapSettingsSearching](../js/apps/admin-ui/src/user-federation/ldap/LdapSettingsSearching.tsx#L37)。
如果 AD 的登录名是 UPN，例如 `alice@corp.example.org`，还要检查 Realm 是否允许邮箱登录，因为 [findUserByNameOrEmail](../server-spi-private/src/main/java/org/keycloak/models/utils/KeycloakModelUtils.java#L339) 会对包含 `@` 的输入先尝试邮箱查找，再按用户名查找。

### 第 4 步：在首次保存前决定导入、写入和注册方向

这三个选项彼此相关，但各自回答不同问题。

| 设置 | 影响 | 本例建议 |
| --- | --- | --- |
| `Import Users` | 是否在本地用户库保留外部用户记录 | `On`，便于附加本地角色、OTP 等信息 |
| `Edit Mode` | 已有关联用户的资料或密码修改写到哪里 | `READ_ONLY`，目录负责维护映射字段与密码 |
| `Sync Registrations` | 从 Keycloak 新建用户时是否尝试写入 LDAP | `Off`，避免以后开启写模式时意外向目录创建用户 |
| `Remove invalid users during searches` | 已导入用户校验不到对应目录条目时如何处理 | 初次接入先显式关掉并核对影响，避免错误 DN 或过滤器引发本地记录删除 |
| 用户同步周期 | 是否定期批量导入或更新用户 | 初次验证先关闭，确认范围与数量后再按需要启用 |
| 缓存策略 | 何时重新读取用户信息 | 联调时可短暂使用 `NO_CACHE`，上线后按目录负载和权限变更时限设置 |

[同步表单](../js/apps/admin-ui/src/user-federation/ldap/LdapSettingsSynchronization.tsx#L47) 中 `Import Users` 与 `Sync Registrations` 的初始值都是开启；上表是本文场景的建议，不是所有默认值。
LDAP 实现只有在 `WRITABLE` 且 `syncRegistrations=true` 时，才接受 [向目录注册用户](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java#L318) 的请求。

| 编辑模式 | 映射属性 | 密码更新 |
| --- | --- | --- |
| `READ_ONLY` | 目录管理的字段只读，启用导入后未由 LDAP 管理的本地属性仍可能按 User Profile 权限修改 | LDAP Provider 拒绝修改，操作应在目录侧完成 |
| `WRITABLE` | 可写 Mapper 可把变更写回 LDAP，仍需相应目录 ACL | 调用 LDAP 更新流程，受目录策略、加密连接及具体厂商限制 |
| `UNSYNCED` | 允许本地变更，不自动回写目录 | 可以形成单独的本地密码，后续登录不能再假定用 LDAP 原密码验证 |

[配置校验](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProviderFactory.java#L319) 明确禁止 `UNSYNCED + Import Users Off` 和 `StartTLS + Connection Pooling On`。
[密码更新逻辑](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java#L886) 与 [通用凭据更新器](../model/storage/src/main/java/org/keycloak/credential/UserCredentialManager.java#L108) 决定具体写入方。

### 第 5 步：保存并检查默认 Mapper

保存后重新进入 `corp-directory → Mappers`，核对 `username`、姓名、邮箱、创建时间和修改时间的来源。
AD 环境还应确认 `MSAD account controls` 对禁用状态、密码过期等信息的处理是否符合预期。
此时先用 **Users** 精确搜索 Alice 与 Bob，核对账号来源、用户名和邮箱，避免把同名本地账号误认为 LDAP 用户。

[LDAPStorageProviderFactory.onCreate](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProviderFactory.java#L453) 会按 Vendor、编辑模式及导入设置创建初始 Mapper。
[onUpdate](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProviderFactory.java#L598) 只处理特定联动，不会无条件重建全部 Mapper，已有配置改模式后应逐个复查。

<a id="mapping"></a>

## 三、组与角色映射：让目录成员关系产生业务权限

### 方案 A：LDAP 组 → Keycloak 组 → 客户端角色

本例选择这个方案，因为目录管理员只需维护员工归属，应用团队可以独立定义业务角色。

```mermaid
flowchart LR
    A[LDAP 用户 alice] -->|member| L[LDAP 组 order-readers]
    L -->|group-ldap-mapper| G[Keycloak 组 /Directory/order-readers]
    G -->|Role mapping| R[orders-api 的 orders.read 角色]
    R -->|作用域过滤和协议映射| T[访问令牌中的客户端角色]
    T -->|API 验证并判断| P[允许读取订单]
```

**先创建组的父路径。**
在 **Groups** 下新建顶级组 `Directory`，避免把目录同步的组混入所有本地业务组。
然后在 **User federation → corp-directory → Mappers → Add mapper** 选择 `group-ldap-mapper`。

| 参数 | 本例值 | 说明 |
| --- | --- | --- |
| Name | `corp-groups` | Mapper 实例名称 |
| LDAP Groups DN | `ou=groups,dc=example,dc=org` | 组的搜索根，与 Users DN 不同 |
| Group Name LDAP Attribute | `cn` | 得到组名 `order-readers` |
| Group Object Classes | `groupOfNames` | AD 常用 `group`，其他 Schema 要按实际调整 |
| Membership LDAP Attribute | `member` | 示例组用该属性列出用户 DN |
| Membership Attribute Type | `DN` | 若目录存的是 `memberUid: alice`，应选 `UID` 并配置用户侧匹配属性，如 `uid` |
| User Groups Retrieve Strategy | `LOAD_GROUPS_BY_MEMBER_ATTRIBUTE` | 从组的 `member` 查询；若从用户的 `memberOf` 读取，改选对应策略并核对属性权限 |
| Groups Path | `/Directory` | 该路径在创建 Mapper 前必须已存在 |
| Preserve Group Inheritance | `Off` | 本例使用扁平组，嵌套组需另外验证层次结构与递归成员关系 |
| Mode | `READ_ONLY` | 读取 LDAP 成员关系，并允许合并本地关系 |
| Drop non-existing groups during sync | `Off` | 先核对同步范围，不让同步自动删除缺失的组 |

保存后，在该 Mapper 的操作菜单中选择 **从 LDAP 同步组到 Keycloak**，方向是 `fedToKeycloak`。
先确认 `/Directory/order-readers` 已出现，再查看 Alice 是否属于这个组，同时确认 Bob 不属于它。
**组对象已同步，不等于每个用户的成员关系已经以本地行的形式保存。**
例如在 `READ_ONLY` 模式下，成员关系可以在读取 `UserModel.getGroupsStream()` 时才合并进来。

有关字段、查询策略和保存限制，见 [GroupLDAPStorageMapperFactory](../federation/ldap/src/main/java/org/keycloak/storage/ldap/mappers/membership/group/GroupLDAPStorageMapperFactory.java#L131) 及其 [validateConfiguration](../federation/ldap/src/main/java/org/keycloak/storage/ldap/mappers/membership/group/GroupLDAPStorageMapperFactory.java#L306)。
`UID` 成员类型不能同时开启保留组层级，AD 专有的递归查询还要求查询账号能读取相应用户和组属性。

### 方案 B：LDAP 组 → Realm Role 或 Client Role

如果目录中已有直接代表应用权限的角色分支，可以改用 `role-ldap-mapper`。
配置 LDAP Roles DN、角色名属性、对象类和成员属性，并根据目标选择 `Use Realm Roles Mapping`。
开启时映射为 Realm 角色，关闭时指定应用的 **Client ID**，例如 `orders-api`，不是管理 REST 中的客户端 UUID。
具体取值见 [RoleLDAPStorageMapper.getTargetRoleContainer](../federation/ldap/src/main/java/org/keycloak/storage/ldap/mappers/membership/role/RoleLDAPStorageMapper.java#L249)。

该方案按目录角色名查找对应的 Keycloak 角色，不会自动把任意 `order-readers` 改名为 `orders.read`。
需要把组织结构和业务命名解耦时，用方案 A 更直接；同一权限不要同时从多个 Mapper 和手工角色重复授予，否则移出目录组后可能仍有其他授权来源。

### 三个 Mapper 模式与 Provider 的 Edit Mode 不同

| 组或角色 Mapper Mode | 成员关系的来源 | 对撤权的影响 |
| --- | --- | --- |
| `READ_ONLY` | 合并 LDAP 与本地关系，新本地分配不回写 LDAP | 在目录删除关系后还要排除本地分配、父组继承及缓存 |
| `IMPORT` | 在创建导入用户时复制成员关系，后续主要读本地 | 不适合要求目录变更立即体现的权限，已有用户普通更新不会重新执行首次导入分支 |
| `LDAP_ONLY` | 映射范围内由目录管理，增删可能写回 LDAP | 需要相应的目录权限和写入策略，限定组路径时还要考虑路径外的本地组 |

对照 [LDAPGroupMapperMode](../federation/ldap/src/main/java/org/keycloak/storage/ldap/mappers/membership/LDAPGroupMapperMode.java)、[组 Mapper 的导入和代理分支](../federation/ldap/src/main/java/org/keycloak/storage/ldap/mappers/membership/group/GroupLDAPStorageMapper.java#L657) 与 [角色 Mapper](../federation/ldap/src/main/java/org/keycloak/storage/ldap/mappers/membership/role/RoleLDAPStorageMapper.java#L308)。
只有开启用户导入时才适合使用 `IMPORT`；如果计划用它，应先配置 Mapper，再搜索或同步会被导入的用户。

<a id="authorization"></a>

## 四、应用授权：从有效角色到 API 的允许或拒绝

### 第 1 步：准备两个客户端

| 客户端 | 用途 | 建议配置 |
| --- | --- | --- |
| `orders-web` | 发起登录的浏览器应用 | 本例按公开 SPA 配置，启用 Standard Flow，使用 PKCE `S256`，精确登记回调 URI 和 Web Origin，不在浏览器保存客户端密钥 |
| `orders-api` | 接收访问令牌的资源服务 | 用这个客户端承载 `orders.read` 和 `orders.approve` 两个客户端角色，关闭不需要的浏览器登录或其他授权流程 |

如果 Web 应用有可信后端，可使用机密客户端，由后端保管客户端凭据并换码；**无论哪种方式，都不要将 LDAP Bind Credential 配置给业务应用**。
本例使用角色授权，不要求开启 Keycloak Authorization Services。

### 第 2 步：给组授予角色

1. 在 **Clients → orders-api → Roles** 创建 `orders.read` 与 `orders.approve`。
2. 在 **Groups → Directory → order-readers → Role mapping → Assign role** 中按客户端角色筛选，只分配 `orders-api` 的 `orders.read`。
3. 在 **Users → Alice** 查看组和有效角色，确认角色来源是组，而非用户直接授权。
4. 对照 Bob，排除默认角色、默认组、父组和复合角色带来的其他授权。

用户的有效角色由 [RoleUtils.getDeepUserRoleMappings](../server-spi/src/main/java/org/keycloak/models/utils/RoleUtils.java#L237) 汇总用户直接角色、所属组及父组角色，再展开复合角色。

### 第 3 步：让目标角色出现在正确的令牌里

在 **Clients → orders-web → Client scopes** 检查以下三项，注意配置对象是发起登录的 `orders-web`。

1. **角色范围**：进入专属 Client Scope 的 `Scope` 页，关闭 `Full Scope Allowed`，显式允许本应用需要的 `orders-api` 角色，示例只允许 `orders.read`。
2. **声明映射**：确认客户端关联了内置 `roles` Client Scope，或已有等价的客户端角色 Protocol Mapper，并开启写入 Access Token。
3. **目标受众**：本例为 `orders-web` 的专属作用域添加 `Audience` Mapper，把 `Included Client Audience` 设为 `orders-api` 并写入 Access Token，确保 Alice 和 Bob 都能得到面向这个 API 的令牌。

第三步是为了把**受众错误**与**业务角色不足**分开验证。
内置的 [Audience Resolve](../services/src/main/java/org/keycloak/protocol/oidc/mappers/AudienceResolveProtocolMapper.java#L142) 也可以按有效客户端角色推导受众，但如果只依赖它，Bob 没有该 API 角色时，令牌可能连 `orders-api` 这个受众都没有。
显式添加受众并没有授予 `orders.read`。

[TokenManager.getAccess](../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L601) 的角色计算可以简化为：

```text
用户有效角色 = 展开复合角色（直接角色 ∪ 所属组及父组角色）

Full Scope Allowed 开启：候选角色 = 用户有效角色
Full Scope Allowed 关闭：候选角色 = 用户有效角色 ∩ 展开后的客户端允许范围

客户端允许范围包括自身定义的角色、客户端自身作用域映射以及本次生效的共享作用域映射。
最终声明还取决于 Protocol Mapper、令牌类型和具体配置。
```

在 [DedicatedScope.tsx](../js/apps/admin-ui/src/clients/scopes/DedicatedScope.tsx#L65) 能看到 `Full Scope Allowed` 的配置入口。
使用 **Client scopes → Evaluate** 选择测试用户及实际请求的 scope，可查看模拟的 Access Token；对应 [EvaluateScopes.tsx](../js/apps/admin-ui/src/clients/scopes/EvaluateScopes.tsx) 和 [generateExampleAccessToken](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopeEvaluateResource.java#L274)。
模拟结果用于定位映射问题，不代替实际登录、换码和 API 校验。

### 第 4 步：用访问令牌调用 API

Alice 登录 `orders-web` 后，预期访问令牌的相关声明如下，示例省略签名、有效期和其他字段，不是可使用的完整令牌。

```json
{
  "iss": "https://sso.example.org/realms/corp",
  "sub": "example-user-id",
  "azp": "orders-web",
  "aud": ["orders-api"],
  "resource_access": {
    "orders-api": {
      "roles": ["orders.read"]
    }
  }
}
```

`azp` 是请求令牌的客户端，`aud` 是令牌面向的服务，`resource_access.orders-api.roles` 才是本例 API 需要检查的业务角色。
默认 Realm 角色通常位于 `realm_access.roles`；如果确实需要 `groups` 声明，应另配 [Group Membership Mapper](../services/src/main/java/org/keycloak/protocol/oidc/mappers/GroupMembershipMapper.java#L97)，而不是只建 LDAP Group Mapper。

API 使用标准 OIDC/JWT 库或受信的令牌内省机制验证访问令牌，不使用 ID Token 作为 API 凭据。
本例约定以下判定顺序，具体 HTTP 状态由业务 API 实现，不是配置 LDAP 后 Keycloak 自动生成的接口。

| 检查 | 本例行为 |
| --- | --- |
| 缺少令牌、签名或发行者不符、已过期、受众不含 `orders-api` | `401`，不接受这份访问凭据 |
| 令牌有效，但缺少当前操作要求的角色 | `403`，用户已认证但无权执行 |
| 有 `orders.read` 且订单属于用户可访问的业务范围 | 允许读取 |
| 有 `orders.read` 但无 `orders.approve` | 拒绝审批，不能把读权限当成写权限 |

如果还需按每笔订单的所有者、部门或状态决策，应在 API 执行对象级授权，或使用 [UMA](standards/uma-grant.md) / [AuthZEN](standards/authzen.md) 等授权服务，并由应用执行结果。

<a id="runtime"></a>

## 五、从管理配置到真实登录的源码流程

### 5.1 保存配置：提供商和 Mapper 都是组件

```text
Realm corp（内部 ID = R）
└── UserStorageProvider 组件（id = P，parentId = R，providerId = ldap）
    ├── User Attribute Mapper（parentId = P）
    ├── Group Mapper（id = M，parentId = P，providerId = group-ldap-mapper）
    └── 其他 LDAP Mapper（parentId = P）
```

[组件创建接口](../services/src/main/java/org/keycloak/services/resources/admin/ComponentResource.java#L150) 把 `ComponentRepresentation` 转为 `ComponentModel`，若未指定父节点则使用 Realm 内部 ID。
[JPA RealmAdapter](../model/jpa/src/main/java/org/keycloak/models/jpa/RealmAdapter.java#L2129) 在创建时组织配置校验、存储与创建通知，最终由具体工厂处理默认 Mapper 等逻辑。

| 要核对的字段 | Provider | 子 Mapper |
| --- | --- | --- |
| `providerType` | `org.keycloak.storage.UserStorageProvider` | `org.keycloak.storage.ldap.mappers.LDAPStorageMapper` |
| `providerId` | `ldap` | `group-ldap-mapper` 或 `role-ldap-mapper` 等 |
| `parentId` | Realm 内部 ID `R` | 提供商组件实例 ID `P` |
| `config` | 连接、搜索、导入和缓存设置 | 目录属性、目标路径和成员关系模式 |

`config` 是多值结构，即使是一个开关，在组件表示里也常见 `"importEnabled": ["true"]`，不要把显示名 `corp-directory`、工厂 ID `ldap` 和组件实例 ID `P` 混用。

下表路径统一加前缀 `/admin/realms/{realm}`，`{realm}` 使用 Realm 名称（例如 `corp`），不是内部 ID `R`。

| 管理动作 | 方法与相对路径 | 实现 |
| --- | --- | --- |
| 列出联邦实例 | `GET /components?parent={R}&type=org.keycloak.storage.UserStorageProvider` | [ComponentResource](../services/src/main/java/org/keycloak/services/resources/admin/ComponentResource.java) |
| 测试连接或绑定 | `POST /testLDAPConnection`，请求体的 `action` 为 `testConnection` 或 `testAuthentication` | [TestLdapConnectionResource](../federation/ldap/src/main/java/org/keycloak/services/resources/admin/TestLdapConnectionResource.java#L90) |
| 创建提供商或子 Mapper | `POST /components` | [创建并返回 Location](../services/src/main/java/org/keycloak/services/resources/admin/ComponentResource.java#L150) |
| 修改组件、列出其 Mapper | `PUT /components/{P}`、`GET /components?parent={P}&type=org.keycloak.storage.ldap.mappers.LDAPStorageMapper` | [更新逻辑](../services/src/main/java/org/keycloak/services/resources/admin/ComponentResource.java#L189)、[Mapper 列表](../js/apps/admin-ui/src/user-federation/ldap/mappers/LdapMapperList.tsx#L56) |
| 全量或增量同步用户 | `POST /user-storage/{P}/sync?action=triggerFullSync` 或 `action=triggerChangedUsersSync` | [syncUsers](../model/storage-services/src/main/java/org/keycloak/services/resources/admin/UserStorageProviderResource.java#L135) |
| 单独同步组或角色定义 | `POST /user-storage/{P}/mappers/{M}/sync?direction=fedToKeycloak` | [syncMapperData](../model/storage-services/src/main/java/org/keycloak/services/resources/admin/UserStorageProviderResource.java#L244) |

组件创建和连接测试会检查 `auth.realm().requireManageRealm()`，手动同步则检查 `auth.users().requireManage()`。
这是 Keycloak 管理员权限，和目录 Bind DN 的 ACL、员工的 `orders.read` 是三个独立的授权点。

### 5.2 首次查人：本地用户优先，但不代表 LDAP 密码已本地化

```mermaid
flowchart TD
    Input[提交用户名或邮箱] --> Lookup[KeycloakModelUtils.findUserByNameOrEmail]
    Lookup --> Cache{用户缓存有可用结果吗}
    Cache -->|是| Model[UserModel]
    Cache -->|否或禁用| Local{本地查找并校验后可用吗}
    Local -->|是| Model
    Local -->|否| Providers[按优先级查询可用 UserLookupProvider]
    Providers --> Match{目录中找到条目吗}
    Match -->|没有匹配| None[本次查找无结果]
    Match -->|找到| Import{Import Users}
    Import -->|开启| DB[新建或复用本地记录并记录来源]
    Import -->|关闭| Memory[构造内存适配器]
    DB --> Proxy[应用 LDAP Mappers 和代理]
    Memory --> Proxy
    Proxy --> Model
```

1. [表单认证器](../services/src/main/java/org/keycloak/authentication/authenticators/browser/AbstractUsernameFormAuthenticator.java#L188) 通过 `session.users()` 查找人，[DefaultDatastoreProvider](../model/storage-private/src/main/java/org/keycloak/storage/datastore/DefaultDatastoreProvider.java#L176) 优先使用用户缓存，否则进入存储管理器。
2. 缓存未命中时，[UserStorageManager.getUserByAttribute](../model/storage-private/src/main/java/org/keycloak/storage/UserStorageManager.java#L1313) 先查本地存储并校验返回模型，再查外部提供商。
3. [AbstractStorageManager](../model/storage/src/main/java/org/keycloak/storage/AbstractStorageManager.java#L94) 过滤已启用且支持查找能力的实例，[优先级比较器](../server-spi/src/main/java/org/keycloak/component/PrioritizedComponentModel.java#L27) 按数值从小到大排序。
4. [LDAPStorageProvider.loadLDAPUserByUsername](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java#L1089) 使用配置的登录名属性查询，随后 [importUserFromLDAP](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java#L719) 按导入选项创建或复用模型。
5. 已导入用户的后续查询可经过 [validateFederatedUser](../model/storage-private/src/main/java/org/keycloak/storage/UserStorageManager.java#L137) 与 [loadAndValidateUser](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java#L650)，按目录唯一标识重新查找并应用代理；缓存命中可能跳过这次重新校验。

| 模式 | 用户身份如何保留 | 需要注意 |
| --- | --- | --- |
| 导入开启 | 本地用户有自己的 ID，`FEDERATION_LINK` 指向组件 `P`，另保存 `LDAP_ID` 与 `LDAP_ENTRY_DN` | [doImportUser](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java#L688) 保存的是关联和属性，不是目录密码；管理端搜索也可能触发首次导入 |
| 导入关闭 | 当前 LDAP 实现使用 `InMemoryUserAdapter`，由 [StorageId](../server-spi/src/main/java/org/keycloak/storage/StorageId.java#L46) 构造 `f:{P}:{ldapUsername}` | 不创建普通本地用户副本，本地扩展数据能力受实现限制，不能假设登录名变更后外部 ID 保持不变 |

按 ID 获取用户又是另一条路径：[getUserById](../model/storage-private/src/main/java/org/keycloak/storage/UserStorageManager.java#L572) 根据 `StorageId` 判断是否直接路由到指定提供商，不是每次都轮询所有目录。
同名本地用户先匹配时，输入错误密码不会让 Keycloak 再逐个尝试其他目录里的同名账号。

### 5.3 认证和授权：谁收到密码，谁发令牌？

以下是首次浏览器登录、没有 SSO、使用 LDAP 密码且未启用 Kerberos 验密的正常路径。
图中 `/auth` 和 `/token` 的公共前缀为 `/realms/corp/protocol/openid-connect`，实际接入时应从 [OIDC 发现文档](standards/oidc-discovery.md) 读取端点。
员工在 Keycloak 托管的登录页上提交密码，`orders-web` 的回调只接收授权结果，不收集员工的目录密码。

```mermaid
sequenceDiagram
    participant B as 浏览器与 orders-web
    participant K as Keycloak
    participant L as LDAP 或 AD
    participant A as orders-api
    B->>K: GET /auth，携带 client_id 和 PKCE 挑战
    K-->>B: 登录表单
    B->>K: POST 登录动作，提交员工凭据
    K->>L: 用查询账号搜索 Alice 并取得用户 DN
    L-->>K: 目录条目和唯一标识
    K->>L: 使用 Alice 的 DN 验证密码
    L-->>K: 认证结果
    K->>K: 按流程执行 MFA、必需动作和同意检查
    K-->>B: 回调应用，返回授权码
    B->>K: POST /token，提交 code 和 code_verifier
    K->>K: 解析有效组和角色，过滤作用域并生成声明
    K-->>B: 面向 orders-api 的 Access Token
    B->>A: GET /orders，携带访问令牌
    A->>A: 验证令牌和 orders.read，执行数据范围检查
    A-->>B: 允许读取或拒绝访问
```

组查询可能发生在登录、导入或后续模型读取阶段，图中展示的是职责顺序，不代表固定的 LDAP 查询次数。

| 阶段 | 源码入口 | 读代码时要确认的条件 |
| --- | --- | --- |
| 表单委托 | [AbstractUsernameFormAuthenticator.validatePassword](../services/src/main/java/org/keycloak/authentication/authenticators/browser/AbstractUsernameFormAuthenticator.java#L218) | 调用 `user.credentialManager().isValid(...)`，表单不直接连接 LDAP |
| 选择验证器 | [UserCredentialManager.isValid](../model/storage/src/main/java/org/keycloak/credential/UserCredentialManager.java#L72) | 联邦用户先找关联组件的 `CredentialInputValidator`，再处理仍未验证的凭据类型 |
| LDAP 是否接手 | [LDAPStorageProvider.isValid](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java#L953) | 只在密码类型且没有已配置的本地密码时走 `validPassword()`，这解释了 `UNSYNCED` 的例外 |
| 用户密码验证 | [validPassword](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java#L824) → [LDAPIdentityStore.validatePassword](../federation/ldap/src/main/java/org/keycloak/storage/ldap/idm/store/ldap/LDAPIdentityStore.java#L362) → [LDAPOperationManager.authenticate](../federation/ldap/src/main/java/org/keycloak/storage/ldap/idm/store/ldap/LDAPOperationManager.java#L539) | 使用用户 DN 进行 LDAP Bind，用户认证连接不复用连接池；若配置 Kerberos 密码认证则另走 JAAS |
| 完成登录 | [AuthenticationProcessor.authenticationComplete](../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1281) → [挂接会话](07-sessions-and-code.md) | 一个认证器成功不等于全部流程完成，登录后的用户与客户端会话由 Keycloak 管理 |
| 角色与令牌 | [DefaultClientSessionContext](../services/src/main/java/org/keycloak/services/util/DefaultClientSessionContext.java#L321) → [角色解析](../services/src/main/java/org/keycloak/utils/RoleResolveUtil.java#L110) → [UserClientRoleMappingMapper](../services/src/main/java/org/keycloak/protocol/oidc/mappers/UserClientRoleMappingMapper.java#L108) | 检查当前用户对请求客户端可用的角色，再由协议映射器写到令牌 |

如果用户已有可复用的 SSO 会话，浏览器可能不再显示密码页；刷新令牌也不是重新提交 LDAP 密码。
SAML 应用可复用同一套用户模型与认证流程，输出改由 [SamlProtocol.authenticated](../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L488) 和 SAML Mapper 构造断言，而不是 OIDC 的 `resource_access` 字段。

<a id="lifecycle"></a>

## 六、同步、故障与撤权：什么时候生效？

### 6.1 分开看用户同步与成员关系

| 操作 | 实际处理 | 不应据此推断 |
| --- | --- | --- |
| 首次登录或搜索 | 按需加载匹配用户，开启导入时可写入本地记录 | 其他未访问用户已经存在于本地 |
| `Sync all users` | [sync](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProviderFactory.java#L633) 先调用 `syncMappers`，再查询符合条件的目录用户 | LDAP 已删除用户一定从本地删除，或现有用户的 `IMPORT` 组关系一定重建 |
| `Sync changed users` | [syncSince](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProviderFactory.java#L649) 先处理 Mapper，再筛选创建或修改时间不早于上次同步的用户 | 仅修改组条目的 `member` 一定会改变每个用户的修改时间 |
| Mapper 的 `fedToKeycloak` | [GroupLDAPStorageMapper](../federation/ldap/src/main/java/org/keycloak/storage/ldap/mappers/membership/group/GroupLDAPStorageMapper.java#L161) 同步组定义和层次，角色 Mapper 则同步目标角色 | 自动给应用创建业务授权规则或重新签发旧令牌 |
| Mapper 的 `keycloakToFed` | 反向将支持的映射数据写入目录，受 Mapper 模式和目录权限约束 | 它是普通的刷新按钮，或能自动回写所有本地修改和密码 |

定时同步要求提供商已启用、已开启用户导入且相应周期大于零，周期单位为秒。
[UserStorageSyncTask](../model/storage-private/src/main/java/org/keycloak/storage/UserStorageSyncTask.java#L139) 为同一提供商的全量和增量共用集群执行键，并记录同步时间；查看结果时要同时检查 `ignored`、`added`、`updated`、`removed`、`failed`。
已有用户的正常同步更新传入 [isCreate=false](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProviderFactory.java#L789)，而 `IMPORT` 成员复制要求 `isCreate=true`，这是“同步成功但权限没变”的一个具体原因。

### 6.2 员工调岗或离职

假设 Alice 从 `order-readers` 被移除，至少需要分开核对四层状态：

1. **目录**：确认组条目的成员确实已改变，Keycloak 查询账号能看到新数据，副本复制已完成。
2. **用户模型**：确认 Mapper 模式，检查 Keycloak 本地角色、其他组、父组和复合角色，排除旧缓存或 `IMPORT` 留下的本地关系。
3. **登录状态**：根据业务撤权时限决定是否需要终止在线会话、撤销离线访问或客户端授权，新签发的令牌必须重新核对权限。
4. **资源服务**：旧的自包含 JWT 不会因为 LDAP 改组而自行变化，仅在资源端本地验签时，它可能在到期前仍被接受。

要求立即撤权的系统应事先设计可执行的策略，例如缩短访问令牌有效期，结合会话撤销、受控内省或实时业务权限检查，并验证实际 API 的行为。
内省是否活跃与重新计算所有业务权限也不是同一个问题，详见 [令牌内省](standards/rfc-7662.md) 和 [注销范围](11-session-models.md)。

### 6.3 目录不可用和配置回退

同一目录的副本 URL 可按 [LDAP 故障切换指南](../docs/guides/server-admin/partials/user-federation/ldap.adoc#L103) 使用空格分隔，要求条目唯一标识一致，这是连接层的顺序切换，不是多个独立目录的负载均衡。
多 Provider 的故障语义则依赖调用路径：本版本 [tryResolveFederatedUser](../model/storage-private/src/main/java/org/keycloak/storage/UserStorageManager.java#L1334) 对 `StorageUnavailableException` 会记录并继续，已关联用户的校验失败另有处理，不能承诺任何错误都会切换到下一个目录。

| 管理操作 | 影响 |
| --- | --- |
| 暂时禁用 Provider | 跳过该外部来源的普通查找，关联用户可能仍可被查到，但不能依赖已禁用的 Provider 验密 |
| `Unlink users` | [解除本地联邦关联](../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProvider.java#L639)，不会把原 LDAP 密码复制到 Keycloak，迁移前要准备本地凭据恢复方案 |
| `Remove imported users` | [删除对应的本地导入记录](../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProvider.java#L599)，可能丢失本地附加数据，不等于刷新缓存 |
| 删除 Provider | [JpaUserProvider.preRemove](../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProvider.java#L1063) 包含清理关联用户的逻辑，不能当作无损停用 |

排查故障时不要先删除组件或导入用户；先保存无密钥的配置记录、确认影响范围，并在隔离 Realm 验证回退方案。

<a id="verification"></a>

## 七、验收与排查

### 7.1 最小验收矩阵

以下是本例的预期结果，不是已执行的环境测试报告。

| 测试 | 预期 | 失败时先查 |
| --- | --- | --- |
| 两个连接测试通过后，在 Users 精确查找 Alice | 唯一匹配且来源为 `corp-directory` | Users DN、对象类、搜索层级、筛选器、查询账号 ACL、同名本地账号 |
| Alice 从新浏览器会话使用正确凭据登录 | 通过必要的 MFA 后完成登录 | 账号状态、用户 DN、LDAP 密码策略、是否要求更新密码、额外认证步骤 |
| Alice 使用错误密码，且无可复用 SSO | 不能登录 | 是否真的走密码页、是否意外使用本地密码、是否查到了另一个账号 |
| Alice 与 Bob 都登录成功 | 两人 `aud` 都含 `orders-api`，只有 Alice 有 `orders.read` | `Audience` Mapper、组成员、角色分配、`orders-web` 的角色范围 |
| 读取相同授权范围内的订单 | Alice 允许，Bob 返回 `403` | API 是否检查正确客户端下的角色，是否误把 `azp` 当成 `aud` |
| 两人申请审批 | 均被拒绝 | API 是否独立校验 `orders.approve` |
| 目录移除 Alice 的组成员资格后重新验证 | 目录和缓存更新后，新令牌不再带 `orders.read`，再分别验证新、旧令牌 | Mapper 模式、其他角色来源、会话及资源服务撤权策略 |

### 7.2 直接对照仓库测试

| 疑问 | 对应的测试证据 |
| --- | --- |
| 创建 LDAP 提供商时哪些组合会被拒绝？ | [UserStorageRestTest.testValidateAndCreateLdapProviderEditMode](../tests/base/src/test/java/org/keycloak/tests/admin/userstorage/UserStorageRestTest.java#L105) |
| 组如何同步到指定父组并产生角色？ | [LDAPGroupMapperFgapTest.configureGroups](../tests/base/src/test/java/org/keycloak/tests/federation/ldap/LDAPGroupMapperFgapTest.java#L211) 创建 Mapper，执行同步，再给组授予 Realm 角色 |
| 如何验证组、令牌与刷新？ | [assertToken 与 assertLoginAndTokens](../tests/base/src/test/java/org/keycloak/tests/federation/ldap/LDAPGroupMapperFgapTest.java#L248) 检查角色、组声明、刷新和浏览器授权码流程；测试使用自定义声明 `ldap-groups`，不是默认声明 |
| `READ_ONLY` 是否禁止一切本地资料更新？ | [LDAPReadOnlyAttributesTest](../tests/base/src/test/java/org/keycloak/tests/federation/ldap/LDAPReadOnlyAttributesTest.java) 对比本地属性与 LDAP 映射属性 |
| `IMPORT` 与 `READ_ONLY` 到底差在哪里？ | [LDAPGroupMapperTest](../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/federation/ldap/LDAPGroupMapperTest.java#L238) 与 [LDAPRoleMappingsTest](../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/federation/ldap/LDAPRoleMappingsTest.java#L203) 中的历史用例 |

准备好 [测试环境和当前版本发行包](10-tests.md) 后，可在仓库根目录按需执行：

```bash
./mvnw test -pl tests/base -Dtest='UserStorageRestTest#testValidateAndCreateLdapProviderEditMode'
./mvnw test -pl tests/base -Dtest='LDAPGroupMapperFgapTest#testFlatGroupsUnderCustomPath'
./mvnw test -pl tests/base -Dtest='LDAPReadOnlyAttributesTest#testAccountCanUpdateLocalAttributes'
```

第二个测试使用仓库的嵌入式 LDAP 和测试 Realm，验证的是组映射及令牌路径，不会替你验证生产 AD 的 ACL、证书链或业务 API。
调试时只记录组件 ID、Mapper 模式、匿名化用户标识、事件类型和角色名，不记录 Bind Credential、员工密码、完整访问令牌或会话 Cookie。

<a id="spi"></a>

## 八、接入自研用户库：需要实现哪些 SPI？

如果外部系统只提供数据库或内部 API，不必伪装成 LDAP。
从 [UserStorageProvider](../model/storage/src/main/java/org/keycloak/storage/UserStorageProvider.java) 与 [UserStorageProviderFactory](../model/storage/src/main/java/org/keycloak/storage/UserStorageProviderFactory.java) 开始，按需添加能力。

| 能力 | 接口 | 设计时要回答的问题 |
| --- | --- | --- |
| 登录查人 | [UserLookupProvider](../server-spi/src/main/java/org/keycloak/storage/user/UserLookupProvider.java) | 如何按用户名、邮箱和稳定外部 ID 找回同一用户？ |
| 密码等凭据验证 | [CredentialInputValidator](../server-spi/src/main/java/org/keycloak/credential/CredentialInputValidator.java) | 支持哪些凭据，由谁执行校验？ |
| 修改凭据 | [CredentialInputUpdater](../server-spi/src/main/java/org/keycloak/credential/CredentialInputUpdater.java) | 允许回写还是显式拒绝，如何防止意外产生本地密码？ |
| 列表和搜索 | [UserQueryProvider](../server-spi/src/main/java/org/keycloak/storage/user/UserQueryProvider.java) | 查询、分页、计数是否与单用户查找一致？ |
| 注册与删除 | [UserRegistrationProvider](../server-spi/src/main/java/org/keycloak/storage/user/UserRegistrationProvider.java) | 新建与删除是否应传递给外部系统？ |
| 导入后重新校验 | [ImportedUserValidation](../model/storage/src/main/java/org/keycloak/storage/user/ImportedUserValidation.java) | 如何区分账号已删除和外部源暂时不可用？ |
| 批量导入 | [ImportSynchronization](../model/storage/src/main/java/org/keycloak/storage/user/ImportSynchronization.java) | 工厂如何支持全量、增量与失败重试？ |

对照 [LDAP 工厂注册文件](../federation/ldap/src/main/resources/META-INF/services/org.keycloak.storage.UserStorageProviderFactory) 和 [LDAP Mapper 工厂注册文件](../federation/ldap/src/main/resources/META-INF/services/org.keycloak.storage.ldap.mappers.LDAPStorageMapperFactory)，可看出提供商与其子映射器是两套不同的扩展入口。
自研 Provider 的关键是把外部身份稳定地表示为 `UserModel`，然后复用 Keycloak 的认证流程、客户端作用域、令牌映射及应用授权机制。
