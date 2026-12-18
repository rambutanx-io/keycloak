# UMA 2.0 Grant for OAuth 2.0 Authorization

[规范索引](README.md) · [规范原文](https://docs.kantarainitiative.org/uma/wg/rec-oauth-uma-grant-2.0.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L93)

以权限票据申请带资源权限的 RPT。

## 从功能到代码

1. `POST /realms/{realm}/protocol/openid-connect/token` 根据 `grant_type=urn:ietf:params:oauth:grant-type:uma-ticket` 进入 [PermissionGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/PermissionGrantType.java#L51)。
2. [AuthorizationTokenService.authorize()](../../services/src/main/java/org/keycloak/authorization/authorization/AuthorizationTokenService.java#L207) 组织请求，[AuthorizationTokenService.evaluatePermissions()](../../services/src/main/java/org/keycloak/authorization/authorization/AuthorizationTokenService.java#L311) 计算权限。
3. [AuthorizationTokenService.createAuthorizationResponse()](../../services/src/main/java/org/keycloak/authorization/authorization/AuthorizationTokenService.java#L332) 构造授权结果。

把 `ticket` 所代表的请求、策略评估和返回的请求方令牌 RPT 分开，资源注册走 [UMA 联邦授权](uma-federated.md)。

## 实现边界与验证

[仓库授权指南](../../docs/guides/authorization-services/services.adoc#L115) 明确无票据直接传 `permission` 是 Keycloak 扩展，不属于原始票据授权的必需步骤。

从 [UserManagedAccessTest.testUserGrantsAccessToResource()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/authz/UserManagedAccessTest.java#L292) 看用户授予访问权，再看 [UmaGrantTypeTest.testOnlyAssociatedOrInheritedScopesCreatePermissionTickets()](../../tests/base/src/test/java/org/keycloak/tests/authz/services/uma/UmaGrantTypeTest.java#L88) 的票据范围。
