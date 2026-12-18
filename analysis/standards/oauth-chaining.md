# OAuth Identity and Authorization Chaining Across Domains（草案）

[规范索引](README.md) · [规范原文](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-chaining/) · [支持 · 草案](../../docs/guides/securing-apps/specifications.adoc#L64)

让两个信任域在保留用户身份的前提下衔接授权。

## 从功能到代码

1. 域 A 从 [TokenExchangeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/TokenExchangeGrantType.java#L55) 进入 [StandardTokenExchangeProvider.tokenExchange()](../../services/src/main/java/org/keycloak/protocol/oidc/tokenexchange/StandardTokenExchangeProvider.java#L121)，将已有令牌换成面向下一域的断言。
2. 域 B 在 [JWTAuthorizationGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/JWTAuthorizationGrantType.java#L69) 接收 JWT 授权，结合信任关系处理用户身份。
3. 查看 [DefaultJWTAuthorizationGrantValidator.validateSubject()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/DefaultJWTAuthorizationGrantValidator.java#L69) 如何处理主体。

先画出两个发行者，再分别标注原访问令牌、中间 JWT 与目标域访问令牌的受众，两次 `/token` 不在同一域。

## 实现边界与验证

这是 [RFC 8693](rfc-8693.md) 和 [RFC 7523](rfc-7523.md) 的组合模式，并非单个交换端点直接接受所有外部令牌。

从 [AuthChainingAcrossDomainsTest.authorizationChainingAcrossDomains()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AuthChainingAcrossDomainsTest.java#L158) 看两次调用顺序，配合 [跨域指南](../../docs/guides/securing-apps/oauth-identity-authorization-chaining-across-domains.adoc)。
