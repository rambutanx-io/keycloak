# 01｜仓库地图与阅读方法

[总览](README.md) · 下一篇：[02 启动与装配](02-bootstrap.md)

目标：拿到一个具体问题，能把搜索范围先缩到一个模块，再缩到一个方法。
先打开根 [pom.xml 的 modules](../pom.xml#L321)，这里列的是 Maven 聚合关系，不是请求执行顺序。

## 第一步：区分运行环境、业务逻辑和数据

| 想知道什么 | 先看哪里 | 例子 |
| --- | --- | --- |
| 服务器怎么启动 | [quarkus/](../quarkus/README.md) | `deployment` 组织构建步骤，`runtime` 承接启动与请求，`server` 生成应用，`dist` 打包发行版 |
| HTTP 请求谁处理 | [services/](../services/src/main/java/org/keycloak/) | `services/resources` 是常用路由入口，`protocol/oidc` 处理协议，`authentication` 执行认证流程 |
| 业务对象能做什么 | [server-spi/](../server-spi/src/main/java/org/keycloak/) | `models/RealmModel`、`models/KeycloakSession`、`provider/ProviderFactory` |
| 服务内部如何协作 | [server-spi-private/](../server-spi-private/src/main/java/org/keycloak/) | `Authenticator`、`LoginProtocol`、`OAuth2GrantType` 等内部接口，不能假设跨版本稳定 |
| 接口从哪里取数据 | [model/](../model/) | `storage-private` 选择存储实现，`infinispan` 提供缓存，`jpa` 负责关系数据库映射 |
| 响应字段叫什么 | [core/](../core/src/main/java/org/keycloak/) | `representations` 中有令牌及管理 API 的传输对象，OIDC 元数据在 `protocol/oidc/representations` |
| 用户看见的页面在哪 | [themes/](../themes/src/main/resources/theme/) 和 [js/apps/](../js/apps/) | 浏览器登录表单看 FreeMarker 模板，管理控制台和账户控制台看对应前端应用 |
| 怎么验证行为 | [tests/base/](../tests/base/src/test/java/org/keycloak/tests/) 和 [test-framework/](../test-framework/docs/README.md) | 前者放场景和断言，后者提供服务器、Realm、浏览器等测试资源 |

遇到协议以外的问题再展开以下目录，不必第一轮逐个读完。

| 方向 | 一个可跟进的入口 |
| --- | --- |
| SAML 登录 | [SamlProtocolFactory.createProtocolEndpoint()](../services/src/main/java/org/keycloak/protocol/saml/SamlProtocolFactory.java#L69) 返回 `SamlService`，报文相关实现再看 [saml-core/](../saml-core/) |
| 外部身份提供商登录 | [RealmsResource.getBrokerService()](../services/src/main/java/org/keycloak/services/resources/RealmsResource.java) → [IdentityBrokerService](../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java) |
| 外部用户存储 | [UserStorageManager](../model/storage-private/src/main/java/org/keycloak/storage/UserStorageManager.java) 与 [LDAPStorageProvider](../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java) |
| 资源与策略授权 | [AuthorizationService](../services/src/main/java/org/keycloak/authorization/AuthorizationService.java) 与 [RolePolicyProvider](../authz/policy/common/src/main/java/org/keycloak/authorization/policy/provider/role/RolePolicyProvider.java) |
| Kubernetes 部署 | [KeycloakController](../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java) 处理集群资源，不是登录请求入口 |

## 第二步：把业务名词对应到对象

先用一个例子固定上下文：用户在 `test` 这个 Realm 中登录某个应用。

- **Realm** 是用户、客户端与认证配置所在的管理域，URL 中的 `test` 是名称，不是内部 ID。
- **Client** 是注册到该域的应用，`getClientId()` 对应协议中的客户端标识，`getId()` 是模型内部标识。
- **User** 是登录的用户；同一个用户可在一个登录会话下访问多个客户端。
- **Provider** 是提供某项能力的实现；代码经常先拿到接口，再按 ID 找到具体工厂。

同一个 Realm 有多种表示，读到 `getDisplayName()` 时先确认接收者类型。

| 类型 | 用途 | 不要从这里推断什么 |
| --- | --- | --- |
| [RealmRepresentation](../core/src/main/java/org/keycloak/representations/idm/RealmRepresentation.java) | 管理 API 传输对象 | 不代表每个 JSON 字段都有同名数据库列 |
| [RealmModel](../server-spi/src/main/java/org/keycloak/models/RealmModel.java) | 服务端业务接口 | 看不到具体是缓存还是 JPA |
| [RealmEntity](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/RealmEntity.java) | JPA 实体 | 不决定调用者能看到哪些 API 字段 |

## 第三步：从手里的线索反查

以下命令在仓库根目录运行，使用 `rg`（ripgrep）；也可以在 IDE 中按相同范围搜索。

```bash
# 先确定同名类在哪个模块，再看类级和方法级 @Path
rg --files | rg '/RealmsResource.java$'
rg -n '@Path|getProtocol\(' services/src/main/java/org/keycloak/services/resources/RealmsResource.java

# 跳到接口时查实际注册的工厂，而不是遍历所有 implements
rg -n 'OIDCLoginProtocolFactory' services/src/main/resources/META-INF/services

# 从外部 JSON 名称回到 Java 属性，再找赋值点
rg -n '"authorization_endpoint"' core/src/main/java/org/keycloak/protocol/oidc
rg -n 'setAuthorizationEndpoint\(' services/src/main/java/org/keycloak/protocol/oidc
```

第一条会找到两个 `RealmsResource`。
[services 中的类](../services/src/main/java/org/keycloak/services/resources/RealmsResource.java) 接收公开 Realm 请求，[integration 中的接口](../integration/admin-client-core/src/main/java/org/keycloak/admin/client/resource/RealmsResource.java) 描述 Java 管理客户端调用。
若正在找登录入口，应选前者。

## 自检：给下一段代码做四栏笔记

| 输入 | 接手方法 | 留下的状态 | 可验证的输出 |
| --- | --- | --- | --- |
| Realm 名称 | `RealmsResource.resolveRealmAndUpdateSession()` | `session.getContext().setRealm(realm)` | 后续 Provider 能读到 `RealmModel` |

试着为 `authorization_endpoint` 补一行。
如果只能找到 JSON 注解，说明还差赋值点；如果能指出它使用哪一种基础 URI，就可以对照 [04](04-discovery-and-realm.md) 的答案了。
