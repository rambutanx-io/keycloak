# 29｜登记 OTP 认证器

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户想在手机上启用动态口令**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` + `kc_action=CONFIGURE_TOTP`。
- 前提：Realm 已启用该必需动作并定义 OTP 策略，示例为 TOTP。
- 结果：成功验证首个口令后新增凭据。

## 背景介绍

动态口令登录的前提是账号和认证器已经完成配对，手机能够生成服务端认可的口令。
登记阶段让用户在可信页面完成配对并提交首个口令，之后才有可供登录流程选择的凭据。

## 使用场景

- **自助开启双因素认证**：用户从安全设置添加手机认证器，为它设置容易识别的名称，再用一次新的[动态口令登录](11-otp-login.md)确认配置有效。
- **更换手机**：用户仍能使用旧手机登录时，先登记新手机并确认可用，再根据凭据标签移除旧记录，避免换机过程中失去唯一的第二因素。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1)；[KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) | `kc_action=CONFIGURE_TOTP` 借用 OIDC 授权入口，登记请求不是 OIDC 标准参数 |
| 5、6、10、15 | [KC · OTP 策略](../../docs/guides/server-admin/partials/authentication/otp-policies.adoc) | 二维码、设备标签、登记表单和取消回调由产品实现，不能把二维码格式归于 RFC 6238 |
| 8、10、13 | [RFC 6238 · TOTP](../standards/rfc-6238.md) [§4](https://www.rfc-editor.org/rfc/rfc6238.html#section-4)、[§5.2](https://www.rfc-editor.org/rfc/rfc6238.html#section-5.2) | 本例以时间型口令为准，规范约束口令生成和验证窗口，不规定服务端保存界面 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    participant F as 认证器
    W-->>B: 生成登记动作的授权请求
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>kc_action=CONFIGURE_TOTP<br/>〔OIDC Core · KC〕
    K->>S: 检查当前身份和已有认证器要求
    K-->>B: 302 到登记步骤
    B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=CONFIGURE_TOTP<br/>〔KC〕
    K-->>B: 200 login-config-totp.ftl<br/>二维码、手工设置和设备标签字段<br/>〔KC〕
    U->>F: 通过可信设备扫描登记信息
    F-->>U: 显示当前动态码<br/>〔RFC 6238〕
    U->>B: 输入验证码和设备标签
    B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>提交登记表单或取消操作<br/>〔KC · RFC 6238〕
    alt 首次验证码或标签不符合策略
        K-->>B: 保留登记页并提示修正
    else 明确取消
        K-->>B: 回调 cancelled，不登记新凭据
    else 验证通过
        K->>S: UpdateTotp.processAction()<br/>验证成功后保存凭据，按配置继续其他动作<br/>〔RFC 6238〕
        K-->>B: 回调动作结果
    end
    B->>W: GET /callback（应用示例），核对本次动作结果<br/>〔KC〕
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.performActionOnParameters()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L475) |
| 5 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [UpdateTotp.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateTotp.java#L104) |
| 10 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [UpdateTotp.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateTotp.java#L112) → [UpdateTotp.validateOTPCredential()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateTotp.java#L234) |

## 关键判断与应用处理

二维码对应敏感的登记材料，应由 Keycloak 页面直接交付用户，不传入业务系统或日志。
本次登记与以后登录时使用该凭据是两件事。
若必须开启 MFA，请通过服务端流程强制并检查后续认证结果。

## 源码与验证

- [UpdateTotp.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateTotp.java#L104) → [UpdateTotp.validateOTPCredential()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateTotp.java#L234) → [UpdateTotp.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateTotp.java#L112)。
- 参考 [AppInitiatedActionTotpSetupTest.setupTotpRegister()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionTotpSetupTest.java#L103) 与 [AppInitiatedActionTotpSetupTest.cancelSetupTotp()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionTotpSetupTest.java#L157)。

验收：取消后不能新增凭据，成功后用全新登录事务按 [11 密码后的动态口令验证](11-otp-login.md) 验证，并核对重名设备标签的处理。
