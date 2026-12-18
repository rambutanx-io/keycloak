# OpenID Connect Session Management 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-connect-session-1_0.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L28)

浏览器通过 iframe 检查单点登录状态是否改变。

## 从功能到代码

1. [OIDCWellKnownProvider.getConfig()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCWellKnownProvider.java#L106) 公布 `check_session_iframe`。
2. [LoginStatusIframeEndpoint.getLoginStatusIframe()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LoginStatusIframeEndpoint.java#L58) 返回 [login-status-iframe.ftl](../../services/src/main/resources/org/keycloak/protocol/oidc/endpoints/login-status-iframe.ftl)，`init` 子路径由 [LoginStatusIframeEndpoint.preCheck()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LoginStatusIframeEndpoint.java#L77) 处理。
3. [AuthenticationManager.createLoginCookie()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L940) 生成供浏览器比较的会话标记。

沿 §3 对照模板的消息处理与服务端的客户端、来源检查，区分“状态变了”和“服务端已经注销”。

## 实现边界与验证

iframe 依赖浏览器对 Cookie 的处理，不能把 iframe 检测视为刷新令牌或注销请求，业务会话另见 [Session 专题](../11-session-models.md)。

读 [LoginStatusIframeEndpointTest.checkIframe()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/LoginStatusIframeEndpointTest.java#L73) 与 [LoginStatusIframeEndpointTest.checkIframeWildcardOrigin()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/LoginStatusIframeEndpointTest.java#L173)，区分服务端允许的来源与浏览器实际可见的状态。
