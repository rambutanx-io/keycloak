# 64｜DPoP 发送者约束

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用希望使用访问令牌时还必须证明持有对应密钥**

- 入口：令牌请求和资源请求分别携带 `DPoP` 证明。
- 前提：客户端库、Realm 策略及目标 API 均支持 DPoP，本例在授权码流程上增加约束。
- 结果：访问令牌绑定密钥，API 核对每次请求的证明。

## 背景介绍

普通 Bearer 令牌的使用者无须额外证明自己掌握某把私钥，所以令牌副本落到别人手里时也可能被使用。
DPoP 让客户端为具体 HTTP 请求生成持钥证明，资源服务器必须实际验证该证明与令牌的关联，才能获得这种约束。

## 使用场景

- **手机访问个人资料**：移动应用取得绑定到自身密钥的令牌后，每次向受保护接口发请求都生成对应证明，让 API 能拒绝只有令牌而没有匹配证明的调用。
- **多端接入选型**：网站和移动端都要访问同一 API，团队需要确认各端能否保存密钥并按目标 URI 生成证明；若是已有统一证书管理的后台服务，也可比较[mTLS 绑定](65-mtls.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3 | [RFC 9449 · DPoP](../standards/rfc-9449.md) [§10](https://www.rfc-editor.org/rfc/rfc9449.html#section-10)；[RFC 7636 · PKCE](../standards/rfc-7636.md) [§4.3](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.3)；[RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.1) | 可选的 `dpop_jkt` 关联密钥；`code_challenge` 关联 PKCE 验证值，两者用途不同 |
| 4、5 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2) | 授权响应仍然交付 `code` 和事务关联信息 |
| 6 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.3)；[RFC 7636 · PKCE](../standards/rfc-7636.md) [§4.5](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.5) | 客户端以授权码和 verifier 换码 |
| 6、8 | [RFC 9449 · DPoP](../standards/rfc-9449.md) [§5](https://www.rfc-editor.org/rfc/rfc9449.html#section-5)、[§6.1](https://www.rfc-editor.org/rfc/rfc9449.html#section-6.1) | 令牌端点接收本次证明，成功时令牌通过 `cnf.jkt` 关联公钥 |
| 9、10、11 | [RFC 9449 · DPoP](../standards/rfc-9449.md) [§4.3](https://www.rfc-editor.org/rfc/rfc9449.html#section-4.3)、[§7.1](https://www.rfc-editor.org/rfc/rfc9449.html#section-7.1) | 资源请求使用 DPoP 认证方案和针对该次请求的证明，不是普通 Bearer 调用 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant B as 浏览器
    participant K as Keycloak
    participant A as 业务 API
    C->>C: 为本次客户端实例准备密钥和独立的 PKCE 事务
    C->>B: 发起常规授权，可带 dpop_jkt
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>以授权码方式完成登录，按需绑定 dpop_jkt<br/>〔RFC 9449 · RFC 7636 · RFC 6749〕
    K-->>B: OIDCLoginProtocol.authenticated()<br/>302 返回本次授权码<br/>〔RFC 6749〕
    B->>C: GET /callback（应用示例），交付 code<br/>〔RFC 6749〕
    C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>客户端提交 code_verifier 和令牌端点的 DPoP 证明<br/>〔RFC 6749 · RFC 7636 · RFC 9449〕
    K->>K: DPoPUtil.handleDPoPHeader()<br/>验证证明，Grant 进一步核对密钥关联
    K-->>C: 200 返回带 cnf.jkt 的 DPoP 访问令牌<br/>〔RFC 9449〕
    C->>C: 为当前资源方法和目标地址创建新证明<br/>〔RFC 9449〕
    C->>A: GET /orders（业务 API 示例）<br/>Authorization 使用 DPoP 方案，同时附资源请求证明<br/>〔RFC 9449〕
    A->>A: 验证令牌、请求绑定、时效和重放策略<br/>〔RFC 9449〕
    A-->>C: 返回授权数据或拒绝不满足约束的请求
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) |
| 6 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) → [DPoPUtil.validateDPoPJkt()](../../services/src/main/java/org/keycloak/services/util/DPoPUtil.java#L303) |

图中其他断点：

- 第 4 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。

## 关键判断与应用处理

授权请求可用 `dpop_jkt` 提前关联密钥，PKCE 仍负责兑换关联。
Token 请求的证明不能照搬到不同资源 URI，资源服务器还需核对访问令牌与证明的绑定。
用户认证与 DPoP 是两个独立层次。

## 源码与验证

- [DPoPUtil.handleDPoPHeader()](../../services/src/main/java/org/keycloak/services/util/DPoPUtil.java#L146) → [DPoPUtil.validateDPoPJkt()](../../services/src/main/java/org/keycloak/services/util/DPoPUtil.java#L303)，资源端示例看 [UserInfoEndpoint.issueUserInfo()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/UserInfoEndpoint.java#L174)。
- [DPoPTest.testDPoPByPublicClientWithDpopJkt()](../../tests/base/src/test/java/org/keycloak/tests/oauth/DPoPTest.java#L300) 和 [RFC 9449](../standards/rfc-9449.md)。

验收：验证正常持有者可访问，缺少适用证明时资源端不接受绑定令牌，不要把公钥指纹误当成用户 ID。
