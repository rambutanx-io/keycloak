# 39｜离线委托与后台续期

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户不在线时，已授权的报表任务如何代表用户继续工作？**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` 请求 `offline_access`，后续 `/realms/{realm}/protocol/openid-connect/token` 刷新。
- 前提：用户具备离线访问角色，客户端有效范围允许该能力，有可信后端保存离线令牌。
- 结果：形成独立离线会话及受约束的刷新能力。

## 背景介绍

有些任务必须在用户关掉浏览器甚至结束日常登录后继续执行，但每次读取的数据仍应限于这位用户获准访问的范围。
这类委托需要用户知情、后端能够妥善保管离线凭据，并且有明确的停止和重新授权入口。

## 使用场景

- **订阅个人周报**：财务主管授权系统每周一生成自己负责区域的销售报告，任务按该主管的委托获取访问令牌，资格被撤回时停止投递。
- **后台同步个人日历**：员工允许连接器在下班后同步本人安排，断开连接时还要处理离线授权；若任务始终以企业系统自己的身份运行，改用[服务账号](49-client-credentials.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3、8、9、12 | [OIDC Core 1.0](../standards/oidc-core.md) [§11](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.11)、[§3.1.3](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.3) | `offline_access` 表达离线委托，需符合请求条件与用户同意要求 |
| 5、7、9、13、17 | [KC · 离线会话](../../docs/guides/server-admin/partials/managing-sessions/offline.adoc) | 登录和同意页面，以及单独存储的离线会话和期限，都是 Keycloak 的实现选择 |
| 10、11、12 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2)、[§4.1.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.3) | 首次取得离线资格仍经过授权码回调和换码 |
| 3、12 | [RFC 7636 · PKCE](../standards/rfc-7636.md) [§4.3](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.3)、[§4.5](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.5) | 这里 PKCE 用于首次换码，后续刷新不重新提交该次 verifier |
| 16、18、20 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§6](https://www.rfc-editor.org/rfc/rfc6749.html#section-6)；[OIDC Core 1.0](../standards/oidc-core.md) [§12](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.12) | 后台仍用 `refresh_token` 授权类型，不存在单独的 `offline_token` Grant |
| 19 | [RFC 6750 · Bearer](../standards/rfc-6750.md) [§2.1](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1) | 本例仅将刷新获得的 Bearer 访问令牌交给报表 API |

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
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>scope=openid offline_access<br/>〔OIDC Core · RFC 7636〕
    opt 需要交互登录
        K-->>B: 200 登录页
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>按页面提交<br/>〔KC〕
    end
    opt 需要确认离线授权
        K-->>B: 引导用户进入同意页
        B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=OAUTH_GRANT<br/>〔KC〕
        K-->>B: 显示 offline_access 相关同意信息<br/>〔OIDC Core〕
        B->>K: POST /realms/{realm}/login-actions/consent<br/>LoginActionsService.processConsent()<br/>确认所需授权<br/>〔OIDC Core · KC〕
    end
    K-->>B: OIDCLoginProtocol.authenticated()<br/>302 传递授权码<br/>〔RFC 6749〕
    B->>W: GET /callback（应用示例），交付授权结果<br/>〔RFC 6749〕
    W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>用 code 和 verifier 兑换<br/>〔OIDC Core · RFC 6749 · RFC 7636〕
    K->>S: UserSessionManager.createOrUpdateOfflineSession()<br/>建立或更新离线会话<br/>〔KC〕
    K-->>W: 返回获准的离线刷新凭据
    W->>W: 只在受控服务端保存
    Note over W,K: 用户已离开，后台任务稍后启动
    W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ RefreshTokenGrantType.process()<br/>grant_type=refresh_token，提交离线令牌<br/>〔RFC 6749 · OIDC Core〕
    K->>S: UserSessionManager.findOfflineUserSession()<br/>检查独立的离线会话和期限<br/>〔KC〕
    alt 有效且未撤销
        K-->>W: 新的访问令牌和可能更新的离线凭据<br/>〔RFC 6749 · OIDC Core〕
        W->>A: POST /reports（业务 API 示例），按委托生成报表<br/>〔RFC 6750〕
    else 已过期或撤销
        K-->>W: 拒绝刷新<br/>〔RFC 6749 · OIDC Core〕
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
