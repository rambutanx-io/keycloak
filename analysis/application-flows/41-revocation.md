# 41｜撤销访问令牌或刷新令牌

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户停用一项集成，应用不应继续用原令牌换取访问**

- 入口：`POST /realms/{realm}/protocol/openid-connect/revoke`。
- 前提：客户端已按注册方式完成认证，明确需要撤销的令牌及其类型。
- 结果：授权服务器处理撤销，客户端停止使用本地凭据。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant C as 客户端
    participant K as Keycloak
    participant S as 会话与用户存储
    participant A as 业务 API
    U->>C: 关闭已授权的业务集成
    C->>K: POST /realms/{realm}/protocol/openid-connect/revoke<br/>TokenRevocationEndpoint.revoke()<br/>token 和可选 token_type_hint
    K->>K: TokenRevocationEndpoint.checkIssuedFor()<br/>核对提交方与令牌归属
    alt 不允许调用
        K-->>C: 返回协议错误，不能宣称服务端已完成撤销
    else 接受撤销请求
        alt 访问令牌
            K->>S: TokenRevocationEndpoint.revokeAccessToken()<br/>处理访问令牌撤销
        else 刷新令牌，示例为默认 Provider
            K->>S: DefaultRefreshTokenProvider.revokeToken()<br/>按类型处理在线或离线会话
        end
        K-->>C: 返回撤销处理结果
        C->>C: 停止本地使用并清理恰当的凭据
    end
    opt 资源端需要重新确认令牌状态
        A->>K: POST /realms/{realm}/protocol/openid-connect/token/introspect<br/>TokenIntrospectionEndpoint.introspect()<br/>由获准的资源端执行内省
        K-->>A: 返回当前可用状态
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `POST /realms/{realm}/protocol/openid-connect/revoke` | [TokenRevocationEndpoint.revoke()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenRevocationEndpoint.java#L90) → [TokenRevocationEndpoint.checkIssuedFor()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenRevocationEndpoint.java#L232) |
| 9 | `POST /realms/{realm}/protocol/openid-connect/token/introspect` | [TokenIntrospectionEndpoint.introspect()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenIntrospectionEndpoint.java#L85) → [AccessTokenIntrospectionProvider.introspect()](../../services/src/main/java/org/keycloak/protocol/oidc/AccessTokenIntrospectionProvider.java#L85) |

## 关键判断与应用处理

访问令牌撤销和刷新令牌撤销可能影响不同的服务器状态。
成功响应不证明令牌此前有效，也不是所有资源服务都立即重新检查的保证。
若用户要撤回应用获准范围见 [42 撤回应用同意与断开应用访问](42-revoke-consent.md)。

## 源码与验证

- [TokenRevocationEndpoint.revoke()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenRevocationEndpoint.java#L90) → [TokenRevocationEndpoint.checkIssuedFor()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenRevocationEndpoint.java#L232) → [TokenRevocationEndpoint.revokeAccessToken()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenRevocationEndpoint.java#L278) 或 [DefaultRefreshTokenProvider.revokeToken()](../../services/src/main/java/org/keycloak/protocol/oidc/refresh/DefaultRefreshTokenProvider.java#L99)。
- 参考 [TokenRevocationTest.testRevokeAccessToken()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/TokenRevocationTest.java#L174) 和 [TokenRevocationTest.testRevokeOfflineToken()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/TokenRevocationTest.java#L203)。

验收：检查撤销后内省、后续刷新及资源端本地 JWT 验证的差异，分开记录在线和离线授权。
