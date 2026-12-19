# 45｜后通道注销通知与上游退出联动

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用服务器需要在浏览器不可用时也能收到身份系统的退出通知**

- 入口：Keycloak → 应用登记的 Back-Channel Logout URL。
- 前提：为下游登记后通道地址并维护发行者、主体或 sid 与应用本地会话的映射。
- 结果：接收端验证 Logout Token 并清理关联会话。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant I as 上游 IdP
    participant K as Keycloak
    participant S as 会话与用户存储
    participant R as 下游应用
    participant E as 应用会话
    opt 注销由受信的上游 IdP 发起
        I->>K: POST 应用于本代理的后通道端点，携带 logout_token
        K->>K: 验证上游签名、受众、事件与关联主体
    end
    K->>S: 定位应终止的用户和客户端会话
    loop 对已配置的下游应用
        K->>K: 为该客户端构造签名 Logout Token
        K->>R: POST 客户端登记的后通道地址
        R->>R: 验证令牌用途、签名、issuer、audience 和会话线索
        alt 合法通知
            R->>E: 清理匹配的本地会话或幂等确认已不存在
            R-->>K: 返回处理成功
        else 校验或交付失败
            R-->>K: 返回错误或请求超时
            K->>K: 记录通知结果，不能确认该应用已完成清理
        end
    end
    K->>S: 完成本次服务器端注销处理
```

## 关键判断与应用处理

图中下游通知方向为 Keycloak 到应用。
Keycloak 作为代理接收上游通知时，入口则可能是 `POST O/logout/backchannel-logout`。
Logout Token 不是可调用业务 API 的 Access Token，通知失败需要可观测的处置策略。

## 源码与验证

- [OIDCLoginProtocol.backchannelLogout()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L485) → [ResourceAdminManager.logoutClientSessionWithBackchannelLogoutUrl()](../../services/src/main/java/org/keycloak/services/managers/ResourceAdminManager.java#L173)，反向接收看 [LogoutEndpoint.backchannelLogout()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L608) 与 [TokenManager.verifyLogoutToken()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L1667)。
- 对照 [BackchannelLogoutTest.postBackchannelLogoutWithSessionId()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/BackchannelLogoutTest.java#L145) 和 [BackchannelLogoutTest.postBackchannelLogoutWithoutSessionId()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/BackchannelLogoutTest.java#L168)。

验收：分别覆盖带 sid、只带主体和重复投递，确认不能错误清理另一发行者或其他用户的会话。
