# 28｜修改个人资料与更换邮箱

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用让用户维护姓名或申请修改邮箱，何时才能使用新值？**

- 入口：`kc_action=UPDATE_PROFILE` 或 `UPDATE_EMAIL`。
- 前提：使用 OIDC AIA，目标动作已启用，字段允许用户编辑，更换邮箱需要满足相应功能及邮件配置。
- 结果：按 User Profile 与邮箱确认策略完成变更。

## 背景介绍

姓名、显示名和联系邮箱可能被多个应用共用，单独修改某个网站的本地副本容易导致不同系统显示不一致。
应用应先识别哪些字段由统一身份系统维护，尤其要把邮箱变更申请与新地址已经生效区分开。

## 使用场景

- **修改统一显示名**：员工希望纠正多个内部应用显示的姓名，从其中一个应用跳到统一资料页，保存后各应用在重新读取声明时显示新值。
- **更换收件邮箱**：顾客填写新邮箱后，商城在确认完成前仍把它标为待验证，不把账单立即发往新地址；若只是验证原地址，使用[邮箱确认](23-verify-email.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 4 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1)；[KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) | `UPDATE_PROFILE` 与 `UPDATE_EMAIL` 是 OIDC 授权请求上携带的两种产品动作 |
| 7、9、10、18、19 | [KC · 更换邮箱](../../docs/guides/server-admin/partials/configuring-realms/update-email-workflow.adoc) | 资料写入和验证新邮箱采用本域的字段权限、表单与一次性邮件链接 |
| 21 | 对照：[OIDC Core 1.0](../standards/oidc-core.md) [§5.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.5.1) | `email`、`email_verified` 等是标准声明，不代表 OIDC 规定了修改这些资料的 API |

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
    B->>W: GET /settings/profile（应用示例）
    W-->>B: 发起与操作对应的 OIDC AIA
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>kc_action=UPDATE_PROFILE 或 UPDATE_EMAIL<br/>〔OIDC Core · KC〕
    K->>S: 核对当前用户、认证年龄及字段权限
    K-->>B: 302 至本次动作入口
    B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>按 execution 选取资料或邮箱表单<br/>〔KC〕
    K-->>B: 返回允许编辑的字段
    alt 修改资料
        B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>execution=UPDATE_PROFILE<br/>〔KC〕
    else 单独修改邮箱
        B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>execution=UPDATE_EMAIL<br/>〔KC〕
    end
    K->>K: 校验字段、格式与唯一性
    alt 普通资料或无须额外确认
        K->>S: 写入允许变更的属性
    else 新邮箱需要验证
        K->>M: UpdateEmail.sendEmailUpdateConfirmation()<br/>向新邮箱投递确认链接
        K->>S: 成功发信后设置待验证状态
        K-->>B: 显示待确认提示
        M-->>U: 收到邮件
        U->>B: 打开邮件
        B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>按邮件中的 key 恢复变更<br/>〔KC〕
        K->>S: UpdateEmailActionTokenHandler.handleToken()<br/>校验当前账号和新旧邮箱，再应用变更<br/>〔KC〕
    end
    K-->>B: 继续原授权流程或返回信息页
    B->>W: 若收到回调，GET /callback（应用示例）<br/>核对后重新读取资料
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 4 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.performActionOnParameters()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L475) |
| 7 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [AuthenticationManager.executeAction()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1420) |
| 9 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [UpdateProfile.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateProfile.java#L69) |
| 10 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [UpdateEmail.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateEmail.java#L189) |
| 18 | `GET /realms/{realm}/login-actions/action-token` | [LoginActionsService.executeActionToken()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L549) → [UpdateEmailActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/updateemail/UpdateEmailActionTokenHandler.java#L59) |

图中其他断点：

- 第 13 步：[UpdateEmail.sendEmailUpdateConfirmation()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateEmail.java#L222)。

## 关键判断与应用处理

两种动作是各自独立的请求，修改邮箱不等同于验证旧邮箱。
待确认邮箱可能尚未生效，已有 JWT 的内容不会原地变化。
业务系统需要重新读取受信声明，用户的可编辑字段不能直接决定管理权限。

## 源码与验证

- [UpdateProfile.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateProfile.java#L69)、[UpdateEmail.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateEmail.java#L189) 和 [UpdateEmailActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/updateemail/UpdateEmailActionTokenHandler.java#L59)。
- 参考 [AppInitiatedActionUpdateProfileTest.updateProfile()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionUpdateProfileTest.java#L84) 与 [AppInitiatedActionUpdateEmailWithVerificationTest.updateEmail()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionUpdateEmailWithVerificationTest.java#L114)。

验收：比较只读字段、合法更新、待确认和重复邮箱，检查变更是否已实际持久化，而非只看前端提示。
