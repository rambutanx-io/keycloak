# 23｜主题、国际化与品牌定制

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/ui-customization/themes.adoc)

**供应商想要自己的登录页品牌和双语提示，需要改 Java 认证代码吗？**

文案、布局和认证规则是不同层次的变化。
先找页面归属，再选最小的修改层，避免为改一行提示而复制整个登录主题或更换认证器。

| 需求 | 优先修改的位置 | 不会自动发生的事 |
| --- | --- | --- |
| 只改某个 Realm 的一个翻译 | Realm settings → Localization 中的文本覆盖 | 不改变其他 Realm 的主题文件 |
| 改字体、按钮和页眉 | 自有主题的 CSS、资源和模板继承 | 不改变密码策略与流程步骤 |
| 改登录、账户、管理或邮件体验 | 先分清 Theme Type，再选择对应模板或前端应用 | 管理控制台和账户控制台不是逐页 FreeMarker 模板 |
| 要多一步身份验证 | 修改认证流程或实现认证器 | 把按钮隐藏不能强制服务端进行验证 |

## 实现与发布

1. 在 **Realm settings → Themes** 选择测试主题，检查客户端是否单独设置了 `login_theme`，按 [DefaultThemeSelectorProvider.getThemeName()](../../services/src/main/java/org/keycloak/theme/DefaultThemeSelectorProvider.java#L18) 判断最终选择。
2. 从 [默认模板索引](../13-default-pages.md) 找目标页面，例如 `login.ftl`、`login-otp.ftl`、`error.ftl`；优先继承而非整份复制，资源定位见 [DefaultThemeManager.loadTheme()](../../services/src/main/java/org/keycloak/theme/DefaultThemeManager.java#L127)。
3. 在 Realm 启用需要的语言并配置默认语言，[DefaultLocaleSelectorProvider.resolveLocale()](../../services/src/main/java/org/keycloak/locale/DefaultLocaleSelectorProvider.java#L46) 决定本次语言，域内文本查看 [RealmLocalizationResource.getRealmLocalizationTexts()](../../services/src/main/java/org/keycloak/services/resources/admin/RealmLocalizationResource.java#L197)。
4. 部署到每个节点并验证缓存策略，确认登录页、失败提示、必需动作与邮件使用同一套品牌和正确的语言。

## 验收与边界

分别以已保存语言偏好的用户、首次访问者、缺少目标翻译的语言和覆盖登录主题的客户端进入页面，比较实际文案及回退结果。
[RealmLocalizationResourceTest.getRealmLocalizationTextsWithFallback()](../../tests/base/src/test/java/org/keycloak/tests/admin/RealmLocalizationResourceTest.java#L78) 检查文本回退，[ThemeManagerClearCacheTest.clearCacheServesUpdatedTemplate()](../../tests/base/src/test/java/org/keycloak/tests/theme/ThemeManagerClearCacheTest.java#L115) 检查更新后的模板。
升级时应回归表单提交地址、错误渲染、键盘交互和必要字段，模板需要作为受信部署内容管理。

关联领域：[01 身份认证与单点登录](01-authentication.md) · [14 账户控制台与用户自助服务](14-account-console.md) · [25 管理权限、配置与交付](25-administration.md)。
