# 47｜设备码授权

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**电视或 CLI 无法方便地输入密码，用户在手机上批准登录**

- 入口：`POST /realms/{realm}/protocol/openid-connect/auth/device` + `/realms/{realm}/device` + `/realms/{realm}/protocol/openid-connect/token`。
- 前提：客户端允许 Device Authorization Grant，用户有独立且可信的浏览器完成确认。
- 结果：发起设备取得访问资格，或收到拒绝和过期结果。

## 背景介绍

电视、终端和远程命令行工具可能没有合适的浏览器或键盘，但操作它们的人手边往往有一部能登录的手机。
设备码授权把用户确认和设备取令牌分到两条独立连接上，用户能在熟悉的浏览器里核对正在授权的设备。

## 使用场景

- **电视接入个人账号**：用户在电视上看到验证地址与短码，在手机上核对设备和应用后批准，电视按约定间隔取得结果并切换到个人内容。
- **远程终端登录**：开发者通过 SSH 使用远程 CLI，本机浏览器无法把回调交给远程进程时，可在另一台设备批准本次请求；如果工具和浏览器都在本机，比较[原生应用登录](05-native-pkce.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1、3 | [RFC 8628 · 设备授权](../standards/rfc-8628.md) [§3.1](https://www.rfc-editor.org/rfc/rfc8628.html#section-3.1)、[§3.2](https://www.rfc-editor.org/rfc/rfc8628.html#section-3.2) | 设备申请并保存 `device_code`，展示给用户的是 `user_code` 和验证地址 |
| 6、8 | [RFC 8628 · 设备授权](../standards/rfc-8628.md) [§3.3](https://www.rfc-editor.org/rfc/rfc8628.html#section-3.3)、[§3.3.1](https://www.rfc-editor.org/rfc/rfc8628.html#section-3.3.1)；[KC · 设备确认页](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L237) | 用户访问 `verification_uri` 或完整链接；页面 POST 的字段名与步骤由 Keycloak 决定 |
| 10、12、14、16、20 | [KC · 设备确认页](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L237) | 本域的认证、确认和 `/device/status` 结果页不是发起设备的取令牌接口 |
| 22、24 | [RFC 8628 · 设备授权](../standards/rfc-8628.md) [§3.4](https://www.rfc-editor.org/rfc/rfc8628.html#section-3.4)、[§3.5](https://www.rfc-editor.org/rfc/rfc8628.html#section-3.5) | 设备向令牌端点轮询，区分 `authorization_pending`、`slow_down`、拒绝和过期 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant U as 用户
    participant AU as 设备浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    C->>K: POST /realms/{realm}/protocol/openid-connect/auth/device<br/>DeviceEndpoint.handleDeviceRequest()<br/>客户端身份与请求范围<br/>〔RFC 8628〕
    K->>S: DeviceEndpoint.handleDeviceRequest()<br/>保存设备请求与用户码关联
    K-->>C: device_code、user_code、verification_uri、expires_in 与轮询间隔<br/>〔RFC 8628〕
    C-->>U: 显示验证地址和用户码
    par 用户在另一台设备操作
        U->>AU: 打开官方验证地址，核对设备与用户码
        AU->>K: GET /realms/{realm}/device<br/>DeviceEndpoint.verifyUserCode()<br/>打开 verification_uri 或含 user_code 的完整地址<br/>〔RFC 8628 · KC〕
        opt 链接中没有 user_code
            K-->>AU: 返回输入用户码的表单
            AU->>K: POST /realms/{realm}/device<br/>DeviceEndpoint.verifyUserCode()<br/>提交 device_user_code<br/>〔RFC 8628 · KC〕
        end
        K-->>AU: 302 转入当前设备请求的认证流程
        AU->>K: GET /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticate()<br/>按 Location 继续<br/>〔KC〕
        K-->>AU: 需要登录时显示登录页
        opt 尚未认证
            AU->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交当前登录表单<br/>〔KC〕
        end
        K-->>AU: 转到确认步骤
        AU->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=OAUTH_GRANT<br/>〔KC〕
        K-->>AU: 显示发起客户端、设备与授权范围
        AU->>K: POST /realms/{realm}/login-actions/consent<br/>LoginActionsService.processConsent()<br/>提交批准或拒绝<br/>〔KC〕
        alt 允许设备使用
            K->>S: DeviceGrantType.approveOAuth2DeviceAuthorization()<br/>关联本次用户会话
        else 用户拒绝
            K->>S: DeviceGrantType.denyOAuth2DeviceAuthorization()<br/>记录拒绝状态
        end
        K-->>AU: 302 至设备状态页，失败时附 error
        AU->>K: GET /realms/{realm}/device/status<br/>DeviceEndpoint.status()<br/>查询确认结果<br/>〔KC〕
        K-->>AU: 返回结果页，不交付设备令牌
    and 发起设备等待
        loop 仍在有效期且尚未完成
            C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ DeviceGrantType.process()<br/>提交 device_code，按 interval 轮询<br/>〔RFC 8628〕
            K->>S: DeviceGrantType.getDeviceByDeviceCode()<br/>查请求、客户端、期限与轮询状态
            K-->>C: authorization_pending、slow_down、令牌或终止错误<br/>〔RFC 8628〕
        end
    end
    C->>C: 只在取得并验证所需结果后进入业务流程
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1 | `POST /realms/{realm}/protocol/openid-connect/auth/device` | [DeviceEndpoint.handleDeviceRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L123) |
| 6 | `GET /realms/{realm}/device` | [DeviceEndpoint.verifyUserCode()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L237) → [DeviceEndpoint.processVerification()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L366) |
| 8 | `POST /realms/{realm}/device` | [DeviceEndpoint.verifyUserCode()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L285) → [DeviceEndpoint.processVerification()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L366) |
| 10 | `GET /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticate()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L328) → [AuthenticationProcessor.authenticate()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L959) |
| 12 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [UsernamePasswordForm.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L56) |
| 14 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [AuthenticationManager.nextActionAfterAuthentication()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1111) |
| 16 | `POST /realms/{realm}/login-actions/consent` | [LoginActionsService.processConsent()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1070) |
| 20 | `GET /realms/{realm}/device/status` | [DeviceEndpoint.status()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L299) |
| 22 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [DeviceGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/DeviceGrantType.java#L222) |

图中其他断点：

- 第 17 步：[DeviceGrantType.approveOAuth2DeviceAuthorization()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/DeviceGrantType.java#L124)。
- 第 18 步：[DeviceGrantType.denyOAuth2DeviceAuthorization()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/DeviceGrantType.java#L103)。
- 第 23 步：[DeviceGrantType.getDeviceByDeviceCode()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/DeviceGrantType.java#L153)。

## 关键判断与应用处理

`device_code` 保留在发起设备，`user_code` 由用户核对或在确认页面输入。
手机侧完成的是授权，不应把设备的访问令牌返回手机页面。
轮询必须遵循 `interval`、`slow_down` 和过期条件。

## 源码与验证

- [DeviceEndpoint.handleDeviceRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L123) → [DeviceEndpoint.verifyUserCode()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L237) → [DeviceGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/device/DeviceGrantType.java#L222)。
- 参考 [OAuth2DeviceAuthorizationGrantTest.testPublicClient()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/OAuth2DeviceAuthorizationGrantTest.java#L285)、[OAuth2DeviceAuthorizationGrantTest.testConsentCancel()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/OAuth2DeviceAuthorizationGrantTest.java#L631) 和 [OAuth2DeviceAuthorizationGrantTest.testDevicePollingIntervalPerClient()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/OAuth2DeviceAuthorizationGrantTest.java#L917)。

验收：覆盖等待、批准、拒绝、过期、过快轮询，用户拒绝后设备停止等待，也不能误报已登录。
