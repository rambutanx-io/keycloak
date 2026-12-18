# OpenID Connect Discovery 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-connect-discovery-1_0.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L26)

应用如何从 Realm 地址发现登录、换码和公钥端点。

## 从功能到代码

1. `GET /realms/{realm}/.well-known/openid-configuration` 进入 [RealmsResource.getWellKnown()](../../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L231)。
2. [WellKnownProviderUtil.resolveFromAlias()](../../services/src/main/java/org/keycloak/services/util/WellKnownProviderUtil.java#L31) 选择工厂，[OIDCWellKnownProvider.getConfig()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCWellKnownProvider.java#L106) 按当前域生成元数据。
3. [OIDCConfigurationRepresentation](../../core/src/main/java/org/keycloak/protocol/oidc/representations/OIDCConfigurationRepresentation.java) 的 JSON 注解决定 `issuer`、`authorization_endpoint`、`token_endpoint` 等字段名。

对照 §3、§4，比对前端 URI 构造的登录地址和后端 URI 构造的换码地址，二者不一定共用主机名。

## 实现边界与验证

这里只定位 OP 元数据的发布，没有据此推断实现了完整 WebFinger 发现流程，OAuth 的路径另见 [RFC 8414](rfc-8414.md)。

对照 [AbstractWellKnownProviderTest.testDiscovery()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oidc/AbstractWellKnownProviderTest.java#L130) 与 [OIDCWellKnownProviderTest.openIdConfigurationShouldNotBeExposedViaServerMetadataRoot()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oidc/OIDCWellKnownProviderTest.java#L50)，留意 `.well-known` 所在位置。
