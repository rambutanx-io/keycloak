# 43｜应用发起 OIDC 单点注销

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户要退出当前应用并结束对应的 Keycloak SSO 会话**

- 入口：浏览器 `GET / POST O/logout`。
- 前提：注册允许的退出回调，准备本次注销关联值，区分结束本地会话与结束身份提供方会话。
- 结果：处理 SSO 注销，按配置返回应用或显示结果页。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>B: 点击退出所有参与本次 SSO 的应用
    B->>W: 提交受保护的本地退出操作
    W->>W: 保存必要的退出关联信息并结束本地登录态
    W-->>B: 导航至 end_session_endpoint，带提示和允许的返回地址
    B->>K: GET O/logout 或表单 POST，携带当前浏览器 Cookie
    K->>K: 验证提示、客户端以及注销后回跳地址
    alt 回跳地址不可信
        K-->>B: 显示本地错误，不跳转至未验证目标
    else 请求可处理
        opt 当前需要用户确认
            K-->>B: 返回 logout-confirm.ftl
            U->>B: 确认退出
            B->>K: POST O/logout/logout-confirm
        end
        K->>S: 标记注销并处理相关会话与协议通知
        K-->>B: 过期 Cookie，重定向登记地址或显示结果页
        opt 配置了应用回跳
            B->>W: 传递退出 state
            W->>W: 校验 state，显示退出结果
        end
    end
```

## 关键判断与应用处理

`id_token_hint` 用来提示本次登录，`post_logout_redirect_uri` 不是普通登录回调的任意替代。
要返回应用时按当前实现提供合适的客户端标识或提示，不能开放跳转。
其他应用通知分别看 [44 前通道注销通知](44-frontchannel-logout.md) 和 [45 后通道注销通知与上游退出联动](45-backchannel-logout.md)。

## 源码与验证

- [LogoutEndpoint.logout()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L160) → [LogoutEndpoint.logoutConfirmAction()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L378) → [AuthenticationManager.browserLogout()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L781) → [OIDCLoginProtocol.finishBrowserLogout()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L508)。
- [RPInitiatedLogoutTest.logoutRedirect()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/RPInitiatedLogoutTest.java#L140) 与 [RPInitiatedLogoutTest.logoutWithInvalidPostLogoutRedirectUri()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/RPInitiatedLogoutTest.java#L449)。

验收：检查有会话、已退出、需要确认和不匹配回跳地址的分支，同时确认应用本地会话已清理。
