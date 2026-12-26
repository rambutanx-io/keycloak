# 80｜受权应用代建用户与首次激活

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**HR 门户要提前建立员工账号，然后让员工本人完成首次登录**

- 入口：受权后端 `POST /admin/realms/{realm}/users` 或 SCIM 供应。
- 前提：调用方是最小权限的受信管理服务，已明确账号的权威来源和唯一标识，不能把管理凭据发给浏览器。
- 结果：创建用户资源，后续激活与应用登录仍需分开确认。

## 背景介绍

企业通常先由人事或合作方管理系统确认谁有资格开户，再让本人完成设密、验证和首次登录。
因此管理服务成功创建一条用户记录，只表示身份档案已经存在，不能据此认定员工已经激活账号或进入某个业务系统。

## 使用场景

- **新员工入职**：HR 审批通过后，受信后端按员工唯一标识核对现有账号，创建缺失记录并[发送初始化邮件](25-admin-action-email.md)，员工本人完成操作后再从工作台登录。
- **重复收到开户通知**：上次导入中途超时，开户服务再次收到同一员工记录时先核对身份和已有进度，只补做遗漏的步骤，避免重复建号或接管同名用户。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1、5、8 | [KC · 管理 API](../business-domains/25-administration.md) | 本图为 Admin REST 查人、建号和安排邮件，不是用户自助注册或动态客户端注册 |
| 12、14、16、18 | [KC · 动作邮件](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1159) | 由 Keycloak 消费动作令牌并处理初始密码表单，不授予 HR 服务员工身份 |
| 20 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1) | 员工从正常应用重新发起认证时，才进入本图的 OIDC 登录请求 |
| 5 | 对照：[RFC 7643 · SCIM Schema](../standards/rfc-7643.md) [§4.1](https://www.rfc-editor.org/rfc/rfc7643.html#section-4.1)；对照：[RFC 7644 · SCIM Protocol](../standards/rfc-7644.md) [§3.3](https://www.rfc-editor.org/rfc/rfc7644.html#section-3.3) | 若改用 SCIM，用户字段与创建请求分别对应这两份 RFC；图中的管理接口不同于 `POST /realms/{realm}/scim/v2/Users` |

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
    G->>K: GET /admin/realms/{realm}/users<br/>UsersResource.getUsers()<br/>按约定的账号标识查询，使用管理服务身份<br/>〔KC〕
    K->>S: 按本域和既有标识查找用户
    K-->>G: 返回允许访问的结果
    alt 已存在或并发创建冲突
        G->>G: 对账已有身份，不按同名直接接管或重复创建
    else 新账号
        G->>K: POST /admin/realms/{realm}/users<br/>UsersResource.createUser()<br/>提交经批准的用户初始属性<br/>〔KC〕
        K->>S: UsersResource.createUser()<br/>核对创建权限，建立用户资料和初始关联
        K-->>G: 201 和新资源位置，不是员工的登录凭据
        G->>K: PUT /admin/realms/{realm}/users/{user-id}/execute-actions-email<br/>UserResource.executeActionsEmail()<br/>提交初始化动作列表，本例要求 UPDATE_PASSWORD<br/>〔KC〕
        K->>M: UserResource.executeActionsEmail()<br/>根据当前用户和客户端生成带时限的动作链接
        M-->>U: 员工收到邮件
        U->>B: 访问受信的动作链接
        B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>使用邮件中的 key，不是应用授权码<br/>〔KC〕
        opt 新会话要求再次确认
            K-->>B: 200 展示待办动作清单
            B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>访问确认页提供的 actionUri<br/>〔KC〕
        end
        K-->>B: 引导至初始化表单
        B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>进入待办步骤<br/>〔KC〕
        K-->>B: 200 login-update-password.ftl
        B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>设置初始密码<br/>〔KC〕
        K-->>B: 返回初始化结果，提示从业务应用重新登录
        B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>应用新建授权事务并打开登录入口<br/>〔OIDC Core〕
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
