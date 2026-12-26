# 35｜AIA 通用分派、取消与失败

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用要求完成一个指定动作，怎样判断登录成功和动作成功是否相同？**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` + `kc_action={动作名}`。
- 前提：仅 OIDC，必须检查目标动作是否启用并支持应用主动发起，普通强制动作另看 [26 登录中的强制操作、条款与资料校验](26-required-actions.md)。
- 结果：按独立的协议结果与动作状态作决定。

## 背景介绍

安全设置页往往有改密、换邮箱、添加认证器等多个按钮，它们可以共用一套应用发起动作（AIA）的跳转与结果处理逻辑。
应用要记住用户原本选择了哪一项，并在返回后分别核对登录是否成功、所选操作是否完成，再更新对应界面。

## 使用场景

- **共用安全设置入口**：门户从同一个组件发起[修改密码](27-change-password.md)或[登记安全密钥](30-enroll-webauthn.md)，用户取消后只恢复对应按钮，不显示“设置成功”。
- **接入不同客户的 Realm**：同一套 SaaS 前端面对不同的动作开关和权限策略，未获支持的动作应给出替代入口，不能因仍收到了登录回调就认定已经执行。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1)；[KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) | OIDC 提供授权请求外层，`kc_action` 和冒号后的动作参数均为 Keycloak 扩展 |
| 7、11、12、14 | [KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) | `required-action` 表单与 `kc_action_status` 是产品协议；不能把 OIDC 认证成功当作已完成动作 |
| 15 | 应用规则 | 应用应把授权事务结果与目标动作的实际结果分开核实 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant AP as 应用
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>AP: 点击账户安全操作
    AP->>B: 构造新的授权请求和动作参数
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>kc_action={动作名} 或 {动作名}:{参数}<br/>〔OIDC Core · KC〕
    K->>S: AuthorizationEndpoint.performActionOnParameters()<br/>拆分动作与参数，保存在认证会话的客户端 Note
    K->>K: AuthenticationManager.nextRequiredAction()<br/>确定适用动作
    opt 有待处理动作
        K-->>B: 302 转到动作页
        B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>按 execution 选取提供商<br/>〔KC〕
    end
    alt 禁用、不支持或动作无法解析
        K-->>B: 按动作和强制策略返回错误状态或终止
    else 允许调用
        K-->>B: AuthenticationManager.executeAction()<br/>调用提供商的 requiredActionChallenge
        U->>B: 完成或取消
        B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>提交当前动作或取消<br/>〔KC〕
        K->>S: AuthenticationManager.setKcActionStatus()<br/>记录动作结果并继续未完成的强制步骤<br/>〔KC〕
        K-->>B: 回到已校验的回调或显示专用结果页
    end
    opt 应用收到了回调
        B->>AP: GET /callback（应用示例）<br/>检查 state、错误和 kc_action_status<br/>〔KC〕
        AP->>AP: 检查事务和协议错误，再核验动作的实际结果<br/>〔应用〕
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.performActionOnParameters()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L475) |
| 7 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [AuthenticationManager.executeAction()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1420) |
| 11 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [LoginActionsService.processRequireAction()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1211) |

图中其他断点：

- 第 5 步：[AuthenticationManager.nextRequiredAction()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1225)。

## 关键判断与应用处理

带参数的动作还要满足特定提供商的参数约束。
`kc_action_status` 可出现 `success`、`cancelled`、`error`，字段也可能缺失，缺失不等于成功。
不能只依赖浏览器回调参数实施强制 MFA 或高风险授权，须核验真实状态与令牌声明。

## 源码与验证

- [AuthorizationEndpoint.performActionOnParameters()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L475) → [AuthenticationManager.executeAction()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1420) → [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [AuthenticationManager.setKcActionStatus()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1830)。
- 参考 [AppInitiatedActionTest.executeDisabledAction()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionTest.java#L102) 与 [AppInitiatedActionTest.executeActionWithTermsAndConditionsUnsupportedAIA()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionTest.java#L123)。

验收：分别覆盖禁用、不支持、未知、可选取消、同时被服务端强制五种路径，检查应用未把“拿到 code”当成“已完成指定动作”。
