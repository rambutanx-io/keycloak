# 23｜注册后验证邮箱与主动重发

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户刚注册或应用要求确认当前邮箱所有权**

- 入口：注册必需动作或 `kc_action=VERIFY_EMAIL`。
- 前提：用户有可用邮箱，已配置验证动作和 SMTP，AIA 本身只适用于 OIDC。
- 结果：目标邮箱验证状态更新，后续流程按原会话决定。

## 背景介绍

用户在表单中填了邮箱，只能说明他提供了这个地址，还不能证明他可以收取发往该地址的邮件。
需要依赖邮箱发送账单或恢复账号的应用，应区分地址已填写、邮件已投递和当前地址已验证这三种状态。

## 使用场景

- **首次注册确认**：客户创建账号后，Keycloak 按要求向登记邮箱发信，用户打开有效链接完成验证，商城再根据可信的验证状态决定是否开放邮件通知。
- **错过验证邮件**：已登录用户在个人设置中看到“邮箱未验证”，可从应用发起验证并按页面提示重新发送；若地址本身填错，应先[申请更换邮箱](28-profile-email.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1、6、8、12、15 | [KC · 验证邮件](../../services/src/main/java/org/keycloak/authentication/requiredactions/VerifyEmail.java#L98) | 注册校验、重发、冷却与邮件动作链接是产品实现，邮件里的 `key` 不是授权码 |
| 2 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1)；[KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) | 应用使用 OIDC 授权请求承载 Keycloak 自有的 `kc_action=VERIFY_EMAIL` |
| 16 | 对照：[OIDC Core 1.0](../standards/oidc-core.md) [§5.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.5.1) | 若后续向应用输出 `email_verified`，该声明的语义有标准定义，如何发信和核验并无标准端点 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant M as 邮箱
    alt 注册流程中自动触发
        B->>K: POST /realms/{realm}/login-actions/registration<br/>LoginActionsService.processRegister()<br/>注册提交后检查验证要求<br/>〔KC〕
    else 由应用主动请求
        B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>kc_action=VERIFY_EMAIL<br/>〔OIDC Core · KC〕
    end
    K->>S: VerifyEmail.evaluateTriggers()<br/>检查邮箱与动作状态
    alt 已验证或无需执行
        K-->>B: 按当前会话继续或提示重新进入
    else 仍需验证
        K-->>B: 302 转入邮箱验证动作
        B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=VERIFY_EMAIL<br/>〔KC〕
        opt 需要用户主动发信
            K-->>B: 显示验证页与发送操作
            B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>按 AIA 页面操作发信或重发<br/>〔KC〕
        end
        K->>M: VerifyEmail.sendVerifyEmail()<br/>通过邮件提供商投递带时限的验证链接
        M-->>U: 收到邮件
        U->>B: 打开链接
        B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>使用邮件链接中的 key<br/>〔KC〕
        K->>K: VerifyEmailActionTokenHandler.handleToken()<br/>核对用途、用户与目标邮箱
        opt 新认证会话需确认
            K-->>B: 显示确认页
            B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>跟随确认页提供的新 actionUri<br/>〔KC〕
        end
        K->>S: 成功时更新验证状态并移除对应待办
        K-->>B: 恢复认证或显示结果，失效时提示重新申请
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1 | `POST /realms/{realm}/login-actions/registration` | [LoginActionsService.processRegister()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L806) → [RegistrationUserCreation.success()](../../services/src/main/java/org/keycloak/authentication/forms/RegistrationUserCreation.java#L138) |
| 2 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) |
| 6 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [VerifyEmail.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/VerifyEmail.java#L98) |
| 8 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [VerifyEmail.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/VerifyEmail.java#L156) |
| 12、15 | `GET /realms/{realm}/login-actions/action-token` | [LoginActionsService.executeActionToken()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L549) → [VerifyEmailActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/verifyemail/VerifyEmailActionTokenHandler.java#L82) |

图中其他断点：

- 第 3 步：[VerifyEmail.evaluateTriggers()](../../services/src/main/java/org/keycloak/authentication/requiredactions/VerifyEmail.java#L76)。
- 第 9 步：[VerifyEmail.sendVerifyEmail()](../../services/src/main/java/org/keycloak/authentication/requiredactions/VerifyEmail.java#L224)。

## 关键判断与应用处理

注册触发的验证可以自动发送邮件，AIA 首次挑战可先显示发送页面，重发受冷却控制。
新浏览器打开动作链接可能需要再次确认，完成验证不自动给原应用建立登录。
点击链接不是在 `/token` 兑换授权码。

## 源码与验证

- [VerifyEmail.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/VerifyEmail.java#L98) → [LoginActionsService.executeActionToken()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L549) → [VerifyEmailActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/verifyemail/VerifyEmailActionTokenHandler.java#L82)。
- 参考 [RegisterWithEmailVerificationTest.registerUserSuccessWithEmailVerification()](../../tests/base/src/test/java/org/keycloak/tests/forms/RegisterWithEmailVerificationTest.java#L131)、[RequiredActionEmailVerificationTest.verifyEmailRegisterWithSecondBrowser()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/RequiredActionEmailVerificationTest.java#L269) 和 [AppInitiatedActionVerifyEmailTest.sendVerifyEmail()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionVerifyEmailTest.java#L66)。

验收：核对同浏览器和第二浏览器两种情况，验证 `emailVerified` 和待办动作状态，而不是仅看邮件投递成功。
