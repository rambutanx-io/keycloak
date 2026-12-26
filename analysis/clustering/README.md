# Keycloak 集群、状态存储与高可用

[源码阅读指南](../README.md) · [会话模型](../11-session-models.md) · [应用登录时序](../application-flows/03-web-code.md) · [官方 HA 指南](../../docs/guides/high-availability/introduction.adoc)

**跨站点接续登录靠共享数据库，同一站点内的缓存失效仍靠嵌入式 Infinispan 和 JGroups。**
这是当前 Multi-Cluster V2 的设计，不是所有 Keycloak 部署的默认行为。
源码基线为 `f6404f22b0`，版本为 [999.0.0-SNAPSHOT](../../pom.xml#L28)，配置与支持状态以这份工作树为准。

## 先确定要解决的问题

| 目标 | 优先尝试 | 仍然存在的依赖 |
| --- | --- | --- |
| 不想运维独立 Infinispan Server | 普通单集群默认已满足，不必为了这个目标开启 Stateless | 各 JVM 中的缓存管理器、集群通信和数据库 |
| 降低在线与离线会话的缓存占用 | [关闭四类持久会话缓存](02-infinispan.md) | 认证中间态和一次性对象仍有自己的 Provider |
| 在两个相互独立的站点间继续登录或换码 | [Stateless](01-stateless.md) 加 [Multi-Cluster V2](05-multi-cluster-v2.md) | 低延迟同步数据库、站内 JGroups、站点探测 |
| 只想避免站点之间开放 7800、57800 | 让不同站点组成不同的嵌入式集群 | 两个站点各自内部仍需互通 |
| 开发时不启用组网 | `bin/kc.sh start-dev` 默认使用 `local` | 本地 Infinispan 仍在，JGroups 类仍在类路径上 |
| 交付物不能包含 JGroups 或 Infinispan | [先做依赖与语义替换评估](04-removal.md) | 原版没有删除依赖的开关，需维护自己的发行版 |

## 用两个场景串起整个专题

订单系统 `orders-web` 使用 `acme` Realm，站点 A 的两个节点叫 A1、A2，站点 B 的两个节点叫 B1、B2。

```mermaid
flowchart TB
    App[浏览器与 orders-web] --> LB[统一入口 auth.example.com]
    LB --> A[站点 A]
    LB --> B[站点 B]
    A --> A1[A1]
    A --> A2[A2]
    B --> B1[B1]
    B --> B2[B2]
    A1 <-->|站内 work 经 JGroups| A2
    B1 <-->|站内 work 经 JGroups| B2
    A1 --> D[(共享的同步复制数据库)]
    A2 --> D
    B1 --> D
    B2 --> D
```

1. **浏览器在 A1 看到登录页，在 B2 提交表单**：B2 需要通过同一 Realm、根认证会话、客户端和标签页找到此前的进度，不能只靠用户表或登录后的 SSO 会话。
2. **管理员在 A1 更新 Realm 的 `displayName`，B2 已经缓存过旧值**：即使数据库已经同步提交，B2 仍需要一条失效通知，下一次读取才会回源。

前者沿着认证和会话 Provider 走，后者沿着 `ClusterProvider`、`CLUSTER_EVENT` 和 `work` 走。
这也解释了为什么只把会话搬到数据库，还不能直接删掉集群组件。

## 分篇阅读

| 专题 | 重点 | 首个断点 |
| --- | --- | --- |
| [01 Stateless 的实现](01-stateless.md) | Provider 如何切换，登录、换码、刷新分别落到哪些表 | [JpaAuthenticationSessionProvider.getRootAuthenticationSession()](../../model/jpa/src/main/java/org/keycloak/authentication/jpa/JpaAuthenticationSessionProvider.java#L116) |
| [02 Infinispan 的使用](02-infinispan.md) | 缓存装配、读写、revision、会话事务与一次性消费 | [DefaultInfinispanConnectionProviderFactory.lazyInit()](../../model/infinispan/src/main/java/org/keycloak/connections/infinispan/DefaultInfinispanConnectionProviderFactory.java#L235) |
| [03 JGroups 的使用](03-jgroups.md) | JDBC 发现、TCP、证书、成员视图与分区恢复 | [JGroupsConfigurator.configureJGroups()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L148) |
| [04 移除 JGroups 与 Infinispan 的可行性](04-removal.md) | 停用通信、排除依赖、替换实现是三个不同的工程目标 | [JGroupsConfigurator.isLocal()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L127) |
| [05 Multi-Cluster V2 架构](05-multi-cluster-v2.md) | 站点边界、数据库、请求接续、任务归属、可用性取舍 | [DatabaseAwareClusterProviderFactory.create()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProviderFactory.java#L70) |
| [06 一次跨集群缓存失效](06-invalidation.md) | 从 `PUT /admin/realms/acme` 到远端缓存失效、等待和清理 | [JpaClusterEventStoreProvider.persist()](../../model/jpa/src/main/java/org/keycloak/cluster/jpa/JpaClusterEventStoreProvider.java#L61) |
| [07 V2 部署、迁移与故障处置](07-deployment.md) | 裸机、Operator、探针、观测 SQL、容量和升级 | [LoadBalancerResource.getStatusForLoadBalancer()](../../services/src/main/java/org/keycloak/services/resources/LoadBalancerResource.java#L66) |
| [08 测试与可复现实验](08-verification.md) | 模块实测、排除 JAR 的对照、CI 覆盖与四节点验收 | [JdbcPing2Test.testClusterHealth()](../../model/infinispan/src/test/java/org/keycloak/jgroups/protocol/JdbcPing2Test.java#L88) |
| [09 官方 Multi-Cluster V2 Operator 部署蓝图](09-operator-blueprint.md) | 官方 CR 八个标注、逐站上线、健康检查与升级 | [官方蓝图](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-kubernetes.adoc#L30) |
| [10 Keycloak Operator 工作原理与工作流程](10-operator-internals.md) | 服务器协调循环、扩缩容、升级、Realm 导入与客户端管理 | [KeycloakController.reconcile()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L112) |
| [11 CRD 源码](11-keycloak-crd.md) | Java 注解、生成与打包、版本兼容、校验规则、子资源 | [MultiVersionCRDPostProcessor.process()](../../operator/src/main/java/org/keycloak/operator/MultiVersionCRDPostProcessor.java#L10) |
| [12 CR 源码](12-keycloak-cr.md) | 四种 YAML、服务器 31 个字段、Java 对象与配置转换 | [KeycloakSpec](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L54) |
| [13 CRD、CR 与 Operator 的完整工作流程](13-operator-lifecycle.md) | API 注册、首次部署、扩容、业务对象管理、删除及隔离实验 | [CRDTest.testKeycloak()](../../operator/src/test/java/org/keycloak/operator/testsuite/apiserver/CRDTest.java#L96) |

## 按源码追踪 Kubernetes 部署

从 [13｜三者的完整工作流程](13-operator-lifecycle.md) 开始，可以先看清为什么安装 CRD、成功创建 CR 和应用真正就绪是三件事。
再按 [11｜资源类型](11-keycloak-crd.md) → [12｜资源实例](12-keycloak-cr.md) → [10｜控制器](10-operator-internals.md) 分层下断点。

## 三个容易混淆的名字

- **Stateless** 是 Keycloak 的特性开关，改变的是多类状态的存储和访问，不代表请求没有事务、客户端没有 Cookie 或服务器没有内存状态。
- **Infinispan** 提供缓存容器和分布式操作，**JGroups** 在默认嵌入式集群中处理成员发现、通信和视图变化，两者不是可相互替换的缓存产品。
- **Multi-Cluster V2** 是使用 Stateless 的部署架构，不是 `multi-site` 的新配置值，也不存在需要启用的 `--features=multi-cluster-v2`。

本文将仓库实现、官方部署要求、隔离实验与自行改造建议分开描述。
[验证记录](08-verification.md)列出实际运行的测试，不把测试类存在或架构图当成双站点生产验证。
