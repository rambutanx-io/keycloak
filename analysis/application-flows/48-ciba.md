# 48｜CIBA 后台发起、独立设备确认

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**客服工作台发起请求，员工通过已登记渠道确认身份**

- 入口：`POST /realms/{realm}/protocol/openid-connect/ext/ciba/auth` → `/realms/{realm}/protocol/openid-connect/token`。
- 前提：机密客户端启用 CIBA，已接入登录提示解析器和认证渠道，Ping 模式还需客户端通知端点。
- 结果：客户端用 auth_req_id 获取令牌或拒绝结果。

## 背景介绍

客服工作台需要请另一位已知用户亲自确认身份，但用户不在工作台前，也不应把自己的密码交给坐席。
客户端发起后通道认证请求，身份系统通过预先接入的独立渠道联系用户，客户端再取得与本次请求对应的认证结果。

## 使用场景

- **电话服务中的本人确认**：员工致电服务台，坐席发起请求，员工在已登记的手机上核对提示并确认；工作台取得结果后仍按业务规则判断能否继续办理。
- **跨设备确认接入**：已有认证渠道的企业可让后端轮询结果，或在收到 Ping 通知后再取令牌；若是用户正在操作的设备展示短码、由用户自行打开验证页，则比较[设备码授权](47-device-code.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1、6 | [OIDC CIBA Core 1.0](../standards/oidc-ciba.md) [§7.1](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html#rfc.section.7.1)、[§7.3](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html#rfc.section.7.3) | 客户端提交用户提示并取得 `auth_req_id`，此时用户尚未批准 |
| 3、13 | [KC · 认证渠道适配](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationCallbackEndpoint.java#L74) | Keycloak 与独立认证渠道对接，`/auth/callback` 接收的是渠道结果，不是 CIBA 给客户端的 Ping 通知 |
| 7、17、18 | [OIDC CIBA Core 1.0](../standards/oidc-ciba.md) [§10.1](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html#rfc.section.10.1)、[§11](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html#rfc.section.11) | 客户端用 CIBA Grant 向令牌端点取结果；等待状态不同于拒绝 |
| 15 | [OIDC CIBA Core 1.0](../standards/oidc-ciba.md) [§9](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html#rfc.section.9)、[§10.2](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html#rfc.section.10.2) | 仅 Ping 模式调用已登记的客户端通知地址，通知抵达后仍要取令牌 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant K as Keycloak
    participant S as 会话与用户存储
    participant H as 认证渠道
    participant T as 认证设备
    participant U as 用户
    C->>K: POST /realms/{realm}/protocol/openid-connect/ext/ciba/auth<br/>BackchannelAuthenticationEndpoint.processGrantRequest()<br/>客户端认证、scope、登录提示与可选绑定消息<br/>〔CIBA〕
    K->>K: BackchannelAuthenticationEndpoint.resolveUser()<br/>根据配置的提示解析用户
    K->>H: POST {配置的认证渠道地址}（HTTP 渠道示例）<br/>HttpAuthenticationChannelProvider.requestAuthentication()<br/>〔KC〕
    H-->>K: 确认请求已受理
    K->>S: BackchannelAuthenticationEndpoint.storeAuthenticationRequest()<br/>建立待确认记录及期限
    K-->>C: 200 auth_req_id、expires_in 与适用的 interval<br/>〔CIBA〕
    opt poll 模式，用户尚未完成确认
        C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ CibaGrantType.process()<br/>按间隔查询 auth_req_id<br/>〔CIBA〕
        K-->>C: 400 authorization_pending，按规则继续等待
    end
    H->>T: 向已登记设备展示待确认业务
    T-->>U: 展示发起方和绑定消息
    U->>T: 独立确认或拒绝
    T->>H: 返回认证结果
    H->>K: POST /realms/{realm}/protocol/openid-connect/ext/ciba/auth/callback<br/>BackchannelAuthenticationCallbackEndpoint.processAuthenticationChannelResult()<br/>渠道认证和独立认证结果<br/>〔KC〕
    K->>S: 记录批准或拒绝状态
    alt ping 模式
        K->>C: POST {客户端登记的通知地址}<br/>BackchannelAuthenticationCallbackEndpoint.sendClientNotificationRequest()<br/>通知客户端取结果，不投递令牌<br/>〔CIBA〕
    else poll 模式
        C->>C: 继续按 interval 查询，不依赖推送通知
    end
    C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ CibaGrantType.process()<br/>CIBA grant_type 与 auth_req_id<br/>〔CIBA〕
    K-->>C: 返回令牌集，或拒绝、等待、过期错误<br/>〔CIBA〕
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1 | `POST /realms/{realm}/protocol/openid-connect/ext/ciba/auth` | [BackchannelAuthenticationEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationEndpoint.java#L88) → [BackchannelAuthenticationEndpoint.resolveUser()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationEndpoint.java#L277) |
| 7、17 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [CibaGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/CibaGrantType.java#L119) |
| 13 | `POST /realms/{realm}/protocol/openid-connect/ext/ciba/auth/callback` | [BackchannelAuthenticationCallbackEndpoint.processAuthenticationChannelResult()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationCallbackEndpoint.java#L74) → [BackchannelAuthenticationCallbackEndpoint.verifyAuthenticationRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationCallbackEndpoint.java#L110) |

图中其他断点：

- 第 3 步：[HttpAuthenticationChannelProvider.requestAuthentication()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/channel/HttpAuthenticationChannelProvider.java#L57)。
- 第 5 步：[BackchannelAuthenticationEndpoint.storeAuthenticationRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationEndpoint.java#L149)。
- 第 15 步：[BackchannelAuthenticationCallbackEndpoint.sendClientNotificationRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationCallbackEndpoint.java#L219)。

## 关键判断与应用处理

`auth_req_id` 是客户端查询本次请求的关联值，认证渠道回调不是令牌响应。
当前源码声明 `poll`、`ping`，默认 `poll`，并非把 Token 直接推送的 `push`。
具体模式以部署发现文档和客户端配置为准。

## 源码与验证

- [BackchannelAuthenticationEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationEndpoint.java#L88) → [BackchannelAuthenticationCallbackEndpoint.processAuthenticationChannelResult()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationCallbackEndpoint.java#L74) → [CibaGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/CibaGrantType.java#L119)。
- [CibaConfig](../../server-spi/src/main/java/org/keycloak/models/CibaConfig.java#L33)、[CIBATest.testBackchannelAuthenticationFlow()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/CIBATest.java#L812) 和 [CIBATest.testPingModeSuccess()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/CIBATest.java#L1012)。

验收：对照轮询成功、用户取消和 Ping 到达后再取令牌三个结果，检查客户端通知与认证渠道回调没有接反。
