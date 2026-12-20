# 73｜只授权访问 API，不请求 OIDC 身份

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用只想取得用户委托的访问权限，不需要充当登录客户端**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` + `response_type=code`，不请求 `openid`。
- 前提：目标客户端和策略允许 OAuth 请求，已配置有效回调和所需访问范围。
- 结果：客户端取得访问令牌，不应期待 OIDC ID Token。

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
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>response_type=code，scope 中不含 openid
    opt 身份仍需验证
        K-->>B: 显示本域登录表单
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>用户登录授权服务器
    end
    K-->>B: 本例需要同意，302 进入授权步骤
    B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=OAUTH_GRANT
    K-->>B: 展示 API 所需范围
    U->>B: 确认申请的访问范围
    B->>K: POST /realms/{realm}/login-actions/consent<br/>LoginActionsService.processConsent()<br/>提交允许或拒绝决定
    alt 用户拒绝或范围不允许
        K-->>B: OIDCLoginProtocol.sendError()<br/>返回相应错误，不发放本次授权码
    else 授权通过
        K-->>B: OIDCLoginProtocol.authenticated()<br/>302 回到应用，携带 code 和 state
        B->>C: GET /callback（应用示例），核对授权响应
        C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>按授权码方式兑换，使用原来的 code_verifier
        K-->>C: OAuth2GrantTypeBase.createTokenResponseBuilder()<br/>返回访问令牌及适用的刷新凭据，没有 OIDC ID Token
        C->>A: GET /orders（业务 API 示例），使用面向该服务的令牌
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
