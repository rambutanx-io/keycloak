# OpenID Connect RP-Initiated Logout 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L29)

应用发起单点注销，并在完成后返回应用。

## 从功能到代码

1. 客户端读取 [OIDCWellKnownProvider.getConfig()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCWellKnownProvider.java#L106) 中的 `end_session_endpoint`。
2. [LogoutEndpoint.logout()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L160) 处理 `/protocol/openid-connect/logout`，解析 `id_token_hint`、`client_id`、`post_logout_redirect_uri` 和 `state`。
3. 沿 [LogoutEndpoint.doBrowserLogout()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L452) 到 [OIDCLoginProtocol.finishBrowserLogout()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L508) 查找注销后的响应。

对照 §2：`id_token_hint` 帮助识别登录上下文，`post_logout_redirect_uri` 决定允许返回的地址，`state` 用于关联这次操作。

## 实现边界与验证

应用发起注销与 OP 通知其他应用是两个方向，另读 [前通道](oidc-frontchannel.md) 和 [后通道](oidc-backchannel.md)。

比较 [RPInitiatedLogoutTest.logoutRedirect()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/RPInitiatedLogoutTest.java#L140) 与 [RPInitiatedLogoutTest.postLogoutRedirect()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/RPInitiatedLogoutTest.java#L198)，区分 GET 和表单 POST。
