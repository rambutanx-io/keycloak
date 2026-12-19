# 80｜受权应用代建用户与首次激活

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**HR 门户要提前建立员工账号，然后让员工本人完成首次登录**

- 入口：受权后端 `POST /admin/realms/{realm}/users` 或 SCIM 供应。
- 前提：调用方是最小权限的受信管理服务，已明确账号的权威来源和唯一标识，不能把管理凭据发给浏览器。
- 结果：创建用户资源，后续激活与应用登录仍需分开确认。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant G as 管理服务
    participant K as Keycloak
    participant S as 会话与用户存储
    participant M as 邮箱
    participant U as 用户
    participant B as 浏览器
    G->>K: 以受权客户端身份查询是否已有目标账号
    K->>S: 按本域和既有标识查找用户
    K-->>G: 返回允许访问的结果
    alt 已存在或并发创建冲突
        G->>G: 对账已有身份，不按同名直接接管或重复创建
    else 新账号
        G->>K: POST 管理用户接口，提供批准的初始属性
        K->>S: 验证权限、资料并建立用户
        K-->>G: 201 和新资源位置，不是员工的登录凭据
        G->>K: 按策略安排首登动作或邀请
        K->>M: 发送可用的初始化链接
        M-->>U: 员工收到邮件
        U->>B: 访问受信的动作链接
        B->>K: 完成动作后由正常应用入口发起登录
        K-->>B: 依据账号状态返回新的认证或授权结果
    end
```

## 关键判断与应用处理

与 [20 从登录页进入自助注册](20-register-from-login.md) 的用户注册不同，管理员建号成功并不产生用户登录。
批量供应可采用 [SCIM](../business-domains/19-identity-provisioning.md)，不能重复在 LDAP 和本地创建同名身份。
首次操作邮件可用 [25 受权应用发送初始化或必需操作邮件](25-admin-action-email.md)，原应用最终仍要发起自己的授权事务。

## 源码与验证

- [UsersResource.createUser()](../../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L143) → [DefaultUserProfile.create()](../../server-spi-private/src/main/java/org/keycloak/userprofile/DefaultUserProfile.java#L96)，后续 [UserResource.executeActionsEmail()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1159)。
- 参考 [UserCreateTest.createUserWithTemporaryCredentials()](../../tests/base/src/test/java/org/keycloak/tests/admin/user/UserCreateTest.java#L275)、[UserCreateTest.createDuplicatedUser1()](../../tests/base/src/test/java/org/keycloak/tests/admin/user/UserCreateTest.java#L103) 和 [UserEmailTest.sendResetPasswordEmailSuccess()](../../tests/base/src/test/java/org/keycloak/tests/admin/user/UserEmailTest.java#L173)。

验收：检查用户创建、重复提交处理、邀请完成以及首次授权成功四个状态，验证未激活用户没有提前获得业务访问。
