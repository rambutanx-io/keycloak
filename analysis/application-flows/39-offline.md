# 39｜离线委托与后台续期

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户不在线时，已授权的报表任务如何代表用户继续工作？**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` 请求 `offline_access`，后续 `/realms/{realm}/protocol/openid-connect/token` 刷新。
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
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>scope=openid offline_access
    opt 需要交互登录
        K-->>B: 200 登录页
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>按页面提交
    end
    opt 需要确认离线授权
        K-->>B: 引导用户进入同意页
        B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=OAUTH_GRANT
        K-->>B: 显示 offline_access 相关同意信息
        B->>K: POST /realms/{realm}/login-actions/consent<br/>LoginActionsService.processConsent()<br/>确认所需授权
    end
    K-->>B: OIDCLoginProtocol.authenticated()<br/>302 传递授权码
    B->>W: GET /callback（应用示例），交付授权结果
    W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>用 code 和 verifier 兑换
    K->>S: UserSessionManager.createOrUpdateOfflineSession()<br/>建立或更新离线会话
    K-->>W: 返回获准的离线刷新凭据
    W->>W: 只在受控服务端保存
    Note over W,K: 用户已离开，后台任务稍后启动
    W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ RefreshTokenGrantType.process()<br/>grant_type=refresh_token，提交离线令牌
    K->>S: UserSessionManager.findOfflineUserSession()<br/>检查独立的离线会话和期限
    alt 有效且未撤销
        K-->>W: 新的访问令牌和可能更新的离线凭据
        W->>A: POST /reports（业务 API 示例），按委托生成报表
    else 已过期或撤销
        K-->>W: 拒绝刷新
        W->>W: 停止任务并要求重新授权
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) |
| 5 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [UsernamePasswordForm.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L56) |
| 7 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [AuthenticationManager.nextActionAfterAuthentication()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1111) |
| 9 | `POST /realms/{realm}/login-actions/consent` | [LoginActionsService.processConsent()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1070) |
| 12 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) → [DefaultRefreshTokenProvider.generateRefreshToken()](../../services/src/main/java/org/keycloak/protocol/oidc/refresh/DefaultRefreshTokenProvider.java#L49) |
| 16 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [RefreshTokenGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/RefreshTokenGrantType.java#L56) → [TokenManager.validateToken()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L180) |

图中其他断点：

- 第 10 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。
- 第 17 步：[UserSessionManager.findOfflineUserSession()](../../services/src/main/java/org/keycloak/services/managers/UserSessionManager.java#L82)。

## 关键判断与应用处理

离线访问仍代表特定用户，和 [49 服务账号与机器授权](49-client-credentials.md) 的应用自身身份不同。
普通在线注销不必然终止离线访问，管理员全用户注销路径则会处理离线会话。
应同时考虑离线空闲上限、可选最大期限和刷新轮换。

## 源码与验证

- [DefaultRefreshTokenProvider.generateRefreshToken()](../../services/src/main/java/org/keycloak/protocol/oidc/refresh/DefaultRefreshTokenProvider.java#L49) → [UserSessionManager.createOrUpdateOfflineSession()](../../services/src/main/java/org/keycloak/services/managers/UserSessionManager.java#L57) → [TokenManager.validateToken()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L180)。
- 对照 [OfflineTokenSessionManagementTest.onlineOfflineTokenLogout()](../../tests/base/src/test/java/org/keycloak/tests/oauth/OfflineTokenSessionManagementTest.java#L150) 和 [RefreshTokenTest.offlineRefreshAfterLogout()](../../tests/base/src/test/java/org/keycloak/tests/oauth/RefreshTokenTest.java#L239)。

验收：对比仅结束在线会话、明确撤销离线授权和管理员注销后的三个刷新结果。
