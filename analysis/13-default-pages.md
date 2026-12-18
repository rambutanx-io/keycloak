# 13｜Keycloak 内置页面、主题与前端路由

[总览](README.md) · [HTTP 路径](12-http-paths.md) · [模型图](14-model-relationships.md)

这份索引回答“浏览器里这张页面从哪里来”，以 `f6404f22b0` 的默认发行版源码为基线，包含需要特定登录步骤、权限或特性才能看到的内置页面。
页面模板、SPA 路由和 REST 端点是三个不同的统计单位，同一组件可用于多个地址，一个地址也可能按会话状态返回不同页面。

| 在哪里看到 | 先读哪一节 | 页面定义 |
| --- | --- | --- |
| 访问服务器根地址、首次初始化 | [欢迎页](#welcome) | 服务端选择欢迎模板或重定向 |
| 登录、注册、重置、同意、注销 | [表单页](#forms) | 31 个枚举映射模板及 8 个按文件名渲染的模板 |
| 个人资料、凭据、授权应用 | [账户控制台](#account) | 默认菜单 9 条路径及 1 条自定义内容路径 |
| 管理用户、客户端、Realm | [管理控制台](#admin) | 111 条已注册业务路由及兜底页面，含选项卡取值 |
| iframe、表单中转、运行时工具 | [辅助页面](#helpers) | 非菜单入口，部分需显式开启 |
| 想改输入框、按钮、公共布局 | [模板片段](#fragments) | 可复用的模板和宏，不是独立页面 |

## 先判断是哪种页面

[ThemeSelectorProvider.getDefaultThemeName](../server-spi/src/main/java/org/keycloak/theme/ThemeSelectorProvider.java#L42) 给出缺省主题，[DefaultThemeSelectorProvider](../services/src/main/java/org/keycloak/theme/DefaultThemeSelectorProvider.java#L18) 负责选择覆盖值。
登录和欢迎默认使用 `keycloak.v3`，在默认特性下管理控制台为 `keycloak.v3`，账户控制台为 `keycloak.v4`。
登录主题可由客户端的 `login_theme` 覆盖 Realm 设置；[keycloak.v3/login/theme.properties](../themes/src/main/resources/theme/keycloak.v3/login/theme.properties) 通过 `parent=base` 继承模板。
因此在 `keycloak.v3` 下只看到样式和消息而找不到 `login.ftl` 是正常的。

<a id="welcome"></a>

## 1. 欢迎页和初始化

| 页面或行为 | URL | 判断位置 |
| --- | --- | --- |
| 欢迎、创建首个管理员、初始化结果 | `GET /`、`POST /` | [WelcomeResource](../services/src/main/java/org/keycloak/services/resources/WelcomeResource.java#L99) 依据初始化状态、本地访问与提交结果选择 [welcome.ftl](../themes/src/main/resources/theme/base/login/welcome.ftl) 的内容 |
| 初始化完成后的默认跳转 | `/` → `/admin/` | [createWelcomePage](../services/src/main/java/org/keycloak/services/resources/WelcomeResource.java#L214) 结合 [redirectToAdmin](../themes/src/main/resources/theme/keycloak.v3/login/theme.properties#L213) 和管理控制台开关判断 |
| 管理入口 | `/admin`、`/admin/index.html` | [AdminRoot](../services/src/main/java/org/keycloak/services/resources/admin/AdminRoot.java#L104) 在允许时重定向到管理域的控制台，不是另一套登录页 |

<a id="forms"></a>

## 2. 登录主题：认证流程决定页面

用户从应用发起 OIDC 或 SAML 登录，认证器按当前执行项返回页面；下一次提交地址由 [AuthenticationProcessor.Result.getActionUrl](../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L635) 生成。
例如用户名密码、OTP 和选择认证器可以依次出现在同一次认证中，不能直接访问 `/login-otp.ftl`。
下面把 [Templates.getTemplate](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L27) 中的页面枚举逐个对应到模板；最后一列链接到实际选页的 Java 代码。

### 登录与验证

| 页面用途 | 模板 | 枚举映射 | 选页代码 |
| --- | --- | --- | --- |
| 用户名和密码登录、外部身份入口 | [login.ftl](../themes/src/main/resources/theme/base/login/login.ftl) | [LOGIN](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L29) | [FreeMarker #662](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L662) |
| 分步登录：输入用户名 | [login-username.ftl](../themes/src/main/resources/theme/base/login/login-username.ftl) | [LOGIN_USERNAME](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L31) | [FreeMarker #666](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L666) |
| 分步登录：验证密码 | [login-password.ftl](../themes/src/main/resources/theme/base/login/login-password.ftl) | [LOGIN_PASSWORD](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L33) | [FreeMarker #670](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L670) |
| 切换可用认证方式 | [select-authenticator.ftl](../themes/src/main/resources/theme/base/login/select-authenticator.ftl) | [LOGIN_SELECT_AUTHENTICATOR](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L63) | [FreeMarker #824](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L824) |
| 输入动态口令、选择 OTP 凭据 | [login-otp.ftl](../themes/src/main/resources/theme/base/login/login-otp.ftl) | [LOGIN_TOTP](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L35) | [FreeMarker #689](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L689) |
| 输入恢复码 | [login-recovery-authn-code-input.ftl](../themes/src/main/resources/theme/base/login/login-recovery-authn-code-input.ftl) | [LOGIN_RECOVERY_AUTHN_CODES_INPUT](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L41) | [FreeMarker #694](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L694) |
| 使用 WebAuthn 凭据验证 | [webauthn-authenticate.ftl](../themes/src/main/resources/theme/base/login/webauthn-authenticate.ftl) | [LOGIN_WEBAUTHN](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L45) | [FreeMarker #699](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L699) |
| WebAuthn 操作失败与重试 | [webauthn-error.ftl](../themes/src/main/resources/theme/base/login/webauthn-error.ftl) | [ERROR_WEBAUTHN](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L71) | [FreeMarker #815](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L815) |
| 确认客户端证书对应的用户 | [login-x509-info.ftl](../themes/src/main/resources/theme/base/login/login-x509-info.ftl) | [X509_CONFIRM](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L81) | [FreeMarker #839](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L839) |

### 注册、找回与必需操作

| 页面用途 | 模板 | 枚举映射 | 选页代码 |
| --- | --- | --- | --- |
| 新用户注册 | [register.ftl](../themes/src/main/resources/theme/base/login/register.ftl) | [REGISTER](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L65) | [FreeMarker #733](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L733) |
| 忘记密码，发起找回流程 | [login-reset-password.ftl](../themes/src/main/resources/theme/base/login/login-reset-password.ftl) | [LOGIN_RESET_PASSWORD](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L57) | [FreeMarker #679](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L679) |
| 设置或更新密码 | [login-update-password.ftl](../themes/src/main/resources/theme/base/login/login-update-password.ftl) | [LOGIN_UPDATE_PASSWORD](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L59) | [FreeMarker #205](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L205) |
| 找回流程中选择要重置的 OTP | [login-reset-otp.ftl](../themes/src/main/resources/theme/base/login/login-reset-otp.ftl) | [LOGIN_RESET_OTP](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L37) | [FreeMarker #684](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L684) |
| 配置认证器应用并确认动态口令 | [login-config-totp.ftl](../themes/src/main/resources/theme/base/login/login-config-totp.ftl) | [LOGIN_CONFIG_TOTP](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L39) | [FreeMarker #185](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L185) |
| 生成、保存和确认恢复码 | [login-recovery-authn-code-config.ftl](../themes/src/main/resources/theme/base/login/login-recovery-authn-code-config.ftl) | [LOGIN_RECOVERY_AUTHN_CODES_CONFIG](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L43) | [FreeMarker #189](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L189) |
| 验证邮箱的提示及后续操作 | [login-verify-email.ftl](../themes/src/main/resources/theme/base/login/login-verify-email.ftl) | [LOGIN_VERIFY_EMAIL](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L47) | [FreeMarker #214](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L214) |
| 修改邮箱 | [update-email.ftl](../themes/src/main/resources/theme/base/login/update-email.ftl) | [UPDATE_EMAIL](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L75) | [FreeMarker #200](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L200) |
| 更新或补齐个人资料 | [login-update-profile.ftl](../themes/src/main/resources/theme/base/login/login-update-profile.ftl) | [LOGIN_UPDATE_PROFILE](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L73) | [FreeMarker #194](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L194) |

### 身份代理与账号关联

| 页面用途 | 模板 | 枚举映射 | 选页代码 |
| --- | --- | --- | --- |
| 首次外部登录时检查导入的资料 | [idp-review-user-profile.ftl](../themes/src/main/resources/theme/base/login/idp-review-user-profile.ftl) | [IDP_REVIEW_USER_PROFILE](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L85) | [FreeMarker #751](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L751) |
| 与已有本地账号关联前确认 | [login-idp-link-confirm.ftl](../themes/src/main/resources/theme/base/login/login-idp-link-confirm.ftl) | [LOGIN_IDP_LINK_CONFIRM](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L49) | [FreeMarker #759](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L759) |
| 确认替换已有的外部关联 | [login-idp-link-confirm-override.ftl](../themes/src/main/resources/theme/base/login/login-idp-link-confirm-override.ftl) | [LOGIN_IDP_LINK_CONFIRM_OVERRIDE](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L51) | [FreeMarker #764](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L764) |
| 提示通过邮箱完成账号关联 | [login-idp-link-email.ftl](../themes/src/main/resources/theme/base/login/login-idp-link-email.ftl) | [LOGIN_IDP_LINK_EMAIL](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L53) | [FreeMarker #784](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L784) |

### 授权、协议中转与注销

| 页面用途 | 模板 | 枚举映射 | 选页代码 |
| --- | --- | --- | --- |
| 同意应用所请求的访问范围 | [login-oauth-grant.ftl](../themes/src/main/resources/theme/base/login/login-oauth-grant.ftl) | [OAUTH_GRANT](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L55) | [FreeMarker #820](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L820) |
| 设备授权：输入或确认用户码 | [login-oauth2-device-verify-user-code.ftl](../themes/src/main/resources/theme/base/login/login-oauth2-device-verify-user-code.ftl) | [LOGIN_OAUTH2_DEVICE_VERIFY_USER_CODE](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L61) | [FreeMarker #829](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L829) |
| 显示带外授权码或相关错误 | [code.ftl](../themes/src/main/resources/theme/base/login/code.ftl) | [CODE](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L77) | [FreeMarker #834](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L834) |
| SAML 浏览器 POST 中转表单 | [saml-post-form.ftl](../themes/src/main/resources/theme/base/login/saml-post-form.ftl) | [SAML_POST_FORM](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L83) | [FreeMarker #844](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L844) |
| 确认退出当前会话 | [logout-confirm.ftl](../themes/src/main/resources/theme/base/login/logout-confirm.ftl) | [LOGOUT_CONFIRM](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L89) | [FreeMarker #854](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L854) |
| 浏览器前通道通知参与注销的客户端 | [frontchannel-logout.ftl](../themes/src/main/resources/theme/base/login/frontchannel-logout.ftl) | [FRONTCHANNEL_LOGOUT](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L87) | [FreeMarker #849](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L849) |

### 通用反馈

| 页面用途 | 模板 | 枚举映射 | 选页代码 |
| --- | --- | --- | --- |
| 原认证页面已失效，提示继续或重新开始 | [login-page-expired.ftl](../themes/src/main/resources/theme/base/login/login-page-expired.ftl) | [LOGIN_PAGE_EXPIRED](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L79) | [FreeMarker #769](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L769) |
| 邮件发送、操作完成等信息提示 | [info.ftl](../themes/src/main/resources/theme/base/login/info.ftl) | [INFO](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L67) | [FreeMarker #738](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L738) |
| 通用错误页，例如无效的授权参数 | [error.ftl](../themes/src/main/resources/theme/base/login/error.ftl) | [ERROR](../services/src/main/java/org/keycloak/forms/login/freemarker/Templates.java#L69) | [FreeMarker #810](../services/src/main/java/org/keycloak/forms/login/freemarker/FreeMarkerLoginFormsProvider.java#L810) |

### 按文件名直接渲染的页面

除了页面枚举，业务代码还可调用 `createForm` 选择以下模板。

| 页面用途 | 模板 | 触发点 |
| --- | --- | --- |
| 注册 WebAuthn 凭据 | [webauthn-register.ftl](../themes/src/main/resources/theme/base/login/webauthn-register.ftl) | [WebAuthnRegister](../services/src/main/java/org/keycloak/authentication/requiredactions/WebAuthnRegister.java#L216) |
| 阅读与接受使用条款 | [terms.ftl](../themes/src/main/resources/theme/base/login/terms.ftl) | [TermsAndConditions](../services/src/main/java/org/keycloak/authentication/requiredactions/TermsAndConditions.java#L73) |
| 确认删除账号 | [delete-account-confirm.ftl](../themes/src/main/resources/theme/base/login/delete-account-confirm.ftl) | [DeleteAccount](../services/src/main/java/org/keycloak/authentication/requiredactions/DeleteAccount.java#L77) |
| 确认删除登录凭据 | [delete-credential.ftl](../themes/src/main/resources/theme/base/login/delete-credential.ftl) | [DeleteCredentialAction](../services/src/main/java/org/keycloak/authentication/requiredactions/DeleteCredentialAction.java#L141) |
| 选择登录组织 | [select-organization.ftl](../themes/src/main/resources/theme/base/login/select-organization.ftl) | [OrganizationAuthenticator](../services/src/main/java/org/keycloak/organization/authentication/authenticators/browser/OrganizationAuthenticator.java#L330) |
| 确认发起外部身份关联 | [link-idp-action.ftl](../themes/src/main/resources/theme/base/login/link-idp-action.ftl) | [IdpLinkAction](../services/src/main/java/org/keycloak/broker/provider/IdpLinkAction.java#L143) |
| 展示钱包凭证邀约 | [oid4vc-credential-offer.ftl](../themes/src/main/resources/theme/base/login/oid4vc-credential-offer.ftl) | [VerifiableCredentialOfferAction](../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/requiredactions/VerifiableCredentialOfferAction.java#L158) |
| 钱包出示凭证登录 | [login-oid4vp.ftl](../themes/src/main/resources/theme/base/login/login-oid4vp.ftl) | [OID4VPIdentityProvider](../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProvider.java#L136) |

<a id="account"></a>

## 3. 账户控制台

默认入口为 `/realms/{realm}/account/`，服务端 [AccountConsole](../services/src/main/java/org/keycloak/services/resources/account/AccountConsole.java#L109) 返回 [账户应用外壳](../js/apps/account-ui/maven-resources/theme/keycloak.v4/account/index.ftl)。
[Root.tsx](../js/apps/account-ui/src/root/Root.tsx#L29) 结合 [content.json](../js/apps/account-ui/public/content.json) 和 [routes.tsx](../js/apps/account-ui/src/routes.tsx) 组装路由树，菜单与路由都可能受特性过滤。
下表使用 HTML 导航地址，同地址的 JSON API 由 [AccountLoader](../services/src/main/java/org/keycloak/services/resources/account/AccountLoader.java#L74) 另行分派。

| 浏览器路径 | 页面 | React 入口 | 默认内容条件 |
| --- | --- | --- | --- |
| `/realms/{realm}/account/` | 个人资料 | [PersonalInfo](../js/apps/account-ui/src/routes.tsx#L61) | 默认菜单 |
| `/realms/{realm}/account/account-security/signing-in` | 登录方式与凭据 | [SigningIn](../js/apps/account-ui/src/routes.tsx#L27) | 默认菜单 |
| `/realms/{realm}/account/account-security/device-activity` | 设备与登录会话 | [DeviceActivity](../js/apps/account-ui/src/routes.tsx#L17) | 默认菜单 |
| `/realms/{realm}/account/account-security/linked-accounts` | 关联的外部账号 | [LinkedAccounts](../js/apps/account-ui/src/routes.tsx#L22) | isLinkedAccountsEnabled |
| `/realms/{realm}/account/applications` | 应用和授权同意 | [Applications](../js/apps/account-ui/src/routes.tsx#L37) | isViewApplicationsEnabled |
| `/realms/{realm}/account/groups` | 所属用户组 | [Groups](../js/apps/account-ui/src/routes.tsx#L42) | isViewGroupsEnabled |
| `/realms/{realm}/account/organizations` | 所属组织 | [Organizations](../js/apps/account-ui/src/routes.tsx#L67) | isViewOrganizationsEnabled |
| `/realms/{realm}/account/resources` | 我的资源和共享权限 | [Resources](../js/apps/account-ui/src/routes.tsx#L47) | isMyResourcesEnabled |
| `/realms/{realm}/account/verifiable-credentials` | 可验证凭证 | [VerifiableCredentials](../js/apps/account-ui/src/routes.tsx#L32) | isOid4VciEnabled |
| `/realms/{realm}/account/content/:componentId` | 自定义内容组件 | [Content](../js/apps/account-ui/src/routes.tsx#L56) | 额外注册，内容来自配置 |

未匹配的路径由 [CatchAllRedirect](../js/apps/account-ui/src/root/Root.tsx#L59) 提示后返回上级，渲染异常另由 `ErrorPage` 处理。

<a id="admin"></a>

## 4. 管理控制台

入口为 `/admin/{登录域}/console/`，由 [AdminConsole](../services/src/main/java/org/keycloak/services/resources/admin/AdminConsole.java#L336) 返回 [管理应用外壳](../js/apps/admin-ui/maven-resources/theme/keycloak.v3/admin/index.ftl)。
[main.tsx](../js/apps/admin-ui/src/main.tsx#L33) 使用 `createBrowserRouter`，以 `consoleBaseUrl` 为基址；旧的 `#/…` 地址由迁移逻辑兼容，不按两套路由重复计算。
下表路径从 `console` 后开始，`:realm` 是正在管理的域，例如 `/admin/master/console/demo/users` 表示从 `master` 登录后查看 `demo` 的用户。
`:参数` 是一段动态值，`?` 表示可选，`*` 是剩余路径，`:tab` 的候选值来自路由类型声明，不承诺不同权限下全部可见。
实际可见性还受路由 `handle.access`、组件内部检查和 Realm 特性影响，表格中的地址不代表授予访问权。

按 [总路由表](../js/apps/admin-ui/src/routes.tsx) 引入的模块统计，点击路径看路由声明，点击组件名看页面实现。

### 首页与服务器信息（3）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/`](../js/apps/admin-ui/src/dashboard/routes/Dashboard.tsx#L13) | 控制台首页与信息 | [Dashboard](../js/apps/admin-ui/src/dashboard/Dashboard.tsx) | — |
| [`/:realm`](../js/apps/admin-ui/src/dashboard/routes/Dashboard.tsx#L23) | 控制台首页与信息 | [Dashboard](../js/apps/admin-ui/src/dashboard/Dashboard.tsx) | — |
| [`/:realm/:tab`](../js/apps/admin-ui/src/dashboard/routes/Dashboard.tsx#L28) | 控制台首页与信息 | [Dashboard](../js/apps/admin-ui/src/dashboard/Dashboard.tsx) | `info`、`providers`、`welcome` |

### Realm 列表（1）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/realms`](../js/apps/admin-ui/src/realm/RealmRoutes.tsx#L11) | 管理域列表 | [RealmSection](../js/apps/admin-ui/src/realm/RealmSection.tsx) | — |

### 用户（4）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/users/add-user`](../js/apps/admin-ui/src/user/routes/AddUser.tsx#L12) | 创建用户 | [CreateUser](../js/apps/admin-ui/src/user/CreateUser.tsx) | — |
| [`/:realm/users`](../js/apps/admin-ui/src/user/routes/Users.tsx#L13) | 用户列表和权限 | [UsersSection](../js/apps/admin-ui/src/user/UsersSection.tsx) | — |
| [`/:realm/users/:tab`](../js/apps/admin-ui/src/user/routes/Users.tsx#L23) | 用户列表和权限 | [UsersSection](../js/apps/admin-ui/src/user/UsersSection.tsx) | `list`、`permissions` |
| [`/:realm/users/:id/:tab`](../js/apps/admin-ui/src/user/routes/User.tsx#L29) | 用户详情 | [EditUser](../js/apps/admin-ui/src/user/EditUser.tsx) | `settings`、`groups`、`organizations`、`consents`、`attributes`、`sessions`、`credentials`、`role-mapping`、`identity-provider-links`、`events`、`workflows`、`verifiable-credentials` |

### 用户组（1）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/groups/*`](../js/apps/admin-ui/src/groups/routes/Groups.tsx#L15) | 组树、详情和成员 | [GroupsSection](../js/apps/admin-ui/src/groups/GroupsSection.tsx) | — |

### 组织（3）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/organizations`](../js/apps/admin-ui/src/organizations/routes/Organizations.tsx#L13) | 组织列表 | [OrganizationsSection](../js/apps/admin-ui/src/organizations/OrganizationsSection.tsx) | — |
| [`/:realm/organizations/new`](../js/apps/admin-ui/src/organizations/routes/AddOrganization.tsx#L11) | 新建组织 | [NewOrganization](../js/apps/admin-ui/src/organizations/NewOrganization.tsx) | — |
| [`/:realm/organizations/:id/:tab/*`](../js/apps/admin-ui/src/organizations/routes/EditOrganization.tsx#L24) | 编辑组织详情 | [DetailOrganization](../js/apps/admin-ui/src/organizations/DetailOrganization.tsx) | `settings`、`attributes`、`members`、`groups`、`domains`、`identityProviders`、`events` |

### Realm 角色（3）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/roles`](../js/apps/admin-ui/src/realm-roles/routes/RealmRoles.tsx#L11) | 域角色列表 | [RealmRolesSection](../js/apps/admin-ui/src/realm-roles/RealmRolesSection.tsx) | — |
| [`/:realm/roles/new`](../js/apps/admin-ui/src/realm-roles/routes/AddRole.tsx#L11) | 新建域角色 | [CreateRealmRole](../js/apps/admin-ui/src/realm-roles/CreateRealmRole.tsx) | — |
| [`/:realm/roles/:id/:tab`](../js/apps/admin-ui/src/realm-roles/routes/RealmRole.tsx#L24) | 角色详情 | [RealmRoleTabs](../js/apps/admin-ui/src/realm-roles/RealmRoleTabs.tsx) | `details`、`associated-roles`、`attributes`、`users-in-role`、`permissions`、`events` |

### 客户端及资源授权（28）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/clients/client-registration/:subTab`](../js/apps/admin-ui/src/clients/routes/ClientRegistration.tsx#L16) | 客户端列表与注册 | [ClientsSection](../js/apps/admin-ui/src/clients/ClientsSection.tsx) | `anonymous`、`authenticated` |
| [`/:realm/clients/client-registration/:subTab/:providerId`](../js/apps/admin-ui/src/clients/routes/AddRegistrationProvider.tsx#L17) | 新增注册策略提供者 | [DetailProvider](../js/apps/admin-ui/src/clients/registration/DetailProvider.tsx) | — |
| [`/:realm/clients/client-registration/:subTab/:providerId/:id`](../js/apps/admin-ui/src/clients/routes/AddRegistrationProvider.tsx#L27) | 编辑注册策略提供者 | [DetailProvider](../js/apps/admin-ui/src/clients/registration/DetailProvider.tsx) | — |
| [`/:realm/clients/add-client`](../js/apps/admin-ui/src/clients/routes/AddClient.tsx#L11) | 创建客户端 | [NewClientForm](../js/apps/admin-ui/src/clients/add/NewClientForm.tsx) | — |
| [`/:realm/clients/import-client`](../js/apps/admin-ui/src/clients/routes/ImportClient.tsx#L11) | 导入客户端 | [ImportForm](../js/apps/admin-ui/src/clients/import/ImportForm.tsx) | — |
| [`/:realm/clients`](../js/apps/admin-ui/src/clients/routes/Clients.tsx#L19) | 客户端列表与注册 | [ClientsSection](../js/apps/admin-ui/src/clients/ClientsSection.tsx) | — |
| [`/:realm/clients/:tab`](../js/apps/admin-ui/src/clients/routes/Clients.tsx#L29) | 客户端列表与注册 | [ClientsSection](../js/apps/admin-ui/src/clients/ClientsSection.tsx) | `list`、`initial-access-token`、`client-registration` |
| [`/:realm/clients/initialAccessToken/create`](../js/apps/admin-ui/src/clients/routes/CreateInitialAccessToken.tsx#L13) | 创建初始访问令牌 | [CreateInitialAccessToken](../js/apps/admin-ui/src/clients/initial-access/CreateInitialAccessToken.tsx) | — |
| [`/:realm/clients/:clientId/:tab`](../js/apps/admin-ui/src/clients/routes/Client.tsx#L30) | 客户端详情 | [ClientDetails](../js/apps/admin-ui/src/clients/ClientDetails.tsx) | `settings`、`keys`、`credentials`、`roles`、`clientScopes`、`advanced`、`mappers`、`authorization`、`serviceAccount`、`permissions`、`sessions`、`events`、`ssf` |
| [`/:realm/clients/:id/clientScopes/dedicated/mappers/:mapperId/:viewMode`](../js/apps/admin-ui/src/clients/routes/Mapper.tsx#L18) | 映射器新建或编辑 | [MappingDetails](../js/apps/admin-ui/src/client-scopes/details/MappingDetails.tsx) | `edit`、`new` |
| [`/:realm/clients/:clientId/clientScopes/dedicated`](../js/apps/admin-ui/src/clients/routes/DedicatedScopeDetails.tsx#L17) | 专属作用域 | [DedicatedScopes](../js/apps/admin-ui/src/clients/scopes/DedicatedScopes.tsx) | — |
| [`/:realm/clients/:clientId/clientScopes/dedicated/:tab`](../js/apps/admin-ui/src/clients/routes/DedicatedScopeDetails.tsx#L27) | 专属作用域 | [DedicatedScopes](../js/apps/admin-ui/src/clients/scopes/DedicatedScopes.tsx) | `mappers`、`scope` |
| [`/:realm/clients/:clientId/clientScopes/:tab`](../js/apps/admin-ui/src/clients/routes/ClientScopeTab.tsx#L17) | 客户端详情 | [ClientDetails](../js/apps/admin-ui/src/clients/ClientDetails.tsx) | `setup`、`evaluate` |
| [`/:realm/clients/:clientId/ssf/:tab`](../js/apps/admin-ui/src/clients/routes/ClientSsfTab.tsx#L27) | 客户端详情 | [ClientDetails](../js/apps/admin-ui/src/clients/ClientDetails.tsx) | `receiver`、`stream`、`subjects`、`event-search`、`emit-events` |
| [`/:realm/clients/:clientId/roles/:id/:tab`](../js/apps/admin-ui/src/clients/routes/ClientRole.tsx#L22) | 角色详情 | [RealmRoleTabs](../js/apps/admin-ui/src/realm-roles/RealmRoleTabs.tsx) | `details`、`attributes`、`users-in-role`、`associated-roles` |
| [`/:realm/clients/:clientId/authorization/:tab`](../js/apps/admin-ui/src/clients/routes/AuthenticationTab.tsx#L24) | 客户端详情 | [ClientDetails](../js/apps/admin-ui/src/clients/ClientDetails.tsx) | `settings`、`resources`、`scopes`、`policies`、`permissions`、`evaluate`、`export` |
| [`/:realm/clients/:id/authorization/resource/new`](../js/apps/admin-ui/src/clients/routes/NewResource.tsx#L11) | 新增授权资源 | [ResourceDetails](../js/apps/admin-ui/src/clients/authorization/ResourceDetails.tsx) | — |
| [`/:realm/clients/:id/authorization/resource`](../js/apps/admin-ui/src/clients/routes/Resource.tsx#L15) | 授权资源 | [ResourceDetails](../js/apps/admin-ui/src/clients/authorization/ResourceDetails.tsx) | — |
| [`/:realm/clients/:id/authorization/resource/:resourceId`](../js/apps/admin-ui/src/clients/routes/Resource.tsx#L30) | 授权资源 | [ResourceDetails](../js/apps/admin-ui/src/clients/authorization/ResourceDetails.tsx) | — |
| [`/:realm/clients/:clientId/roles/new`](../js/apps/admin-ui/src/clients/routes/NewRole.tsx#L11) | 新建客户端角色 | [CreateClientRole](../js/apps/admin-ui/src/clients/roles/CreateClientRole.tsx) | — |
| [`/:realm/clients/:id/authorization/scope/new`](../js/apps/admin-ui/src/clients/routes/NewScope.tsx#L11) | 新增授权范围 | [ScopeDetails](../js/apps/admin-ui/src/clients/authorization/ScopeDetails.tsx) | — |
| [`/:realm/clients/:id/authorization/scope`](../js/apps/admin-ui/src/clients/routes/Scope.tsx#L15) | 授权范围 | [ScopeDetails](../js/apps/admin-ui/src/clients/authorization/ScopeDetails.tsx) | — |
| [`/:realm/clients/:id/authorization/scope/:scopeId`](../js/apps/admin-ui/src/clients/routes/Scope.tsx#L26) | 授权范围 | [ScopeDetails](../js/apps/admin-ui/src/clients/authorization/ScopeDetails.tsx) | — |
| [`/:realm/clients/:id/authorization/policy/new/:policyType`](../js/apps/admin-ui/src/clients/routes/NewPolicy.tsx#L13) | 新增授权策略 | [PolicyDetails](../js/apps/admin-ui/src/clients/authorization/policy/PolicyDetails.tsx) | — |
| [`/:realm/clients/:id/authorization/policy/:policyId/:policyType`](../js/apps/admin-ui/src/clients/routes/PolicyDetails.tsx#L18) | 授权策略 | [PolicyDetails](../js/apps/admin-ui/src/clients/authorization/policy/PolicyDetails.tsx) | — |
| [`/:realm/clients/:id/authorization/permission/new/:permissionType`](../js/apps/admin-ui/src/clients/routes/NewPermission.tsx#L20) | 新增资源或范围权限 | [PermissionDetails](../js/apps/admin-ui/src/clients/authorization/PermissionDetails.tsx) | — |
| [`/:realm/clients/:id/authorization/permission/new/:permissionType/:selectedId`](../js/apps/admin-ui/src/clients/routes/NewPermission.tsx#L31) | 新增资源或范围权限 | [PermissionDetails](../js/apps/admin-ui/src/clients/authorization/PermissionDetails.tsx) | — |
| [`/:realm/clients/:id/authorization/permission/:permissionType/:permissionId`](../js/apps/admin-ui/src/clients/routes/PermissionDetails.tsx#L19) | 资源或范围权限 | [PermissionDetails](../js/apps/admin-ui/src/clients/authorization/PermissionDetails.tsx) | — |

### 客户端作用域（4）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/client-scopes/new`](../js/apps/admin-ui/src/client-scopes/routes/NewClientScope.tsx#L11) | 创建客户端作用域 | [CreateClientScope](../js/apps/admin-ui/src/client-scopes/CreateClientScope.tsx) | — |
| [`/:realm/client-scopes/:id/mappers/:mapperId/:viewMode`](../js/apps/admin-ui/src/client-scopes/routes/Mapper.tsx#L16) | 映射器新建或编辑 | [MappingDetails](../js/apps/admin-ui/src/client-scopes/details/MappingDetails.tsx) | `edit`、`new` |
| [`/:realm/client-scopes/:id/:tab`](../js/apps/admin-ui/src/client-scopes/routes/ClientScope.tsx#L17) | 作用域详情 | [EditClientScope](../js/apps/admin-ui/src/client-scopes/EditClientScope.tsx) | `settings`、`mappers`、`scope`、`events` |
| [`/:realm/client-scopes`](../js/apps/admin-ui/src/client-scopes/routes/ClientScopes.tsx#L11) | 客户端作用域列表 | [ClientScopesSection](../js/apps/admin-ui/src/client-scopes/ClientScopesSection.tsx) | — |

### 管理权限配置（7）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/permissions/:permissionClientId/permission/new/:resourceType`](../js/apps/admin-ui/src/permissions-configuration/routes/NewPermissionConfiguration.tsx#L17) | 新增管理权限详情 | [PermissionConfigurationDetails](../js/apps/admin-ui/src/permissions-configuration/permission-configuration/PermissionConfigurationDetails.tsx) | — |
| [`/:realm/permissions/:permissionClientId/permission/:permissionId/:resourceType`](../js/apps/admin-ui/src/permissions-configuration/routes/PermissionConfigurationDetails.tsx#L21) | 管理权限详情 | [PermissionConfigurationDetails](../js/apps/admin-ui/src/permissions-configuration/permission-configuration/PermissionConfigurationDetails.tsx) | — |
| [`/:realm/permissions`](../js/apps/admin-ui/src/permissions-configuration/routes/PermissionsConfiguration.tsx#L13) | 管理权限与评估 | [PermissionsConfigurationSection](../js/apps/admin-ui/src/permissions-configuration/PermissionsConfigurationSection.tsx) | — |
| [`/:realm/permissions/:permissionClientId/:tab`](../js/apps/admin-ui/src/permissions-configuration/routes/PermissionsConfigurationTabs.tsx#L22) | 管理权限与评估 | [PermissionsConfigurationSection](../js/apps/admin-ui/src/permissions-configuration/PermissionsConfigurationSection.tsx) | `permissions`、`policies`、`evaluation` |
| [`/:realm/permissions/:permissionClientId/policies`](../js/apps/admin-ui/src/permissions-configuration/routes/PermissionsPolicies.tsx#L16) | 权限策略列表 | [PermissionsPoliciesSection](../js/apps/admin-ui/src/permissions-configuration/PermissionsConfigurationSection.tsx) | — |
| [`/:realm/permissions/:permissionClientId/policies/new/:policyType`](../js/apps/admin-ui/src/permissions-configuration/routes/NewPermissionPolicy.tsx#L17) | 新建管理权限策略 | [NewPermissionPolicyDetails](../js/apps/admin-ui/src/clients/authorization/policy/PolicyDetails.tsx) | — |
| [`/:realm/permissions/:permissionClientId/policies/:policyId/:policyType`](../js/apps/admin-ui/src/permissions-configuration/routes/PermissionPolicyDetails.tsx#L18) | 管理权限策略详情 | [PermissionPolicyDetails](../js/apps/admin-ui/src/clients/authorization/policy/PolicyDetails.tsx) | — |

### 认证流程（5）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/authentication`](../js/apps/admin-ui/src/authentication/routes/Authentication.tsx#L13) | 认证流程、必需操作和策略 | [AuthenticationSection](../js/apps/admin-ui/src/authentication/AuthenticationSection.tsx) | — |
| [`/:realm/authentication/:tab`](../js/apps/admin-ui/src/authentication/routes/Authentication.tsx#L23) | 认证流程、必需操作和策略 | [AuthenticationSection](../js/apps/admin-ui/src/authentication/AuthenticationSection.tsx) | `flows`、`required-actions`、`policies` |
| [`/:realm/authentication/flows/create`](../js/apps/admin-ui/src/authentication/routes/CreateFlow.tsx#L11) | 创建认证流程 | [CreateFlow](../js/apps/admin-ui/src/authentication/form/CreateFlow.tsx) | — |
| [`/:realm/authentication/:id/:usedBy`](../js/apps/admin-ui/src/authentication/routes/Flow.tsx#L16) | 流程详情与执行项 | [FlowDetails](../js/apps/admin-ui/src/authentication/FlowDetails.tsx) | — |
| [`/:realm/authentication/:id/:usedBy/:builtIn`](../js/apps/admin-ui/src/authentication/routes/Flow.tsx#L26) | 流程详情与执行项 | [FlowDetails](../js/apps/admin-ui/src/authentication/FlowDetails.tsx) | — |

### 身份提供商（14）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/identity-providers/:providerId/:alias/:tab/create`](../js/apps/admin-ui/src/identity-providers/routes/AddMapper.tsx#L16) | 身份映射器 | [AddMapper](../js/apps/admin-ui/src/identity-providers/add/AddMapper.tsx) | — |
| [`/:realm/identity-providers/:providerId/:alias/mappers/:id`](../js/apps/admin-ui/src/identity-providers/routes/EditMapper.tsx#L16) | 身份映射器 | [AddMapper](../js/apps/admin-ui/src/identity-providers/add/AddMapper.tsx) | — |
| [`/:realm/identity-providers`](../js/apps/admin-ui/src/identity-providers/routes/IdentityProviders.tsx#L13) | 身份提供商列表 | [IdentityProvidersSection](../js/apps/admin-ui/src/identity-providers/IdentityProvidersSection.tsx) | — |
| [`/:realm/identity-providers/oidc/add`](../js/apps/admin-ui/src/identity-providers/routes/IdentityProviderOidc.tsx#L11) | 新增 OIDC 提供商 | [AddOpenIdConnect](../js/apps/admin-ui/src/identity-providers/add/AddOpenIdConnect.tsx) | — |
| [`/:realm/identity-providers/saml/add`](../js/apps/admin-ui/src/identity-providers/routes/IdentityProviderSaml.tsx#L11) | 新增 SAML 提供商 | [AddSamlConnect](../js/apps/admin-ui/src/identity-providers/add/AddSamlConnect.tsx) | — |
| [`/:realm/identity-providers/spiffe/add`](../js/apps/admin-ui/src/identity-providers/routes/IdentityProviderSpiffe.tsx#L11) | 新增 SPIFFE 信任关系 | [AddSpiffeConnect](../js/apps/admin-ui/src/identity-providers/add/AddSpiffeConnect.tsx) | — |
| [`/:realm/identity-providers/jwt-authorization-grant/add`](../js/apps/admin-ui/src/identity-providers/routes/IdentityProviderJWTAuthorizationGrant.tsx#L13) | 新增 JWT 授权提供商 | [AddJWTAuthorizationGrant](../js/apps/admin-ui/src/identity-providers/add/AddJWTAuthorizationGrant.tsx) | — |
| [`/:realm/identity-providers/kubernetes/add`](../js/apps/admin-ui/src/identity-providers/routes/IdentityProviderKubernetes.tsx#L11) | 新增 Kubernetes 信任关系 | [AddKubernetesConnect](../js/apps/admin-ui/src/identity-providers/add/AddKubernetesConnect.tsx) | — |
| [`/:realm/identity-providers/default-trust/add`](../js/apps/admin-ui/src/identity-providers/routes/IdentityProviderDefaultTrust.tsx#L11) | 新增默认信任 | [AddDefaultTrust](../js/apps/admin-ui/src/identity-providers/add/AddDefaultTrust.tsx) | — |
| [`/:realm/identity-providers/oid4vp/add`](../js/apps/admin-ui/src/identity-providers/routes/IdentityProviderOid4Vp.tsx#L11) | 新增 OID4VP 提供商 | [AddOid4Vp](../js/apps/admin-ui/src/identity-providers/add/AddOid4Vp.tsx) | — |
| [`/:realm/identity-providers/keycloak-oidc/add`](../js/apps/admin-ui/src/identity-providers/routes/IdentityProviderKeycloakOidc.tsx#L11) | 新增 OIDC 提供商 | [AddOpenIdConnect](../js/apps/admin-ui/src/identity-providers/add/AddOpenIdConnect.tsx) | — |
| [`/:realm/identity-providers/:providerId/add`](../js/apps/admin-ui/src/identity-providers/routes/IdentityProviderCreate.tsx#L14) | 新增其他提供商 | [AddIdentityProvider](../js/apps/admin-ui/src/identity-providers/add/AddIdentityProvider.tsx) | — |
| [`/:realm/identity-providers/:providerId/:alias/:tab`](../js/apps/admin-ui/src/identity-providers/routes/IdentityProvider.tsx#L23) | 身份提供商详情 | [DetailSettings](../js/apps/admin-ui/src/identity-providers/add/DetailSettings.tsx) | `settings`、`mappers`、`organizations`、`permissions`、`events` |
| [`/:realm/identity-providers/oauth2/add`](../js/apps/admin-ui/src/identity-providers/routes/IdentityProviderOAuth2.tsx#L7) | 新增 OAuth 2.0 提供商 | [AddOAuth2](../js/apps/admin-ui/src/identity-providers/add/AddOAuth2.tsx) | — |

### 用户联邦（11）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/user-federation`](../js/apps/admin-ui/src/user-federation/routes/UserFederation.tsx#L11) | 联邦提供商列表 | [UserFederationSection](../js/apps/admin-ui/src/user-federation/UserFederationSection.tsx) | — |
| [`/:realm/user-federation/kerberos`](../js/apps/admin-ui/src/user-federation/routes/UserFederationsKerberos.tsx#L11) | 联邦提供商列表 | [UserFederationSection](../js/apps/admin-ui/src/user-federation/UserFederationSection.tsx) | — |
| [`/:realm/user-federation/kerberos/new`](../js/apps/admin-ui/src/user-federation/routes/NewKerberosUserFederation.tsx#L13) | 新增Kerberos 设置 | [UserFederationKerberosSettings](../js/apps/admin-ui/src/user-federation/UserFederationKerberosSettings.tsx) | — |
| [`/:realm/user-federation/kerberos/:id`](../js/apps/admin-ui/src/user-federation/routes/UserFederationKerberos.tsx#L16) | Kerberos 设置 | [UserFederationKerberosSettings](../js/apps/admin-ui/src/user-federation/UserFederationKerberosSettings.tsx) | — |
| [`/:realm/user-federation/ldap`](../js/apps/admin-ui/src/user-federation/routes/UserFederationsLdap.tsx#L11) | 联邦提供商列表 | [UserFederationSection](../js/apps/admin-ui/src/user-federation/UserFederationSection.tsx) | — |
| [`/:realm/user-federation/ldap/new`](../js/apps/admin-ui/src/user-federation/routes/NewLdapUserFederation.tsx#L13) | 新建 LDAP 提供商 | [CreateUserFederationLdapSettings](../js/apps/admin-ui/src/user-federation/CreateUserFederationLdapSettings.tsx) | — |
| [`/:realm/user-federation/ldap/:id`](../js/apps/admin-ui/src/user-federation/routes/UserFederationLdap.tsx#L19) | LDAP 设置和映射器 | [UserFederationLdapSettings](../js/apps/admin-ui/src/user-federation/UserFederationLdapSettings.tsx) | — |
| [`/:realm/user-federation/ldap/:id/:tab`](../js/apps/admin-ui/src/user-federation/routes/UserFederationLdap.tsx#L29) | LDAP 设置和映射器 | [UserFederationLdapSettings](../js/apps/admin-ui/src/user-federation/UserFederationLdapSettings.tsx) | `settings`、`mappers` |
| [`/:realm/user-federation/ldap/:id/mappers/:mapperId`](../js/apps/admin-ui/src/user-federation/routes/UserFederationLdapMapper.tsx#L17) | LDAP 映射器详情 | [LdapMapperDetails](../js/apps/admin-ui/src/user-federation/ldap/mappers/LdapMapperDetails.tsx) | — |
| [`/:realm/user-federation/:providerId/new`](../js/apps/admin-ui/src/user-federation/routes/NewCustomUserFederation.tsx#L17) | 新增自定义联邦提供商 | [CustomProviderSettings](../js/apps/admin-ui/src/user-federation/custom/CustomProviderSettings.tsx) | — |
| [`/:realm/user-federation/:providerId/:id`](../js/apps/admin-ui/src/user-federation/routes/CustomUserFederation.tsx#L18) | 自定义联邦提供商 | [CustomProviderSettings](../js/apps/admin-ui/src/user-federation/custom/CustomProviderSettings.tsx) | — |

### Realm 设置（19）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/realm-settings`](../js/apps/admin-ui/src/realm-settings/routes/RealmSettings.tsx#L29) | 域配置 | [RealmSettingsSection](../js/apps/admin-ui/src/realm-settings/RealmSettingsSection.tsx) | — |
| [`/:realm/realm-settings/:tab`](../js/apps/admin-ui/src/realm-settings/routes/RealmSettings.tsx#L39) | 域配置 | [RealmSettingsSection](../js/apps/admin-ui/src/realm-settings/RealmSettingsSection.tsx) | `general`、`login`、`email`、`themes`、`keys`、`events`、`localization`、`security-defenses`、`sessions`、`tokens`、`client-policies`、`user-profile`、`user-registration` |
| [`/:realm/realm-settings/keys/:tab`](../js/apps/admin-ui/src/realm-settings/routes/KeysTab.tsx#L16) | 域配置 | [RealmSettingsSection](../js/apps/admin-ui/src/realm-settings/RealmSettingsSection.tsx) | `list`、`providers` |
| [`/:realm/realm-settings/keys/providers/:id/:providerType/settings`](../js/apps/admin-ui/src/realm-settings/routes/KeyProvider.tsx#L27) | 密钥提供商设置 | [KeyProviderForm](../js/apps/admin-ui/src/realm-settings/keys/key-providers/KeyProviderForm.tsx) | — |
| [`/:realm/realm-settings/client-policies/:tab`](../js/apps/admin-ui/src/realm-settings/routes/ClientPolicies.tsx#L16) | 域配置 | [RealmSettingsSection](../js/apps/admin-ui/src/realm-settings/RealmSettingsSection.tsx) | `profiles`、`policies` |
| [`/:realm/realm-settings/client-policies/:tab/add-profile`](../js/apps/admin-ui/src/realm-settings/routes/AddClientProfile.tsx#L14) | 新增客户端策略配置文件 | [ClientProfileForm](../js/apps/admin-ui/src/realm-settings/ClientProfileForm.tsx) | — |
| [`/:realm/realm-settings/client-policies/:profileName/add-executor`](../js/apps/admin-ui/src/realm-settings/routes/AddExecutor.tsx#L14) | 新增客户端策略执行器 | [ExecutorForm](../js/apps/admin-ui/src/realm-settings/ExecutorForm.tsx) | — |
| [`/:realm/realm-settings/client-policies/:profileName/edit-profile`](../js/apps/admin-ui/src/realm-settings/routes/ClientProfile.tsx#L14) | 客户端策略配置文件 | [ClientProfileForm](../js/apps/admin-ui/src/realm-settings/ClientProfileForm.tsx) | — |
| [`/:realm/realm-settings/client-policies/:profileName/edit-profile/:executorName`](../js/apps/admin-ui/src/realm-settings/routes/Executor.tsx#L15) | 客户端策略执行器 | [ExecutorForm](../js/apps/admin-ui/src/realm-settings/ExecutorForm.tsx) | — |
| [`/:realm/realm-settings/client-policies/policies/add-client-policy`](../js/apps/admin-ui/src/realm-settings/routes/AddClientPolicy.tsx#L11) | 新增客户端策略 | [NewClientPolicy](../js/apps/admin-ui/src/realm-settings/NewClientPolicy.tsx) | — |
| [`/:realm/realm-settings/client-policies/:policyName/edit-policy`](../js/apps/admin-ui/src/realm-settings/routes/EditClientPolicy.tsx#L14) | 编辑客户端策略 | [NewClientPolicy](../js/apps/admin-ui/src/realm-settings/NewClientPolicy.tsx) | — |
| [`/:realm/realm-settings/client-policies/:policyName/edit-policy/create-condition`](../js/apps/admin-ui/src/realm-settings/routes/AddCondition.tsx#L16) | 新增策略条件 | [NewClientPolicyCondition](../js/apps/admin-ui/src/realm-settings/NewClientPolicyCondition.tsx) | — |
| [`/:realm/realm-settings/client-policies/:policyName/edit-policy/:conditionName/edit-condition`](../js/apps/admin-ui/src/realm-settings/routes/EditCondition.tsx#L17) | 编辑策略条件 | [NewClientPolicyCondition](../js/apps/admin-ui/src/realm-settings/NewClientPolicyCondition.tsx) | — |
| [`/:realm/realm-settings/user-profile/:tab`](../js/apps/admin-ui/src/realm-settings/routes/UserProfile.tsx#L20) | 域配置 | [RealmSettingsSection](../js/apps/admin-ui/src/realm-settings/RealmSettingsSection.tsx) | `attributes`、`attributes-group`、`unmanaged-attributes`、`json-editor` |
| [`/:realm/realm-settings/user-profile/attributes/add-attribute`](../js/apps/admin-ui/src/realm-settings/routes/AddAttribute.tsx#L13) | 新增用户属性配置 | [NewAttributeSettings](../js/apps/admin-ui/src/realm-settings/NewAttributeSettings.tsx) | — |
| [`/:realm/realm-settings/user-profile/attributes/:attributeName/edit-attribute`](../js/apps/admin-ui/src/realm-settings/routes/Attribute.tsx#L14) | 用户属性配置 | [NewAttributeSettings](../js/apps/admin-ui/src/realm-settings/NewAttributeSettings.tsx) | — |
| [`/:realm/realm-settings/user-profile/attributesGroup/new`](../js/apps/admin-ui/src/realm-settings/routes/NewAttributesGroup.tsx#L15) | 新增用户属性组配置 | [AttributesGroupDetails](../js/apps/admin-ui/src/realm-settings/user-profile/AttributesGroupDetails.tsx) | — |
| [`/:realm/realm-settings/user-profile/attributesGroup/edit/:name`](../js/apps/admin-ui/src/realm-settings/routes/EditAttributesGroup.tsx#L16) | 编辑用户属性组配置 | [AttributesGroupDetails](../js/apps/admin-ui/src/realm-settings/user-profile/AttributesGroupDetails.tsx) | — |
| [`/:realm/realm-settings/themes/:tab`](../js/apps/admin-ui/src/realm-settings/routes/ThemesTab.tsx#L16) | 域配置 | [RealmSettingsSection](../js/apps/admin-ui/src/realm-settings/RealmSettingsSection.tsx) | `settings`、`quickTheme` |

### 事件（2）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/events`](../js/apps/admin-ui/src/events/routes/Events.tsx#L16) | 用户和管理事件 | [EventsSection](../js/apps/admin-ui/src/events/EventsSection.tsx) | — |
| [`/:realm/events/:tab`](../js/apps/admin-ui/src/events/routes/Events.tsx#L26) | 用户和管理事件 | [EventsSection](../js/apps/admin-ui/src/events/EventsSection.tsx) | `user-events`、`admin-events` |

### 会话（1）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/sessions`](../js/apps/admin-ui/src/sessions/routes/Sessions.tsx#L11) | 在线会话与会话管理 | [SessionsSection](../js/apps/admin-ui/src/sessions/SessionsSection.tsx) | — |

### 工作流（2）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/workflows`](../js/apps/admin-ui/src/workflows/routes/Workflows.tsx#L11) | 工作流列表 | [WorkflowsSection](../js/apps/admin-ui/src/workflows/WorkflowsSection.tsx) | — |
| [`/:realm/workflows/:mode/:id`](../js/apps/admin-ui/src/workflows/routes/WorkflowDetail.tsx#L15) | 创建、编辑或复制工作流 | [WorkflowDetailForm](../js/apps/admin-ui/src/workflows/WorkflowDetailForm.tsx) | `update`、`copy`、`create` |

### 动态页面扩展（3）

| 相对路由 | 页面 | 组件 | 子页或参数 |
| --- | --- | --- | --- |
| [`/:realm/page-section/:providerId/:id`](../js/apps/admin-ui/src/page/routes.tsx#L21) | 自定义页面详情 | [Page](../js/apps/admin-ui/src/page/Page.tsx) | — |
| [`/:realm/page-section/:providerId/add`](../js/apps/admin-ui/src/page/routes.tsx#L30) | 新增自定义页面详情 | [Page](../js/apps/admin-ui/src/page/Page.tsx) | — |
| [`/:realm?/page-section/:providerId`](../js/apps/admin-ui/src/page/routes.tsx#L12) | 自定义页面列表 | [PageList](../js/apps/admin-ui/src/page/PageList.tsx) | — |

### 特殊路由与非独立入口

- `*` 兜底页面是 [PageNotFoundSection](../js/apps/admin-ui/src/PageNotFoundSection.tsx)，缺少权限时还可能看到 [ForbiddenSection](../js/apps/admin-ui/src/ForbiddenSection.tsx)。
- [OrgGroupsRoute](../js/apps/admin-ui/src/groups/routes/Groups.tsx#L22) 用于生成组织组地址，但不在 `groups/routes.ts` 中独立注册，页面可由组织详情的 `/:realm/organizations/:id/:tab/*` 承接。
- [客户端目录的 PermissionConfigurationDetailRoute](../js/apps/admin-ui/src/clients/routes/PermissionConfigurationDetails.tsx#L20) 未列入客户端路由数组，不要与管理权限模块实际注册的同名路由混淆。
- 弹窗、向导中的步骤及未分配路径的局部组件不重复计作路由；当前用户能否看到操作按钮不由路径本身决定。

<a id="helpers"></a>

## 5. 浏览器辅助页面和运行时工具

| 页面 | 入口或触发条件 | 实现 |
| --- | --- | --- |
| OIDC 会话检查 iframe | `/realms/{realm}/protocol/openid-connect/login-status-iframe.html` | [login-status-iframe.ftl](../services/src/main/resources/org/keycloak/protocol/oidc/endpoints/login-status-iframe.ftl) |
| 第三方 Cookie 检测 | `/realms/{realm}/protocol/openid-connect/3p-cookies/step1.html` 与 `step2.html` | [第一步](../services/src/main/resources/org/keycloak/protocol/oidc/endpoints/3p-cookies-step1.html)、[第二步](../services/src/main/resources/org/keycloak/protocol/oidc/endpoints/3p-cookies-step2.html) |
| OIDC 表单自动回传 | 授权响应使用 `form_post` 或 `form_post.jwt` | [普通表单](../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCRedirectUriBuilder.java#L176)、[JWT 表单](../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCRedirectUriBuilder.java#L283)，由 Java 输出 HTML |
| 主机名调试 | `/realms/{realm}/hostname-debug`，需显式开启 | [debug-hostname-settings.ftl](../quarkus/runtime/src/main/resources/theme-resources/templates/debug-hostname-settings.ftl) |
| 管理监听器首页 | 管理监听器根路径，仅在该接口可用时 | [KeycloakRecorder.getManagementHandler](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/KeycloakRecorder.java#L139) |
| Swagger UI | 管理接口 `/openapi/ui`，需启用相应特性与选项 | [OpenApiDistTest](../quarkus/tests/integration/src/test/java/org/keycloak/it/cli/dist/OpenApiDistTest.java#L75) |

<a id="fragments"></a>

## 6. 登录主题里的其他文件

下表与欢迎页、31 个枚举模板和 8 个直接渲染模板合计覆盖 `base/login` 中的 58 个 `.ftl` 文件。
它们不应当被拼接到浏览器地址上，邮件主题及自定义主题不在本清单内。

| 文件 | 用途 |
| --- | --- |
| [alert.ftl](../themes/src/main/resources/theme/base/login/alert.ftl) | 提示消息 |
| [aside.ftl](../themes/src/main/resources/theme/base/login/aside.ftl) | 侧栏区域 |
| [buttons.ftl](../themes/src/main/resources/theme/base/login/buttons.ftl) | 通用按钮 |
| [cli_splash.ftl](../themes/src/main/resources/theme/base/login/cli_splash.ftl) | 命令行字符画，非 HTML 页面 |
| [divider.ftl](../themes/src/main/resources/theme/base/login/divider.ftl) | 分隔线 |
| [field.ftl](../themes/src/main/resources/theme/base/login/field.ftl) | 表单字段 |
| [footer.ftl](../themes/src/main/resources/theme/base/login/footer.ftl) | 页脚 |
| [header.ftl](../themes/src/main/resources/theme/base/login/header.ftl) | 页头 |
| [language-selector.ftl](../themes/src/main/resources/theme/base/login/language-selector.ftl) | 语言选择 |
| [otp-credential.ftl](../themes/src/main/resources/theme/base/login/otp-credential.ftl) | OTP 凭据卡片 |
| [passkeys.ftl](../themes/src/main/resources/theme/base/login/passkeys.ftl) | 通行密钥交互 |
| [password-commons.ftl](../themes/src/main/resources/theme/base/login/password-commons.ftl) | 密码输入共用逻辑 |
| [password-validation.ftl](../themes/src/main/resources/theme/base/login/password-validation.ftl) | 密码校验提示 |
| [qr-code.ftl](../themes/src/main/resources/theme/base/login/qr-code.ftl) | 二维码展示 |
| [register-commons.ftl](../themes/src/main/resources/theme/base/login/register-commons.ftl) | 注册表单共用逻辑 |
| [social-providers.ftl](../themes/src/main/resources/theme/base/login/social-providers.ftl) | 第三方身份入口 |
| [template.ftl](../themes/src/main/resources/theme/base/login/template.ftl) | 通用页面布局 |
| [user-profile-commons.ftl](../themes/src/main/resources/theme/base/login/user-profile-commons.ftl) | 动态用户资料字段 |

另有跨主题复用的 [theme-resources.ftl](../services/src/main/resources/theme-resources/templates/theme-resources.ftl)，以及 [base/account/index.ftl](../themes/src/main/resources/theme/base/account/index.ftl) 基础模板，都不是新的默认菜单页面。
