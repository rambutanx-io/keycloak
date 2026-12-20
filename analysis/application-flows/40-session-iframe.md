# 40｜浏览器会话状态检查

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用已打开多个标签页，如何感知其他页面的 SSO 状态变化？**

- 入口：`/realms/{realm}/protocol/openid-connect/login-status-iframe.html` 和 `/init`。
- 前提：浏览器允许相关 Cookie 和 iframe 交互，客户端来源已登记。
- 结果：得到状态提示，不产生新令牌。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant P as SPA
    participant Q as 浏览器 iframe
    participant K as Keycloak
    participant B as 浏览器
    P->>K: GET /realms/{realm}/.well-known/openid-configuration<br/>RealmsResource.getWellKnown()<br/>读取 check_session_iframe
    K-->>P: 提供受信 iframe 地址
    P->>Q: 加载 Keycloak 会话状态页
    Q->>K: GET /realms/{realm}/protocol/openid-connect/login-status-iframe.html<br/>LoginStatusIframeEndpoint.getLoginStatusIframe()<br/>加载跨域会话状态页
    K-->>Q: 返回受控页面脚本
    P->>Q: postMessage：向预期来源发送 client_id 和会话状态
    opt 首次检查
        Q->>K: GET /realms/{realm}/protocol/openid-connect/login-status-iframe.html/init<br/>LoginStatusIframeEndpoint.preCheck()<br/>client_id 和 origin
        K-->>Q: 返回来源检查结果
    end
    Q->>B: 尝试读取当前站点可用的会话标记
    B-->>Q: 返回可见状态或受限结果
    Q-->>P: postMessage：unchanged、changed 或 error
    alt 状态改变
        P->>P: 重新核对登录，必要时结束本地状态
    else 当前环境不能可靠检测
        P->>P: 降级为正常刷新或用户主动登录
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1 | `GET /realms/{realm}/.well-known/openid-configuration` | [RealmsResource.getWellKnown()](../../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L231) → [OIDCWellKnownProvider.getConfig()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCWellKnownProvider.java#L106) |
| 4 | `GET /realms/{realm}/protocol/openid-connect/login-status-iframe.html` | [LoginStatusIframeEndpoint.getLoginStatusIframe()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LoginStatusIframeEndpoint.java#L58) |
| 7 | `GET /realms/{realm}/protocol/openid-connect/login-status-iframe.html/init` | [LoginStatusIframeEndpoint.preCheck()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LoginStatusIframeEndpoint.java#L77) |

## 关键判断与应用处理

这是会话状态检测，不是 [07 静默登录与未登录探测](07-silent-login.md) 的静默授权或 [38 在线刷新与会话失效](38-refresh.md) 的刷新。
第三方 Cookie 限制可能让检测不可用，应用应回到正常授权或刷新机制。
`changed` 是重新核对的信号，不能据此定位具体账号。

## 源码与验证

- [LoginStatusIframeEndpoint.getLoginStatusIframe()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LoginStatusIframeEndpoint.java#L58) 和 [LoginStatusIframeEndpoint.preCheck()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LoginStatusIframeEndpoint.java#L77) 提供页面和初始化检查，见 [模板消息逻辑](../../services/src/main/resources/org/keycloak/protocol/oidc/endpoints/login-status-iframe.ftl)。
- 对照 [LoginStatusIframeEndpointTest.checkIframe()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/LoginStatusIframeEndpointTest.java#L73)。

验收：比较顶层窗口正常登录、跨页注销、浏览器限制第三方 Cookie 三种条件，检查不会出现无限刷新。
