# 06｜跨应用单点登录

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**同一浏览器已登录应用 A，访问 B 时如何免输密码？**

- 入口：应用 B 再发 `GET /realms/{realm}/protocol/openid-connect/auth`。
- 前提：A、B 位于同一 Realm 的信任范围，浏览器保留有效身份 Cookie，B 允许复用本次认证等级。
- 结果：B 获得自己的授权码和应用会话。

## 背景介绍

员工从企业门户进入采购系统时，门户已经登录，但采购系统还没有自己的访问会话。
两个应用分别向同一个 Realm 发起登录，Keycloak 可以复用浏览器里的认证状态，同时为第二个应用单独判断同意和认证要求。

## 使用场景

- **从门户进入子系统**：采购员在门户点击采购应用，若已有认证满足要求，页面可直接回到采购系统，但仍按采购系统自己的角色决定能否下单。
- **次日重新打开浏览器**：员工曾选择“记住我”，第二天打开报销系统时，即使门户的本地会话已结束，Keycloak 仍可能复用尚有效的登录状态；若页面绝不能弹出交互，另看[静默登录](07-silent-login.md)。

<a id="specs"></a>

## 标准与规范对照

| 图号.步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1.6、1.16、1.17、1.18、2.5、2.7 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1)；[RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1) | B 发起自己的请求，收到自己的授权码并换码，不复用 A 的令牌 |
| 1.6、1.18 | [RFC 7636 · PKCE](../standards/rfc-7636.md) [§4.3](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.3)、[§4.5](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.5) | B 使用独立的挑战值和 verifier，SSO 不会让两个应用共享 PKCE 事务 |
| 1.7、1.9、1.12、1.14 | [KC · 会话实现](../11-session-models.md) | 是否复用已有身份、如何补充登录与同意由本域策略决定，这里没有调用会话状态 iframe |
| 2.2、2.4、2.6 | [KC · 记住我](../../docs/guides/server-admin/partials/configuring-realms/remember-me.adoc) | “记住我”的 Cookie 与时限由 Keycloak 管理，不是 OIDC 的 `offline_access` |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant AS as 应用 A
    participant BS as 应用 B
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>B: 已通过应用 A 登录
    B->>AS: GET /home（应用 A 示例），使用 A 的本地会话
    AS-->>B: 页面中提供应用 B 链接
    B->>BS: GET /reports（应用 B 示例），尚无 B 的会话
    BS-->>B: 302 到授权端点，使用 B 的 client_id、回调和新事务
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>携带身份 Cookie 和应用 B 的授权参数<br/>〔OIDC Core · RFC 6749 · RFC 7636〕
    K->>S: AuthenticationManager.authenticateIdentityCookie()<br/>验证本域身份，评估 B 的认证要求<br/>〔KC〕
    alt 身份失效或强度不足
        K-->>B: 要求登录或追加验证
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交当前认证步骤<br/>〔KC〕
    else 可直接复用
        K->>K: CookieAuthenticator.authenticate()<br/>复用用户会话，无需重新输入密码
    end
    opt B 还需要独立同意
        K-->>B: 302 转到同意步骤
        B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=OAUTH_GRANT<br/>〔KC〕
        K-->>B: 显示 B 请求的范围
        B->>K: POST /realms/{realm}/login-actions/consent<br/>LoginActionsService.processConsent()<br/>允许应用 B 访问相应范围<br/>〔KC〕
    end
    K->>S: TokenManager.attachAuthenticationSession()<br/>建立或复用 B 的客户端会话
    K-->>B: OIDCLoginProtocol.authenticated()<br/>302 返回 B 的授权码<br/>〔OIDC Core · RFC 6749〕
    B->>BS: GET /callback（应用 B 示例），提交结果<br/>〔OIDC Core · RFC 6749〕
    BS->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>使用 B 的客户端认证和 verifier 换码<br/>〔OIDC Core · RFC 6749 · RFC 7636〕
    K-->>BS: 为 B 签发令牌
    BS-->>B: 建立 B 的本地会话
```

## 变体：勾选“记住我”后关闭并重新打开浏览器

在 **Realm settings → Login** 开启 Remember Me 后，登录页可以让用户选择是否持久保留登录状态。
需要分别观察身份 Cookie 的有效期和服务端会话的有效期，用户名仍被预填并不等于 SSO 仍可用。

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant S as 用户会话
    U->>B: 在登录表单选择记住我
    B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>包含 rememberMe 的表单<br/>〔KC〕
    K->>S: AuthenticationProcessor.attachSession()<br/>认证成功后记录本次 Remember Me 选择
    K-->>B: AuthenticationManager.createLoginCookie()<br/>按配置写入身份 Cookie，另保存用户名提示<br/>〔KC〕
    Note over U,S: 用户关闭浏览器，之后重新进入另一个应用
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>新请求携带浏览器保留的 Cookie<br/>〔OIDC Core · RFC 6749〕
    K->>S: AuthenticationManager.isSessionValid()<br/>检查空闲和最长时限，另核对本次认证要求<br/>〔KC〕
    alt 身份有效且无需额外交互
        K-->>B: OIDCLoginProtocol.authenticated()<br/>复用身份，满足条件后 302 回新应用<br/>〔OIDC Core · RFC 6749〕
    else 已过期、身份 Cookie 不可用或必须重新验证
        K-->>B: UsernamePasswordForm.authenticate()<br/>转入表单认证，可按配置预填用户名
        U->>B: 仍须完成本次身份验证
    end
```

[身份 Cookie 写入](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L940) 和[用户名提示写入](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L959) 是两段独立逻辑。
对照 [登录并记住用户](../../tests/base/src/test/java/org/keycloak/tests/forms/LoginTest.java#L612)、[空闲超时](../../tests/base/src/test/java/org/keycloak/tests/forms/LoginTest.java#L981) 与 [最长会话期限](../../tests/base/src/test/java/org/keycloak/tests/forms/LoginTest.java#L1016)。
此功能仍是浏览器登录，不是允许后台代表用户执行任务的 [离线授权](39-offline.md)。

## HTTP 请求与源码断点

| 图号.步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1.6 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpointBase.handleBrowserAuthenticationRequest()](../../services/src/main/java/org/keycloak/protocol/AuthorizationEndpointBase.java#L109) → [CookieAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/CookieAuthenticator.java#L54) |
| 1.9 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |
| 1.12 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [AuthenticationManager.nextActionAfterAuthentication()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1111) |
| 1.14 | `POST /realms/{realm}/login-actions/consent` | [LoginActionsService.processConsent()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1070) |
| 1.18 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |
| 2.2 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [UsernamePasswordForm.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L56) |
| 2.5 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [CookieAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/CookieAuthenticator.java#L54) |

图中其他断点：

- 第 1.7 步：[AuthenticationManager.authenticateIdentityCookie()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1007)。
- 第 1.16、2.7 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。
- 第 2.3 步：[AuthenticationProcessor.attachSession()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1159)。
- 第 2.4 步：[AuthenticationManager.createLoginCookie()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L940)。
- 第 2.6 步：[AuthenticationManager.isSessionValid()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L209)。
- 第 2.8 步：[UsernamePasswordForm.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L88)。

## 关键判断与应用处理

SSO 复用的是 Keycloak 的登录状态，绝不把 A 的访问令牌当成 B 的登录凭据。
B 的回调、PKCE、同意和角色范围仍单独检查。
若要完全禁止显示页面，另看 [07 静默登录与未登录探测](07-silent-login.md)。

## 源码与验证

- [CookieAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/CookieAuthenticator.java#L54) 和 [TokenManager.attachAuthenticationSession()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L530) 负责复用身份并挂接客户端。
- [SSOTest.loginSuccess()](../../tests/base/src/test/java/org/keycloak/tests/forms/SSOTest.java#L101) 验证重复登录，[UserSessionProviderTest.testAuthenticatedClientSessions()](../../tests/base/src/test/java/org/keycloak/tests/model/UserSessionProviderTest.java#L705) 验证同一用户会话下的多个客户端。

验收：比较两个应用的 client_id、授权码、受众与本地会话，核对用户会话和客户端会话是不同层次。
