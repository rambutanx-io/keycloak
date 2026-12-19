# 19｜身份供应、SCIM 与账号同步

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/scim.adoc)

**HR 发出员工入职和调岗消息后，谁创建用户、怎样防止重复、如何处理部分失败？**

供应系统主动维护目标系统里的身份数据，登录时不需要为每个字段实时回查 HR。
它与读取既有用户目录的 User Federation、转交上游完成登录的 Identity Brokering 解决不同问题。

## 先写清字段所有权

| 信息 | 推荐的单一写入来源 | 对账依据 |
| --- | --- | --- |
| 员工标识、在职状态 | HR 或身份治理系统 | 外部稳定标识与 Keycloak 资源 ID 的对应关系 |
| 部门或业务组 | 约定由目录或 SCIM 其中一方维护 | 实际成员集合差异，而非只比较人数 |
| 登录凭据 | Keycloak 或指定目录 | 不在普通资料同步中复制密码 |
| 应用角色 | 应用管理员或获准的自动化策略 | 有效角色及新签发令牌，不能只看同步返回码 |

## 用 SCIM 实现可重试的同步

1. 在 **Realm settings → General** 启用 SCIM，设置调用客户端的授权和目标受众，先读取 `/realms/{realm}/scim/v2/ServiceProviderConfig`、`Schemas` 与 `ResourceTypes`。
2. 创建用户前根据既定映射查找资源；建立后持久保存返回的 `id` 和来源标识，重试前先核对前次写入是否已经生效，不依赖展示名去重。
3. 分别更新 `/Users/{id}` 的属性与 `/Groups/{id}` 的成员，区分 PUT 的替换语义与 PATCH 的局部修改，逐项记录失败和重试结果。
4. 离职时先停止访问并核对会话和下游应用，再依据留存政策决定是否删除；不要把删除一条用户记录作为所有系统回收完成的证明。

## 实现与限制

[ScimRealmResourceFactory.create()](../../scim/services/src/main/java/org/keycloak/scim/services/ScimRealmResourceFactory.java#L36) 检查入口条件，[ScimRealmResource.resourceType()](../../scim/services/src/main/java/org/keycloak/scim/services/ScimRealmResource.java#L33) 解析资源类型，[ScimResourceTypeResource.patch()](../../scim/services/src/main/java/org/keycloak/scim/services/ScimResourceTypeResource.java#L235) 处理变更，用户与组再分别由 [UserResourceTypeProvider](../../scim/model/src/main/java/org/keycloak/scim/model/user/UserResourceTypeProvider.java) 和 [GroupResourceTypeProvider](../../scim/model/src/main/java/org/keycloak/scim/model/group/GroupResourceTypeProvider.java) 处理。
[当前特性表](../../common/src/main/java/org/keycloak/common/Profile.java#L200) 将 `SCIM_API` 列为默认特性，但[规范清单](../../docs/guides/securing-apps/specifications.adoc#L115) 仍标技术预览，且没有 `/Bulk` 端点。
这里分析 Keycloak 接收入站供应请求，不能据此假定它会自动向所有下游应用推送账号。

## 验收

对同一入职通知模拟响应丢失后的重放，确认只有一个正确关联的用户；再测试更名、移组、禁用和分页对账。
[UserTest.testCreateWithExternalId()](../../scim/tests/base/src/test/java/org/keycloak/tests/scim/tck/UserTest.java#L175) 与 [GroupTest.testPatch()](../../scim/tests/base/src/test/java/org/keycloak/tests/scim/tck/GroupTest.java#L124) 覆盖两种资源操作，协议字段和能力边界分别见 [RFC 7643](../standards/rfc-7643.md) 与 [RFC 7644](../standards/rfc-7644.md)。

关联领域：[03 用户、用户资料与组管理](03-user-management.md) · [04 身份生命周期管理](04-identity-lifecycle.md) · [05 用户联邦与外部存储](05-user-federation.md)。
