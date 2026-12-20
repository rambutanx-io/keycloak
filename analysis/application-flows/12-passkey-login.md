# 12｜WebAuthn、Passkey 与无密码登录

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户用设备解锁完成登录，或在密码后出示安全密钥**

- 入口：Browser Flow 中的 WebAuthn 或无密码步骤。
- 前提：应用运行于适用的浏览器安全环境，Realm 配好 RP ID、认证器策略和可用凭据。
- 结果：验证本次挑战的断言，继续认证。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant F as 认证器
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>进入 Browser Flow
    K->>S: 建立认证事务，按需查账号与可用凭据
    K-->>B: WebAuthnAuthenticator.authenticate()<br/>下发 challenge、RP 信息及凭据选项
    B->>F: 调用浏览器凭据获取接口
    F-->>U: 请求选择凭据及本地用户验证
    alt 用户取消或无合适凭据
        F-->>B: 返回取消或不可用状态
        opt 选择其他验证方式
            B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>按表单提交执行项选择
        end
    else 验证完成
        F-->>B: 返回凭据 ID、认证器数据、客户端数据和签名
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交断言，示例为独立 WebAuthn 表单
        K->>S: 根据凭据和用户定位登记的公钥
        K->>K: WebAuthnCredentialProvider.isValid()<br/>验证 RP、来源、挑战及断言
        K-->>B: 继续登录或显示校验错误
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpointBase.handleBrowserAuthenticationRequest()](../../services/src/main/java/org/keycloak/protocol/AuthorizationEndpointBase.java#L109) |
| 7 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [DefaultAuthenticationFlow.processAction()](../../services/src/main/java/org/keycloak/authentication/DefaultAuthenticationFlow.java#L89) |
| 9 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [WebAuthnAuthenticator.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/WebAuthnAuthenticator.java#L162) → [WebAuthnCredentialProvider.isValid()](../../services/src/main/java/org/keycloak/credential/WebAuthnCredentialProvider.java#L205) |

## 关键判断与应用处理

用户指纹或设备 PIN 由认证器本地处理，浏览器返回的是针对本次请求的证明。
可发现凭据可帮助识别账号，第二因素路径则通常已有用户上下文。
登记新凭据见 [30 登记安全密钥与 Passkey](30-enroll-webauthn.md)。

## 源码与验证

- [WebAuthnAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/WebAuthnAuthenticator.java#L94) → [WebAuthnAuthenticator.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/WebAuthnAuthenticator.java#L162) → [WebAuthnCredentialProvider.isValid()](../../services/src/main/java/org/keycloak/credential/WebAuthnCredentialProvider.java#L205)。
- 参考 [PasskeysUsernamePasswordFormTest.webauthnLoginWithDiscoverableCredential()](../../tests/webauthn/src/test/java/org/keycloak/tests/webauthn/passwordless/PasskeysUsernamePasswordFormTest.java#L66) 与 [WebAuthnRegisterAndLoginTest.webAuthnTwoFactorAndWebAuthnPasswordlessTogether()](../../tests/webauthn/src/test/java/org/keycloak/tests/webauthn/WebAuthnRegisterAndLoginTest.java#L423)。

验收：比较可发现凭据登录与先输入用户名再验证的流程，取消系统选择器时不要提前显示应用已登录。
