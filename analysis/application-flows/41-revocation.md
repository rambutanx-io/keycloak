# 41｜撤销访问令牌或刷新令牌

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户停用一项集成，应用不应继续用原令牌换取访问**

- 入口：`POST /realms/{realm}/protocol/openid-connect/revoke`。
- 前提：客户端已按注册方式完成认证，明确需要撤销的令牌及其类型。
- 结果：授权服务器处理撤销，客户端停止使用本地凭据。

## 背景介绍

应用有时需要停止使用自己持有的某份令牌，而用户仍希望保留其他应用的登录状态。
撤销请求以令牌为输入，影响范围取决于令牌种类和服务端对关联会话的处理，不能只删除客户端本地副本就认定服务端已撤销。

## 使用场景

- **停止一个同步任务**：用户关闭订单导出功能，连接器后端撤销持有的刷新凭据并清理副本，任务调度器也停止尝试续期。
- **废弃旧访问凭据**：更换集成配置后，客户端请求撤销旧令牌，并按资源端使用[本地验证还是在线内省](36-api-access.md)判断何时能观察到变化。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、7 | [RFC 7009 · 令牌撤销](../standards/rfc-7009.md) [§2.1](https://www.rfc-editor.org/rfc/rfc7009.html#section-2.1)、[§2.2](https://www.rfc-editor.org/rfc/rfc7009.html#section-2.2) | 撤销请求提交 `token` 和可选提示，正常响应不证明此前令牌一定有效 |
| 5、6 | [KC · 会话实现](../11-session-models.md) | 不同令牌的撤销记录和关联会话处理是服务端实现，不保证外部 API 的即时感知 |
| 9、10 | [RFC 7662 · 令牌内省](../standards/rfc-7662.md) [§2.1](https://www.rfc-editor.org/rfc/rfc7662.html#section-2.1)、[§2.2](https://www.rfc-editor.org/rfc/rfc7662.html#section-2.2) | 后续内省用于另行查询当前状态，不是撤销协议强制执行的下一跳 |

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
    C->>K: POST /realms/{realm}/protocol/openid-connect/revoke<br/>TokenRevocationEndpoint.revoke()<br/>token 和可选 token_type_hint<br/>〔RFC 7009〕
    K->>K: TokenRevocationEndpoint.checkIssuedFor()<br/>核对提交方与令牌归属
    alt 不允许调用
        K-->>C: 返回协议错误，不能宣称服务端已完成撤销
    else 接受撤销请求
        alt 访问令牌
            K->>S: TokenRevocationEndpoint.revokeAccessToken()<br/>处理访问令牌撤销<br/>〔KC〕
        else 刷新令牌，示例为默认 Provider
            K->>S: DefaultRefreshTokenProvider.revokeToken()<br/>按类型处理在线或离线会话<br/>〔KC〕
        end
        K-->>C: 返回撤销处理结果<br/>〔RFC 7009〕
        C->>C: 停止本地使用并清理恰当的凭据
    end
    opt 资源端需要重新确认令牌状态
        A->>K: POST /realms/{realm}/protocol/openid-connect/token/introspect<br/>TokenIntrospectionEndpoint.introspect()<br/>由获准的资源端执行内省<br/>〔RFC 7662〕
        K-->>A: 返回当前可用状态<br/>〔RFC 7662〕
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
