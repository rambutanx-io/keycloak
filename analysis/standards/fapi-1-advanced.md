# FAPI 1.0 Part 2 · Advanced

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-financial-api-part-2-1_0.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L73)

为高要求客户端约束请求对象、响应类型和令牌持有者。

## 从功能到代码

1. [keycloak-default-client-profiles.json](../../services/src/main/resources/keycloak-default-client-profiles.json#L47) 的 `fapi-1-advanced` 组合了 `secure-request-object`、`secure-response-type`、`holder-of-key-enforcer` 等。
2. [SecureRequestObjectExecutor.executeOnAuthorizationRequest()](../../services/src/main/java/org/keycloak/services/clientpolicy/executor/SecureRequestObjectExecutor.java#L150) 检查请求对象，[SecureResponseTypeExecutor.executeOnEvent()](../../services/src/main/java/org/keycloak/services/clientpolicy/executor/SecureResponseTypeExecutor.java#L94) 处理响应类型。
3. [SecureSigningAlgorithmExecutor.executeOnEvent()](../../services/src/main/java/org/keycloak/services/clientpolicy/executor/SecureSigningAlgorithmExecutor.java#L102) 处理签名算法策略。

对照 Baseline 的配置列表，Advanced 不是在执行器中用一个布尔值切换安全级别。

## 实现边界与验证

[FAPI 指南](../../docs/guides/securing-apps/partials/oidc/fapi-support.adoc#L22) 建议使用 PAR 时同时考虑 Baseline 的 PKCE 约束，不要假设两个配置自动继承。

比较 [FAPI1Test.testFAPIAdvancedSignatureAlgorithms()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/FAPI1Test.java#L362) 和 [FAPI1Test.testFAPIAdvancedLoginWithPrivateKeyJWT()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/FAPI1Test.java#L403)。
