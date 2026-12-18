# Australia Consumer Data Right · Security Profile

[规范索引](README.md) · [规范原文](https://consumerdatastandardsaustralia.github.io/standards/#security-profile) · 补充 · 配置组合

为澳大利亚 CDR 接入组合金融级客户端策略。

## 从功能到代码

1. 先按 [仓库指南](../../docs/guides/securing-apps/partials/oidc/fapi-support.adoc#L43) 找到 [keycloak-default-client-profiles.json](../../services/src/main/resources/keycloak-default-client-profiles.json#L47) 中的 `fapi-1-advanced`。
2. 使用 PAR 时还要看 [PKCEEnforcerExecutor.executeOnAuthorizationRequest()](../../services/src/main/java/org/keycloak/services/clientpolicy/executor/PKCEEnforcerExecutor.java#L126) 对挑战方法的要求。
3. [ParEndpoint.request()](../../services/src/main/java/org/keycloak/protocol/oidc/par/endpoints/ParEndpoint.java#L91) 是接收推送参数的位置，[AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) 处理后续兑换。

不要到协议目录中寻找独立的 CDR 登录端点，重点是已有授权流程上的配置组合。

## 实现边界与验证

这里映射仓库给出的安全配置建议，不表示具备 CDR 业务数据 API 或当前部署符合最新监管要求。

[FAPI1Test.testFAPIAdvancedLoginWithPrivateKeyJWT()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/FAPI1Test.java#L403) 和 [PkceEnforcedClientTest.codeFromAuthorizationEndpointIsExchangedWithCodeVerifier()](../../tests/base/src/test/java/org/keycloak/tests/oidc/PkceEnforcedClientTest.java#L78) 只提供组件级证据，不是区域认证测试。
