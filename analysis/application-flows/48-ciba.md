# 48｜CIBA 后台发起、独立设备确认

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**客服工作台发起请求，员工通过已登记渠道确认身份**

- 入口：`POST O/ext/ciba/auth` → `O/token`。
- 前提：机密客户端启用 CIBA，已接入登录提示解析器和认证渠道，Ping 模式还需客户端通知端点。
- 结果：客户端用 auth_req_id 获取令牌或拒绝结果。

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
    C->>K: POST O/ext/ciba/auth，客户端认证、scope、登录提示和可选绑定消息
    K->>K: 校验客户端并解析目标用户
    K->>H: 请求已配置的独立认证渠道验证用户
    H-->>K: 确认请求已受理
    K->>S: 保存待处理请求及有效期
    K-->>C: 返回 auth_req_id、expires_in 与适用的 interval
    H->>T: 向已登记设备展示待确认业务
    T-->>U: 展示发起方和绑定消息
    U->>T: 独立确认或拒绝
    T->>H: 返回认证结果
    H->>K: POST O/ext/ciba/auth/callback，携带渠道认证与处理状态
    K->>S: 标记批准、拒绝或取消
    alt ping 模式
        K->>C: 请求客户端通知端点，提示取结果
    else poll 模式
        C->>C: 在等待期间按间隔查询，pending 时继续等待
    end
    C->>K: POST O/token，CIBA grant_type 和 auth_req_id
    K-->>C: 返回令牌集，或拒绝、等待、过期错误
```

## 关键判断与应用处理

`auth_req_id` 是客户端查询本次请求的关联值，认证渠道回调不是令牌响应。
当前源码声明 `poll`、`ping`，默认 `poll`，并非把 Token 直接推送的 `push`。
具体模式以部署发现文档和客户端配置为准。

## 源码与验证

- [BackchannelAuthenticationEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationEndpoint.java#L88) → [BackchannelAuthenticationCallbackEndpoint.processAuthenticationChannelResult()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationCallbackEndpoint.java#L74) → [CibaGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/CibaGrantType.java#L119)。
- [CibaConfig](../../server-spi/src/main/java/org/keycloak/models/CibaConfig.java#L33)、[CIBATest.testBackchannelAuthenticationFlow()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/CIBATest.java#L812) 和 [CIBATest.testPingModeSuccess()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/CIBATest.java#L1012)。

验收：对照轮询成功、用户取消和 Ping 到达后再取令牌三个结果，检查客户端通知与认证渠道回调没有接反。
