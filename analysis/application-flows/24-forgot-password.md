# 24｜忘记密码与恢复登录凭据

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户不记得密码，无法先登录再修改密码**

- 入口：登录页 Forgot password 或 `/realms/{realm}/protocol/openid-connect/forgot-credentials`。
- 前提：Realm 允许重置密码，Reset Credentials 流程、邮件和可写的凭据存储已就绪。
- 结果：按恢复策略重设凭据，默认需重新登录。

## 背景介绍

忘记密码的用户通常无法先通过登录，再进入个人设置修改密码。
身份系统需要另外提供一条受控的恢复路径，在确认账号归属并满足恢复策略后，才允许写入新凭据。

## 使用场景

- **登录受阻**：顾客结账时记不起密码，从登录页进入恢复流程，按照邮件与页面提示完成验证，重设后再按要求登录并返回结账页。
- **从帮助中心开始恢复**：长期未使用系统的员工直接从帮助中心打开找回入口，不必先访问某个业务应用；如果只是丢失第二因素且已保存备用码，先看[恢复码登录](13-recovery-code.md)。

<a id="specs"></a>

## 标准与规范对照

| 图号.步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1.2、1.3、1.5、2.1 | [KC · 找回密码](../../docs/guides/server-admin/partials/configuring-realms/forgot-password.adoc) | 两种恢复入口由 Keycloak 定义，即使 URL 含 `openid-connect`，也不是 OIDC 标准端点 |
| 1.11、2.6 | [KC · 恢复令牌](../../services/src/main/java/org/keycloak/authentication/actiontoken/resetcred/ResetCredentialsActionTokenHandler.java#L67) | 邮件中的 `key` 用于恢复本域的认证流程 |
| 1.15、1.17、2.12、2.14 | [KC · 更新密码](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdatePassword.java#L105) | 用户通过必需动作表单写入新凭据，不是授权码兑换 |
| 1.3、1.19 | 对照：[RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1) | 即使从带客户端信息的入口进入，也不能把邮件 `key` 当作 OAuth `code` 交给令牌端点 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant M as 邮箱
    U->>B: 点击忘记密码
    alt 从登录页点击找回密码
        B->>K: GET /realms/{realm}/login-actions/reset-credentials<br/>LoginActionsService.resetCredentialsGET()<br/>沿用原认证事务<br/>〔KC〕
    else 应用直接发起
        B->>K: GET /realms/{realm}/protocol/openid-connect/forgot-credentials<br/>AuthorizationEndpoint.buildGet()<br/>使用已登记的客户端和回调<br/>〔KC〕
    end
    K-->>B: ResetCredentialChooseUser.authenticate()<br/>200 login-reset-password.ftl
    B->>K: POST /realms/{realm}/login-actions/reset-credentials<br/>LoginActionsService.resetCredentialsPOST()<br/>提交用户名或邮箱<br/>〔KC〕
    K->>S: ResetCredentialChooseUser.action()<br/>定位目标用户并检查恢复条件
    opt 符合发信条件
        K->>M: ResetCredentialEmail.authenticate()<br/>发送带动作令牌的重置链接
    end
    K-->>B: 返回统一的后续操作提示
    M-->>U: 合格用户收到邮件
    U->>B: 打开恢复链接
    B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>key 来自恢复邮件，不是 OAuth code<br/>〔KC〕
    alt 动作令牌失效或上下文不匹配
        K-->>B: 显示失效页，允许从正常入口重新开始
    else 令牌有效
        K->>S: ResetPassword.authenticate()<br/>安排 UPDATE_PASSWORD 和适用的其他动作
        K-->>B: 302 进入密码更新步骤
        B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=UPDATE_PASSWORD<br/>〔KC〕
        K-->>B: 返回 login-update-password.ftl
        B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>按生成的表单 action 提交新凭据<br/>〔KC〕
        K->>S: 校验策略并由相应凭据提供商写入
        K-->>B: AuthenticationManager.finishedRequiredActions()<br/>按策略结束本次恢复或继续原流程
    end
```

## 服务端时序：邮件中的动作令牌如何接回原流程？

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant L as LoginActionsService
    participant R as Reset Credentials 流程
    participant H as 动作令牌处理器
    participant S as 认证会话与用户存储
    B->>L: POST /realms/{realm}/login-actions/reset-credentials<br/>LoginActionsService.resetCredentialsPOST()<br/>提交恢复账号<br/>〔KC〕
    L->>R: LoginActionsService.processResetCredentials()<br/>执行账号选择与发信步骤
    R->>S: 记录账号上下文并检查冷却状态
    R->>R: ResetCredentialEmail.authenticate()<br/>满足条件才发送恢复邮件
    R-->>B: 给出统一提示，等待用户处理邮件
    B->>L: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>按邮件链接打开恢复动作<br/>〔KC〕
    L->>H: LoginActionsService.handleActionToken()<br/>校验用途，选择重置处理器
    H->>R: ResetCredentialsActionTokenHandler.handleToken()<br/>恢复对应账号的 Reset Credentials 流程
    R->>S: 核对动作令牌和当前用户，按配置设置结束标记
    R->>S: ResetPassword.authenticate()<br/>安排 UPDATE_PASSWORD 及适用的其他动作
    R-->>B: 引导进入密码设置
    B->>L: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=UPDATE_PASSWORD<br/>〔KC〕
    L-->>B: 200 login-update-password.ftl
    B->>L: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>提交密码更新表单<br/>〔KC〕
    L->>S: UpdatePassword.processAction()<br/>由对应凭据提供商完成变更
    alt 设置了 END_AFTER_REQUIRED_ACTIONS
        L-->>B: AuthenticationManager.finishedRequiredActions()<br/>完成页，不创建登录会话
    else 允许继续，且其余条件已满足
        L-->>B: 按本次身份验证上下文继续后续流程
    end
```

[ResetCredentialEmail.forceLogin()](../../services/src/main/java/org/keycloak/authentication/authenticators/resetcred/ResetCredentialEmail.java#L311) 未配置时要求所有用户重新登录，也可按配置只要求联邦用户重新登录。
[ResetPassword.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/resetcred/ResetPassword.java#L34) 安排更新密码动作，真正写入凭据的是 [UpdatePassword.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdatePassword.java#L105)。
[结束分支](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1180) 会移除本次认证会话并显示完成页，此时应用没有可用的换码结果。
[ResetPasswordTest.resetPasswordDoesNotSetEmailVerified()](../../tests/base/src/test/java/org/keycloak/tests/forms/ResetPasswordTest.java#L320) 还区分了找回密码与验证资料邮箱这两个动作。

## HTTP 请求与源码断点

| 图号.步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1.2 | `GET /realms/{realm}/login-actions/reset-credentials` | [LoginActionsService.resetCredentialsGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L444) → [LoginActionsService.processResetCredentials()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L767) |
| 1.3 | `GET /realms/{realm}/protocol/openid-connect/forgot-credentials` | [OIDCLoginProtocolService.forgotCredentialsPage()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L169) → [AuthorizationEndpoint.forgotCredentials()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L286) → [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) → [AuthorizationEndpoint.buildForgotCredential()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L463) |
| 1.5 | `POST /realms/{realm}/login-actions/reset-credentials` | [LoginActionsService.resetCredentialsPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L418) → [ResetCredentialChooseUser.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/resetcred/ResetCredentialChooseUser.java#L100) → [ResetCredentialEmail.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/resetcred/ResetCredentialEmail.java#L87) |
| 1.11、2.6 | `GET /realms/{realm}/login-actions/action-token` | [LoginActionsService.executeActionToken()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L549) → [ResetCredentialsActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/resetcred/ResetCredentialsActionTokenHandler.java#L67) |
| 1.15、2.12 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [UpdatePassword.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdatePassword.java#L97) |
| 1.17、2.14 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [UpdatePassword.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdatePassword.java#L105) |
| 2.1 | `POST /realms/{realm}/login-actions/reset-credentials` | [LoginActionsService.resetCredentialsPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L418) → [ResetCredentialChooseUser.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/resetcred/ResetCredentialChooseUser.java#L100) |

图中其他断点：

- 第 1.4 步：[ResetCredentialChooseUser.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/resetcred/ResetCredentialChooseUser.java#L62)。
- 第 1.19、2.16 步：[AuthenticationManager.finishedRequiredActions()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1162)。
- 第 2.7 步：[LoginActionsService.handleActionToken()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L571)。

## 关键判断与应用处理

图 1 第 2 步的 `GET /realms/{realm}/login-actions/reset-credentials` 除了从登录页进入，还支持在没有既有认证事务时直接打开。
[resetCredentialsGET() 的独立入口分支](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L457) 会先检查 Realm 是否允许恢复，再由 [createAuthenticationSessionForClient()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L471) 建立上下文；传入 `redirect_uri` 时需要同时提供 `client_id`，回跳地址还要经过校验。
这不同于第 3 步携带完整 OIDC 授权参数的 `GET /realms/{realm}/protocol/openid-connect/forgot-credentials`。
账号查询和真实发信是两个阶段，对外使用不暴露账号存在性的提示。
目录只读时应使用目录的恢复渠道。
找回不同于已登录用户改密 [27 已登录用户主动改密](27-change-password.md)，也不同于验证邮箱 [23 注册后验证邮箱与主动重发](23-verify-email.md)。

## 源码与验证

- [AuthorizationEndpoint.buildForgotCredential()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L463)、[ResetCredentialChooseUser.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/resetcred/ResetCredentialChooseUser.java#L100) 和 [ResetCredentialEmail.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/resetcred/ResetCredentialEmail.java#L87) 发起恢复，[ResetCredentialsActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/resetcred/ResetCredentialsActionTokenHandler.java#L67) 恢复执行。
- 参考 [ResetPasswordTest.resetPasswordByEmail()](../../tests/base/src/test/java/org/keycloak/tests/forms/ResetPasswordTest.java#L310)、[ResetPasswordUserEnumerationTest.resetPasswordAnswersTheSameForEveryUser()](../../tests/base/src/test/java/org/keycloak/tests/forms/ResetPasswordUserEnumerationTest.java#L79) 与 [默认重登入口](../../docs/guides/server-admin/partials/configuring-realms/forgot-password.adoc)。

验收：检查邮件过期、用户主动返回、不同浏览器和已有 OTP 的恢复行为，确认重置完成后没有未经验证的业务会话。
