# 02｜Infinispan：从一个配置文件到三类缓存操作

[专题总览](README.md) · [Stateless](01-stateless.md) · [JGroups](03-jgroups.md) · [跨集群失效](06-invalidation.md)

**先问缓存中保存的是副本、尚未持久化的业务状态，还是用来协调其他节点的消息。**
同样是清空缓存，Realm 可以从数据库重新加载，常规集群中未完成的认证却可能需要用户重新开始。
以下以 `start`、`--cache=ispn`、持久用户会话和默认 XML 为基线；不把远程模式、旧版本或自定义拓扑的行为混进默认值。

## 1. 为什么 `cache-ispn.xml` 里几乎看不到缓存名称

```mermaid
flowchart TD
    CLI[命令行或 keycloak.conf] --> M[CachingPropertyMappers]
    M --> L[cache-local.xml 无 transport]
    M --> I[cache-ispn.xml 有 transport]
    L --> P[ParserRegistry.parseFile]
    I --> P
    P --> C[CacheConfigurator 补默认定义和 revision]
    C --> T{运行模式}
    T -->|嵌入式集群| J[JGroups 发现和传输]
    T -->|本地| N[不配置集群通道]
    T -->|旧远程模式| H[移除嵌入式集群缓存]
    J --> F[连接工厂按特性裁剪缓存]
    N --> F
    H --> F
    F --> E[DefaultCacheManager]
    H --> R[按需使用 RemoteCacheManager]
```

| 顺序 | 断点 | 观察什么 |
| --- | --- | --- |
| 1 | [CachingOptions.Mechanism](../../quarkus/config-api/src/main/java/org/keycloak/config/CachingOptions.java#L43)、[配置文件映射](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/configuration/mappers/CachingPropertyMappers.java#L48) | `ispn` 和 `local` 是机制选项，分别指向 [含 transport 的 XML](../../quarkus/runtime/src/main/resources/cache-ispn.xml#L24) 和 [本地 XML](../../quarkus/runtime/src/main/resources/cache-local.xml#L23) |
| 2 | [DefaultInfinispanConnectionProviderFactory.lazyInit()](../../model/infinispan/src/main/java/org/keycloak/connections/infinispan/DefaultInfinispanConnectionProviderFactory.java#L235) | 首次需要连接时创建并复用管理器，取得 `NodeInfo`，不是每次 HTTP 请求都启动一个集群 |
| 3 | [DefaultCacheEmbeddedConfigProviderFactory.parseConfiguration()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/DefaultCacheEmbeddedConfigProviderFactory.java#L180) | 解析文件、设置生命周期和序列化、装入默认缓存、拓扑和本地配置 |
| 4 | [CacheConfigurator.applyDefaultConfiguration()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/CacheConfigurator.java#L140) 与 [CacheConfigurator.getCacheConfiguration()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/CacheConfigurator.java#L578) | 依 `transport` 和缓存名补齐缺失的定义，XML 中删掉一个名称不等于禁用它 |
| 5 | [DefaultCacheEmbeddedConfigProviderFactory.singleSiteConfiguration()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/DefaultCacheEmbeddedConfigProviderFactory.java#L207) | 校验 `work`、owner 和超时，只有集群模式才配置 JGroups；持久会话再做专门调整 |
| 6 | [DefaultInfinispanConnectionProviderFactory.createEmbeddedCacheManager()](../../model/infinispan/src/main/java/org/keycloak/connections/infinispan/DefaultInfinispanConnectionProviderFactory.java#L311) | Stateless 删除六个集群缓存定义，留下 `work`；嵌入式配置不保留 `loginFailures` |
| 7 | [DefaultInfinispanConnectionProviderFactory.getDefaultCacheManager()](../../model/infinispan/src/main/java/org/keycloak/connections/infinispan/DefaultInfinispanConnectionProviderFactory.java#L354) | 挂起当前 JTA 上下文启动 `DefaultCacheManager`，避免 JDBC 发现加入错误事务 |

`EmbeddedCacheManager` 在当前 JVM 中运行；`RemoteCacheManager` 是连接远程服务的客户端。
[运行模式判断](../../model/infinispan/src/main/java/org/keycloak/infinispan/util/InfinispanUtils.java#L50)把旧 `multi-site` 与实验性 `clusterless` 归入远程分支，后者不是“无 Infinispan”模式。
默认单集群与 [V2](05-multi-cluster-v2.md) 均不需要另起外部 Infinispan Server。

## 2. 按缓存的语义读配置

[缓存名和默认上限](../../model/infinispan/src/main/java/org/keycloak/connections/infinispan/InfinispanConnectionProvider.java#L41)与 [缓存分组](../../model/infinispan/src/main/java/org/keycloak/connections/infinispan/InfinispanConnectionProvider.java#L86)是比 XML 更完整的索引。
下面列出程序配置的缓存，不代表所有缓存都会被创建或装入业务数据。

| 名称 | 普通集群模式 | 保存的内容、限制和故障影响 | Stateless 的区别 |
| --- | --- | --- | --- |
| `realms` | LOCAL | Realm、客户端配置、角色、组及相关查询，默认上限 10,000 条 | 仍使用 |
| `users` | LOCAL | 用户实体与查询，默认上限 10,000 条，不能等同于用户总数 | 默认不选用用户缓存 Provider |
| `authorization` | LOCAL | 授权服务元数据，默认上限 10,000 条 | 仍使用 |
| `realmRevisions`、`userRevisions`、`authorizationRevisions` | LOCAL | 本节点记录失效版本，基础缓存有正上限时按其两倍配置 | 配置存在不代表每条用户查询都会使用 |
| `keys`、`crl` | LOCAL | 外部公钥与证书吊销列表分别默认最多 1,000 条；公钥最大空闲 3,600 秒 | 仍初始化，不是 Realm 签名私钥仓库 |
| `sessions`、`clientSessions` | DIST_SYNC | 持久在线会话副本，每节点每缓存默认最多 10,000 条，单 owner | 移除缓存定义，回读持久层 |
| `offlineSessions`、`offlineClientSessions` | DIST_SYNC | 持久离线会话副本，默认容量和 owner 策略同上 | 同上 |
| `authenticationSessions` | DIST_SYNC | 登录中的根会话及各标签页，按有效期管理，不可把持久用户会话当作它的备份 | JPA 接管 |
| `actionTokens` | DIST_SYNC | 一次性对象、授权码关联数据等，并非所有签发的 JWT | JPA 等相应 Provider 接管 |
| `work` | REPL_SYNC | 广播失效事件、集群内任务锁等，复制到本集群各节点 | 保留并接收跨集群事件回放 |

`LOCAL` 只读写本地副本，`DIST_SYNC` 按键定位负责节点并同步执行分布式操作，`REPL_SYNC` 将变更同步复制到集群成员。
三者都不等于数据库的同步持久化。

- [CacheConfigurator.configureSessionsCachesForPersistentSessions()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/CacheConfigurator.java#L249) 对四类持久会话设单 owner 并关闭加入节点时的内存状态拉取；原因是本地淘汰并不总能同步给备份 owner，数据库才是持久来源。
- [CacheConfigurator.ensureMinimumOwners()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/CacheConfigurator.java#L337) 为认证进度和一次性对象配置至少两个 owner，单节点环境不能凭配置产生第二份物理副本。
- [认证缓存默认超时](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/CacheConfigurator.java#L602)分别设置 3 秒锁超时和 5 秒远程调用超时，[检查顺序](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/CacheConfigurator.java#L361)发现内层超时不小于外层时会记录错误。
- [CacheConfigurator.configureLocalCachesExpiration()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/CacheConfigurator.java#L434) 在 Stateless 模式下为 Realm、用户和授权缓存配置默认一小时 lifespan，允许按缓存覆盖；这与公钥的最大空闲时间不是同一个概念。
- [CacheConfigurator.validateWorkCacheConfiguration()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/CacheConfigurator.java#L184) 要求组网时 `work` 为复制缓存，不能为了节约内存随意改成分布式缓存。

## 3. 代码中怎样使用 Infinispan

### 3.1 业务代码先选模型 API，内部实现才拿 Cache

```java
RealmModel realm = session.realms().getRealmByName("acme");
UserSessionModel login = session.sessions().getUserSession(realm, userSessionId);
```

以上假定处于有效的 `KeycloakSession` 和事务内，且 `acme` 已存在。
普通应用或自定义登录逻辑应使用模型或专用 SPI，而不是读取内部的实体封装和缓存键。
如需在服务端诊断当前节点已有的缓存，可在同一上下文里观察：

```java
var connection = session.getProvider(InfinispanConnectionProvider.class);
var existing = connection.getCache(InfinispanConnectionProvider.WORK_CACHE_NAME, false);
if (existing != null) {
    var mode = existing.getCacheConfiguration().clustering().cacheMode();
    var members = existing.getCacheManager().getMembers();
}
```

[getCache 的便捷重载](../../model/infinispan/src/main/java/org/keycloak/connections/infinispan/InfinispanConnectionProvider.java#L150)默认允许创建缓存，[显式布尔参数](../../model/infinispan/src/main/java/org/keycloak/connections/infinispan/DefaultInfinispanConnectionProvider.java#L57)直接转交给管理器。
用 `false` 是为了让观察动作不创建新缓存，返回空值也可能只是尚未启动。
这是内部实现示例，不是面向独立业务系统的稳定接口；不要向 `work` 自行写键，也不要关闭容器共享的管理器。

### 3.2 Realm 的一次命中与一次未命中

```mermaid
sequenceDiagram
    autonumber
    participant R as RealmCacheSession
    participant C as 本地 realms 与 realmRevisions
    participant J as Realm 持久层
    R->>C: getRealmByName(acme) 查询名称到 ID 的映射
    opt 名称查询未命中
        R->>J: prepareCachedRealmByName() 回源
        R->>C: addRevisioned() 尝试缓存名称查询结果
    end
    R->>R: getRealm(id) 先检查失效集合和本事务已管理对象
    R->>C: CacheManager.get(id, CachedRealm.class)
    alt 命中且版本可用
        C-->>R: CachedRealm 包装为 RealmAdapter
    else 未命中
        R->>R: RealmCacheManager.computeSerialized() 按键协调并二次检查
        R->>J: prepareCachedRealm() 读取模型
        R->>C: 核对 revision，未被更新才回填
    end
```

从 [InfinispanCacheRealmProviderFactory.lazyInit()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/InfinispanCacheRealmProviderFactory.java#L53) 找到缓存对和监听器，再按 [RealmCacheSession.getRealmByName()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmCacheSession.java#L528)、[RealmCacheSession.getRealm()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmCacheSession.java#L474)、[RealmCacheManager.computeSerialized()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmCacheManager.java#L138)、[RealmCacheSession.prepareCachedRealm()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmCacheSession.java#L495) 跟读。
`realmRevisions` 解决的是“旧查询晚回来”的问题，而不仅是判断是否命中。
假设 B 已读到旧值但尚未回填，A 修改了配置并发出失效通知；即使 B 当时没有缓存该对象，[CacheManager.invalidateObject()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/CacheManager.java#L143) 也会推进本地版本。
B 随后在 [CacheManager.addRevisioned()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/CacheManager.java#L162) 发现修订号已领先，就跳过回填。
该机制依赖通知送达，不能保证一个已经进行中的请求立刻看到另一个事务的新值。

### 3.3 一次性对象与集群任务不是普通缓存写入

普通模式下，[认证工厂初始化](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanAuthenticationSessionProviderFactory.java#L82)选择 `authenticationSessions`，[新建根会话](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanAuthenticationSessionProvider.java#L77)用 `addIfAbsentSync` 任务进入变更事务。
[一次性对象工厂](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanSingleUseObjectProviderFactory.java#L136)使用 `actionTokens`，但消费并非简单的 `get()` 加 `remove()`。

| 需求 | 实际实现 | 不能用什么替代 |
| --- | --- | --- |
| 并发消费同一条数据 | [InfinispanSingleUseObjectProvider.remove()](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanSingleUseObjectProvider.java#L89) 用带唯一标识的短期墓碑做条件替换，获胜者返回数据，异步条件删除只负责清理 | 先读后无条件删除，或把清理完成当作认领成功 |
| 暂时占用一个键 | [InfinispanSingleUseObjectProvider.putIfAbsent()](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanSingleUseObjectProvider.java#L135) 对活跃值和墓碑分支处理 | 不带过期和比较语义的覆盖写 |
| 集群内只让一个节点抢到任务 | [InfinispanClusterProvider.tryLock()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProvider.java#L150) 在 `work` 上 `putIfAbsent` 写有期限的 `LockEntry`，[同步执行路径](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProvider.java#L96)在 `finally` 中清理 | 把分布式锁等同于业务恰好完成一次 |
| 传播配置变化 | [批量 notify](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProvider.java#L190) 写入 `WrapperClusterEvent`，监听器按事件键分派，详见 [06](06-invalidation.md) | 每个节点直接写一份永久的 Realm 数据 |

对照 [InfinispanSingleUseObjectProviderTest.staleContenderCannotClaimDuringConditionalRemoveRetry()](../../model/infinispan/src/test/java/org/keycloak/models/sessions/infinispan/InfinispanSingleUseObjectProviderTest.java#L44) 和 [InfinispanSingleUseObjectProviderTest.successfulClaimDoesNotWaitForCleanup()](../../model/infinispan/src/test/java/org/keycloak/models/sessions/infinispan/InfinispanSingleUseObjectProviderTest.java#L64)，分别看竞争者和清理延迟的断言。

## 4. 最小配置与验证

以下是三种不同目标，不要把它们不加区分地叠加。

```bash
# 本地开发：不建立集群通道
bin/kc.sh start-dev --cache=local

# 普通生产集群：用较小的在线会话缓存做容量对照
bin/kc.sh start --cache=ispn --cache-embedded-sessions-max-count=1000

# 保留认证状态和 work 的原有路径，仅关闭持久会话缓存
bin/kc.sh start --cache=ispn --spi-user-sessions--infinispan--use-caches=false
```

后两条假设已有生产数据库、主机名和 TLS 配置。
只调 `sessions` 不会自动调整 `clientSessions` 和两个离线缓存，名称变换见 [CLI 缓存名拼接](../../quarkus/config-api/src/main/java/org/keycloak/config/CachingOptions.java#L190)。
关闭持久会话缓存时工厂不使用四个 Holder 的后端缓存，不能因此推断缓存定义已经从配置中删除。

1. 短时间开启 `--log-level=info,org.keycloak.connections.infinispan.DefaultInfinispanConnectionProviderFactory:debug`，在受控环境查看最终配置，不把未脱敏日志外发。
2. 在管理控制台的 Provider Info 查看 `connectionsInfinispan`，并对照 [集群视图和日志](../../docs/guides/server/caching.adoc#L441)确认实际成员数。
3. 在启用指标的构建上对比登录、刷新、内省三类负载，记录内存、缓存命中与淘汰、数据库连接等待和 P99，详见 [缓存指标](../../docs/guides/server/caching.adoc#L479)。
4. 分别做切换节点与滚动重启，比较重新读取数据和真正丢失登录状态的区别，见 [08 的对照实验](08-verification.md)。
