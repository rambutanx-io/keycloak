# 02｜从 start-dev 到服务就绪

[上一篇：仓库地图](01-repository-map.md) · [总览](README.md) · [下一篇：请求、事务与 SPI](03-session-spi.md)

目标：解释第一次 HTTP 请求到达之前，Keycloak 已经准备好了什么。
先区分三个时间点：Quarkus 构建或重新增强应用、启动应用、处理请求。
构建步骤可能由启动命令触发，但不会在每次请求里重复执行。

## 第一步：跟命令走到 Quarkus

打开 [KeycloakMain.main()](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/KeycloakMain.java#L71)，沿着重载找到 `picocli.parseAndRun(cliArgs)`。
命令解析器选中 [StartDev](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/cli/command/StartDev.java) 后，真正的启动逻辑在父类。

```text
KeycloakMain.main
  → Picocli.parseAndRun
  → 选中 StartDev，沿父类执行 AbstractAutoBuildCommand.runCommand
  → Picocli.start
  → KeycloakMain.start → Quarkus.run
```

在 [AbstractAutoBuildCommand.runCommand()](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/cli/command/AbstractAutoBuildCommand.java#L111) 看配置校验和启动条件，再看 [Picocli.start()](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/cli/Picocli.java#L914)。
读到 `Quarkus.run` 就暂停，下一段由框架驱动，不会从这里直接调用某个 REST 资源。

## 第二步：查清 Provider 工厂从哪里来

先读 [Quarkus 模块说明](../quarkus/README.md)，再按下表核对当前代码。
模块说明的示例仍使用 `configSessionFactory`，在本提交中要搜的是 `configureKeycloakSessionFactory` 和 `createSessionFactory`。

| 时间 | 源码位置 | 读代码时跟踪的值 |
| --- | --- | --- |
| 构建或重新增强 | [KeycloakProcessor.loadFactories()](../quarkus/deployment/src/main/java/org/keycloak/quarkus/deployment/KeycloakProcessor.java#L1088) | `ProviderManager` 加载 SPI 与工厂，按配置筛选可用实现 |
| 同一构建阶段 | [configureKeycloakSessionFactory()](../quarkus/deployment/src/main/java/org/keycloak/quarkus/deployment/KeycloakProcessor.java#L809) | 收集工厂类、默认 ID 和预配置实现，声明单例合成 Bean |
| Quarkus 静态初始化 | [KeycloakRecorder.createSessionFactory()](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/KeycloakRecorder.java#L224) | 由记录的代码创建 `QuarkusKeycloakSessionFactory` |
| 工厂构造 | [QuarkusKeycloakSessionFactory](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/integration/QuarkusKeycloakSessionFactory.java#L38) | 获取各 Provider 工厂实例，调用 `factory.init(scope)`，建立查找表 |

这里的 `@Record(ExecutionTime.STATIC_INIT)` 是关键。
构建步骤让 Quarkus 记录初始化逻辑；运行应用时执行记录下来的代码，并不是在 HTTP 请求中扫描所有 JAR。
所以调试已构建的发行版时，不要期待刷新浏览器会命中 `KeycloakProcessor` 的断点。

## 第三步：找到应用启动事件

[QuarkusKeycloakApplication.onStartupEvent()](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/integration/jaxrs/QuarkusKeycloakApplication.java#L74) 观察 `StartupEvent`。
开发模式直接调用 `startup()`；其他模式还可能按配置异步启动。
这里的 `createSessionFactory()` 从 Arc 容器取回上一步注册的单例，不是重新发现一遍 SPI。

接下来按顺序读父类 [KeycloakApplication](../services/src/main/java/org/keycloak/services/resources/KeycloakApplication.java#L76)：

1. `startup()` 准备临时目录和加密环境，取得会话工厂，进入 `runBootstrap()`。
2. `runBootstrap()` 调用会话工厂的 `init()`，由 [DefaultKeycloakSessionFactory](../services/src/main/java/org/keycloak/services/DefaultKeycloakSessionFactory.java#L151) 组织 Provider 工厂的 `postInit()`。
3. `runJobInTransactionWithResult()` 在事务中取得启动锁，执行 `bootstrap(session)`，最后释放锁。
4. [bootstrap()](../services/src/main/java/org/keycloak/services/resources/KeycloakApplication.java#L141) 区分新安装和已有数据；新安装且导入内容不包含主 Realm 时才创建主 Realm。
5. 常规启动路径随后发布 `PostMigrationEvent`，调用 `setBootstrapCompleted()`。

读到这里应能区分 **Provider 工厂初始化**、**数据库中初始数据的准备** 和 **一次请求的会话创建**。
最后一项看 `QuarkusKeycloakSessionFactory.create()`，下一篇继续。

## 可选实验：在本机观察只读请求

按 [构建说明](../docs/building.md) 准备 JDK 21 或 25、Git，使用仓库自带的 Maven Wrapper。
以下命令在仓库根目录执行，只构建服务器和上游模块，不运行测试。

```bash
java -version
./mvnw -pl quarkus/deployment,quarkus/dist -am -DskipTests clean install
ls quarkus/dist/target/*.zip
```

解压生成的服务器 ZIP，进入解压出的 Keycloak 目录，在本机开发环境运行：

```bash
bin/kc.sh start-dev --http-host=127.0.0.1
```

启动完成后，在另一终端读取默认主 Realm 的公开元数据，无需创建管理员。

```bash
curl -fsS http://127.0.0.1:8080/realms/master/.well-known/openid-configuration
```

找到 `issuer`、`authorization_endpoint` 和 `token_endpoint`，保留三个字段供 [04](04-discovery-and-realm.md) 对照。
`start-dev` 仅用于开发，跑 [10 的集成测试](10-tests.md) 前先停止该进程以释放端口。

## 自检

**为什么 `KeycloakApplication.bootstrap()` 中也有 `KeycloakSession`，此时明明没有浏览器请求？**
沿 `runJobInTransactionWithResult()` 看传入的工厂和回调参数：服务器内部任务也能创建会话来完成一段事务工作。
HTTP 请求只是这种工作单元最常见的使用场景。
