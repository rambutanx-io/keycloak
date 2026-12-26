# 27｜已登录用户主动改密

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户从业务应用的安全设置进入 Keycloak 修改密码**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` + `kc_action=UPDATE_PASSWORD`。
- 前提：允许 UPDATE_PASSWORD，用户存储支持修改，应用创建新的授权事务。
- 结果：凭据提供商确认修改，应用处理动作结果。

## 背景介绍

用户已经能登录业务系统，想更换统一账号的密码，但业务系统本身并不管理那份密码。
应用可以从安全设置发起指定动作，由 Keycloak 根据当前认证状态和实际凭据来源处理验证及更新。

## 使用场景

- **主动维护密码**：员工从报销系统点击“修改密码”，在身份系统中完成验证和设密，再回到安全设置；其他使用这份身份的应用无需各自修改密码。
- **在共享电脑使用过账号**：用户回到可信设备后主动改密，并另行检查和[结束不再信任的会话](46-session-end.md)，避免把密码更新误当成所有终端已经退出。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 4 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1)；[KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) | 应用从授权端点发起认证，`kc_action=UPDATE_PASSWORD` 属于 Keycloak 扩展 |
| 7、9、11、13、14 | [KC · 密码更新](../../docs/guides/server-admin/partials/authentication/password-policies.adoc) | 重新验证、取消和写入新凭据受本域流程与密码策略控制，不是 OAuth 密码授权 |
| 16 | [KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) | 回调中的 `kc_action_status` 是应用动作结果，不是 OIDC 身份声明 |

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
    B->>W: GET /settings/password（应用示例），开始新事务
    W-->>B: 302 到授权端点，附本次 state
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>kc_action=UPDATE_PASSWORD<br/>〔OIDC Core · KC〕
    K->>S: OIDCLoginProtocol.isReAuthRequiredForKcAction()<br/>有 SSO 时仍需检查认证年龄
    opt 需要主动认证
        K-->>B: 要求重新证明身份
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交已有认证方式<br/>〔KC〕
    end
    K-->>B: 302 到必需动作
    B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=UPDATE_PASSWORD<br/>〔KC〕
    K-->>B: 200 login-update-password.ftl
    alt 用户取消可选操作
        B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>取消本次可选动作<br/>〔KC〕
        K-->>B: AuthenticationManager.setKcActionStatus()<br/>返回 cancelled，原密码未改变
    else 正常提交
        B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>提交新密码，仅发送给 Keycloak<br/>〔KC〕
        K->>S: UpdatePassword.processAction()<br/>验证策略并委托凭据管理器写入<br/>〔KC〕
        K-->>B: 成功则继续回调，失败则留在操作页
    end
    B->>W: 若收到回调，GET /callback（应用示例）<br/>核对 state 与 kc_action_status<br/>〔KC〕
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 4 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [OIDCLoginProtocol.isReAuthRequiredForKcAction()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L558) |
| 7 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |
| 9 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [UpdatePassword.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdatePassword.java#L97) |
| 11 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [LoginActionsService.isCancelAppInitiatedAction()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1311) |
| 13 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [UpdatePassword.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdatePassword.java#L105) |

## 关键判断与应用处理

即使已有 SSO 也可能按最大认证年龄重新验证，用户不记得原密码时看 [24 忘记密码与恢复登录凭据](24-forgot-password.md)。
由管理员强制的临时密码变更属于 [26 登录中的强制操作、条款与资料校验](26-required-actions.md)，取消行为不同。
是否终止其他会话要按实际选择和策略核实。

## 源码与验证

- [OIDCLoginProtocol.isReAuthRequiredForKcAction()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L558)、[UpdatePassword.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdatePassword.java#L105) 和 [AuthenticationManager.setKcActionStatus()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1830)。
- 参考 [AppInitiatedActionResetPasswordTest.resetPasswordRequiresReAuth()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionResetPasswordTest.java#L220) 与 [RequiredActionResetPasswordTest.tempPassword()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/RequiredActionResetPasswordTest.java#L102)。

验收：测试成功、取消、策略不满足和只读来源，确认业务应用既没有收到新密码也没有把取消当成功。
