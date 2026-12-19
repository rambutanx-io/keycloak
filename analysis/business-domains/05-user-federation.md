# 05｜用户联邦与外部存储

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/user-federation.adoc)

**公司已经有 LDAP 账号，接入 Keycloak 后谁保管密码，谁决定应用角色？**

用户联邦把外部用户库接到 Keycloak 的 `UserModel` 接口后面。
本例使用 LDAP 目录验证员工密码，Keycloak 为员工配置额外验证与角色，订单应用只接入一个 OIDC 发行者。
完整参数和登录时序见 [用户联邦独立专题](../15-user-federation.md)。

## 四个配置决定四件不同的事

| 设置 | 决定什么 | 容易误判的地方 |
| --- | --- | --- |
| 连接与 Bind DN | 查询账号能否读取用户及组 | 测试绑定成功不代表某个员工的密码正确 |
| Users DN、过滤器和 UUID 属性 | 哪些人可被定位和持续关联 | 改搜索范围可能使已导入用户不再能被校验 |
| Import Users 与 Edit Mode | 本地是否保留副本，修改落在何处 | 导入用户资料不会复制 LDAP 密码，`UNSYNCED` 后续可形成本地密码 |
| Group / Role Mapper | 成员关系如何变成组或角色 | `IMPORT` 主要在初次导入时分配，不能推断每次同步都会重算 |

## 从目录到应用

1. 在 **User federation** 创建只读 LDAP 提供商，配置加密连接、信任、最小读取权限和范围，保留独立的本地运维账号。
2. 用两个不同组成员身份做对照，先在 Users 定位唯一用户，再将 `order-readers` 接到指定 Keycloak 组并为该组赋予 `orders-api` 的 `orders.read`。
3. 在 `orders-web` 的作用域评估中验证客户端角色和 `aud`，最后通过实际授权码流程访问 API。
4. 移出目录组再检查新令牌；若权限仍在，分开查 Mapper 模式、缓存、本地直接授予和上级组继承。

## 源码与验收

从 [UserStorageManager.getUserByAttribute()](../../model/storage-private/src/main/java/org/keycloak/storage/UserStorageManager.java#L1313) 看本地优先和按能力遍历外部提供商；已导入用户还可能走 [UserStorageManager.validateFederatedUser()](../../model/storage-private/src/main/java/org/keycloak/storage/UserStorageManager.java#L137)。
[LDAPStorageProvider.isValid()](../../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java#L953) 判断是否接手密码，[LDAPOperationManager.authenticate()](../../federation/ldap/src/main/java/org/keycloak/storage/ldap/idm/store/ldap/LDAPOperationManager.java#L539) 使用用户 DN 验证，查询账号和员工身份不是同一个主体。
[GroupLDAPStorageMapper.proxy()](../../federation/ldap/src/main/java/org/keycloak/storage/ldap/mappers/membership/group/GroupLDAPStorageMapper.java#L657) 决定是否在读组时合并目录关系，[RoleUtils.getDeepUserRoleMappings()](../../server-spi/src/main/java/org/keycloak/models/utils/RoleUtils.java#L237) 才进一步得到有效角色。

用 [LDAPGroupMapperFgapTest.testFlatGroupsUnderCustomPath()](../../tests/base/src/test/java/org/keycloak/tests/federation/ldap/LDAPGroupMapperFgapTest.java#L152) 核对组路径，再到 [LDAPGroupMapperFgapTest.assertLoginAndTokens()](../../tests/base/src/test/java/org/keycloak/tests/federation/ldap/LDAPGroupMapperFgapTest.java#L256) 比较登录与刷新。
这里验证的是 Keycloak 的用户模型与令牌，业务 API 的订单归属约束仍需应用单独验证。

关联领域：[02 访问授权与权限决策](02-authorization.md) · [06 身份代理与外部账号关联](06-identity-brokering.md) · [19 身份供应、SCIM 与账号同步](19-identity-provisioning.md)。
