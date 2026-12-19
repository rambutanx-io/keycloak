# 02｜访问授权与权限决策

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/authorization-services/overview.adoc)

**Alice 有订单读取角色，为什么仍然不能读取另一家企业的订单？**

一个完整的授权问题需要主体、操作、资源和上下文。
`orders.read` 表达读取资格，`tenantId` 和订单归属决定可访问的具体对象，最终决定必须在服务端执行。

## 三种落地方式

| 方式 | 在 Keycloak 配置什么 | API 还要做什么 |
| --- | --- | --- |
| 基于角色的控制（RBAC） | 用户或组分配客户端角色，通过作用域和 Mapper 输出令牌 | 验证令牌并核对角色、组织和订单归属 |
| Authorization Services / UMA | 在资源服务器定义资源、操作范围、策略和权限 | 根据授权结果或 RPT 限制具体资源访问 |
| AuthZEN | 使用已配置的资源、范围和策略，开放标准决策接口 | 以获准的调用者查询 `subject/resource/action/context` 并执行 `decision` |

AuthZEN 在当前仓库为[实验特性](../../common/src/main/java/org/keycloak/common/Profile.java#L62)，并非所有部署都开放。
以上方案面向业务资源；管理哪些用户或客户端属于 [管理权限](25-administration.md)。

## 示例：把“读订单”配置到可执行规则

1. 在 **Clients → orders-api → Roles** 创建 `orders.read`，给指定组分配角色；不要把所有登录用户加入该组。
2. 在 `orders-web` 允许的角色范围中加入目标角色，确认访问令牌的 `aud` 包含 `orders-api`。
3. 如果使用细粒度授权，在 `orders-api` 的 **Authorization** 下定义资源、操作 `read`、角色策略，以及连接资源与策略的权限。
4. 应用根据可信身份确定当前企业，只查询该企业拥有的订单；同时检查策略结果，不以请求参数中的企业名代替成员资格。

## 追踪决策来源

- [RoleUtils.getDeepUserRoleMappings()](../../server-spi/src/main/java/org/keycloak/models/utils/RoleUtils.java#L237) 汇总直接、组及复合角色，[TokenManager.getAccess()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L601) 再按当前客户端的角色范围筛选。
- 管理端模拟评估从 [PolicyEvaluationService.evaluate()](../../services/src/main/java/org/keycloak/authorization/admin/PolicyEvaluationService.java#L121) 进入，UMA 的实际请求由 [AuthorizationTokenService.authorize()](../../services/src/main/java/org/keycloak/authorization/authorization/AuthorizationTokenService.java#L207) 处理，二者输入上下文可能不同。
- [RolePolicyProvider.evaluate()](../../authz/policy/common/src/main/java/org/keycloak/authorization/policy/provider/role/RolePolicyProvider.java#L87) 是角色策略的判断点，[AuthZenResource.evaluateSingle()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L149) 则是标准决策 API 中单项请求的入口。

## 验收与边界

固定订单和操作，比较有角色、无角色以及另一组织的同角色用户，再让同一用户尝试尚未获批的写操作。
先用 [RolePolicyTest.testUserWithGroupRole()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/authz/RolePolicyTest.java#L129) 核对组继承，再用 [AuthZenEvaluationTest.testContextMismatchDeniesAccess()](../../authzen/tests/base/src/test/java/org/keycloak/tests/authzen/AuthZenEvaluationTest.java#L183) 看上下文差异。
这两类测试都不能替代业务 API 的跨租户数据访问测试。

关联领域：[07 组织、成员与企业身份上下文](07-organizations.md) · [11 令牌签发、刷新与撤销](11-tokens.md) · [12 客户端、协议与作用域管理](12-clients.md)。
