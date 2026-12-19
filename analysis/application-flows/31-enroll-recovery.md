# 31｜生成并保存恢复码

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户为认证器丢失提前准备备用登录方式**

- 入口：`kc_action=CONFIGURE_RECOVERY_AUTHN_CODES` 或服务端必需动作。
- 前提：Realm 已启用恢复码功能与对应的登记动作，Browser Flow 也应提供使用恢复码的入口。
- 结果：用户确认后建立恢复码凭据。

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
    B->>K: 开始或恢复登录
    K->>S: 检查动作要求与当前身份
    K-->>B: 显示恢复码和确认说明
    U->>B: 保存到个人安全位置后确认
    B->>K: POST 当前动作表单
    K->>K: 对照认证会话内的生成状态
    alt 未通过校验
        K-->>B: 再次展示登记页面
    else 校验通过
        K->>S: 创建恢复码凭据并清理临时材料
        K-->>B: 继续原授权流程
        B->>W: 传递动作状态，不传递恢复码
    end
```

## 关键判断与应用处理

确认前页面展示的材料与服务端待保存状态必须一致。
应用只接收动作结果，不能收集或保存用户的恢复码。
登记完成后如何使用见 [13 使用恢复码替代第二因素](13-recovery-code.md)。

## 源码与验证

- [RecoveryAuthnCodesAction.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/RecoveryAuthnCodesAction.java#L104) → [RecoveryAuthnCodesAction.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/RecoveryAuthnCodesAction.java#L110)。
- [RecoveryAuthnCodesAuthenticatorTest.test07SetupRecoveryAuthnCodes()](../../tests/base/src/test/java/org/keycloak/tests/forms/RecoveryAuthnCodesAuthenticatorTest.java#L349) 和 [RecoveryAuthnCodesAuthenticatorTest.test05AuthenticateRecoveryAuthnCodes()](../../tests/base/src/test/java/org/keycloak/tests/forms/RecoveryAuthnCodesAuthenticatorTest.java#L295)。

验收：分别确认正常保存、取消、重新登记时的凭据变化，以及恢复码输入是否确实可从登录流程选择。
