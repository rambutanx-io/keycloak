# JARM · JWT Secured Authorization Response Mode

[规范索引](README.md) · [规范原文](https://openid.net/specs/oauth-v2-jarm.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L74)

把授权响应参数封装在一个 JWT 中返给应用。

## 从功能到代码

1. [OIDCResponseMode.parse()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCResponseMode.java#L39) 解析 `query.jwt`、`fragment.jwt`、`form_post.jwt` 等值。
2. [OIDCRedirectUriBuilder.fromUri()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCRedirectUriBuilder.java#L59) 选择 `JWTRedirectUriBuilder`。
3. [OIDCRedirectUriBuilder](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCRedirectUriBuilder.java#L239) 组装 `iss`、`aud`、`exp` 和授权响应字段，按选定模式输出 `response`。

JARM 保护的是从授权服务器到应用的响应，[JAR](rfc-9101.md) 保护的是应用发给授权服务器的请求。

## 实现边界与验证

不要把 `response` JWT 当作换码后返回的 `id_token`，具体签名与加密还受客户端设置影响。

对比 [AuthorizationTokenResponseModeTest.authorizationRequestQueryJWTResponseMode()](../../tests/base/src/test/java/org/keycloak/tests/oidc/AuthorizationTokenResponseModeTest.java#L67) 与 [AuthorizationTokenResponseModeTest.authorizationRequestFormPostJWTResponseMode()](../../tests/base/src/test/java/org/keycloak/tests/oidc/AuthorizationTokenResponseModeTest.java#L143) 的外层传输方式。
