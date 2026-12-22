# 05｜Multi-Cluster V2：两个站点如何共同提供一个身份服务

[专题总览](README.md) · [Stateless 实现](01-stateless.md) · [失效时序](06-invalidation.md) · [部署与迁移](07-deployment.md) · [官方架构说明](../../docs/guides/high-availability/multi-cluster-v2/concepts.adoc)

**Multi-Cluster V2 是多个独立 Keycloak 集群共享一套同步复制的高可用数据库，对外提供同一个身份发行者。**
两个站点都可接收应用请求，不代表每个站点有自己独立、可异步合并的可写数据库。
它适合单地域多可用区或等效低延迟环境，目标是容忍集群故障，不是离线自治、异步异地多写或零停机保证。

## 1. 物理拓扑：两个集群、一套逻辑数据库

```mermaid
flowchart TB
    U[用户、应用与管理员] --> G[全局负载均衡 auth.example.com]
    subgraph A[站点 A · clusterName = iam-a]
        LA[站点入口 A] --> A1[A1 本地缓存与 work]
        LA --> A2[A2 本地缓存与 work]
        A1 <-->|JGroups TCP| A2
    end
    subgraph B[站点 B · clusterName = iam-b]
        LB[站点入口 B] --> B1[B1 本地缓存与 work]
        LB --> B2[B2 本地缓存与 work]
        B1 <-->|JGroups TCP| B2
    end
    G -->|业务与 lb-check| LA
    G -->|业务与 lb-check| LB
    A1 --> W
    A2 --> W
    B1 --> W
    B2 --> W
    subgraph D[高可用数据库 · 示意为单写架构]
        W[可写连接入口] --> P[(当前主库)]
        P -->|同步复制| R[(同步副本)]
    end
```

- **入口层**：客户端都使用 `https://auth.example.com`；站点内负载均衡根据节点 readiness 选后端，外层根据站点是否可服务选入口。
- **组通信层**：A1、A2 同名成组，B1、B2 另成一组；两个站点之间不需要把彼此节点加入本地 `work` 的成员列表。
- **状态层**：共享 Realm、用户、客户端、认证进度、用户会话和一次性数据；示意图选用一个可写入口，具体复制、选主、故障隔离由数据库承担。
- **通知层**：站内使用 `work`，站间通过 `CLUSTER_EVENT` 传失效事件；不复制每个本地缓存值，不由 Keycloak 负责 WAL 或数据文件复制。

图中把全局入口和站点入口分别画出是为了展示故障域，裸机也可按 [官方两种拓扑](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-bare-metal.adoc#L28)让一个负载均衡器直接对所有节点做 readiness 探测。

## 2. V2 与单集群、V1 的具体区别

| 维度 | 常规单集群 | 旧 Multi-Cluster V1 | Multi-Cluster V2 |
| --- | --- | --- | --- |
| 部署边界 | 一个嵌入式集群，节点间网络需透明可达 | 多站点，依赖外部 Infinispan 及其站间复制 | 两个或更多独立的嵌入式集群，共享同步数据库 |
| 关键配置 | 生产默认 `ispn` | 旧 `multi-site` 与 `cache-remote-*` | `stateless`、`ispn`、每个集群唯一名称 |
| 登录中间态及一次性数据 | 嵌入式分布式缓存 | 外部 Infinispan | JPA 数据库记录 |
| 登录失败 | 当前常规模式为数据库 | 外部 Infinispan | 数据库 |
| 持久化登录会话 | 数据库并默认缓存 | 已有持久会话留在数据库 | 数据库，不依赖四个会话缓存 |
| 配置失效 | 本组 `work` 广播 | 外部缓存相关通知链 | 本组广播 + 站间数据库事件 + 目标组广播 |
| 成本和维护 | 监控集群、缓存与数据库 | 还要监控远程缓存复制、故障隔离和恢复 | 取消外部数据网格运维，增加数据库连接、写入和轮询负载 |

依据：[V2 引言](../../docs/guides/high-availability/multi-cluster-v2/introduction.adoc#L14)、[存储与缓存](../../docs/guides/high-availability/multi-cluster-v2/concepts.adoc#L23)、[迁移组件清单](../../docs/guides/high-availability/multi-cluster-v2/migrate-from-v1-to-v2.adoc#L15) 与 [会话缓存说明](../../docs/guides/server/caching.adoc#L102)。
V2 不是把旧 `multi-site` 加上 `stateless`；迁移需要切换功能与连接配置，见 [07](07-deployment.md)。

## 3. 三种请求，跨站点走三条不同路径

| 用户动作 | 站点 A 的结果 | 站点 B 如何继续 | 容易误判之处 |
| --- | --- | --- | --- |
| 登录页在 A，密码表单落 B | 提交根会话和标签页进度，浏览器持有相应 Cookie | `LoginActionsService.authenticateForm()` 恢复会话并继续认证 | 不会把 A 的 Java 请求对象转给 B，旧 URL、过期动作和错误 Cookie 仍会失败 |
| A 发授权码，后端请求落 B | A 持久化单次数据，授权响应经浏览器回到应用 | B 在另一条连接上处理换码，读取同一持久会话并消费单次数据 | 已消费授权码不能因站点切换而再用；网络超时也不保证服务端没有提交 |
| A 更新客户端或 Realm，B 已经缓存旧值 | A 更新数据库并发出本地和跨站失效通知 | B 的协调者取消息，经 B 的 `work` 使缓存失效，下一次访问重新读库 | 数据库同步提交与所有节点立即停止使用旧值不是一回事 |

前两行的逐请求断点见 [01](01-stateless.md)，第三行见 [06](06-invalidation.md)。
要验证最后一步，应在 B 预热同一对象再读，不能只查主库，也不能靠一个仍在有效期内的自包含 JWT 判断缓存是否失效。

## 4. 三类“主”角色必须区分

| 角色 | 选择依据 | 负责什么 | 不负责什么 |
| --- | --- | --- | --- |
| 数据库 writer | 数据库引擎与 HA 方案 | 接受写入、落实提交与故障切换 | 不决定 Keycloak 的 JGroups 成员 |
| 站内 coordinator | 本集群 JGroups 视图和 Infinispan 管理器 | 站内成员维护、协调者限定的事件轮询和证书调度 | 不必是另一个站点的协调者，也不等于数据库 writer |
| Keycloak primary cluster | 当前数据库中满足新鲜度条件的 `min(cluster_name)` | 对采用同步集群任务入口的调用做跨集群筛选 | 不选 HTTP 主站，不阻止其他站点处理登录请求 |

```mermaid
sequenceDiagram
    autonumber
    participant A as A1 的周期任务
    participant B as B1 的周期任务
    participant D as JGROUPS_PING
    participant W as iam-a 的 work
    A->>D: isUsingJdbcPing() 检查本节点，再查 getPrimaryClusterName()
    D-->>A: 示例结果 iam-a
    A->>W: InfinispanClusterProvider.tryLock() 按任务键 putIfAbsent
    W-->>A: 获得本组互斥资格后执行，结束时释放
    B->>D: 相同的资格与主集群查询
    D-->>B: iam-a 仍有新鲜记录
    B->>B: DatabaseAwareClusterProvider.executeIfNotExecuted() 返回 notExecuted
```

以 [集群感知定时任务](../../model/storage-private/src/main/java/org/keycloak/services/scheduled/ClusterAwareScheduledTaskRunner.java#L53)和 [用户联邦同步任务](../../model/storage-private/src/main/java/org/keycloak/storage/UserStorageSyncTask.java#L40)为例，关键不是哪个站点先收到 HTTP 请求。
[DatabaseAwareClusterProvider.executeIfNotExecuted()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProvider.java#L74) 在支持主集群判断时跳过非主集群，再由 [InfinispanClusterProvider.tryLock()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProvider.java#L150) 做组内互斥。
[JpaClusterEventStoreProvider.isUsingJdbcPing()](../../model/jpa/src/main/java/org/keycloak/cluster/jpa/JpaClusterEventStoreProvider.java#L148) 要求能查到本集群、本节点的新鲜记录；[JpaClusterEventStoreProvider.getPrimaryClusterName()](../../model/jpa/src/main/java/org/keycloak/cluster/jpa/JpaClusterEventStoreProvider.java#L51) 根据数据库排序规则选出最小集群名，不是按请求量或数据库所在可用区选主。

若 A 全部下线，旧记录消失或超过截止时间后，下一次符合条件的任务可在 B 取得资格；A 恢复后结果也可能再次改变。
不能把这个过程当成数据库级全局锁：查询无本节点记录时会跳过主集群筛选，[DatabaseAwareClusterProvider.executeIfNotExecutedAsync()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProvider.java#L92) 也直接委托异步路径。
事件轮询恰恰需要**每个**目标集群处理，不受“只在主集群运行”的同一约束。
对账、供应和外部副作用任务仍需幂等设计与故障切换测试。

## 5. 容量、延迟与一致性

| 项目 | 官方约束或建议 | 为什么要测 |
| --- | --- | --- |
| 数据库 | 高可用，同步复制，所有站点都能访问一致的可写数据 | 异步副本在故障后可能缺少刚改的密码、会话或授权状态 |
| 延迟 | 数据库提交建议低于 5 ms，要求低于 10 ms；站间网络 RTT 还要单独测量 | 一次登录可能有多次往返和提交，不能只测 ICMP 平均延迟 |
| 时钟 | 全节点 NTP 或等效服务，官方警告跨集群偏差大于 10 秒可能漏送消息 | 成员筛选与事件清理都使用时间戳 |
| 流量 | 外部负载均衡必须主动探测，剩余站点按故障时负载规划 | 平均各承担一半不代表单站能承担全部峰值 |
| 数据库资源 | 从 V1 迁移，官方提示 CPU 和写 IOPS 可能约为原来的两倍 | 是容量规划起点而非实测承诺，实际取决于登录、刷新和管理写入比例 |

参考 [基础设施要求](../../docs/guides/high-availability/multi-cluster-v2/introduction.adoc#L31)、[站间网络要求](../../docs/guides/high-availability/partials/network-latency.adoc#L6) 和 [迁移前提](../../docs/guides/high-availability/multi-cluster-v2/migrate-from-v1-to-v2.adoc#L74)。
官方列出的 [双 OpenShift 与 Aurora PostgreSQL 示例](../../docs/guides/high-availability/multi-cluster-v2/introduction.adoc#L65)及[测试负载](../../docs/guides/high-availability/partials/tested-load.adoc#L8)是参考环境，不是这次验证的吞吐结果，也不是产品上限。

### 同步复制为何仍可能出现重新登录

数据库集群的同步复制策略与应用是否为一笔事务请求持久提交是两个层次。
在支持的数据库和事务类型上，Keycloak 可对临时数据使用延迟或异步提交；数据库崩溃时，短时间内的会话变化仍可能丢失。
Realm、用户和凭据等持久数据使用持久提交，不能把所有表都归为临时数据，也不能对所有故障承诺零数据丢失。
如业务要求排除这项优化，可评估 `--spi-connections-jpa--quarkus--async-commit=false` 并重新压测，见 [事务说明](../../docs/documentation/upgrading/topics/changes/changes-26_8_0.adoc#L398) 和 [条件更新测试](../../tests/base/src/test/java/org/keycloak/tests/db/AsyncCommitHqlTest.java#L76)。

## 6. 故障发生时，系统实际能做到什么

| 故障 | 可预期行为 | 仍需外部系统或运维做什么 |
| --- | --- | --- |
| A1 进程退出 | A2 或 B 可继续读取已提交的状态，在途请求可能失败 | 探测、摘除和补充容量 |
| A 整站失效 | 外层负载均衡将流量导向 B | 保证 B 能访问可写数据库、同一域名证书、同一套扩展及身份源 |
| A 的节点彼此不可达但还能查库 | 发生同名分区，按 [JGroups 健康判断](03-jgroups.md) 标记失去资格的分区 | 就绪探针必须真正参与选路，合并后验证缓存重读 |
| 数据库 writer 失效 | 可能停止写入、连接超时；有新 writer 后才能恢复正常登录 | 数据库层完成晋升与旧 writer 隔离，确认同步保护重新成立 |
| 同步复制链路中断 | 部分写入可能阻塞或失败，行为由数据库配置决定 | 按数据库厂商方案处理降级，不应擅自启用两个独立 writer |
| B 错过失效通知 | 旧的 Realm 或授权配置可能暂存 | 结合积压、恢复清缓存信号与定向读取验收，不能只看 HTTP 200 |

[官方故障与恢复预期](../../docs/guides/high-availability/multi-cluster-v2/concepts.adoc#L79)的前提是此前系统健康，恢复时间通常取决于数据库和负载均衡器，可能由秒到分钟。
对高延迟跨洲、网络长期断开仍要双侧写入的场景，应重新评估架构，而不是仅放大超时。
继续阅读 [06｜数据库事件传播](06-invalidation.md) 和 [07｜部署、升级与故障处置](07-deployment.md)。
