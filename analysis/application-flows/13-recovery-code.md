# 13｜使用恢复码替代第二因素

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**手机丢失，用户使用预先保存的一次性恢复码继续登录**

- 入口：认证器选择页 → Recovery Authentication Code。
- 前提：Realm 提供恢复码验证步骤，用户已提前完成 [31 生成并保存恢复码](31-enroll-recovery.md)。
- 结果：本次备用验证完成，已使用的码不能重放。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    B->>K: 登录时完成前置认证
    K-->>B: 展示可用的验证方式
    U->>B: 选择恢复码
    B->>K: 提交当前执行项选择
    K->>S: 查找该用户的恢复码凭据及进度
    K-->>B: 提示使用指定的恢复码
    U->>B: 从离线备份获取并输入
    B->>K: POST 登录 action
    K->>S: 校验输入并更新凭据使用状态
    alt 当前码有效
        K-->>B: 继续后续流程，必要时提示重新登记
    else 无效或已使用
        K-->>B: 拒绝该次验证，按策略处理重试
    end
```

## 关键判断与应用处理

恢复码是备用认证因素，不是密码重置邮件中的链接。
应以页面指定的恢复码次序为准，不应将恢复码提交给业务后端。
登录后引导重新登记可用的验证器并处理丢失设备。

## 源码与验证

- [RecoveryAuthnCodesFormAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/RecoveryAuthnCodesFormAuthenticator.java#L43) 与 [RecoveryAuthnCodesFormAuthenticator.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/RecoveryAuthnCodesFormAuthenticator.java#L48)。
- [RecoveryAuthnCodesAuthenticatorTest.test05AuthenticateRecoveryAuthnCodes()](../../tests/base/src/test/java/org/keycloak/tests/forms/RecoveryAuthnCodesAuthenticatorTest.java#L295) 和 [RecoveryAuthnCodesAuthenticatorTest.test06AuthenticateRecoveryAuthnCodesSimultaneous()](../../tests/base/src/test/java/org/keycloak/tests/forms/RecoveryAuthnCodesAuthenticatorTest.java#L318)。

验收：在隔离用户上观察剩余凭据变化和重复使用的拒绝行为，日志只记录执行结果，不保存恢复码内容。
