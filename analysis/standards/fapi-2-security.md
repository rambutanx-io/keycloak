# FAPI 2.0 Security Profile

[规范索引](README.md) · [规范原文](https://openid.net/specs/fapi-security-profile-2_0-final.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L76)

组合 PAR、PKCE、客户端认证和发送者约束。

## 从功能到代码

1. 比较 [keycloak-default-client-profiles.json](../../services/src/main/resources/keycloak-default-client-profiles.json#L141) 的 `fapi-2-security-profile` 与 [keycloak-default-client-profiles.json](../../services/src/main/resources/keycloak-default-client-profiles.json#L391) 的 `fapi-2-dpop-security-profile`。
2. [SecureParContentsExecutor.checkParAuthorizationRequest()](../../services/src/main/java/org/keycloak/services/clientpolicy/executor/SecureParContentsExecutor.java#L79) 处理 PAR 内容，[SecureClientAuthenticationAssertionExecutor.validateClientAssertion()](../../services/src/main/java/org/keycloak/services/clientpolicy/executor/SecureClientAuthenticationAssertionExecutor.java#L73) 处理客户端断言。
3. 对比两份配置的 `holder-of-key-enforcer` 与 `dpop-bind-enforcer`。

从相同的授权码登录出发，区分基于证书的绑定与基于 DPoP 的绑定，不能把两种配置要求简单相加。

## 实现边界与验证

项目清单中的 Passed 是外部测试状态，不是本提交或当前部署已获得认证，实际应用需有匹配策略。

对照 [FAPI2Test.testFAPI2SecurityProfileLoginWithMTLS()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/FAPI2Test.java#L137) 与 [FAPI2DPoPTest.testFAPI2DPoPSecurityProfileLoginWithPrivateKeyJWT()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/FAPI2DPoPTest.java#L119)。
