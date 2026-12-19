# 27｜已登录用户主动改密

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户从业务应用的安全设置进入 Keycloak 修改密码**

- 入口：`O/auth` + `kc_action=UPDATE_PASSWORD`。
- 前提：允许 UPDATE_PASSWORD，用户存储支持修改，应用创建新的授权事务。
- 结果：凭据提供商确认修改，应用处理动作结果。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>B: 在应用点击修改密码
    B->>W: 请求新的动作事务
    W-->>B: 重定向 O/auth，附 UPDATE_PASSWORD 和本次 state
    B->>K: 请求更新密码
    K->>S: 检查用户和认证年龄
    opt 需要主动认证
        K-->>B: 要求重新证明身份
        B->>K: 提交现有验证方式
    end
    K-->>B: 提供 login-update-password.ftl
    alt 用户取消可选操作
        B->>K: 取消本次动作
        K-->>B: 返回取消状态，原密码不改变
    else 正常提交
        B->>K: POST L/required-action，仅提交给 Keycloak
        K->>S: 验证策略并更新本地或联邦凭据
        K-->>B: 成功则继续回调，失败则留在操作页
    end
    B->>W: 若收到回调则核对关联与动作结果
```

## 关键判断与应用处理

即使已有 SSO 也可能按最大认证年龄重新验证，用户不记得原密码时看 [24 忘记密码与恢复登录凭据](24-forgot-password.md)。
由管理员强制的临时密码变更属于 [26 登录中的强制操作、条款与资料校验](26-required-actions.md)，取消行为不同。
是否终止其他会话要按实际选择和策略核实。

## 源码与验证

- [OIDCLoginProtocol.isReAuthRequiredForKcAction()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L558)、[UpdatePassword.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdatePassword.java#L105) 和 [AuthenticationManager.setKcActionStatus()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1830)。
- 参考 [AppInitiatedActionResetPasswordTest.resetPasswordRequiresReAuth()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionResetPasswordTest.java#L220) 与 [RequiredActionResetPasswordTest.tempPassword()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/RequiredActionResetPasswordTest.java#L102)。

验收：测试成功、取消、策略不满足和只读来源，确认业务应用既没有收到新密码也没有把取消当成功。
