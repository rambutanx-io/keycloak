# 01｜自定义用户 ID 生成策略

[二次开发目录](README.md) · [账号管理](../business-domains/03-user-management.md) · [用户联邦](../15-user-federation.md) · [员工开户流程](../application-flows/80-managed-onboarding.md)

**当前本地 JPA 存储允许创建时指定用户 ID，但没有独立的用户 ID 生成器 SPI 或管理台算法开关。**
如果只是希望订单、财务和 HR 系统识别同一名员工，优先保留内部 UUID，另行发布受控的企业标识。
只有业务明确要求改变 `USER_ENTITY.ID` 时，才需要考虑指定 ID 的创建路径或改造默认生成逻辑。
本文基于 `f6404f22b0` 的业务源码，以下 SPI 为设计提案，未修改服务器实现。

## 1. 先分清三种标识

假设员工 Alice 在 HR 系统已有编号 `1892345678901234567`，现需接入订单系统 `orders-web`。

| 标识 | 示例 | 谁负责 | 用在哪里 |
| --- | --- | --- | --- |
| 本地用户主键 `USER_ENTITY.ID` | `550e8400-e29b-41d4-a716-446655440000` | Keycloak 本地存储 | 按 ID 查用户、关联凭据和角色、管理已有用户 |
| OIDC `sub` | 默认可与用户 ID 相同，也可能是成对主体标识 | 身份发行者和协议 Mapper | 客户端以经过验证的 `(iss, sub)` 识别登录主体 |
| 企业 `uid` | `1892345678901234567` | 企业身份主数据系统 | 在获准的业务系统间关联员工档案 |

[TokenManager.AccessTokenResponseBuilder.generateIDToken() 中的初始赋值](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L1449)使用 `user.getId()`，但 [AbstractPairwiseSubMapper](../../services/src/main/java/org/keycloak/protocol/oidc/mappers/AbstractPairwiseSubMapper.java#L104) 可以改写最终主体。
同一用户在不同客户端看到的 `sub` 不一定相同，不能假定它总能直接用作 Admin REST 的用户路径参数。
参见 [OIDC Core §5.7](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.5.7) 和 [§8](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.8)。

| 实际需求 | 优先方案 | 是否需要改核心源码 |
| --- | --- | --- |
| 让内部 API 收到统一员工编号 | [A：用户属性与协议 Mapper](#business-id) | 否 |
| 一次性迁移老系统，保留已有本地 ID | [B：受控导入](#explicit-id) | 否 |
| 只让 HR 开户渠道使用自定义主键 | [C：可信服务端扩展调用指定 ID 的模型接口](#explicit-id) | 否，但需要维护扩展 |
| 用户一直存放在外部身份库 | [User Storage SPI 与 StorageId](#constraints) | 通常不需要，按存储实现决定 |
| 自助注册、管理开户、首次代理登录等本地新账号统一使用新算法 | [D：新增专用生成 SPI](#generator-spi) | 本提案需要改造本地创建路径 |

## 2. 源码追踪：谁生成了 ID

```mermaid
flowchart TD
    A[管理控制台或创建用户 API] --> P[UserProfile.create]
    B[自助注册] --> P
    P --> S[按用户名调用 addUser]
    C[首次代理登录创建普通用户] --> S
    S --> U[UserStorageManager]
    U -->|外部提供商接受注册| E[按提供商规则创建]
    U -->|没有提供商接管| J[JpaUserProvider 两参数重载]
    J --> R[KeycloakModelUtils.generateId]
    R --> F[JpaUserProvider 五参数重载]
    M[导入或受控的指定 ID 创建] --> F
    F -->|ID 为空引用| G[生成 UUID v4]
    F -->|ID 非空引用| I[使用传入值]
    G --> T[(USER_ENTITY)]
    I --> T
```

### 2.1 普通创建不会把请求中的顶层 `id` 传给 JPA

1. `POST /admin/realms/{realm}/users` 进入 [UsersResource.createUser()](../../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L143)，检查权限后用 `rep.getRawAttributes()` 创建并校验 User Profile。
2. [AbstractUserRepresentation.getRawAttributes()](../../core/src/main/java/org/keycloak/representations/idm/AbstractUserRepresentation.java#L114) 合并用户属性、用户名、邮箱和姓名，不把顶层 `id` 当作主键参数。
3. 管理开户和[自助注册](../../services/src/main/java/org/keycloak/authentication/forms/RegistrationUserCreation.java#L155)都可以进入默认的 [DeclarativeUserProfileProvider.createUserFactory()](../../services/src/main/java/org/keycloak/userprofile/DeclarativeUserProfileProvider.java#L163)，最终调用 `session.users().addUser(realm, userName)`。
4. 启用用户缓存时，[UserCacheSession.addUser()](../../model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/UserCacheSession.java#L1073) 负责委托与失效处理，不负责生成 ID。
5. [UserStorageManager.addUser()](../../model/storage-private/src/main/java/org/keycloak/storage/UserStorageManager.java#L524) 尝试启用的 `UserRegistrationProvider`，没有提供商接管时才回到本地存储，服务账号前缀另有直接走本地的分支。

所以，普通创建请求即使带有 `"id": "1892345678901234567"`，也不能要求默认实现用它作为新用户主键。
调用方应以成功响应的 `Location` 和按返回 ID 回读的结果为准，而不是沿用提交的数据。

### 2.2 本地存储有两个生成点

[JpaUserProvider.addUser(realm, username)](../../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProvider.java#L160) 在调用五参数重载前就生成了 ID。
[五参数重载](../../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProvider.java#L123) 只有在 `id == null` 时才补生成，随后执行 `entity.setId(id)` 和 `em.persist(entity)`。
两处都使用 [KeycloakModelUtils.generateId()](../../server-spi-private/src/main/java/org/keycloak/models/utils/KeycloakModelUtils.java#L137)，底层是 `UUID.randomUUID().toString()`，即标准文本格式的随机 UUID v4。

**只改五参数方法中的空值分支，普通注册仍然会得到原来的 UUID。**
另外，[部分导入](../../services/src/main/java/org/keycloak/partialimport/UsersPartialImport.java#L112)在缺少 ID 时也会提前生成，属于单独的调用方。
不要直接改全局 `generateId()`，同一个工具方法还用于[用户同意记录等其他实体](../../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProvider.java#L238)。

<a id="business-id"></a>

## 3. 方案 A：保留 UUID，向指定应用提供企业 `uid`（优先）

适用于已有企业用户中心、需要跨应用对账，但没有数据库主键格式要求的场景。
先保证编号不会被重新分配给别人；可重复使用的员工工号可以作为业务字段，但不宜用作永久身份关联键。

1. 在 `Realm settings → User profile` 中[创建受管属性](../../docs/guides/server-admin/partials/managing-users/user-profile.adoc#L146) `uid`，设为单值字符串并按企业规则校验格式。
2. 在[属性权限](../../docs/guides/server-admin/partials/managing-users/user-profile.adoc#L188)中禁止普通用户编辑，由受信的开户服务或目录映射维护；不要从自助注册表单或用户可改的上游资料直接取值。
3. 由权威身份库或有唯一约束的映射表保证编号在约定范围内唯一，普通 User Profile 属性不会自动获得跨用户唯一约束。
4. 在 `Clients → orders-web → Client scopes` 打开该客户端的专用作用域，添加 `User Attribute` Mapper，`User Attribute` 和 `Token Claim Name` 均填 `uid`，`Claim JSON Type` 选 `String`，关闭多值和分组属性聚合。
5. 按最小披露原则选择输出到 Access Token、ID Token 或 UserInfo，重新签发后核对实际声明；映射代码见 [UserAttributeMapper.setClaim()](../../services/src/main/java/org/keycloak/protocol/oidc/mappers/UserAttributeMapper.java#L96)。

以下是一个已获准接收 `uid` 的客户端所见的 ID Token 声明节选，不是完整令牌。

```json
{
  "iss": "https://auth.example.com/realms/acme",
  "sub": "550e8400-e29b-41d4-a716-446655440000",
  "uid": "1892345678901234567"
}
```

客户应用仍先按 [OIDC 登录流程](../application-flows/03-web-code.md)验证身份，再用获准的 `uid` 关联企业记录；不要把编号本身当作权限证明。
19 位数字按字符串传递，避免 JavaScript `Number` 丢失精度。
如果客户端使用 Pairwise Subject 防止跨服务关联，就不应再无差别向它们发放同一个全局 `uid`。

<a id="explicit-id"></a>

## 4. 方案 B 与 C：仅在特定渠道指定本地主键

### B. 迁移时保留原 ID

[DefaultExportImportManager.createUser()](../../model/storage-private/src/main/java/org/keycloak/storage/datastore/DefaultExportImportManager.java#L1044) 把 `userRep.getId()` 传给本地存储，明确不走联邦注册。
[UsersPartialImport.create()](../../services/src/main/java/org/keycloak/partialimport/UsersPartialImport.java#L112) 也会保留调用方提供的非空 ID。
迁移前应按整个目标用户表预检重复 ID、Realm 归属和编号格式，再分别检查导入结果、管理事件和用户回读。
不要为了解决冲突直接使用覆盖策略，[部分导入的删除逻辑](../../services/src/main/java/org/keycloak/partialimport/UsersPartialImport.java#L100)会按用户名或邮箱查找已有用户并可能删除该用户。

### C. HR 代建账号时由服务端分配 ID

可通过 [Realm Resource SPI](../../docs/guides/extensions/realm-resource-spi.adoc) 开发受控开户入口，在经过权限检查、资料校验和重复请求处理之后调用已有的 [UserProvider.addUser()](../../server-spi/src/main/java/org/keycloak/models/UserProvider.java#L85)。
下面只是创建步骤，`idService` 是企业自己的编号服务，不是 Keycloak 内置 API。

```java
String id = idService.allocateLocalUserId(realm.getId(), employeeKey);
// 示例约定：只允许 1 到 36 位 ASCII 字母、数字、下划线和连字符。
if (id == null || !id.matches("[A-Za-z0-9_-]{1,36}")) {
    throw new IllegalStateException("Invalid local user ID");
}
UserModel user = session.users().addUser(realm, id, username, true, true);
```

最后两个布尔值分别要求应用默认角色及默认组、添加默认必需动作，不能把导入路径的 `false, false` 直接照搬到业务开户。
[UserStorageManager 的五参数重载](../../model/storage-private/src/main/java/org/keycloak/storage/UserStorageManager.java#L833) 直接委托本地存储，不会替调用方在 LDAP 创建员工。
这个入口也不会自动获得 [UsersResource 的完整校验、凭据管理和审计](../../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L160)，扩展需要明确落实这些职责。
编号为空、非法或来源不可验证时要拒绝开户，不允许浏览器自行选择主键，也不要把分配失败的 `null` 传给 JPA 触发静默回退。
对同一员工重复开户要核实已有映射及身份归属，不能依靠同名、同邮箱或一次主键冲突接管账号。

<a id="generator-spi"></a>

## 5. 方案 D：为所有新建本地用户引入生成器 SPI（提案）

**以下接口、策略名称和配置均为二次开发设计，不是当前发行版可用的参数。**
当产品必须统一管理本地主键时，建议将生成动作集中在本地持久化前，并保留 UUID v4 作为默认策略。

```java
public interface UserIdGeneratorProvider extends Provider {
    String generateId(RealmModel realm);
}
```

```mermaid
flowchart TD
    U[普通本地开户] --> N[两参数重载传 null]
    I[受控导入或明确指定 ID 的开户] --> V{有受信显式 ID 吗}
    V -->|有| P[保留原值]
    V -->|导入未指定且允许生成| G[五参数重载请求 UserIdGeneratorProvider]
    V -->|指定渠道发号失败| X[拒绝创建]
    N --> G
    G --> A[默认 UUID v4 或配置的生成策略]
    P --> C[检查格式、保留前缀和长度]
    A --> C
    C --> J[设置 UserEntity.id 后持久化]
    J --> D[(由主键约束兜底检查唯一性)]
```

以 `JpaUserProvider` 为例，普通开户在两参数重载中调用 `addUser(realm, null, username, true, true)`，导入仍保留自己的角色与必需动作参数。
在五参数重载的 `entity.setId(...)` 之前统一处理以下分支，`validateLocalUserId` 表示待实现的产品校验规则。

```java
String resolvedId = id;
if (resolvedId == null) {
    resolvedId = session.getProvider(UserIdGeneratorProvider.class).generateId(realm);
}
validateLocalUserId(resolvedId);
entity.setId(resolvedId);
```

### 需要改造的位置

| 改造点 | 建议实现 | 要防止的遗漏 |
| --- | --- | --- |
| SPI 装配 | 定义 `UserIdGeneratorSpi`、Provider 和 Factory，按[现有 Provider 装配流程](../business-domains/24-provider-spi.md)注册默认和可选实现 | 所有节点都要包含同一组实现，显式指定但找不到的策略应在启动时失败 |
| `JpaUserProvider` | 两参数重载改为传 `null`，五参数重载仅在未提供 ID 时调用生成器 | 空字符串不是 `null`，非法或空的生成结果直接失败 |
| 导入 | 保留已有显式 ID，调整缺少 ID 时的预生成逻辑，确认导入结果按真实 ID 回填 | 特别检查 `UsersPartialImport` 以及依赖 ID 的导入关联和管理事件 |
| 特殊开户入口 | 检查[首次代理登录](../../services/src/main/java/org/keycloak/authentication/authenticators/broker/IdpCreateUserIfUniqueAuthenticator.java#L111)、[LDAP 导入](../../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java#L748)、[服务账号](../../services/src/main/java/org/keycloak/services/managers/ClientManager.java#L166)和[初始管理员](../../services/src/main/java/org/keycloak/services/managers/ApplianceBootstrap.java#L152) | 只覆盖最终写入本地 JPA 的用户，非导入外部用户及临时身份不在此范围 |
| 分布式部署 | 为编号服务定义超时、冲突和故障处理方式，明确多站点节点编号分配与恢复规则 | 不把 JGroups 节点名直接当作全局唯一发号器编号，不在故障时悄悄切换算法 |

拟议的默认选择配置示意如下，具体参数需在实现 SPI 后通过构建和启动测试确认。

```properties
# 提案示例，原版 Keycloak 不识别这个生成器 SPI
spi-user-id-generator--provider=uuid-v7
```

也可以研究替换 [JpaUserProviderFactory](../../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProviderFactory.java#L53)，但 [UserSpi.isInternal()](../../server-spi-private/src/main/java/org/keycloak/models/UserSpi.java#L30) 返回 `true`，替换整个本地存储实现的升级责任远大于一个专用生成器。
[UserRegistrationProvider](../../server-spi/src/main/java/org/keycloak/storage/user/UserRegistrationProvider.java#L30) 是外部存储的注册能力，不是拦截所有本地开户的生成器钩子。

<a id="constraints"></a>

## 6. 约束与算法选择

[UserEntity.id](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/UserEntity.java#L66) 是 Java 字符串，初始迁移定义为 [VARCHAR(36)](../../model/jpa/src/main/resources/META-INF/jpa-changelog-1.0.0.Final.xml#L294)，[主键只有 ID](../../model/jpa/src/main/resources/META-INF/jpa-changelog-1.0.0.Final.xml#L404)，不含 `REALM_ID`。
[JpaUserProvider.getUserById()](../../model/jpa/src/main/java/org/keycloak/models/jpa/JpaUserProvider.java#L712) 先按主键查找，再校验 Realm，两个 Realm 不能在同一张表里各自创建 `10001`。

| 候选 | 通常的文本长度 | 采用前要确认 |
| --- | ---: | --- |
| UUID v4 | 36 | 当前默认，若没有可测量的问题就保留 |
| UUID v7 | 36 | 希望改善索引写入局部性时先做对照压测，检查依赖 UUID 版本的下游校验器 |
| ULID | 26 | 规范大小写、数据库排序规则和已有只接受 UUID 的客户端 |
| Snowflake | 正的 64 位有符号整数最多 19 | 跨节点和跨站点分配、时钟回拨、重启与编号复用风险，始终按字符串处理 |
| 统一编号服务 | 按合同限制在 36 以内 | 幂等分配、服务不可用时的开户策略、编号是否暴露业务或个人信息 |

**能放进字段不等于所有集成已经兼容。**
建议本地 ID 使用受限的 URL 安全字符集，排除空值、空白和 `f:` 保留前缀。
[StorageId](../../server-spi/src/main/java/org/keycloak/storage/StorageId.java#L35) 会解析 `f:{componentId}:{externalId}`，再由 [UserStorageManager.getUserById()](../../model/storage-private/src/main/java/org/keycloak/storage/UserStorageManager.java#L572) 路由到对应存储。
对于非导入的外部用户，应使用 [StorageId.keycloakId()](../../server-spi/src/main/java/org/keycloak/storage/StorageId.java#L77) 构造标识，不能把裸业务编号伪装成本地 ID。
若使用 WebAuthn，还要检查[完整用户句柄的 64 字节限制](../../docs/guides/extensions/user-storage-spi.adoc#L232)，[登记实现](../../services/src/main/java/org/keycloak/authentication/requiredactions/WebAuthnRegister.java#L158)取的是 ID 的 UTF-8 字节。

## 7. 测试与回退

| 验证场景 | 建议断言 | 现有测试入口 |
| --- | --- | --- |
| 普通创建与指定 ID 导入 | 同一份顶层 `id` 在普通创建和导入中行为不同，分别检查 `Location`、导入结果和回读值 | [UserCreateTest.verifyCreateUser()](../../tests/base/src/test/java/org/keycloak/tests/admin/user/UserCreateTest.java#L71)、[PartialImportUserTest.testAddUsersWithIds()](../../tests/base/src/test/java/org/keycloak/tests/admin/partialimport/PartialImportUserTest.java#L71) |
| 企业 `uid` | 普通用户不能自行改号，只有获准客户端得到字符串声明，缺失或重复编号不能自动关联 | [UserAttributesTest.updateUserWithReadOnlyAttributes()](../../tests/base/src/test/java/org/keycloak/tests/admin/user/UserAttributesTest.java#L221)、[UserModelTest.testSearchByUserAttribute()](../../tests/base/src/test/java/org/keycloak/tests/model/UserModelTest.java#L415) |
| 登录与令牌 | 验证登录、换码、刷新、注销、UserInfo 和 Pairwise 客户端的主体一致性，既有 UUID 仍可用 | [授权码登录](../application-flows/03-web-code.md)、[UserInfo](../application-flows/37-userinfo.md)、[OIDCPairwiseClientRegistrationTest.createPairwiseClient()](../../tests/base/src/test/java/org/keycloak/tests/client/OIDCPairwiseClientRegistrationTest.java#L156) |
| 新增生成器 | 同库多 Realm、并发开户、重复导入、编号冲突、发号超时、节点重启及多站点切换都应有明确结果 | 需要新增专项测试，可沿用 [Multi-Cluster V2 验收拓扑](../clustering/08-verification.md) |

[已有部分导入测试的输入](../../tests/base/src/test/java/org/keycloak/tests/admin/partialimport/AbstractPartialImportTest.java#L125)是随机 UUID，不足以证明 Snowflake 或 ULID 已完整兼容。
上述测试是阅读入口与待验证清单，本次没有实现生成器或运行自定义 ID 的互操作测试。

上线时只让新策略作用于后续新建用户，不对存量 `USER_ENTITY.ID` 执行批量更新，也不重复使用已删除用户的主体标识。
回退时可以恢复新开户的 UUID v4 策略，但旧版服务、客户端及运维工具必须仍然能读取已经创建的其他格式 ID。
如无法保证混合格式兼容，优先采用方案 A，避免把企业编号变更演变成用户、凭据及下游身份关联的迁移。
