# 39｜离线委托与后台续期

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户不在线时，已授权的报表任务如何代表用户继续工作？**

- 入口：`O/auth` 请求 `offline_access`，后续 `O/token` 刷新。
- 前提：用户具备离线访问角色，客户端有效范围允许该能力，有可信后端保存离线令牌。
- 结果：形成独立离线会话及受约束的刷新能力。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    participant A as 业务 API
    U->>B: 同意后台生成定期报表
    W-->>B: 跳转授权请求，申请 openid 与 offline_access
    B->>K: 登录并按配置确认离线访问
    K-->>B: 允许后回调授权码
    B->>W: 交付授权结果
    W->>K: 使用 code 和 verifier 换码
    K->>S: 检查资格，建立或更新离线用户与客户端会话
    K-->>W: 返回获准的离线刷新凭据
    W->>W: 只在受控服务端保存
    Note over W,K: 用户已离开，后台任务稍后启动
    W->>K: POST O/token，以离线令牌执行刷新
    K->>S: 查离线会话及其独立期限
    alt 有效且未撤销
        K-->>W: 新的访问令牌和可能更新的离线凭据
        W->>A: 以用户委托范围生成报表
    else 已过期或撤销
        K-->>W: 拒绝刷新
        W->>W: 停止任务并要求重新授权
    end
```

## 关键判断与应用处理

离线访问仍代表特定用户，和 [49 服务账号与机器授权](49-client-credentials.md) 的应用自身身份不同。
普通在线注销不必然终止离线访问，管理员全用户注销路径则会处理离线会话。
应同时考虑离线空闲上限、可选最大期限和刷新轮换。

## 源码与验证

- [DefaultRefreshTokenProvider.generateRefreshToken()](../../services/src/main/java/org/keycloak/protocol/oidc/refresh/DefaultRefreshTokenProvider.java#L49) → [UserSessionManager.createOrUpdateOfflineSession()](../../services/src/main/java/org/keycloak/services/managers/UserSessionManager.java#L57) → [TokenManager.validateToken()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L180)。
- 对照 [OfflineTokenSessionManagementTest.onlineOfflineTokenLogout()](../../tests/base/src/test/java/org/keycloak/tests/oauth/OfflineTokenSessionManagementTest.java#L150) 和 [RefreshTokenTest.offlineRefreshAfterLogout()](../../tests/base/src/test/java/org/keycloak/tests/oauth/RefreshTokenTest.java#L239)。

验收：对比仅结束在线会话、明确撤销离线授权和管理员注销后的三个刷新结果。
