# FAPI 1.0 Part 1 · Baseline

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-financial-api-part-1-1_0-final.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L72)

为金融接口配置基础客户端安全约束。

## 从功能到代码

1. 在 [keycloak-default-client-profiles.json](../../services/src/main/resources/keycloak-default-client-profiles.json#L4) 找 `fapi-1-baseline`，记录 `secure-session`、`pkce-enforcer` 和客户端认证配置。
2. [PKCEEnforcerExecutor.executeOnAuthorizationRequest()](../../services/src/main/java/org/keycloak/services/clientpolicy/executor/PKCEEnforcerExecutor.java#L126) 检查授权请求，[SecureClientAuthenticatorExecutor.validateDuringClientCRUD()](../../services/src/main/java/org/keycloak/services/clientpolicy/executor/SecureClientAuthenticatorExecutor.java#L119) 检查注册设置。

比较配置创建阶段和真实授权请求阶段，同一个 Profile 的要求由不同事件驱动。

## 实现边界与验证

全局配置已存在不等于每个客户端已绑定，先核对 [客户端策略](../../docs/guides/server-admin/partials/managing-clients/client-policies.adoc#L35)，应用侧责任仍由接入方履行。

[FAPI1Test.testFAPIBaselineOIDCClientRegistration()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/FAPI1Test.java#L145) 检查注册，[FAPI1Test.testFAPIBaselineConfidentialClientLogin()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/FAPI1Test.java#L226) 检查登录。
