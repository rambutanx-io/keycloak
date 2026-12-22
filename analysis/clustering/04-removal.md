# 04｜JGroups 与 Infinispan 能否移除：按交付目标判断

[专题总览](README.md) · [JGroups 机制](03-jgroups.md) · [Multi-Cluster V2](05-multi-cluster-v2.md) · [类路径对照实验](08-verification.md)

**只是不想维护独立缓存服务器，保留官方嵌入式方案即可；如果交付物不得含 JGroups，当前源码需要改造。**
最容易误判的地方在于：一个 JVM 可以完全不发组播或集群 TCP 消息，但类加载和 XML 解析仍可能依赖 JGroups。

## 1. 先把“移除”写成验收条件

| 需求 | 当前版本可以怎样做 | 不能由此推出什么 |
| --- | --- | --- |
| 不需要独立的 Infinispan 运维单元 | 单集群默认嵌入式，多集群用 [V2](05-multi-cluster-v2.md) | JVM 内不存在 Infinispan |
| 禁用多播发现 | 默认 `jdbc-ping` 用数据库发现和 TCP 通信 | 不再使用 JGroups |
| 两个站点的节点之间不能直连 | V2 分组，站点各自用站内网络，跨站通过共享数据库传播 | 同一站点内也不需要组通信 |
| 开发机不建立组通信 | 使用 `--cache=local` | 可以从生产发行物物理删除 JGroups |
| 降低会话缓存内存和网络开销 | 先对比 `--spi-user-sessions--infinispan--use-caches=false`，再评估 Stateless | 已经取消 `work`、成员发现和任务协调 |
| 只关闭 `FD_SOCK2` | `--spi-cache-embedded--default--fd-sock-enabled=false` 只移除这个探测器，见 [ClusterConfigDistTest.testFD_SOCK2Disabled()](../../quarkus/tests/integration/src/test/java/org/keycloak/it/cli/dist/ClusterConfigDistTest.java#L256) | 7800 或心跳机制也会消失 |
| 生产多副本之间不允许任何组通信 | 默认 V2 仍需站内组通信；需重新设计协调、缓存一致性与健康检查 | 多份 `local` 实例共享数据库就能替代 V2 |
| 制品、SBOM 中完全没有 JGroups | 必须处理 Keycloak 的直接类型引用及 Infinispan 自身依赖 | 排除 Maven 传递依赖就能启动 |

还有一种容易误选的模式：[DefaultCacheEmbeddedConfigProviderFactory.configureMultiSite()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/DefaultCacheEmbeddedConfigProviderFactory.java#L169) 为旧远程模式调用 `nonClusteredDefault()`，不建立同样的嵌入式集群。
它把部分职责转给外部 Infinispan，不是把依赖从整个系统中删除。
`multi-site` 已弃用，`clusterless` 是实验性且已公告未来移除，参见 [功能定义](../../common/src/main/java/org/keycloak/common/Profile.java#L136) 与 [升级说明](../../docs/documentation/upgrading/topics/changes/changes-26_8_0.adoc#L191)。

## 2. 从依赖树和运行结果交叉验证

当前 [Quarkus Runtime](../../quarkus/runtime/pom.xml#L292) 同时依赖 `keycloak-model-infinispan` 和 [infinispan-core](../../quarkus/runtime/pom.xml#L753)，[模型模块](../../model/infinispan/pom.xml#L71) 也依赖 `infinispan-core`。
本次 `model/infinispan` 测试类路径中实际解析到 `infinispan-core:16.0.15` 和 `org.jgroups:jgroups:5.5.5.Final`。
上游依赖声明可查 [Infinispan Core POM](https://repo.maven.apache.org/maven2/org/infinispan/infinispan-core/16.0.15/infinispan-core-16.0.15.pom)。
本次版本的 [Infinispan 父 POM](https://repo.maven.apache.org/maven2/org/infinispan/infinispan-parent/16.0.15/infinispan-parent-16.0.15.pom) 和 [JGroups POM](https://repo.maven.apache.org/maven2/org/jgroups/jgroups/5.5.5.Final/jgroups-5.5.5.Final.pom) 都声明 Apache License 2.0，不能仅因商业闭源需求推断必须删掉它们。
实际发行仍要审查最终制品的组件、传递依赖及归属声明。

```mermaid
flowchart LR
    Q[Quarkus Runtime] --> M[keycloak-model-infinispan]
    Q --> I[infinispan-core]
    M --> I
    I --> G[org.jgroups:jgroups]
    M --> K[Keycloak 自定义发现和追踪协议]
    K --> G
    M --> T[嵌入式配置与集群健康]
    T --> G
    M --> S[PersistentUserSessionProvider 和事务实现]
```

**可复现实验：** 用同一份编译结果启动新的 JVM，只从子进程类路径中去掉 JGroups JAR，不改仓库或 Maven 缓存。

| 操作 | 完整类路径 | 只排除 JGroups 后 |
| --- | --- | --- |
| 解析 `cache-local.xml`、补齐定义、启动本地管理器并读写 `work` | `transport=null`，`work=LOCAL`，读回 `ok` | XML 解析阶段在本环境报 `ISPN000327` |
| 单独初始化 `JGroupsConfigurator` | 成功 | `NoClassDefFoundError: org/jgroups/conf/ProtocolStackConfigurator` |
| 解析 `cache-ispn.xml` 并补齐定义，不启动集群 | `JGroupsTransport`，`work=REPL_SYNC`，`sessions=DIST_SYNC` | 未测 |

XML 报错本身不能独立诊断所有缺包问题，第二个对照则直接暴露了丢失的类型。
本实验只证明这条模块路径不能原样去掉 JAR，不是对完整 Quarkus 发行包的启动测试，也不能证明经过改造后永远无法移除。
[08](08-verification.md) 提供完整复现命令和边界。

## 3. 直接依赖在哪里

在仓库根执行以下命令，第一条只数生产 Java 中直接导入 `org.jgroups` 的文件，第二条补查 Infinispan 包装层与数据库耦合。

```bash
git grep -l -E '^import (static )?org\.jgroups\.' -- '*/src/main/*.java'
git grep -n -E 'JGroupsTransport|JGROUPS_PING|isCoordinator\(|@ViewChanged|@Merged' -- '*/src/main/*.java'
```

本基线第一条命中五个文件，**并不表示只改五个文件就够了**。

| 直接引用 | 具体职责 |
| --- | --- |
| [JGroupsConfigurator](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L113) | 静态协议注册、通道配置、地址与证书注入；即使不开组网，解析配置仍调用此类的拓扑方法 |
| [KEYCLOAK_JDBC_PING2](../../model/infinispan/src/main/java/org/keycloak/jgroups/protocol/KEYCLOAK_JDBC_PING2.java#L60) | 继承 `JDBC_PING2`，维护成员记录、健康状态及恢复信号 |
| [OPEN_TELEMETRY](../../model/infinispan/src/main/java/org/keycloak/jgroups/protocol/OPEN_TELEMETRY.java#L54) | 在协议栈跟踪上下行消息，不是业务 HTTP 请求过滤器 |
| [TracerHeader](../../model/infinispan/src/main/java/org/keycloak/jgroups/header/TracerHeader.java#L37) | 继承 JGroups `Header` 并定义追踪头序列化 |
| [FileJGroupsCertificateProvider](../../model/infinispan/src/main/java/org/keycloak/jgroups/certificates/FileJGroupsCertificateProvider.java#L43) | 使用 JGroups SSL 工具处理文件形式的证书 |

还要检查 [注解处理器](../../model/infinispan/pom.xml#L203)、[集群健康组件](../../model/infinispan/src/main/java/org/keycloak/infinispan/health/impl/JdbcPingClusterHealthImpl.java#L59)、[证书监听器](../../model/infinispan/src/main/java/org/keycloak/jgroups/certificates/CertificateReloadManager.java#L188)、[成员变更监听器](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProviderFactory.java#L269) 和 [管理器初始化](../../model/infinispan/src/main/java/org/keycloak/connections/infinispan/DefaultInfinispanConnectionProviderFactory.java#L311)。
`--cache=local` 只是选择没有 `transport` 的配置，不会令这些类从构建产物消失。

## 4. 为什么替换一个 ClusterProvider 还不够

以“每个节点只访问 PostgreSQL，没有节点间连接”为假设，沿一条 Realm 修改反推。

1. 若直接切到 `local`，每个节点的 `work` 都是独立副本，写入 A1 不会广播到 A2。
2. 若保留 V2 的 [JpaClusterEventStoreProvider.persist()](../../model/jpa/src/main/java/org/keycloak/cluster/jpa/JpaClusterEventStoreProvider.java#L61)，它从 `JGROUPS_PING` 选择其他新鲜集群；去掉写入成员记录的协议后，找不到目标时直接返回 `null`。
3. 即使另行写入集群名，`CLUSTER_EVENT` 的主键是 `(ID, TARGET_CLUSTER)`，一个目标集群只有一行，默认假设消费后由 `work` 广播给整个集群。
4. 若每个节点各读一次同一行，第一个消费并删除后，剩余节点无法凭该行失效，必须重做收件人或公共版本机制。
5. [DatabaseAwareClusterProvider.isPrimaryClusterSupported()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProvider.java#L87) 和 [轮询资格](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseClusterEventPollerTask.java#L120)分别依赖成员记录和协调者判断，缺少前者时同步任务可能退回只做集群内互斥。
6. 若连 Infinispan 也去掉，[会话工厂的显式依赖](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanUserSessionProviderFactory.java#L366)、[持久会话事务](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanUserSessionProviderFactory.java#L409)、[事件序列化与节点信息](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProviderFactory.java#L70)、[模型缓存与监听器](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/InfinispanCacheRealmProviderFactory.java#L53)等都要重新装配。

因此，Redis 的 `GET/SET`、一个 Pub/Sub 通道或一个通用本地缓存库只能替代部分操作，不能自动继承以上行为。

## 5. 真有硬约束时的改造路线（设计建议，不是现有开关）

| 阶段 | 最小改造 | 进入下一阶段前的证据 |
| --- | --- | --- |
| 0：基线 | 保留官方 Stateless 与命名集群，采集登录、授权码、撤销、Realm 更新和任务分配数据 | 有可回退镜像、数据库备份和基准 P99 |
| 1：隔离组通信契约 | 分离成员注册与过期、集群通知、同步和异步任务锁、恢复事件、健康状态；逐项记录当前调用者 | 每个契约有正常、并发、超时和重启用例 |
| 2：先验证数据库路径 | 自研节点租约、版本或逐节点投递机制；保留 JPA 认证进度、一次性数据与撤销记录 | 新节点冷启动可读最新状态，断连恢复不会保留旧权限，任务具备幂等和陈旧持有者隔离 |
| 3：切断运行时通信依赖 | 以纯本地缓存或无实体缓存作为对照，将对端失效与就绪判定切换到新实现 | 独立 JVM 之间没有组通信仍能通过四节点一致性验收 |
| 4：切断制品依赖 | 将持久会话、变更事务、序列化从现有模块解耦，替换或隔离仍硬依赖 JGroups 的 Infinispan 组件，更新构建、SPI 注册、监控和升级逻辑 | Maven 依赖树、打包目录、容器层、SBOM 均无目标依赖，并验证完整发行版启动与滚动维护 |

若仍保留实体缓存，可选择数据库维护版本号、每节点独立消费进度和过期后的全量重载；若取消实体缓存，则必须先测算 Realm、角色与授权模型回源的数据库压力。
如果要求事务内业务变更和待发布通知原子提交，需要重定事务边界，不能直接把当前 [after-completion 通知](06-invalidation.md)当成已有保证。
不要让新旧架构在同一生产库长期混跑；回退条件必须涵盖数据库兼容性、临时状态丢失和集群可见性。

**建议决策：** 没有制品禁用或严格网络隔离要求时，优先保留官方实现；如果要求只是站间隔离，V2 已解决大部分问题，不值得为了它重写站内一致性协议。
