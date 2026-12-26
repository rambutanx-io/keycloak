# Keycloak 默认对象与权限：从空库到第一个业务用户

[源码阅读指南](../README.md) · [模型关系图](../14-model-relationships.md) · [管理请求链路](../09-admin-realm.md) · [本次实验与复核方法](06-verification.md)

**新建业务 Realm 会生成一批可用的客户端和角色，但不会自动创建业务用户、管理员、部门组或应用访问策略。**
用 `master` 的管理员打开 `acme`，不表示这个管理员被复制进 `acme`；普通用户能够管理自己的资料，也不表示他能使用管理接口修改其他用户。
本目录逐一回答对象由谁创建、保存在哪里、谁默认获得、通过哪个接口使用，以及如何核对真实运行结果。

## 1. 按问题选文档

| 分篇 | 最适合回答的问题 | 首个源码入口 |
| --- | --- | --- |
| [01 用户与服务账号](01-users.md) | 有没有默认管理员密码，`temp-admin`、`service-account-*` 从哪里来，新用户自动得到什么 | [ApplianceBootstrap](../../services/src/main/java/org/keycloak/services/managers/ApplianceBootstrap.java#L70) |
| [02 内置 Client ID 与 Client Scope](02-clients.md) | 六个客户端各有什么用，`master-realm`、`acme-realm` 在哪里，管理令牌为什么需要额外 Scope | [RealmManager](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L144) |
| [03 Group、默认组与继承](03-groups.md) | 为什么组列表一开始为空，谁会被加入默认组，取消默认组会不会撤权 | [JpaUserProvider.addUser()](../../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProvider.java#L123) |
| [04 Realm Role 与 Client Role 字典](04-roles.md) | 哪些角色只是预置、哪些自动授予，`realm-admin` 和 `admin` 差在哪里 | [AdminRoles](../../server-spi-private/src/main/java/org/keycloak/models/AdminRoles.java#L66) |
| [05 权限、接口与授权判断](05-permissions.md) | 为什么能搜索却看不到用户，如何区分账户自助、管理员 RBAC、细粒度管理权限与应用授权 | [AdminPermissions.evaluator()](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/AdminPermissions.java#L40) |
| [06 验证记录与检查步骤](06-verification.md) | 怎样用本机构建、管理 REST、对照账号与内置测试复核 | [RealmDefaultConfigTest](../../tests/base/src/test/java/org/keycloak/tests/admin/realm/RealmDefaultConfigTest.java#L173) |
| [07 管理域与业务域隔离](07-realm-isolation.md) | `master` 用户如何只管 `acme`，本域管理员为什么不能跨域，如何将客服限制到某个部门 | [MgmtPermissions.hasOneAdminRoleUnfiltered()](../../services/src/main/java/org/keycloak/services/resources/admin/fgap/MgmtPermissions.java#L174) |

## 2. 首次启动与新建 Realm 的实测快照

如果要为平台运维、客户管理员和部门客服划分权限，先看 [07 的跨域权限矩阵](07-realm-isolation.md#matrix)和[仅允许查看指定组成员的配置](07-realm-isolation.md#fgap)。

基线为本仓库 `code-analysis` 的 `ca03fde7ba`，业务源码基线 `f6404f22b0`，版本 [999.0.0-SNAPSHOT](../../pom.xml#L28)。
本次使用本机 `start-dev`、空 H2 内存库、`cache=local`、当前默认功能集，明确传入一个引导用户名 `probe-admin` 和随机密码，没有导入现成业务数据。
第一次读取只有 `master`，第二次仅通过 `POST /admin/realms` 提交 `{"realm":"acme","enabled":true}`，下面是创建任何业务用户、组、额外客户端和开启细粒度授权之前的结果。

| 对象 | 首次启动的 `master` | 新建的 `acme` | 创建 `acme` 后 `master` 的变化 |
| --- | --- | --- | --- |
| 普通用户列表 | 1 个显式引导的临时管理员 | 0 | 未复制用户 |
| 业务组 / 默认组 | 0 / 0 | 0 / 0 | 不变 |
| Client | 6 | 6 | 增至 7，新增 `acme-realm` |
| Realm Role | 5 | 3 | 角色名不变，`admin` 组合内容变化 |
| Client Role 定义合计 | 30：`account` 8、`broker` 1、`master-realm` 21 | 31：`account` 8、`broker` 1、`realm-management` 22 | 新增 `acme-realm` 下的 21 个角色 |
| 默认复合角色的直接子角色 | 4 | 4 | 不变 |
| Client Scope 定义 | 16 | 16 | 不因新增管理客户端而多一套定义 |
| `adminPermissionsEnabled` | `false` | `false` | 仍为 `false` |

这里按所属容器计角色定义，组合边不重复计为角色，`master` 新增 21 个 Client Role 的数量根据新增管理容器的创建逻辑计算。
数量不是跨版本契约，尤其不能把 [Constants.defaultClients](../../server-spi-private/src/main/java/org/keycloak/models/Constants.java#L50) 当作逐项必建清单。

## 3. 两个 Realm、两种管理身份

```mermaid
flowchart TB
    subgraph M[master 管理域]
        U[显式引导的 probe-admin] --> A[Realm Role: admin]
        A --> C[create-realm]
        A --> MR[master-realm 的管理角色]
        A --> AR[acme-realm 的管理角色]
    end
    subgraph B[acme 业务域]
        Local[另行授权的本地管理员] --> RA[realm-management:realm-admin]
        Alice[普通本地用户 Alice] --> DR[default-roles-acme]
        DR --> Self[account 自助角色]
        DR --> Extra[offline_access 与 uma_authorization]
        LocalRoles[realm-management 的具体管理角色]
        RA --> LocalRoles
    end
    AR --> Mgmt[管理 acme 的接口]
    LocalRoles --> Mgmt
    Self --> Me[管理自己的账户]
```

图中 `Alice` 和本地管理员是后续实验或配置的身份，不属于初始清单。
`master` 的 `acme-realm` 与 `acme` 的 `realm-management` 是两个不同客户端，前者承载跨域授权，后者承载本域授权。
相同的 `view-users` 字符串出现在两处，并不意味着角色 ID、授予对象和授权来源相同。

## 4. 两条初始化入口不能混为一谈

```mermaid
sequenceDiagram
    autonumber
    participant Q as Quarkus 启动
    participant A as ApplianceBootstrap
    participant R as RealmManager
    participant K as Keycloak 数据层
    participant U as 管理端调用方
    Q->>A: isNewInstall() 检查管理域是否存在
    A->>R: createRealm() 创建 master
    R->>K: 建立默认角色、管理与账户客户端、Scope
    opt 显式提供引导凭据
        Q->>A: createTemporaryAdmin() 调用引导逻辑
        A->>K: 创建用户或服务账号并授予 master 的 admin
    end
    U->>Q: POST /admin/realms 创建 acme
    Q->>R: 经 ExportImportManager 与事件进入 importRealm()
    R->>K: 在 master 关联 acme-realm
    R->>K: 补齐缺少的客户端、角色、Scope 和其他默认配置
    Q-->>U: 201 Created，不自动创建 acme 管理员
```

- **首次启动**：[KeycloakApplication.bootstrap()](../../services/src/main/java/org/keycloak/services/resources/KeycloakApplication.java#L141) 判断全新安装及是否包含管理域导入，常规空库路径调用 [createMasterRealm()](../../services/src/main/java/org/keycloak/services/managers/ApplianceBootstrap.java#L70) → [RealmManager.createRealm()](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L130)。
- **管理 REST 新建**：[RealmsAdminResource.importRealm()](../../services/src/main/java/org/keycloak/services/resources/admin/RealmsAdminResource.java#L167) → [DefaultExportImportManager.importRealm()](../../model/storage-private/src/main/java/org/keycloak/storage/datastore/DefaultExportImportManager.java#L202) → [RealmManagerProviderFactory 事件监听](../../services/src/main/java/org/keycloak/services/managers/RealmManagerProviderFactory.java#L52) → [RealmManager.importRealm()](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L611)。
- **已有导出文件**：[导入分支](../../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L656)检查 `defaultRole`、已有客户端、角色和 Scope 再决定补建哪些内容，不能把本页空白快照当作覆盖模板。

## 5. 如何判断“默认”属于哪一种

| 用语 | 示例 | 核对方法 |
| --- | --- | --- |
| 内置定义 | `account:delete-account` | 查角色容器里的定义，不代表任何用户已获授 |
| 默认授予 | `default-roles-acme` | 查用户直接映射，再递归查组合角色 |
| 有效继承 | `account:manage-account-links` | 沿 `manage-account` 的组合边查找，不要求有单独的用户映射行 |
| 按配置初始化 | `admin-permissions`、服务账号用户 | 核对 Realm 或客户端开关及对应生命周期 |
| 按需回退 | `_system` | 看系统操作是否触发了 `account` 不可用时的回退逻辑 |
| 业务自定义 | `/staff/readers`、`orders-api`、`staff-reader` | 仅用于示例，初始清单中不存在 |

判断权限时应至少同时记录**身份所在 Realm、目标 Realm、角色容器、角色名、所用客户端和具体 API 操作**，不能只凭控制台的一项显示名称下结论。
