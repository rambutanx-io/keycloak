# 36｜调用受保护 API 与在线内省

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户登录成功，服务如何决定是否允许读取具体订单？**

- 入口：应用请求 API，按需 `POST /realms/{realm}/protocol/openid-connect/token/introspect`。
- 前提：API 已配置可信 issuer、目标受众与授权策略，内省调用方具备相应权限。
- 结果：有效令牌通过身份检查，业务 API 再作授权决定。

## 背景介绍

订单网站能识别已登录的顾客，但独立部署的订单 API 仍要判断请求是否来自获准的调用方，以及目标订单是否属于当前用户。
API 可以在本地验证符合要求的令牌，也可以按策略向发行者查询令牌状态，之后还要执行自身的业务权限检查。

## 使用场景

- **高频订单查询**：订单 API 使用[可信发行者的公钥](01-discovery.md)在本地校验签名、时效和受众，再按租户与订单归属筛选结果，避免为每次列表翻页都远程查询。
- **需要了解当前令牌状态**：执行敏感操作前，获准的服务可以做在线内省；即便令牌仍然有效，也要单独确认调用人有权操作这一笔订单。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1 | [RFC 6750 · Bearer](../standards/rfc-6750.md) [§2.1](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1) | 应用以 Bearer 请求头携带访问令牌，具体订单 URL 由业务方定义 |
| 2、3 | [RFC 7517 · JWK / JWKS](../standards/rfc-7517.md) [§5](https://www.rfc-editor.org/rfc/rfc7517.html#section-5) | 选择本地验证时可通过可信 `jwks_uri` 更新公钥集合，不是每次访问都必须联网 |
| 4 | [RFC 7515 · JWS](../standards/rfc-7515.md) [§5.2](https://www.rfc-editor.org/rfc/rfc7515.html#section-5.2)；[RFC 7519 · JWT](../standards/rfc-7519.md) [§4.1](https://www.rfc-editor.org/rfc/rfc7519.html#section-4.1) | JWS 定义签名验证，JWT 定义注册声明；API 仍须按自身策略核对发行者和目标受众 |
| 5、7 | [RFC 7662 · 令牌内省](../standards/rfc-7662.md) [§2.1](https://www.rfc-editor.org/rfc/rfc7662.html#section-2.1)、[§2.2](https://www.rfc-editor.org/rfc/rfc7662.html#section-2.2) | 内省请求的是令牌活跃状态，不替代订单级授权 |
| 9、10 | 应用规则 | 角色、租户和记录归属的最终决定由资源端执行 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant A as 业务 API
    participant K as Keycloak
    participant DB as 业务数据
    C->>A: GET /orders/{id}（业务 API 示例），携带访问令牌<br/>〔RFC 6750〕
    alt 本地验证 JWT
        opt 本地尚无可用公钥，按可信发现配置更新
            A->>K: GET /realms/{realm}/protocol/openid-connect/certs<br/>OIDCLoginProtocolService.certs()<br/>从 jwks_uri 读取公钥<br/>〔RFC 7517〕
            K-->>A: 200 JWKS，按策略缓存<br/>〔RFC 7517〕
        end
        A->>A: 用受信密钥校验签名、issuer、时效与 audience<br/>〔RFC 7515 · RFC 7519〕
    else 需要在线内省
        A->>K: POST /realms/{realm}/protocol/openid-connect/token/introspect<br/>TokenIntrospectionEndpoint.introspect()<br/>服务端客户端认证并提交 token<br/>〔RFC 7662〕
        K->>K: TokenIntrospectionEndpoint.authorizeClient()<br/>核对调用方，委托内省提供商检查令牌
        K-->>A: 返回 active 和允许公开的字段，或调用错误<br/>〔RFC 7662〕
    end
    alt 无法确认有效的目标凭据
        A-->>C: 拒绝或按故障策略处理，不放行数据
    else 身份有效但无操作资格
        A-->>C: 403，不返回受保护数据<br/>〔应用〕
    else 拥有读角色
        A->>DB: 按可信租户和目标订单范围查询<br/>〔应用〕
        DB-->>A: 返回可见记录或无结果
        A-->>C: 返回允许的数据或资源不可见结果
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/protocol/openid-connect/certs` | [OIDCLoginProtocolService.certs()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L203) → [JWKSServerUtils.getRealmJwks()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/JWKSServerUtils.java#L38) |
| 5 | `POST /realms/{realm}/protocol/openid-connect/token/introspect` | [TokenIntrospectionEndpoint.introspect()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenIntrospectionEndpoint.java#L85) → [AccessTokenIntrospectionProvider.introspect()](../../services/src/main/java/org/keycloak/protocol/oidc/AccessTokenIntrospectionProvider.java#L85) |

图中其他断点：

- 第 6 步：[TokenIntrospectionEndpoint.authorizeClient()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenIntrospectionEndpoint.java#L161)。

## 关键判断与应用处理

离线校验 JWT 与在线内省是两条可选的验证路径，不是要求每个请求同时执行。
`active=true` 不能替代业务权限和租户归属检查。
以下 401 和 403 是示例 API 的语义，不是所有资源端的统一实现。

## 源码与验证

- [TokenIntrospectionEndpoint.introspect()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenIntrospectionEndpoint.java#L85) → [AccessTokenIntrospectionProvider.introspect()](../../services/src/main/java/org/keycloak/protocol/oidc/AccessTokenIntrospectionProvider.java#L85)，客户端权限来源见 [TokenManager.getAccess()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L601)。
- 参考 [TokenIntrospectionTest.testIntrospectAccessToken()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/TokenIntrospectionTest.java#L370) 和 [业务决策](../business-domains/02-authorization.md)。

验收：让有角色和无角色的用户使用面向同一 API 的令牌，再验证受众不匹配的令牌会被拒绝。
