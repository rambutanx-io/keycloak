# 01｜Stateless：登录进度和登录结果分别如何落库

[专题总览](README.md) · [会话模型](../11-session-models.md) · [Infinispan](02-infinispan.md) · [V2 架构](05-multi-cluster-v2.md)

**同一个用户在两个浏览器中登录，数据库里有用户记录，并不意味着另一个节点能继续这两次登录。**
Keycloak 还需要区分认证中的根会话、每个标签页的认证进度、认证后的用户和客户端会话，以及每次换码只能消费一次的数据。
Stateless 把这些跨请求需要共享的状态放到数据库，并改变一部分缓存和集群 Provider 的选择。

## 1. 配置决定哪些工厂生效

当前仓库的 [STATELESS](../../common/src/main/java/org/keycloak/common/Profile.java#L138) 为 `DISABLED_BY_DEFAULT`，更新策略是 `SHUTDOWN`。
[26.8 升级指南](../../docs/documentation/upgrading/topics/changes/changes-26_8_0.adoc#L186)把它从预览提升为支持特性，`--features=preview` 不再代替显式开关。
下面是已有数据库、HTTPS 与主机名配置后的启动参数，不是完整生产安装命令。

```bash
bin/kc.sh start --features=stateless --cache=ispn \
  --cache-embedded-cluster-name=iam-a
```

同一集群内的节点共享 `iam-a`，第二个独立集群用 `iam-b`。
[必填条件](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/configuration/mappers/CachingPropertyMappers.java#L117)针对 Stateless 和 `ispn` 的组合，[校验器](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/configuration/mappers/CachingPropertyMappers.java#L267)拒绝默认名称 `ISPN`。
使用优化镜像要在构建阶段加入特性，不能只向 `start --optimized` 补参数，见 [07 的配置](07-deployment.md)。
保留默认的 `persistent-user-sessions`，不要同时选择旧的 `multi-site`、`clusterless` 或已弃用的易失会话方案。
[DefaultKeycloakSessionFactory.isEnabled()](../../services/src/main/java/org/keycloak/services/DefaultKeycloakSessionFactory.java#L405) 先检查工厂配置，再对环境相关工厂调用 `isSupported(scope)`，所以下表是装配选择，不是每次请求在缓存和 JPA 间双写。

| 状态或职责 | 常规嵌入式集群，默认持久会话 | 启用 Stateless，仍使用 `ispn` |
| --- | --- | --- |
| 认证会话 | [Infinispan 工厂](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanAuthenticationSessionProviderFactory.java#L149)，`authenticationSessions` | [JPA 工厂](../../model/jpa/src/main/java/org/keycloak/authentication/jpa/JpaAuthenticationSessionProviderFactory.java#L110)，`ROOT_AUTH_SESSION` 和 `AUTH_SESSION` |
| 一次性数据 | [Infinispan 工厂](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanSingleUseObjectProviderFactory.java#L184)，`actionTokens` | [JPA 工厂](../../model/jpa/src/main/java/org/keycloak/singleobject/jpa/JpaSingleUseObjectProviderFactory.java#L123)，`SINGLE_USE_OBJECT` |
| 令牌撤销记录 | [委托一次性对象](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanRevokedTokenProvider.java#L34)，另有持久化与重载逻辑 | [JPA 工厂](../../model/jpa/src/main/java/org/keycloak/revoketokens/jpa/JpaRevokedTokenProviderFactory.java#L149)，`REVOKED_TOKEN`，可缓存命中的撤销记录 |
| 登录失败 | [常规部署已有 JPA 实现](../../model/jpa/src/main/java/org/keycloak/loginfailures/jpa/JpaUserLoginFailureProviderFactory.java#L141)，`LOGIN_FAILURE` | 同样落库，不是开关打开才开始落库 |
| 已登录用户、客户端的在线和离线会话 | 数据库加四个嵌入式缓存 | [useCaches 条件](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanUserSessionProviderFactory.java#L138)为假，保留持久会话实现 |
| 用户实体 | 默认启用用户缓存 | [默认关闭用户实体缓存](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/InfinispanUserCacheProviderFactory.java#L91)，底层仍可能是 LDAP 或自定义用户存储 |
| Realm、客户端配置、组和授权策略 | 节点本地缓存和集群失效 | 仍然缓存，新增跨集群失效路径 |
| 集群通知 | [嵌入式工厂](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProviderFactory.java#L263) | [数据库感知工厂](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProviderFactory.java#L150)包装嵌入式实现 |

[工厂对照实验](08-verification.md)实际切换了两次配置，分别检查 `useCaches()` 和九个工厂的 `isSupported()` 返回值。
注意 `ClientModel` 是客户端配置，而 `AuthenticatedClientSessionModel` 是某个用户已经登录该客户端的状态。
前者在 Stateless 下仍可能命中 Realm 缓存，后者读取持久会话。
登录失败计数的旧远程模式另见 [缓存指南](../../docs/guides/server/caching.adoc#L90)，不能据旧 `loginFailures` 名称推断当前默认路径。

## 2. 在 A1 打开登录页，在 B2 继续提交

下图省略验证码、身份代理和用户同意，只保留跨请求必须恢复的状态。
A 和 B 是 [V2](05-multi-cluster-v2.md) 中共享同一逻辑数据库的两个集群，浏览器始终访问同一公共域名。

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant A as 站点 A 节点 A1
    participant D as 共享数据库
    participant K as 站点 B 节点 B2
    participant W as orders-web 后端
    B->>A: GET /realms/acme/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>client_id=orders-web, response_type=code, scope=openid
    A->>A: AuthorizationEndpointBase.createAuthenticationSession()<br/>创建或复用根会话，分配 tab_id
    A->>D: JpaAuthenticationSessionProvider.commitImpl()<br/>新根会话在 prepare 阶段登记持久化
    A-->>B: 200 登录表单、Cookie 与表单 action
    B->>K: POST /realms/acme/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>携带当前 Cookie、tab_id 和表单上下文
    K->>D: JpaAuthenticationSessionProvider.getRootAuthenticationSession()<br/>对根记录加写锁，校验 Realm 和过期时间
    K->>K: RootAuthenticationSessionAdapter.getAuthenticationSession()<br/>确认客户端和 tab，执行认证
    K->>K: AuthenticationProcessor.attachSession()<br/>创建或关联用户和客户端会话
    K->>D: OAuth2CodeParser.persistCode() 经一次性对象 SPI 写入授权码数据<br/>会话变更由各自事务提交
    K-->>B: 302 到已登记回调，返回 code、state 等
    B->>W: GET /callback（应用示例）
    W->>A: POST /realms/acme/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest() → AuthorizationCodeGrantType.process()<br/>grant_type=authorization_code、code、code_verifier 等
    A->>D: OAuth2CodeParser.parseCode()<br/>读取用户与客户端会话，JpaSingleUseObjectProvider.remove() 消费数据
    A-->>W: 校验成功后 200 令牌集，非法授权码则返回协议错误
```

这里的写库箭头表示业务依赖，不表示每次 Java 调用都单独提交，也不保证三次请求一定切换节点。
HTTP 参数和协议条款见 [Web 登录图 1](../application-flows/03-web-code.md#specs)。

### 根会话并不总是立即插入数据库

1. [AuthorizationEndpointBase.createAuthenticationSession()](../../services/src/main/java/org/keycloak/protocol/AuthorizationEndpointBase.java#L181) 先尝试恢复根，必要时由 [AuthenticationSessionManager.createAuthenticationSession()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationSessionManager.java#L67) 创建并设置 Cookie。
2. [随机 ID 创建分支](../../model/jpa/src/main/java/org/keycloak/authentication/jpa/JpaAuthenticationSessionProvider.java#L60)先写入当前 Provider 的 `transientSessions`，用 `enlistPrepare()` 登记提交准备工作。
3. [JpaAuthenticationSessionProvider.commitImpl()](../../model/jpa/src/main/java/org/keycloak/authentication/jpa/JpaAuthenticationSessionProvider.java#L188) 对仍存在的新根执行 `persist()`；若在本次事务内已经移除，则无需先插入再删除。
4. [指定 ID 的重建分支](../../model/jpa/src/main/java/org/keycloak/authentication/jpa/JpaAuthenticationSessionProvider.java#L77)尝试插入缺失行再加锁读取，处理并发删除、Realm 不一致和过期根，不能把它当作随机 ID 的相同路径。
5. [AuthenticationSessionManager.getCurrentAuthenticationSession()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationSessionManager.java#L86) 与 [JpaAuthenticationSessionProvider.getRootAuthenticationSession()](../../model/jpa/src/main/java/org/keycloak/authentication/jpa/JpaAuthenticationSessionProvider.java#L116) 先检查当前上下文，再通过 `PESSIMISTIC_WRITE` 查根记录；错误 Realm 和已过期记录不会恢复为有效登录。
6. [RootAuthenticationSessionAdapter.getAuthenticationSession()](../../model/jpa/src/main/java/org/keycloak/authentication/jpa/RootAuthenticationSessionAdapter.java#L133) 要求 `tabId` 对应的客户端也匹配，[新开标签页](../../model/jpa/src/main/java/org/keycloak/authentication/jpa/RootAuthenticationSessionAdapter.java#L146)达到上限时会移除时间戳最早的子会话。

表结构见 [ROOT_AUTH_SESSION](../../model/jpa/src/main/resources/META-INF/jpa-changelog-26.7.0.xml#L373) 和 [AUTH_SESSION](../../model/jpa/src/main/resources/META-INF/jpa-changelog-26.7.0.xml#L403)，实体上还包含 [根版本号](../../model/jpa/src/main/java/org/keycloak/authentication/jpa/RootAuthenticationSessionEntity.java#L108) 和 [子版本号](../../model/jpa/src/main/java/org/keycloak/authentication/jpa/AuthenticationSessionEntity.java#L60)。
大量并发标签页可能争用同一根会话行，应同时观察数据库锁等待和登录耗时，而不只看 JVM 堆。

### 为什么两个站点不能同时成功消费同一个授权码

[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229) 生成响应，[OAuth2CodeParser.persistCode()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2CodeParser.java#L49) 把序列化的数据和有效期交给 `session.singleUseObjects()`。
换码进入 [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) 后，[OAuth2CodeParser.parseCode()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2CodeParser.java#L68) 先找对应的会话，再调用 `remove()`，最后继续检查用户、客户端、会话绑定和过期时间。

- [JpaSingleUseObjectProvider.remove()](../../model/jpa/src/main/java/org/keycloak/singleobject/jpa/JpaSingleUseObjectProvider.java#L73) 以写锁读取、删除记录，过期数据不返回；并发读取同一键时，预期成功提交的消费只有一次。
- [JpaSingleUseObjectProvider.putIfAbsent()](../../model/jpa/src/main/java/org/keycloak/singleobject/jpa/JpaSingleUseObjectProvider.java#L99) 则是对不存在或已过期的键做条件占用，针对数据库的冲突处理和受影响行数有不同分支，不是先 `contains()` 再 `put()`。
- [JpaRevokedTokenProvider.contains()](../../model/jpa/src/main/java/org/keycloak/revoketokens/jpa/JpaRevokedTokenProvider.java#L77) 先查本地正命中，再查数据库并按剩余时间缓存已撤销记录；没有查到不等于可以永久缓存“未撤销”。

数据库回滚、授权码过期和应用没有收到网络响应是三种不同结果，不能据客户端超时断定授权码尚未消费。
并发断言可从 [SingleUseProviderTest.testConcurrentRemoveFromSingleUseCacheShouldFail()](../../tests/base/src/test/java/org/keycloak/tests/model/SingleUseProviderTest.java#L101) 读起，缓存模式下的不同实现见 [02](02-infinispan.md)。

## 3. 登录后的会话为何仍依赖 `model/infinispan`

```mermaid
flowchart TD
    A[session.sessions] --> B[InfinispanUserSessionProviderFactory]
    B --> C[PersistentUserSessionProvider]
    C --> T[事务内变更集合]
    T -->|已持有| R[返回当前事务的视图]
    T -->|未持有| H{有会话缓存吗}
    H -->|普通模式| I[按在线或离线选择缓存]
    I -->|命中可用记录| R
    I -->|未命中| J[JpaUserSessionPersisterProvider]
    H -->|Stateless| J
    J --> D[(OFFLINE_USER_SESSION 和 OFFLINE_CLIENT_SESSION)]
```

- [InfinispanUserSessionProviderFactory.create()](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanUserSessionProviderFactory.java#L110) 在持久化分支创建 `PersistentUserSessionProvider`，不是改成一个全新的 `JpaUserSessionProvider`。
- [无缓存分支](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanUserSessionProviderFactory.java#L189)为四种会话构造没有底层缓存的 Holder，[InfinispanUserSessionProviderFactory.createPersistentTransaction()](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanUserSessionProviderFactory.java#L409) 仍然注册用户和客户端变更事务。
- [PersistentUserSessionProvider.getUserSession()](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/PersistentUserSessionProvider.java#L198) 经 [UserSessionPersistentChangelogBasedTransaction.get()](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/changes/UserSessionPersistentChangelogBasedTransaction.java#L55) 先查事务内变更，再选缓存或持久化层；关闭二级缓存不等于一个请求内每次 getter 都访问数据库。
- [JpaUserSessionPersisterProvider.loadUserSession()](../../model/jpa/src/main/java/org/keycloak/models/jpa/session/JpaUserSessionPersisterProvider.java#L338) 和 [JpaUserSessionPersisterProvider.loadClientSession()](../../model/jpa/src/main/java/org/keycloak/models/jpa/session/JpaUserSessionPersisterProvider.java#L467) 分别装载用户和客户端会话，表名中的 `OFFLINE` 是历史命名，实际要看 [用户会话 OFFLINE_FLAG](../../model/jpa/src/main/java/org/keycloak/models/jpa/session/PersistentUserSessionEntity.java#L155) 和 [客户端会话 OFFLINE_FLAG](../../model/jpa/src/main/java/org/keycloak/models/jpa/session/PersistentClientSessionEntity.java#L106)。

写操作还有两条路径：[DefaultInfinispanTransactionProviderFactory.postInit()](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/transaction/DefaultInfinispanTransactionProviderFactory.java#L94) 会检查配置及运行时 `READ COMMITTED` 隔离级别。
条件满足时，[DefaultInfinispanTransactionProvider.prepareStep()](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/transaction/DefaultInfinispanTransactionProvider.java#L86) 尝试把锁定成功的数据库更新并入主事务，否则剩余任务由 [DefaultInfinispanTransactionProvider.commitImpl()](../../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/transaction/DefaultInfinispanTransactionProvider.java#L65) 在后续阶段处理。
因此不能把每一次会话写、Realm 写、事件写都理解成同一个数据库事务。

## 4. 判断切换是否真的生效

| 验证方法 | 期待的证据 | 不足以证明的现象 |
| --- | --- | --- |
| 只访问授权端点，停在交互页 | 隔离库里出现待完成的根和子记录，切换站点仍能继续 | 登录成功后查不到根记录，可能只是已经清理 |
| 登录后从另一站点刷新 | 持久会话能回读，客户端和用户绑定正确 | 旧 Access Token 本地验签成功 |
| 更新 Realm | 本地缓存仍存在，跨集群出现失效传播 | `sessions` 缓存空并不代表没有 `work` |
| 切换前后压测 | 同时比较每秒事务、连接池等待、锁等待、提交延迟和刷新 P99 | 缓存命中率变化不能单独证明吞吐提升 |

[Stateless 测试套件配置](../../tests/base/src/test/java/org/keycloak/tests/suites/StatelessTestSuite.java#L67)显式使用 `ISPN` 和 `C1`，不是无缓存的测试。
对照 [AuthenticationSessionProviderTest.testLoginSessionsCRUD()](../../tests/base/src/test/java/org/keycloak/tests/model/AuthenticationSessionProviderTest.java#L73)、[AuthenticationSessionProviderTest.testNearMissAuthSessionSurvivesCoarseExpiration()](../../tests/base/src/test/java/org/keycloak/tests/model/AuthenticationSessionProviderTest.java#L342) 和 [AsyncCommitHqlTest.authenticationSessionAllowsAsyncCommit()](../../tests/base/src/test/java/org/keycloak/tests/db/AsyncCommitHqlTest.java#L183)，分别验证增删改查、过期边界和事务标志。
下一步读 [02｜缓存与事务](02-infinispan.md) 或 [06｜跨集群失效](06-invalidation.md)。
