# 47｜设备码授权

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**电视或 CLI 无法方便地输入密码，用户在手机上批准登录**

- 入口：`POST O/auth/device` + `R/device` + `O/token`。
- 前提：客户端允许 Device Authorization Grant，用户有独立且可信的浏览器完成确认。
- 结果：发起设备取得访问资格，或收到拒绝和过期结果。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant U as 用户
    participant AU as 设备浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    C->>K: POST O/auth/device，提交客户端信息和申请范围
    K->>S: 建立有时效的设备请求和用户码关联
    K-->>C: device_code、user_code、verification_uri、expires_in 与轮询间隔
    C-->>U: 显示验证地址和用户码
    par 用户在另一台设备操作
        U->>AU: 打开官方验证地址，核对设备与用户码
        AU->>K: GET 或 POST R/device
        K-->>AU: 要求用户认证并确认请求
        AU->>K: 提交批准或拒绝
        K->>S: 更新设备请求状态
        K-->>AU: 返回操作结果页面
    and 发起设备等待
        loop 仍在有效期且尚未完成
            C->>K: POST O/token，device_code 授权类型和设备码
            K->>S: 查请求、客户端、期限与轮询间隔
            K-->>C: pending、slow_down、最终令牌或终止错误
        end
    end
    C->>C: 只在取得并验证所需结果后进入业务流程
```

## 关键判断与应用处理

`device_code` 保留在发起设备，`user_code` 由用户核对或在确认页面输入。
手机侧完成的是授权，不应把设备的访问令牌返回手机页面。
轮询必须遵循 `interval`、`slow_down` 和过期条件。

## 源码与验证

- [DeviceEndpoint.handleDeviceRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L123) → [DeviceEndpoint.verifyUserCode()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L237) → [DeviceGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/DeviceGrantType.java#L222)。
- 参考 [OAuth2DeviceAuthorizationGrantTest.testPublicClient()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/OAuth2DeviceAuthorizationGrantTest.java#L285)、[OAuth2DeviceAuthorizationGrantTest.testConsentCancel()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/OAuth2DeviceAuthorizationGrantTest.java#L631) 和 [OAuth2DeviceAuthorizationGrantTest.testDevicePollingIntervalPerClient()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/OAuth2DeviceAuthorizationGrantTest.java#L917)。

验收：覆盖等待、批准、拒绝、过期、过快轮询，用户拒绝后设备停止等待，也不能误报已登录。
