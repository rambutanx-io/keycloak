# OAuth 2.0 Multiple Response Type Encoding Practices

[规范索引](README.md) · [规范原文](https://openid.net/specs/oauth-v2-multiple-response-types-1_0.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L33)

解释 `code id_token` 等组合响应及默认返回位置。

## 从功能到代码

1. [AuthorizationEndpointChecker.checkResponseType()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L183) 读取并检查请求中的 `response_type`。
2. [OIDCResponseType.parse()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCResponseType.java#L46) 拆解组合并验证允许的类型，[OIDCResponseMode.parse()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCResponseMode.java#L39) 确定编码方式。
3. [OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229) 分别决定哪些授权结果加入响应。

`response_type` 决定返回什么，`response_mode` 决定通过哪里返回，二者不要与换码时的 `grant_type` 混淆。

## 实现边界与验证

解析器认识某种组合不表示当前客户端启用了该流程，也不代表推荐新应用使用隐式流。

从 [ResponseTypeTest.testMultipleResponseTypes()](../../services/src/test/java/org/keycloak/test/ResponseTypeTest.java#L52) 看组合规则，再读 [OIDCHybridResponseTypeCodeIDTokenTest.testAuthzResponseAndRetrieveIDTokens()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oidc/flows/OIDCHybridResponseTypeCodeIDTokenTest.java#L56) 查看混合流程。
