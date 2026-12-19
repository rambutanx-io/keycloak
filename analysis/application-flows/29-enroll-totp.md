# 29｜登记 OTP 认证器

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户想在手机上启用动态口令**

- 入口：`O/auth` + `kc_action=CONFIGURE_TOTP`。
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
    B->>K: GET O/auth，kc_action=CONFIGURE_TOTP
    K->>S: 检查当前身份和已有认证器要求
    K-->>B: 展示二维码、手工设置入口与设备标签字段
    U->>F: 通过可信设备扫描登记信息
    F-->>U: 显示当前动态码
    U->>B: 输入验证码和设备标签
    B->>K: POST L/required-action
    alt 首次验证码或标签不符合策略
        K-->>B: 保留登记页并提示修正
    else 明确取消
        K-->>B: 回调 cancelled，不登记新凭据
    else 验证通过
        K->>S: 保存 OTP 凭据，按配置继续其他必需动作
        K-->>B: 回调动作结果
    end
    B->>W: 收到回调时核对本次操作
```

## 关键判断与应用处理

二维码对应敏感的登记材料，应由 Keycloak 页面直接交付用户，不传入业务系统或日志。
本次登记与以后登录时使用该凭据是两件事。
若必须开启 MFA，请通过服务端流程强制并检查后续认证结果。

## 源码与验证

- [UpdateTotp.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateTotp.java#L104) → [UpdateTotp.validateOTPCredential()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateTotp.java#L234) → [UpdateTotp.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateTotp.java#L112)。
- 参考 [AppInitiatedActionTotpSetupTest.setupTotpRegister()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionTotpSetupTest.java#L103) 与 [AppInitiatedActionTotpSetupTest.cancelSetupTotp()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionTotpSetupTest.java#L157)。

验收：取消后不能新增凭据，成功后用全新登录事务按 [11 密码后的动态口令验证](11-otp-login.md) 验证，并核对重名设备标签的处理。
