# 38｜在线刷新与会话失效

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**访问令牌临近过期，怎样无须反复弹出登录页？**

- 入口：`POST /realms/{realm}/protocol/openid-connect/token` + `grant_type=refresh_token`。
- 前提：客户端持有允许使用的刷新令牌，在线用户和客户端会话仍需有效。
- 结果：签发新令牌，或结束本地刷新流程。

## 背景介绍

员工在后台编辑一张很长的采购单时，短期访问令牌可能已经到期，但用户的在线会话仍然有效。
客户端可以利用已有的刷新资格取得下一份访问令牌，不必要求用户每隔几分钟中断工作重新登录。

## 使用场景

- **长表单提交**：提交前客户端发现访问令牌即将到期，先协调一次刷新再发起写入；若在线会话已结束，保留允许保存的草稿并引导重新登录。
- **并发加载多个面板**：工作台同时请求库存、价格和订单时，多项请求共用一次刷新结果，避免各自轮换同一份刷新凭据；需要用户离线后长期运行的任务则看[离线委托](39-offline.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3、8、11 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§6](https://www.rfc-editor.org/rfc/rfc6749.html#section-6)、[§5.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-5.2) | 使用 `grant_type=refresh_token`，区分成功续期与终止性 `invalid_grant` |
| 6、7 | [KC · 会话实现](../11-session-models.md) | 在线用户会话、客户端会话和本地超时检查由 Keycloak 实现 |
| 10、12 | [RFC 9700 · OAuth 安全最佳实践](../standards/rfc-9700.md) [§4.14.2](https://www.rfc-editor.org/rfc/rfc9700.html#section-4.14.2) | 发送者约束和刷新令牌轮换是安全措施，不能据此认为每次都返回新刷新令牌 |
| 13 | [RFC 6750 · Bearer](../standards/rfc-6750.md) [§2.1](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1) | 本例用新 Bearer 令牌访问业务 API |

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
    C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ RefreshTokenGrantType.process()<br/>grant_type=refresh_token，附刷新令牌和客户端认证<br/>〔RFC 6749〕
    K->>K: TokenManager.verifyRefreshToken()<br/>核验原刷新令牌，选择合适的 Provider
    K->>K: AbstractRefreshTokenProvider.refreshAccessToken()<br/>默认 Provider 进入会话和刷新资格检查
    K->>S: TokenManager.validateToken()<br/>核对在线用户会话与客户端关联<br/>〔KC〕
    K->>S: AuthenticationManager.isClientSessionValid()<br/>检查对应的客户端会话有效期<br/>〔KC〕
    alt 刷新资格已丧失
        K-->>C: 返回 invalid_grant 等终止性错误<br/>〔RFC 6749〕
        C->>C: 停止复用本次凭据并按需重新授权
    else 允许刷新
        K->>S: 按策略更新会话活动和刷新状态<br/>〔RFC 9700〕
        K-->>C: 返回新 Access Token 及可能轮换的 Refresh Token<br/>〔RFC 6749〕
        C->>C: 安全替换令牌集，释放等待请求<br/>〔RFC 9700〕
        C->>A: GET /orders（业务 API 示例），使用新令牌<br/>〔RFC 6750〕
        A-->>C: 返回业务响应
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [RefreshTokenGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/RefreshTokenGrantType.java#L56) → [TokenManager.verifyRefreshToken()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L387) |

图中其他断点：

- 第 5 步：[AbstractRefreshTokenProvider.refreshAccessToken()](../../services/src/main/java/org/keycloak/protocol/oidc/refresh/AbstractRefreshTokenProvider.java#L62)。

## 关键判断与应用处理

刷新不重新采集用户密码，也不保证身份认证时间更新。
若返回新 Refresh Token，应原子地替换旧值并协调并发刷新。
确认刷新资格丧失后重新发起浏览器授权，而不是无限循环。

## 源码与验证

- [RefreshTokenGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/RefreshTokenGrantType.java#L56) → [TokenManager.validateToken()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L180) → [AuthenticationManager.isClientSessionValid()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L237)。
- 参考 [RefreshTokenTest.refreshTokenRequest()](../../tests/base/src/test/java/org/keycloak/tests/oauth/RefreshTokenTest.java#L336) 和 [SessionTimeoutValidationTest.testIsSessionValid()](../../tests/base/src/test/java/org/keycloak/tests/session/SessionTimeoutValidationTest.java#L42)。

验收：验证正常刷新和管理员注销后刷新，比较会话标识、令牌到期时间、错误处理与并发更新行为。
