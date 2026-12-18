# SAML 2.0 Bindings

[规范索引](README.md) · [规范原文](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) · 补充 · 绑定子集

在 HTTP Redirect、POST、Artifact 等方式间传送 SAML 消息。

## 从功能到代码

1. §3.4：[SamlService.redirectBinding()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1023) 从 URL 查询参数接收消息，§3.5：[SamlService.postBinding()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1038) 从表单接收。
2. §3.6：[SamlService.handleArtifact()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L402) 处理的是引用，和直接提交 XML 消息不同。
3. 返回方向在 [SamlProtocol.buildAuthenticatedResponse()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L624) 选择响应绑定。

同一 `AuthnRequest` 的传输方式不改变断言本身的语义，跟踪 `RelayState` 可区分应用关联数据与 SAML 载荷。

## 实现边界与验证

并非任意消息和客户端都可用每一种绑定，应结合双方元数据中的 Binding 和 Location 判断。

读 [SamlRedirectBindingTest.testQueryParametersInSamlProcessingUriRedirectWithSignature()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/saml/SamlRedirectBindingTest.java#L63)，再对照 [ArtifactBindingTest.testArtifactBindingWithResponseAndAssertionSignature()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/saml/ArtifactBindingTest.java#L118)。
