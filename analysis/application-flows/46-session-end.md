# 46｜单设备、单应用和旧式令牌注销

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户只想踢出一台设备，或旧客户端通过刷新令牌退出**

- 入口：账户会话 API 或兼容 `POST /realms/{realm}/protocol/openid-connect/logout`。
- 前提：当前用户拥有相应账户操作权限，旧式客户端必须满足该端点的认证规则。
- 结果：按选定范围结束会话，其他会话分别验证。

## 背景介绍

用户说“帮我退出”时，可能只想停止旧电脑上的一次登录，也可能想让某个应用在所有终端上都断开。
这两个目标分别以会话和客户端为对象，界面需要在确认前明确展示将受影响的范围。

## 使用场景

- **忘记退出公用电脑**：用户在手机账户中心按设备和登录时间找到那次会话，远程结束它，而不是直接结束当前手机上的统一登录。
- **停止某个应用的所有连接**：用户不再使用桌面同步工具，按客户端断开它在各终端的会话；若还要取消此前批准的数据访问范围，则进一步[撤回同意](42-revoke-consent.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、4、5 | [KC · 账户 API](../../docs/guides/server-admin/account-console.adoc) | 设备与应用会话管理是账户 API，不是 OIDC Session Management 的 iframe 协议 |
| 6 | [KC · 兼容注销](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L357) | POST 携带 `refresh_token` 的旧式注销与标准 RP-Initiated Logout 使用同一路径，但请求契约不同 |
| 9 | [OIDC Back-Channel Logout 1.0](../standards/oidc-backchannel.md) [§2.5](https://openid.net/specs/openid-connect-backchannel-1_0.html#rfc.section.2.5) | 仅在使用 OIDC 后通道通知的分支中适用 |
| 12、13 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§6](https://www.rfc-editor.org/rfc/rfc6749.html#section-6) | 用刷新请求验证注销结果是独立操作，并非注销消息的一部分 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant C as 客户端
    participant K as Keycloak
    participant S as 会话与用户存储
    participant R as 下游应用
    alt 账户中心结束指定会话
        U->>B: 选择目标设备
        B->>K: GET /realms/{realm}/account/sessions/devices<br/>SessionResource.devices()<br/>列出当前用户的设备会话<br/>〔KC〕
        K-->>B: 返回本人的设备与会话
        B->>K: DELETE /realms/{realm}/account/sessions/{id}<br/>SessionResource.logout()<br/>按会话 id 结束登录<br/>〔KC〕
    else 账户中心断开指定应用
        B->>K: DELETE /realms/{realm}/account/applications/{clientId}/sessions<br/>AccountRestService.revokeApplicationSessions()<br/>仅处理指定 clientId<br/>〔KC〕
    else 兼容客户端按令牌注销
        C->>K: POST /realms/{realm}/protocol/openid-connect/logout<br/>LogoutEndpoint.logout()<br/>提交 refresh_token 和适用的客户端认证<br/>〔KC〕
    end
    K->>S: 核对权限、身份与目标范围
    K->>S: 清理对应会话或移除客户端关联
    opt 目标支持通知
        K->>R: POST {应用登记的后通道注销地址}（OIDC 示例）<br/>〔Back-Channel Logout〕
    end
    alt 来自账户中心
        K-->>B: 返回账户 API 处理结果
    else 来自旧式客户端
        K-->>C: 返回本次注销结果
    end
    C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ RefreshTokenGrantType.process()<br/>grant_type=refresh_token，检查原会话资格<br/>〔RFC 6749〕
    K-->>C: 依据新状态返回结果<br/>〔RFC 6749〕
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/account/sessions/devices` | [SessionResource.devices()](../../services/src/main/java/org/keycloak/services/resources/account/SessionResource.java#L95) |
| 4 | `DELETE /realms/{realm}/account/sessions/{id}` | [SessionResource.logout()](../../services/src/main/java/org/keycloak/services/resources/account/SessionResource.java#L171) → [AuthenticationManager.backchannelLogout()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L294) |
| 5 | `DELETE /realms/{realm}/account/applications/{clientId}/sessions` | [AccountRestService.revokeApplicationSessions()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L408) → [AuthenticationManager.backchannelLogoutUserSessionFromClient()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L750) |
| 6 | `POST /realms/{realm}/protocol/openid-connect/logout` | [LogoutEndpoint.logout()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L357) → [LogoutEndpoint.logoutToken()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L533) |
| 12 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [RefreshTokenGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/RefreshTokenGrantType.java#L56) |

## 关键判断与应用处理

| 入口 | 当前实现实际处理的对象 |
| --- | --- |
| `DELETE /realms/{realm}/account/sessions/{id}` | 同时查找该 ID 对应的在线、离线会话，只处理属于当前用户的记录，不等于清空该设备上所有独立登录 |
| `DELETE /realms/{realm}/account/sessions` | [遍历当前用户在线与离线会话](../../services/src/main/java/org/keycloak/services/resources/account/SessionResource.java#L143)，是否包含当前会话由 `current` 控制 |
| `DELETE /realms/{realm}/account/applications/{clientId}/sessions` | 跨在线和离线会话断开该应用，若父会话再无其他客户端关联也会清理父会话 |
| `POST /realms/{realm}/protocol/openid-connect/logout` 且请求体包含 `refresh_token` | [POST 分派](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L357) 进入兼容逻辑，不走普通 RP 发起的浏览器注销确认 |

账户 API 的 `204` 不能单独证明某条会话此前存在，应重新查询会话列表并核实后续刷新结果。
旧式模式是 Keycloak 兼容行为，新浏览器应用建议使用 [43 应用发起 OIDC 单点注销](43-rp-logout.md)。
管理员全用户注销另见 [会话专题](../11-session-models.md)。

## 源码与验证

- [SessionResource](../../services/src/main/java/org/keycloak/services/resources/account/SessionResource.java#L171)、[AccountRestService.revokeApplicationSessions()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L408) 与 [LogoutEndpoint.logoutToken()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L533)。
- 参考 [SessionRestServiceTest.testLogout()](../../tests/base/src/test/java/org/keycloak/tests/account/SessionRestServiceTest.java#L291) 和 [LogoutTest.postLogout()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/LogoutTest.java#L117)。

验收：在两个浏览器、两个客户端上操作，核对目标会话的后续刷新被拒绝，并确认未选会话符合预期。
