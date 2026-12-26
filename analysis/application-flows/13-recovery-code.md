# 13｜使用恢复码替代第二因素

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**手机丢失，用户使用预先保存的一次性恢复码继续登录**

- 入口：认证器选择页 → Recovery Authentication Code。
- 前提：Realm 提供恢复码验证步骤，用户已提前完成 [31 生成并保存恢复码](31-enroll-recovery.md)。
- 结果：本次备用验证完成，已使用的码不能重放。

## 背景介绍

员工记得密码，却无法使用手机上的认证器，这时重设密码并不能恢复第二因素。
如果此前已生成并妥善保存恢复码，且登录流程允许选择它，用户就能在保留双因素策略的情况下尝试登录。

## 使用场景

- **手机遗失**：员工通过密码验证后选择恢复码，按照页面提示从离线备份中取出指定的一条，登录后尽快处理遗失设备上的凭据。
- **临时无法使用认证器**：员工出差时认证器损坏，使用一条恢复码完成当天的登录，之后重新检查备用码存量，必要时[生成并保存新的一组](31-enroll-recovery.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1、4、8、9 | [KC · 恢复码](../../docs/guides/server-admin/partials/authentication/recovery-codes.adoc) | 身份系统签发并按次消费备用恢复码，这些步骤没有单独的 OAuth 或 OIDC Grant |
| 6、9 | 对照：[RFC 6238 · TOTP](../standards/rfc-6238.md) [§4](https://www.rfc-editor.org/rfc/rfc6238.html#section-4) | 恢复码不是依据时间步生成的 TOTP，不能用 TOTP 规范解释恢复码次序 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交前置认证，本例为密码<br/>〔KC〕
    K-->>B: 展示可用的验证方式
    U->>B: 选择恢复码
    B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交当前验证方式选择<br/>〔KC〕
    K->>S: 查找该用户的恢复码凭据及进度
    K-->>B: RecoveryAuthnCodesFormAuthenticator.authenticate()<br/>提示使用指定的恢复码
    U->>B: 从离线备份获取并输入
    B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交当前恢复码表单<br/>〔KC〕
    K->>S: RecoveryAuthnCodesFormAuthenticator.action()<br/>校验输入并更新凭据使用状态<br/>〔KC〕
    alt 当前码有效
        K-->>B: 继续后续流程，必要时提示重新登记
    else 无效或已使用
        K-->>B: 拒绝该次验证，按策略处理重试
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [UsernamePasswordForm.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L56) |
| 4 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [DefaultAuthenticationFlow.processAction()](../../services/src/main/java/org/keycloak/authentication/DefaultAuthenticationFlow.java#L89) |
| 8 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [RecoveryAuthnCodesFormAuthenticator.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/RecoveryAuthnCodesFormAuthenticator.java#L48) |

## 关键判断与应用处理

恢复码是备用认证因素，不是密码重置邮件中的链接。
应以页面指定的恢复码次序为准，不应将恢复码提交给业务后端。
登录后引导重新登记可用的验证器并处理丢失设备。

## 源码与验证

- [RecoveryAuthnCodesFormAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/RecoveryAuthnCodesFormAuthenticator.java#L43) 与 [RecoveryAuthnCodesFormAuthenticator.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/RecoveryAuthnCodesFormAuthenticator.java#L48)。
- [RecoveryAuthnCodesAuthenticatorTest.test05AuthenticateRecoveryAuthnCodes()](../../tests/base/src/test/java/org/keycloak/tests/forms/RecoveryAuthnCodesAuthenticatorTest.java#L295) 和 [RecoveryAuthnCodesAuthenticatorTest.test06AuthenticateRecoveryAuthnCodesSimultaneous()](../../tests/base/src/test/java/org/keycloak/tests/forms/RecoveryAuthnCodesAuthenticatorTest.java#L318)。

验收：在隔离用户上观察剩余凭据变化和重复使用的拒绝行为，日志只记录执行结果，不保存恢复码内容。
