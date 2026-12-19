# 38｜在线刷新与会话失效

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**访问令牌临近过期，怎样无须反复弹出登录页？**

- 入口：`POST O/token` + `grant_type=refresh_token`。
- 前提：客户端持有允许使用的刷新令牌，在线用户和客户端会话仍需有效。
- 结果：签发新令牌，或结束本地刷新流程。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant K as Keycloak
    participant S as 会话与用户存储
    participant A as 业务 API
    C->>C: 在发送请求前判断访问令牌已临近过期
    C->>C: 同一会话合并并发刷新请求
    C->>K: POST O/token，refresh_token 和适用客户端认证
    K->>K: 选择 RefreshTokenGrantType 并验证刷新令牌
    K->>S: 查询用户、客户端会话、状态与范围
    alt 刷新资格已丧失
        K-->>C: 返回 invalid_grant 等终止性错误
        C->>C: 停止复用本次凭据并按需重新授权
    else 允许刷新
        K->>S: 按策略更新会话活动和刷新状态
        K-->>C: 返回新 Access Token 及可能轮换的 Refresh Token
        C->>C: 安全替换令牌集，释放等待请求
        C->>A: 使用新令牌调用业务接口
        A-->>C: 返回业务响应
    end
```

## 关键判断与应用处理

刷新不重新采集用户密码，也不保证身份认证时间更新。
若返回新 Refresh Token，应原子地替换旧值并协调并发刷新。
确认刷新资格丧失后重新发起浏览器授权，而不是无限循环。

## 源码与验证

- [RefreshTokenGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/RefreshTokenGrantType.java#L56) → [TokenManager.validateToken()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L180) → [AuthenticationManager.isClientSessionValid()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L237)。
- 参考 [RefreshTokenTest.refreshTokenRequest()](../../tests/base/src/test/java/org/keycloak/tests/oauth/RefreshTokenTest.java#L336) 和 [SessionTimeoutValidationTest.testIsSessionValid()](../../tests/base/src/test/java/org/keycloak/tests/session/SessionTimeoutValidationTest.java#L42)。

验收：验证正常刷新和管理员注销后刷新，比较会话标识、令牌到期时间、错误处理与并发更新行为。
