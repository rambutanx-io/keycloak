# 14｜账户控制台与用户自助服务

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/account-console.adoc)

**员工更换设备、检查已授权应用或修正个人资料时，哪些操作可以自己完成？**

账户控制台面向当前登录用户，不是一个权限较小的 Admin Console。
同一个 `/realms/{realm}/account/` 前缀既可返回用户界面，也可处理账户 API 请求，先区分 HTML 导航和 JSON 数据访问。

## 三条用户旅程

| 用户操作 | 浏览器中的相对路径 | 期待的结果 |
| --- | --- | --- |
| 更新个人资料 | `/account/` | 只可修改 User Profile 对用户开放的字段，外部目录只读字段仍受限 |
| 更换认证器、查看设备 | `/account/account-security/signing-in` 与 `/account/account-security/device-activity` | 登记或移除凭据、检查并注销对应会话，必要时重新认证 |
| 查看第三方访问 | `/account/applications` 与 `/account/account-security/linked-accounts` | 区分本域下游应用授权和上游身份关联，不能把两者当成同一条连接 |

完整地址需在表中相对路径前加 `/realms/{realm}`，其余组织、组、共享资源和数字凭证页见 [账户页面索引](../13-default-pages.md#account)。

## 从页面到数据

1. [AccountLoader.getAccountService()](../../services/src/main/java/org/keycloak/services/resources/account/AccountLoader.java#L75) 按请求媒体类型及已选主题进入控制台或 REST 服务，[AccountConsole.getMainPage()](../../services/src/main/java/org/keycloak/services/resources/account/AccountConsole.java#L109) 返回 SPA 外壳。
2. 前端 [Root.tsx](../../js/apps/account-ui/src/root/Root.tsx) 按 [content.json](../../js/apps/account-ui/public/content.json) 和功能条件构造菜单，路径存在不等于当前用户一定可见。
3. [AccountRestService.account()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L138) 读取个人资料，[AccountRestService.updateAccount()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L158) 校验修改；设备相关调用由 [SessionResource.devices()](../../services/src/main/java/org/keycloak/services/resources/account/SessionResource.java#L95) 等处理。
4. 变更后分别刷新账户页面和业务应用，核实个人资料、会话状态与新签发令牌，而不是仅看前端提示。

## 验收与边界

准备只读属性和可编辑属性各一个，验证提交后只有后者改变；再让同一员工在两个设备登录，退出其中一个并确认另一个设备的预期行为。
[AccountRestServiceRolesTest.applicationsEndpointAccess()](../../tests/base/src/test/java/org/keycloak/tests/account/AccountRestServiceRolesTest.java#L77) 验证应用列表访问权限，[SessionRestServiceTest.testLogout()](../../tests/base/src/test/java/org/keycloak/tests/account/SessionRestServiceTest.java#L291) 核对注销操作。
自定义内容页、菜单隐藏和按钮状态都不能代替服务端对当前用户和目标资源的权限检查。

关联领域：[03 用户、用户资料与组管理](03-user-management.md) · [09 会话、设备与注销](09-sessions.md) · [13 用户同意与授权记录](13-consent.md)。
