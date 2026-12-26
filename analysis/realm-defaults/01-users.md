# 01｜默认用户、引导管理员与服务账号

[专题总览](README.md) · [内置客户端](02-clients.md) · [默认组](03-groups.md) · [角色字典](04-roles.md) · [实测步骤](06-verification.md)

**全新安装不会提供一套固定的 `admin/admin` 登录凭据，创建业务 Realm 也不会顺便创建同名管理员。**
`master` 是管理域，`admin` 可以是角色名，`admin-cli` 是客户端 ID，`temp-admin` 是某些引导路径的回退名称，这四个概念不能互相代替。

## 1. 用户从哪里来

| 对象 | 产生条件 | 所在位置与权限 | 是否属于空白业务域的预置用户 |
| --- | --- | --- | --- |
| 首次启动的临时管理员 | 提供 `KC_BOOTSTRAP_ADMIN_PASSWORD`，可指定 `KC_BOOTSTRAP_ADMIN_USERNAME` | `master` 用户，显式授予 Realm Role `admin` | 否 |
| 首次启动的临时管理服务 | 提供 `KC_BOOTSTRAP_ADMIN_CLIENT_SECRET`，可指定 `KC_BOOTSTRAP_ADMIN_CLIENT_ID` | `master` 中的机密客户端及关联服务账号，服务账号获授 `admin` | 否 |
| 本地欢迎页管理员 | 符合本机访问、尚无管理员等首次开通条件，用户填写资料和密码 | 当前欢迎页路径传 `isTemporary=false`，与启动选项的临时管理员不同 | 否 |
| Operator 默认引导用户 | 部署 CR 没有配置自定义引导用户 Secret 时，Operator 可生成 `<CR 名>-initial-admin` | Secret 保存初始引导输入，只有适用的首次初始化才创建服务器用户 | 否 |
| 业务本地用户 | 管理 API 开户、开放注册等途径产生 | 通常先得到本 Realm 的默认角色，并按开户时的默认组加入 | 否 |
| 客户端服务账号 | 为某个客户端启用服务账号并执行创建逻辑 | `service-account-<clientId>` 对应的用户模型，和客户端不是同一条记录 | 否 |
| 联邦或外部身份 | 配置用户存储、身份代理或组织接入后按相应流程产生 | 本地导入、外部适配或绑定已有用户，取决于实现 | 否 |

## 2. 首次启动时的判断顺序

1. [ApplianceBootstrap.isNewInstall()](../../services/src/main/java/org/keycloak/services/managers/ApplianceBootstrap.java#L60) 判断配置的管理域是否存在，而不是判断用户名 `admin` 是否存在。
2. [createMasterRealm()](../../services/src/main/java/org/keycloak/services/managers/ApplianceBootstrap.java#L70) 创建管理域，设置密钥、登录与用户资料相关配置；这里只建立域本身，并不分配固定口令。
3. [QuarkusKeycloakApplication.createTemporaryAdmin()](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/integration/jaxrs/QuarkusKeycloakApplication.java#L108) 分别检查非空管理员密码和非空客户端密钥，这两个分支是独立的 `if`。
4. [createMasterRealmAdminUser()](../../services/src/main/java/org/keycloak/services/managers/ApplianceBootstrap.java#L139) 建立用户、启用账号、设置临时标志、写入密码凭据，然后显式 `grantRole(admin)`。
5. [createTemporaryMasterRealmAdminService()](../../services/src/main/java/org/keycloak/services/managers/ApplianceBootstrap.java#L191) 创建非公开客户端、关闭标准登录流程、开启服务账号，并向关联用户授予 `admin`，同时配置管理 API Scope。

[BootstrapAdminOptions](../../quarkus/config-api/src/main/java/org/keycloak/config/BootstrapAdminOptions.java#L5) 对临时用户名和管理服务客户端 ID 都提供 `temp-admin` 回退值，但它不是固定密码，也不是说两个主体一定同时存在。
临时用户通过 [is_temporary_admin](../../server-spi/src/main/java/org/keycloak/models/UserModel.java#L53) 标识；不要依据源码中存在过期时长常量推断它一定会自动删除。
按[官方引导与恢复指南](../../docs/guides/server/bootstrap-admin-recovery.adoc#L11)，建立并验证长期管理方式后应手工移除临时管理主体，恢复工具 `bootstrap-admin` 另有停掉所有节点等前置条件。

### 2.1 欢迎页与 Operator 有何不同

[WelcomeResource.createUser()](../../services/src/main/java/org/keycloak/services/resources/WelcomeResource.java#L111) 校验本地访问与表单条件，随后[显式传入 false](../../services/src/main/java/org/keycloak/services/resources/WelcomeResource.java#L163)；不能把所有首次创建的管理员统称为启用了临时标志的用户。
[Operator 的 Secret 生成器](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakAdminSecretDependentResource.java#L41) 默认使用 `temp-admin` 和生成的口令，[配置映射器](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDistConfigurator.java#L102)将其作为容器启动选项。
两个 Kubernetes 集群共用一个已初始化数据库时，第二个集群存在同名 Secret 不代表 `master` 里又创建了新管理员，修改 Secret 也不是修改已有用户密码的接口。

## 3. 普通用户 Alice：从 `POST /users` 到实际角色

```mermaid
sequenceDiagram
    autonumber
    participant A as 已授权的管理端
    participant U as UsersResource
    participant P as 用户资料与存储管理器
    participant J as JpaUserProvider
    participant D as 本地 JPA 数据
    A->>U: POST /admin/realms/acme/users，username=alice
    U->>U: createUser() 校验管理与组权限
    U->>P: profile.create() 校验并创建资料
    P->>J: 本地存储 addUser，默认选项 true / true
    J->>D: 写入 USER_ENTITY
    J->>D: 授予 default-roles-acme
    J->>D: 加入开户时的默认组并附加默认必需动作
    U-->>A: 201 Created，Location 指向新用户
```

入口依次看 [UsersResource.createUser()](../../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L143)、[DeclarativeUserProfileProvider](../../services/src/main/java/org/keycloak/userprofile/DeclarativeUserProfileProvider.java#L177)、[UserStorageManager](../../model/storage-private/src/main/java/org/keycloak/storage/UserStorageManager.java#L527) 与 [JpaUserProvider.addUser()](../../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProvider.java#L160)。
本地五参数重载中，`addDefaultRoles` **同时控制默认角色和默认组**，`addDefaultRequiredActions` 则独立决定是否附加既启用又标为默认的 Required Action，见[实现](../../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProvider.java#L141)。

| 在 `acme` 为 Alice 查询的内容 | 首次开户实测结果 |
| --- | --- |
| 直接 Realm Role | `default-roles-acme` |
| 直接 `account` Client Role | 空 |
| 有效 Realm Role | `default-roles-acme`、`offline_access`、`uma_authorization` |
| 有效 `account` Client Role | `view-profile`、`manage-account`、`manage-account-links` |
| 组成员关系 | 空 |
| 管理员权限 | 未获授，访问管理用户列表返回 403 |

`probe-admin` 通过相同的常规本地开户路径得到 `default-roles-master`，再由引导逻辑显式获得 `admin`，本次实测其直接 Realm Role 恰好为这两项。
默认角色的子角色并没有逐条复制到 `USER_ROLE_MAPPING`，详见[复合与有效角色](04-roles.md#composites)。

## 4. `service-account-sync` 是什么

`sync` 是实验中额外创建的机密客户端，不是内置 Client ID。
[ClientManager.enableServiceAccount()](../../services/src/main/java/org/keycloak/services/managers/ClientManager.java#L158) 按[固定前缀](../../common/src/main/java/org/keycloak/common/constants/ServiceAccountConstants.java#L27)构造用户名，调用 `users().addUser()`，将 `client.getId()` 写入关联用户的 `serviceAccountClientLink`。

| 标识 | 本例 | 作用 |
| --- | --- | --- |
| OAuth `client_id` | `sync` | 应用发起客户端认证时使用的公开标识 |
| 客户端内部 `id` | 运行时生成 | 管理 REST 路径和 [SERVICE_ACCOUNT_CLIENT_LINK](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserEntity.java#L124) 使用的关联键 |
| 服务账号用户名 | `service-account-sync` | 用于标识用户模型，不表示存在同名交互式登录密码 |
| `serviceAccountUserId` | 另一个用户 ID | 从客户端详情定位用户的角色、组与授权，不能拿客户端内部 ID 替代 |

**当前仓库已移除旧的 `GET /admin/realms/{realm}/clients/{id}/service-account-user`。**
本次实测旧接口返回 404，改用 [ClientResource.getClient()](../../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L217) 返回的 `serviceAccountUserId` 再读取用户，结果与[版本变更说明](../../docs/documentation/upgrading/topics/changes/changes-27_0_0.adoc#L536)一致。

1. `GET /admin/realms/acme/clients?clientId=sync`，精确匹配并取客户端内部 `id`。
2. `GET /admin/realms/acme/clients/{clientUuid}`，检查 `serviceAccountsEnabled` 和 `serviceAccountUserId`，不要仅凭开关推断用户一定存在。
3. `GET /admin/realms/acme/users/{serviceAccountUserId}` 和对应的 `groups`、`role-mappings`，核对实际获授内容。

本次在设置默认组后创建 `sync`，服务账号也加入了该组并继承父组角色；因此不应仅按“默认组里全是员工”的假设做授权。
用户列表是否包含服务账号还取决于搜索条件，[UsersResource](../../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L557) 会传入 `INCLUDE_SERVICE_ACCOUNT`，本次普通列表未列出 `sync` 的服务用户，而精确用户名搜索可以找到。

## 5. 不同开户路径的差异

- **完整 Realm 导入**：[DefaultExportImportManager.createUser()](../../model/storage-private/src/main/java/org/keycloak/storage/datastore/DefaultExportImportManager.java#L1044) 用 `false, false` 创建本地用户，再根据表示恢复角色、组和必需动作，不应假定等同于逐个调用管理端开户。
- **外部用户存储**：适配器可能在读取时追加默认角色或组，LDAP 导入模式和只读模式还需结合[用户联邦](../15-user-federation.md)检查。
- **身份代理**：首次外部登录可绑定已有账号或进入首次登录创建流程，不是只要配置了 IdP 就预生成用户。
- **用户主键**：`USER_ENTITY.ID`、OIDC `sub` 和外部员工编号的关系见[用户 ID 定制](../custom-development/01-user-id-generation.md)，不要从用户名推导数据库主键。

测试入口：[BootstrapAdminDistTest](../../quarkus/tests/integration/src/test/java/org/keycloak/it/cli/dist/BootstrapAdminDistTest.java#L64)、[ServiceAccountClientTest.testServiceAccountEnableDisable()](../../tests/base/src/test/java/org/keycloak/tests/admin/client/ServiceAccountClientTest.java#L77)、[服务账号 ID 可见性](../../tests/base/src/test/java/org/keycloak/tests/admin/client/ServiceAccountClientTest.java#L149)。
