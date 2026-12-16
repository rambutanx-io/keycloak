# 06｜登录表单：从返回页面到继续执行

[上一篇：授权请求](05-authorization.md) · [总览](README.md) · [下一篇：用户会话与授权码](07-sessions-and-code.md)

目标：解释同一个用户名密码认证器为什么既有 `authenticate()`，又有 `action()`。
两个方法通常分属两次 HTTP 请求，中间由浏览器展示页面并收集输入。

## 第一步：分开读流程配置与执行器

[DefaultAuthenticationFlows.browserFlow()](../server-spi-private/src/main/java/org/keycloak/models/utils/DefaultAuthenticationFlows.java#L296) 描述内置流程如何创建，并不在每次登录时重新定义流程。
以下只摘出理解表单所需的节点，实际以当前 Realm 和客户端选择的流程为准。

```text
browser（basic-flow）
  ├─ auth-cookie                         ALTERNATIVE
  ├─ … 其他执行项
  └─ forms（basic-flow 子流程）           ALTERNATIVE
       ├─ auth-username-password-form     REQUIRED
       └─ Browser - Conditional 2FA       CONDITIONAL
```

[AuthenticationFlowModel](../server-spi/src/main/java/org/keycloak/models/AuthenticationFlowModel.java) 描述一组步骤，[AuthenticationExecutionModel](../server-spi/src/main/java/org/keycloak/models/AuthenticationExecutionModel.java) 描述组内的一项，它可以指向认证器或子流程。
这里 `forms` 是别名，执行器由 `providerId` 决定；该子流程用的是 `basic-flow`。

## 第二步：看一次执行何时暂停

从 [AuthenticationProcessor.authenticate()](../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L959) 开始，先看最外层的三行判断。
`authenticateOnly()` 返回非空 `Response` 时直接交还浏览器，否则才进入 `authenticationComplete()`。

```text
AuthenticationProcessor.authenticateOnly()
  → createFlowExecution() 为 basic-flow 选择 DefaultAuthenticationFlow
  → processFlow() 遍历当前层执行项
  → processSingleFlowExecutionModel()
      ├─ 子流程：递归执行其 processFlow()
      └─ 认证器：按执行项的 authenticator ID 取工厂，调用 authenticate()
  → processResult() 记录当前执行项结果
```

读 [DefaultAuthenticationFlow.processFlow()](../services/src/main/java/org/keycloak/authentication/DefaultAuthenticationFlow.java#L266) 时关注 `requiredList` 和 `alternativeList`。
同一层的必要步骤都要满足；条件不成立的子流程可以跳过；无有效必要步骤时才尝试可选项，满足一项即可。
因此 [CookieAuthenticator](../services/src/main/java/org/keycloak/authentication/authenticators/browser/CookieAuthenticator.java) 若已确认可复用的登录状态，浏览器可能根本不进入表单分支。

## 第三步：从认证器找到 HTML

沿着 [认证器注册文件](../services/src/main/resources/META-INF/services/org.keycloak.authentication.AuthenticatorFactory) 中的 [UsernamePasswordFormFactory](../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordFormFactory.java) 找到 `UsernamePasswordForm`。
本例没有现成用户或其他认证结果，按下列步骤读：

1. [UsernamePasswordForm.authenticate()](../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L88) 准备表单数据，调用 `challenge()`，最后执行 `context.challenge(challengeResponse)`。
2. [AuthenticationProcessor.Result.form()](../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L609) 调用 `getActionUrl()`，把当前执行项、客户端和标签页等信息写入提交地址。
3. [FreeMarkerLoginFormsProvider.createLoginUsernamePassword()](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L661) 选择 `LoginFormsPages.LOGIN`，[Templates](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L29) 将它映射为 `login.ftl`。
4. 在 [base 主题模板](../themes/src/main/resources/theme/base/login/login.ftl#L15) 找到 `<form>`，确认它使用 `${url.loginAction}` 和 `method="post"`。

这是模板与 Java 之间的连接点，实际主题可覆盖模板。
[processResult()](../services/src/main/java/org/keycloak/authentication/DefaultAuthenticationFlow.java#L545) 将 `CHALLENGE` 记录为 `CHALLENGED` 并返回响应，当前请求结束。

## 第四步：越过 HTTP 边界

```http
POST /realms/{realm}/login-actions/authenticate
```

表单 URL 由上一步生成，不是应用的回调地址，也不是最初的 `/auth`。
浏览器提交后，入口改为 [RealmsResource.getLoginActionsService()](../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L163)。

| 跟踪顺序 | 需要观察的量 |
| --- | --- |
| [LoginActionsService.authenticateForm()](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L405) → `authenticate()` | `session_code`、`execution`、`client_id`、`tab_id` 等提交上下文 |
| [SessionCodeChecks](../services/src/main/java/org/keycloak/services/resources/SessionCodeChecks.java#L139) | 找回认证会话，检查当前操作是否有效，区分页面访问与执行动作 |
| [LoginActionsService.processFlow()](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L358) | 为本次请求组装新的 `AuthenticationProcessor`，动作请求走 `authenticationAction(execution)` |
| [DefaultAuthenticationFlow.processAction()](../services/src/main/java/org/keycloak/authentication/DefaultAuthenticationFlow.java#L89) | 定位执行项，调用其 `authenticator.action(result)` 而不是重新生成页面 |

## 第五步：分清一个步骤成功和整个流程成功

[UsernamePasswordForm.action()](../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L56) 的普通表单分支走 `validateForm()`。
[AbstractUsernameFormAuthenticator.validateUserAndPassword()](../services/src/main/java/org/keycloak/authentication/authenticators/browser/AbstractUsernameFormAuthenticator.java#L140) 处理用户查找与校验，其中 `validatePassword()` 将凭据验证委托给 `user.credentialManager().isValid(...)`。

成功时 `context.success(...)` 标记的是当前执行项。
引擎仍需判断后续执行项是否会再返回页面，例如条件二次验证；只有流程完成，才会进入下一篇的会话创建阶段。

## 自检

**在 `UsernamePasswordForm.authenticate()` 处停过一次，提交表单后应该在哪里继续看？**
在 `LoginActionsService.authenticateForm()`、`AuthenticationProcessor.authenticationAction()`、`UsernamePasswordForm.action()` 各放一个断点。
比较两次请求的 `KeycloakSession` 和认证会话的 `tabId`，应看到工作会话已换，而认证进度仍对应原标签页。
