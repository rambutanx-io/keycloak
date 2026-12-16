# 09｜横向拆解：管理控制台的 displayName 如何读写

[上一篇：令牌响应](08-token.md) · [总览](README.md) · [下一篇：测试与延伸](10-tests.md)

目标：离开 OIDC 主线，跟踪管理员保存 Realm 显示名称的一次操作。
只跟踪 `displayName`，不要与 URL 使用的 `realm` 名称、内部 `id` 或 `displayNameHtml` 混用。

## 第一步：从输入框追到实际请求

在 [GeneralTab.tsx](../js/apps/admin-ui/src/realm-settings/GeneralTab.tsx#L301) 找 `name="displayName"`，向上看 `onSubmit` 及 `await save({ ...data, upConfig })`。
这里的 `save` 是父组件传入的回调，继续看 [RealmSettingsTabs.tsx](../js/apps/admin-ui/src/realm-settings/RealmSettingsTabs.tsx#L232)。
它转换表单值，合并已有 Realm 数据，最终通过 `fetchWithError()` 发送请求。

```text
控制台 General 页：PUT /admin/realms/{realm}/ui-ext
标准管理 API：     PUT /admin/realms/{realm}
```

这是本例最容易跟错的地方。
[管理客户端的 realms.update](../js/libs/keycloak-admin-client/src/resources/realms.ts#L50) 描述标准更新，但这里的 [General 页提交地址](../js/apps/admin-ui/src/realm-settings/RealmSettingsTabs.tsx#L277) 还多了 `/ui-ext`。
两条路径稍后才会汇合。

## 第二步：拆开管理路由与 UI 扩展

1. [AdminRoot.getRealmsAdmin()](../services/src/main/java/org/keycloak/services/resources/admin/AdminRoot.java#L252) 匹配 `/admin/realms`，处理管理请求认证并创建 `RealmsAdminResource`。
2. [RealmsAdminResource.getRealmAdmin()](../services/src/main/java/org/keycloak/services/resources/admin/RealmsAdminResource.java#L220) 按名称取得目标 Realm，设置上下文，创建该域的权限评估器及管理事件对象。
3. [RealmAdminResource.extension()](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L667) 根据剩余路径 `ui-ext` 查找 `AdminRealmResourceProvider`。
4. [注册文件](../rest/admin-ui-ext/src/main/resources/META-INF/services/org.keycloak.services.resources.admin.ext.AdminRealmResourceProviderFactory#L18) 指向 [AdminExtProvider](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AdminExtProvider.java)，其 `getId()` 返回 `ui-ext`，`isSupported()` 取决于 `ADMIN_V3` 特性。
5. [AdminExtResource.realm()](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AdminExtResource.java#L74) 返回 `UIRealmResource`，由 [updateRealm()](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/UIRealmResource.java#L71) 处理 PUT 请求。

这里能复用 [03](03-session-spi.md) 的读法，但这次工厂和 Provider 是同一个类，`create()` 返回 `this`。
原先从 `services/` 开始的调用在 `rest/admin-ui-ext/` 找到扩展实现。

## 第三步：两条更新路径在何处汇合

[UIRealmRepresentation](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/model/UIRealmRepresentation.java#L25) 继承 [RealmRepresentation](../core/src/main/java/org/keycloak/representations/idm/RealmRepresentation.java#L265)，额外携带用户配置 `upConfig`。
UI 资源先调用 `delegate.updateRealm(rep)`，成功后再处理用户配置。
标准管理请求则直接进入下面的公共方法。

```text
UIRealmResource.updateRealm ──委托──┐
标准 PUT ──────────────────────────┴→ RealmAdminResource.updateRealm
                                      → RepresentationToModel.updateRealm
                                      → DefaultExportImportManager.updateRealm
                                      → realm.setDisplayName(...)
```

- [RealmAdminResource.updateRealm()](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L484) 先 `requireManageRealm()`，完成参数检查，再做模型更新、同步事件和管理事件处理，成功时返回 `204 No Content`。
- [RepresentationToModel.updateRealm()](../server-spi-private/src/main/java/org/keycloak/models/utils/RepresentationToModel.java#L311) 只有一行委托，沿 [DefaultDatastoreProvider.getExportImportManager()](../model/storage-private/src/main/java/org/keycloak/storage/datastore/DefaultDatastoreProvider.java#L274) 找到真正实现。
- [DefaultExportImportManager.updateRealm()](../model/storage-private/src/main/java/org/keycloak/storage/datastore/DefaultExportImportManager.java#L850) 对 `rep.getDisplayName() != null` 才调用 setter，因此这个字段传入 `null` 和传入空字符串走的不是同一分支。

## 第四步：从接口追到数据库列，再反向读回

在 [04](04-discovery-and-realm.md) 中我们看到两个包都有 `RealmAdapter`。
更新时沿默认的缓存加 JPA 路径，两个实现可能先后被调用。

| 层次 | 写入时做什么 | 读取时做什么 |
| --- | --- | --- |
| [缓存 RealmAdapter](../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmAdapter.java#L153) | `getDelegateForUpdate()` 首次登记缓存失效并取得更新委托，随后转发 setter | 已更新就读委托，否则读缓存 |
| [JPA RealmAdapter](../model/jpa/src/main/java/org/keycloak/models/jpa/RealmAdapter.java#L150) | `realm.setDisplayName(displayName)` | `realm.getDisplayName()` |
| [RealmEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/RealmEntity.java#L143) | 由 JPA 映射到 `REALM.DISPLAY_NAME` | 提供持久化属性 |

调用实体的 setter 不代表此刻已经提交数据库事务，事务结束回看 [03](03-session-spi.md)。
读回时，拥有查看权限的调用进入 [RealmAdminResource.getRealm()](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L433)，[ModelToRepresentation](../server-spi-private/src/main/java/org/keycloak/models/utils/ModelToRepresentation.java#L498) 再把 `realm.getDisplayName()` 写回响应对象。

## 自检：测试覆盖到哪一层

[RealmAttributesTest.updateRealmAttributes()](../tests/base/src/test/java/org/keycloak/tests/admin/realm/RealmAttributesTest.java#L237) 先保存并读回 `dn1`，再保存并读回 `dn2`，同时断言两次 Realm 更新事件。
它走标准管理客户端，能验证公共更新与读回逻辑，但不能单独证明 React 表单或 `/ui-ext` 的提交行为正确。
如果这个测试通过而页面仍未保存，优先对照 `save` 里合并后的请求体、目标地址和扩展层的委托位置。
