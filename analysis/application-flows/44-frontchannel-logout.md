# 44｜前通道注销通知

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**同一浏览器登录多个站点，Keycloak 如何借浏览器通知下游？**

- 入口：由 [43 应用发起 OIDC 单点注销](43-rp-logout.md) 等退出流程触发，访问各客户端 Front-Channel Logout URL。
- 前提：目标应用支持并配置前通道注销及会话关联要求。
- 结果：参与的应用尝试清理对应本地会话。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant R as 下游应用
    participant E as 应用会话
    B->>K: GET /realms/{realm}/protocol/openid-connect/logout<br/>LogoutEndpoint.logout()<br/>发起 SSO 注销
    opt 要求确认
        K-->>B: logout-confirm.ftl
        B->>K: POST /realms/{realm}/protocol/openid-connect/logout/logout-confirm<br/>LogoutEndpoint.logoutConfirmAction()<br/>提交注销确认
    end
    K->>S: AuthenticationManager.browserLogout()<br/>枚举关联客户端
    K->>K: OIDCLoginProtocol.frontchannelLogout()<br/>筛选启用前通道的客户端并收集目标
    K-->>B: FrontChannelLogoutHandler.renderLogoutPage()<br/>返回前通道注销页
    loop 每个已选应用
        B->>R: GET {应用登记的前通道注销地址}<br/>由浏览器加载，按配置携带 iss、sid
        R->>E: 核对关联并尝试清除本地登录态
        alt 本地状态可定位
            E-->>R: 返回清理完成
            R-->>B: 返回页面或完成响应
        else 受限或已无状态
            R-->>B: 按协议处理，避免依赖可见 Cookie 推断全部结果
        end
    end
    B->>B: 按页面逻辑结束退出或进入约定回跳
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1 | `GET /realms/{realm}/protocol/openid-connect/logout` | [LogoutEndpoint.logout()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L160) → [LogoutEndpoint.doBrowserLogout()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L452) |
| 3 | `POST /realms/{realm}/protocol/openid-connect/logout/logout-confirm` | [LogoutEndpoint.logoutConfirmAction()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L378) |

图中其他断点：

- 第 4 步：[AuthenticationManager.browserLogout()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L781)。

## 关键判断与应用处理

通知 URL 在应用侧，不是 `/realms/{realm}/protocol/openid-connect/logout` 本身，也不同于最后的退出回跳地址。
浏览器隐私策略、嵌入限制或页面提前关闭会影响送达。
需服务端通知时选择 [45 后通道注销通知与上游退出联动](45-backchannel-logout.md)。

## 源码与验证

- [OIDCLoginProtocol.frontchannelLogout()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L495) → [FrontChannelLogoutHandler.createFrontChannelLogoutUrl()](../../services/src/main/java/org/keycloak/protocol/oidc/FrontChannelLogoutHandler.java#L75) → [FrontChannelLogoutHandler.renderLogoutPage()](../../services/src/main/java/org/keycloak/protocol/oidc/FrontChannelLogoutHandler.java#L59)。
- 参考 [RPInitiatedFrontChannelLogoutTest.testFrontChannelLogoutWithPostLogoutRedirectUri()](../../tests/base/src/test/java/org/keycloak/tests/forms/RPInitiatedFrontChannelLogoutTest.java#L102)。

验收：测试多应用、无目标 Cookie 和前通道加载受限时的表现，不能仅凭浏览器已回到首页认定全部应用退出。
