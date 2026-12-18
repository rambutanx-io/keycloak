# Initiating User Registration via OpenID Connect 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-connect-prompt-create-1_0.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L35)

应用从授权端点直接引导新用户进入注册页。

## 从功能到代码

1. [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) 处理授权参数并写入认证会话。
2. 在 [AuthorizationEndpoint](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L247) 附近找 `PROMPT_VALUE_CREATE` 和 Realm 注册开关。
3. [AuthorizationEndpoint.buildRegister()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L450) 将请求转交注册流程。

观察 `prompt=create` 改变的是用户交互的起点，客户端仍在发起一次 OIDC 授权。

## 实现边界与验证

它不是注册客户端的 DCR，也不是管理 API 创建用户，Realm 必须允许注册。

比较 [OIDCAdvancedRequestParamsTest.promptCreate()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L295) 和 [OIDCAdvancedRequestParamsTest.promptCreateShouldFailWhenRegistrationsAreDisabled()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L301) 的页面断言。
