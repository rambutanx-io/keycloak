# 11｜Keycloak 的 Session：从一次请求到单点登录

[源码阅读总览](README.md) · [请求与事务](03-session-spi.md) · [登录后的会话挂接](07-sessions-and-code.md)

**`QuarkusKeycloakSession` 管一次工作，`AuthenticationSessionModel` 记登录进度，`UserSessionModel` 记登录结果，`AuthenticatedClientSessionModel` 记某个应用与这次登录的关系。**
它们都不是 Servlet 的 `HttpSession`。
判断一段代码里 `session` 指什么，先看变量的声明类型，再看它用什么标识找回状态。

## 一、先认清五个核心对象

下表的“跨请求”指后续请求能重新查到业务状态，不表示服务器一直保留同一个 Java 实例。

| 对象 | 管什么 | 跨请求吗 | 典型结束时机 |
| --- | --- | --- | --- |
| [KeycloakSession](../server-spi/src/main/java/org/keycloak/models/KeycloakSession.java) | 当前工作单元的事务、Provider、上下文 | 否 | 请求或后台任务结束，调用 `close()` |
| [RootAuthenticationSessionModel](../server-spi/src/main/java/org/keycloak/sessions/RootAuthenticationSessionModel.java) | 同一 Realm 中一组进行中的认证，浏览器场景下通常对应一个浏览器会话 | 是 | 最后一个子会话移除、超时或主动清理 |
| [AuthenticationSessionModel](../server-spi/src/main/java/org/keycloak/sessions/AuthenticationSessionModel.java) | 一次认证尝试，记录执行进度、已识别用户、协议参数、待办动作 | 是 | 当前认证完成、被移除或过期 |
| [UserSessionModel](../server-spi/src/main/java/org/keycloak/models/UserSessionModel.java) | 一次用户登录及其单点登录（SSO）状态，包含开始时间、最近刷新时间、客户端关联 | 通常是，临时模式除外 | 注销、撤销或超时 |
| [AuthenticatedClientSessionModel](../server-spi/src/main/java/org/keycloak/models/AuthenticatedClientSessionModel.java) | 某次用户登录下，一个客户端的协议、活动时间及刷新相关状态 | 通常是，依附于用户会话 | 从用户会话分离、过期或随父会话结束 |

### `QuarkusKeycloakSession` 和 `HttpSession` 到底有什么关系？

[QuarkusKeycloakSession](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/integration/QuarkusKeycloakSession.java) 继承 `DefaultKeycloakSession`，只重写了上下文创建方法。
[QuarkusKeycloakContext](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/integration/resteasy/QuarkusKeycloakContext.java) 可以取得当前 HTTP 请求和响应，这不代表它在浏览器的两次请求之间保留数据。

- **普通 REST 请求**：[KeycloakBeanProducer](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/integration/cdi/KeycloakBeanProducer.java#L38) 用 `@RequestScoped` 按需创建工作会话，[close()](../services/src/main/java/org/keycloak/services/DefaultKeycloakSession.java#L387) 处理事务和资源释放，不等于用户注销。
- **后台任务**：[KeycloakModelUtils.runJobInTransactionWithResult()](../server-spi-private/src/main/java/org/keycloak/models/utils/KeycloakModelUtils.java#L526) 直接调用 `factory.create()`，没有浏览器也可以创建工作会话。
- **应用自己的登录态**：接入 Keycloak 的应用可以使用 Servlet `HttpSession` 管理本地状态，例如 [WildFly SAML 适配器中的监听器](../adapters/saml/wildfly-elytron/src/main/java/org/keycloak/adapters/saml/elytron/IdMapperUpdaterSessionListener.java#L37)。
  应用本地会话与 Keycloak 的 SSO 会话有各自的生命周期，不能仅凭其中一个已结束就判断另一个也已结束。

## 二、用两个标签页和两个应用看清关系

假设用户先在两个标签页打开应用 A 的登录页面，两个请求复用了同一根认证会话。
随后用户在第一个标签页完成登录，又在同一浏览器访问应用 B，且允许复用 SSO。

```text
登录进行中：按 tabId 区分进度                 登录完成后：按客户端内部 ID 区分应用

RootAuthenticationSessionModel R             UserSessionModel U
├─ tab-1 → 认证进度（应用 A） ──完成登录──→   ├─ UUID-A → 已认证客户端会话 A
└─ tab-2 → 认证进度（应用 A）                └─ UUID-B → 已认证客户端会话 B（稍后加入）
```

1. **打开登录页**：[createAuthenticationSession()](../services/src/main/java/org/keycloak/protocol/AuthorizationEndpointBase.java#L181) 查找或创建根会话，并为请求创建子会话。
   `tabId` 是 Keycloak 为这次认证分配的标识，不是浏览器进程提供的固定标签页编号。
2. **提交表单**：工作会话已经更换，[AuthenticationSessionManager](../services/src/main/java/org/keycloak/services/managers/AuthenticationSessionManager.java#L67) 通过浏览器 Cookie 找根会话，再用客户端和 `tabId` 找子会话。
   [AuthenticationSessionCompoundId](../server-spi/src/main/java/org/keycloak/sessions/AuthenticationSessionCompoundId.java#L31) 把根会话 ID、`tabId` 和客户端 UUID 组合在一起。
3. **完成登录**：[AuthenticationProcessor.attachSession()](../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1159) 查找或创建用户会话，[TokenManager.attachAuthenticationSession()](../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L539) 创建、复用或重启客户端会话 A。
   [成功后的清理逻辑](../services/src/main/java/org/keycloak/services/managers/AuthenticationSessionManager.java#L218) 先移除 `tab-1` 的认证进度，再根据剩余子会话和超时设置处理根会话。
4. **访问应用 B**：[CookieAuthenticator](../services/src/main/java/org/keycloak/authentication/authenticators/browser/CookieAuthenticator.java#L54) 检查已有身份和本次认证要求，满足条件时复用 U，随后挂接客户端会话 B。
   若要求重新验证或提高认证等级，已有 SSO 会话也不保证跳过登录页面。

**两个标签页不等于两个客户端会话，两个客户端也不等于两次用户登录。**
`U.getAuthenticatedClientSessions()` 的键是 `client.getId()`，不是 `client.getClientId()`，也不是 `tabId`。
同一个用户还可以在其他浏览器或设备上拥有另一条独立的 `UserSessionModel`。

## 三、读到 `session.sessions()` 时应该怎么拆？

[DefaultKeycloakSession](../services/src/main/java/org/keycloak/services/DefaultKeycloakSession.java#L318) 中的两个复数方法返回的是 **Provider**，不是会话对象或会话列表。
下面用 `kc` 代表工作会话，避免把不同类型都命名为 `session`。

```java
// 已知当前 Realm、客户端及对应标识时，分别查两棵树。
RootAuthenticationSessionModel root = kc.authenticationSessions()
        .getRootAuthenticationSession(realm, rootId);
AuthenticationSessionModel auth = root == null ? null
        : root.getAuthenticationSession(client, tabId);

UserSessionModel user = kc.sessions().getUserSession(realm, userSessionId);
AuthenticatedClientSessionModel app = user == null ? null
        : user.getAuthenticatedClientSessionByClient(client.getId());
```

这是两组独立的查找示例，不要求四个对象同时存在。
例如，用户已登录且认证进度已清理时，`auth` 可以为空，`user` 和 `app` 仍然存在。

| 代码入口 | 何时使用 |
| --- | --- |
| [kc.getContext().getAuthenticationSession()](../server-spi/src/main/java/org/keycloak/models/KeycloakContext.java#L119) | 取当前请求已关联的认证进度，不在认证流程时可为空 |
| [kc.getContext().getUserSession()](../services/src/main/java/org/keycloak/services/DefaultKeycloakContext.java#L239) | 取当前上下文已设置的用户会话，不会自动查询浏览器或数据库 |
| [kc.authenticationSessions()](../server-spi/src/main/java/org/keycloak/sessions/AuthenticationSessionProvider.java) | 创建、查询或移除根认证会话 |
| [kc.sessions()](../server-spi/src/main/java/org/keycloak/models/UserSessionProvider.java) | 管理在线、离线的用户会话和客户端会话 |
| [clientSessionCtx.getClientSession()](../server-spi/src/main/java/org/keycloak/models/ClientSessionContext.java#L32) | 从请求级 `ClientSessionContext` 中取出已认证客户端会话，前者还提供当前计算出的 scope、角色和映射器 |

### 写扩展时，临时数据放在哪里？

| 需要保留多久 | 写入位置 | 边界 |
| --- | --- | --- |
| 只在本次工作中使用 | `kc.setAttribute(key, value)` | 不会随下一次表单提交恢复 |
| 认证器需要在下一次交互中继续使用 | `auth.setAuthNote(key, value)` | 认证流程重启时清除 |
| 属于客户端的协议参数 | `auth.setClientNote(key, value)` | 认证流程重启时保留，挂接后复制到客户端会话 |
| 登录成功后要提供给用户会话 | `auth.setUserSessionNote(key, value)` | 挂接时复制到用户会话，不应把仅属于某个客户端的数据放在这里 |

对照 [AuthenticationSessionModel 的 Note 接口注释](../server-spi/src/main/java/org/keycloak/sessions/AuthenticationSessionModel.java#L107) 与 [TokenManager 的两段复制循环](../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L573)。
跨请求要保存的是必要的数据或标识，不是 `KeycloakSession`、Provider 或模型适配器的 Java 引用。

## 四、在线、离线、临时：不是三套独立的类

`isOffline()` 表示这份状态服务于在线还是离线访问。
[getPersistenceState()](../server-spi/src/main/java/org/keycloak/models/UserSessionModel.java#L141) 表示这份状态是否需要保留到下次请求。

| 场景 | 代码入口 | 含义 |
| --- | --- | --- |
| 在线登录 | `kc.sessions().getUserSession(realm, id)` | 浏览器 SSO 等场景复用的用户会话，可挂接多个客户端 |
| 离线访问 | `kc.sessions().getOfflineUserSession(realm, id)` | 获准离线访问后维护的用户会话及对应离线客户端会话，有独立的有效期和撤销逻辑 |
| 临时用户会话 | `SessionPersistenceState.TRANSIENT` | 只为本次处理提供用户与客户端上下文，不留下供后续请求恢复的登录记录 |

在 [ClientCredentialsGrantType](../services/src/main/java/org/keycloak/protocol/oidc/grants/ClientCredentialsGrantType.java#L102) 中，服务账号即使没有浏览器，也会创建认证会话并挂接一个临时用户会话，以便复用令牌生成逻辑。
所以看到 `createUserSession()` 并不一定意味着用户多了一条可见的 SSO 登录记录。

获准签发离线令牌时，[DefaultRefreshTokenProvider](../services/src/main/java/org/keycloak/protocol/oidc/refresh/DefaultRefreshTokenProvider.java#L60) 会触发 [UserSessionManager.createOrUpdateOfflineSession()](../services/src/main/java/org/keycloak/services/managers/UserSessionManager.java#L57)。
它先创建或更新离线用户会话，再处理对应的离线客户端会话。
[OfflineUserSessionModel](../server-spi-private/src/main/java/org/keycloak/models/OfflineUserSessionModel.java) 是内部扩展接口，业务代码判断是否离线应看 `isOffline()`，不能仅凭类名或 `instanceof`。

### 相同的 ID 不一定代表相同的会话

- 普通登录创建用户会话时，[创建分支](../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1200) 可以直接使用根认证会话的 ID。
- 离线用户会话与来源在线用户会话也可以共用 ID，但分别查找、过期和撤销。
- [TokenManager.validateToken()](../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L180) 根据刷新令牌类型选择在线或离线查询，并不只靠 ID 判断。

调试时请同时记录 Realm、会话种类和关联关系，不要只比较字符串；无需记录真实 Cookie、令牌或完整会话 ID。

## 五、状态存在哪里，什么时候失效？

### 存储：先看 Provider，再看表名

| 状态 | 当前源码中的实现选择 |
| --- | --- |
| 认证进度 | 未启用 `STATELESS` 时可走 [嵌入式 Infinispan](../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanAuthenticationSessionProviderFactory.java#L149) 或 [远程 Infinispan](../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/remote/RemoteInfinispanAuthenticationSessionProviderFactory.java#L68)；启用该特性时可走 [JPA](../model/jpa/src/main/java/org/keycloak/authentication/jpa/JpaAuthenticationSessionProviderFactory.java#L110)，对应 [ROOT_AUTH_SESSION](../model/jpa/src/main/java/org/keycloak/authentication/jpa/RootAuthenticationSessionEntity.java#L83) 和 [AUTH_SESSION](../model/jpa/src/main/java/org/keycloak/authentication/jpa/AuthenticationSessionEntity.java#L37) |
| 用户与客户端会话 | 当前 [Profile](../common/src/main/java/org/keycloak/common/Profile.java#L146) 默认启用 `PERSISTENT_USER_SESSIONS`；[InfinispanUserSessionProviderFactory.create()](../model/infinispan/src/main/java/org/keycloak/models/sessions/infinispan/InfinispanUserSessionProviderFactory.java#L110) 在持久化分支返回 `PersistentUserSessionProvider` |

JPA 表 [OFFLINE_USER_SESSION](../model/jpa/src/main/java/org/keycloak/models/jpa/session/PersistentUserSessionEntity.java#L112) 和 [OFFLINE_CLIENT_SESSION](../model/jpa/src/main/java/org/keycloak/models/jpa/session/PersistentClientSessionEntity.java#L67) 不只用于离线记录。
在持久化路径上，[JpaSessionUtil.offlineToString()](../model/jpa/src/main/java/org/keycloak/models/jpa/session/JpaSessionUtil.java#L29) 将在线映射为 `OFFLINE_FLAG = '0'`，离线映射为 `'1'`。
单次会话的 `TRANSIENT` 标志与部署级是否启用持久化是两个不同的判断。

### 过期：登录页、用户会话和客户端会话分别计时

| 现象 | 先检查什么 | 源码入口 |
| --- | --- | --- |
| 页面还在，但提交时认证操作已超时 | 当前登录或用户操作的有效期，与根认证会话保留时间分开看 | [ClientSessionCode.isActionActive()](../services/src/main/java/org/keycloak/services/managers/ClientSessionCode.java#L157)、[SessionExpiration](../server-spi-private/src/main/java/org/keycloak/models/utils/SessionExpiration.java#L27) |
| 整次 SSO 不再有效 | 用户会话开始时间、最近刷新时间、在线或离线策略、Remember Me 配置 | [AuthenticationManager.isSessionValid()](../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L209) |
| 一个应用的会话失效，另一个仍有效 | 客户端会话自己的开始时间、活动时间、客户端覆盖设置及父会话上限 | [isClientSessionValid()](../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L237)、[SessionExpirationUtils](../server-spi-private/src/main/java/org/keycloak/models/utils/SessionExpirationUtils.java#L77) |

`Idle` 从最后一次相关活动计时，`Max` 从开始时间计时；刷新可以更新活动时间，不会无限推迟最大有效期。
访问令牌的 `exp` 又是另一个时间点，访问令牌到期本身不能证明 SSO 会话已注销。

### 注销：先确认操作的范围

| 操作 | 影响范围 | 可核对的测试 |
| --- | --- | --- |
| `clientSession.detachFromUserSession()` | 解除指定客户端的关联，其他客户端可保留 | [testAuthenticatedClientSessions()](../tests/base/src/test/java/org/keycloak/tests/model/UserSessionProviderTest.java#L705) |
| 使用在线刷新令牌注销对应的在线会话 | 测试中原在线令牌无法再刷新，另一个离线令牌仍可刷新 | [onlineOfflineTokenLogout()](../tests/base/src/test/java/org/keycloak/tests/oauth/OfflineTokenSessionManagementTest.java#L150) |
| 管理员调用 [UserResource.logout()](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L833) | 该实现同时遍历该用户的在线和离线会话 | [offlineRefreshAfterLogout()](../tests/base/src/test/java/org/keycloak/tests/oauth/RefreshTokenTest.java#L239) |

所以“注销后离线令牌还能不能用”没有脱离操作范围的统一答案。

## 六、名称里有 Session，但不是新的一类登录会话

| 名称 | 实际含义 |
| --- | --- |
| [CommonClientSessionModel](../server-spi/src/main/java/org/keycloak/sessions/CommonClientSessionModel.java) | 认证子会话与已认证客户端会话的公共接口，抽象协议、回调地址和动作，不是两者之间的第三个阶段 |
| [KeycloakSessionFactory](../server-spi/src/main/java/org/keycloak/models/KeycloakSessionFactory.java)、[KeycloakSessionUtil](../server-spi/src/main/java/org/keycloak/utils/KeycloakSessionUtil.java#L38) | 前者创建工作会话，后者可取出当前线程关联的工作会话 |
| [RealmCacheSession](../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmCacheSession.java)、[UserCacheSession](../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/UserCacheSession.java) | Realm 和用户模型的缓存访问实现，`UserCacheSession` 不等于 `UserSessionModel` |
| [UserSessionRepresentation](../core/src/main/java/org/keycloak/representations/idm/UserSessionRepresentation.java)、[SessionRepresentation](../core/src/main/java/org/keycloak/representations/account/SessionRepresentation.java) | 管理 API、账户 API 展示会话的传输对象 |
| [AUTH_SESSION_ID](../services/src/main/java/org/keycloak/services/managers/AuthenticationSessionManager.java#L98) 与 `tab_id` | 前者帮助找根认证会话，后者用于区分认证子会话 |
| [KEYCLOAK_IDENTITY 与 KEYCLOAK_SESSION](../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L940) | 前者承载编码后的身份令牌，后者保存会话 ID 的摘要，用于 OIDC 登录状态检查等用途，均不是 Java `KeycloakSession` |
| OIDC [sid](../core/src/main/java/org/keycloak/representations/IDToken.java#L59) 与 [session_state](../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L262) | 分别是令牌声明和授权响应中的会话相关字段，不是两条新会话，也不同于客户端请求的 `state` |
| [SAML SessionIndex](../services/src/main/java/org/keycloak/protocol/saml/SamlSessionUtils.java#L42)、[SamlSession](../adapters/saml/core/src/main/java/org/keycloak/adapters/saml/SamlSession.java) | 前者用于关联服务端用户与客户端会话，后者是应用侧 SAML 适配器的对象 |
| [brokerSessionId](../server-spi/src/main/java/org/keycloak/models/UserSessionModel.java#L48) | 用户通过外部身份提供商登录时用于关联上游会话的标识，不等于本地用户会话 ID |

## 七、用三个测试确认自己读对了

1. [AuthenticationSessionProviderTest.testLoginSessionsCRUD()](../tests/base/src/test/java/org/keycloak/tests/model/AuthenticationSessionProviderTest.java#L73)：观察四次独立事务如何凭根 ID 和 `tabId` 创建、找回、更新并移除同一份认证进度。
2. [SSOTest.loginSuccess()](../tests/base/src/test/java/org/keycloak/tests/forms/SSOTest.java#L101)：第二次登录复用用户会话，删除会话后再次登录才得到新 ID。
3. [UserSessionProviderTest.testTransientUserSession()](../tests/base/src/test/java/org/keycloak/tests/model/UserSessionProviderTest.java#L483)：临时会话在当前事务可以查到，进入下一事务后查不到。

测试运行及断点设置见 [10｜用测试复盘](10-tests.md)。
