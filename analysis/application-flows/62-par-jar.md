# 62｜推送授权请求与签名请求对象（PAR / JAR）

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用希望提前提交授权参数或保护请求内容，浏览器只携带引用**

- 入口：`POST /realms/{realm}/protocol/openid-connect/ext/par/request`，再访问 `/realms/{realm}/protocol/openid-connect/auth`。
- 前提：启用 PAR 或适用的 Request Object 策略，客户端按要求认证，JAR 使用已登记的验证材料。
- 结果：引用还原为授权事务，后续仍按响应类型完成。

## 背景介绍

授权请求中可能包含较长的业务参数，或者合作双方需要确认这些参数确实出自已登记的客户端。
PAR 允许应用后端先把请求交给授权服务器，浏览器随后携带引用；JAR 则用受保护的请求对象表达参数，两者可以分别采用。

## 使用场景

- **减少浏览器携带的参数**：开放平台要传递较长的[结构化授权详情](74-resource-indicator.md)，后端先推送给 Keycloak，浏览器用返回的短期引用继续，不必在跳转地址中展开全部内容。
- **按接入策略验证请求来源**：合作银行要求对授权参数签名，客户端生成请求对象供服务端核验；若还要求从后端提交，可把该对象一并通过 PAR 送达。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1、19 | [RFC 7636 · PKCE](../standards/rfc-7636.md) [§4](https://www.rfc-editor.org/rfc/rfc7636.html#section-4) | 该示例仍需在换码时核对 PKCE；PAR 和 JAR 不替代 verifier |
| 2、3 | [RFC 9101 · JAR](../standards/rfc-9101.md) [§4](https://www.rfc-editor.org/rfc/rfc9101.html#section-4)、[§5.1](https://www.rfc-editor.org/rfc/rfc9101.html#section-5.1)；[RFC 9126 · PAR](../standards/rfc-9126.md) [§3](https://www.rfc-editor.org/rfc/rfc9126.html#section-3) | 仅在同时使用 JAR 时，把受保护的 Request Object 作为 `request` 推送给授权服务器 |
| 3、6、8 | [RFC 9126 · PAR](../standards/rfc-9126.md) [§2.1](https://www.rfc-editor.org/rfc/rfc9126.html#section-2.1)、[§2.2](https://www.rfc-editor.org/rfc/rfc9126.html#section-2.2)、[§4](https://www.rfc-editor.org/rfc/rfc9126.html#section-4) | 服务器接受 PAR 并返回 `request_uri`，随后由浏览器携引用访问授权端点 |
| 13、15、16 | [KC · 会话实现](../11-session-models.md) | 转入认证会话和最终消费引用的代码位置由 Keycloak 决定；PAR 引用不是授权码 |
| 17、19 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2)、[§4.1.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.3) | 应用用授权响应里的 `code` 换码，不能用 `request_uri` 代替 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant W as 应用后端
    participant B as 浏览器
    participant K as Keycloak
    participant O as 一次性数据存储
    participant S as 会话与用户存储
    W->>W: 生成 state、nonce、PKCE 和业务授权参数<br/>〔RFC 7636〕
    opt 使用 JAR
        W->>W: 按客户端策略生成受保护的 Request Object<br/>〔RFC 9101 · RFC 9126〕
    end
    W->>K: POST /realms/{realm}/protocol/openid-connect/ext/par/request<br/>ParEndpoint.request()<br/>客户端认证与推送参数，可带 request 对象<br/>〔RFC 9101 · RFC 9126〕
    K->>K: AuthorizationEndpointChecker.checkRedirectUri()<br/>核对登记地址及其他请求条件
    K->>O: ParEndpoint.request()<br/>保存有期限的授权参数
    K-->>W: 201 返回 request_uri 与 expires_in<br/>〔RFC 9126〕
    W-->>B: 302 将浏览器引向本域授权端点
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>client_id 和 PAR 返回的 request_uri<br/>〔RFC 9126〕
    K->>O: AuthzEndpointParParser.getRequestObject()<br/>读取引用对象，核对有效期和客户端关联
    alt 引用不可接受
        K-->>B: 停止本次授权，使用允许的错误处理路径
    else 引用有效
        K->>S: AuthorizationEndpointBase.createAuthenticationSession()<br/>建立认证会话，保存授权上下文与引用
        K-->>B: AuthenticationProcessor.redirectToFlow()<br/>普通交互式 PAR 请求先返回 302
        B->>K: GET /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticate()<br/>跟随 Location 进入当前认证步骤<br/>〔KC〕
        K-->>B: 本例需要用户提交登录表单
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>完成认证及按需执行的后续操作<br/>〔KC〕
        K->>O: AuthzEndpointParParser.removeRequestObject()<br/>OIDCLoginProtocol.authenticated() 完成授权时消费引用<br/>〔KC〕
        K-->>B: 302 向登记的应用回调返回 code<br/>〔RFC 6749〕
        B->>W: GET /callback（应用示例），校验事务
        W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>兑换 code，而不是 request_uri<br/>〔RFC 7636 · RFC 6749〕
        K-->>W: 返回令牌集或协议错误
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `POST /realms/{realm}/protocol/openid-connect/ext/par/request` | [ParEndpoint.request()](../../services/src/main/java/org/keycloak/protocol/oidc/par/endpoints/ParEndpoint.java#L91) → [ParEndpointRequestParserProcessor.parseRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/par/endpoints/request/ParEndpointRequestParserProcessor.java#L43) |
| 8 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpointRequestParserProcessor.parseRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/request/AuthorizationEndpointRequestParserProcessor.java#L55) → [AuthzEndpointParParser.parseRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/par/endpoints/request/AuthzEndpointParParser.java#L85) |
| 13 | `GET /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticate()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L328) → [AuthenticationProcessor.authenticate()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L959) |
| 15 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |
| 19 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |

图中其他断点：

- 第 4 步：[AuthorizationEndpointChecker.checkRedirectUri()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L148)。
- 第 9 步：[AuthzEndpointParParser.getRequestObject()](../../services/src/main/java/org/keycloak/protocol/oidc/par/endpoints/request/AuthzEndpointParParser.java#L113)。
- 第 11 步：[AuthorizationEndpointBase.createAuthenticationSession()](../../services/src/main/java/org/keycloak/protocol/AuthorizationEndpointBase.java#L181)。
- 第 12 步：[AuthenticationProcessor.redirectToFlow()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L982)。
- 第 16 步：[AuthzEndpointParParser.removeRequestObject()](../../services/src/main/java/org/keycloak/protocol/oidc/par/endpoints/request/AuthzEndpointParParser.java#L126)。

## 关键判断与应用处理

PAR 和 JAR 可以单独使用，`request_uri` 也可能是允许的外部请求对象地址。
本图展示 PAR 携带可选的 JAR，非 PAR 的 `request` 可直接由授权端点解析。
推送引用有效期、认证时长与授权码有效期互不等价。

## 源码与验证

- [ParEndpoint.request()](../../services/src/main/java/org/keycloak/protocol/oidc/par/endpoints/ParEndpoint.java#L91) → [AuthzEndpointParParser.parseRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/par/endpoints/request/AuthzEndpointParParser.java#L85) → [OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)，JAR 解析看 [AuthzEndpointRequestObjectParser](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/request/AuthzEndpointRequestObjectParser.java#L44)。
- [ParTest.requestUriLifetimeDoesNotLimitAuthenticationSessionLength()](../../tests/base/src/test/java/org/keycloak/tests/oauth/par/ParTest.java#L132) 和 [OIDCAdvancedRequestParamsTest.requestObjectRequiredProvidedInRequestParam()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L393)。

验收：对照引用所属客户端、过期、允许的重启行为和授权完成后的一次性消费，区分取出引用与最终消费。
