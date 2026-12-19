# 07｜组织、成员与企业身份上下文

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/organizations.adoc)

**同一名顾问属于客户 A 和 B，登录后如何知道他正在为哪家企业工作？**

Organization 在同一 Realm 中组织企业成员、域名、组、邀请和身份提供商关系。
它可以帮助选择登录上下文，但不能自动替订单系统切换数据库分区。

## 配置一个供应商组织

1. 在目标 Realm 启用组织能力，新建 `supplier-a`，设置别名、企业域名和需要关联的 IdP。
2. 在 Members 中邀请新成员或关联已有用户；建立组织组并分配组织上下文需要的角色。
3. 选择成员类型后再测试移除操作，尤其注意托管账号的生命周期。
4. 检查客户端是否关联可选的 `organization` Client Scope 及相应协议 Mapper，再根据场景请求组织上下文。

| 选择 | 预期语义 |
| --- | --- |
| `organization` | 单一成员关系可直接选定；有多个可用组织时可能出现选择页 |
| `organization:supplier-a` | 明确请求该别名指向的组织并核对成员资格 |
| `organization:*` | 请求全部适用成员关系，不应被业务代码误解为已选择了唯一租户 |

[组织声明指南](../../docs/guides/server-admin/partials/organizations/mapping-organization-claims.adoc) 明确不同格式不能混合使用，组织 ID 和属性也不是默认全部返回。
当 API 需要稳定的组织内部 ID 时，显式配置 `Add organization id` 并检查实际 Access Token，不能依赖可修改的展示名称。

## 成员生命周期与源码

[托管成员](../../docs/guides/server-admin/partials/organizations/managing-members.adoc#L28) 的账号依附于其管理组织，从该组织移除成员或删除管理组织可能连同账号一起删除；非托管成员可在离开后保留 Realm 账号。
[OrganizationMemberResource.updateMembershipType()](../../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationMemberResource.java#L255) 是调整这种语义的管理入口，不要把它当成普通展示标签。
[JpaOrganizationProvider.addMember()](../../model/jpa/src/main/java/org/keycloak/organization/jpa/JpaOrganizationProvider.java#L201) 通过组织组维护关系，[OrganizationScope.valueOfScope()](../../services/src/main/java/org/keycloak/organization/protocol/mappers/oidc/OrganizationScope.java#L313) 解释范围，[OrganizationMembershipMapper.setClaim()](../../services/src/main/java/org/keycloak/organization/protocol/mappers/oidc/OrganizationMembershipMapper.java#L122) 生成协议输出。
组织组角色的输出位置要核对 [组织组 Mapper](../../docs/guides/server-admin/partials/organizations/managing-groups.adoc#L170)，不能默认与令牌顶层角色等价。

## 验收与边界

比较一名非成员、一名仅属于 A 的员工和一名跨组织顾问，请求同一订单时分别核对组织声明和 API 的业务数据过滤。
参考 [OrganizationInvitationTokenTest.testInvitationIsConsumedOnlyAfterConfirmation()](../../tests/base/src/test/java/org/keycloak/tests/organization/admin/OrganizationInvitationTokenTest.java#L95)、[OrganizationMemberTest.testDeleteUnmanagedMember()](../../tests/base/src/test/java/org/keycloak/tests/organization/member/OrganizationMemberTest.java#L406) 与 [OrganizationGroupIsolationTest.testOrgGroupsIsolatedBetweenOrganizations()](../../tests/base/src/test/java/org/keycloak/tests/organization/group/OrganizationGroupIsolationTest.java#L82)。

关联领域：[06 身份代理与外部账号关联](06-identity-brokering.md) · [08 多租户与 Realm 边界](08-multi-tenancy.md) · [02 访问授权与权限决策](02-authorization.md)。
