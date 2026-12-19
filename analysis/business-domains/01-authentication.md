# 01｜身份认证与单点登录

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/authentication.adoc)

**同一个员工上午输入密码，下午却直接进入另一个应用，Keycloak 如何决定是否再次验证？**

认证负责确认本次请求中的身份，以及已经完成的验证是否满足这个应用的要求。
案例中，员工 Alice 在 `orders-web` 登录后访问 `reports-web`，后者可能接受现有 SSO，也可能要求更高的认证等级。

## 从配置到一次登录

1. 在 **Authentication → Flows** 查看 Realm 绑定的 Browser Flow，需要调整时复制内置流程，在测试域修改副本再绑定。
2. 检查客户端是否覆盖 Browser Flow，再区分顶层可选步骤和表单子流程中的必需步骤。
3. 初次访问没有可用身份 Cookie 时，执行用户名密码、按条件触发的 OTP 或 WebAuthn；若需要登记凭据，登录还可能进入 Required Action。
4. 第二个应用重新发起授权请求，Keycloak 检查已有会话、请求中的重新认证要求和认证等级，决定复用还是再次交互。

```mermaid
flowchart LR
    A[应用发起授权] --> B[选定 Browser Flow]
    B --> C{现有认证满足要求吗}
    C -->|是| D[复用用户会话]
    C -->|否| E[执行表单和额外验证]
    E --> F[检查必需动作和同意]
    D --> F
    F --> G[向当前应用返回协议结果]
```

## 源码中看四个判断

| 判断 | 源码入口 | 要观察的状态 |
| --- | --- | --- |
| 选哪个流程 | [AuthenticationFlowResolver.resolveBrowserFlow()](../../server-spi-private/src/main/java/org/keycloak/models/utils/AuthenticationFlowResolver.java#L36) | 指定流程、客户端覆盖、Realm 默认绑定的优先顺序 |
| 是否可以使用上次登录 | [CookieAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/CookieAuthenticator.java#L54) | 身份 Cookie、会话、是否要求重新认证及更高等级 |
| 是否暂停并返回页面 | [DefaultAuthenticationFlow.processFlow()](../../services/src/main/java/org/keycloak/authentication/DefaultAuthenticationFlow.java#L266) | 执行项要求及当前执行结果，表单提交后进入 `processAction` |
| 是否可以结束认证 | [AuthenticationProcessor.authenticationComplete()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1281) | 待办动作、同意及后续协议处理 |

`AuthenticationSessionModel` 保留一次认证尝试的进度；单次 HTTP 请求结束时关闭的 `KeycloakSession` 不是它。
详细断点见 [表单分步跟读](../06-browser-flow.md)。

## 验收与边界

- 在同一浏览器连续登录两次，比较两次 `LOGIN` 事件中的会话标识和 ID Token 的 `auth_time`，对照 [SSOTest.loginSuccess()](../../tests/base/src/test/java/org/keycloak/tests/forms/SSOTest.java#L101)。
- 把第二次请求改为需要更强认证且不允许交互，核对 [LevelOfAssuranceEssentialAcrTest.essentialAcrNotReachedWithSsoAndPromptNoneFails()](../../tests/base/src/test/java/org/keycloak/tests/forms/LevelOfAssuranceEssentialAcrTest.java#L166) 的失败结果。
- 登录成功只说明身份验证要求已经满足，不代表 Alice 有权查看每一笔订单。

关联领域：[09 会话、设备与注销](09-sessions.md) · [10 凭据、注册与账号恢复](10-credentials.md) · [17 安全防护与异常登录处置](17-security.md)。
