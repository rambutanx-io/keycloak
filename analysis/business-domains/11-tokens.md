# 11｜令牌签发、刷新与撤销

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/securing-apps/partials/oidc/available-endpoints.adoc)

**浏览器成功登录后，应用应该把哪一份结果发给 API，何时需要重新登录？**

令牌把发行方在某一时间确认的身份或访问资格传递给接收方。
先问“发给谁、作什么用途”，再读签名、声明和过期时间。

| 产物 | 典型接收者 | 使用边界 |
| --- | --- | --- |
| Authorization Code | 注册的客户端 | 回调得到的一次性授权结果，用于换码，不是 API 凭据 |
| ID Token | OIDC 客户端 | 描述用户身份和本次认证，不能代替目标 API 的 Access Token |
| Access Token | 资源服务器 | 访问受保护接口，服务端还须校验受众、时效和权限 |
| Refresh Token | 获准的客户端 | 向令牌端点申请新令牌，受客户端、会话和刷新策略约束 |
| Offline Token | 经授权需离线工作的客户端 | 遵循独立的离线会话与撤销策略，不是永不失效的服务账号密码 |

## 从客户端动作追到分派方法

1. 登录请求的 `response_type=code` 决定授权响应，[OAuth2CodeParser.persistCode()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2CodeParser.java#L49) 保存一次性数据，[OAuth2CodeParser.parseCode()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2CodeParser.java#L68) 负责消费。
2. `POST /realms/{realm}/protocol/openid-connect/token` 按 `grant_type` 分派，授权码进入 [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77)，刷新进入 [RefreshTokenGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/RefreshTokenGrantType.java#L56)。
3. [TokenManager.createClientAccessToken()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L522) 初始化并转换声明，[DefaultTokenManager.encode()](../../services/src/main/java/org/keycloak/jose/jws/DefaultTokenManager.java#L79) 承接编码和签名；接收令牌的资源服务器校验签名、`iss`、`aud` 和时效，再执行业务授权。
4. 内省是查询活跃状态，撤销是改变后续可用性，分别看 [TokenIntrospectionEndpoint.introspect()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenIntrospectionEndpoint.java#L85) 与 [TokenRevocationEndpoint.revoke()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenRevocationEndpoint.java#L90)。

## 过期后是刷新，还是重新登录？

- 访问令牌到期，但客户端仍持有有效刷新令牌时，先走刷新流程，不应再次向用户索要密码。
- 刷新资格已经失效时，交互式应用重新发起授权请求；如果浏览器仍有可复用的 SSO 会话，用户可能无需重新输入凭据。
- 机器身份走客户端认证重新取得令牌，不能把用户侧刷新逻辑照搬到 `client_credentials`。
- 如果 API 拒绝的是权限而非令牌有效性，重复刷新不一定改变结果，应回到 [授权决策](02-authorization.md) 检查角色范围及资源归属。

## 验收与边界

让同一用户获取分别面向两个 API 的访问令牌，验证订单服务不接受只面向报表服务的令牌。
若启用刷新令牌轮换，客户端应协调并发刷新并妥善替换旧令牌，不应把所有令牌打印到调试日志。
[AuthorizationCodeTest.authorizationCodeExchange()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L587) 和 [RefreshTokenTest.refreshTokenRequest()](../../tests/base/src/test/java/org/keycloak/tests/oauth/RefreshTokenTest.java#L336) 分别展示最初签发与后续刷新，更多细节见 [令牌响应专题](../08-token.md)。

关联领域：[09 会话、设备与注销](09-sessions.md) · [12 客户端、协议与作用域管理](12-clients.md) · [18 密钥、证书与信任管理](18-keys-certificates.md)。
