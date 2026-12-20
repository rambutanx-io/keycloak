# 29｜登记 OTP 认证器

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户想在手机上启用动态口令**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` + `kc_action=CONFIGURE_TOTP`。
- 前提：Realm 已启用该必需动作并定义 OTP 策略，示例为 TOTP。
- 结果：成功验证首个口令后新增凭据。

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
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>kc_action=CONFIGURE_TOTP
    K->>S: 检查当前身份和已有认证器要求
    K-->>B: 302 到登记步骤
    B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=CONFIGURE_TOTP
    K-->>B: 200 login-config-totp.ftl<br/>二维码、手工设置和设备标签字段
    U->>F: 通过可信设备扫描登记信息
    F-->>U: 显示当前动态码
    U->>B: 输入验证码和设备标签
    B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>提交登记表单或取消操作
    alt 首次验证码或标签不符合策略
        K-->>B: 保留登记页并提示修正
    else 明确取消
        K-->>B: 回调 cancelled，不登记新凭据
    else 验证通过
        K->>S: UpdateTotp.processAction()<br/>验证成功后保存凭据，按配置继续其他动作
        K-->>B: 回调动作结果
    end
    B->>W: GET /callback（应用示例），核对本次动作结果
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
