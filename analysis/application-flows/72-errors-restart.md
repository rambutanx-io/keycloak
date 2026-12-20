# 72｜授权失败、页面过期、重启和多标签页

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户返回旧页面、重复点击或中途超时，应用如何安全收尾？**

- 入口：原授权请求、服务端生成的 `/realms/{realm}/login-actions/restart` 或新的 `/realms/{realm}/protocol/openid-connect/auth`。
- 前提：应用为每个事务保存独立的 state、verifier、目标和超时，不用一份全局参数覆盖所有标签页。
- 结果：明确本次登录是继续、失败还是重新开始。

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
    W-->>B: 返回不同 state 和 PKCE 挑战的授权 URL
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>两个标签页分别携带自己的 state 和 challenge
    alt 回调 URI 未通过检查
        K-->>B: AuthorizationEndpointChecker.checkRedirectUri()<br/>仅在本域展示错误，不访问不可信回调
    else 回调可信但请求不受支持
        K-->>B: AuthorizationEndpoint.redirectErrorToClient()<br/>对允许回跳的错误返回 302
        B->>W: GET /callback（应用示例），交付 error 与 state
        W->>W: 终止匹配事务，不消费其他标签页的 verifier
    else 请求有效
        K->>S: AuthorizationEndpointBase.createAuthenticationSession()<br/>同一根会话下各自创建认证进度
        K-->>B: 发送各自的表单 action
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>使用旧页面生成的表单 action
        K->>S: SessionCodeChecks.verifyActiveAndValidAction()<br/>将 tab、当前执行项和有效期关联检查
        alt 仍有效
            K-->>B: 继续对应认证，不替换另一标签页的事务
        else 已过期或步骤不再适用
            K-->>B: 返回失效、重新开始或其他受控处理页面
            opt 服务端提供可用的重新开始链接
                B->>K: GET /realms/{realm}/login-actions/restart<br/>LoginActionsService.restartSession()<br/>使用服务端提供的重启链接
                K->>K: AuthenticationProcessor.resetFlow()<br/>核对现有会话后，按当前流程重置进度
                K-->>B: 302 指向恢复后的执行地址
                B->>K: GET /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticate()<br/>本例回到普通认证，注册与恢复分支路径不同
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
