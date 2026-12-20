# 43｜应用发起 OIDC 单点注销

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户要退出当前应用并结束对应的 Keycloak SSO 会话**

- 入口：浏览器 `GET / POST /realms/{realm}/protocol/openid-connect/logout`。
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
    B->>W: POST /signout（应用示例），发起本地退出
    W->>W: 保存必要的退出关联信息并结束本地登录态
    W-->>B: 导航至 end_session_endpoint，带提示和允许的返回地址
    alt 普通浏览器导航
        B->>K: GET /realms/{realm}/protocol/openid-connect/logout<br/>LogoutEndpoint.logout()<br/>id_token_hint、post_logout_redirect_uri 和 state
    else 表单提交，不含 refresh_token
        B->>K: POST /realms/{realm}/protocol/openid-connect/logout<br/>LogoutEndpoint.logout()<br/>以表单字段传递注销参数
    end
    K->>K: LogoutEndpoint.logout()<br/>验证客户端、提示和登记的回跳地址
    alt 回跳地址不可信
        K-->>B: 显示本地错误，不跳转至未验证目标
    else 请求可处理
        opt 当前需要用户确认
            K-->>B: LogoutEndpoint.displayLogoutConfirmationScreen()<br/>200 logout-confirm.ftl
            U->>B: 确认退出
            B->>K: POST /realms/{realm}/protocol/openid-connect/logout/logout-confirm<br/>LogoutEndpoint.logoutConfirmAction()<br/>核对确认表单所属的注销事务
        end
        K->>S: AuthenticationManager.browserLogout()<br/>处理参与的客户端与协议通知
        K-->>B: OIDCLoginProtocol.finishBrowserLogout()<br/>清理 Cookie，按配置回跳或显示结果页
        opt 配置了应用回跳
            B->>W: GET /signed-out（应用示例），传递退出 state
            W->>W: 校验 state，显示退出结果
        end
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 5 | `GET /realms/{realm}/protocol/openid-connect/logout` | [LogoutEndpoint.logout()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L160) |
| 6 | `POST /realms/{realm}/protocol/openid-connect/logout` | [LogoutEndpoint.logout()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L357) |
| 11 | `POST /realms/{realm}/protocol/openid-connect/logout/logout-confirm` | [LogoutEndpoint.logoutConfirmAction()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L378) |

图中其他断点：

- 第 9 步：[LogoutEndpoint.displayLogoutConfirmationScreen()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L338)。

## 关键判断与应用处理

`id_token_hint` 用来提示本次登录，`post_logout_redirect_uri` 不是普通登录回调的任意替代。
要返回应用时按当前实现提供合适的客户端标识或提示，不能开放跳转。
其他应用通知分别看 [44 前通道注销通知](44-frontchannel-logout.md) 和 [45 后通道注销通知与上游退出联动](45-backchannel-logout.md)。

## 源码与验证

- [LogoutEndpoint.logout()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L160) → [LogoutEndpoint.logoutConfirmAction()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L378) → [AuthenticationManager.browserLogout()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L781) → [OIDCLoginProtocol.finishBrowserLogout()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L508)。
- [RPInitiatedLogoutTest.logoutRedirect()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/RPInitiatedLogoutTest.java#L140) 与 [RPInitiatedLogoutTest.logoutWithInvalidPostLogoutRedirectUri()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/RPInitiatedLogoutTest.java#L449)。

验收：检查有会话、已退出、需要确认和不匹配回跳地址的分支，同时确认应用本地会话已清理。
