# FAPI · Client Initiated Backchannel Authentication Profile

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-financial-api-ciba-ID1.html) · [支持 · 草案](../../docs/guides/securing-apps/specifications.adoc#L75)

在 CIBA 流程上附加金融级请求签名和会话要求。

## 从功能到代码

1. 读 [keycloak-default-client-profiles.json](../../services/src/main/resources/keycloak-default-client-profiles.json#L119) 的 `fapi-ciba`，这里组合了三个 CIBA 专用执行器。
2. [SecureCibaSignedAuthenticationRequestExecutor.executeOnBackchannelAuthenticationRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/clientpolicy/executor/SecureCibaSignedAuthenticationRequestExecutor.java#L111) 处理签名请求要求。
3. [SecureCibaSessionEnforceExecutor.executeOnBackchannelAuthenticationRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/clientpolicy/executor/SecureCibaSessionEnforceExecutor.java#L64) 处理后台认证会话约束。

从 [CIBA Core](oidc-ciba.md) 取得协议流程，再看哪些检查来自 Client Policy 而不是端点本身。

## 实现边界与验证

[仓库指南](../../docs/guides/securing-apps/partials/oidc/fapi-support.adoc#L26) 建议叠加 `fapi-1-advanced`，专用配置只包含 CIBA 差异项。

对照 [FAPICIBATest.testFAPICIBASignatureAlgorithms()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/FAPICIBATest.java#L169) 与 [FAPICIBATest.testFAPICIBALoginWithMTLS()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/FAPICIBATest.java#L316)。
