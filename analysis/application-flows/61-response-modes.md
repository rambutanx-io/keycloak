# 61｜授权响应模式：Query、Fragment、Form Post 与 JARM

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**同一回调为何有时收到 GET、有时是 POST、有时只有一个 response 参数？**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` + `response_mode`。
- 前提：回调处理器明确允许的传输模式，使用 JARM 时还须配置相应算法与密钥。
- 结果：客户端按约定模式读取并验证授权响应。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant B as 浏览器
    participant K as Keycloak
    participant W as 应用后端
    C->>B: 选择约定的响应模式并发起授权
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>提交 response_type 与 response_mode
    K->>K: AuthorizationEndpointChecker.checkResponseType()<br/>校验模式与类型，按需完成认证
    K->>K: OIDCRedirectUriBuilder.fromUri()<br/>根据 response_mode 选择响应构造器
    opt JARM 变体
        K->>K: OIDCRedirectUriBuilder.JWTRedirectUriBuilder.build()<br/>封装授权响应 JWT，签名并按配置加密
    end
    alt query 或 query.jwt
        K-->>B: 302 Location 指向带查询参数的回调
        B->>W: GET /callback（应用示例），携带参数或 response
    else fragment 或 fragment.jwt
        K-->>B: 302 Location 指向带片段的回调
        B->>C: 浏览器端读取 fragment，服务器收不到片段
    else form_post 或 form_post.jwt
        K-->>B: 200 返回指向已登记回调地址的自动提交表单
        B->>W: POST /callback（应用示例），携带字段或 response
    end
    Note over C,W: 实际接收方先验证外层响应，再按结果选择换码或处理错误
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpointChecker.checkResponseType()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L183) → [OIDCResponseMode.parse()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCResponseMode.java#L39) |

图中其他断点：

- 第 5 步：[OIDCRedirectUriBuilder.JWTRedirectUriBuilder.build()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCRedirectUriBuilder.java#L239)。

## 关键判断与应用处理

`response_type` 选内容，`response_mode` 选传输。
fragment 不作为 HTTP 查询参数发给应用服务器，表单模式则需要能接收 POST 的回调。
JARM 签名封装的是授权响应，不能当作身份令牌或访问令牌。

## 源码与验证

- [OIDCResponseMode.parse()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCResponseMode.java#L39) → [OIDCRedirectUriBuilder.fromUri()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCRedirectUriBuilder.java#L59)，JWT 结果见 [OIDCRedirectUriBuilder](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCRedirectUriBuilder.java#L239)。
- 参考 [AuthorizationCodeTest.authorizationRequestFormPostResponseMode()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L294) 与 [AuthorizationTokenResponseModeTest.authorizationRequestFormPostJWTResponseMode()](../../tests/base/src/test/java/org/keycloak/tests/oidc/AuthorizationTokenResponseModeTest.java#L143)。

验收：在授权码场景比较普通表单回调与 JWT 封装的表单回调，分别检查 state、issuer、响应错误和预期接收方。
