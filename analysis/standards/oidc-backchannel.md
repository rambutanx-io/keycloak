# OpenID Connect Back-Channel Logout 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-connect-backchannel-1_0.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L30)

身份提供方从服务端向应用发送注销通知。

## 从功能到代码

1. Keycloak 作为 OP 时，[OIDCLoginProtocol.backchannelLogout()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L485) 检查客户端的后通道注销地址。
2. 配置该地址后由 [ResourceAdminManager.logoutClientSessionWithBackchannelLogoutUrl()](../../services/src/main/java/org/keycloak/services/managers/ResourceAdminManager.java#L173) 组织发往客户端的请求。
3. 反方向的接收入口是 [LogoutEndpoint.backchannelLogout()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L608)，对应 `/logout/backchannel-logout`。

对照 §2 的 Logout Token 和注销请求，关注 `logout_token` 中的 `events`、`sid` 或 `sub` 如何表达注销范围。

## 实现边界与验证

不要把接收上游通知的端点当作每个下游应用的注销地址，也不要把无此配置时的旧式管理通知当作标准消息。

对照 [BackchannelLogoutTest.postBackchannelLogoutWithSessionId()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/BackchannelLogoutTest.java#L145) 和 [BackchannelLogoutTest.postBackchannelLogoutWithoutSessionId()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/BackchannelLogoutTest.java#L168)，比较带会话标识和不带标识的处理。
