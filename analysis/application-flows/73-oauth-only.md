# 73｜只授权访问 API，不请求 OIDC 身份

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用只想取得用户委托的访问权限，不需要充当登录客户端**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` + `response_type=code`，不请求 `openid`。
- 前提：目标客户端和策略允许 OAuth 请求，已配置有效回调和所需访问范围。
- 结果：客户端取得访问令牌，不应期待 OIDC ID Token。

## 背景介绍

有些客户端本来就有自己的账号体系，接入 Keycloak 只是为了获得用户允许的 API 访问能力。
用户可能仍要在授权服务器登录或确认范围，但这次操作解决的是“允许应用做什么”，不是“用该身份登录此应用”。

## 使用场景

- **连接外部订单数据**：商家已经登录自己的分析平台，点击“连接订单系统”后授权平台读取订单，拒绝连接时仍可使用分析平台原有的账号和其他功能。
- **导出到外部存储**：用户授权编辑器把报表发到外部存储，编辑器只保存完成该功能所需的授权关系；若产品实际要提供统一账号登录，应改看[OIDC 登录](03-web-code.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3、12、13、14 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1)；[RFC 7636 · PKCE](../standards/rfc-7636.md) [§4.3](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.3)、[§4.5](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.5) | 这是申请 API 访问资格的授权码流程，未请求 `openid`，不能期待 OIDC ID Token |
| 5、7、10 | [KC · 同意记录](../business-domains/13-consent.md) | 授权服务器仍可要求登录和同意；是否显示表单并不能判断是 OAuth 还是 OIDC |
| 11 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.2.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2.1) | 用户拒绝时处理授权错误而不是兑换授权码 |
| 16 | [RFC 6750 · Bearer](../standards/rfc-6750.md) [§2.1](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1) | 访问目标 API 时只使用符合该 API 要求的访问令牌 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant C as 客户端
    participant K as Keycloak
    participant A as 业务 API
    U->>C: 请求连接一个外部 API
    C->>B: 创建独立授权事务和 PKCE，申请已配置的 API scope
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>response_type=code，scope 中不含 openid<br/>〔RFC 6749 · RFC 7636〕
    opt 身份仍需验证
        K-->>B: 显示本域登录表单
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>用户登录授权服务器<br/>〔KC〕
    end
    K-->>B: 本例需要同意，302 进入授权步骤
    B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=OAUTH_GRANT<br/>〔KC〕
    K-->>B: 展示 API 所需范围
    U->>B: 确认申请的访问范围
    B->>K: POST /realms/{realm}/login-actions/consent<br/>LoginActionsService.processConsent()<br/>提交允许或拒绝决定<br/>〔KC〕
    alt 用户拒绝或范围不允许
        K-->>B: OIDCLoginProtocol.sendError()<br/>返回相应错误，不发放本次授权码<br/>〔RFC 6749〕
    else 授权通过
        K-->>B: OIDCLoginProtocol.authenticated()<br/>302 回到应用，携带 code 和 state<br/>〔RFC 6749 · RFC 7636〕
        B->>C: GET /callback（应用示例），核对授权响应<br/>〔RFC 6749 · RFC 7636〕
        C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>按授权码方式兑换，使用原来的 code_verifier<br/>〔RFC 6749 · RFC 7636〕
        K-->>C: OAuth2GrantTypeBase.createTokenResponseBuilder()<br/>返回访问令牌及适用的刷新凭据，没有 OIDC ID Token
        C->>A: GET /orders（业务 API 示例），使用面向该服务的令牌<br/>〔RFC 6750〕
        A-->>C: 返回授权范围内的数据
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpointChecker.checkOIDCRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L275) |
| 5 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |
| 7 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [AuthenticationManager.nextActionAfterAuthentication()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1111) |
| 10 | `POST /realms/{realm}/login-actions/consent` | [LoginActionsService.processConsent()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1070) |
| 14 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) → [OAuth2GrantTypeBase.createTokenResponseBuilder()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/OAuth2GrantTypeBase.java#L119) |

图中其他断点：

- 第 11 步：[OIDCLoginProtocol.sendError()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L390)。
- 第 12 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。

## 关键判断与应用处理

即使不请求 OIDC 身份，授权服务器仍可能要求用户登录和同意。
路径中的 `openid-connect` 不能证明本次请求是 OIDC。
若业务需要建立可验证的用户登录，改用 [03 服务端 Web 应用登录：授权码与 PKCE](03-web-code.md) 或 [04 单页应用直接换码](04-spa-pkce.md)。

## 源码与验证

- [AuthorizationEndpointChecker.checkOIDCRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L275) 与 [OAuth2GrantTypeBase.createTokenResponseBuilder()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/OAuth2GrantTypeBase.java#L119) 中的范围判断。
- 参考 [OAuth2OnlyTest.testMissingIDToken()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/OAuth2OnlyTest.java#L99) 和 [OAuth 框架](../standards/rfc-6749.md)。

验收：比较带和不带 openid 的两次授权，检查令牌响应而不是从前端是否出现登录页面推断协议。
