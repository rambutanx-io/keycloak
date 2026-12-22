# 06｜追踪一次跨集群缓存失效：A1 修改 Realm，B2 何时读到新值

[专题总览](README.md) · [管理端更新链](../09-admin-realm.md) · [V2 架构](05-multi-cluster-v2.md) · [观测与处置](07-deployment.md)

**数据库同步复制传递业务数据，`CLUSTER_EVENT` 传递使缓存失效的消息。**
两者不是一个确认点。
以下追踪 `acme` Realm 的 `displayName` 从 `Orders` 改成 `Orders EU`，假设 B2 已经读过旧值，A、B 两组都健康。

## 1. 通知链怎样被装配

[ClusterProvider 工厂注册表](../../model/infinispan/src/main/resources/META-INF/services/org.keycloak.cluster.ClusterProviderFactory#L18)同时列出常规嵌入、数据库感知和远程三个工厂。
Stateless 时，[DatabaseAwareClusterProviderFactory.isSupported()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProviderFactory.java#L150) 选择嵌入式加数据库的分支，普通 [InfinispanClusterProviderFactory.isSupported()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProviderFactory.java#L263) 不再单独入选。
但 [DatabaseAwareClusterProviderFactory.create()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProviderFactory.java#L70) 仍调用 `super.create(session)` 创建本地委托，另外传入节点信息、序列化器和等待时间。

| 生命周期 | 主要代码 | 实际作用 |
| --- | --- | --- |
| 初始化 | [DatabaseAwareClusterProviderFactory.init()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProviderFactory.java#L78) | 解析 `pollInterval`，必须大于零，超过一秒告警，等待预算等于轮询间隔乘五 |
| 首次访问本地集群 | [InfinispanClusterProviderFactory.lazyInit()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProviderFactory.java#L104) | 取 `work`，安装视图、拓扑和条目监听器，并注册清缓存事件 |
| 建立 Realm 缓存 | [InfinispanCacheRealmProviderFactory.lazyInit()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/InfinispanCacheRealmProviderFactory.java#L53) | 为 Realm 失效和整体清理分别注册回调 |
| 初始化后 | [DatabaseAwareClusterProviderFactory.postInit()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProviderFactory.java#L105) | 每个节点启动独立定时器并安装恢复监听器，是否实际轮询由任务再判断 |
| 停止 | [DatabaseAwareClusterProviderFactory.close()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProviderFactory.java#L129) | 停止委托和定时器 |

从 [SPI 名称](../../model/storage-private/src/main/java/org/keycloak/cluster/ClusterSpi.java#L35)、[Provider ID](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProviderFactory.java#L137) 和 `pollInterval` 可推得配置形式 `--spi-cluster--infinispan-db--poll-interval=100ms`。
此处展示默认值，不是建议调小；先测数据库轮询开销与写请求延迟，也不要把它当成 HTTP 请求超时。

## 2. 从一个 PUT 到两次广播

```mermaid
sequenceDiagram
    autonumber
    participant C as 管理客户端
    participant A as A1
    participant WA as iam-a 的 work
    participant D as 共享数据库
    participant P as B1 协调者
    participant WB as iam-b 的 work
    participant B as B2
    C->>B: GET /admin/realms/acme<br/>RealmAdminResource.getRealm() 预热旧值
    C->>A: PUT /admin/realms/acme<br/>RealmAdminResource.updateRealm() 修改 displayName
    A->>A: RealmAdapter.getDelegateForUpdate()<br/>RealmCacheSession.registerRealmInvalidation()
    A->>D: JPA 更新 Realm，正常路径先提交业务事务
    A->>A: afterCompletion → RealmCacheSession.runInvalidations()
    A->>WA: DatabaseAwareClusterProvider.notify()<br/>先委托 InfinispanClusterProvider.notify() 通知本组
    A->>D: storeEvent() 新事务查询 JGROUPS_PING<br/>为 iam-b 写 CLUSTER_EVENT
    par A 等待事件行消失
        A->>D: awaitEventProcessing() → eventExists(id)
    and B 消费与广播
        P->>D: DatabaseClusterEventPollerTask.processEvents()<br/>按 iam-b 查事件并请求写锁
        D-->>P: 返回事件 ID 和序列化数据
        P->>WB: 反序列化并用新键 put 到 work
        WB-->>B: CacheEntryListener → CacheManager.onInvalidateEvent()
        B->>B: 移除相关缓存键，推进本地 revision
        P->>D: deleteEvents(iam-b, ids) 并提交
    end
    A-->>C: 正常结果 204，等待分支有超时上限
    C->>B: GET /admin/realms/acme<br/>RealmAdminResource.getRealm()
    B->>D: RealmCacheSession.getRealm() 未命中后回源
    B-->>C: 200，displayName 为 Orders EU
```

图中 B1 仅为本次协调者，B2 不需要再查询 `CLUSTER_EVENT`。
等待与消费并行，实际可能是第一次查询时事件已经被删除，也可能等到超时仍未消费。

### 2.1 业务更新与事务边界（步骤 1–5）

1. 预热与回读使用 [RealmAdminResource.getRealm()](../../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L433)；更新时 [RealmAdminResource.updateRealm()](../../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L484) 委托 [RepresentationToModel.updateRealm()](../../server-spi-private/src/main/java/org/keycloak/models/utils/RepresentationToModel.java#L311)，最终由 [显示名赋值分支](../../model/storage-private/src/main/java/org/keycloak/storage/datastore/DefaultExportImportManager.java#L850)应用新的 `displayName`。
2. 缓存层 [RealmAdapter.setDisplayName()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmAdapter.java#L159) 先通过 [RealmAdapter.getDelegateForUpdate()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmAdapter.java#L93) 登记失效，再委托 [JPA RealmAdapter.setDisplayName()](../../model/jpa/src/main/java/org/keycloak/models/jpa/RealmAdapter.java#L155) 更新持久对象。
3. [RealmCacheSession.registerRealmInvalidation()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmCacheSession.java#L252) 记录 `RealmUpdatedEvent`，[RealmCacheManager.realmUpdated()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmCacheManager.java#L57) 同时收集 Realm ID 和按名称查询的缓存键，不能只清理对象本身。
4. [注册 afterCompletion](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmCacheSession.java#L183) 后，[DefaultKeycloakTransactionManager.commit()](../../services/src/main/java/org/keycloak/services/DefaultKeycloakTransactionManager.java#L138) 依次处理 prepare、主事务和完成回调。
5. [RealmCacheSession.getAfterTransaction()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmCacheSession.java#L414) 的 `commit()` 和 `rollback()` **都会**调用 [RealmCacheSession.runInvalidations()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmCacheSession.java#L361)，因此出现失效通知不是业务写入已成功的证明；回滚后重新读取的应该仍是旧持久值。

### 2.2 本组通知与跨组入库（步骤 6–8）

[CacheManager.sendInvalidationEvents()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/CacheManager.java#L234) 调用 `ClusterProvider.notify(..., true)`，发送者已在本机执行失效。
[批量通知入口](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProvider.java#L108)先调用本地委托，再执行 [DatabaseAwareClusterProvider.persistToDatabase()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProvider.java#L113)。
本地 [批量通知](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProvider.java#L190)向复制缓存写入随机键、事件封装和 120 秒寿命；跨站的封装使用 `nodeName@clusterName`，避免另一站点的同名节点被误认为发送者。
忽略发送者的实际比较见 [WrapperClusterEvent.rejectEvent()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/WrapperClusterEvent.java#L79)。

[DatabaseAwareClusterProvider.storeEvent()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProvider.java#L133) 使用 `runJobInTransactionWithResult` 写入**独立事务**，并不是在 Realm 主事务内顺手插入一条事件。
[实体注释与提交策略](../../model/jpa/src/main/java/org/keycloak/cluster/jpa/ClusterEventEntity.java#L45)也明确说明了这一点，事件 `INSERT` 不允许异步提交。
这意味着主事务完成后、通知写入前存在故障窗口，不能把这里的 outbox 理解成与业务变更原子提交的通用可靠消息队列。

[JpaClusterEventStoreProvider.persist()](../../model/jpa/src/main/java/org/keycloak/cluster/jpa/JpaClusterEventStoreProvider.java#L61) 在 `JGROUPS_PING` 中选择发送集群之外、满足 `last_update > 当前秒数 - 60` 的集群名并去重。
没有目标则返回 `null`，既不插入也不等待；有目标时，每个目标各一行，**共享事件 ID**。

| 表与键 | 主要字段 | 判断依据 |
| --- | --- | --- |
| `JGROUPS_PING`，`address` | `cluster_name`、`name`、`coord`、`coordinated_by`、`last_update` | [初始表](../../model/jpa/src/main/resources/META-INF/jpa-changelog-26.1.0.xml#L21) 与 [扩展列](../../model/jpa/src/main/resources/META-INF/jpa-changelog-26.7.0.xml#L21)，用于识别新鲜的目标集群 |
| `CLUSTER_EVENT`，`(ID,TARGET_CLUSTER)` | `SENDER_CLUSTER`、`EVENT_DATA`、`CREATED_AT` | [建表、复合主键与索引](../../model/jpa/src/main/resources/META-INF/jpa-changelog-26.7.0.xml#L502)，`CREATED_AT` 使用毫秒 |

若 A 向 B、C 发送同一事件 `e1`，会插入 `(e1,B)` 和 `(e1,C)` 两行。
B 消费只删除自己的那一行；[JpaClusterEventStoreProvider.eventExists()](../../model/jpa/src/main/java/org/keycloak/cluster/jpa/JpaClusterEventStoreProvider.java#L134) 按 ID 查询，只要 C 的行还在，A 就仍可能等待。
这里使用 `ClusterEventEntity`，不要和 [通用 OutboxStore](../../model/jpa/src/main/java/org/keycloak/events/outbox/OutboxStore.java) 的投递、重试与清理策略混用。

### 2.3 谁消费，什么叫完成（步骤 9–18）

1. [ScheduledTaskRunner.run()](../../server-spi-private/src/main/java/org/keycloak/services/scheduled/ScheduledTaskRunner.java#L54) 为周期任务开启事务，[shouldProcessEvents()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseClusterEventPollerTask.java#L120) 在支持协调者判断时只让本集群协调者处理。
2. [JpaClusterEventStoreProvider.readEvents()](../../model/jpa/src/main/java/org/keycloak/cluster/jpa/JpaClusterEventStoreProvider.java#L95) 根据 [目标集群和创建时间排序](../../model/jpa/src/main/java/org/keycloak/cluster/jpa/ClusterEventEntity.java#L33) 请求 `PESSIMISTIC_WRITE`，每批上限 100；同时间戳没有额外全局顺序保证。
3. [processEvents()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseClusterEventPollerTask.java#L70) 使用 Infinispan marshaller 解出 `WrapperClusterEvent`，直接向目标集群的 `work` 写新事件键，**不再调用**数据库感知的 `notify()`，否则会再次跨站转发。
4. [cacheEntryCreated()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProvider.java#L210) 经 [InfinispanClusterProvider.handleWrapperClusterEvent()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProvider.java#L252) 按事件键查监听器，[CacheManager.onInvalidateEvent()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/CacheManager.java#L272) 与 [CacheManager.invalidationEventReceived()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/CacheManager.java#L240) 将事件还原为本机失效键。
5. [JpaClusterEventStoreProvider.deleteEvents()](../../model/jpa/src/main/java/org/keycloak/cluster/jpa/JpaClusterEventStoreProvider.java#L103) 按目标集群和 ID 列表删除；如果回放后事务失败，行仍可能再次出现，失效处理应容忍重复。

反序列化分支捕获 `IOException`、`ClassNotFoundException`、`ClassCastException` 时会记录告警并把该行列入已处理列表。
因此“行消失”不是“所有节点成功执行业务回调”的严格确认，升级时必须检查类型兼容性与告警，不能单靠队列表为空验收。

## 3. 七个不同的时间与数量

| 参数 | 本基线的值 | 影响 |
| --- | --- | --- |
| 轮询间隔 | 默认 100 ms | [默认值](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProviderFactory.java#L58)，实际还受调度和上一批耗时影响 |
| 发布端等待预算 | 轮询间隔的 5 倍，默认 500 ms | [DatabaseAwareClusterProvider.awaitEventProcessing()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProvider.java#L140) 与 [退避重试](../../common/src/main/java/org/keycloak/common/util/Retry.java#L119)，不是整个 HTTP 请求的硬上限 |
| 单批读取 | 最多 100 行 | [BATCH_SIZE](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseClusterEventPollerTask.java#L49)，不能简单换算为保证的吞吐 |
| 成员新鲜度 | 60 秒 | [成员过滤阈值](../../model/jpa/src/main/java/org/keycloak/cluster/jpa/JpaClusterEventStoreProvider.java#L43)，目标选择和主集群判断都依赖它 |
| `work` 条目寿命 | 120 秒 | [本地广播](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProvider.java#L203)和 [远端回放](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseClusterEventPollerTask.java#L99)，不是延迟 120 秒才发送 |
| 过旧事件清理 | 阈值 5 分钟，按同量级间隔扫描 | [常量](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseClusterEventPollerTask.java#L50) 与 [DatabaseClusterEventPollerTask.cleanupStaleEvents()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseClusterEventPollerTask.java#L111)，不是到点精确删除 |
| 本地元数据过期保护 | Stateless 默认 1 小时 | [覆盖范围](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/CacheConfigurator.java#L434)，不是正常传播耗时 |

**指南与当前代码的差异：** [架构指南](../../docs/guides/high-availability/multi-cluster-v2/concepts.adoc#L61)写“消息最多排队 60 秒”，但本基线的 60 秒适用于目标成员新鲜度，清理过旧事件的阈值为 5 分钟。
[指南的正常延迟描述](../../docs/guides/high-availability/multi-cluster-v2/concepts.adoc#L54)也不能作为 100 ms 的硬性承诺。
等待自身抛出的重试超时会记录 `Timeout after ... for cluster event`，正常返回路径可能继续；序列化异常、实际数据库异常等不都由这个超时分支吞掉。

## 4. B 离线期间的更新怎样补救

如果 B 的成员记录已不新鲜，A 根本不会为 B 创建该次投递，不能只靠补消费解决。
[KEYCLOAK_JDBC_PING2.runHealthCheck()](../../model/infinispan/src/main/java/org/keycloak/jgroups/protocol/KEYCLOAK_JDBC_PING2.java#L317) 观察到从非健康变为健康后执行回调，[回调注册](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L522)发布 `ClusterHealthRestored`。
[DatabaseAwareClusterProviderFactory.onEvent()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProviderFactory.java#L156) 异步通知清理本地缓存，[清理监听器](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProviderFactory.java#L128)对已创建且模式为 LOCAL 的缓存执行 `clear()`。
若故障未被采样到，不能假定必有这次回调；恢复时应实际对比每站点的管理读取与受影响的业务行为。

验证入口：[ClusterEventStoreTest.testInsertReadAndDeleteEvent()](../../tests/base/src/test/java/org/keycloak/tests/model/ClusterEventStoreTest.java#L47) 只覆盖二进制往返与删除，[ClusteredInvalidationTest.testRealmInvalidation()](../../tests/clustering/src/test/java/org/keycloak/tests/compatibility/ClusteredInvalidationTest.java#L40) 对照跨节点 Realm 更新，[JdbcPingReconnectCacheClearTest.clearLocalCachesClearsRealmCache()](../../tests/base/src/test/java/org/keycloak/tests/db/JdbcPingReconnectCacheClearTest.java#L65) 直接触发恢复回调。
要验证真实故障窗口，按 [08 的四节点演练](08-verification.md) 分别观察预热、写入、失效和恢复。
