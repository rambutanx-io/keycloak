# Identity Assertion JWT Authorization Grant（ID-JAG）

[规范索引](README.md) · [规范原文](https://datatracker.ietf.org/doc/draft-ietf-oauth-identity-assertion-authz-grant/01/) · 补充 · 实验性草案

在跨应用授权中使用专门的身份断言。

## 从功能到代码

1. 从 [JWTAuthorizationGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/JWTAuthorizationGrantType.java#L69) 找入口，区分通用 JWT 授权和特殊断言校验。
2. [IDJWTAuthorizationGrantValidator.createValidator()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/IDJWTAuthorizationGrantValidator.java#L41) 构造验证器，[IDJWTAuthorizationGrantValidator.validateClient()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/IDJWTAuthorizationGrantValidator.java#L49) 校验客户端关系。
3. [IDJWTAuthorizationGrantValidator.validateTokenActive()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/IDJWTAuthorizationGrantValidator.java#L62) 处理本次断言的有效状态。

把断言中的目标受众和当前调用者分开记录，不能把普通 OIDC ID Token 直接等同于 ID-JAG。

## 实现边界与验证

`IDENTITY_ASSERTION_JWT` 是实验特性，[仓库指南](../../docs/guides/securing-apps/identity-assertion-jwt-authorization-grant.adoc#L18) 基于 draft-01，和通用 [跨域链式授权](oauth-chaining.md) 的范围不同。

比较 [IDJWTAuthorizationGrantTest.testSuccessGrant()](../../tests/base/src/test/java/org/keycloak/tests/oauth/IDJWTAuthorizationGrantTest.java#L145) 和 [IDJWTAuthorizationGrantTest.testInvalidTokenAudience()](../../tests/base/src/test/java/org/keycloak/tests/oauth/IDJWTAuthorizationGrantTest.java#L114)。
