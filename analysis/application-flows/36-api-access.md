# 36｜调用受保护 API 与在线内省

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户登录成功，服务如何决定是否允许读取具体订单？**

- 入口：应用请求 API，按需 `POST O/token/introspect`。
- 前提：API 已配置可信 issuer、目标受众与授权策略，内省调用方具备相应权限。
- 结果：有效令牌通过身份检查，业务 API 再作授权决定。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant A as 业务 API
    participant K as Keycloak
    participant DB as 业务数据
    C->>A: GET /orders/{id}，携带访问令牌
    alt 本地验证 JWT
        A->>A: 用受信密钥校验签名、issuer、时效与 audience
    else 需要在线内省
        A->>K: POST O/token/introspect，服务端认证并提交待查令牌
        K->>K: 校验内省调用者权限与被查令牌状态
        K-->>A: 返回 active 和允许公开的字段，或调用错误
    end
    alt 无法确认有效的目标凭据
        A-->>C: 拒绝或按故障策略处理，不放行数据
    else 身份有效但无操作资格
        A-->>C: 403，不返回受保护数据
    else 拥有读角色
        A->>DB: 按可信租户和目标订单范围查询
        DB-->>A: 返回可见记录或无结果
        A-->>C: 返回允许的数据或资源不可见结果
    end
```

## 关键判断与应用处理

离线校验 JWT 与在线内省是两条可选的验证路径，不是要求每个请求同时执行。
`active=true` 不能替代业务权限和租户归属检查。
以下 401 和 403 是示例 API 的语义，不是所有资源端的统一实现。

## 源码与验证

- [TokenIntrospectionEndpoint.introspect()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenIntrospectionEndpoint.java#L85) → [AccessTokenIntrospectionProvider.introspect()](../../services/src/main/java/org/keycloak/protocol/oidc/AccessTokenIntrospectionProvider.java#L85)，客户端权限来源见 [TokenManager.getAccess()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L601)。
- 参考 [TokenIntrospectionTest.testIntrospectAccessToken()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/TokenIntrospectionTest.java#L370) 和 [业务决策](../business-domains/02-authorization.md)。

验收：让有角色和无角色的用户使用面向同一 API 的令牌，再验证受众不匹配的令牌会被拒绝。
