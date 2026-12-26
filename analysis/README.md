# Keycloak 源码阅读指南

**第一次读，先打开 [AuthorizationCodeTest.authorizationCodeExchange()](../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L587)。**
这个测试只有十几行，却把一次登录拆成了两个可观察的结果：浏览器先拿到授权码，客户端再用授权码换到访问令牌。
本指南从这两个结果倒推，沿途解释每次请求由谁处理、状态存在哪里、下一步如何接上。

阅读基线：分支 `code-analysis`，提交 `f6404f22b0`，根 [pom.xml](../pom.xml#L28) 版本 `999.0.0-SNAPSHOT`。
下文的路径相对仓库根目录，源码链接指向当前工作树；代码变化后优先按类名和方法名定位。

## 从应用发起的流程与时序图阅读

[应用发起的登录、授权与注册：80 个场景清单与时序图](application-flows/README.md) 先列场景，再按请求方向、用户操作、会话状态和错误分支逐步跟读。
分篇把图中的步骤对应到规范条款、Keycloak 自有接口和源码断点，也可以[按标准反查流程](application-flows/README.md#by-standard)。
首次接入可先看 [Web 授权码登录](application-flows/03-web-code.md)、[直接注册](application-flows/21-register-direct.md)、[用户同意](application-flows/09-consent.md) 和 [单点注销](application-flows/43-rp-logout.md)。

## 按业务领域阅读

如果想先了解 Keycloak 能解决哪些业务问题，从 [业务领域总览与 27 篇分解](business-domains/README.md) 开始。
总览围绕员工入职、应用访问、企业客户接入、离职撤权和后台对账串起各领域，分篇再对应配置、源码和测试。
需要实际接入企业目录时，可直接阅读 [User Federation：从 LDAP / AD 到应用授权](15-user-federation.md)。

## 新建 Realm 后默认有什么

[默认对象与权限专题](realm-defaults/README.md)对比首次启动的 `master` 和空白业务 Realm，分篇列出[用户与服务账号](realm-defaults/01-users.md)、[内置 Client ID](realm-defaults/02-clients.md)、[组和默认组](realm-defaults/03-groups.md)、[角色字典](realm-defaults/04-roles.md)及[权限与接口](realm-defaults/05-permissions.md)。
[本地验证记录](realm-defaults/06-verification.md)包含初始对象快照、用户开户与组继承对照，以及五种身份调用同一组管理接口的实测结果。

[管理域与业务域隔离](realm-defaults/07-realm-isolation.md)用 `master`、`acme` 和 `beta` 三个域对比平台委派、本地管理员和按组限制用户可见性的授权结果。

## 二次开发

[二次开发专题](custom-development/README.md) 从业务需求出发，对比现有配置、服务端扩展和源码改造的适用边界。
首篇[自定义用户 ID 生成策略](custom-development/01-user-id-generation.md)区分本地主键、OIDC `sub` 和企业 `uid`，说明如何保留导入 ID、定制开户入口，以及何时值得新增生成器 SPI。

## 集群、缓存与高可用

[专题总览与 13 篇分解](clustering/README.md) 从跨站点登录和 Realm 更新两个例子，说明 [Stateless](clustering/01-stateless.md)、[Infinispan](clustering/02-infinispan.md) 和 [JGroups](clustering/03-jgroups.md) 分别承担什么工作。
如果目标是简化部署，先看[移除依赖的可行性](clustering/04-removal.md)与 [Multi-Cluster V2 架构](clustering/05-multi-cluster-v2.md)，再按[测试与实验](clustering/08-verification.md)核实边界。

在 Kubernetes 上部署双站点时，可按[官方 Multi-Cluster V2 Operator 蓝图详解](clustering/09-operator-blueprint.md)准备集群与 CR，再读 [Keycloak Operator 工作原理与工作流程](clustering/10-operator-internals.md)，跟踪首次部署、扩容、证书轮换和升级。

从源码理解部署时，先看 [CRD、CR 与 Operator 的完整工作流程](clustering/13-operator-lifecycle.md)，再分别查 [CRD 类型生成与校验](clustering/11-keycloak-crd.md)、[CR 字段与四份 YAML](clustering/12-keycloak-cr.md) 和 [Operator 的协调循环](clustering/10-operator-internals.md#reconcile)。

## 自营 IAM SaaS 的成本与收益

[16｜基于 Keycloak 自营 IAM SaaS](16-iam-saas-economics.md)对比企业订阅、托管和私有化交付，按研发、部署与获客成本测算[盈亏平衡](16-iam-saas-economics.md#break-even)、[三年现金流](16-iam-saas-economics.md#cash-flow)和[回款延迟的影响](16-iam-saas-economics.md#sensitivity)。

## 直接查路径、页面和模型

| 手上的线索 | 查阅入口 |
| --- | --- |
| HTTP 方法或一段 URL | [12｜HTTP 路径与 Java 处理器](12-http-paths.md) |
| 登录模板、账户菜单或管理控制台 URL | [13｜默认页面与前端路由](13-default-pages.md) |
| 模型名称、关联表、会话或授权关系 | [14｜模型关系总图与 11 张领域分图](14-model-relationships.md) |

例如，要找管理端用户详情，先在 13 查 `/:realm/users/:id/:tab`，在 12 查 `GET /admin/realms/{realm}/users/{user-id}`，最后用 14 的组与角色图判断角色来自哪里。

## 按标准查实现

[功能、规范与实现对照](standards/README.md) 按规范单独分篇，每篇都链接到原文、实现方法和验证用例。
第一次读可以从 [OAuth 2.0](standards/rfc-6749.md)、[OIDC Core](standards/oidc-core.md) 和 [PKCE](standards/rfc-7636.md) 开始，对照下面的登录流程区分授权、身份和请求关联。
企业集成则可以从 [SAML](standards/saml-2.md)、[LDAP](standards/rfc-4511.md) 或 [SCIM](standards/rfc-7644.md) 开始。

## 总览：先看清三次交接

以 OpenID Connect（OIDC）授权码模式为例，假设用户没有可复用的单点登录会话，使用用户名密码表单，无额外验证、必需操作或授权确认。
图中省略资源加载和中间跳转，箭头表示 HTTP 交互，不是同一条 Java 调用栈。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant K as Keycloak
    participant C as 客户端应用
    B->>K: ① GET /realms/{realm}/protocol/openid-connect/auth
    K-->>B: 登录表单（含本次提交地址）
    B->>K: ② POST /realms/{realm}/login-actions/authenticate
    K-->>B: 重定向到应用回调，携带 code 和请求中的 state
    B->>C: 访问回调地址
    C->>K: ③ POST /realms/{realm}/protocol/openid-connect/token
    K-->>C: JSON 响应，包含 access_token
```

| 交接 | 上一步留下什么 | 下一步从哪里接手 |
| --- | --- | --- |
| 授权请求 → 提交表单 | 认证会话、当前执行项、表单的 `action` | `LoginActionsService` 恢复这次认证 |
| 登录完成 → 应用回调 | 用户会话、客户端会话、一次性授权码 | `OIDCLoginProtocol.authenticated()` 构造回调 |
| 应用回调 → 令牌响应 | 应用提交 `code`，服务端取回关联数据 | `AuthorizationCodeGrantType.process()` 组织换码 |

**在这条 HTTP 链路中，每次请求都有自己的 `KeycloakSession`，跨请求的登录进度和登录结果由其他模型保存。**
因此，看到第一个请求的 `session.close()`，不表示用户退出了登录。
如果你想先弄清 `QuarkusKeycloakSession`、`HttpSession` 和 SSO 会话的区别，可以直接读 [11｜Keycloak 的 Session](11-session-models.md)。

## 分篇：按问题顺序读

| 阶段 | 章节 | 读完能回答的问题 |
| --- | --- | --- |
| 定位 | [01 仓库地图与阅读方法](01-repository-map.md) | 遇到 URL、接口、JSON 字段，分别从哪里开始找？ |
| 启动 | [02 从 start-dev 到服务就绪](02-bootstrap.md) | 谁发现扩展、创建工厂、初始化 Realm？ |
| 基础 | [03 请求、事务与 SPI](03-session-spi.md) | `session.getProvider()` 如何找到实现，谁负责关闭它？ |
| 热身 | [04 跟读一个只读请求](04-discovery-and-realm.md) | 一个 Realm 名称如何变成模型，再变成两个端点地址？ |
| 登录 ① | [05 授权请求与认证会话](05-authorization.md) | `/auth` 怎么选择客户端、保存参数和选定登录流程？ |
| 登录 ② | [06 登录表单与认证流程](06-browser-flow.md) | 谁渲染表单，下一次 POST 为什么能接着执行？ |
| 登录 ② | [07 从认证成功到授权码](07-sessions-and-code.md) | 哪个步骤创建用户会话，谁负责返回 `code`？ |
| 登录 ③ | [08 从授权码到令牌响应](08-token.md) | 谁选择授权类型，谁填充声明、签名并返回 JSON？ |
| 横向对照 | [09 管理端：追踪 displayName](09-admin-realm.md) | React 表单、管理 REST、缓存与数据库如何连起来？ |
| 验证 | [10 用测试复盘与继续阅读](10-tests.md) | 哪些断言能证明读对了，怎样走通下一条链路？ |
| 专题 | [11 Keycloak 的 Session](11-session-models.md) | 多标签页、多应用、离线访问各用什么会话，状态如何过期和注销？ |

## 按目标选路线

- **只想先跑通逻辑**：读 01、04，再按 05 → 08 走完上图，最后对照 10 的测试断言。
- **准备写服务端扩展**：读 02、03，再比较 04 的 `WellKnownProvider` 和 09 的 `AdminRealmResourceProvider`。
- **关注管理控制台或数据库**：读 01、04、09，再用 10 的 Realm 测试验证读写路径。

无需先编译整个仓库。
每篇都给出可以直接点开的源码入口和自检问题；需要本地运行时，再看 [02 的启动步骤](02-bootstrap.md) 或 [10 的测试步骤](10-tests.md)。
