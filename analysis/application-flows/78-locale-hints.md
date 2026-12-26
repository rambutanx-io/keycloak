# 78｜登录提示、语言选择与偏好保存

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用已知语言或账号标识，能否让登录页提前展示正确内容？**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` 中的 `ui_locales`、`login_hint`，可选 IdP 提示。
- 前提：Realm 支持所需语言，实际主题与认证器使用相应提示，用户偏好写入取决于存储策略。
- 结果：选定显示语言或预填账号，仍需正常认证。

## 背景介绍

用户从业务页面跳到统一登录页时，应用可能已经知道用户选用的语言，或者已经收集了一个账号提示。
把这些信息用于预填和展示可以减少重复输入，但最终使用哪个账号、该账号是否可信仍由认证流程确定。

## 使用场景

- **多语言注册**：访客在商城选择法语后点击注册，商城把语言偏好随授权请求传给 Keycloak，并为主题未提供对应翻译的情况准备回退体验。
- **从账号选择页继续**：企业门户已让员工选过工作邮箱，登录页可用提示减少重复输入；若要引导到指定企业的登录系统，则看[上游提供商选择](17-identity-broker.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1) | `ui_locales` 提示用户界面语言，`login_hint` 提示账号，两者都不构成已验证身份 |
| 7、10、11 | [KC · 语言选择](../../docs/guides/server-admin/partials/configuring-realms/proc-configuring-internationalization.adoc) | 页面切换用的 `kc_locale`、登录表单与保存用户偏好的动作由 Keycloak 实现 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant C as 客户端
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>C: 选择界面语言并点击登录
    C->>B: 构造带可选提示的授权请求
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>ui_locales 与适用的 login_hint<br/>〔OIDC Core〕
    K->>S: AuthorizationEndpoint.updateAuthenticationSession()<br/>保存当前请求中的提示信息
    K->>K: DefaultLocaleSelectorProvider.resolveLocale()<br/>读取支持的语言与适用偏好
    K-->>B: UsernamePasswordForm.authenticate()<br/>显示登录页，按配置预填账号
    opt 用户显式选择另一种语言
        B->>K: GET /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticate()<br/>本例是登录页，跟随含 kc_locale 的生成链接<br/>〔KC〕
        K-->>B: 返回本次流程的本地化页面
    end
    U->>B: 确认实际账号并完成身份验证
    B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交当前执行项的表单<br/>〔KC〕
    K->>S: UpdateUserLocaleAction.evaluateTriggers()<br/>更新语言偏好或维护语言 Cookie<br/>〔KC〕
    K-->>B: 按流程继续，语言选择本身不授予权限
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.performActionOnParameters()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L475) |
| 7 | `GET /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticate()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L328) → [LoginActionsService.processLocaleParam()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L350) |
| 10 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [UsernamePasswordForm.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L56) |

图中其他断点：

- 第 4 步：[AuthorizationEndpoint.updateAuthenticationSession()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L356)。
- 第 6 步：[UsernamePasswordForm.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L88)。

## 关键判断与应用处理

`login_hint` 不是密码也不是已验证身份，`kc_idp_hint` 是选择外部提供商的不同参数。
`update_user_locale` 是内部动作，不应当公开的强制 AIA 接口使用。
应用传入的语言偏好不保证覆盖所有已选语言或保存为永久偏好。

## 源码与验证

- [AuthorizationEndpoint.performActionOnParameters()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L475)、[DefaultLocaleSelectorProvider.resolveLocale()](../../services/src/main/java/org/keycloak/locale/DefaultLocaleSelectorProvider.java#L46) 和 [UpdateUserLocaleAction.evaluateTriggers()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateUserLocaleAction.java#L26)。
- 参考 [OIDCAdvancedRequestParamsTest.loginHint()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L737) 与 [AppInitiatedRegistrationTest.ensureLocaleParameterIsPropagatedDuringAppInitiatedRegistration()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedRegistrationTest.java#L30)。

验收：比较浏览器语言、显式用户选择、已保存偏好与不支持的语言，检查登录表单与注册表单衔接是否符合部署配置。
