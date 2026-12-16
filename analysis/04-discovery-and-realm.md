# 04｜跟读一个只读请求：Realm 名称如何变成 OIDC 端点地址

[上一篇：请求与 SPI](03-session-spi.md) · [总览](README.md) · [下一篇：授权请求](05-authorization.md)

目标：用一条不需要用户登录的请求，练习读路由、查模型、定位 Provider 和反查 JSON 字段。
从 [02](02-bootstrap.md) 的本地结果或 [WellKnownMediaTypeTest.defaultMediaTypeUnchanged()](../tests/base/src/test/java/org/keycloak/tests/oidc/WellKnownMediaTypeTest.java#L52) 开始。

```http
GET /realms/master/.well-known/openid-configuration
```

## 第一步：把 URL 拼回资源方法

打开 [RealmsResource](../services/src/main/java/org/keycloak/services/resources/RealmsResource.java)，从类上的 `@Path("/realms")` 往下找 `@GET` 和 `@Path("{realm}/.well-known/{alias}")`。
这里 `realm = master`，`alias = openid-configuration`。

`getWellKnown()` 交给 `getWellKnownResponse()`，它先解析 Realm、检查连接要求，再选择 Provider，最后构造 HTTP 响应。
先沿着其中的 `resolveRealmAndUpdateSession()` 下钻一次，再回到这个方法继续。

## 第二步：跟踪 `master` 这个字符串

```text
RealmsResource.resolveRealmAndUpdateSession(session, name)
  → RealmManager.getRealmByName(name)
  → session.realms() 选出的 RealmProvider.getRealmByName(name)
  → 返回 RealmModel
  → session.getContext().setRealm(realm)
```

[RealmManager 的构造方法](../services/src/main/java/org/keycloak/services/managers/RealmManager.java#L103) 已经把 `session.realms()` 保存为 `model`。
所以 `getRealmByName()` 里看不到创建 Provider 的动作。
如果结果是 `null`，资源层抛出 `NotFoundException`，后面的元数据生成不会执行。

继续读 [DefaultKeycloakSession.realms()](../services/src/main/java/org/keycloak/services/DefaultKeycloakSession.java#L292) 和 [DefaultDatastoreProvider.getRealmProvider()](../model/storage-private/src/main/java/org/keycloak/storage/datastore/DefaultDatastoreProvider.java#L157)。
默认存储实现优先取 `CacheRealmProvider`，不可用时直接取 `RealmProvider`。

### 有缓存时为什么仍会看到两次查找？

[RealmCacheSession.getRealmByName()](../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmCacheSession.java#L528) 首先查的是**名称到 ID 的索引**，命中后还要调用 [getRealm(id)](../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmCacheSession.java#L474) 取得实际模型。
名称索引和模型内容可分别命中，当前会话还可以复用 `managedRealms` 中的适配器。

| 跟踪点 | 未命中时看什么 | 返回什么 |
| --- | --- | --- |
| 名称索引 | `prepareCachedRealmByName()` → `getRealmDelegate().getRealmByName(name)` | `RealmListQuery` 中保存 Realm ID |
| 按 ID 查模型 | `prepareCachedRealm()` → `getRealmDelegate().getRealm(id)` | 缓存内容 `CachedRealm`，对外通过缓存 `RealmAdapter` 暴露 |

如果委托的是 JPA，打开 [JpaRealmProvider.getRealmByName()](../model/jpa/src/main/java/org/keycloak/models/jpa/JpaRealmProvider.java#L190)。
它使用 [RealmEntity 上的 getRealmIdByName 查询](../model/jpa/src/main/java/org/keycloak/models/jpa/entities/RealmEntity.java#L56)，只查出 ID，再调用 `session.realms().getRealm(id)`。
这看似回到了起点，其实查询条件已经由名称变成 ID，并无按名称无限递归。
需要加载实体时，[JpaRealmProvider.getRealm()](../model/jpa/src/main/java/org/keycloak/models/jpa/JpaRealmProvider.java#L155) 调用 `em.find` 并包装 JPA `RealmAdapter`。

## 第三步：从 alias 找到生成配置的 Provider

回到 `getWellKnownResponse()`，按照下面顺序读：

1. [WellKnownProviderUtil.resolveFromAlias()](../services/src/main/java/org/keycloak/services/util/WellKnownProviderUtil.java#L31) 按 `getAlias()` 过滤工厂，同一个别名取 `getPriority()` 数值最小者。
2. [WellKnownProviderFactory](../services/src/main/java/org/keycloak/wellknown/WellKnownProviderFactory.java) 默认用 `getId()` 作为别名；内置 [OIDCWellKnownProviderFactory](../services/src/main/java/org/keycloak/protocol/oidc/OIDCWellKnownProviderFactory.java#L42) 的 ID 是 `openid-configuration`。
3. 资源层用选中工厂的 ID 调用 `session.getProvider(WellKnownProvider.class, id)`，再执行 `wellKnown.getConfig()`。

这里先按别名选择工厂，再按 ID 取实例，和上一章按默认工厂选择的规则不同。

## 第四步：把输出逐字段对应到源码

对照 [OIDCWellKnownProvider.getConfig()](../services/src/main/java/org/keycloak/protocol/oidc/OIDCWellKnownProvider.java#L106) 和 [OIDCConfigurationRepresentation](../core/src/main/java/org/keycloak/protocol/oidc/representations/OIDCConfigurationRepresentation.java#L34)。
左边是 JSON 字段，右边是默认配置下的构造依据。

| 字段 | 构造依据 | 默认本地路径部分 |
| --- | --- | --- |
| `issuer` | `Urls.realmIssuer()` 使用 `FRONTEND` 基础地址 | `/realms/master` |
| `authorization_endpoint` | `FRONTEND` + `OIDCLoginProtocolService.auth` 的路径 | `/realms/master/protocol/openid-connect/auth` |
| `token_endpoint` | `BACKEND` + `OIDCLoginProtocolService.token` 的路径 | `/realms/master/protocol/openid-connect/token` |

两个端点的位置来自 `UriBuilder.path(类, 方法名)` 与资源注解，并非直接拼接一整条固定字符串。
若部署环境的前后端地址不同，或配置了 `checkConfigOverride()` 处理的覆盖值，实际 URL 可能与本地不同。

## 自检

**看到响应中有 `authorization_endpoint`，能说明已经执行了 `AuthorizationEndpoint.process()` 吗？**
不能，生成元数据只读取资源路径，无需执行授权请求。
下一篇真的访问这个地址时，才会进入协议子资源和授权端点。
