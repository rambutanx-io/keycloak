# 72｜授权失败、页面过期、重启和多标签页

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户返回旧页面、重复点击或中途超时，应用如何安全收尾？**

- 入口：原授权请求、服务端生成的 `L/restart` 或新的 `O/auth`。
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
    B->>W: 为每个请求创建单独应用事务
    W-->>B: 返回不同 state 和 PKCE 挑战的授权 URL
    B->>K: 各自访问授权端点
    alt 回调 URI 未通过检查
        K-->>B: 仅在 Keycloak 提示错误，不向该 URI 跳转
    else 回调可信但请求不受支持
        K-->>B: 返回受控的错误回调
        B->>W: 交付 error 与对应 state
        W->>W: 终止匹配事务，不消费其他标签页的 verifier
    else 请求有效
        K->>S: 根会话下建立独立的 tab 进度
        K-->>B: 发送各自的表单 action
        B->>K: 用户稍后提交某个旧表单
        K->>S: 检查会话、动作有效期和执行项
        alt 仍有效
            K-->>B: 继续对应认证，不替换另一标签页的事务
        else 已过期或步骤不再适用
            K-->>B: 返回失效、重新开始或其他受控处理页面
            opt 服务端提供可用的重新开始链接
                B->>K: 使用生成的 L/restart 链接
                K->>K: 核对会话并按当前流程重置或重建进度
                K-->>B: 返回新的执行页面
            end
        end
    end
```

## 关键判断与应用处理

不可信的回调地址会在本地报错，应用可能根本收不到回调。
有可信回调时仍要核对错误响应的 state，不能盲目重试。
Keycloak 的 restart 与应用创建全新授权事务不同，重认证中重启还可能涉及注销原会话。

## 源码与验证

- [AuthorizationEndpointChecker.checkRedirectUri()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L148)、[SessionCodeChecks.verifyActiveAndValidAction()](../../services/src/main/java/org/keycloak/services/resources/SessionCodeChecks.java#L361) 和 [LoginActionsService.restartSession()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L234)。
- [AuthorizationCodeTest.testInvalidRedirectUri()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L186)、[AuthorizationCodeTest.authorizationRequestInvalidResponseType()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L235) 与 [AuthenticationSessionProviderTest.testExpiredAuthSessions()](../../tests/base/src/test/java/org/keycloak/tests/model/AuthenticationSessionProviderTest.java#L200)。

验收：让两个标签页各自发起操作，确认返回顺序不影响结果，再检查过期表单和无效回调没有意外建立会话。
