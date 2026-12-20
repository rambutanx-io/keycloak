# 80｜受权应用代建用户与首次激活

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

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
    G->>K: GET /admin/realms/{realm}/users<br/>UsersResource.getUsers()<br/>按约定的账号标识查询，使用管理服务身份
    K->>S: 按本域和既有标识查找用户
    K-->>G: 返回允许访问的结果
    alt 已存在或并发创建冲突
        G->>G: 对账已有身份，不按同名直接接管或重复创建
    else 新账号
        G->>K: POST /admin/realms/{realm}/users<br/>UsersResource.createUser()<br/>提交经批准的用户初始属性
        K->>S: UsersResource.createUser()<br/>核对创建权限，建立用户资料和初始关联
        K-->>G: 201 和新资源位置，不是员工的登录凭据
        G->>K: PUT /admin/realms/{realm}/users/{user-id}/execute-actions-email<br/>UserResource.executeActionsEmail()<br/>提交初始化动作列表，本例要求 UPDATE_PASSWORD
        K->>M: UserResource.executeActionsEmail()<br/>根据当前用户和客户端生成带时限的动作链接
        M-->>U: 员工收到邮件
        U->>B: 访问受信的动作链接
        B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>使用邮件中的 key，不是应用授权码
        opt 新会话要求再次确认
            K-->>B: 200 展示待办动作清单
            B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>访问确认页提供的 actionUri
        end
        K-->>B: 引导至初始化表单
        B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>进入待办步骤
        K-->>B: 200 login-update-password.ftl
        B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>设置初始密码
        K-->>B: 返回初始化结果，提示从业务应用重新登录
        B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>应用新建授权事务并打开登录入口
        K-->>B: 依据本次会话和客户端要求返回认证页或授权结果
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1 | `GET /admin/realms/{realm}/users` | [UsersResource.getUsers()](../../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L286) |
| 5 | `POST /admin/realms/{realm}/users` | [UsersResource.createUser()](../../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L143) → [DefaultUserProfile.create()](../../server-spi-private/src/main/java/org/keycloak/userprofile/DefaultUserProfile.java#L96) |
| 8 | `PUT /admin/realms/{realm}/users/{user-id}/execute-actions-email` | [UserResource.executeActionsEmail()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1159) |
| 12、14 | `GET /realms/{realm}/login-actions/action-token` | [LoginActionsService.executeActionToken()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L549) → [ExecuteActionsActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/execactions/ExecuteActionsActionTokenHandler.java#L87) |
| 16 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [UpdatePassword.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdatePassword.java#L97) |
| 18 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [UpdatePassword.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdatePassword.java#L105) |
| 20 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) |

## 关键判断与应用处理

与 [20 从登录页进入自助注册](20-register-from-login.md) 的用户注册不同，管理员建号成功并不产生用户登录。
批量供应可采用 [SCIM](../business-domains/19-identity-provisioning.md)，不能重复在 LDAP 和本地创建同名身份。
首次操作邮件可用 [25 受权应用发送初始化或必需操作邮件](25-admin-action-email.md)，原应用最终仍要发起自己的授权事务。

## 源码与验证

- [UsersResource.createUser()](../../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L143) → [DefaultUserProfile.create()](../../server-spi-private/src/main/java/org/keycloak/userprofile/DefaultUserProfile.java#L96)，后续 [UserResource.executeActionsEmail()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1159)。
- 参考 [UserCreateTest.createUserWithTemporaryCredentials()](../../tests/base/src/test/java/org/keycloak/tests/admin/user/UserCreateTest.java#L275)、[UserCreateTest.createDuplicatedUser1()](../../tests/base/src/test/java/org/keycloak/tests/admin/user/UserCreateTest.java#L103) 和 [UserEmailTest.sendResetPasswordEmailSuccess()](../../tests/base/src/test/java/org/keycloak/tests/admin/user/UserEmailTest.java#L173)。

验收：检查用户创建、重复提交处理、邀请完成以及首次授权成功四个状态，验证未激活用户没有提前获得业务访问。
