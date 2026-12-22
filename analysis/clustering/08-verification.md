# 08｜验证记录：本地模式、移除依赖与双站点验收

[专题总览](README.md) · [移除评估](04-removal.md) · [V2 部署](07-deployment.md) · [仓库测试指南](../../tests/docs/README.md)

**实测范围：** 在本仓库源码基线、JDK 21 和 Maven Wrapper 下运行以下四个模块测试类及独立 JVM 对照实验。
后面的 Keycloak 集成套件、四节点跨站点、数据库故障与压力演练是复现计划，不是本次已通过的结果。

## 1. 已运行：缓存与 JGroups 模块测试

在仓库根目录执行：

```bash
./mvnw -B -ntp -pl model/infinispan -am test \
  -Dtest=JGroupsConfiguratorCustomStackTest,JdbcPing2Test,CertificateMismatchHandshakeTest,InfinispanSingleUseObjectProviderTest \
  -Dsurefire.failIfNoSpecifiedTests=false
```

`-am` 会构建上游模块，最后一个参数允许这些模块没有同名测试；核对结果时不能只看 `BUILD SUCCESS`。

| 测试类 | 通过 | 跳过 | 主要证据 |
| --- | ---: | ---: | --- |
| [JGroupsConfiguratorCustomStackTest](../../model/infinispan/src/test/java/org/keycloak/spi/infinispan/impl/embedded/JGroupsConfiguratorCustomStackTest.java#L104) | 5 | 0 | 自定义协议栈的连接工厂注入、命名、测试例外和不支持的跨站配置 |
| [JdbcPing2Test](../../model/infinispan/src/test/java/org/keycloak/jgroups/protocol/JdbcPing2Test.java#L88) | 6 | 1 | 集群健康判断、离开视图的协调者、清理与恢复回调 |
| [CertificateMismatchHandshakeTest](../../model/infinispan/src/test/java/org/keycloak/jgroups/certificates/CertificateMismatchHandshakeTest.java#L46) | 2 | 0 | 握手双方证书代际不同，两个连接方向下的重载 |
| [InfinispanSingleUseObjectProviderTest](../../model/infinispan/src/test/java/org/keycloak/models/sessions/infinispan/InfinispanSingleUseObjectProviderTest.java#L44) | 8 | 0 | 条件认领、清理失败、并发与墓碑重试行为 |
| 合计 | 21 | 1 | 22 个用例，失败 0，错误 0 |

[testConcurrentStartupMultipleTimes 上的 @Ignore](../../model/infinispan/src/test/java/org/keycloak/jgroups/protocol/JdbcPing2Test.java#L77)跳过的是反复并发启动用例，不能据此宣称通过并发启动压力测试。
原始报告在本地 `model/infinispan/target/surefire-reports/`，生成物不纳入 Git。

## 2. 已运行：关闭组网与排除 JAR 的差别

目的：把“配置不建立通道”和“运行时不需要 JGroups 类”拆成两个可独立失败的问题。
以下命令适用于安装了 Python 3 与 JDK 的 Bash 环境，先执行第 1 节生成 Surefire 报告。
全程只修改临时目录和新 Java 进程的类路径，不删除 `~/.m2` 中的文件，也不修改 Keycloak 发行包。

### 2.1 从同一次构建取得两条类路径

```bash
D=$(mktemp -d)
export D
python3 - <<'PY'
from pathlib import Path
from xml.etree import ElementTree as ET
import os

report = Path('model/infinispan/target/surefire-reports/TEST-org.keycloak.jgroups.protocol.JdbcPing2Test.xml')
prop = ET.parse(report).find('.//property[@name="java.class.path"]')
cp = prop.get('value').split(os.pathsep)
assert all(Path(p).exists() for p in cp)
without = [p for p in cp if '/org/jgroups/jgroups/' not in p]
assert len(cp) - len(without) == 1, '检查实际依赖路径，必须只去掉 JGroups 本体'
for name, entries in [('full', cp), ('trim', without)]:
    (Path(os.environ['D']) / (name + '.cp')).write_text(os.pathsep.join(entries))
PY
```

### 2.2 最小 Java 对照程序

将下段保存为 `$D/LocalProbe.java`，保持同一个 shell 的 `D` 环境变量。
`work` 测试键仅写入这个临时进程自己创建的本地容器，绝不能把该段写入操作搬到运行中的 Keycloak。

```java
import org.infinispan.configuration.parsing.ParserRegistry;
import org.keycloak.spi.infinispan.impl.embedded.CacheConfigurator;
import org.keycloak.spi.infinispan.impl.embedded.JGroupsConfigurator;
import org.infinispan.manager.DefaultCacheManager;
public class LocalProbe {
  public static void main(String[] args) throws Exception {
    if (args[0].equals("class")) {
      Class.forName(JGroupsConfigurator.class.getName());
      System.out.println("initialized JGroupsConfigurator");
      return;
    }
    var holder = new ParserRegistry().parseFile(args[0]);
    System.out.println("transport=" + holder.getGlobalConfigurationBuilder().transport().getTransport());
    System.out.println("local=" + JGroupsConfigurator.isLocal(holder));
    CacheConfigurator.applyDefaultConfiguration(holder, false);
    CacheConfigurator.configureLocalCaches(org.keycloak.Config.scope("cache-embedded", "default"), holder);
    CacheConfigurator.validateWorkCacheConfiguration(holder);
    for (String name : new String[]{"realms","sessions","authenticationSessions","actionTokens","work"}) {
      var config = holder.getNamedConfigurationBuilders().get(name);
      System.out.println(name+"="+config.clustering().cacheMode());
    }
    if (JGroupsConfigurator.isLocal(holder)) {
      try (var manager = new DefaultCacheManager(holder, true)) {
        var work = manager.<String,String>getCache("work");
        work.put("test","ok");
        System.out.println("work.get=" + work.get("test"));
      }
    }
  }
}
```

程序用 [CacheConfigurator.applyDefaultConfiguration()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/CacheConfigurator.java#L140) 补默认缓存，再通过 [CacheConfigurator.configureLocalCaches()](../../model/infinispan/src/main/java/org/keycloak/spi/infinispan/impl/embedded/CacheConfigurator.java#L121) 建立 revision 配置，不走数据库注册、Quarkus 引导或特性裁剪。
`ispn` 分支只解析配置和输出缓存模式，不启动网络通道；只有 `local` 分支启动管理器。

### 2.3 编译一次，分别用新的 JVM 运行

```bash
javac -proc:none -cp "$(<"$D/full.cp")" "$D/LocalProbe.java"
xml=quarkus/runtime/src/main/resources
java -cp "$D:$(<"$D/full.cp")" LocalProbe "$xml/cache-local.xml"
java -cp "$D:$(<"$D/full.cp")" LocalProbe "$xml/cache-ispn.xml"
java -cp "$D:$(<"$D/full.cp")" LocalProbe class

# 下面两个是预期失败的对照，分别执行并检查异常，而非忽略退出状态
java -cp "$D:$(<"$D/trim.cp")" LocalProbe "$xml/cache-local.xml"
java -cp "$D:$(<"$D/trim.cp")" LocalProbe class
```

| 类路径和参数 | 本次观测 | 能证明什么 |
| --- | --- | --- |
| `full` + `cache-local.xml` | `transport=null`，五个样本缓存均为 `LOCAL`，`work.get=ok` | 可启动无组通信的本地管理器 |
| `full` + `cache-ispn.xml` | `JGroupsTransport`，`realms=LOCAL`，三种样本状态缓存为 `DIST_SYNC`，`work=REPL_SYNC` | 程序化默认配置的区别，不能证明两个节点已经成组 |
| `full` + `class` | 正常初始化 `JGroupsConfigurator` | 基准类路径能加载入口 |
| `trim` + `cache-local.xml` | `CacheConfigurationException: ISPN000327` | 排除 JGroups 后原解析路径在本环境失败 |
| `trim` + `class` | `NoClassDefFoundError: org/jgroups/conf/ProtocolStackConfigurator` | Keycloak 配置类有真实的运行时类型依赖 |

测试类路径不等同于生产包，未来换版本应以同样的单变量方法重新验证，并检查实际分发目录与 SBOM。

## 3. 已运行：同一类路径下切换 Stateless

与删除 JAR 的实验相反，本次保持 `full.cp` 不变，分别在两个新 JVM 中调用 [Profile.defaults()](../../common/src/main/java/org/keycloak/common/Profile.java#L372) 和 [Profile.configure()](../../common/src/main/java/org/keycloak/common/Profile.java#L376)，只改变 `stateless` 开关。
使用无额外覆盖的 `Config.scope("probe")`，对持久会话工厂先执行 `init()` 再读取 `useCaches()`，其他工厂直接检查 `isSupported(scope)`。

| 工厂或方法 | 默认 | 仅启用 Stateless |
| --- | --- | --- |
| `InfinispanUserSessionProviderFactory.useCaches()` | true | false |
| `InfinispanUserCacheProviderFactory` | true | false |
| `InfinispanAuthenticationSessionProviderFactory` / `JpaAuthenticationSessionProviderFactory` | true / false | false / true |
| `InfinispanSingleUseObjectProviderFactory` / `JpaSingleUseObjectProviderFactory` | true / false | false / true |
| `InfinispanRevokedTokenProviderFactory` / `JpaRevokedTokenProviderFactory` | true / false | false / true |
| `InfinispanClusterProviderFactory` / `DatabaseAwareClusterProviderFactory` | true / false | false / true |

复现时沿用第 2 节的临时目录，将下段保存为 `$D/ModeProbe.java`。

```java
import org.keycloak.Config;
import org.keycloak.common.Profile;
import org.keycloak.common.profile.CommaSeparatedListProfileConfigResolver;
import org.keycloak.authentication.jpa.JpaAuthenticationSessionProviderFactory;
import org.keycloak.singleobject.jpa.JpaSingleUseObjectProviderFactory;
import org.keycloak.revoketokens.jpa.JpaRevokedTokenProviderFactory;
import org.keycloak.models.cache.infinispan.InfinispanUserCacheProviderFactory;
import org.keycloak.models.sessions.infinispan.*;
import org.keycloak.cluster.infinispan.*;
import org.keycloak.provider.EnvironmentDependentProviderFactory;

public class ModeProbe {
    public static void main(String[] args) {
        if (args.length == 0) Profile.defaults();
        else Profile.configure(new CommaSeparatedListProfileConfigResolver("stateless", null));
        var scope = Config.scope("probe");
        var sessions = new InfinispanUserSessionProviderFactory();
        sessions.init(scope);
        System.out.println("useCaches=" + sessions.useCaches());
        for (var factory : new EnvironmentDependentProviderFactory[] {
                new InfinispanUserCacheProviderFactory(),
                new InfinispanAuthenticationSessionProviderFactory(), new JpaAuthenticationSessionProviderFactory(),
                new InfinispanSingleUseObjectProviderFactory(), new JpaSingleUseObjectProviderFactory(),
                new InfinispanRevokedTokenProviderFactory(), new JpaRevokedTokenProviderFactory(),
                new InfinispanClusterProviderFactory(), new DatabaseAwareClusterProviderFactory()}) {
            System.out.println(factory.getClass().getSimpleName() + "=" + factory.isSupported(scope));
        }
    }
}
```

```bash
javac -proc:none -cp "$(<"$D/full.cp")" "$D/ModeProbe.java"
java -cp "$D:$(<"$D/full.cp")" ModeProbe
java -cp "$D:$(<"$D/full.cp")" ModeProbe stateless
```

这个结果验证了工厂条件和缓存开关，不代表已经完成 Quarkus 的全部工厂装配、集群名称校验或 SQL 读写。
尤其是普通集群工厂的 `false` 不表示 Infinispan 消失，因为 [数据库感知工厂](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProviderFactory.java#L70)内部还调用 `super.create(session)`。

## 4. 未运行：如何补足服务器与集群测试

先按 [构建指南](../../docs/building.md) 与 [Keycloak 测试框架](../../test-framework/docs/RUNNING_TESTS.md) 准备本分支的发行包、测试依赖、数据库和容器运行环境。
下列命令分别验证不同层次，不能把 `start-dev` 单机测试当作跨集群证据。

```bash
# 单服务器上的 Stateless 相关套件
./mvnw test -pl tests/base -Dtest=StatelessTestSuite

# 参考仓库 CI，以独立集群运行 clustering 模块
KC_TEST_SERVER_STATELESS=true ./mvnw verify -pl tests/clustering
```

| 要验证的结论 | 对应源码 | 边界 |
| --- | --- | --- |
| Stateless 装配和登录状态 | [套件选择清单](../../tests/base/src/test/java/org/keycloak/tests/suites/StatelessTestSuite.java#L32)、[AuthenticationSessionProviderTest.testExpiredAuthSessions()](../../tests/base/src/test/java/org/keycloak/tests/model/AuthenticationSessionProviderTest.java#L200)、[SingleUseProviderTest.testConcurrentRemoveFromSingleUseCacheShouldFail()](../../tests/base/src/test/java/org/keycloak/tests/model/SingleUseProviderTest.java#L101) | 覆盖数据库实现的常见行为，不代表真实跨站延迟 |
| 事件存储和工厂生命周期 | [ClusterEventStoreTest.testInsertReadAndDeleteEvent()](../../tests/base/src/test/java/org/keycloak/tests/model/ClusterEventStoreTest.java#L47)、[DatabaseAwareClusterProviderFactoryTest.providerCreatedBeforePostInitCanSendClusterEvent()](../../tests/base/src/test/java/org/keycloak/tests/model/DatabaseAwareClusterProviderFactoryTest.java#L42) | 前者直接构造目标行，后者检查初始化时序，不等于已验证整条传递链 |
| 成员恢复与缓存清理 | [JdbcPingReconnectCacheClearTest.clearLocalCachesClearsRealmCache()](../../tests/base/src/test/java/org/keycloak/tests/db/JdbcPingReconnectCacheClearTest.java#L65) | 获取协议并显式调用回调，不是断网切换测试 |
| Realm 更新后另一节点回读 | [ClusteredInvalidationTest.testRealmInvalidation()](../../tests/clustering/src/test/java/org/keycloak/tests/compatibility/ClusteredInvalidationTest.java#L40) | 先预热两个节点，更新字段实际是 `clientSessionIdleTimeout`，与 [06 的显示名示例](06-invalidation.md)同属 Realm 更新 |
| 换码、刷新与退出 | [ClusteredOAuthClientTest.testAccessTokenRefresh()](../../tests/clustering/src/test/java/org/keycloak/tests/compatibility/ClusteredOAuthClientTest.java#L60)、[ClusteredOAuthClientTest.testLoginLogout()](../../tests/clustering/src/test/java/org/keycloak/tests/compatibility/ClusteredOAuthClientTest.java#L79) | 对照不同请求落点，不隐含数据库主备切换 |
| 默认缓存机制与证书协调者 | [testStartDefaultsToClustering()](../../quarkus/tests/integration/src/test/java/org/keycloak/it/cli/dist/ClusterConfigDistTest.java#L139)、[testStartDevDefaultsToLocalCaches()](../../quarkus/tests/integration/src/test/java/org/keycloak/it/cli/dist/ClusterConfigDistTest.java#L157)、[JGroupsCertificateCoordinatorFailoverTest.testNewCoordinatorHasRotationTask()](../../tests/clustering/src/test/java/org/keycloak/tests/clustering/JGroupsCertificateCoordinatorFailoverTest.java#L43) | 证书协调者用例显式跳过 Stateless 独立集群拓扑，需在同组多节点另测 |

重要区别：[Stateless 集群 CI](../../.github/workflows/ci.yml#L1348) 设置 `KC_TEST_SERVER_STATELESS=true`，[测试配置](../../test-framework/clustering/src/main/java/org/keycloak/testframework/server/ClusteredKeycloakServerSupplier.java#L19)传入开关，[ClusteredKeycloakServer.configureClusterNameIfStatelessEnabled()](../../test-framework/clustering/src/main/java/org/keycloak/testframework/server/ClusteredKeycloakServer.java#L232) 按节点编号设置不同集群名。
这能覆盖跨集群路径，但不等价于“两站点各两个成员”的环境；后者还必须证明 B1 消费后，未直接读事件表的 B2 也收到失效通知。

## 5. 未运行：两站点各两节点的验收清单

使用隔离 Realm 和最小权限测试账号，准备可定向请求到每个后端的测试入口，保持公共 Host、TLS SNI、Cookie 域和 issuer 不变。
只记录匿名化的关联标识、节点、时间、HTTP 状态和数据库汇总，不记录密码、Cookie、授权码或令牌正文。

| 操作 | 关键断言 | 反例或需要采集的证据 |
| --- | --- | --- |
| 每组启动两节点 | 两组各有本组视图和协调者；各入口均能发现相同 issuer | 不是一个四节点组，也不是四个各自独立的组 |
| A1 打开登录页，B2 提交，A2 换码 | 本次认证继续、回调关联正确、令牌校验成功 | 分开记录根会话读取、单次数据消费和登录结果，不打印敏感值 |
| B1 刷新，A1 注销，再从 B2 尝试刷新 | 已撤销的会话不能继续刷新 | 仅离线验签一个未过期的访问令牌不是撤销验证 |
| A2、B1、B2 预热 Realm，A1 更新显示名 | 正常情况下各节点下一次管理读取应看到新值 | 同时记录管理响应时间和每节点首次可见时间，关注超时后可能的差异 |
| 受控停止 B 的协调者 | B 其余节点形成新视图并能处理后续事件 | 观察视图、`CLUSTER_EVENT` 最老年龄和任务调度，不能只看进程是否存活 |
| 在隔离环境演练站点脱离与恢复 | 摘流后其他站点继续，恢复后重新读取最新 Realm 与授权状态 | 同时检查就绪、`/lb-check`、恢复回调和无新鲜目标时的通知缺口 |
| 按数据库供应商流程演练 writer 切换 | 只有正确 writer 可写，出现的失败请求可界定，冗余恢复后再接流量 | 记录失败率、恢复时长、需重登数量、数据库复制状态及失效积压 |
| 在同一负载下对比默认、仅关会话缓存、Stateless | 分别报告成功吞吐、P95/P99、堆、GC、连接等待、锁等待、写 IOPS 与提交延迟 | 固定用户规模与请求构成，再逐项改变一个变量，不用空载内存决定架构 |

最终决策应以登录正确性、撤权时效、故障恢复和数据库成本共同决定；如果目标是彻底删除 JGroups，以上行为测试之外还要补上 [04 的交付物检查](04-removal.md)。
