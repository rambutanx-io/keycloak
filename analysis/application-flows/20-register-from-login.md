# 20｜从登录页进入自助注册

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**新用户在应用登录页发现自己还没有账号**

- 入口：登录表单中的注册链接 → `/realms/{realm}/login-actions/registration`。
- 前提：Realm 允许该用户注册，已绑定 Registration Flow，用户资料与密码策略已配置。
- 结果：创建本域用户，满足后续要求后继续原应用授权。

## 背景介绍

新访客往往在结账、收藏或查看进度时才意识到自己没有账号，之前已经从业务页面发起了一次登录。
从 Keycloak 登录页转入注册，可以沿用本次应用和回调信息，避免用户注册后找不到原来要办的事情。

## 使用场景

- **结账时发现没有账号**：顾客从购物车进入登录页后选择注册，完成必要的验证再回到商城，由商城恢复原购物车并请用户确认订单。
- **多个应用共用注册规则**：学习平台和考试系统共用同一个 Realm 的注册页，统一收集必填资料；若产品首页已有明确的“立即注册”按钮，可让它[直接打开注册体验](21-register-direct.md)。

<a id="specs"></a>

## 标准与规范对照

| 图号.步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1.4、1.24、1.25、1.26 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1)；[RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1) | 应用原本发起登录；完成注册和必需动作后才回到原授权码事务 |
| 1.4、1.26 | [RFC 7636 · PKCE](../standards/rfc-7636.md) [§4.3](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.3)、[§4.5](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.5) | 注册页面没有另建应用授权请求，换码时仍使用原事务的 verifier |
| 1.8、1.11、1.17、1.19、1.21、1.23、2.1、2.7 | [KC · 自助注册](../../docs/guides/server-admin/partials/managing-users/con-user-registration.adoc) | 注册链接、表单动作、验证邮箱后再设密码都是本域实现，点击注册链接并不自动构成 `prompt=create` 请求 |
| 1.8 | 对照：[Initiating User Registration via OIDC 1.0](../standards/oidc-prompt-create.md) [§4.1](https://openid.net/specs/openid-connect-prompt-create-1_0.html#section-4.1) | 只有应用向授权端点传 `prompt=create` 才对应直接注册扩展，见 [第 21 篇](21-register-direct.md) |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>B: 点击应用登录
    B->>W: GET /orders（应用示例）
    W-->>B: 跳转到授权端点
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>client_id、redirect_uri、state 和 PKCE<br/>〔OIDC Core · RFC 6749 · RFC 7636〕
    K->>S: AuthorizationEndpointBase.createAuthenticationSession()<br/>建立本次认证进度
    K-->>B: UsernamePasswordForm.authenticate()<br/>登录页给出服务端生成的注册链接
    U->>B: 选择注册
    B->>K: GET /realms/{realm}/login-actions/registration<br/>LoginActionsService.registerPage()<br/>携带 tab_id、client_id 等上下文<br/>〔KC〕
    K-->>B: RegistrationPage.render()<br/>按 User Profile 渲染 register.ftl
    U->>B: 填写资料与允许的凭据
    B->>K: POST /realms/{realm}/login-actions/registration<br/>LoginActionsService.processRegister()<br/>提交资料和当前表单字段<br/>〔KC〕
    K->>K: FormAuthenticationFlow.processAction()<br/>先校验所有适用的 FormAction
    alt 资料不合法或账号冲突
        K-->>B: 返回可修正的提示，不发授权码
    else 注册成功
        K->>S: RegistrationUserCreation.success()<br/>建立账号与关联
        K->>S: RegistrationPassword.success()<br/>按策略保存密码或安排后续设置
        opt Realm 要求邮箱验证或其他必需操作
            K-->>B: 302 转入必需动作，本例先验证邮箱
            B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=VERIFY_EMAIL<br/>〔KC〕
            K-->>B: 显示邮箱验证说明
            B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>用户在原浏览器打开验证链接<br/>〔KC〕
            opt 需要继续设置密码
                K-->>B: 302 指向下一项必需动作
                B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=UPDATE_PASSWORD<br/>〔KC〕
                K-->>B: 200 login-update-password.ftl
                B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>提交初始密码<br/>〔KC〕
            end
        end
        K-->>B: OIDCLoginProtocol.authenticated()<br/>其他条件满足后 302 回调<br/>〔OIDC Core · RFC 6749〕
        B->>W: GET /callback（应用示例），校验本次 state<br/>〔OIDC Core · RFC 6749〕
        W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>使用本次 code、verifier 和客户端认证<br/>〔OIDC Core · RFC 6749 · RFC 7636〕
        K-->>W: 返回令牌或换码错误
    end
```

## 服务端时序：为什么注册页有时没有密码框？

本版本的[内置注册流程](../../server-spi-private/src/main/java/org/keycloak/models/utils/DefaultAuthenticationFlows.java#L82) 将用户创建和密码设置拆成两个表单动作。
两者不是提交一项就写入一项，而是先收集各动作的验证结果，再执行通过校验的成功回调。

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant F as FormAuthenticationFlow
    participant U as RegistrationUserCreation
    participant P as RegistrationPassword
    participant S as 用户与认证会话
    B->>F: GET /realms/{realm}/login-actions/registration<br/>LoginActionsService.registerPage()<br/>从登录页进入注册表单<br/>〔KC〕
    F->>P: RegistrationPassword.buildPage()<br/>判断是否需要先验证邮箱
    alt 启用邮箱验证且不强制在注册页设置密码
        P->>S: 写入延后设置密码的认证 Note
        F-->>B: 展示资料字段，暂不展示密码字段
    else 在注册表单收集密码
        P-->>F: 标记 passwordRequired
        F-->>B: 展示资料、密码与确认字段
    end
    B->>F: POST /realms/{realm}/login-actions/registration<br/>LoginActionsService.processRegister()<br/>先验证，再按顺序调用 success<br/>〔KC〕
    F->>U: RegistrationUserCreation.validate()<br/>校验资料、唯一性和邀请条件
    F->>P: RegistrationPassword.validate()<br/>按当前分支校验密码或跳过该项
    alt 存在校验错误
        F-->>B: 合并字段错误并重绘表单，不执行成功回调
    else 校验全部通过
        F->>U: RegistrationUserCreation.success()<br/>调用 profile.create()
        U->>S: 创建用户并记录 NEW_USER_REGISTERED，关联当前身份
        F->>P: RegistrationPassword.success()<br/>读取刚创建的用户和认证 Note
        alt 延迟设置密码
            P->>S: 给用户添加 UPDATE_PASSWORD
            F-->>B: 后续先验证邮箱，再设置密码
        else 当前表单设置密码
            P->>S: 委托用户凭据管理器写入密码
            F-->>B: 继续未完成的验证、同意或应用回调
        end
    end
```

- [RegistrationPassword.isVerifyEmail()](../../services/src/main/java/org/keycloak/authentication/forms/RegistrationPassword.java#L139) 同时考虑 Realm 的邮箱验证开关和 `VERIFY_EMAIL` 是否为默认动作，`always_set_password_on_register_form=true` 可以改变表单行为。
- [FormAuthenticationFlow.processAction()](../../services/src/main/java/org/keycloak/authentication/FormAuthenticationFlow.java#L179) 在收集到错误时重新渲染表单，全部成功才[依次调用各动作](../../services/src/main/java/org/keycloak/authentication/FormAuthenticationFlow.java#L256)。
- [RegistrationPassword.success()](../../services/src/main/java/org/keycloak/authentication/forms/RegistrationPassword.java#L113) 在延迟分支添加更新密码动作，直接写入密码失败时也会添加该动作。

测试中的实际顺序是 `REGISTER` → `SEND_VERIFY_EMAIL` → `VERIFY_EMAIL` → 设置密码 → 获得授权码。
对照 [默认先验证邮箱的断言](../../tests/base/src/test/java/org/keycloak/tests/forms/RegisterWithEmailVerificationTest.java#L289) 和 [在注册页直接设置密码的断言](../../tests/base/src/test/java/org/keycloak/tests/forms/RegisterWithEmailVerificationTest.java#L338)，再跟读 [23 邮箱验证](23-verify-email.md)。

## HTTP 请求与源码断点

| 图号.步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1.4 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) |
| 1.8 | `GET /realms/{realm}/login-actions/registration` | [LoginActionsService.registerPage()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L787) → [LoginActionsService.processRegistration()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L774) |
| 1.11 | `POST /realms/{realm}/login-actions/registration` | [LoginActionsService.processRegister()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L806) → [FormAuthenticationFlow.processAction()](../../services/src/main/java/org/keycloak/authentication/FormAuthenticationFlow.java#L179) → [RegistrationUserCreation.success()](../../services/src/main/java/org/keycloak/authentication/forms/RegistrationUserCreation.java#L138) |
| 1.17 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [VerifyEmail.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/VerifyEmail.java#L98) |
| 1.19 | `GET /realms/{realm}/login-actions/action-token` | [LoginActionsService.executeActionToken()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L549) → [VerifyEmailActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/verifyemail/VerifyEmailActionTokenHandler.java#L82) |
| 1.21 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [UpdatePassword.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdatePassword.java#L97) |
| 1.23 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [UpdatePassword.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdatePassword.java#L105) |
| 1.26 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |
| 2.1 | `GET /realms/{realm}/login-actions/registration` | [LoginActionsService.registerPage()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L787) → [LoginActionsService.processRegistration()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L774) → [FormAuthenticationFlow.renderForm()](../../services/src/main/java/org/keycloak/authentication/FormAuthenticationFlow.java#L302) |
| 2.7 | `POST /realms/{realm}/login-actions/registration` | [LoginActionsService.processRegister()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L806) → [FormAuthenticationFlow.processAction()](../../services/src/main/java/org/keycloak/authentication/FormAuthenticationFlow.java#L179) |

图中其他断点：

- 第 1.5 步：[AuthorizationEndpointBase.createAuthenticationSession()](../../services/src/main/java/org/keycloak/protocol/AuthorizationEndpointBase.java#L181)。
- 第 1.6 步：[UsernamePasswordForm.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L88)。
- 第 1.9 步：[RegistrationPage.render()](../../services/src/main/java/org/keycloak/authentication/forms/RegistrationPage.java#L57)。
- 第 1.24 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。
- 第 2.2 步：[RegistrationPassword.buildPage()](../../services/src/main/java/org/keycloak/authentication/forms/RegistrationPassword.java#L131)。
- 第 2.8 步：[RegistrationUserCreation.validate()](../../services/src/main/java/org/keycloak/authentication/forms/RegistrationUserCreation.java#L84)。
- 第 2.9 步：[RegistrationPassword.validate()](../../services/src/main/java/org/keycloak/authentication/forms/RegistrationPassword.java#L83)。

## 关键判断与应用处理

应跟随服务端生成的链接和表单 action，而非在应用中拼接 `session_code`。
创建账号、验证邮箱和授予应用权限是三个不同结果。
业务应用只在完成授权响应验证后建立会话。

## 源码与验证

- [LoginActionsService.registerPage()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L787) → [LoginActionsService.processRegister()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L806) → [RegistrationUserCreation.success()](../../services/src/main/java/org/keycloak/authentication/forms/RegistrationUserCreation.java#L138)。
- 参考 [RegisterTest.registerUserSuccess()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/forms/RegisterTest.java#L367) 与 [RegisterTest.registerExistingUsernameForbidden()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/forms/RegisterTest.java#L102)。

验收：在测试域分别使用有效和重复的用户名，核对用户记录、注册结果和后续登录是否成功。
