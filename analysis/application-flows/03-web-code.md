# 03｜服务端 Web 应用登录：授权码与 PKCE

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户点击订单系统的“登录”，由后端换码并建立应用会话**

- 入口：`GET /realms/{realm}/protocol/openid-connect/auth`，`response_type=code`。
- 前提：机密客户端启用 Standard Flow，已登记精确回调 URI，后端可安全保存客户端凭据。
- 结果：应用获得经过验证的用户身份并建立本地会话。

## 背景介绍

用户打开受保护的订单页时，网站需要确认访问者是谁，又不希望直接接收用户密码或把客户端密钥交给浏览器。
有可信后端时，浏览器负责页面跳转，后端负责换码、核实身份和维护网站自己的登录会话。

## 使用场景

- **从邮件直达订单**：员工点击邮件里的订单链接，网站先记住允许返回的站内目标，登录后检查员工是否有权查看该笔订单，再决定是否展示详情。
- **前后端分离但由后端保管令牌**：商城页面只携带本站会话 Cookie，专用后端代为调用订单 API；若页面必须自己换码和调用 API，则比较[纯前端接入](04-spa-pkce.md)。

<a id="specs"></a>

## 标准与规范对照

| 图号.步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1.5、1.19、1.20、2.11、2.12 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.1)、[§4.1.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2)；[OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1)、[§3.1.2.5](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.5) | `response_type=code` 选择授权码，`scope=openid` 请求身份；`state` 关联原请求和回调 |
| 1.3、1.5、1.22、1.23、2.10、2.13、2.17 | [RFC 7636 · PKCE](../standards/rfc-7636.md) [§4.3](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.3)、[§4.5](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.5)、[§4.6](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.6) | 授权时提交挑战值，换码时提交验证值，由服务端比对二者 |
| 1.10、1.14、1.16、2.1、2.4、2.6 | [KC · 登录表单](../06-browser-flow.md) | 登录、必需动作和同意的表单地址是实现细节，`session_code` 不是 OAuth 授权码 |
| 1.19、1.21 | [RFC 9207 · 授权响应发行者](../standards/rfc-9207.md) [§2.3](https://www.rfc-editor.org/rfc/rfc9207.html#section-2.3)、[§2.4](https://www.rfc-editor.org/rfc/rfc9207.html#section-2.4) | 此处 `iss` 是授权响应参数，应用换码前就能核对，不是 ID Token 中的同名声明 |
| 1.22、2.13 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.3)；[OIDC Core 1.0](../standards/oidc-core.md) [§3.1.3.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.3.1) | 令牌端点接收授权码、回调和适用的客户端认证 |
| 1.24、2.16 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§5.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-5.2)；[OIDC Core 1.0](../standards/oidc-core.md) [§3.1.3.4](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.3.4) | 换码失败可以返回 `invalid_grant`，不能据此建立应用会话 |
| 1.26、2.21 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.3.3](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.3.3)；[RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§5.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-5.1) | 身份结果是 ID Token，访问令牌供资源服务器使用 |
| 1.27 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.3.7)；应用规则 | 应用校验 ID Token 后建立自己的会话，本地 Cookie 不属于 OIDC 规定的响应字段 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>B: 访问受保护的订单页
    B->>W: GET /orders（应用示例）
    W->>W: 保存原目标、state、nonce 和 PKCE verifier<br/>〔RFC 7636〕
    W-->>B: 302 Location 指向授权端点<br/>client_id、redirect_uri、scope=openid、S256 challenge
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>state、nonce 与 PKCE challenge<br/>〔RFC 6749 · OIDC Core · RFC 7636〕
    K->>K: AuthorizationEndpoint.process()<br/>校验 Realm、客户端、回调和响应类型
    K->>S: AuthorizationEndpointBase.createAuthenticationSession()<br/>创建或复用根会话，为本次请求分配 tab
    K-->>B: UsernamePasswordForm.authenticate()<br/>200 login.ftl 和本次表单 action
    U->>B: 在 Keycloak 页面输入凭据
    B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>session_code、execution、client_id、tab_id 等<br/>〔KC〕
    K->>S: UserCredentialManager.isValid()<br/>按用户来源委托凭据验证
    alt 凭据无效
        K-->>B: 返回重试表单或错误页，不发授权码
    else 身份通过
        opt 需要用户同意
            K-->>B: AuthenticationManager.redirectToRequiredActions()<br/>302 转入本次授权确认
            B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=OAUTH_GRANT<br/>〔KC〕
            K-->>B: 200 login-oauth-grant.ftl
            B->>K: POST /realms/{realm}/login-actions/consent<br/>LoginActionsService.processConsent()<br/>提交同意，拒绝分支见第 09 篇<br/>〔KC〕
        end
        K->>S: AuthenticationProcessor.attachSession()<br/>建立或复用用户与客户端会话
        K->>S: OAuth2CodeParser.persistCode()<br/>写入一次性授权码数据
        K-->>B: OIDCLoginProtocol.authenticated()<br/>302 Location 指向登记的回调<br/>携带 code、state、iss<br/>〔RFC 6749 · OIDC Core · RFC 9207〕
        B->>W: GET /callback（应用示例），传递授权响应<br/>〔RFC 6749 · OIDC Core〕
        W->>W: 核对请求关联、发行者与错误字段<br/>〔RFC 9207〕
        W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>grant_type=authorization_code、code、code_verifier<br/>相同的 redirect_uri 与客户端认证<br/>〔RFC 7636 · RFC 6749 · OIDC Core〕
        K->>S: OAuth2CodeParser.parseCode()<br/>取出一次性数据，随后检查会话与 PKCE<br/>〔RFC 7636〕
        alt 换码失败
            K-->>W: 返回协议错误，例如 400 invalid_grant<br/>〔RFC 6749 · OIDC Core〕
            W-->>B: 清理本次事务，不建立应用会话
        else 换码成功
            K-->>W: 200 JSON：Access Token、ID Token 和可选 Refresh Token<br/>〔OIDC Core · RFC 6749〕
            W->>W: 用可信配置验证 ID Token，建立本地会话<br/>〔OIDC Core · 应用〕
            W-->>B: 设置本应用的会话 Cookie，302 回原站内页面
            B->>W: GET /orders（应用示例），携带本地会话 Cookie
            W-->>B: 返回授权范围内的页面
        end
    end
```

## 服务端时序：浏览器拿到 code 时，哪些状态已经存在？

第一张图中的 `Keycloak` 在下面拆为认证编排、OIDC 协议、一次性数据存储与令牌端点。
图中展示已通过 Browser Flow 的授权码路径，`POST /realms/{realm}/protocol/openid-connect/token` 是应用后端发起的另一次 HTTP 请求，不共享浏览器请求的 `KeycloakSession`。

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant F as 认证编排
    participant P as OIDCLoginProtocol
    participant S as 会话与一次性数据
    participant W as 应用后端
    participant T as 令牌端点
    B->>F: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>浏览器提交当前执行项<br/>〔KC〕
    F->>F: AuthenticationProcessor.authenticationComplete()<br/>计算有效范围与下一个动作
    opt 仍有必需操作或同意
        F-->>B: AuthenticationManager.redirectToRequiredActions()<br/>302 跳转，尚未生成授权码
        B->>F: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>此处以更新资料为例<br/>〔KC〕
        F-->>B: 返回资料表单
        B->>F: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>完成必需动作<br/>〔KC〕
    end
    F->>S: AuthenticationProcessor.attachSession()<br/>创建或复用用户会话，挂接客户端会话
    S-->>F: ClientSessionContext
    F->>P: AuthenticationManager.redirectAfterSuccessfulFlow()<br/>调用 OIDCLoginProtocol.authenticated()
    P->>S: OAuth2CodeParser.persistCode()<br/>保存期限、回调、scope、nonce 与 PKCE 数据<br/>〔RFC 7636〕
    P-->>B: 302 Location 指向回调，携带 code<br/>〔RFC 6749 · OIDC Core〕
    B->>W: GET /callback（应用示例），核对事务关联<br/>〔RFC 6749 · OIDC Core〕
    W->>T: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>grant_type=authorization_code<br/>〔RFC 7636 · RFC 6749 · OIDC Core〕
    T->>T: TokenEndpoint.processGrantRequest()<br/>选择 Grant，检查客户端、参数与适用的证明
    T->>S: OAuth2CodeParser.parseCode()<br/>定位客户端会话，取出并移除一次性数据
    alt 无法使用该授权码
        T-->>W: invalid_grant，不建立新的应用会话<br/>〔RFC 6749 · OIDC Core〕
    else 存在可用的关联数据
        T->>T: AuthorizationCodeGrantType.process()<br/>校验用户、客户端、回调、会话和 PKCE<br/>〔RFC 7636〕
        T->>S: TokenManager.verifyConsentStillAvailable()<br/>恢复有效范围并复核同意
        alt 任一后置条件不成立
            T-->>W: 返回对应错误，不保证原 code 可再次使用
        else 允许签发
            T->>T: OAuth2GrantTypeBase.createTokenResponseBuilder()<br/>生成访问令牌，按条件附加刷新令牌和 ID Token
            T-->>W: 返回令牌响应，禁止缓存<br/>〔OIDC Core · RFC 6749〕
        end
    end
```

| 调试时停在哪里 | 希望看到什么 |
| --- | --- |
| [AuthenticationProcessor.authenticationComplete()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1281) | 用户已确定，但接下来可能是动作页而非授权回调 |
| [AuthenticationProcessor.attachSession()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1159) | 用户会话与客户端会话如何关联，已有 SSO 与首次登录的路径在哪里汇合 |
| [OAuth2CodeParser.persistCode()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2CodeParser.java#L49) 与 [一次性读取](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2CodeParser.java#L98) | 换码时读取会移除一次性数据，不是可无限重试的普通查询 |
| [令牌响应构造](../../services/src/main/java/org/keycloak/protocol/oidc/grants/OAuth2GrantTypeBase.java#L119) | `useRefreshToken()` 与 `TokenUtil.isOIDCRequest()` 分别决定是否追加刷新令牌和身份令牌 |

如果后端在换码后超时，不能因为没有收到响应就认定服务端尚未消费授权码。
应用应结束不确定的事务，必要时发起新的授权请求，不要在多个请求线程同时尝试兑换同一个 `code`。

## HTTP 请求与源码断点

| 图号.步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1.5 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) → [AuthorizationEndpointChecker.checkRedirectUri()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L148) |
| 1.10 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) → [UsernamePasswordForm.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L56) |
| 1.14、2.4 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [AuthenticationManager.nextActionAfterAuthentication()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1111) |
| 1.16 | `POST /realms/{realm}/login-actions/consent` | [LoginActionsService.processConsent()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1070) → [AuthenticationProcessor.attachSession()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1159) |
| 1.22、2.13 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) → [OAuth2CodeParser.parseCode()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2CodeParser.java#L68) |
| 2.1 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) → [AuthenticationProcessor.authenticationComplete()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1281) |
| 2.6 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [UpdateProfile.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateProfile.java#L69) |

图中其他断点：

- 第 1.7 步：[AuthorizationEndpointBase.createAuthenticationSession()](../../services/src/main/java/org/keycloak/protocol/AuthorizationEndpointBase.java#L181)。
- 第 1.8 步：[UsernamePasswordForm.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L88)。
- 第 1.11 步：[UserCredentialManager.isValid()](../../model/storage/src/main/java/org/keycloak/credential/UserCredentialManager.java#L72)。
- 第 1.13、2.3 步：[AuthenticationManager.redirectToRequiredActions()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1128)。
- 第 2.9 步：[AuthenticationManager.redirectAfterSuccessfulFlow()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1029)。
- 第 2.18 步：[TokenManager.verifyConsentStillAvailable()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L916)。
- 第 2.20 步：[OAuth2GrantTypeBase.createTokenResponseBuilder()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/OAuth2GrantTypeBase.java#L119)。

## 浏览器网络记录里应该看到什么？

假设 Realm 是 `corp`，`orders-web` 是服务端应用，本次用户需要密码登录，最后以授权码模式回到应用。
下面的参数列只列出用于识别请求的字段名，不是可重放的请求。

| 图 1 步骤 | HTTP 请求 | 本次要核对的字段 | 谁能看到 |
| --- | --- | --- | --- |
| 5 | `GET /realms/corp/protocol/openid-connect/auth` | `client_id=orders-web`、`response_type=code`、`scope=openid`、`redirect_uri`、`state`、`nonce`、`code_challenge`、`code_challenge_method=S256` | 浏览器与 Keycloak |
| 10 | `POST /realms/corp/login-actions/authenticate` | 查询参数里的 `session_code`、`execution`、`client_id`、`tab_id` 等来自表单地址；表单正文交给当前认证器 | 浏览器与 Keycloak |
| 14、16（可选） | `GET /realms/corp/login-actions/required-action` → `POST /realms/corp/login-actions/consent` | 先看到 `execution=OAUTH_GRANT`，再提交同意或取消；已有合适授权时可以跳过 | 浏览器与 Keycloak |
| 20 | `GET /callback`（订单应用） | 成功时检查 `code` 与原 `state`，按配置校验 `iss`；错误回调不能用来换码 | 浏览器与应用后端 |
| 22 | `POST /realms/corp/protocol/openid-connect/token` | 表单正文里的 `grant_type=authorization_code`、`code`、`redirect_uri`、`code_verifier`，以及配置要求的客户端认证 | 应用后端与 Keycloak，通常不出现在浏览器的 Network 面板 |

第 10 步的 `session_code` 用于继续 Keycloak 表单交互，第 20 步的 `code` 才是给应用兑换的 OAuth 授权码。
如果能看到第 20 步却找不到第 22 步，先查订单应用的回调处理器及后端 HTTP 调用；[SPA 直接换码](04-spa-pkce.md) 则应在浏览器里看到令牌请求。
排查时只核对字段是否存在和事务是否匹配，不要把表单正文、Cookie、授权码或令牌原文写入日志。

## 关键判断与应用处理

密码只提交给身份提供方，不经过业务后端。
`state` 关联发起请求与回调，`nonce` 关联 ID Token，PKCE 关联授权请求与换码请求，三者不能互换。
Keycloak SSO Cookie 与订单应用自己的会话 Cookie 由各自的服务管理，作用范围和生命周期可以不同。

## 源码与验证

- [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) → [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationComplete()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1281)。
- [OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77)，参考 [AuthorizationCodeTest.authorizationCodeExchange()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L587) 与 [PkceEnforcedClientTest.codeFromAuthorizationEndpointIsExchangedWithCodeVerifier()](../../tests/base/src/test/java/org/keycloak/tests/oidc/PkceEnforcedClientTest.java#L78)。

验收：在测试中区分授权回调成功、换码成功、应用会话成功三个结果，并核对 `LOGIN` 和 `CODE_TO_TOKEN` 两类事件。
