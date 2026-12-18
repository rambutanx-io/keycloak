# OpenID Connect Core 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-connect-core-1_0.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L25)

登录应用、签发 ID Token、通过 UserInfo 取得用户声明。

## 从功能到代码

1. [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) 解析 `scope=openid` 的授权请求，浏览器认证完成后由 [OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229) 返回协议结果。
2. 在授权码流程中，[OAuth2GrantTypeBase.createTokenResponseBuilder()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/OAuth2GrantTypeBase.java#L119) 根据 scope 判断是否生成 ID Token。
3. [TokenManager.AccessTokenResponseBuilder.generateIDToken()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L1438) 处理身份声明，[UserInfoEndpoint.issueUserInfo()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/UserInfoEndpoint.java#L174) 则用访问令牌查用户信息。

对照 Core §3.1、§5.3：`id_token` 是给客户端的身份结果，调用 `/userinfo` 时出示的是 `access_token`。

## 实现边界与验证

当 Keycloak 作为依赖方（RP）接入上游身份提供方时，令牌的流向相反，入口改看 [OIDCIdentityProvider.validateToken()](../../services/src/main/java/org/keycloak/broker/oidc/OIDCIdentityProvider.java#L771)，不能把本地签发和验证上游身份混为一谈。

读 [RefreshTokenTest.refreshTokenRequest()](../../tests/base/src/test/java/org/keycloak/tests/oauth/RefreshTokenTest.java#L336)，比较 `nonce` 在身份令牌和访问令牌中的断言，再看 [README.md](../../tests/conformance/README.md) 的 OP 测试计划。
