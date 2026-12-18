# OAuth 2.0 Form Post Response Mode

[规范索引](README.md) · [规范原文](https://openid.net/specs/oauth-v2-form-post-response-mode-1_0.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L34)

不用查询串传递授权结果，而由浏览器向应用回调地址提交表单。

## 从功能到代码

1. [OIDCResponseMode.parse()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCResponseMode.java#L39) 识别 `response_mode=form_post`。
2. [OIDCRedirectUriBuilder.fromUri()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCRedirectUriBuilder.java#L59) 选择表单构造器。
3. [OIDCRedirectUriBuilder](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCRedirectUriBuilder.java#L176) 把参数放进 HTML 表单，目标是应用的回调地址。

对照 §2：授权端点先返回页面，由浏览器 POST 给客户端，既不是登录密码表单，也不是客户端向 `/token` 换码。

## 实现边界与验证

`form_post.jwt` 还包含 JWT 封装，需另看 [JARM](jarm.md)。

看 [AuthorizationCodeTest.authorizationRequestFormPostResponseMode()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L294)，再对照 [README.md](../../tests/conformance/README.md) 中的 `OidcFormPostTestSuite`。
