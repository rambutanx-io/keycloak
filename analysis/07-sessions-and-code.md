# 07｜从认证成功到授权码：哪些状态留了下来

[上一篇：登录表单](06-browser-flow.md) · [总览](README.md) · [下一篇：令牌响应](08-token.md)

目标：找到浏览器拿到 `code` 的位置，并解释为什么下一次请求不必再次提交登录表单。
从上篇 `AuthenticationProcessor.authenticationAction()` 的末尾继续，当前流程已成功且不再返回新的页面。

## 第一步：先过最后一道业务判断

[AuthenticationProcessor.authenticationComplete()](../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1281) 先调用 `setClientScopesInSession()`，再询问 `nextRequiredAction()`。
这里可能还要提示用户完成必需操作或授权确认，用户名密码已通过并不意味着马上返回授权码。

本例没有后续交互，进入 [AuthenticationManager.finishedRequiredActions()](../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1162)。
先看该方法的[末段](../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1214)，这里连续完成三件事：

1. `AuthenticationProcessor.attachSession()` 建立登录后的会话关系。
2. `redirectAfterSuccessfulFlow()` 把响应构造交回具体协议。
3. 记录 `LOGIN` 成功并返回响应。

## 第二步：画出登录前后的对象关系

```text
登录进行中                                  登录完成后
RootAuthenticationSessionModel              UserSessionModel
  ├─ 子会话 A（本次） ─── attachSession ──→   ├─ AuthenticatedClientSessionModel（当前客户端）
  └─ 子会话 B（其他认证进度）                  └─ 其他客户端会话（如果存在）
```

图中的箭头表示读取认证状态，创建或复用另一组业务对象，并非把一个 Java 对象强制转换为另一个。

- [AuthenticationProcessor.attachSession()](../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1159) 根据认证结果查找或创建 `UserSessionModel`，普通在线路径再进入 `TokenManager.attachAuthenticationSession()`。
- [TokenManager.attachAuthenticationSession()](../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L539) 用 `client.getId()` 查找该用户的客户端会话，不存在时创建，已有但失效时可重新启动。
- 返回的 [ClientSessionContext](../server-spi/src/main/java/org/keycloak/models/ClientSessionContext.java) 提供本次处理要用的客户端会话、范围和协议映射等信息。

### 三种 Note 去了哪里？

在 [AuthenticationSessionModel](../server-spi/src/main/java/org/keycloak/sessions/AuthenticationSessionModel.java) 搜索 `Note`，再对照 [TokenManager 的两段复制循环](../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L573)。

| 来源 | 用途 | 挂接时的去向 |
| --- | --- | --- |
| `getClientNotes()` | `scope`、`state` 等协议相关参数 | 逐项写入客户端会话 |
| `getUserSessionNotes()` | 计划随用户登录状态保留的信息 | 逐项写入用户会话 |
| Auth Notes | 当前流程路径、执行进度等临时信息 | 不在以上两段复制循环之中 |

随后 [AuthenticationSessionManager.updateAuthenticationSessionAfterSuccessfulAuthentication()](../services/src/main/java/org/keycloak/services/managers/AuthenticationSessionManager.java#L235) 移除当前标签页的认证进度。
根会话没有其他子会话时也会清理；还有其他标签页时另有超时处理。
这个动作和注销刚建立的用户会话不是一回事。

## 第三步：从通用认证切回 OIDC

在 [AuthenticationManager.redirectAfterSuccessfulFlow()](../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1029) 查看两个重载。
第一个按 `authSession.getProtocol()` 取 `LoginProtocol`，第二个完成登录后的处理并调用 `protocol.authenticated(...)`。
这次 `openid-connect` 对应的是 [OIDCLoginProtocol.authenticated()](../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。

在该方法中只跟 `response_type=code` 分支：

1. 从认证会话读出响应类型、响应模式和回调地址，创建 `OIDCRedirectUriBuilder`。
2. 若请求带有 `state`，把这个值加入回调；它来自应用，和服务端生成的 `code` 是两个字段。
3. 在 [构造 OAuth2Code 的位置](../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L278) 找到客户端、用户会话、有效期、范围、原始回调参数和 `nonce` 等数据。
4. 调用 `OAuth2CodeParser.persistCode()`，把返回值作为 `code` 加入回调，构造响应。

后面的 `isImplicitOrHybridFlow()` 处理其他响应类型，本例不在那里生成访问令牌。

## 第四步：区分三种看起来像 code 的值

| 名称 | 何时出现 | 下一个使用者 |
| --- | --- | --- |
| `session_code` | 登录页面的表单提交地址 | `LoginActionsService`，用于当前认证操作 |
| `code` | 认证完成后的应用回调 | 应用提交到 `/token`，由授权码处理器消费 |
| `access_token` | 换码成功后的 JSON 响应 | 客户端用它访问受保护资源 |

[OAuth2CodeParser.persistCode()](../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2CodeParser.java#L49) 把 [OAuth2Code](../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2Code.java) 序列化后交给 [SingleUseObjectProvider](../server-spi/src/main/java/org/keycloak/models/SingleUseObjectProvider.java)，存储时限取自 Realm 的 `getAccessCodeLifespan()`。
浏览器得到的是供客户端原样提交的授权码，不是整份服务端会话或访问令牌。

## 自检

**测试执行完 `oauth.doLogin(...)` 后已经拿到 `code`，这能证明签发了访问令牌吗？**
不能，读 [authorizationCodeExchange()](../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L587) 会看到这里仅检查重定向、授权码及登录事件。
第二组断言在 `oauth.accessTokenRequest(code).send()` 之后。
