# 09｜会话、设备与注销

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/managing-sessions.adoc)

**员工在手机上退出订单应用，为什么电脑上的报表应用仍然在线？**

“退出”有多个操作对象：应用本地会话、Keycloak 的一个客户端会话、整个用户会话，或者某用户的全部在线与离线访问。
设计退出按钮时应写清承诺的范围，不能把所有按钮都命名为“退出所有设备”。

## 先按用户意图区分操作

| 用户意图 | 处理位置 | 要验证的结果 |
| --- | --- | --- |
| 离开当前应用 | 清理应用自己的登录状态，根据需要发起 RP 注销 | 同一浏览器再次访问时是否允许 SSO 复用 |
| 结束某台设备上的会话 | Account Console → Device activity，选择目标会话 | 对应会话无法再刷新，非目标设备仍能正常使用 |
| 结束指定应用的会话 | 账户 API 的 `applications/{clientId}/sessions` | 目标客户端关联被处理，不要误把它当成撤销所有客户端的同意 |
| 管理员对用户整体注销 | `POST /admin/realms/{realm}/users/{user-id}/logout` | 当前版本同时遍历在线、离线会话，另查下游注销联动 |

## 追踪登录、超时与清理

1. 登录前由根认证会话按 `tabId` 区分不同尝试，成功后 [TokenManager.attachAuthenticationSession()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L530) 将客户端挂到用户会话。
2. [AuthenticationManager.isSessionValid()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L209) 与 [AuthenticationManager.isClientSessionValid()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L237) 分别检查用户和客户端时间边界；`Idle` 与最近活动有关，`Max` 与起始时间有关。
3. [AccountRestService.revokeApplicationSessions()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L408) 操作当前用户和指定客户端，[UserResource.logout()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L833) 是管理员对用户的操作，[RealmAdminResource.deleteSession()](../../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L755) 则按会话 ID 和离线标志定位。
4. 区分 [前通道](../standards/oidc-frontchannel.md) 和 [后通道](../standards/oidc-backchannel.md)，还要检查应用是否真的销毁自己的会话。

## 验收与边界

用两台设备和两个客户端分别测试单应用、单设备、用户全局注销，记录预期保留的会话和实际刷新结果。
[SessionRestServiceTest.testLogout()](../../tests/base/src/test/java/org/keycloak/tests/account/SessionRestServiceTest.java#L291) 查看用户自助操作，[OfflineTokenSessionManagementTest.onlineOfflineTokenLogout()](../../tests/base/src/test/java/org/keycloak/tests/oauth/OfflineTokenSessionManagementTest.java#L150) 与 [RefreshTokenTest.offlineRefreshAfterLogout()](../../tests/base/src/test/java/org/keycloak/tests/oauth/RefreshTokenTest.java#L239) 对比两种注销范围。
已签发的自包含访问令牌还受资源端检查方式影响，详细对象关系见 [Session 专题](../11-session-models.md)。

关联领域：[01 身份认证与单点登录](01-authentication.md) · [11 令牌签发、刷新与撤销](11-tokens.md) · [13 用户同意与授权记录](13-consent.md)。
