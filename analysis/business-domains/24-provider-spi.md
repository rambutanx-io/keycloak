# 24｜扩展机制与 Provider 生命周期

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/extensions/providers.adoc)

**新增一个身份源、事件出口或认证步骤时，如何选择扩展点而不修改 Keycloak 主流程？**

先判断需求能否通过已有 Mapper、Flow、Client Policy 或 Workflow 表达。
只有当现有配置无法表达新行为时，再引入需要随 Keycloak 一起部署和升级的 Provider。

## 从业务目标选择接口

| 目标 | 扩展点 | 责任范围 |
| --- | --- | --- |
| 外部用户库 | [User Storage SPI](../../docs/guides/extensions/user-storage-spi.adoc) | 用户查找、凭据校验、可选查询与同步 |
| 登录过程新增验证 | [Authentication SPI](../../docs/guides/extensions/authentication-spi.adoc) | 生成挑战、接受提交并报告当前执行项结果 |
| 向外部审计系统交付事件 | [Event Listener SPI](../../docs/guides/extensions/event-listener-spi.adoc) | 区分用户与管理事件，规划事务边界和失败补偿 |
| 提供新的域内 REST 子资源 | [Realm Resource SPI](../../docs/guides/extensions/realm-resource-spi.adoc) | 定位资源，另行实现所需的认证和权限检查 |

## 用一条实际注册链路理解装配

1. 查看 [SPI 注册表](../../server-spi-private/src/main/resources/META-INF/services/org.keycloak.provider.Spi) 中的 `LoginProtocolSpi`，它指定能力接口和工厂接口。
2. 查看 [登录协议工厂注册表](../../services/src/main/resources/META-INF/services/org.keycloak.protocol.LoginProtocolFactory)，同一个 SPI 有 OIDC、SAML 等不同实现。
3. [DefaultProviderLoader.loadSpis()](../../services/src/main/java/org/keycloak/provider/DefaultProviderLoader.java#L44) 和 [ProviderManager.load()](../../services/src/main/java/org/keycloak/provider/ProviderManager.java#L103) 发现候选，[KeycloakProcessor.configureKeycloakSessionFactory()](../../quarkus/deployment/src/main/java/org/keycloak/quarkus/deployment/KeycloakProcessor.java#L809) 将可用工厂信息纳入 Quarkus 装配。
4. 普通 `session.getProvider(type, id)` 经过 [会话级查找与缓存](../../services/src/main/java/org/keycloak/services/DefaultKeycloakSession.java#L207)，工厂的 `create` 决定是否返回新实例；不要将请求数据存入共享工厂字段。
5. 发布自定义 JAR 后按发行版流程重新构建或增强应用，所有节点使用同一版本；不要把修改注册文件当作运行中即时热加载。

## 验收与边界

分别验证启用、禁用、重复请求、并发请求和关闭时行为，确认未配置的 Realm 不会意外使用某个客户的配置。
[DefaultKeycloakSessionFactoryTest.testProviderInitialization()](../../services/src/test/java/org/keycloak/services/DefaultKeycloakSessionFactoryTest.java#L39) 与 [DefaultKeycloakSessionFactoryTest.defaultProviderFromConfigTest()](../../services/src/test/java/org/keycloak/services/DefaultKeycloakSessionFactoryTest.java#L74) 覆盖初始化及默认选择，更多上下文见 [SPI 源码阅读](../03-session-spi.md)。
示例中的内部 SPI 用于理解装配，不表示它是稳定公共 API；使用 `server-spi-private` 前要明确版本耦合和升级测试责任。

关联领域：[05 用户联邦与外部存储](05-user-federation.md) · [15 工作流与资源自动化](15-workflows.md) · [16 事件、审计与外部监听器](16-events-auditing.md)。
