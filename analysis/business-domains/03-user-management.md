# 03｜用户、用户资料与组管理

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/managing-users.adoc)

**同一个员工有多个邮箱和部门属性，哪些字段可以让员工自助修改？**

用户账户是 Realm 中可被识别的主体，User Profile 定义字段规则，Group 表示成员关系，Role 表示被赋予的能力。
以 `employeeId` 和 `preferredLanguage` 为例，前者由人事系统维护，后者可以允许员工自行修改。

## 先定义资料规则，再管理账号

1. 在 **Realm settings → User profile** 定义属性名、是否多值、校验器和对管理员与普通用户分别生效的读写权限。
2. 明确字段是否在注册时必填、登录后补全，还是仅面向请求特定 scope 的应用；不要让员工能修改用于自动授权的部门或职级。
3. 在 **Users** 创建或查找用户，区分账号启用、邮箱已验证、已配置密码和待执行动作，四种状态互不替代。
4. 在 **Groups** 维护组树，按组赋予共用角色；对例外授权保留独立记录，便于调岗时核对。
5. 只有应用确实需要时才配置协议映射器输出字段，User Profile 允许查看不等于该字段已经写入令牌。

## 从同一个字段看三条路径

| 动作 | 入口 | 核心实现 |
| --- | --- | --- |
| 管理属性定义 | `GET` 或 `PUT /admin/realms/{realm}/users/profile` | [UserProfileResource.setAndGetConfiguration()](../../services/src/main/java/org/keycloak/services/resources/admin/UserProfileResource.java#L120) 与 [DeclarativeUserProfileProvider.setConfiguration()](../../services/src/main/java/org/keycloak/userprofile/DeclarativeUserProfileProvider.java#L229) |
| 创建或更新用户 | `POST /admin/realms/{realm}/users`，`PUT …/users/{id}` | [UsersResource.createUser()](../../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L143) 创建 `USER_API` 上下文，[UserResource.updateUser()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L206) 区分是否提交属性集合 |
| 用户自助修改 | `POST /realms/{realm}/account` | [AccountRestService.updateAccount()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L158) 使用账户上下文，经过 [DefaultUserProfile.validate()](../../server-spi-private/src/main/java/org/keycloak/userprofile/DefaultUserProfile.java#L81) 校验 |

对 `PUT` 请求不要默认采用“只改传进来的一个属性”的语义。
当前管理端实现区分省略 `attributes` 与显式传入属性集合，批量更新前应核对合并和删除行为。
持久化字段与多值属性见 [用户模型图](../14-model-relationships.md#domain-1)。

## 验收与边界

- 管理员写入 `employeeId` 后，员工应能按规则查看但不能改动；检查 UI 和直接 API 两条路径，而不是仅看输入框是否灰色。
- 分别确认新增用户、重复用户名、缺失必填字段、已存在用户更新四种行为，参考 [UserCreateTest.createDuplicatedUser1()](../../tests/base/src/test/java/org/keycloak/tests/admin/user/UserCreateTest.java#L103) 与 [AccountRestServiceWithUserProfileTest.testGetUserProfileMetadata_RoAccessToNameFields()](../../tests/base/src/test/java/org/keycloak/tests/account/AccountRestServiceWithUserProfileTest.java#L181)。
- 若属性来自 LDAP，用户资料规则之外还要核对存储提供商和属性 Mapper 的只读设置。

关联领域：[04 身份生命周期管理](04-identity-lifecycle.md) · [05 用户联邦与外部存储](05-user-federation.md) · [14 账户控制台与用户自助服务](14-account-console.md)。
