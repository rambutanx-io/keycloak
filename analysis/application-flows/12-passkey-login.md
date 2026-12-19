# 12｜WebAuthn、Passkey 与无密码登录

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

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
    B->>K: 进入 O/auth 和 Browser Flow
    K->>S: 建立认证事务，按需查账号与可用凭据
    K-->>B: 提供 challenge、RP 信息与可选的凭据列表
    B->>F: 调用浏览器凭据获取接口
    F-->>U: 请求选择凭据及本地用户验证
    alt 用户取消或无合适凭据
        F-->>B: 返回取消或不可用状态
        B->>K: 按页面提供的选项重试或切换验证方式
    else 验证完成
        F-->>B: 返回凭据 ID、认证器数据、客户端数据和签名
        B->>K: POST 登录表单 action，提交断言
        K->>S: 根据凭据和用户定位登记的公钥
        K->>K: 验证 RP、来源、挑战及断言
        K-->>B: 继续登录或显示校验错误
    end
```

## 关键判断与应用处理

用户指纹或设备 PIN 由认证器本地处理，浏览器返回的是针对本次请求的证明。
可发现凭据可帮助识别账号，第二因素路径则通常已有用户上下文。
登记新凭据见 [30 登记安全密钥与 Passkey](30-enroll-webauthn.md)。

## 源码与验证

- [WebAuthnAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/WebAuthnAuthenticator.java#L94) → [WebAuthnAuthenticator.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/WebAuthnAuthenticator.java#L162) → [WebAuthnCredentialProvider.isValid()](../../services/src/main/java/org/keycloak/credential/WebAuthnCredentialProvider.java#L205)。
- 参考 [PasskeysUsernamePasswordFormTest.webauthnLoginWithDiscoverableCredential()](../../tests/webauthn/src/test/java/org/keycloak/tests/webauthn/passwordless/PasskeysUsernamePasswordFormTest.java#L66) 与 [WebAuthnRegisterAndLoginTest.webAuthnTwoFactorAndWebAuthnPasswordlessTogether()](../../tests/webauthn/src/test/java/org/keycloak/tests/webauthn/WebAuthnRegisterAndLoginTest.java#L423)。

验收：比较可发现凭据登录与先输入用户名再验证的流程，取消系统选择器时不要提前显示应用已登录。
