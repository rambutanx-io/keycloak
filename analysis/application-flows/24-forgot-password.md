# 24｜忘记密码与恢复登录凭据

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户不记得密码，无法先登录再修改密码**

- 入口：登录页 Forgot password 或 `O/forgot-credentials`。
- 前提：Realm 允许重置密码，Reset Credentials 流程、邮件和可写的凭据存储已就绪。
- 结果：按恢复策略重设凭据，默认需重新登录。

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
    B->>K: 访问生成的 L/reset-credentials 或携带授权参数的 O/forgot-credentials
    K-->>B: 返回账号识别表单
    B->>K: POST L/reset-credentials，输入用户名或邮箱
    K->>S: 定位目标用户并检查恢复条件
    opt 符合发信条件
        K->>M: 发送有时效的重置链接
    end
    K-->>B: 返回统一的后续操作提示
    M-->>U: 合格用户收到邮件
    U->>B: 打开恢复链接
    B->>K: GET L/action-token
    alt 动作令牌失效或上下文不匹配
        K-->>B: 显示失效页，允许从正常入口重新开始
    else 令牌有效
        K-->>B: 引导完成密码及策略要求的其他凭据重设
        B->>K: 提交恢复页或必需动作表单
        K->>S: 校验策略并由相应凭据提供商写入
        K-->>B: 按恢复配置重新登录或继续原流程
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
    B->>L: POST L/reset-credentials
    L->>R: 执行账号选择和发信步骤
    R->>S: 记录账号上下文并检查冷却状态
    R->>R: 符合投递条件时发送受时效限制的恢复链接
    R-->>B: 给出统一提示，等待用户处理邮件
    B->>L: 在邮件中打开 L/action-token
    L->>H: 校验动作用途并选择 ResetCredentialsActionTokenHandler
    H->>R: 使用对应账号上下文恢复 Reset Credentials
    R->>S: 核对动作令牌和当前用户，按配置设置结束标记
    R->>S: 安排 UPDATE_PASSWORD 和适用的其他动作
    R-->>B: 返回密码更新表单
    B->>L: POST L/required-action
    L->>S: 委托凭据提供商完成变更
    alt 设置了 END_AFTER_REQUIRED_ACTIONS
        L-->>B: 完成页，不自动签发用户登录会话
    else 允许继续，且其余条件已满足
        L-->>B: 按本次身份验证上下文继续后续流程
    end
```

[ResetCredentialEmail.forceLogin()](../../services/src/main/java/org/keycloak/authentication/authenticators/resetcred/ResetCredentialEmail.java#L311) 未配置时要求所有用户重新登录，也可按配置只要求联邦用户重新登录。
[ResetPassword.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/resetcred/ResetPassword.java#L34) 安排更新密码动作，真正写入凭据的是 [UpdatePassword.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdatePassword.java#L105)。
[结束分支](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1180) 会移除本次认证会话并显示完成页，此时应用没有可用的换码结果。
[ResetPasswordTest.resetPasswordDoesNotSetEmailVerified()](../../tests/base/src/test/java/org/keycloak/tests/forms/ResetPasswordTest.java#L320) 还区分了找回密码与验证资料邮箱这两个动作。

## 关键判断与应用处理

账号查询和真实发信是两个阶段，对外使用不暴露账号存在性的提示。
目录只读时应使用目录的恢复渠道。
找回不同于已登录用户改密 [27 已登录用户主动改密](27-change-password.md)，也不同于验证邮箱 [23 注册后验证邮箱与主动重发](23-verify-email.md)。

## 源码与验证

- [AuthorizationEndpoint.buildForgotCredential()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L463)、[ResetCredentialChooseUser.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/resetcred/ResetCredentialChooseUser.java#L100) 和 [ResetCredentialEmail.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/resetcred/ResetCredentialEmail.java#L87) 发起恢复，[ResetCredentialsActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/resetcred/ResetCredentialsActionTokenHandler.java#L67) 恢复执行。
- 参考 [ResetPasswordTest.resetPasswordByEmail()](../../tests/base/src/test/java/org/keycloak/tests/forms/ResetPasswordTest.java#L310)、[ResetPasswordUserEnumerationTest.resetPasswordAnswersTheSameForEveryUser()](../../tests/base/src/test/java/org/keycloak/tests/forms/ResetPasswordUserEnumerationTest.java#L79) 与 [默认重登入口](../../docs/guides/server-admin/partials/configuring-realms/forgot-password.adoc)。

验收：检查邮件过期、用户主动返回、不同浏览器和已有 OTP 的恢复行为，确认重置完成后没有未经验证的业务会话。
