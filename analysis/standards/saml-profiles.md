# OASIS SAML 2.0 Profiles · 单点登录与注销场景

[规范索引](README.md) · [规范原文（PDF）](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) · 补充 · 本仓库涉及的 Profile 子集

[Core](saml-2.md) 定义请求、响应和断言，[Bindings](saml-bindings.md) 定义如何传递消息，Profiles 规定某个场景中由谁先发送什么、对方怎样处理。
例如，同一个 `POST /realms/{realm}/protocol/saml` 既可能是浏览器提交的表单，也可能是增强客户端发来的 SOAP 消息。

## 从场景到实现

| 原文与时序 | 关键约定 | Keycloak 入口 |
| --- | --- | --- |
| [§4.1 Web Browser SSO](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf#page=14) · [SP 发起](../application-flows/55-saml-sp.md) | SP 发出 `AuthnRequest`，IdP 把响应交给登记的 ACS | [SamlService.BindingProtocol.loginRequest()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L481) → [SamlProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L488) |
| [§4.1.5 Unsolicited Responses](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf#page=20) · [IdP 发起](../application-flows/56-saml-idp.md) | SP 没有先发送请求，必须明确支持这种接收模式 | [SamlService.idpInitiatedSSO()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1108) 解析的是 Keycloak 自己配置的入口名称 |
| [§4.2 ECP](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf#page=21) · [增强客户端](../application-flows/59-saml-ecp.md) | 增强客户端在 SP 和 IdP 之间传递消息，区分 PAOS 和 SOAP 两段 | [SamlService.soapBinding()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1268) → [SamlEcpProfileService.authenticate()](../../services/src/main/java/org/keycloak/protocol/saml/profile/ecp/SamlEcpProfileService.java#L69) |
| [§4.4 Single Logout](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf#page=32) · [单点注销](../application-flows/58-saml-slo.md) | 区分注销发起方、会话管理方和其他参与方，检查最终协议状态 | [SamlService.BindingProtocol.logoutRequest()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L637) → [SamlProtocol.finishBrowserLogout()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L756) |

## 实现边界与验证

[Artifact 登录](../application-flows/57-saml-artifact.md) 仍可服务于 Web Browser SSO，浏览器交付引用，实际响应由服务端解析取得。
[元数据](saml-metadata.md) 描述双方允许使用的端点和绑定，不能仅凭支持某个 Profile 推断所有绑定或可选条件均可用。

分别阅读 [IdP 主动登录测试](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/saml/IdpInitiatedLoginTest.java#L66)、[SOAP 请求测试](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/saml/SOAPBindingTest.java#L69) 与 [应用注销测试](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/adapter/servlet/SAMLLogoutAdapterTest.java#L112)。
测试只说明这些分支有相应的验证场景，不表示完整实现了所有 SAML Profiles。
