# 34｜用户主动删除账号

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户申请永久删除当前 Realm 账号，而不是退出登录**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` + `kc_action=delete_account`。
- 前提：已显式启用删除动作，用户拥有 account 客户端所需角色，业务方已评估外部存储影响。
- 结果：删除成功显示结果页，或取消及明确拒绝。

## 背景介绍

“删除账号”要处理的是当前身份记录本身，影响范围可能覆盖共享该 Realm 的多个应用。
业务方需要先说明哪些服务会失去登录入口、哪些历史记录仍需保留，再让用户本人确认不可逆的操作。

## 使用场景

- **个人用户关闭平台账号**：用户不再使用整个平台，从隐私设置发起删除，重新验证身份后确认，应用按自己的规则处理未结订单和留存记录。
- **试用结束后的选择**：试用者若只想取消某个产品的授权，可以[断开该应用](42-revoke-consent.md)；只有确认其他共用身份的服务也不再需要这个账号时，才进入删除流程。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1)；[KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) | `kc_action=delete_account` 使用 OIDC 授权入口，不是标准注销请求 |
| 5、7、12、13、14 | [KC · 删除账号](../../docs/guides/server-admin/partials/managing-users/proc-allow-user-to-delete-account.adoc) | 重新认证、删除权限、确认页与账号删除是产品行为；成功可能只显示信息页 |
| 13 | 对照：[RFC 7644 · SCIM Protocol](../standards/rfc-7644.md) [§3.6](https://www.rfc-editor.org/rfc/rfc7644.html#section-3.6) | SCIM 资源删除是独立的供应接口，不是此处的用户自助删除流程 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant AP as 应用
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>AP: 选择删除账号并查看影响范围
    AP->>B: 生成独立的删除动作授权事务
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>kc_action=delete_account<br/>〔OIDC Core · KC〕
    K-->>B: 要求用户重新主动认证
    B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>完成主动认证<br/>〔KC〕
    K-->>B: 302 引导进入删除动作
    B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=delete_account<br/>〔KC〕
    K->>S: DeleteAccount.clientHasDeleteAccountRole()<br/>核对当前用户与删除权限
    alt 权限不满足
        K-->>B: 显示不可删除提示
    else 可执行
        K-->>B: 显示 delete-account-confirm.ftl
        U->>B: 明确确认或取消
        B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>确认或取消本次动作<br/>〔KC〕
        alt 确认且存储删除成功
            K->>S: DeleteAccount.processAction()<br/>删除用户并清理本次认证会话<br/>〔KC〕
            K-->>B: 200 info.ftl 显示已删除，不自动发放新授权码<br/>〔KC〕
        else 取消或存储拒绝删除
            K-->>B: 提示失败或取消，不宣称删除成功
        end
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [OIDCLoginProtocol.isReAuthRequiredForKcAction()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L558) |
| 5 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |
| 7 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [DeleteAccount.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/DeleteAccount.java#L71) |
| 12 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [DeleteAccount.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/DeleteAccount.java#L82) |

## 关键判断与应用处理

当前实现要求主动重新认证，不能只凭 SSO Cookie 删除。
成功分支移除认证会话并展示信息页，不要把收到新的授权码当成完成条件。
外部目录数据、业务订单和留存记录如何处理需要单独定义。

## 源码与验证

- [DeleteAccount.clientHasDeleteAccountRole()](../../services/src/main/java/org/keycloak/authentication/requiredactions/DeleteAccount.java#L145) → [DeleteAccount.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/DeleteAccount.java#L82) → [DeleteAccount.removeAuthenticationSession()](../../services/src/main/java/org/keycloak/authentication/requiredactions/DeleteAccount.java#L194)。
- 参考 [DeleteAccountActionTest.deleteAccountActionSucceeds()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/DeleteAccountActionTest.java#L64) 与 [DeleteAccountActionTest.deleteAccountFailsWithoutRoleFails()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/DeleteAccountActionTest.java#L119)。

验收：仅使用可丢弃测试用户验证，确认缺少角色时被拒绝，成功后不能用原账号重新完成本地登录。
