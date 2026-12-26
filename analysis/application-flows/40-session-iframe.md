# 40｜浏览器会话状态检查

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用已打开多个标签页，如何感知其他页面的 SSO 状态变化？**

- 入口：`/realms/{realm}/protocol/openid-connect/login-status-iframe.html` 和 `/init`。
- 前提：浏览器允许相关 Cookie 和 iframe 交互，客户端来源已登记。
- 结果：得到状态提示，不产生新令牌。

## 背景介绍

浏览器里同时打开多个应用时，一个页面结束统一登录，其他页面可能还保留着原来的用户头像和业务数据。
支持会话检查的前端可以向身份系统托管的 iframe 询问状态是否变化，以决定是否需要进一步核实。

## 使用场景

- **另一标签页退出**：员工从门户退出后，仍打开的报表页收到变化提示，暂停展示敏感内容并通过[静默授权](07-silent-login.md)或可见登录重新确认身份。
- **共享终端切换账号**：前台人员交班后，新用户在另一个页面登录，旧页面不能凭变化信号推断新用户是谁，应先确认主体再恢复对应工作区。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1、2 | [OIDC Discovery 1.0](../standards/oidc-discovery.md) [§3](https://openid.net/specs/openid-connect-discovery-1_0.html#rfc.section.3)；[OIDC Session Management 1.0](../standards/oidc-session.md) [§3.3](https://openid.net/specs/openid-connect-session-1_0.html#rfc.section.3.3) | 发现文档发布 `check_session_iframe`，不是重新发起授权请求 |
| 4、6、11 | [OIDC Session Management 1.0](../standards/oidc-session.md) [§3.1](https://openid.net/specs/openid-connect-session-1_0.html#rfc.section.3.1)、[§3.2](https://openid.net/specs/openid-connect-session-1_0.html#rfc.section.3.2) | 依赖方与提供方 iframe 通过消息检查端用户登录状态是否变化 |
| 7、9 | [KC · iframe 初始化](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LoginStatusIframeEndpoint.java#L77) | `/init` 校验来源和客户端，读取 Cookie 的具体实现由 Keycloak 提供 |
| 13 | [OIDC Session Management 1.0](../standards/oidc-session.md) [§5.1](https://openid.net/specs/openid-connect-session-1_0.html#rfc.section.5.1) | 浏览器屏蔽第三方内容时，检测能力可能受限 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant P as SPA
    participant Q as 浏览器 iframe
    participant K as Keycloak
    participant B as 浏览器
    P->>K: GET /realms/{realm}/.well-known/openid-configuration<br/>RealmsResource.getWellKnown()<br/>读取 check_session_iframe<br/>〔OIDC Discovery · OIDC Session〕
    K-->>P: 提供受信 iframe 地址<br/>〔OIDC Discovery · OIDC Session〕
    P->>Q: 加载 Keycloak 会话状态页
    Q->>K: GET /realms/{realm}/protocol/openid-connect/login-status-iframe.html<br/>LoginStatusIframeEndpoint.getLoginStatusIframe()<br/>加载跨域会话状态页<br/>〔OIDC Session〕
    K-->>Q: 返回受控页面脚本
    P->>Q: postMessage：向预期来源发送 client_id 和会话状态<br/>〔OIDC Session〕
    opt 首次检查
        Q->>K: GET /realms/{realm}/protocol/openid-connect/login-status-iframe.html/init<br/>LoginStatusIframeEndpoint.preCheck()<br/>client_id 和 origin<br/>〔KC〕
        K-->>Q: 返回来源检查结果
    end
    Q->>B: 尝试读取当前站点可用的会话标记<br/>〔KC〕
    B-->>Q: 返回可见状态或受限结果
    Q-->>P: postMessage：unchanged、changed 或 error<br/>〔OIDC Session〕
    alt 状态改变
        P->>P: 重新核对登录，必要时结束本地状态
    else 当前环境不能可靠检测
        P->>P: 降级为正常刷新或用户主动登录<br/>〔OIDC Session〕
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
