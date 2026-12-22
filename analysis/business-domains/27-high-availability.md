# 27｜缓存、集群与高可用

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/high-availability/introduction.adoc)

**用户在节点 A 得到登录页，提交时落到节点 B，流程能继续吗？**

高可用必须同时回答登录进度能否接续、登录后的状态能否恢复、配置变更能否传播及数据库故障后数据是否一致。
仅把应用副本数从一改成三，不能证明这些目标已经成立。
深入实现可读[集群专题](../clustering/README.md)，其中把[会话落库](../clustering/01-stateless.md)、[配置失效传播](../clustering/06-invalidation.md)和[站点故障切换](../clustering/07-deployment.md)分开验证。

## 先按数据类型区分存储

| 数据 | 典型部署行为 | 发生故障时要问什么 |
| --- | --- | --- |
| Realm、用户、授权配置 | 节点本地缓存持久化数据，通过失效通知使其他节点重新读取 | 节点 B 是否仍使用老配置，数据库和失效传播分别健康吗？ |
| 认证进度 | 常规集群使用 `authenticationSessions`，特定配置也可走数据库 | 登录动作换节点后能否找回根会话和 `tabId`？ |
| 登录后的用户及客户端会话 | 默认持久化用户会话，可配合缓存 | 淘汰缓存与删除持久记录是否被误当成同一动作？ |
| 外部依赖 | 数据库、LDAP、上游 IdP、代理和 DNS | 应用节点仍健康时，整条身份链路是否可用？ |

## 从拓扑到演练

1. 对照 [缓存指南](../../docs/guides/server/caching.adoc#L29) 确认实际启动模式；默认 `start-dev` 使用本地缓存，不能用它证明多节点故障切换。
2. 先验证单集群内节点发现、数据库容量、会话访问和负载均衡，再考虑多个可用区或集群。
3. 在隔离测试环境让两次请求走不同节点，分别核对登录中途接续、已登录用户刷新、管理端修改后另一节点读到新值。
4. 若采用 [多集群 V2](../../docs/guides/high-availability/multi-cluster-v2/introduction.adoc)，额外核对同步数据库复制、提交延迟、时钟与外部流量切换，不能直接套用单集群假设。

## 对应的代码和证据

- [InfinispanUserSessionProviderFactory.create()](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanUserSessionProviderFactory.java#L110) 根据部署设置选择持久化或其他会话实现；认证阶段的存储选择另看 [Session 专题](../11-session-models.md)。
- [InfinispanClusterProvider.notify()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProvider.java#L185) 是集群通知入口之一，[ClusteredInvalidationTest.testRealmInvalidation()](../../tests/clustering/src/test/java/org/keycloak/tests/compatibility/ClusteredInvalidationTest.java#L40) 可用于定位跨节点配置失效场景。
- [ClusteredOAuthClientTest.testAccessTokenRefresh()](../../tests/clustering/src/test/java/org/keycloak/tests/compatibility/ClusteredOAuthClientTest.java#L60) 与 [AuthenticationSessionFailoverClusterTest.failoverDuringAuthentication()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/cluster/AuthenticationSessionFailoverClusterTest.java#L55) 分别观察登录后和登录中的行为，旧测试的拓扑不代表当前所有部署形态。
- 在 Kubernetes 环境，[KeycloakController.reconcile()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L112) 处理部署资源协调，但不会自动保证上游目录或外部数据库达到业务恢复目标。

记录故障期间不可用的窗口、丢失的会话、恢复后的配置一致性和是否需要人工干预，再与业务定义的恢复时间与数据丢失容忍度对照。

关联领域：[09 会话、设备与注销](09-sessions.md) · [25 管理权限、配置与交付](25-administration.md) · [26 健康检查、指标与分布式追踪](26-observability.md)。
