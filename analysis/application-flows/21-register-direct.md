# 21｜应用直接发起注册

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户在业务应用点击“创建账号”，不先经过登录页**

- 入口：`/realms/{realm}/protocol/openid-connect/auth?prompt=create` 或 `/realms/{realm}/protocol/openid-connect/registrations`。
- 前提：OIDC 客户端具备常规授权码配置，Realm 当前允许自助注册或符合邀请规则。
- 结果：进入注册流程并保留原客户端上下文。

## 背景介绍

产品首页往往把“已有账号登录”和“免费试用”分成两个按钮，后者没必要先让访客在登录页上寻找注册链接。
应用可以在开始授权时表达创建账号的意图，是否开放注册、需要哪些资料以及能否继续仍由身份系统决定。

## 使用场景

- **开通试用**：访客选择试用套餐后直接进入注册页，应用保存套餐选择，只有收到并验证登录结果后才为该用户创建试用工作区。
- **已有产品迁移注册入口**：旧门户使用 Keycloak 专用的注册地址，新版需要兼容支持 `prompt=create` 的提供方，团队可以对照两个入口；若必须先由企业批准加入，则看[组织邀请](22-organization-invite.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 5 | [Initiating User Registration via OIDC 1.0](../standards/oidc-prompt-create.md) [§4.1](https://openid.net/specs/openid-connect-prompt-create-1_0.html#section-4.1)；[OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1) | `prompt=create` 请求先展示创建账号体验，不规定如何保存用户，也不保证最终一定创建新身份 |
| 3、24 | [RFC 7636 · PKCE](../standards/rfc-7636.md) [§4.1](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.1)、[§4.5](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.5) | 直接注册同样可以用 PKCE 关联原请求和回调后的换码 |
| 7、12、15、17、19、21 | [KC · 自助注册](../../docs/guides/server-admin/partials/managing-users/con-user-registration.adoc) | `/registrations` 是 Keycloak 的替代入口，后续资料、邮箱动作和设密表单同样是产品内部接口 |
| 22、23、24、25 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2)、[§4.1.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.3)；[OIDC Core 1.0](../standards/oidc-core.md) [§3.1.3](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.3) | 成功后回到原应用的授权码流程，没有名为“注册”的独立 OAuth Grant |
| 12 | 对照：[RFC 7591 · 动态注册](../standards/rfc-7591.md) [§3](https://www.rfc-editor.org/rfc/rfc7591.html#section-3) | 此处创建的是人，动态客户端注册创建的是应用，不能互换 |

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
    W->>W: 保存 state、nonce、verifier 和完成后的站内目标<br/>〔RFC 7636〕
    alt OIDC 直接注册
        W-->>B: 302 到授权端点，带完整授权参数
        B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>prompt=create，response_type=code<br/>〔OIDC prompt=create · OIDC Core〕
    else Keycloak 专用入口
        W-->>B: 302 到专用注册入口，带客户端与回调参数
        B->>K: GET /realms/{realm}/protocol/openid-connect/registrations<br/>AuthorizationEndpoint.buildGet()<br/>OIDCLoginProtocolService.registrations() 先选注册分支<br/>〔KC〕
    end
    K->>K: AuthorizationEndpoint.process()<br/>核对授权请求和回调，检查注册许可
    alt 当前不允许注册
        K-->>B: 返回注册不可用或请求错误
    else 可以注册
        K->>S: AuthorizationEndpoint.buildRegister()<br/>选择 Registration Flow，记住应用发起状态
        K-->>B: RegistrationPage.render()<br/>200 register.ftl
        B->>K: POST /realms/{realm}/login-actions/registration<br/>LoginActionsService.processRegister()<br/>提交生成的注册表单<br/>〔KC〕
        K->>S: RegistrationUserCreation.success()<br/>创建用户，继续检查必需动作
        opt 需要验证邮箱
            K-->>B: 302 转入验证邮箱动作
            B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=VERIFY_EMAIL<br/>〔KC〕
            K-->>B: 展示验证提示，等待用户打开邮件链接
            B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>在原浏览器打开验证链接<br/>〔KC〕
        end
        opt 需要延后设置密码
            K-->>B: 302 进入密码设置
            B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=UPDATE_PASSWORD<br/>〔KC〕
            K-->>B: 200 login-update-password.ftl
            B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>设置初始密码<br/>〔KC〕
        end
        K-->>B: OIDCLoginProtocol.authenticated()<br/>完成其他操作后 302 返回授权结果<br/>〔RFC 6749 · OIDC Core〕
        B->>W: GET /callback（应用示例），核对授权事务<br/>〔RFC 6749 · OIDC Core〕
        W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>提交 code、code_verifier 和客户端认证<br/>〔RFC 7636 · RFC 6749 · OIDC Core〕
        K-->>W: 返回令牌或换码错误<br/>〔RFC 6749 · OIDC Core〕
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
