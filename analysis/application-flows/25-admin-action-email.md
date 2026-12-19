# 25｜受权应用发送初始化或必需操作邮件

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**后台开户后邀请用户设置初始密码、补资料或验证邮箱**

- 入口：管理 API 的 `execute-actions-email` 或 `send-verify-email`。
- 前提：只有受权管理后端可调用，已验证用户来源、SMTP 设置和可选客户端回跳地址。
- 结果：用户实际完成指定操作，邮件请求本身不签发用户令牌。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant G as 管理服务
    participant K as Keycloak
    participant S as 会话与用户存储
    participant M as 邮箱
    participant U as 用户
    participant B as 浏览器
    G->>K: PUT /admin/realms/{realm}/users/{id}/execute-actions-email，提交动作列表
    K->>S: 检查管理权限、用户、动作和允许的回跳目标
    K->>M: 发送动作邮件
    K-->>G: 返回管理调用结果
    M-->>U: 用户收到一次业务邀请
    U->>B: 打开动作链接
    B->>K: GET L/action-token
    alt 令牌无效或动作不可执行
        K-->>B: 显示错误或过期提示
    else 可执行
        opt 需要确认此次操作
            K-->>B: 展示目标动作列表
            B->>K: 用户确认继续
        end
        loop 剩余待办动作
            K-->>B: 展示当前动作页面
            B->>K: POST L/required-action
            K->>S: 保存成功的变更并推进状态
        end
        K-->>B: 完成页或允许的回跳地址
    end
```

## 关键判断与应用处理

普通 SPA 不应持有管理令牌。
`execute-actions-email` 可安排多项 Required Action，而只发重设密码邮件并不等于邮箱验证。
即使最终回到应用地址，也要通过独立授权事务确认登录态。

## 源码与验证

- [UserResource.executeActionsEmail()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1159) → [ExecuteActionsActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/execactions/ExecuteActionsActionTokenHandler.java#L87)，单独验证入口为 [UserResource.sendVerifyEmail()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1224)。
- 参考 [UserEmailTest.sendExecuteActionsEmailWithoutVerifyEmailDoesNotVerifyEmail()](../../tests/base/src/test/java/org/keycloak/tests/admin/user/UserEmailTest.java#L217) 和 [UserEmailTest.sendExecuteActionsEmailWithVerifyEmailVerifiesEmail()](../../tests/base/src/test/java/org/keycloak/tests/admin/user/UserEmailTest.java#L249)。

验收：对照含与不含 VERIFY_EMAIL 的动作列表，检查用户验证状态、已完成动作及回跳结果。
