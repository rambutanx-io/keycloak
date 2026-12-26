# 25｜受权应用发送初始化或必需操作邮件

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**后台开户后邀请用户设置初始密码、补资料或验证邮箱**

- 入口：管理 API 的 `execute-actions-email` 或 `send-verify-email`。
- 前提：只有受权管理后端可调用，已验证用户来源、SMTP 设置和可选客户端回跳地址。
- 结果：用户实际完成指定操作，邮件请求本身不签发用户令牌。

## 背景介绍

批量开户时，管理系统知道账号属于谁，却不应代替员工选择密码或确认其邮箱。
管理后端可以为已有账号安排需要本人完成的动作，让收件人通过有期限的邮件链接逐项处理。

## 使用场景

- **入职前初始化**：HR 系统完成[员工开户](80-managed-onboarding.md)后安排设置密码和补充资料，入职看板把“已发信”和“员工已完成初始化”分别记录。
- **补做邮箱确认**：支持人员核实账号归属后，为已有账号重发验证邮件；若只需证明能够收件，就不应顺带要求用户重设密码。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1、2、8、11、12 | [KC · 动作邮件](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1159) | 两种邮件请求都属于受权 Admin REST 操作，验证链接由 Keycloak 的 Action Token 处理器解释 |
| 14、16 | [KC · 必需动作](../../docs/guides/server-admin/partials/managing-users/con-required-actions.adoc) | 由当前认证会话依次调度待办动作，邮件发送成功不表示用户已完成登录 |
| 1、2 | 对照：[RFC 7644 · SCIM Protocol](../standards/rfc-7644.md) [§3.3](https://www.rfc-editor.org/rfc/rfc7644.html#section-3.3) | SCIM 创建资源与调用 Keycloak 的邮件接口是不同操作 |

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
    alt 发送初始化动作列表
        G->>K: PUT /admin/realms/{realm}/users/{user-id}/execute-actions-email<br/>UserResource.executeActionsEmail()<br/>提交所需动作 ID 列表<br/>〔KC〕
    else 只发送邮箱验证
        G->>K: PUT /admin/realms/{realm}/users/{user-id}/send-verify-email<br/>UserResource.sendVerifyEmail()<br/>使用专用验证入口<br/>〔KC〕
    end
    K->>S: 检查管理权限、用户、动作和允许的回跳目标
    K->>M: 发送动作邮件
    K-->>G: 返回管理调用结果
    M-->>U: 用户收到一次业务邀请
    U->>B: 打开动作链接
    B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>按 key 类型选择令牌处理器<br/>〔KC〕
    alt 令牌无效或动作不可执行
        K-->>B: 显示错误或过期提示
    else 可执行
        opt 需要确认此次操作
            K-->>B: 根据邮件用途展示确认页
            alt 初始化动作列表
                B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>确认执行，沿用页面给出的 actionUri<br/>〔KC〕
            else 仅验证邮箱
                B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>确认邮件地址<br/>〔KC〕
            end
        end
        loop 剩余待办动作
            opt 服务器要求浏览器跳转
                K-->>B: 302 指向下一项动作
                B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>携带当前 execution<br/>〔KC〕
            end
            K-->>B: AuthenticationManager.executeAction()<br/>展示当前动作页面
            B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>提交当前表单的 execution 与 session_code<br/>〔KC〕
            K->>S: 保存成功的变更并推进状态
        end
        K-->>B: 完成页或允许的回跳地址
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1 | `PUT /admin/realms/{realm}/users/{user-id}/execute-actions-email` | [UserResource.executeActionsEmail()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1159) |
| 2 | `PUT /admin/realms/{realm}/users/{user-id}/send-verify-email` | [UserResource.sendVerifyEmail()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1224) |
| 8 | `GET /realms/{realm}/login-actions/action-token` | [LoginActionsService.executeActionToken()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L549) → [LoginActionsService.handleActionToken()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L571) |
| 11 | `GET /realms/{realm}/login-actions/action-token` | [LoginActionsService.executeActionToken()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L549) → [ExecuteActionsActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/execactions/ExecuteActionsActionTokenHandler.java#L87) |
| 12 | `GET /realms/{realm}/login-actions/action-token` | [LoginActionsService.executeActionToken()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L549) → [VerifyEmailActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/verifyemail/VerifyEmailActionTokenHandler.java#L82) |
| 14 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [AuthenticationManager.nextActionAfterAuthentication()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1111) |
| 16 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [LoginActionsService.processRequireAction()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1211) |

图中其他断点：

- 第 15 步：[AuthenticationManager.executeAction()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1420)。

## 关键判断与应用处理

普通 SPA 不应持有管理令牌。
`execute-actions-email` 可安排多项 Required Action，而只发重设密码邮件并不等于邮箱验证。
即使最终回到应用地址，也要通过独立授权事务确认登录态。

## 源码与验证

- [UserResource.executeActionsEmail()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1159) → [ExecuteActionsActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/execactions/ExecuteActionsActionTokenHandler.java#L87)，单独验证入口为 [UserResource.sendVerifyEmail()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1224)。
- 参考 [UserEmailTest.sendExecuteActionsEmailWithoutVerifyEmailDoesNotVerifyEmail()](../../tests/base/src/test/java/org/keycloak/tests/admin/user/UserEmailTest.java#L217) 和 [UserEmailTest.sendExecuteActionsEmailWithVerifyEmailVerifiesEmail()](../../tests/base/src/test/java/org/keycloak/tests/admin/user/UserEmailTest.java#L249)。

验收：对照含与不含 VERIFY_EMAIL 的动作列表，检查用户验证状态、已完成动作及回跳结果。
