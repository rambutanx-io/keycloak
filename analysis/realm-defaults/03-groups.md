# 03｜Group：初始为空，默认组如何生效与撤销

[专题总览](README.md) · [用户](01-users.md) · [角色](04-roles.md) · [权限](05-permissions.md) · [实测步骤](06-verification.md)

**本次全新 `master` 和 `acme` 的组与默认组都是 0。**
`default-roles-acme` 是一个 Realm 复合角色，不是组；`realm-management` 是客户端，也不是管理组。

## 1. 四种容易混淆的组关系

| 名称 | 对象与来源 | 能否当作普通默认组 |
| --- | --- | --- |
| 普通 Realm 组 | 管理员创建的 `/staff`、`/staff/readers` 等层次结构，组可持有 Realm Role 和 Client Role | 可按需选入默认组列表，创建组本身不会自动选入 |
| 默认组 | Realm 对已有组 ID 的引用，不是独立的 Group 类型 | 表示后续符合条件的开户操作应加入该组 |
| 组织内部组 | Organization 实现维护的内部成员结构 | 不能当作普通业务组任意维护，见[组织内部组测试](../../tests/base/src/test/java/org/keycloak/tests/organization/group/OrganizationInternalGroupTest.java#L146) |
| 联邦组 | 例如经 LDAP Group Mapper 同步或按需读取的目录组 | 是否持久化、可写、随同步变化取决于[联邦配置](../15-user-federation.md) |

[GroupEntity](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/GroupEntity.java#L50) 用 `REALM_ID`、`PARENT_GROUP`、`NAME` 约束同层名称，`/staff/readers` 与 `/partners/readers` 可以是两个不同组。
维护脚本应保存组 ID 或无歧义的完整路径，而不是将显示名 `readers` 当成全局唯一键。

## 2. 默认组只是开户规则，不是对存量用户动态套用的筛选器

[RealmModel](../../server-spi/src/main/java/org/keycloak/models/RealmModel.java#L340) 声明默认组的读取、添加和删除方法，[RealmAdapter](../../model/jpa/src/main/java/org/keycloak/models/jpa/RealmAdapter.java#L818) 维护组 ID 集合。
在已存在的本地用户上设置或取消默认组，不会由这几个方法批量重写所有用户的组成员关系。

```mermaid
flowchart TB
    R[Realm acme] -->|REALM_DEFAULT_GROUPS| Child[子组 /staff/readers]
    Child -->|PARENT_GROUP| Parent[父组 /staff]
    Parent -->|GROUP_ROLE_MAPPING| Role[Realm Role: staff-reader]
    New[默认组启用后创建 Bob] -->|USER_GROUP_MEMBERSHIP| Child
    New -->|USER_ROLE_MAPPING| DR[default-roles-acme]
    Old[提前开户 Alice] -->|USER_ROLE_MAPPING| DR
    New -.->|通过父组有效继承| Role
```

| 实际关系 | JPA 表与入口 | 为什么要分开查 |
| --- | --- | --- |
| 默认组配置 | [REALM_DEFAULT_GROUPS](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/RealmEntity.java#L166) | 决定新用户的加入规则，不是当前成员清单 |
| 直接成员 | [USER_GROUP_MEMBERSHIP](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserGroupMembershipEntity.java#L48) | 记录用户实际加入的组，取消默认组不会自动移除这条关系 |
| 组获授角色 | [GROUP_ROLE_MAPPING](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/GroupRoleMappingEntity.java#L46) | 一个组角色调整可能影响大量成员及下级组成员 |
| 用户直接角色 | [USER_ROLE_MAPPING](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserRoleMappingEntity.java#L48) | 没有直接映射不代表用户没有通过组继承角色 |

### 2.1 复现 `/staff/readers` 示例

以下使用有相应权限的隔离测试域，`staff-reader`、`staff`、`readers` 都是人为创建的名字。

| 顺序 | HTTP 调用 | 请求体或操作 | 关键处理代码 |
| ---: | --- | --- | --- |
| 1 | `POST /admin/realms/acme/users` | 创建已有用户 Alice | [UsersResource.createUser()](../../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L143) |
| 2 | `POST /admin/realms/acme/groups` | `{"name":"staff"}`，保存返回的父组 ID | [GroupsResource.addTopLevelGroup()](../../services/src/main/java/org/keycloak/services/resources/admin/GroupsResource.java#L207) |
| 3 | `POST /admin/realms/acme/groups/{staffId}/children` | `{"name":"readers"}`，保存子组 ID | [GroupResource](../../services/src/main/java/org/keycloak/services/resources/admin/GroupResource.java#L244) |
| 4 | `POST /admin/realms/acme/roles` | `{"name":"staff-reader"}`，再查询完整角色表示 | [RoleContainerResource.createRole()](../../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L152) |
| 5 | `POST /admin/realms/acme/groups/{staffId}/role-mappings/realm` | 角色表示数组，授予**父组** | [RoleMapperResource.addRealmRoleMappings()](../../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L281) |
| 6 | `PUT /admin/realms/acme/default-groups/{readersId}` | 将**子组**选为默认组，不传角色数组 | [RealmAdminResource.addDefaultGroup()](../../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1272) |
| 7 | `POST /admin/realms/acme/users` | 创建新用户 Bob | [JpaUserProvider](../../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProvider.java#L141) |
| 8 | `DELETE /admin/realms/acme/default-groups/{readersId}` | 仅取消默认组配置，再创建 Claire | [RealmAdminResource.removeDefaultGroup()](../../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1295) |

`GET /admin/realms/acme/default-groups` 还要经过 `requireViewRealm()` 和逐组 `canView` 过滤，低权限账号看到空列表时，应先排除可见性问题。
添加与取消默认组检查 `requireManageRealm()`，不能因为具有用户管理权限就假定也能调整全域开户规则。

### 2.2 实测新旧用户差异

| 账号 | 创建时机 | 直接加入 `readers` | 有效 `staff-reader` | 取消默认组之后 |
| --- | --- | --- | --- | --- |
| Alice | 设置默认组前 | 否 | 否 | 未被追加入组 |
| Bob | 设置后 | 是 | 是，继承自父组 | 仍在组内，角色仍有效 |
| `service-account-sync` | 设置后为 `sync` 启用服务账号 | 是 | 是，继承自父组 | 实测覆盖创建时的分配，未单独复测取消后的该服务账号 |
| Claire | 取消后 | 否 | 否 | 不再自动加入 |

[UserAdapter.joinGroupImpl()](../../model/jpa/src/main/java/org/keycloak/models/jpa/UserAdapter.java#L479) 写入直接成员关系；[UserAdapter.hasRole()](../../model/jpa/src/main/java/org/keycloak/models/jpa/UserAdapter.java#L525) 除直接角色外还调用 [RoleUtils.hasRoleFromGroup()](../../server-spi/src/main/java/org/keycloak/models/utils/RoleUtils.java#L105) 向上检查父组。
因此 Bob 的组列表只列出 `readers`，但有效角色列表可包含父组的 `staff-reader`，不需要为他再分配同名直接角色。

## 3. 取消默认组、移出成员与撤销角色是三个操作

| 目标 | 操作 | 影响范围 |
| --- | --- | --- |
| 以后开户不再入组 | `DELETE /admin/realms/acme/default-groups/{readersId}` | 改开户规则，保留已有成员 |
| 让 Bob 退出子组 | `DELETE /admin/realms/acme/users/{bobId}/groups/{readersId}` | 修改指定用户的直接成员关系，见 [removeMembership()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1318) |
| 撤销整个父组的角色 | `DELETE /admin/realms/acme/groups/{staffId}/role-mappings/realm`，提交目标角色数组 | 改变所有沿该路径继承的成员，须检查其他组、直接角色和复合角色是否仍提供相同权限 |

若要求立即阻止业务访问，还要核对已经签发的令牌、应用会话及授权缓存，而不是只验证管理控制台里的组名消失。
[GroupMembershipMapper](../../services/src/main/java/org/keycloak/protocol/oidc/mappers/GroupMembershipMapper.java#L100) 是将组信息输出到 OIDC 声明的一条路径，创建默认组不会自动给任意业务 Token 附上 `groups`。

## 4. 两个例外

- **完整导入**：本次向另一隔离域导入默认组 `/starter` 和未声明 `groups`、角色的用户 `via-import`，默认组列表有 `starter`，用户直接组与直接 Realm Role 却均为空，原因见 [DefaultExportImportManager](../../model/storage-private/src/main/java/org/keycloak/storage/datastore/DefaultExportImportManager.java#L1048)。
- **外部适配器**：[AbstractUserAdapterFederatedStorage.getGroupsStream()](../../model/storage/src/main/java/org/keycloak/storage/adapter/AbstractUserAdapterFederatedStorage.java#L128) 可在读取时拼接默认组，不能把本地 JPA 的一次性写入行为推广到全部 User Storage SPI。

对应测试：[GroupTest.createAndTestGroups()](../../tests/base/src/test/java/org/keycloak/tests/admin/group/GroupTest.java#L533) 覆盖默认组设置与移除，[默认组权限过滤](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/fgap/GroupResourceTypeFilteringTest.java#L406)覆盖管理端可见性，[禁止无权加入管理组](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/rbac/RealmAdminAccessTest.java#L1725)覆盖高权限成员分配约束。
