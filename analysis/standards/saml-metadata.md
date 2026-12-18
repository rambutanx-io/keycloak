# SAML 2.0 Metadata

[规范索引](README.md) · [规范原文](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) · 补充 · 元数据交换

发布或导入实体标识、服务端点、绑定与证书。

## 从功能到代码

1. `GET /realms/{realm}/protocol/saml/descriptor` 由 [SamlService.getDescriptor()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1052) 处理。
2. [SamlService.getIDPMetadataDescriptor()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1057) 生成 IdP 描述，SP 描述可读 [SPMetadataDescriptor.buildSPDescriptor()](../../saml-core/src/main/java/org/keycloak/saml/SPMetadataDescriptor.java#L53)。
3. 接入外部 IdP 时由 [SAMLIdentityProviderFactory.parseConfig()](../../services/src/main/java/org/keycloak/broker/saml/SAMLIdentityProviderFactory.java#L73) 导入配置。

先找 `entityID`，再把单点登录服务地址、Binding 和 KeyDescriptor 对回本地配置。

## 实现边界与验证

元数据是系统间的配置交换，不是包含当前用户身份的 SAML Response，导入元数据也不替代登录时的消息校验。

从 [KcSamlMetadataSignedBrokerTest.setUpIdentityProvider()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/broker/KcSamlMetadataSignedBrokerTest.java#L78) 读到 [KcSamlMetadataSignedBrokerTest.testRedirectLogin()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/broker/KcSamlMetadataSignedBrokerTest.java#L127)，区分导入与真正登录。
