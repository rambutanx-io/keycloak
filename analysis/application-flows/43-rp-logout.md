# 43｜应用发起 OIDC 单点注销

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户要退出当前应用并结束对应的 Keycloak SSO 会话**

- 入口：浏览器 `GET / POST /realms/{realm}/protocol/openid-connect/logout`。
- 前提：注册允许的退出回调，准备本次注销关联值，区分结束本地会话与结束身份提供方会话。
- 结果：处理 SSO 注销，按配置返回应用或显示结果页。

## 背景介绍

业务网站与 Keycloak 分别维护登录状态，只清除网站自己的 Cookie，用户再次访问时可能马上通过统一登录回到原账号。
当用户想结束当前浏览器的统一登录时，应用还需要发起身份提供方的注销流程，并分别处理本地清理和退出后的返回页面。

## 使用场景

- **共享电脑交班**：员工从工单系统主动退出，希望下一位使用者不能直接沿用自己的身份，系统清理本地会话并引导浏览器结束相应的 SSO 会话。
- **企业门户统一退出**：员工在门户选择退出，门户发起注销，其他应用按各自配置接收[浏览器通知](44-frontchannel-logout.md)或[服务器通知](45-backchannel-logout.md)，各自清理本地状态。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 5、6、7 | [OIDC RP-Initiated Logout 1.0](../standards/oidc-rp-logout.md) [§2](https://openid.net/specs/openid-connect-rpinitiated-1_0.html#rfc.section.2) | 由 RP 请求 OP 注销，可经 GET 或表单 POST 提交 `id_token_hint` 等参数 |
| 11 | [KC · 注销确认](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L378) | 注销确认表单及内部校验是 Keycloak 页面逻辑，不是 RP 的第二个注销接口 |
| 13、14、15 | [OIDC RP-Initiated Logout 1.0](../standards/oidc-rp-logout.md) [§3](https://openid.net/specs/openid-connect-rpinitiated-1_0.html#rfc.section.3) | 注销后按获准的 `post_logout_redirect_uri` 返回，应用核对 `state` |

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
        B->>K: GET /realms/{realm}/protocol/openid-connect/logout<br/>LogoutEndpoint.logout()<br/>id_token_hint、post_logout_redirect_uri 和 state<br/>〔RP Logout〕
    else 表单提交，不含 refresh_token
        B->>K: POST /realms/{realm}/protocol/openid-connect/logout<br/>LogoutEndpoint.logout()<br/>以表单字段传递注销参数<br/>〔RP Logout〕
    end
    K->>K: LogoutEndpoint.logout()<br/>验证客户端、提示和登记的回跳地址<br/>〔RP Logout〕
    alt 回跳地址不可信
        K-->>B: 显示本地错误，不跳转至未验证目标
    else 请求可处理
        opt 当前需要用户确认
            K-->>B: LogoutEndpoint.displayLogoutConfirmationScreen()<br/>200 logout-confirm.ftl
            U->>B: 确认退出
            B->>K: POST /realms/{realm}/protocol/openid-connect/logout/logout-confirm<br/>LogoutEndpoint.logoutConfirmAction()<br/>核对确认表单所属的注销事务<br/>〔KC〕
        end
        K->>S: AuthenticationManager.browserLogout()<br/>处理参与的客户端与协议通知
        K-->>B: OIDCLoginProtocol.finishBrowserLogout()<br/>清理 Cookie，按配置回跳或显示结果页<br/>〔RP Logout〕
        opt 配置了应用回跳
            B->>W: GET /signed-out（应用示例），传递退出 state<br/>〔RP Logout〕
            W->>W: 校验 state，显示退出结果<br/>〔RP Logout〕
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
