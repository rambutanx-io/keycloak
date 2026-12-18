# OpenID for Verifiable Presentations 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) · 补充 · 实验性

让用户在钱包中出示凭证，Keycloak 验证后继续代理登录。

## 从功能到代码

1. [OID4VPIdentityProvider.performLogin()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProvider.java#L101) 发起请求，[OID4VPIdentityProviderEndpoint.requestObject()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L139) 提供钱包需要的请求对象。
2. [OID4VPIdentityProviderEndpoint.directPost()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L161) 接收响应，[OID4VPIdentityProviderEndpoint.verifyPresentations()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L428) 校验出示结果。
3. 跨设备场景继续看 [OID4VPIdentityProviderEndpoint.status()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L254) 与 `completeAuth`。

这里 Keycloak 扮演验证方，方向与 [凭证签发](oid4vci.md) 相反，关注 DCQL 查询与返回的呈现是否匹配。

## 实现边界与验证

`OID4VC_VP` 为实验特性，能处理某些呈现流程不等于实现完整钱包或所有凭证格式。

读 [OID4VPCrossDeviceTest.happyFlowCompletesViaStatusPolling()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/presentation/OID4VPCrossDeviceTest.java#L91) 和 [OID4VPDirectPostJwtTest.happyFlowDecryptsPresentationAndContinuesLogin()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/presentation/OID4VPDirectPostJwtTest.java#L84)。
