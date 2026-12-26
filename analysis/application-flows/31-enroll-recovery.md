# 31｜生成并保存恢复码

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户为认证器丢失提前准备备用登录方式**

- 入口：`kc_action=CONFIGURE_RECOVERY_AUTHN_CODES` 或服务端必需动作。
- 前提：Realm 已启用恢复码功能与对应的登记动作，Browser Flow 也应提供使用恢复码的入口。
- 结果：用户确认后建立恢复码凭据。

## 背景介绍

手机丢失或安全密钥损坏时，用户可能无法再通过第二因素，因此备用方式要在仍能正常登录时准备好。
恢复码适合由本人离线保管，关键在于主认证器不可用时仍能独立取到这些码。

## 使用场景

- **启用双因素后的准备**：用户刚登记认证器，安全向导提示生成恢复码并妥善保存，避免唯一副本也跟着同一部手机丢失。
- **补充备用凭据**：用户通过[恢复码](13-recovery-code.md)找回访问后，发现剩余数量很少，在可信设备上重新登记并按页面提示更新备份，不混用不同批次的清单。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1)；[KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) | 应用以 `kc_action` 指定生成恢复码动作，标准部分仅是外层授权请求 |
| 5、8、11、13 | [KC · 恢复码](../../docs/guides/server-admin/partials/authentication/recovery-codes.adoc) | 生成、确认、持久化备用恢复码及返回动作状态是 Keycloak 机制，不属于 HOTP 或 TOTP |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    W-->>B: 跳转到带恢复码动作的授权请求
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>kc_action=CONFIGURE_RECOVERY_AUTHN_CODES<br/>〔OIDC Core · KC〕
    K->>S: 检查动作要求与当前身份
    K-->>B: 302 至恢复码动作
    B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>请求登记页面<br/>〔KC〕
    K-->>B: 显示恢复码和确认说明
    U->>B: 保存到个人安全位置后确认
    B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>提交保存确认<br/>〔KC〕
    K->>K: RecoveryAuthnCodesAction.processAction()<br/>对照本次认证会话的生成状态
    alt 未通过校验
        K-->>B: 再次展示登记页面
    else 校验通过
        K->>S: 创建恢复码凭据并清理临时材料<br/>〔KC〕
        K-->>B: 继续原授权流程
        B->>W: GET /callback（应用示例）<br/>只传动作状态，不携带恢复码<br/>〔KC〕
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.performActionOnParameters()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L475) |
| 5 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [RecoveryAuthnCodesAction.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/RecoveryAuthnCodesAction.java#L104) |
| 8 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [RecoveryAuthnCodesAction.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/RecoveryAuthnCodesAction.java#L110) |

## 关键判断与应用处理

确认前页面展示的材料与服务端待保存状态必须一致。
应用只接收动作结果，不能收集或保存用户的恢复码。
登记完成后如何使用见 [13 使用恢复码替代第二因素](13-recovery-code.md)。

## 源码与验证

- [RecoveryAuthnCodesAction.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/RecoveryAuthnCodesAction.java#L104) → [RecoveryAuthnCodesAction.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/RecoveryAuthnCodesAction.java#L110)。
- [RecoveryAuthnCodesAuthenticatorTest.test07SetupRecoveryAuthnCodes()](../../tests/base/src/test/java/org/keycloak/tests/forms/RecoveryAuthnCodesAuthenticatorTest.java#L349) 和 [RecoveryAuthnCodesAuthenticatorTest.test05AuthenticateRecoveryAuthnCodes()](../../tests/base/src/test/java/org/keycloak/tests/forms/RecoveryAuthnCodesAuthenticatorTest.java#L295)。

验收：分别确认正常保存、取消、重新登记时的凭据变化，以及恢复码输入是否确实可从登录流程选择。
