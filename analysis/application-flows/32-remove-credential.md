# 32｜移除已登记凭据

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**更换设备后只删除旧 OTP 或安全密钥，保留其他登录方式**

- 入口：`kc_action=delete_credential:{credentialId}`。
- 前提：已有可用的替代验证方式，用户有权管理目标凭据，优先使用账户控制台发起。
- 结果：指定凭据删除，或明确取消与拒绝。

## 背景介绍

同一账号可能登记了多部手机或多把安全密钥，淘汰其中一件设备时不应影响其他仍在使用的凭据。
账户页面要先让用户辨认具体设备，再将所选凭据的标识交给删除动作处理。

## 使用场景

- **归还旧手机**：员工已经完成[新手机登记](29-enroll-totp.md)，按设备标签选中旧手机的 OTP 记录，删除后核实新手机仍能完成验证。
- **遗失一把安全密钥**：用户用备用方式进入账户中心，移除遗失的密钥，并另外检查近期会话；如果没有任何可用验证方式，应先完成身份恢复。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1)；[KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) | `delete_credential:{id}` 是参数化的产品动作，凭据 ID 不是 OIDC 的用户 `sub` |
| 7、9、12、13、15 | [KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) | 本域核对当前身份和目标凭据并处理确认或取消；删除凭据不等于撤销 OAuth 令牌 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant AP as 应用
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>AP: 选择要移除的旧设备
    AP->>B: 请求参数化删除动作
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>kc_action=delete_credential:{credentialId}<br/>〔OIDC Core · KC〕
    K->>S: 检查身份与操作要求，解析目标凭据类型
    alt 不存在或不允许移除
        K-->>B: 返回失败，不删除其他凭据
    else 允许继续
        opt 需要再次验证已有因素
            K-->>B: 显示验证页
            B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>完成所需的再次验证<br/>〔KC〕
        end
        K-->>B: 302 至删除动作
        B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>使用服务端生成的动作地址<br/>〔KC〕
        K-->>B: 200 delete-credential.ftl
        U->>B: 确认或取消
        B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>确认或取消本次操作<br/>〔KC〕
        K->>S: DeleteCredentialAction.processAction()<br/>确认并通过检查后才移除目标凭据<br/>〔KC〕
        K-->>B: 返回相应动作结果
        B->>AP: GET /callback（应用示例）<br/>核对操作结果，再刷新凭据列表<br/>〔KC〕
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.performActionOnParameters()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L475) |
| 7 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |
| 9 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [DeleteCredentialAction.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/DeleteCredentialAction.java#L110) |
| 12 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [DeleteCredentialAction.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/DeleteCredentialAction.java#L146) |

## 关键判断与应用处理

参数是用户具体凭据的 ID，不是 `otp` 等类型名称。
页面可能要求已有的强认证，即使在同一 SSO 会话中。
删除凭据不等于删除账号或结束所有历史会话。

## 源码与验证

- [DeleteCredentialAction.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/DeleteCredentialAction.java#L110) 和 [DeleteCredentialAction.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/DeleteCredentialAction.java#L146)。
- 参考 [AppInitiatedActionDeleteCredentialTest.removeOtpSuccess()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionDeleteCredentialTest.java#L111)、[AppInitiatedActionDeleteCredentialTest.removeOtpCancel()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionDeleteCredentialTest.java#L147) 与 [AppInitiatedActionDeleteCredentialTest.removePasswordShouldFail()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionDeleteCredentialTest.java#L168)。

验收：测试目标凭据消失、其他凭据保留和取消不删除，另确认应用没有把普通密码重置错当作此动作。
