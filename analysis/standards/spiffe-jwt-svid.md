# SPIFFE JWT-SVID

[规范索引](README.md) · [规范原文](https://github.com/spiffe/spiffe/blob/main/standards/JWT-SVID.md) · 补充 · 预览

让工作负载使用 SPIFFE 身份断言认证客户端。

## 从功能到代码

1. [FederatedJWTClientAuthenticator.authenticateClient()](../../services/src/main/java/org/keycloak/authentication/authenticators/client/FederatedJWTClientAuthenticator.java#L79) 进入联邦客户端认证。
2. [SpiffeClientAssertionStrategy.lookup()](../../services/src/main/java/org/keycloak/broker/spiffe/SpiffeClientAssertionStrategy.java#L21) 从断言主体定位信任关系与客户端。
3. [SpiffeIdentityProvider.verifyClientAssertion()](../../services/src/main/java/org/keycloak/broker/spiffe/SpiffeIdentityProvider.java#L50) 执行校验，查看 [SpiffeBundleEndpointLoader.loadKeys()](../../services/src/main/java/org/keycloak/broker/spiffe/SpiffeBundleEndpointLoader.java#L24) 的公钥来源。

先确定 SPIFFE ID 中的信任域，再看主体如何关联到已注册的 Keycloak 客户端，注意 JWT-SVID 和常规客户端断言的区别。

## 实现边界与验证

`SPIFFE` 为预览特性，这里只映射 JWT-SVID 的消费路径，不表示实现 SPIRE 服务端、Workload API 或签发所有类型 SVID。

比较 [SpiffeClientAuthTest.testKeysCached()](../../tests/base/src/test/java/org/keycloak/tests/client/authentication/external/SpiffeClientAuthTest.java#L60) 和 [SpiffeClientAuthTest.testInvalidTrustDomain()](../../tests/base/src/test/java/org/keycloak/tests/client/authentication/external/SpiffeClientAuthTest.java#L74)，分别定位信任材料与信任域检查。
