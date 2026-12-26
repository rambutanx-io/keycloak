# 72｜授权失败、页面过期、重启和多标签页

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户返回旧页面、重复点击或中途超时，应用如何安全收尾？**

- 入口：原授权请求、服务端生成的 `/realms/{realm}/login-actions/restart` 或新的 `/realms/{realm}/protocol/openid-connect/auth`。
- 前提：应用为每个事务保存独立的 state、verifier、目标和超时，不用一份全局参数覆盖所有标签页。
- 结果：明确本次登录是继续、失败还是重新开始。

## 背景介绍

用户登录时可能在多个标签页之间来回切换，也可能在表单上停留很久才继续，回调到达的顺序并不受应用控制。
应用需要知道每个回调属于哪次请求、原目标是否还有效，以及何时应该放弃旧事务重新开始。

## 使用场景

- **两个标签页分别打开订单**：用户先开订单甲再开订单乙，却先完成乙的登录，应用要按各自的请求关联恢复目标，不能让最后一次点击覆盖先前页面。
- **从过期页面返回**：用户午休后继续提交旧表单，若 Keycloak 提供重新开始入口则按页面继续；应用已丢失请求关联时，应从[新的登录事务](03-web-code.md)重新开始。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 4、5 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§3.1.2.4](https://www.rfc-editor.org/rfc/rfc6749.html#section-3.1.2.4)；[RFC 9700 · OAuth 安全最佳实践](../standards/rfc-9700.md) [§2.1](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.1) | 回调 URI 不可信时不得把用户重定向至该地址，浏览器可能停留在本域错误页 |
| 3、8 | [RFC 7636 · PKCE](../standards/rfc-7636.md) [§4.1](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.1)、[§4.3](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.3) | 不同标签页应保留各自授权事务的 verifier 与 challenge |
| 6、7 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.2.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2.1) | 回调有效时才能按协议返回 `error` 和原 `state`，由应用定位失败事务 |
| 9、11、15、18 | [KC · 流程重启](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L234) | `tab_id`、`execution`、旧表单校验和重启地址是本域实现，不是 OAuth 的 `state` |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>B: 在两个标签页分别发起登录
    B->>W: GET /login（应用示例），分别建立授权事务
    W-->>B: 返回不同 state 和 PKCE 挑战的授权 URL<br/>〔RFC 7636〕
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>两个标签页分别携带自己的 state 和 challenge<br/>〔RFC 6749 · RFC 9700〕
    alt 回调 URI 未通过检查
        K-->>B: AuthorizationEndpointChecker.checkRedirectUri()<br/>仅在本域展示错误，不访问不可信回调<br/>〔RFC 6749 · RFC 9700〕
    else 回调可信但请求不受支持
        K-->>B: AuthorizationEndpoint.redirectErrorToClient()<br/>对允许回跳的错误返回 302<br/>〔RFC 6749〕
        B->>W: GET /callback（应用示例），交付 error 与 state<br/>〔RFC 6749〕
        W->>W: 终止匹配事务，不消费其他标签页的 verifier<br/>〔RFC 7636〕
    else 请求有效
        K->>S: AuthorizationEndpointBase.createAuthenticationSession()<br/>同一根会话下各自创建认证进度<br/>〔KC〕
        K-->>B: 发送各自的表单 action
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>使用旧页面生成的表单 action<br/>〔KC〕
        K->>S: SessionCodeChecks.verifyActiveAndValidAction()<br/>将 tab、当前执行项和有效期关联检查
        alt 仍有效
            K-->>B: 继续对应认证，不替换另一标签页的事务
        else 已过期或步骤不再适用
            K-->>B: 返回失效、重新开始或其他受控处理页面
            opt 服务端提供可用的重新开始链接
                B->>K: GET /realms/{realm}/login-actions/restart<br/>LoginActionsService.restartSession()<br/>使用服务端提供的重启链接<br/>〔KC〕
                K->>K: AuthenticationProcessor.resetFlow()<br/>核对现有会话后，按当前流程重置进度
                K-->>B: 302 指向恢复后的执行地址
                B->>K: GET /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticate()<br/>本例回到普通认证，注册与恢复分支路径不同<br/>〔KC〕
                K-->>B: 返回新的登录页面
            end
        end
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 4 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpointChecker.checkRedirectUri()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L148) |
| 11 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [SessionCodeChecks.verifyActiveAndValidAction()](../../services/src/main/java/org/keycloak/services/resources/SessionCodeChecks.java#L361) |
| 15 | `GET /realms/{realm}/login-actions/restart` | [LoginActionsService.restartSession()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L234) |
| 18 | `GET /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticate()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L328) |

图中其他断点：

- 第 6 步：[AuthorizationEndpoint.redirectErrorToClient()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L337)。
- 第 9 步：[AuthorizationEndpointBase.createAuthenticationSession()](../../services/src/main/java/org/keycloak/protocol/AuthorizationEndpointBase.java#L181)。
- 第 16 步：[AuthenticationProcessor.resetFlow()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L706)。

## 关键判断与应用处理

不可信的回调地址会在本地报错，应用可能根本收不到回调。
有可信回调时仍要核对错误响应的 state，不能盲目重试。
Keycloak 的 restart 与应用创建全新授权事务不同，重认证中重启还可能涉及注销原会话。

## 源码与验证

- [AuthorizationEndpointChecker.checkRedirectUri()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L148)、[SessionCodeChecks.verifyActiveAndValidAction()](../../services/src/main/java/org/keycloak/services/resources/SessionCodeChecks.java#L361) 和 [LoginActionsService.restartSession()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L234)。
- [AuthorizationCodeTest.testInvalidRedirectUri()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L186)、[AuthorizationCodeTest.authorizationRequestInvalidResponseType()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L235) 与 [AuthenticationSessionProviderTest.testExpiredAuthSessions()](../../tests/base/src/test/java/org/keycloak/tests/model/AuthenticationSessionProviderTest.java#L200)。

验收：让两个标签页各自发起操作，确认返回顺序不影响结果，再检查过期表单和无效回调没有意外建立会话。
