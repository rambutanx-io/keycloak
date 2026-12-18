# OAuth 2.1 授权框架（草案）

[规范索引](README.md) · [规范原文](https://www.ietf.org/archive/id/draft-ietf-oauth-v2-1-13.html) · [支持 · 草案](../../docs/guides/securing-apps/specifications.adoc#L47)

按公开客户端和机密客户端收紧 OAuth 2.0 行为。

## 从功能到代码

1. 在 [keycloak-default-client-profiles.json](../../services/src/main/resources/keycloak-default-client-profiles.json#L297) 与 [keycloak-default-client-profiles.json](../../services/src/main/resources/keycloak-default-client-profiles.json#L350) 比较两个 `oauth-2-1-for-*` 预置配置。
2. [DefaultClientPolicyManager.triggerOnEvent()](../../services/src/main/java/org/keycloak/services/clientpolicy/DefaultClientPolicyManager.java#L49) 在匹配策略时调用执行器。
3. 跟进 [PKCEEnforcerExecutor.executeOnAuthorizationRequest()](../../services/src/main/java/org/keycloak/services/clientpolicy/executor/PKCEEnforcerExecutor.java#L126) 和 [RejectImplicitGrantExecutor.executeOnEvent()](../../services/src/main/java/org/keycloak/services/clientpolicy/executor/RejectImplicitGrantExecutor.java#L79) 查看约束如何生效。

这不是 `/oauth2.1` 新端点，协议入口仍是 `/auth` 与 `/token`，差别在策略匹配后的检查。

## 实现边界与验证

仓库清单引用 draft-13，不能外推到所有草案修订版，管理员仍需在 Realm 将策略与配置关联。

对照 [OAuth2_1PublicClientTest.testOAuth2_1ProofKeyForCodeExchange()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/OAuth2_1PublicClientTest.java#L150) 与 [OAuth2_1ConfidentialClientTest.testOAuth2_1ClientAuthentication()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/OAuth2_1ConfidentialClientTest.java#L138)，分别看 PKCE 与客户端身份验证。
