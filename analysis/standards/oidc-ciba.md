# OpenID Connect CIBA Core 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html) · [支持](../../docs/guides/securing-apps/specifications.adoc#L32)

在另一台设备上确认身份，让发起应用轮询登录结果。

## 从功能到代码

1. `POST /realms/{realm}/protocol/openid-connect/ext/ciba/auth` 经 [CibaRootEndpoint.authorize()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/CibaRootEndpoint.java#L55) 到 [BackchannelAuthenticationEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationEndpoint.java#L88)。
2. 应用得到 `auth_req_id`，认证渠道通过 [CibaRootEndpoint.authenticate()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/CibaRootEndpoint.java#L65) 对应的回调提交结果。
3. `/token` 按 CIBA 授权类型进入 [CibaGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/CibaGrantType.java#L119)。

与 [设备授权](rfc-8628.md) 对比，CIBA 用提示信息标识用户，不是把 `user_code` 显示给用户后等待输入。

## 实现边界与验证

`CIBA` 特性默认启用，但仍需配置机密客户端、用户提示解析器和独立的认证渠道。
[管理指南](../../docs/guides/server-admin/partials/sso-protocols/con-oidc-auth-flows.adoc#L135) 的说明与当前源码不同：[CibaConfig](../../server-spi/src/main/java/org/keycloak/models/CibaConfig.java#L33) 声明 `poll` 和 `ping`，默认 `poll`；[回调处理器](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationCallbackEndpoint.java#L103) 在 `ping` 模式通知客户端，再由客户端取令牌。
请以实际部署的发现元数据、客户端配置及所选解析器能力为准，详见 [CIBA 时序图](../application-flows/48-ciba.md)。

看 [CIBATest.testBackchannelAuthenticationFlow()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/CIBATest.java#L812)，按 `auth_req_id` 追踪发起请求与轮询结果的对应关系。
