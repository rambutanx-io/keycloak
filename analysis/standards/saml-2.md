# OASIS SAML 2.0 · SSO 与 SLO

[规范索引](README.md) · [规范原文](https://www.oasis-open.org/standard/saml/) · [支持 · 部分场景](../../docs/guides/securing-apps/specifications.adoc#L85)

企业应用用 XML 断言登录，或把登录转交上游 SAML IdP。

## 从功能到代码

1. Keycloak 作为 IdP 时，`/realms/{realm}/protocol/saml` 由 [SamlProtocolFactory.createProtocolEndpoint()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocolFactory.java#L69) 返回 [SamlService](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java)，沿 `loginRequest` 进入浏览器流程。
2. 认证后 [SamlProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L488) 用 [SAML2LoginResponseBuilder.buildModel()](../../saml-core/src/main/java/org/keycloak/saml/SAML2LoginResponseBuilder.java#L191) 生成断言与协议响应。
3. 作为上游 IdP 的 SP 时从 [SAMLIdentityProvider.performLogin()](../../services/src/main/java/org/keycloak/broker/saml/SAMLIdentityProvider.java#L133) 到 [SAMLIdentityProvider.callback()](../../services/src/main/java/org/keycloak/broker/saml/SAMLIdentityProvider.java#L128)，注销关联另看 [SamlSessionUtils.getSessionIndex()](../../services/src/main/java/org/keycloak/protocol/saml/SamlSessionUtils.java#L42)。

用 `Issuer`、`NameID`、`SessionIndex` 跟踪服务提供者、用户和会话，区分 XML 内容、[消息绑定](saml-bindings.md) 和 [元数据](saml-metadata.md)。

## 实现边界与验证

项目清单明确没有承诺所有绑定和上下文，服务端与应用侧 SAML 适配器也是不同实现角色。

[KcSamlFirstBrokerLoginTest.testUpdateProfileIfNotMissingInformation()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/broker/KcSamlFirstBrokerLoginTest.java#L17) 展示代理登录后的本地流程，[SAMLLoginResponseHandlingTest.testAttributes()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/adapter/servlet/SAMLLoginResponseHandlingTest.java#L139) 展示接收端如何处理断言属性。
