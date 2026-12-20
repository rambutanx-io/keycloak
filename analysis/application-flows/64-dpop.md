# 64｜DPoP 发送者约束

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用希望使用访问令牌时还必须证明持有对应密钥**

- 入口：令牌请求和资源请求分别携带 `DPoP` 证明。
- 前提：客户端库、Realm 策略及目标 API 均支持 DPoP，本例在授权码流程上增加约束。
- 结果：访问令牌绑定密钥，API 核对每次请求的证明。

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
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>以授权码方式完成登录，按需绑定 dpop_jkt
    K-->>B: OIDCLoginProtocol.authenticated()<br/>302 返回本次授权码
    B->>C: GET /callback（应用示例），交付 code
    C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>客户端提交 code_verifier 和令牌端点的 DPoP 证明
    K->>K: DPoPUtil.handleDPoPHeader()<br/>验证证明，Grant 进一步核对密钥关联
    K-->>C: 200 返回带 cnf.jkt 的 DPoP 访问令牌
    C->>C: 为当前资源方法和目标地址创建新证明
    C->>A: GET /orders（业务 API 示例）<br/>Authorization 使用 DPoP 方案，同时附资源请求证明
    A->>A: 验证令牌、请求绑定、时效和重放策略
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
