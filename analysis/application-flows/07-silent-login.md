# 07｜静默登录与未登录探测

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**页面加载时想知道用户是否已登录，但不能弹出交互界面**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` + `prompt=none`。
- 前提：客户端能处理成功和错误回调，静默探测不得在失败后自动无限重试。
- 结果：返回授权结果或明确的交互需求。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant P as SPA
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    P->>P: 保存本次 state、nonce 与 verifier
    P->>B: 发起不允许交互的导航
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>prompt=none，response_type=code
    K->>S: AuthenticationProcessor.authenticateOnly()<br/>检查 Cookie、会话与验证要求
    alt 无可复用的认证
        K-->>B: OIDCLoginProtocol.sendError()<br/>302 错误回调，例 login_required
        B->>P: 关联 state 后显示未登录或需要交互
    else 仍需同意或必需操作
        K-->>B: OIDCLoginProtocol.sendError()<br/>302 错误回调，例 interaction_required
        B->>P: 不在隐藏页面展示表单，给出明确的下一步
    else 可以无交互完成
        K-->>B: OIDCLoginProtocol.authenticated()<br/>302 跳转回调并返回 code
        B->>P: 交付当前事务的响应
        P->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>携带 code 和原 code_verifier
        K-->>P: 返回令牌集
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpointBase.handleBrowserAuthenticationRequest()](../../services/src/main/java/org/keycloak/protocol/AuthorizationEndpointBase.java#L109) |
| 11 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |

图中其他断点：

- 第 4 步：[AuthenticationProcessor.authenticateOnly()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1110)。
- 第 9 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。

## 关键判断与应用处理

`prompt=none` 仍是授权请求，不是只查询 Cookie 的接口。
浏览器限制第三方 Cookie 时，iframe 中不能复用会话不等于顶层窗口已退出。
需要可见登录时由用户触发 [03 服务端 Web 应用登录：授权码与 PKCE](03-web-code.md) 或 [04 单页应用直接换码](04-spa-pkce.md)。

## 源码与验证

- [AuthorizationEndpointBase.handleBrowserAuthenticationRequest()](../../services/src/main/java/org/keycloak/protocol/AuthorizationEndpointBase.java#L109) 的被动分支与 [OIDCLoginProtocol.sendError()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L390)。
- 比较 [OIDCAdvancedRequestParamsTest.promptNoneSuccess()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L201)、[OIDCAdvancedRequestParamsTest.promptNoneNotLogged()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L185) 和 [OIDCAdvancedRequestParamsTest.promptNoneConsentRequired()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L220)。

验收：分别覆盖有会话、无会话和需要同意三种情况，错误回调不能当作换码输入。
