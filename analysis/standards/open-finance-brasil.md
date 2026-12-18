# Open Finance Brasil · FAPI Security Profile 1.0 Draft 3

[规范索引](README.md) · [规范原文](https://openfinancebrasil.atlassian.net/wiki/spaces/OF/pages/245760001/EN+Open+Finance+Brasil+Financial-grade+API+Security+Profile+1.0+Implementers+Draft+3) · 补充 · 配置组合

为巴西开放金融场景核对请求对象与签名算法策略。

## 从功能到代码

1. 从 [仓库配置指南](../../docs/guides/securing-apps/partials/oidc/fapi-support.adoc#L30) 对照 [keycloak-default-client-profiles.json](../../services/src/main/resources/keycloak-default-client-profiles.json#L47) 的 Advanced 基础配置。
2. 未用 PAR 时检查 [SecureRequestObjectExecutor.isEncryptionRequired()](../../services/src/main/java/org/keycloak/services/clientpolicy/executor/SecureRequestObjectExecutor.java#L120) 所对应的加密约束。
3. 在 [SecureSigningAlgorithmExecutor.executeOnEvent()](../../services/src/main/java/org/keycloak/services/clientpolicy/executor/SecureSigningAlgorithmExecutor.java#L102) 查看签名算法策略，密钥和内容加密算法的分工见 [JWA](rfc-7518.md)。

这里的关键是把行业要求落实到多个配置字段，不能把选用 Advanced 配置等同于已满足所有地区要求。

## 实现边界与验证

这里记录的是仓库引用的历史版本及配置指导，不提供最新监管合规结论，也不实现银行业务接口。

[FAPI1Test.testFAPIAdvancedSignatureAlgorithms()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/FAPI1Test.java#L362) 和 [SecureRequestObjectExecutorTest.validEs256RequestObjectIsAccepted()](../../tests/base/src/test/java/org/keycloak/tests/client/policies/SecureRequestObjectExecutorTest.java#L79) 可用来定位通用组件，不能作为巴西配置的认证证据。
