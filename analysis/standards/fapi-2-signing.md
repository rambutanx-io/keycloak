# FAPI 2.0 Message Signing

[规范索引](README.md) · [规范原文](https://openid.net/specs/fapi-message-signing-2_0-final.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L77)

在 FAPI 2.0 安全配置基础上加强消息签名。

## 从功能到代码

1. 分别定位 [keycloak-default-client-profiles.json](../../services/src/main/resources/keycloak-default-client-profiles.json#L215) 的 `fapi-2-message-signing` 和 [keycloak-default-client-profiles.json](../../services/src/main/resources/keycloak-default-client-profiles.json#L467) 的 DPoP 变体。
2. 比对 [Security Profile](fapi-2-security.md) 中的执行器列表，重点找 `secure-request-object`。
3. [SecureRequestObjectExecutor.executeOnEvent()](../../services/src/main/java/org/keycloak/services/clientpolicy/executor/SecureRequestObjectExecutor.java#L139) 分派检查，[SecureSigningAlgorithmExecutor.verifyAndEnforceSecureSigningAlgorithm()](../../services/src/main/java/org/keycloak/services/clientpolicy/executor/SecureSigningAlgorithmExecutor.java#L133) 处理算法限制。

把请求对象签名、客户端断言签名、授权响应签名逐项区分，普通访问令牌已签名不代表完成消息签名配置。

## 实现边界与验证

此页只映射授权服务器一侧的预置策略，不代表 Keycloak 为业务 API 的任意 HTTP 消息签名。

查看 [FAPI2Test.testFAPI2MessageSigningSignatureAlgorithms()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/FAPI2Test.java#L230) 和 [FAPI2DPoPTest.testFAPI2DPoPMessageSigningLoginWithPrivateKeyJWT()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/FAPI2DPoPTest.java#L402)。
