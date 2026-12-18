# NIST RBAC 模型

[规范索引](README.md) · [规范原文](https://csrc.nist.gov/projects/role-based-access-control) · 补充 · 模型映射

用角色、角色层次和用户组表达授权关系。

## 从功能到代码

1. [RoleUtils.expandCompositeRoles()](../../server-spi/src/main/java/org/keycloak/models/utils/RoleUtils.java#L137) 展开复合角色，[RoleUtils.hasRoleFromGroup()](../../server-spi/src/main/java/org/keycloak/models/utils/RoleUtils.java#L105) 查找组带来的角色。
2. [UserRealmRoleMappingMapper.setClaim()](../../services/src/main/java/org/keycloak/protocol/oidc/mappers/UserRealmRoleMappingMapper.java#L90) 负责把选中的 Realm 角色映射到令牌。
3. 授权服务的 [RolePolicyProvider.evaluate()](../../authz/policy/common/src/main/java/org/keycloak/authorization/policy/provider/role/RolePolicyProvider.java#L87) 则根据角色策略做决策。

用户拥有的角色、映射到某个令牌的角色、应用需要执行的角色检查是三个不同集合。

## 实现边界与验证

这里是模型概念对照，复合角色可以表达层次关系，但不能据此声称实现 ANSI RBAC 的全部约束与职责分离要求。

看 [RolePolicyTest.testUserWithGroupRole()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/authz/RolePolicyTest.java#L129) 和 [RolePolicyTest.testUserWithoutExpectedRole()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/authz/RolePolicyTest.java#L103)，比较组继承和直接缺失角色。
