# 77｜并发登录与会话数量限制

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户在新设备登录，策略要求限制同时在线的会话数量**

- 入口：Browser Flow 中的 User Session Limits 执行项。
- 前提：配置相应的 Session Limits 认证器、Realm 或客户端级限制及超限行为。
- 结果：按配置拒绝本次登录或结束较早的会话。

## 背景介绍

有些企业希望限制同一账号在多个终端同时保持登录，以减少共享账号或遗留会话带来的风险。
部署方要先确定限制覆盖整个 Realm 还是某个客户端，再决定达到上限时保留旧登录还是允许新登录继续。

## 使用场景

- **值班工作台拒绝新增登录**：同一账号已在规定数量的终端使用，新终端登录时提示超限，用户可从账户中心[结束不再使用的会话](46-session-end.md)后重试。
- **换机时替换旧会话**：移动应用允许用户在新手机登录并按策略结束较早会话，旧手机下次刷新时应处理会话失效；这与同一浏览器打开多个标签页不同。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、7、10 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1)；[RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1) | 两台设备各自发起授权事务，协议不规定同一用户允许保留几条会话 |
| 4、12、13、17 | [KC · 会话数量限制](../../docs/guides/server-admin/partials/authentication/flows.adoc#L556) | 统计用户会话和客户端会话、超限拒绝或移除旧会话都取决于本域限制认证器 |
| 19、20 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§6](https://www.rfc-editor.org/rfc/rfc6749.html#section-6) | 旧设备后续用刷新请求检验是否仍具备访问资格，原会话状态由服务端判断 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant B2 as 另一浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>B: 在设备 A 打开应用登录页
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>设备 A 发起浏览器授权<br/>〔OIDC Core · RFC 6749〕
    K-->>B: 返回登录表单
    B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>设备 A 通过认证<br/>〔KC〕
    K->>S: AuthenticationProcessor.attachSession()<br/>创建用户会话和客户端会话
    K-->>B: 302 回调（设备 A 为 SPA 示例）
    B->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>设备 A 的客户端完成兑换<br/>〔OIDC Core · RFC 6749〕
    K-->>B: 返回访问令牌与允许的刷新凭据
    U->>B2: 在设备 B 发起同一应用登录
    B2->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>设备 B 独立开始授权<br/>〔OIDC Core · RFC 6749〕
    K-->>B2: 显示登录表单
    B2->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>识别用户后进入已配置的会话限制步骤<br/>〔KC〕
    K->>S: UserSessionLimitsAuthenticator.authenticate()<br/>统计用户在本域及当前客户端的会话<br/>〔KC〕
    K->>K: UserSessionLimitsAuthenticator.exceedsLimit()<br/>仅对需要新建的会话检查上限
    alt 数量允许
        K-->>B2: 继续认证与授权
    else 策略要求拒绝新会话
        K-->>B2: 显示会话超限提示，不给新登录发码
    else 策略要求移除旧会话
        K->>S: UserSessionLimitsAuthenticator.handleLimitExceeded()<br/>按配置处理旧会话<br/>〔KC〕
        K-->>B2: 允许新流程继续
        B->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ RefreshTokenGrantType.process()<br/>设备 A 的客户端尝试刷新旧会话<br/>〔RFC 6749〕
        K-->>B: 按旧会话状态拒绝或要求重新登录<br/>〔RFC 6749〕
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2、10 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) |
| 4 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |
| 7 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |
| 12 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [UserSessionLimitsAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/sessionlimits/UserSessionLimitsAuthenticator.java#L43) |
| 19 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [RefreshTokenGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/RefreshTokenGrantType.java#L56) |

图中其他断点：

- 第 5 步：[AuthenticationProcessor.attachSession()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1159)。
- 第 17 步：[UserSessionLimitsAuthenticator.handleLimitExceeded()](../../services/src/main/java/org/keycloak/authentication/authenticators/sessionlimits/UserSessionLimitsAuthenticator.java#L168)。

## 关键判断与应用处理

限制是认证流程配置，不是简单按浏览器标签页计数。
用户会话与客户端会话是不同对象，重新认证不应被错误视为全新设备。
已经颁发的自包含令牌是否立即失效仍依赖资源端策略。

## 源码与验证

- [UserSessionLimitsAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/sessionlimits/UserSessionLimitsAuthenticator.java#L43) → [UserSessionLimitsAuthenticator.exceedsLimit()](../../services/src/main/java/org/keycloak/authentication/authenticators/sessionlimits/UserSessionLimitsAuthenticator.java#L111)。
- 参考 [UserSessionLimitsTest.testClientSessionCountExceededAndNewSessionDeniedBrowserFlow()](../../tests/base/src/test/java/org/keycloak/tests/sessionlimits/UserSessionLimitsTest.java#L187) 和 [UserSessionLimitsTest.testClientSessionCountExceededAndOldestSessionRemovedBrowserFlow()](../../tests/base/src/test/java/org/keycloak/tests/sessionlimits/UserSessionLimitsTest.java#L228)。

验收：比较未超限、超限拒绝、超限移除旧会话与同一会话重认证四种情况，同时检查旧设备后续刷新。
