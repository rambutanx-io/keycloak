# OpenID Connect Dynamic Client Registration 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-connect-registration-1_0.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L27)

注册 OIDC 应用，描述其响应类型、授权方式和 ID Token 参数。

## 从功能到代码

1. [OIDCClientRegistrationProvider.createOIDC()](../../services/src/main/java/org/keycloak/services/clientregistration/oidc/OIDCClientRegistrationProvider.java#L88) 接收 `POST /realms/{realm}/clients-registrations/openid-connect`。
2. [DescriptionConverter.toInternal()](../../services/src/main/java/org/keycloak/services/clientregistration/oidc/DescriptionConverter.java#L79) 把 `response_types`、`grant_types` 等外部字段转换为客户端设置。
3. [DescriptionConverter.toExternalResponse()](../../services/src/main/java/org/keycloak/services/clientregistration/oidc/DescriptionConverter.java#L353) 把内部模型转回注册响应。

按 §2、§3 跟踪 `response_types`，它描述浏览器端能返回什么，`grant_types` 则描述客户端能使用什么授权方式。

## 实现边界与验证

这里只看 OIDC 的元数据语义，通用注册和管理分别见 [RFC 7591](rfc-7591.md)、[RFC 7592](rfc-7592.md)。

看 [OIDCClientRegistrationResponseTypesAndGrantsTest.testResponseTypeCodeWithoutGrantTypes()](../../tests/base/src/test/java/org/keycloak/tests/client/OIDCClientRegistrationResponseTypesAndGrantsTest.java#L101)，核对只传 `code` 时另一组字段怎样推导。
