# 12｜WebAuthn、Passkey 与无密码登录

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户用设备解锁完成登录，或在密码后出示安全密钥**

- 入口：Browser Flow 中的 WebAuthn 或无密码步骤。
- 前提：应用运行于适用的浏览器安全环境，Realm 配好 RP ID、认证器策略和可用凭据。
- 结果：验证本次挑战的断言，继续认证。

## 背景介绍

已登记的安全密钥或通行密钥可以为当前网站的登录挑战提供证明，用户无需把设备 PIN 或指纹交给网站。
同一种浏览器能力既可用于密码后的第二次验证，也可在配置允许时承担无密码登录，取决于登记方式和当前认证流程。

## 使用场景

- **管理员使用硬件密钥**：管理员输入密码后按提示插入并触碰安全密钥，浏览器把当次证明交给 Keycloak，验证通过后再继续登录。
- **手机使用通行密钥**：已完成[无密码凭据登记](30-enroll-webauthn.md)的用户在支持的浏览器里选择账号并解锁设备，取消系统选择器时仍停留在未完成状态。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1) | 应用对 Keycloak 发起的是 OIDC 登录，不直接调用认证器 |
| 3、4、8、9、11 | [W3C WebAuthn Level 2](../standards/webauthn-2.md) [§7.2](https://www.w3.org/TR/webauthn-2/#sctn-verifying-assertion) | WebAuthn 规定认证断言及其校验；这里 Keycloak 是 WebAuthn 依赖方 |
| 7、9 | [KC · WebAuthn 流程](../../docs/guides/server-admin/partials/authentication/webauthn.adoc) | 浏览器选择其他方式和提交断言的表单地址由 Keycloak 生成，不是 WebAuthn 的固定 REST 接口 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant F as 认证器
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>进入 Browser Flow<br/>〔OIDC Core〕
    K->>S: 建立认证事务，按需查账号与可用凭据
    K-->>B: WebAuthnAuthenticator.authenticate()<br/>下发 challenge、RP 信息及凭据选项<br/>〔WebAuthn〕
    B->>F: 调用浏览器凭据获取接口<br/>〔WebAuthn〕
    F-->>U: 请求选择凭据及本地用户验证
    alt 用户取消或无合适凭据
        F-->>B: 返回取消或不可用状态
        opt 选择其他验证方式
            B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>按表单提交执行项选择<br/>〔KC〕
        end
    else 验证完成
        F-->>B: 返回凭据 ID、认证器数据、客户端数据和签名<br/>〔WebAuthn〕
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交断言，示例为独立 WebAuthn 表单<br/>〔WebAuthn · KC〕
        K->>S: 根据凭据和用户定位登记的公钥
        K->>K: WebAuthnCredentialProvider.isValid()<br/>验证 RP、来源、挑战及断言<br/>〔WebAuthn〕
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
