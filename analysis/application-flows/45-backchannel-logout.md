# 45｜后通道注销通知与上游退出联动

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用服务器需要在浏览器不可用时也能收到身份系统的退出通知**

- 入口：Keycloak → 应用登记的 Back-Channel Logout URL。
- 前提：为下游登记后通道地址并维护发行者、主体或 sid 与应用本地会话的映射。
- 结果：接收端验证 Logout Token 并清理关联会话。

## 背景介绍

用户关闭浏览器后，已登录的业务系统可能仍保留可用的服务端会话，身份系统也可能从上游收到退出通知。
后通道让身份提供方直接向应用服务器发送可验证的注销消息，应用需要能把消息定位到正确的本地会话。

## 使用场景

- **远程结束会话**：管理员结束员工的一次登录，已配置通知的订单后端收到并校验注销消息后，按发行者和会话标识清理对应的本地登录。
- **上游企业账号退出**：在[企业身份代理](17-identity-broker.md)场景中，Keycloak 先接收企业登录系统发来的退出通知，处理本域会话后再按配置通知下游，排查时要区分两次通知的接收者。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1、2 | [OIDC Back-Channel Logout 1.0](../standards/oidc-backchannel.md) [§2.4](https://openid.net/specs/openid-connect-backchannel-1_0.html#rfc.section.2.4)、[§2.5](https://openid.net/specs/openid-connect-backchannel-1_0.html#rfc.section.2.5)、[§2.6](https://openid.net/specs/openid-connect-backchannel-1_0.html#rfc.section.2.6) | 接收上游通知时本域是 RP，校验提交的 `logout_token` 和关联身份 |
| 4、5、6、8 | [OIDC Back-Channel Logout 1.0](../standards/oidc-backchannel.md) [§2.5](https://openid.net/specs/openid-connect-backchannel-1_0.html#rfc.section.2.5)、[§2.6](https://openid.net/specs/openid-connect-backchannel-1_0.html#rfc.section.2.6)、[§2.8](https://openid.net/specs/openid-connect-backchannel-1_0.html#rfc.section.2.8) | 向下游发送通知时本域是 OP，应用验证 Logout Token 后返回处理结果 |
| 3、11 | [KC · 会话实现](../11-session-models.md) | 上下游会话标识之间的查找与内部清理由 Keycloak 负责 |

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
        I->>K: POST /realms/{realm}/protocol/openid-connect/logout/backchannel-logout<br/>LogoutEndpoint.backchannelLogout()<br/>上游提交 logout_token<br/>〔Back-Channel Logout〕
        K->>K: TokenManager.verifyLogoutToken()<br/>验证上游签名、受众和事件语义<br/>〔Back-Channel Logout〕
    end
    K->>S: 定位应终止的用户和客户端会话<br/>〔KC〕
    loop 对已配置的下游应用
        K->>K: OIDCLoginProtocol.backchannelLogout()<br/>选择下游应用配置的注销方式<br/>〔Back-Channel Logout〕
        K->>R: POST {应用登记的后通道注销地址}<br/>ResourceAdminManager.logoutClientSessionWithBackchannelLogoutUrl()<br/>表单携带本次 logout_token<br/>〔Back-Channel Logout〕
        R->>R: 验证令牌用途、签名、issuer、audience 和会话线索<br/>〔Back-Channel Logout〕
        alt 合法通知
            R->>E: 清理匹配的本地会话或幂等确认已不存在
            R-->>K: 返回处理成功<br/>〔Back-Channel Logout〕
        else 校验或交付失败
            R-->>K: 返回错误或请求超时
            K->>K: 记录通知结果，不能确认该应用已完成清理
        end
    end
    K->>S: 完成本次服务器端注销处理<br/>〔KC〕
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1 | `POST /realms/{realm}/protocol/openid-connect/logout/backchannel-logout` | [LogoutEndpoint.backchannelLogout()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L608) → [TokenManager.verifyLogoutToken()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L1667) |

## 关键判断与应用处理

图中下游通知方向为 Keycloak 到应用。
Keycloak 作为代理接收上游通知时，入口则可能是 `POST /realms/{realm}/protocol/openid-connect/logout/backchannel-logout`。
Logout Token 不是可调用业务 API 的 Access Token，通知失败需要可观测的处置策略。

## 源码与验证

- [OIDCLoginProtocol.backchannelLogout()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L485) → [ResourceAdminManager.logoutClientSessionWithBackchannelLogoutUrl()](../../services/src/main/java/org/keycloak/services/managers/ResourceAdminManager.java#L173)，反向接收看 [LogoutEndpoint.backchannelLogout()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L608) 与 [TokenManager.verifyLogoutToken()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L1667)。
- 对照 [BackchannelLogoutTest.postBackchannelLogoutWithSessionId()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/BackchannelLogoutTest.java#L145) 和 [BackchannelLogoutTest.postBackchannelLogoutWithoutSessionId()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/BackchannelLogoutTest.java#L168)。

验收：分别覆盖带 sid、只带主体和重复投递，确认不能错误清理另一发行者或其他用户的会话。
