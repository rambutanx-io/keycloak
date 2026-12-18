# UMA 2.0 Federated Authorization

[规范索引](README.md) · [规范原文](https://docs.kantarainitiative.org/uma/wg/rec-oauth-uma-federated-authz-2.0.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L94)

资源服务器注册受保护资源并为访问请求申请权限票据。

## 从功能到代码

1. [UmaWellKnownProvider.getConfig()](../../services/src/main/java/org/keycloak/authorization/config/UmaWellKnownProvider.java#L35) 发布 UMA 发现信息，[AuthorizationService.getProtectionService()](../../services/src/main/java/org/keycloak/authorization/AuthorizationService.java#L37) 提供保护 API。
2. `/authz/protection/resource_set` 经 [ProtectionService.resource()](../../services/src/main/java/org/keycloak/authorization/protection/ProtectionService.java#L58) 进入 [ResourceSetService.createPost()](../../services/src/main/java/org/keycloak/authorization/admin/ResourceSetService.java#L116)。
3. `/authz/protection/permission` 经 [ProtectionService.permission()](../../services/src/main/java/org/keycloak/authorization/protection/ProtectionService.java#L75) 到 [PermissionService.create()](../../services/src/main/java/org/keycloak/authorization/protection/permission/PermissionService.java#L49)。

区分资源服务器用于调用保护 API 的 PAT、资源访问请求对应的 ticket，以及请求方最终申请的 RPT。

## 实现边界与验证

这里的联邦授权指资源服务器和授权服务器的职责协作，与 LDAP 用户联邦或外部身份代理无关。

查看 [ProtectionApiTest.testRejectsClientSuppliedIdWithoutChangingExistingResource()](../../tests/base/src/test/java/org/keycloak/tests/authz/services/uma/ProtectionApiTest.java#L93) 的资源创建断言，再与 [授权服务端点表](../../docs/guides/authorization-services/services.adoc#L46) 对照。
