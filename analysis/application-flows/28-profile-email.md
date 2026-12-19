# 28｜修改个人资料与更换邮箱

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用让用户维护姓名或申请修改邮箱，何时才能使用新值？**

- 入口：`kc_action=UPDATE_PROFILE` 或 `UPDATE_EMAIL`。
- 前提：使用 OIDC AIA，目标动作已启用，字段允许用户编辑，更换邮箱需要满足相应功能及邮件配置。
- 结果：按 User Profile 与邮箱确认策略完成变更。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    participant M as 邮箱
    U->>B: 选择编辑资料或更换邮箱
    W-->>B: 发起与操作对应的 OIDC AIA
    B->>K: GET O/auth，携带 kc_action
    K->>S: 核对当前用户、认证年龄及字段权限
    K-->>B: 返回允许编辑的资料表单
    B->>K: POST L/required-action
    K->>K: 校验字段、格式和重复值
    alt 普通资料或无须额外确认
        K->>S: 写入允许变更的属性
    else 新邮箱需要验证
        K->>S: 保存待确认状态
        K->>M: 向新邮箱发送确认链接
        M-->>U: 收到邮件
        U->>B: 打开邮件
        B->>K: GET L/action-token
        K->>S: 核对令牌及当前账号，再应用变更
    end
    K-->>B: 继续原授权流程或返回信息页
    B->>W: 若有回调，应用核对结果后重新读取资料
```

## 关键判断与应用处理

两种动作是各自独立的请求，修改邮箱不等同于验证旧邮箱。
待确认邮箱可能尚未生效，已有 JWT 的内容不会原地变化。
业务系统需要重新读取受信声明，用户的可编辑字段不能直接决定管理权限。

## 源码与验证

- [UpdateProfile.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateProfile.java#L69)、[UpdateEmail.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateEmail.java#L189) 和 [UpdateEmailActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/updateemail/UpdateEmailActionTokenHandler.java#L59)。
- 参考 [AppInitiatedActionUpdateProfileTest.updateProfile()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionUpdateProfileTest.java#L84) 与 [AppInitiatedActionUpdateEmailWithVerificationTest.updateEmail()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionUpdateEmailWithVerificationTest.java#L114)。

验收：比较只读字段、合法更新、待确认和重复邮箱，检查变更是否已实际持久化，而非只看前端提示。
