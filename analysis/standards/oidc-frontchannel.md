# OpenID Connect Front-Channel Logout 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-connect-frontchannel-1_0.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L31)

通过用户浏览器通知多个已登录应用退出。

## 从功能到代码

1. [OIDCLoginProtocol.frontchannelLogout()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L495) 检查客户端是否启用前通道，并把客户端加入处理器。
2. [FrontChannelLogoutHandler.createFrontChannelLogoutUrl()](../../services/src/main/java/org/keycloak/protocol/oidc/FrontChannelLogoutHandler.java#L75) 按客户端生成通知地址。
3. [FrontChannelLogoutHandler.renderLogoutPage()](../../services/src/main/java/org/keycloak/protocol/oidc/FrontChannelLogoutHandler.java#L59) 组织供浏览器加载的页面。

按 §2、§3 区分应用接收注销通知的 URL 与注销结束后浏览器最终返回的 URL。

## 实现边界与验证

前通道需要浏览器参与，不能由页面已返回推断所有应用本地会话都已清理。

看 [RPInitiatedFrontChannelLogoutTest.testFrontChannelLogoutWithPostLogoutRedirectUri()](../../tests/base/src/test/java/org/keycloak/tests/forms/RPInitiatedFrontChannelLogoutTest.java#L102)，再用 [RPInitiatedFrontChannelLogoutTest.testFrontChannelLogoutWithoutSessionRequired()](../../tests/base/src/test/java/org/keycloak/tests/forms/RPInitiatedFrontChannelLogoutTest.java#L119) 对照会话参数配置。
