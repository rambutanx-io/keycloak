# 08｜从授权码到令牌响应

[上一篇：用户会话与授权码](07-sessions-and-code.md) · [总览](README.md) · [下一篇：管理端字段追踪](09-admin-realm.md)

目标：回答三个问题：谁决定按授权码处理、谁生成令牌内容、谁把它变成 JSON 字符串字段？
从客户端收到应用回调之后读起，此时服务端已经是一次新的 HTTP 请求。

```text
POST /realms/{realm}/protocol/openid-connect/token
Content-Type: application/x-www-form-urlencoded

关键表单字段：grant_type=authorization_code、code，以及按本次授权要求提交的其他参数
```

## 第一步：从同一个协议入口切到另一条分支

前缀仍由 `RealmsResource.getProtocol()` 处理，这次 [OIDCLoginProtocolService.token()](../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L177) 返回 `TokenEndpoint`。
在 [processGrantRequest()](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) 中按顺序找这些调用：

1. 读取并整理表单，取出 `grant_type`，设置禁止缓存的响应头。
2. `checkGrantType()` 调用 `session.getProvider(OAuth2GrantType.class, grantType)`，确定本次授权类型的实现及事件类型。
3. 调用 `grant.preProcess()`；授权码流程随后执行客户端检查、重复参数检查及其他参数处理。
4. 构造 `OAuth2GrantType.Context`，以 `grant.process(context)` 交给具体实现。

在 [工厂注册文件](../services/src/main/resources/META-INF/services/org.keycloak.protocol.oidc.grants.OAuth2GrantTypeFactory) 搜索 [AuthorizationCodeGrantTypeFactory](../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantTypeFactory.java#L35)。
它的 `getId()` 返回 `OAuth2Constants.AUTHORIZATION_CODE`，`create()` 返回 `AuthorizationCodeGrantType`。
这里的分派依据是表单字段，不是另一段 URL。

## 第二步：对照授权码的写入和消费

把 [OAuth2CodeParser.persistCode()](../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2CodeParser.java#L49) 与同文件的 [parseCode()](../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2CodeParser.java#L68) 并排阅读。

| 登录完成时 | 换码时 |
| --- | --- |
| 关联用户与客户端会话，保存本次授权参数 | 找回对应的 `UserSessionModel` 和 `AuthenticatedClientSessionModel` |
| 通过 `SingleUseObjectProvider.put()` 保存一次性数据 | 通过 `remove()` 取回并消费数据，不是普通 `get()` |
| 限定有效期，保存关联信息 | 核对会话、用户、客户端和有效期，返回 `ParseResult` |

[AuthorizationCodeGrantType.process()](../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) 负责把解析结果和当前请求放在一起判断。
继续看用户和会话状态、回调地址、客户端、标准流程设置、PKCE 与客户端策略等条件。
这里的 PKCE 是将换码请求与发起授权的客户端关联起来的协议机制。

通过检查后，[按 scope 重建 ClientSessionContext](../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L222)，确认用户授权仍然有效，并将 `nonce` 放入上下文。
最后沿着 [createTokenResponse() 调用](../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L289) 跳到父类。

## 第三步：先生成对象，再编码

打开 [OAuth2GrantTypeBase.createTokenResponseBuilder()](../services/src/main/java/org/keycloak/protocol/oidc/grants/OAuth2GrantTypeBase.java#L119)，只跟普通在线登录路径。

| 产物 | 在哪里产生 | 本例中如何判断 |
| --- | --- | --- |
| 访问令牌 `access_token` | [TokenManager.createClientAccessToken()](../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L522) | `initToken()` 初始化对象，`transformAccessToken()` 应用协议映射 |
| 刷新令牌 `refresh_token` | `responseBuilder.generateRefreshToken()` | 由 `useRefreshToken()` 决定，不保证每次都有 |
| 身份令牌 `id_token` | [generateIDToken()](../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L1442) | `TokenUtil.isOIDCRequest(scopeParam)` 为真时生成，本例请求含 `openid` |

若要查某个用户属性为什么进入访问令牌，优先读 [transformAccessToken()](../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L937)。
它筛选并排序 `OIDCAccessTokenMapper`，逐个转换令牌；具体字段可对照 [UserPropertyMapper](../services/src/main/java/org/keycloak/protocol/oidc/mappers/UserPropertyMapper.java#L79) 如何取用户属性。
这一步处理的是对象内的声明（Claim），还不是最终的 HTTP 响应字段。

## 第四步：分清两个 TokenManager

| 位置 | 职责 |
| --- | --- |
| [protocol/oidc/TokenManager](../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L1500) | 管理 OIDC 令牌内容和响应构建，内部类 `AccessTokenResponseBuilder.build()` 调用 `session.tokens()` |
| [DefaultKeycloakSession.tokens()](../services/src/main/java/org/keycloak/services/DefaultKeycloakSession.java#L361) | 惰性创建 `DefaultTokenManager` |
| [jose/jws/DefaultTokenManager.encode()](../services/src/main/java/org/keycloak/jose/jws/DefaultTokenManager.java#L79) | 选择签名算法与签名 Provider，将令牌编码为字符串 |

`build()` 对访问令牌调用 `encode()`，对 ID Token 调用 `encodeAndEncrypt()`，后者是否加密取决于配置。
最终 [AccessTokenResponse](../core/src/main/java/org/keycloak/representations/AccessTokenResponse.java#L37) 通过 `@JsonProperty("access_token")` 等注解定义外层字段名。
[OAuth2GrantTypeBase.createTokenResponse()](../services/src/main/java/org/keycloak/protocol/oidc/grants/OAuth2GrantTypeBase.java#L165) 完成响应处理，记录成功事件并返回 JSON。

## 自检：把 nonce 这条线连起来

从 [05](05-authorization.md) 的 `performActionOnParameters()` 开始，依次找到 Client Note、`OAuth2Code`、`clientSessionCtx.setAttribute()`，最后在 [idToken.setNonce()](../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L1454) 停下。
[RefreshTokenTest.refreshTokenRequest()](../tests/base/src/test/java/org/keycloak/tests/oauth/RefreshTokenTest.java#L336) 同时检查访问令牌和 ID Token 的 `nonce`，可以验证两者在该测试配置下的差别。
