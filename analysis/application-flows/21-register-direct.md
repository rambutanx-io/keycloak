# 21｜应用直接发起注册

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户在业务应用点击“创建账号”，不先经过登录页**

- 入口：`/realms/{realm}/protocol/openid-connect/auth?prompt=create` 或 `/realms/{realm}/protocol/openid-connect/registrations`。
- 前提：OIDC 客户端具备常规授权码配置，Realm 当前允许自助注册或符合邀请规则。
- 结果：进入注册流程并保留原客户端上下文。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>B: 点击创建账号
    B->>W: GET /signup（应用示例）
    W->>W: 保存 state、nonce、verifier 和完成后的站内目标
    alt OIDC 直接注册
        W-->>B: 302 到授权端点，带完整授权参数
        B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>prompt=create，response_type=code
    else Keycloak 专用入口
        W-->>B: 302 到专用注册入口，带客户端与回调参数
        B->>K: GET /realms/{realm}/protocol/openid-connect/registrations<br/>AuthorizationEndpoint.buildGet()<br/>OIDCLoginProtocolService.registrations() 先选注册分支
    end
    K->>K: AuthorizationEndpoint.process()<br/>核对授权请求和回调，检查注册许可
    alt 当前不允许注册
        K-->>B: 返回注册不可用或请求错误
    else 可以注册
        K->>S: AuthorizationEndpoint.buildRegister()<br/>选择 Registration Flow，记住应用发起状态
        K-->>B: RegistrationPage.render()<br/>200 register.ftl
        B->>K: POST /realms/{realm}/login-actions/registration<br/>LoginActionsService.processRegister()<br/>提交生成的注册表单
        K->>S: RegistrationUserCreation.success()<br/>创建用户，继续检查必需动作
        opt 需要验证邮箱
            K-->>B: 302 转入验证邮箱动作
            B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=VERIFY_EMAIL
            K-->>B: 展示验证提示，等待用户打开邮件链接
            B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>在原浏览器打开验证链接
        end
        opt 需要延后设置密码
            K-->>B: 302 进入密码设置
            B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=UPDATE_PASSWORD
            K-->>B: 200 login-update-password.ftl
            B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>设置初始密码
        end
        K-->>B: OIDCLoginProtocol.authenticated()<br/>完成其他操作后 302 返回授权结果
        B->>W: GET /callback（应用示例），核对授权事务
        W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>提交 code、code_verifier 和客户端认证
        K-->>W: 返回令牌或换码错误
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 5 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) → [AuthorizationEndpoint.buildRegister()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L450) |
| 7 | `GET /realms/{realm}/protocol/openid-connect/registrations` | [OIDCLoginProtocolService.registrations()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L160) → [AuthorizationEndpoint.register()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L266) → [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) → [AuthorizationEndpoint.buildRegister()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L450) |
| 12 | `POST /realms/{realm}/login-actions/registration` | [LoginActionsService.processRegister()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L806) → [FormAuthenticationFlow.processAction()](../../services/src/main/java/org/keycloak/authentication/FormAuthenticationFlow.java#L179) → [RegistrationUserCreation.success()](../../services/src/main/java/org/keycloak/authentication/forms/RegistrationUserCreation.java#L138) |
| 15 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [VerifyEmail.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/VerifyEmail.java#L98) |
| 17 | `GET /realms/{realm}/login-actions/action-token` | [LoginActionsService.executeActionToken()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L549) → [VerifyEmailActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/verifyemail/VerifyEmailActionTokenHandler.java#L82) |
| 19 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [UpdatePassword.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdatePassword.java#L97) |
| 21 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [UpdatePassword.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdatePassword.java#L105) |
| 24 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |

图中其他断点：

- 第 11 步：[RegistrationPage.render()](../../services/src/main/java/org/keycloak/authentication/forms/RegistrationPage.java#L57)。
- 第 22 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。

## 关键判断与应用处理

`prompt=create` 是标准方式，`registrations` 是 Keycloak 专用入口，二者仍需完整授权请求参数。
第 5 步与第 7 步是两个入口的替代关系，不是必须先后调用的两个接口。
专用入口先经过 `OIDCLoginProtocolService.registrations()` 选择注册分支，再由 `AuthorizationEndpoint.buildGet()` 处理查询参数。
第 12 步的 `POST /realms/{realm}/login-actions/registration` 才提交新用户资料，和[注册 OAuth 客户端](02-client-registration.md) 的 `POST /realms/{realm}/clients-registrations/openid-connect` 操作的不是同一个对象。
当前代码进入 `buildRegister` 时会将身份 Cookie 设为过期，不应把注册按钮当成无副作用的登录探测。
两种入口最后都会进入注册表单处理，是否先验证邮箱再设置密码，见 [20 注册表单的服务端时序](20-register-from-login.md)。

## 源码与验证

- [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) 与 [OIDCLoginProtocolService.registrations()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L160) 汇合在 [AuthorizationEndpoint.buildRegister()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L450)。
- 参考 [OIDCAdvancedRequestParamsTest.promptCreate()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L295)、[OIDCAdvancedRequestParamsTest.promptCreateShouldFailWhenRegistrationsAreDisabled()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L301) 和 [AppInitiatedRegistrationTest.ensureLocaleParameterIsPropagatedDuringAppInitiatedRegistration()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedRegistrationTest.java#L30)。

验收：对比开启与关闭注册的 Realm，检查登录语言、客户端和回调上下文，失败时不把用户送往未验证的地址。
