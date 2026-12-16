# 03｜一次请求中的 Session、事务与 SPI

[上一篇：启动与装配](02-bootstrap.md) · [总览](README.md) · [下一篇：只读请求与 Realm](04-discovery-and-realm.md)

目标：解释 `session.getProvider(WellKnownProvider.class, id)` 这一行代码的前因后果。
本篇只跟普通同步 REST 请求；流式和异步响应的关闭时机另有处理。

## 第一步：先认清对象的存活范围

| 对象 | 负责什么 | 观察点 |
| --- | --- | --- |
| [KeycloakSessionFactory](../server-spi/src/main/java/org/keycloak/models/KeycloakSessionFactory.java) | 维护工厂注册信息，创建工作会话 | `getProviderFactory()`、`create()` |
| [KeycloakSession](../server-spi/src/main/java/org/keycloak/models/KeycloakSession.java) | 一段工作中的 Provider、事务和上下文入口 | `getProvider()`、`realms()`、`getTransactionManager()` |
| [KeycloakContext](../server-spi/src/main/java/org/keycloak/models/KeycloakContext.java) | 当前处理的 Realm、Client、URI 等 | `setRealm()`、`setClient()`、`getUri()` |
| [AuthenticationSessionModel](../server-spi/src/main/java/org/keycloak/sessions/AuthenticationSessionModel.java) | 一次进行中的认证，能够跨请求恢复 | `getTabId()`、`getExecutionStatus()` |
| [UserSessionModel](../server-spi/src/main/java/org/keycloak/models/UserSessionModel.java) | 登录后与用户关联的会话 | `getAuthenticatedClientSessionByClient()` |

前两行的 `Factory → Session` 是创建关系。
后两行是登录业务数据，不应把它们当作 HTTP 请求对象的别名。

## 第二步：找请求从哪里获得 Session

1. [KeycloakBeanProducer.getKeycloakSession()](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/integration/cdi/KeycloakBeanProducer.java#L38) 是请求作用域的生产方法，惰性调用 `factory.create()`。
2. [QuarkusKeycloakSessionFactory.create()](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/integration/QuarkusKeycloakSessionFactory.java#L89) 返回 `QuarkusKeycloakSession`，其主要逻辑继承自 `DefaultKeycloakSession`。
3. [REST 调用处理器的 handle()](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/integration/resteasy/TransactionalSessionHandler.java#L67) 取得真实会话，绑定当前执行线程，并在允许阻塞且事务尚未启动时开始事务。

注意第三步解除 CDI 代理时就可能触发第一步，因此这不是三个必然顺序执行的独立回调。
源码中解释了为何不能直接在生产方法开启事务：此时可能还在事件循环线程上。
JAX-RS 解析多个子资源时也可能多次进入 `handle()`，这里会检查 `isActive()`。

## 第三步：用一个实际注册项读懂 SPI

SPI（Service Provider Interface）定义一类扩展能力。
以登录协议为例，从文件内容找工厂，不依靠类名猜测。

| 顺序 | 入口 | 应找到什么 |
| --- | --- | --- |
| 1 | [SPI 注册文件](../server-spi-private/src/main/resources/META-INF/services/org.keycloak.provider.Spi#L49) | `org.keycloak.protocol.LoginProtocolSpi` |
| 2 | [LoginProtocolSpi](../server-spi-private/src/main/java/org/keycloak/protocol/LoginProtocolSpi.java) | 类型 `LoginProtocol`，工厂接口 `LoginProtocolFactory`，SPI 名 `login-protocol` |
| 3 | [工厂注册文件](../services/src/main/resources/META-INF/services/org.keycloak.protocol.LoginProtocolFactory) | 同一份文件中注册了 OIDC 和 SAML 工厂 |
| 4 | [OIDCLoginProtocolFactory.getId()](../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolFactory.java#L723) | ID 最终为 [openid-connect](../server-spi-private/src/main/java/org/keycloak/models/Constants.java#L255) |

为什么这些文本文件能生效？
[ProviderManager](../services/src/main/java/org/keycloak/provider/ProviderManager.java#L89) 协调加载器，[DefaultProviderLoader](../services/src/main/java/org/keycloak/provider/DefaultProviderLoader.java#L46) 通过 `ServiceLoader` 分别加载 SPI 和对应工厂类型。
上一章的 `loadFactories()` 再依据配置筛选，注册文件存在不等于当前环境已启用该实现。

## 第四步：分清取工厂与取实例

打开 [DefaultKeycloakSession.getOrCreateProvider()](../services/src/main/java/org/keycloak/services/DefaultKeycloakSession.java#L207)，只读命中和未命中两个分支。

```text
session.getProvider(类型, ID)
  → 用 [类型名称, ID] 查询本次会话的 providers
  → 命中：返回已有实例
  → 未命中：向会话工厂查 ProviderFactory
      → 找到工厂：factory.create(session)，放入 providers 后返回
      → 未找到：返回 null
```

不带 ID 的 `getProvider(类型)` 使用另一种键，默认实现由 [resolveDefaultProvider()](../services/src/main/java/org/keycloak/services/DefaultKeycloakSessionFactory.java#L326) 等逻辑确定。
该方法依次考虑显式默认配置、唯一工厂、正数 `order()` 中的最高值以及 ID 为 `default` 的工厂。
不要把这个选择规则套到已经指定 ID 的调用上。

对照同一工厂的两种用法：

- [RealmsResource.getProtocol()](../services/src/main/java/org/keycloak/services/resources/RealmsResource.java) 先查 **工厂**，调用 `createProtocolEndpoint()` 创建处理 URL 的子资源。
- [AuthenticationManager.redirectAfterSuccessfulFlow()](../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1033) 通过 `session.getProvider()` 取得 **协议实例**，随后调用 `authenticated()` 构造登录结果。

## 第五步：请求结束时关闭什么

普通同步响应走 [CloseSessionFilter.filter()](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/integration/jaxrs/CloseSessionFilter.java#L51)，再经 [事务辅助接口的 close()](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/transaction/TransactionalSessionHandler.java#L44) 关闭会话。
`KeycloakBeanProducer.dispose()` 提供兜底；过滤器还对 `Stream` 和 `StreamingOutput` 延后关闭。

在 [DefaultKeycloakSession.close()](../services/src/main/java/org/keycloak/services/DefaultKeycloakSession.java#L387) 中先看 `closeTransactionManager()`，再看 Provider 清理与失效通知。
若事务活跃，`rollbackOnly` 标记决定走回滚还是提交，不能只凭响应状态码推断。

## 自检

**同一个请求两次按相同类型和 ID 取 Provider，会不会创建两次？**
首次成功创建并缓存后，第二次通过相同键会命中。
换一个请求就换了一张会话级缓存表；至于工厂是否返回共享实例，要读具体的 `create()`，例如 [09](09-admin-realm.md) 的 `AdminExtProvider` 就返回自身。
