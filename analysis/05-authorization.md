# 05｜授权请求：从 /auth 到认证会话

[上一篇：只读请求](04-discovery-and-realm.md) · [总览](README.md) · [下一篇：登录表单](06-browser-flow.md)

目标：读完浏览器的第一条请求，知道授权参数如何留到下一次 POST。
以下为阅读用的参数示意，`{realm}` 是 Realm 名称（例如 `test`），`{client}` 是应用注册时使用的客户端标识。

```text
GET /realms/{realm}/protocol/openid-connect/auth
    client_id      = {client}
    response_type  = code
    scope          = openid profile
    redirect_uri   = 应用已注册的回调地址
    state          = 应用生成的请求关联值
```

## 第一步：按路径层层找子资源

| URL 片段 | 代码 | 结果 |
| --- | --- | --- |
| `/realms/{realm}/protocol/{protocol}` | [RealmsResource.getProtocol()](../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L108) | 设置当前 Realm，按 `LoginProtocol.class` 与 `openid-connect` 找工厂 |
| 协议工厂分派 | [OIDCLoginProtocolFactory.createProtocolEndpoint()](../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolFactory.java#L718) | 返回 `OIDCLoginProtocolService` |
| `/auth` | [OIDCLoginProtocolService.auth()](../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L151) | 返回 `AuthorizationEndpoint` |
| `GET` | [AuthorizationEndpoint.buildGet()](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) | 读取查询参数，交给 `process()` |

只有 `@Path` 而没有 `@GET`、`@POST` 的方法可能是子资源定位器。
在 `getProtocol()` 看到 `Object` 返回值时，沿着实际 `return` 追到具体类型，让 JAX-RS 继续匹配剩余路径。
`AuthorizationEndpoint.buildPost()` 也会进入 `process()`，但它接收的是授权请求参数，不处理登录表单里的用户名和密码。

## 第二步：把 `process()` 分成四段

先从 [AuthorizationEndpoint.process()](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) 通读成功路径，之后再回来看每个 `catch`。

1. **确认客户端**：提取 `clientId`，检查连接与 Realm，执行前置客户端策略，再在 [checkClient()](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L297) 调用 `realm.getClientByClientId()` 并设置上下文中的 Client。
2. **解释协议参数**：[AuthorizationEndpointRequestParserProcessor](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/request/AuthorizationEndpointRequestParserProcessor.java) 将输入解析为请求对象，[AuthorizationEndpointChecker](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L148) 依次处理回调地址、响应类型、范围和 PKCE 等参数。
3. **建立认证进度**：`createAuthenticationSession()` 取得子会话，执行授权请求策略，`updateAuthenticationSession()` 把后续需要的数据写进去。
4. **交给浏览器流程**：普通登录走 `Action.CODE`，在 [buildAuthorizationCodeAuthorizationResponse()](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L431) 调用 `handleBrowserAuthenticationRequest()`。

方法名里虽然有 `AuthorizationCode`，这里还没有颁发授权码。
本次调用可能只返回让用户登录的页面。

## 第三步：画出认证会话的层次

[AuthorizationEndpointBase.createAuthenticationSession()](../services/src/main/java/org/keycloak/protocol/AuthorizationEndpointBase.java#L181) 处理已有根会话、恢复以及新建等情况。
先看 `createNewAuthenticationSession()` 这个最短分支，再回看复用分支。

```text
RootAuthenticationSessionModel                  根认证会话
  ├─ AuthenticationSessionModel（tab A，客户端一）
  └─ AuthenticationSessionModel（tab B，客户端二）
```

[根会话接口](../server-spi/src/main/java/org/keycloak/sessions/RootAuthenticationSessionModel.java) 负责管理多个子会话。
[子会话接口](../server-spi/src/main/java/org/keycloak/sessions/AuthenticationSessionModel.java) 用 `tabId` 区分不同认证进度，同一客户端也可以有多个进度。
当前选中的子会话写入 `session.getContext()` 并交给 `LoginFormsProvider`。

## 第四步：选一个字段追到底

并排打开 [updateAuthenticationSession()](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L356) 与 [performActionOnParameters()](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L475)。
后者通过回调逐项传递参数，因此搜索 `setClientNote(STATE_PARAM` 可能找不到真正的写入位置。

| 输入 | 在认证会话中如何保存 | 后续用途 |
| --- | --- | --- |
| `state` | `STATE_PARAM` 对应的 Client Note | 回调时返回应用，用于关联原请求 |
| `redirect_uri` | `setRedirectUri()` 保存解析后的地址，Client Note 另存请求参数 | 前者构造回调，后者用于换码时核对 |
| `scope` | `SCOPE_PARAM` 对应的 Client Note | 后续用于计算客户端范围及生成令牌 |
| `nonce`（若提供） | `NONCE_PARAM` 对应的 Client Note | 经授权码数据传到 ID Token 构造阶段 |

## 第五步：找到实际执行的 Flow

[AuthorizationEndpointBase.handleBrowserAuthenticationRequest()](../services/src/main/java/org/keycloak/protocol/AuthorizationEndpointBase.java#L109) 有静默认证、先重定向等分支。
本例没有 `prompt=none`，也不使用推送授权请求（PAR），沿 `processor.authenticate()` 往下读。

[AuthenticationFlowResolver.resolveBrowserFlow()](../server-spi-private/src/main/java/org/keycloak/models/utils/AuthenticationFlowResolver.java#L36) 先查指定的 Flow 别名，再看客户端绑定覆盖，最后用 Realm 的 Browser Flow。
显式指定但不存在的别名会报错，不会自动使用默认流程。

## 自检

**为什么回调地址不合法和响应类型不合法，用户看到的结果可能不同？**
对比 `process()` 中 `checkRedirectUri()` 与 `checkResponseType()` 的异常处理。
前者在本地显示错误页，后者已经有通过检查的回调地址，可以构造协议错误回调。
可对照 [AuthorizationCodeTest](../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java) 的 `testInvalidRedirectUri()` 和 `authorizationRequestInvalidResponseType()`。
