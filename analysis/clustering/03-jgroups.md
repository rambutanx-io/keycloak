# 03｜JGroups：节点如何找到彼此、通信并处理网络分区

[专题总览](README.md) · [Infinispan 使用](02-infinispan.md) · [移除评估](04-removal.md) · [跨集群事件](06-invalidation.md)

**同一集群的两个节点能查询同一个数据库，不代表它们已经能互发缓存消息。**
JGroups 用数据库发现候选成员，再通过组内网络建立通道并维护成员视图；Infinispan 使用这条通道实现缓存操作和拓扑变化。
Keycloak 在此基础上增加地址分配、成员健康判断、证书管理和缓存恢复逻辑。

## 1. 三条路径不要混在一起

| 路径 | 谁在访问谁 | 内容 | 排查入口 |
| --- | --- | --- | --- |
| 成员发现 | 各节点 → 数据库 | `JGROUPS_PING`，按 `cluster_name` 查候选节点、协调者及更新时间 | [JGroupsConfigurator.jdbcPingProperties()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L398) |
| 集群内传输 | A1 ↔ A2 | TCP 组通信、缓存 RPC、视图变化、故障检测 | [JGroupsConfigurator.getProtocolConfigurations()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L418) |
| V2 跨集群传播 | 集群 A → 数据库 → 集群 B | `CLUSTER_EVENT` 中的序列化通知；B 再写本地 `work` | [processEvents()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseClusterEventPollerTask.java#L70) |

数据库不是 TCP 消息的中转站，`JGROUPS_PING` 不是登录会话表，`CLUSTER_EVENT` 也不是 JGroups 自身的协议表。
V2 的 A 和 B 不合并成一个 JGroups 视图；同一站点内的 A1、A2 仍要能够双向通信。

## 2. 从启动到形成视图

```mermaid
sequenceDiagram
    autonumber
    participant F as 嵌入式配置工厂
    participant G as JGroupsConfigurator
    participant D as 数据库
    participant I as Infinispan 与 JChannel
    participant P as 同集群对端
    F->>G: configureTopology() 设置 clusterName、nodeName 等
    F->>G: isClustered() 检查 transport
    alt local 无传输
        F->>I: 创建本地缓存管理器，不组网
    else ispn 默认集群
        F->>G: configureJGroups() → configureDiscovery()
        G->>D: 查询已有地址，推进 JGROUPS_ADDRESS_SEQUENCE
        G->>D: JGROUPS_PING 预登记 starting 行
        G->>G: 配置 jdbc-ping 栈、套接字和 mTLS
        F->>I: DefaultCacheManager 启动传输
        I->>G: amendChannel() 和 afterCreation() 绑定地址、连接工厂、恢复回调
        I->>D: KEYCLOAK_JDBC_PING2 读取本组候选成员
        I->>P: 经 TCP 建立节点间连接并加入组
        P-->>I: 安装成员视图，确定协调者
        I->>D: 更新有效的成员与协调者信息
    end
```

上图展开有对端的正常路径，首个节点可独立成组，成员加入、视图变化和数据库写入可能交错。

1. [DefaultCacheEmbeddedConfigProviderFactory.parseConfiguration()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/DefaultCacheEmbeddedConfigProviderFactory.java#L180) 调用 [JGroupsConfigurator.configureTopology()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L165) 填入拓扑属性；`clusterName` 决定发现域，`nodeName` 标识单节点，`siteId`、`rackId`、`machineId` 则是副本放置提示。
2. [JGroupsConfigurator.isLocal()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L127) 以 `transport == null` 判断本地模式，[JGroupsConfigurator.configureJGroups()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L148) 负责绑定参数、发现和 TLS。
3. [JGroupsConfigurator.configureDiscovery()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L241) 默认选择 `jdbc-ping`，[协议栈改写](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L418)在继承的 TCP 栈中用 `KEYCLOAK_JDBC_PING2` 替换 `MPING`，为 TCP 使用按目标分组的发送缓冲，并可插入追踪协议。
4. [JGroupsConfigurator.registerJGroupsAddress()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L280) 在可重试事务内调用 [JGroupsConfigurator.prepareJGroupsAddress()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L341)，以已有最高地址和服务器存储的序列为基础分配新地址。
5. [JGroupsConfigurator.insertSequenceInTable()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L382) 先写 `(starting)`、`127.0.0.1:0` 占位行，降低并发启动时各自形成协调者的风险；不能把这个瞬时地址当成节点通告地址。
6. [amendChannel()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L514) 提供预先登记的地址，[afterCreation()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L522) 给自定义发现协议注入 JPA 连接工厂与健康恢复回调。
7. [KEYCLOAK_JDBC_PING2.insert()](../../model/infinispan/src/main/java/org/keycloak/jgroups/protocol/KEYCLOAK_JDBC_PING2.java#L134) 写入实际名称、物理地址、协调者标记和 `coordinated_by`，[KEYCLOAK_JDBC_PING2.readRowsFromDB()](../../model/infinispan/src/main/java/org/keycloak/jgroups/protocol/KEYCLOAK_JDBC_PING2.java#L240) 过滤陈旧行并按协调者聚合成员。

### 自定义发现栈的限制

配置任意名字的 TCP 栈，并不等于已经提供 Keycloak 所需的成员数据。
[自定义栈检查](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L296)识别 Keycloak 自己的 `KEYCLOAK_JDBC_PING2` 并注入依赖。
Stateless 的集群路径若未检测到该协议，会在 [发现校验](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L248)拒绝启动，只有受限的同 JVM 测试栈例外。
注入逻辑还会拒绝在此栈上配置 `RELAY2` 或远程站点，见 [JGroupsConfiguratorCustomStackTest.testCrossSiteRejected()](../../model/infinispan/src/test/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfiguratorCustomStackTest.java#L186)。
不能简单把默认发现改成 DNS 或 Kubernetes Service，就假定跨集群通知、主集群选择和健康检查仍然有效。
测试参见 [JGroupsConfiguratorCustomStackTest.testFactoryInjectedIntoCustomStack()](../../model/infinispan/src/test/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfiguratorCustomStackTest.java#L104)、[JGroupsConfiguratorCustomStackTest.testInJvmTestStackExemptionIsNarrow()](../../model/infinispan/src/test/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfiguratorCustomStackTest.java#L154) 和 [JGroupsConfiguratorCustomStackTest.testStackWithoutKeycloakJdbcPingUntouched()](../../model/infinispan/src/test/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfiguratorCustomStackTest.java#L175)。

## 3. 一组可核对的网络配置

在两个不同主机上运行，数据库、外部 hostname 与 HTTPS 已由公共配置提供。

```bash
# A1
bin/kc.sh start --cache=ispn --features=stateless \
  --cache-embedded-cluster-name=iam-a --cache-embedded-node-name=a1 \
  --cache-embedded-network-bind-address=10.10.1.11

# A2
bin/kc.sh start --cache=ispn --features=stateless \
  --cache-embedded-cluster-name=iam-a --cache-embedded-node-name=a2 \
  --cache-embedded-network-bind-address=10.10.1.12
```

| 配置或网络 | 默认行为和使用边界 |
| --- | --- |
| `--cache-embedded-network-bind-address`、`--cache-embedded-network-bind-port` | 绑定本机可达网卡；默认集群传输为 TCP 7800 |
| `--cache-embedded-network-external-address`、`--cache-embedded-network-external-port` | 经过地址转换时向其他成员通告可达地址，不是外部用户访问的 `hostname` |
| `FD_SOCK2` | 默认偏移 50,000，即 57,800；通过连接异常关闭加快故障检测，心跳机制仍然存在 |
| `--cache-embedded-mtls-enabled` | 默认 `true`，是节点间通信的 TLS，与浏览器 HTTPS 和 JDBC TLS 分别配置 |
| `--cache-embedded-mtls-rotation-interval-days` | 默认轮换间隔 30 天，自动生成的证书默认有效 60 天 |

按 [端口表](../../docs/guides/server/caching.adoc#L343)和 [网络绑定说明](../../docs/guides/server/caching.adoc#L370)只对同组可信节点开放需要的端口，不要从公网暴露组通信端口。
`FD_SOCK2` 的独立开关只影响对应探测器，不会停止 JGroups，见 [fdSockEnabled 配置](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L192)。
若修改主端口，记得检查探测端口偏移和实际监听情况。

### 证书如何随协调者变化

- [DefaultJGroupsCertificateProviderFactory.createProvider()](../../model/infinispan/src/main/java/org/keycloak/jgroups/certificates/DefaultJGroupsCertificateProviderFactory.java#L105) 在禁用、文件证书和自动数据库证书之间选择；后两者的运维责任不同。
- [JGroupsConfigurator.createFromContext()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L232) 设定 TLS 1.3 并要求对端提供客户端证书，[JGroupsConfigurator.validateTlsAvailable()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L458) 还会拒绝与该 TLS 方式不兼容的协议。
- 自动证书从 [服务器配置存储](../../model/infinispan/src/main/java/org/keycloak/jgroups/certificates/DatabaseJGroupsCertificateProvider.java#L216)读取，所有节点应保持算法和密钥配置一致，见 [轮换指南](../../docs/guides/server/caching.adoc#L282)。
- [CertificateReloadManager.start()](../../model/infinispan/src/main/java/org/keycloak/jgroups/certificates/CertificateReloadManager.java#L92) 跟随缓存管理器启动，[CertificateReloadManager.onViewChanged()](../../model/infinispan/src/main/java/org/keycloak/jgroups/certificates/CertificateReloadManager.java#L188) 在视图变化或合并时重载，[CertificateReloadManager.scheduleNextRotation()](../../model/infinispan/src/main/java/org/keycloak/jgroups/certificates/CertificateReloadManager.java#L227) 仅为当前协调者调度下一次轮换。
- [CertificateReloadManager.rotateCertificate()](../../model/infinispan/src/main/java/org/keycloak/jgroups/certificates/CertificateReloadManager.java#L124) 先在事务中换证，再通知重载；[异步重载](../../model/infinispan/src/main/java/org/keycloak/jgroups/certificates/DatabaseJGroupsCertificateProvider.java#L178)处理握手期间证书代际不同的情况。

验证可看 [CertificateMismatchHandshakeTest.testRunningNodeReloadsWhenItConnectsToTheNewNode()](../../model/infinispan/src/test/java/org/keycloak/jgroups/certificates/CertificateMismatchHandshakeTest.java#L46) 和 [JGroupsCertificateCoordinatorFailoverTest.testNewCoordinatorHasRotationTask()](../../tests/clustering/src/test/java/org/keycloak/tests/clustering/JGroupsCertificateCoordinatorFailoverTest.java#L43)；前者是握手测试，后者才涉及节点退出后的轮换任务归属。

## 4. 分区后，哪些节点继续接流量

`JGROUPS_PING` 初始结构见 [26.1 迁移](../../model/jpa/src/main/resources/META-INF/jpa-changelog-26.1.0.xml#L21)，另见 [26.7 对成员表的扩展](../../model/jpa/src/main/resources/META-INF/jpa-changelog-26.7.0.xml#L21)。
`last_update` 用秒，读取时排除陈旧成员；协调者用 [KEYCLOAK_JDBC_PING2.startInfoWriter()](../../model/infinispan/src/main/java/org/keycloak/jgroups/protocol/KEYCLOAK_JDBC_PING2.java#L220) 周期刷新，不能把一次数据库快照当成实时成员视图。

```mermaid
flowchart TD
    R[读取本组新鲜成员记录] --> E{查询成功}
    E -->|否| F[ERROR 保留上次集群健康值]
    E -->|是| C[排除非协调者及已离组且未再写的旧行]
    C --> P{还有候选协调者}
    P -->|否| N[NO_COORDINATOR]
    P -->|是| S[按成员数降序 再按地址升序]
    S --> V{获胜者等于本地视图协调者}
    V -->|否| U[UNHEALTHY]
    V -->|是| X{禁止多集群且发现其他新鲜集群名}
    X -->|是| M[MULTIPLE_CLUSTERS]
    X -->|否| Y[HEALTHY]
```

- [KEYCLOAK_JDBC_PING2.trackLeftMembers()](../../model/infinispan/src/main/java/org/keycloak/jgroups/protocol/KEYCLOAK_JDBC_PING2.java#L176) 记住离开视图的成员，避免旧协调者的残留行立即参与裁决；它再次写入后可重新参与。
- [KEYCLOAK_JDBC_PING2.healthStatus()](../../model/infinispan/src/main/java/org/keycloak/jgroups/protocol/KEYCLOAK_JDBC_PING2.java#L404) 使用 [SPLIT_BRAIN_DECIDER](../../model/infinispan/src/main/java/org/keycloak/jgroups/protocol/KEYCLOAK_JDBC_PING2.java#L383)，实现是先选成员更多的分区，同数再比较地址，不能只照方法注释写成“最低 UUID 胜出”。
- [allow_multiple_clusters](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfigurator.java#L409) 随 Stateless 开关设置；允许多个集群名并不允许同名集群长期分裂。
- [健康状态转换](../../model/infinispan/src/main/java/org/keycloak/infinispan/health/impl/JdbcPingClusterHealthImpl.java#L85)把无协调者、失去分区裁决和意外多集群视为不健康，查询错误则保留前值，数据库连接池检查必须单独看。

有两条不同的检查路径：协议的 [周期任务](../../model/infinispan/src/main/java/org/keycloak/jgroups/protocol/KEYCLOAK_JDBC_PING2.java#L301)默认每 10 秒检查并处理状态转换；就绪探针经 [DefaultInfinispanConnectionProviderFactory.isClusterHealthy()](../../model/infinispan/src/main/java/org/keycloak/connections/infinispan/DefaultInfinispanConnectionProviderFactory.java#L437) 触发异步检查并读取当前结果。
健康判断不是数据库写入隔离锁，仍须让负载均衡器真正停止转发到不健康节点。

## 5. 为什么恢复后可能要清两次缓存

1. **同组网络重新合并**：[mergeEvent()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProviderFactory.java#L272) 先发起本地清理并设置待清理标志。
2. **缓存拓扑随后追上成员视图**：视图先合并时，旧分区内的 `work` 消息仍可能没有跨过去；[topologyChanged()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProviderFactory.java#L365) 确认读拓扑覆盖当前成员后再次清理。
3. **数据库可达性恢复是另一条路径**：周期性 [KEYCLOAK_JDBC_PING2.runHealthCheck()](../../model/infinispan/src/main/java/org/keycloak/jgroups/protocol/KEYCLOAK_JDBC_PING2.java#L317) 在状态恢复为 `HEALTHY` 时调用已注册回调，Stateless 工厂通过 [DatabaseAwareClusterProviderFactory.onEvent()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProviderFactory.java#L156) 发布清理事件，详情见 [06](06-invalidation.md)。

节点离开还会触发 [viewChanged()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProviderFactory.java#L286) 对已离组节点持有的任务锁进行清理。
对照 [JdbcPing2Test.testLeftCoordinatorIgnoredUntilItWritesAgain()](../../model/infinispan/src/test/java/org/keycloak/jgroups/protocol/JdbcPing2Test.java#L252)、[JdbcPing2Test.testOnHealthRestoredCallback()](../../model/infinispan/src/test/java/org/keycloak/jgroups/protocol/JdbcPing2Test.java#L339) 和 [JdbcPingReconnectCacheClearTest.clearLocalCachesClearsRealmCache()](../../tests/base/src/test/java/org/keycloak/tests/db/JdbcPingReconnectCacheClearTest.java#L65)，分别判断旧成员、健康恢复回调和本地缓存清除有没有覆盖到。
