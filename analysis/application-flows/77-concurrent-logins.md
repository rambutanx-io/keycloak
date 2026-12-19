# 77｜并发登录与会话数量限制

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户在新设备登录，策略要求限制同时在线的会话数量**

- 入口：Browser Flow 中的 User Session Limits 执行项。
- 前提：配置相应的 Session Limits 认证器、Realm 或客户端级限制及超限行为。
- 结果：按配置拒绝本次登录或结束较早的会话。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant B2 as 另一浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>B: 在设备 A 成功登录
    B->>K: 建立已有用户与客户端会话
    K->>S: 保存设备 A 的会话状态
    U->>B2: 在设备 B 发起同一应用登录
    B2->>K: 完成身份识别并进入限制执行项
    K->>S: 查询当前用户相关的有效会话集合
    K->>K: 区分新登录与会话复用，应用配置的限制
    alt 数量允许
        K-->>B2: 继续认证与授权
    else 策略要求拒绝新会话
        K-->>B2: 显示会话超限提示，不给新登录发码
    else 策略要求移除旧会话
        K->>S: 按选择策略处理需结束的旧会话
        K-->>B2: 允许新流程继续
        B->>K: 后续尝试刷新旧会话
        K-->>B: 按旧会话状态拒绝或要求重新登录
    end
```

## 关键判断与应用处理

限制是认证流程配置，不是简单按浏览器标签页计数。
用户会话与客户端会话是不同对象，重新认证不应被错误视为全新设备。
已经颁发的自包含令牌是否立即失效仍依赖资源端策略。

## 源码与验证

- [UserSessionLimitsAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/sessionlimits/UserSessionLimitsAuthenticator.java#L43) → [UserSessionLimitsAuthenticator.exceedsLimit()](../../services/src/main/java/org/keycloak/authentication/authenticators/sessionlimits/UserSessionLimitsAuthenticator.java#L111)。
- 参考 [UserSessionLimitsTest.testClientSessionCountExceededAndNewSessionDeniedBrowserFlow()](../../tests/base/src/test/java/org/keycloak/tests/sessionlimits/UserSessionLimitsTest.java#L187) 和 [UserSessionLimitsTest.testClientSessionCountExceededAndOldestSessionRemovedBrowserFlow()](../../tests/base/src/test/java/org/keycloak/tests/sessionlimits/UserSessionLimitsTest.java#L228)。

验收：比较未超限、超限拒绝、超限移除旧会话与同一会话重认证四种情况，同时检查旧设备后续刷新。
