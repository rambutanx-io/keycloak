# 78｜登录提示、语言选择与偏好保存

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用已知语言或账号标识，能否让登录页提前展示正确内容？**

- 入口：`O/auth` 中的 `ui_locales`、`login_hint`，可选 IdP 提示。
- 前提：Realm 支持所需语言，实际主题与认证器使用相应提示，用户偏好写入取决于存储策略。
- 结果：选定显示语言或预填账号，仍需正常认证。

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
    B->>K: GET O/auth，携带 ui_locales 与适用的 login_hint
    K->>S: 在认证会话保留请求参数
    K->>K: 根据支持语言、用户偏好与请求选择显示语言
    K-->>B: 渲染登录页，按认证器能力预填账号
    opt 用户显式选择另一种语言
        B->>K: 跟随页面的语言切换地址
        K-->>B: 返回本次流程的本地化页面
    end
    U->>B: 确认实际账号并完成身份验证
    B->>K: 提交当前表单
    K->>S: 根据偏好更新策略写入语言或维护 Cookie
    K-->>B: 继续原应用授权，语言选择本身不授予权限
```

## 关键判断与应用处理

`login_hint` 不是密码也不是已验证身份，`kc_idp_hint` 是选择外部提供商的不同参数。
`update_user_locale` 是内部动作，不应当公开的强制 AIA 接口使用。
应用传入的语言偏好不保证覆盖所有已选语言或保存为永久偏好。

## 源码与验证

- [AuthorizationEndpoint.performActionOnParameters()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L475)、[DefaultLocaleSelectorProvider.resolveLocale()](../../services/src/main/java/org/keycloak/locale/DefaultLocaleSelectorProvider.java#L46) 和 [UpdateUserLocaleAction.evaluateTriggers()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateUserLocaleAction.java#L26)。
- 参考 [OIDCAdvancedRequestParamsTest.loginHint()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L737) 与 [AppInitiatedRegistrationTest.ensureLocaleParameterIsPropagatedDuringAppInitiatedRegistration()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedRegistrationTest.java#L30)。

验收：比较浏览器语言、显式用户选择、已保存偏好与不支持的语言，检查登录表单与注册表单衔接是否符合部署配置。
