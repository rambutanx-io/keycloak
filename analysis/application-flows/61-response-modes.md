# 61｜授权响应模式：Query、Fragment、Form Post 与 JARM

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**同一回调为何有时收到 GET、有时是 POST、有时只有一个 response 参数？**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` + `response_mode`。
- 前提：回调处理器明确允许的传输模式，使用 JARM 时还须配置相应算法与密钥。
- 结果：客户端按约定模式读取并验证授权响应。

## 背景介绍

两个客户端即使都申请授权码，结果也可能分别通过地址栏参数或浏览器自动提交的表单到达。
应用要根据回调接收方的能力和双方约定选择传递方式，使用 JARM 时还需识别并验证封装授权响应的 JWT。

## 使用场景

- **回调从前端迁到后端**：旧页面从地址片段读取结果，改由服务器接收后却看不到这些字段，团队需改用后端能接收的查询参数或表单模式。
- **合作方要求签名响应**：金融平台与客户端约定使用 JARM，回调端先核验 `response` 中的授权结果，再按实际内容处理授权码或错误；如需保护发出的请求，另看[PAR 与 JAR](62-par-jar.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、6、8 | [OAuth Multiple Response Type Encoding Practices](../standards/oauth-response-types.md) [§2.1](https://openid.net/specs/oauth-v2-multiple-response-types-1_0.html#rfc.section.2.1) | `response_mode` 选择参数传输方式，URL 片段只在浏览器端可见 |
| 10、11 | [OAuth Form Post Response Mode](../standards/oauth-form-post.md) [§2](https://openid.net/specs/oauth-v2-form-post-response-mode-1_0.html#rfc.section.2) | 授权服务器返回 HTML 表单，由浏览器向应用回调发起 POST |
| 5、7、9、11 | [JARM · JWT 授权响应模式](../standards/jarm.md) [§2.1](https://openid.net/specs/oauth-v2-jarm.html#section-2.1)、[§2.3](https://openid.net/specs/oauth-v2-jarm.html#section-2.3)、[§2.4](https://openid.net/specs/oauth-v2-jarm.html#section-2.4) | 只有 JWT 变体把响应封装在 `response` 中，须先验证该授权响应再解释其内容 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant B as 浏览器
    participant K as Keycloak
    participant W as 应用后端
    C->>B: 选择约定的响应模式并发起授权
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>提交 response_type 与 response_mode<br/>〔OAuth Response Types〕
    K->>K: AuthorizationEndpointChecker.checkResponseType()<br/>校验模式与类型，按需完成认证
    K->>K: OIDCRedirectUriBuilder.fromUri()<br/>根据 response_mode 选择响应构造器
    opt JARM 变体
        K->>K: OIDCRedirectUriBuilder.JWTRedirectUriBuilder.build()<br/>封装授权响应 JWT，签名并按配置加密<br/>〔JARM〕
    end
    alt query 或 query.jwt
        K-->>B: 302 Location 指向带查询参数的回调<br/>〔OAuth Response Types〕
        B->>W: GET /callback（应用示例），携带参数或 response<br/>〔JARM〕
    else fragment 或 fragment.jwt
        K-->>B: 302 Location 指向带片段的回调<br/>〔OAuth Response Types〕
        B->>C: 浏览器端读取 fragment，服务器收不到片段<br/>〔JARM〕
    else form_post 或 form_post.jwt
        K-->>B: 200 返回指向已登记回调地址的自动提交表单<br/>〔Form Post〕
        B->>W: POST /callback（应用示例），携带字段或 response<br/>〔Form Post · JARM〕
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
