# 26｜登录中的强制操作、条款与资料校验

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**密码已通过，为什么应用还收不到回调？**

- 入口：登录后由 Realm、用户或认证会话触发，`/realms/{realm}/login-actions/required-action`。
- 前提：管理员定义启用的动作、优先级和用户资料规则，或在账号上直接要求某项操作。
- 结果：待办条件满足后才继续授权。

## 背景介绍

身份验证通过后，账号可能仍不满足本域的使用条件，例如还在使用临时密码，或者新政策要求补齐个人资料。
Keycloak 可以把这类要求放在登录完成之前统一执行，避免每个接入应用分别维护一份强制步骤清单。

## 使用场景

- **新员工首次登录**：管理员发放临时密码，员工第一次验证成功后必须设置自己的密码，办完其他待办才进入工作台。
- **新版条款生效**：平台按策略要求既有用户在下次登录时确认新条款，拒绝时不能按正常登录放行；如果询问的是能否把邮箱提供给第三方，则看[访问同意](09-consent.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、14、15 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2)；[RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2) | 应用请求身份并等待授权结果，强制动作完成之前不保证收到授权码 |
| 4、7、10、12 | [KC · 必需动作](../../docs/guides/server-admin/partials/managing-users/con-required-actions.adoc) | 如何排序、提交和清理更新密码、条款或资料待办由 Keycloak 决定 |
| 8 | 对照：[OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.4](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.4) | 接受服务条款不同于同意应用获得数据，后者见 [第 09 篇](09-consent.md) |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    W-->>B: 302 到正常授权入口
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>本图以本地表单登录为例<br/>〔OIDC Core · RFC 6749〕
    K-->>B: 显示登录页
    B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>完成浏览器认证<br/>〔KC〕
    K->>S: AuthenticationManager.nextRequiredAction()<br/>评估用户、会话和动作触发条件
    K-->>B: 首项待办触发 302
    B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>使用服务端指定的 execution<br/>〔KC〕
    loop 仍有优先执行的动作
        K-->>B: AuthenticationManager.executeAction()<br/>展示条款、资料或密码表单
        U->>B: 接受、提交或拒绝
        B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>提交当前动作<br/>〔KC〕
        K->>K: SessionCodeChecks.verifyRequiredAction()<br/>检查当前动作是否匹配
        alt 动作完成
            K->>S: 保存变更并清理对应待办<br/>〔KC〕
        else 校验失败
            K-->>B: 展示当前动作的新挑战
        end
    end
    alt 全部要求满足
        K-->>B: OIDCLoginProtocol.authenticated()<br/>完成其他授权要求后返回 code<br/>〔OIDC Core · RFC 6749〕
        B->>W: GET /callback（应用示例），核对事务<br/>〔OIDC Core · RFC 6749〕
    else 用户拒绝或流程终止
        K-->>B: 返回协议错误或终止页，不发成功结果
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) |
| 4 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationComplete()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1281) → [AuthenticationManager.nextRequiredAction()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1225) |
| 7 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [AuthenticationManager.nextActionAfterAuthentication()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1111) |
| 10 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [LoginActionsService.processRequireAction()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1211) |

图中其他断点：

- 第 8 步：[AuthenticationManager.executeAction()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1420)。
- 第 11 步：[SessionCodeChecks.verifyRequiredAction()](../../services/src/main/java/org/keycloak/services/resources/SessionCodeChecks.java#L405)。
- 第 14 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。

## 关键判断与应用处理

服务端强制动作不能用可取消的应用请求代替。
`VERIFY_PROFILE` 是按规则检查资料，`UPDATE_PROFILE` 是明确修改资料。
使用条款同意不是 OAuth 数据访问同意，后者见 [09 首次授权、增量授权与用户拒绝](09-consent.md)。

## 源码与验证

- [AuthenticationProcessor.authenticationComplete()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1281) → [AuthenticationManager.nextRequiredAction()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1225) → [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191)。
- [VerifyUserProfile.evaluateTriggers()](../../services/src/main/java/org/keycloak/authentication/requiredactions/VerifyUserProfile.java#L58) 检查资料，[TermsAndConditions.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/TermsAndConditions.java#L78) 处理条款，参考 [TermsAndConditionsTest.termsDeclined()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/TermsAndConditionsTest.java#L121) 和 [RequiredActionResetPasswordTest.tempPassword()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/RequiredActionResetPasswordTest.java#L102)。

验收：为测试账号设置临时密码及必填资料，核对全部完成前没有业务回调，拒绝条款时授权不被视为成功。
