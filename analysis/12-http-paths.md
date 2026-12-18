# 12｜Keycloak HTTP 路径与处理器索引

[总览](README.md) · [默认页面与前端路由](13-default-pages.md) · [模型关系](14-model-relationships.md) · [协议标准](standards/README.md)

本表按 `f6404f22b0` 的 Keycloak 服务端源码整理，主表包含 **523 个路径模板、753 个 HTTP 方法与路径组合**，另列管理端口、动态入口及共享资源的推导路径。
这是仓库内置实现的静态索引，不是某台运行中的服务器对外开放的接口清单。

## 如何从 URL 找到代码

- 路径相对于 Keycloak 的 HTTP 根路径，例如配置 `--http-relative-path=/auth` 时，表中的 `/realms/demo` 对外通常为 `/auth/realms/demo`。
- `{realm}` 是 Realm 名称；`{path:.*}`、`{any:.*}` 表示可跨多段的尾部匹配；保留源码中的参数名、大小写及兼容路径。
- 每行列出该模板显式声明的方法，右侧链接按方法顺序排列，同一方法的不同处理器用“或”区分，实际选择取决于媒体类型或 Provider。
- 仅显式声明的 `HEAD`、`OPTIONS` 单列，不展开 HTTP 框架自动处理的隐式方法、尾斜杠变体、查询参数或静态文件的每个具体文件名。
- 管理控制台、账户控制台的 React 深链由 HTML 入口兜底，具体路由在 [页面索引](13-default-pages.md) 中逐条列出。

例如 `GET /realms/demo/protocol/openid-connect/userinfo` 可先搜 `/protocol/openid-connect/userinfo`，然后打开处理器列的 `issueUserInfoGet`。
完整分派链是 [RealmsResource.getProtocol](../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L109) → [OIDCLoginProtocolFactory](../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolFactory.java#L718) → [OIDCLoginProtocolService](../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L220) → HTTP 方法。

## 管理监听器与 Quarkus 路径

启用管理端点后默认管理端口为 `9000`，与业务端口及 `/admin` 管理 REST 的概念不同。
具体前缀和监听器分配以 [管理接口配置](../docs/guides/server/management-interface.adoc) 为准，健康检查可以配置到主监听器。
以下按典型 GET 用法列出，不计入 JAX-RS 主表。

| 路径 | 用途与启用条件 | 来源 |
| --- | --- | --- |
| `/` | 已开启管理端点的链接页，设置管理相对路径后从根跳转 | [KeycloakRecorder](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/KeycloakRecorder.java#L139) |
| `/health`、`/health/started`、`/health/live`、`/health/ready` | 汇总、启动、存活、就绪检查，需启用 health | [健康端点](../docs/guides/observability/health.adoc#L21) |
| `/metrics` | 启用指标后抓取监控数据 | [指标配置](../docs/guides/observability/configuration-metrics.adoc#L23) |
| `/openapi`、`/openapi/ui` | 启用实验性 OpenAPI 特性及对应选项后提供文档和 Swagger UI | [OpenApiDistTest](../quarkus/tests/integration/src/test/java/org/keycloak/it/cli/dist/OpenApiDistTest.java#L44) |

## 发现文档：把动态别名还原成具体地址

下表是主表 `.well-known` 模板的内置取值，不能再加到路径总数中。
根路径写法是否可用取决于工厂的 `isAvailableViaServerMetadata()`，见 [ServerMetadataResource](../services/src/main/java/org/keycloak/services/resources/ServerMetadataResource.java#L88)。

| Realm 内 GET | 支持的根路径 GET | 内容 |
| --- | --- | --- |
| `/realms/{realm}/.well-known/openid-configuration` | — | [OIDC](standards/oidc-discovery.md) |
| `/realms/{realm}/.well-known/oauth-authorization-server` | `/.well-known/oauth-authorization-server/realms/{realm}` | [RFC 8414](standards/rfc-8414.md) |
| `/realms/{realm}/.well-known/uma2-configuration` | — | [UMA](standards/uma-federated.md) |
| `/realms/{realm}/.well-known/openid-credential-issuer` | `/.well-known/openid-credential-issuer/realms/{realm}` | [OID4VCI](standards/oid4vci.md) |
| `/realms/{realm}/.well-known/jwt-vc-issuer` | `/.well-known/jwt-vc-issuer/realms/{realm}` | [凭证签发方密钥信息](../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/JWTVCIssuerWellKnownProviderFactory.java) |
| `/realms/{realm}/.well-known/authzen-configuration` | `/.well-known/authzen-configuration/realms/{realm}` | [AuthZEN](standards/authzen.md) |
| `/realms/{realm}/.well-known/ssf-configuration` | `/.well-known/ssf-configuration/realms/{realm}` | [SSF](standards/ssf.md) |
| `/realms/{realm}/.well-known/sse-configuration` | — | [旧版 SSE 兼容开关](../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/metadata/SseTransmitterMetadataWellKnownProviderFactory.java) |

## 统计边界与扩展入口

扫描服务端生产模块中的 JAX-RS 方法，沿 `@Path`、返回类型、继承和注册工厂展开子资源，按路径字面模板汇总，参数名不同的模板保留原名。
例如 `GET` 的 `{policy-id}` 和 `{type}` 可能匹配相同形状的 URL，但代表不同语义；发现端点 GET 与 OPTIONS 的 `{alias}` 和 `{provider}` 也保留各自名称。
没有将测试服务器、Java 管理客户端、Operator 对外部服务发出的请求或 Quarkus 开发工具算入服务器路由。
`AbstractSecuredLocalService.loginRedirect` 未找到内置挂载点，不将抽象类中的声明单独列为可访问路径。

| 扩展模板 | 由谁决定后续路径 |
| --- | --- |
| `/realms/{realm}/protocol/{protocol}` | [LoginProtocolFactory 注册表](../services/src/main/resources/META-INF/services/org.keycloak.protocol.LoginProtocolFactory) |
| `/realms/{realm}/protocol/openid-connect/ext/{extension}` | [OIDCLoginProtocolService.resolveExtension](../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L247) |
| `/realms/{realm}/{extension}` | [RealmResourceProvider](../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L279) |
| `/admin/realms/{realm}/{extension}` | [AdminRealmResourceProvider](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L667) |
| `/realms/{realm}/broker/{provider_alias}/endpoint` | [IdentityBrokerService](../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java) 按上游提供商返回回调对象 |
| `/realms/{realm}/clients-registrations/{provider}` | [ClientRegistrationService](../services/src/main/java/org/keycloak/services/clientregistration/ClientRegistrationService.java) |
| `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/{type}/provider` 或将 `policy` 换为 `permission` | [PolicyTypeService](../services/src/main/java/org/keycloak/authorization/admin/PolicyTypeService.java#L48) 返回策略工厂提供的管理资源 |

自定义 SPI 可以继续增加子路径，当前部署还需结合 [Feature 定义](../common/src/main/java/org/keycloak/common/Profile.java)、Realm 设置、客户端权限及代理规则核对。
不能直接使用本表生成对外开放的代理白名单。

## 分区导航

| 分区 | 路径模板 | 方法与路径组合 |
| --- | ---: | ---: |
| [01 站点入口、Realm、主题和发现](#routes-1) | 12 | 16 |
| [02 OpenID Connect、OAuth 与设备授权](#routes-2) | 22 | 37 |
| [03 登录流程与表单动作](#routes-3) | 10 | 17 |
| [04 身份代理、动态客户端注册与节点管理](#routes-4) | 17 | 27 |
| [05 SAML、Docker Registry 和 OID4VCI](#routes-5) | 9 | 12 |
| [06 账户控制台与默认 Account REST](#routes-6) | 29 | 36 |
| [07 Account REST 显式版本](#routes-7) | 27 | 34 |
| [08 授权服务、UMA 与 AuthZEN](#routes-8) | 11 | 18 |
| [09 SCIM 与共享安全信号](#routes-9) | 9 | 18 |
| [10 管理控制台、服务器信息与域列表](#routes-10) | 14 | 18 |
| [11 Realm 设置、会话、缓存、事件和本地化](#routes-11) | 18 | 25 |
| [12 用户、凭据、用户属性和安全状态](#routes-12) | 43 | 57 |
| [13 Realm 角色与按 ID 查角色](#routes-13) | 13 | 24 |
| [14 用户组与默认组](#routes-14) | 16 | 26 |
| [15 客户端、角色、映射器与作用域评估](#routes-15) | 49 | 70 |
| [16 客户端授权服务管理](#routes-16) | 50 | 69 |
| [17 客户端作用域及兼容路径](#routes-17) | 30 | 52 |
| [18 客户端策略、类型和初始访问令牌](#routes-18) | 8 | 12 |
| [19 认证流程、执行项与必需动作](#routes-19) | 28 | 39 |
| [20 身份提供商、组件、用户存储与 LDAP](#routes-20) | 21 | 31 |
| [21 组织、成员、邀请与组织组](#routes-21) | 31 | 49 |
| [22 工作流](#routes-22) | 6 | 9 |
| [23 管理控制台 UI 扩展](#routes-23) | 31 | 31 |
| [24 共享信号管理](#routes-24) | 16 | 19 |
| [25 管理 API V2](#routes-25) | 3 | 7 |
| [26 附录：共享子资源推导出的路径](#routes-26) | 5 | 9 |

<a id="routes-1"></a>

## 01 · 站点入口、Realm、主题和发现

`/` 返回欢迎页或跳转，`/lb-check` 是业务端口上的负载均衡检查，不等同于管理端口的 `/health/ready`。
`hostname-debug` 依赖调试开关；`{version}` 在静态资源路径中是资源版本，不是 REST API 版本。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET / POST | `/` | [WelcomeResource.getWelcomePage](../services/src/main/java/org/keycloak/services/resources/WelcomeResource.java#L99) · [WelcomeResource.createUser](../services/src/main/java/org/keycloak/services/resources/WelcomeResource.java#L111) |
| GET / OPTIONS | `/.well-known/{provider}/realms/{realm}` | [ServerMetadataResource.getWellKnown](../services/src/main/java/org/keycloak/services/resources/ServerMetadataResource.java#L60) · [ServerMetadataResource.getWellKnownPreflight](../services/src/main/java/org/keycloak/services/resources/ServerMetadataResource.java#L50) |
| GET | `/lb-check` | [LoadBalancerResource.getStatusForLoadBalancer](../services/src/main/java/org/keycloak/services/resources/LoadBalancerResource.java#L66) |
| GET | `/realms/{realmName}/hostname-debug` | [DebugHostnameSettingsResource.debug](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/services/resources/DebugHostnameSettingsResource.java#L85) |
| GET | `/realms/{realmName}/hostname-debug/test` | [DebugHostnameSettingsResource.test](../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/services/resources/DebugHostnameSettingsResource.java#L134) |
| GET / OPTIONS | `/realms/{realm}` | [PublicRealmResource.getRealm](../services/src/main/java/org/keycloak/services/resources/PublicRealmResource.java#L83) · [PublicRealmResource.accountPreflight](../services/src/main/java/org/keycloak/services/resources/PublicRealmResource.java#L71) |
| GET | `/realms/{realm}/.well-known/{alias}` | [RealmsResource.getWellKnown](../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L231) |
| OPTIONS | `/realms/{realm}/.well-known/{provider}` | [RealmsResource.getVersionPreflight](../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L224) |
| GET | `/realms/{realm}/clients/{client_id}/redirect` | [RealmsResource.getRedirect](../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L138) |
| GET / OPTIONS | `/resources/{realm}/{themeType}/{locale}` | [ThemeResource.getLocalizationTexts](../services/src/main/java/org/keycloak/services/resources/ThemeResource.java#L204) · [ThemeResource.localizationTextPreflight](../services/src/main/java/org/keycloak/services/resources/ThemeResource.java#L197) |
| GET | `/resources/{version}/{themeType}/{themeName}/{path:.*}` | [ThemeResource.getResource](../services/src/main/java/org/keycloak/services/resources/ThemeResource.java#L91) |
| GET | `/welcome-content/{path}` | [WelcomeResource.getResource](../services/src/main/java/org/keycloak/services/resources/WelcomeResource.java#L186) |

<a id="routes-2"></a>

## 02 · OpenID Connect、OAuth 与设备授权

[协议资源](../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java) 按子路径分派，`/token` 上的 `grant_type` 和 `/auth` 上的 `response_type` 不是额外路径。
按 [DeviceGrantType 的 URL 构造](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/DeviceGrantType.java#L85)，设备申请用 `POST /realms/{realm}/protocol/openid-connect/auth/device`，用户确认用 `/realms/{realm}/device`，结果页为 `/realms/{realm}/device/status`。
同一 `DeviceEndpoint` 同时挂在两个入口，表中保留类上声明的方法，接入时以这些规范用途为准。
设备、PAR、CIBA 分别受 `DEVICE_FLOW`、`PAR`、`CIBA` 和客户端配置约束。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET / POST / OPTIONS | `/realms/{realm}/device` | [DeviceEndpoint.verifyUserCode](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L237) · [DeviceEndpoint.handleDeviceRequest](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L123) 或 [DeviceEndpoint.verifyUserCode](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L285) · [DeviceEndpoint.preflight](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L223) |
| GET | `/realms/{realm}/device/status` | [DeviceEndpoint.status](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L299) |
| GET | `/realms/{realm}/protocol/openid-connect/3p-cookies/step1.html` | [ThirdPartyCookiesIframeEndpoint.step1](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/ThirdPartyCookiesIframeEndpoint.java#L45) |
| GET | `/realms/{realm}/protocol/openid-connect/3p-cookies/step2.html` | [ThirdPartyCookiesIframeEndpoint.step2](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/ThirdPartyCookiesIframeEndpoint.java#L52) |
| GET / POST | `/realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) · [AuthorizationEndpoint.buildPost](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L116) |
| GET / POST / OPTIONS | `/realms/{realm}/protocol/openid-connect/auth/device` | [DeviceEndpoint.verifyUserCode](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L237) · [DeviceEndpoint.handleDeviceRequest](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L123) 或 [DeviceEndpoint.verifyUserCode](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L285) · [DeviceEndpoint.preflight](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L223) |
| GET / OPTIONS | `/realms/{realm}/protocol/openid-connect/certs` | [OIDCLoginProtocolService.certs](../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L203) · [OIDCLoginProtocolService.getVersionPreflight](../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L195) |
| POST | `/realms/{realm}/protocol/openid-connect/ext/ciba/auth` | [BackchannelAuthenticationEndpoint.processGrantRequest](../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationEndpoint.java#L88) |
| POST | `/realms/{realm}/protocol/openid-connect/ext/ciba/auth/callback` | [BackchannelAuthenticationCallbackEndpoint.processAuthenticationChannelResult](../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationCallbackEndpoint.java#L74) |
| POST | `/realms/{realm}/protocol/openid-connect/ext/par/request` | [ParEndpoint.request](../services/src/main/java/org/keycloak/protocol/oidc/par/endpoints/ParEndpoint.java#L91) |
| GET / POST | `/realms/{realm}/protocol/openid-connect/forgot-credentials` | [AuthorizationEndpoint.buildGet](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) · [AuthorizationEndpoint.buildPost](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L116) |
| GET | `/realms/{realm}/protocol/openid-connect/login-status-iframe.html` | [LoginStatusIframeEndpoint.getLoginStatusIframe](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LoginStatusIframeEndpoint.java#L58) |
| GET | `/realms/{realm}/protocol/openid-connect/login-status-iframe.html/init` | [LoginStatusIframeEndpoint.preCheck](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LoginStatusIframeEndpoint.java#L77) |
| GET / POST / OPTIONS | `/realms/{realm}/protocol/openid-connect/logout` | [LogoutEndpoint.logout](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L160) · [LogoutEndpoint.logout](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L357) · [LogoutEndpoint.issueUserInfoPreflight](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L135) |
| POST | `/realms/{realm}/protocol/openid-connect/logout/backchannel-logout` | [LogoutEndpoint.backchannelLogout](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L608) |
| GET / POST | `/realms/{realm}/protocol/openid-connect/logout/logout-confirm` | [LogoutEndpoint.logoutConfirmGet](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L414) · [LogoutEndpoint.logoutConfirmAction](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L378) |
| GET | `/realms/{realm}/protocol/openid-connect/oauth/oob` | [OIDCLoginProtocolService.installedAppUrnCallback](../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L237) |
| GET / POST | `/realms/{realm}/protocol/openid-connect/registrations` | [AuthorizationEndpoint.buildGet](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) · [AuthorizationEndpoint.buildPost](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L116) |
| POST / OPTIONS | `/realms/{realm}/protocol/openid-connect/revoke` | [TokenRevocationEndpoint.revoke](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenRevocationEndpoint.java#L90) · [TokenRevocationEndpoint.preflight](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenRevocationEndpoint.java#L168) |
| POST / OPTIONS | `/realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) · [TokenEndpoint.preflight](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L196) |
| POST | `/realms/{realm}/protocol/openid-connect/token/introspect` | [TokenIntrospectionEndpoint.introspect](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenIntrospectionEndpoint.java#L85) |
| GET / POST / OPTIONS | `/realms/{realm}/protocol/openid-connect/userinfo` | [UserInfoEndpoint.issueUserInfoGet](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/UserInfoEndpoint.java#L133) · [UserInfoEndpoint.issueUserInfoPost](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/UserInfoEndpoint.java#L146) · [UserInfoEndpoint.issueUserInfoPreflight](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/UserInfoEndpoint.java#L125) |

<a id="routes-3"></a>

## 03 · 登录流程与表单动作

这些地址由进行中的登录流程生成，可能需要 `session_code`、`execution`、`tab_id` 等上下文。
用户应从应用的授权请求开始，不能把模板文件名拼成登录 URL，参见 [默认页面](13-default-pages.md)。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET / HEAD | `/realms/{realm}/login-actions/action-token` | [LoginActionsService.executeActionToken](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L549) · [LoginActionsService.executeActionTokenHead](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L567) |
| GET / POST | `/realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticate](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L328) · [LoginActionsService.authenticateForm](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) |
| POST | `/realms/{realm}/login-actions/consent` | [LoginActionsService.processConsent](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1070) |
| GET | `/realms/{realm}/login-actions/detached-info` | [LoginActionsService.detachedInfo](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L283) |
| GET / POST | `/realms/{realm}/login-actions/first-broker-login` | [LoginActionsService.firstBrokerLoginGet](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L855) · [LoginActionsService.firstBrokerLoginPost](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L866) |
| GET / POST | `/realms/{realm}/login-actions/post-broker-login` | [LoginActionsService.postBrokerLoginGet](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L877) · [LoginActionsService.postBrokerLoginPost](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L888) |
| GET / POST | `/realms/{realm}/login-actions/registration` | [LoginActionsService.registerPage](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L787) · [LoginActionsService.processRegister](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L806) |
| GET / POST | `/realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) · [LoginActionsService.requiredActionPOST](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) |
| GET / POST | `/realms/{realm}/login-actions/reset-credentials` | [LoginActionsService.resetCredentialsGET](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L444) · [LoginActionsService.resetCredentialsPOST](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L418) |
| GET | `/realms/{realm}/login-actions/restart` | [LoginActionsService.restartSession](../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L234) |

<a id="routes-4"></a>

## 04 · 身份代理、动态客户端注册与节点管理

`{provider_alias}` 由具体 Realm 的身份提供商配置决定，`endpoint` 下是 OAuth、OIDC、Keycloak OIDC、SAML、OID4VP 回调的并集，不是每个别名都支持每个方法。
`clients-registrations` 在此版本的内置注册文件中只有 [openid-connect](../services/src/main/resources/META-INF/services/org.keycloak.services.clientregistration.ClientRegistrationProviderFactory)；`clients-managements` 为源码原拼写。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET | `/realms/{realm}/broker/after-first-broker-login` | [IdentityBrokerService.afterFirstBrokerLogin](../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L886) |
| GET | `/realms/{realm}/broker/after-post-broker-login` | [IdentityBrokerService.afterPostBrokerLoginFlow](../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L1043) |
| GET / POST | `/realms/{realm}/broker/{provider_alias}/endpoint` | [SAMLEndpoint.redirectBinding](../services/src/main/java/org/keycloak/broker/saml/SAMLEndpoint.java#L189) 或 [Endpoint.authResponse](../services/src/main/java/org/keycloak/broker/oidc/AbstractOAuth2IdentityProvider.java#L1010) · [OID4VPIdentityProviderEndpoint.directPost](../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L161) 或 [SAMLEndpoint.postBinding](../services/src/main/java/org/keycloak/broker/saml/SAMLEndpoint.java#L204) |
| GET / POST | `/realms/{realm}/broker/{provider_alias}/endpoint/clients/{client_id}` | [SAMLEndpoint.redirectBindingIdpInitiated](../services/src/main/java/org/keycloak/broker/saml/SAMLEndpoint.java#L216) · [SAMLEndpoint.postBindingIdpInitiated](../services/src/main/java/org/keycloak/broker/saml/SAMLEndpoint.java#L229) |
| GET | `/realms/{realm}/broker/{provider_alias}/endpoint/complete-auth` | [OID4VPIdentityProviderEndpoint.completeAuth](../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L288) |
| GET | `/realms/{realm}/broker/{provider_alias}/endpoint/descriptor` | [SAMLEndpoint.getSPDescriptor](../services/src/main/java/org/keycloak/broker/saml/SAMLEndpoint.java#L184) |
| POST | `/realms/{realm}/broker/{provider_alias}/endpoint/k_logout` | [KeycloakEndpoint.backchannelLogout](../services/src/main/java/org/keycloak/broker/oidc/KeycloakOIDCIdentityProvider.java#L75) |
| GET | `/realms/{realm}/broker/{provider_alias}/endpoint/logout_response` | [OIDCEndpoint.logoutResponse](../services/src/main/java/org/keycloak/broker/oidc/OIDCIdentityProvider.java#L306) |
| GET | `/realms/{realm}/broker/{provider_alias}/endpoint/request-object/{state}` | [OID4VPIdentityProviderEndpoint.requestObject](../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L139) |
| GET | `/realms/{realm}/broker/{provider_alias}/endpoint/status` | [OID4VPIdentityProviderEndpoint.status](../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L254) |
| GET / OPTIONS | `/realms/{realm}/broker/{provider_alias}/link` | [IdentityBrokerService.clientInitiatedAccountLinking](../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L228) · [IdentityBrokerService.clientIntiatedAccountLinkingPreflight](../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L219) |
| GET / POST | `/realms/{realm}/broker/{provider_alias}/login` | [IdentityBrokerService.performLogin](../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L409) · [IdentityBrokerService.performPostLogin](../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L397) |
| GET / POST / OPTIONS | `/realms/{realm}/broker/{provider_alias}/token` | [IdentityBrokerService.retrieveTokenV1](../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L498) · [IdentityBrokerService.retrieveTokenV2](../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L505) · [IdentityBrokerService.retrieveTokenPreflight](../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L491) |
| POST | `/realms/{realm}/clients-managements/register-node` | [ClientsManagementService.registerNode](../services/src/main/java/org/keycloak/services/resources/ClientsManagementService.java#L103) |
| POST | `/realms/{realm}/clients-managements/unregister-node` | [ClientsManagementService.unregisterNode](../services/src/main/java/org/keycloak/services/resources/ClientsManagementService.java#L165) |
| POST / OPTIONS | `/realms/{realm}/clients-registrations/openid-connect` | [OIDCClientRegistrationProvider.createOIDC](../services/src/main/java/org/keycloak/services/clientregistration/oidc/OIDCClientRegistrationProvider.java#L88) · [OIDCClientRegistrationProvider.preflight](../services/src/main/java/org/keycloak/services/clientregistration/oidc/OIDCClientRegistrationProvider.java#L75) |
| GET / PUT / DELETE / OPTIONS | `/realms/{realm}/clients-registrations/openid-connect/{clientId}` | [OIDCClientRegistrationProvider.getOIDC](../services/src/main/java/org/keycloak/services/clientregistration/oidc/OIDCClientRegistrationProvider.java#L120) · [OIDCClientRegistrationProvider.updateOIDC](../services/src/main/java/org/keycloak/services/clientregistration/oidc/OIDCClientRegistrationProvider.java#L135) · [OIDCClientRegistrationProvider.deleteOIDC](../services/src/main/java/org/keycloak/services/clientregistration/oidc/OIDCClientRegistrationProvider.java#L184) · [OIDCClientRegistrationProvider.preflightClient](../services/src/main/java/org/keycloak/services/clientregistration/oidc/OIDCClientRegistrationProvider.java#L81) |

<a id="routes-5"></a>

## 05 · SAML、Docker Registry 和 OID4VCI

SAML 同一 POST 路径可按媒体类型区分表单与 SOAP；`DOCKER` 默认关闭，`OID4VC_VCI` 为预览，REST 创建凭证邀约另有实验开关。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET | `/realms/{realm}/protocol/docker-v2/auth` | [DockerEndpoint.build](../services/src/main/java/org/keycloak/protocol/docker/DockerEndpoint.java#L53) |
| GET / OPTIONS | `/realms/{realm}/protocol/oid4vc/create-credential-offer` | [OID4VCIssuerEndpoint.createCredentialOffer](../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L466) · [OID4VCIssuerEndpoint.createCredentialOfferPreflight](../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L384) |
| POST | `/realms/{realm}/protocol/oid4vc/credential` | [OID4VCIssuerEndpoint.requestCredential](../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L785) |
| GET / OPTIONS | `/realms/{realm}/protocol/oid4vc/credential-offer/{nonce}` | [OID4VCIssuerEndpoint.getCredentialOffer](../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L668) · [OID4VCIssuerEndpoint.getCredentialOfferPreflight](../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L656) |
| POST | `/realms/{realm}/protocol/oid4vc/nonce` | [OID4VCIssuerEndpoint.getCNonce](../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L342) |
| GET / POST | `/realms/{realm}/protocol/saml` | [SamlService.redirectBinding](../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1023) · [SamlService.postBinding](../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1038) 或 [SamlService.soapBinding](../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1268) |
| GET | `/realms/{realm}/protocol/saml/clients/{client}` | [SamlService.idpInitiatedSSO](../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1108) |
| GET | `/realms/{realm}/protocol/saml/descriptor` | [SamlService.getDescriptor](../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1052) |
| POST | `/realms/{realm}/protocol/saml/resolve` | [SamlService.artifactResolutionService](../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1212) |

<a id="routes-6"></a>

## 06 · 账户控制台与默认 Account REST

[AccountLoader](../services/src/main/java/org/keycloak/services/resources/account/AccountLoader.java#L74) 按请求类型分流，`Accept: application/json` 或 JSON 请求体走账户 API，HTML 走控制台。
`GET /realms/{realm}/account/` 是控制台首页，`{path:.*}` 可匹配 SPA 深链，HTML 与 JSON 的同名路径不代表同一个处理方法。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET / POST | `/realms/{realm}/account` | [AccountRestService.account](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L138) · [AccountRestService.updateAccount](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L158) |
| GET | `/realms/{realm}/account/applications` | [AccountRestService.applications](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L575) |
| GET / POST / PUT / DELETE | `/realms/{realm}/account/applications/{clientId}/consent` | [AccountRestService.getConsent](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L351) · [AccountRestService.grantConsent](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L457) · [AccountRestService.updateConsent](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L474) · [AccountRestService.revokeConsent](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L377) |
| DELETE | `/realms/{realm}/account/applications/{clientId}/sessions` | [AccountRestService.revokeApplicationSessions](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L408) |
| GET | `/realms/{realm}/account/credentials` | [AccountCredentialResource.credentialTypes](../services/src/main/java/org/keycloak/services/resources/account/AccountCredentialResource.java#L161) |
| PUT | `/realms/{realm}/account/credentials/{credentialId}/label` | [AccountCredentialResource.setLabel](../services/src/main/java/org/keycloak/services/resources/account/AccountCredentialResource.java#L268) |
| GET | `/realms/{realm}/account/groups` | [AccountRestService.groupMemberships](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L566) |
| GET | `/realms/{realm}/account/index.html` | [AccountConsole.getIndexHtmlRedirect](../services/src/main/java/org/keycloak/services/resources/account/AccountConsole.java#L284) |
| GET | `/realms/{realm}/account/issued-verifiable-credentials` | [AccountIssuedVerifiableCredentialResource.getIssuedCredentials](../services/src/main/java/org/keycloak/services/resources/account/AccountIssuedVerifiableCredentialResource.java#L71) |
| DELETE | `/realms/{realm}/account/issued-verifiable-credentials/{credentialId}` | [AccountIssuedVerifiableCredentialResource.revokeIssuedCredential](../services/src/main/java/org/keycloak/services/resources/account/AccountIssuedVerifiableCredentialResource.java#L96) |
| GET | `/realms/{realm}/account/linked-accounts` | [LinkedAccountsResource.linkedAccounts](../services/src/main/java/org/keycloak/services/resources/account/LinkedAccountsResource.java#L125) |
| GET / DELETE | `/realms/{realm}/account/linked-accounts/{providerAlias}` | [LinkedAccountsResource.buildLinkedAccountURI](../services/src/main/java/org/keycloak/services/resources/account/LinkedAccountsResource.java#L275) · [LinkedAccountsResource.removeLinkedAccount](../services/src/main/java/org/keycloak/services/resources/account/LinkedAccountsResource.java#L317) |
| GET | `/realms/{realm}/account/organizations` | [OrganizationsResource.getOrganizations](../services/src/main/java/org/keycloak/services/resources/account/OrganizationsResource.java#L54) |
| GET | `/realms/{realm}/account/resources` | [ResourcesService.getResources](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourcesService.java#L65) |
| GET | `/realms/{realm}/account/resources/pending-requests` | [ResourcesService.getPendingRequests](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourcesService.java#L121) |
| GET | `/realms/{realm}/account/resources/shared-with-me` | [ResourcesService.getSharedWithMe](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourcesService.java#L91) |
| GET | `/realms/{realm}/account/resources/shared-with-others` | [ResourcesService.getSharedWithOthers](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourcesService.java#L110) |
| GET | `/realms/{realm}/account/resources/{id}` | [ResourceService.getResource](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourceService.java#L71) |
| GET / PUT | `/realms/{realm}/account/resources/{id}/permissions` | [ResourceService.toPermissions](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourceService.java#L83) · [ResourceService.revoke](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourceService.java#L144) |
| GET | `/realms/{realm}/account/resources/{id}/permissions/requests` | [ResourceService.getPermissionRequests](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourceService.java#L226) |
| GET | `/realms/{realm}/account/resources/{id}/user` | [ResourceService.user](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourceService.java#L103) |
| GET / DELETE | `/realms/{realm}/account/sessions` | [SessionResource.toRepresentation](../services/src/main/java/org/keycloak/services/resources/account/SessionResource.java#L82) · [SessionResource.logout](../services/src/main/java/org/keycloak/services/resources/account/SessionResource.java#L143) |
| GET | `/realms/{realm}/account/sessions/devices` | [SessionResource.devices](../services/src/main/java/org/keycloak/services/resources/account/SessionResource.java#L95) |
| DELETE | `/realms/{realm}/account/sessions/{id}` | [SessionResource.logout](../services/src/main/java/org/keycloak/services/resources/account/SessionResource.java#L171) |
| GET | `/realms/{realm}/account/supportedLocales` | [AccountRestService.supportedLocales](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L239) |
| GET | `/realms/{realm}/account/verifiable-credentials` | [AccountVerifiableCredentialResource.getCredentials](../services/src/main/java/org/keycloak/services/resources/account/AccountVerifiableCredentialResource.java#L71) |
| DELETE | `/realms/{realm}/account/verifiable-credentials/{credentialScopeName}` | [AccountVerifiableCredentialResource.revokeCredential](../services/src/main/java/org/keycloak/services/resources/account/AccountVerifiableCredentialResource.java#L95) |
| OPTIONS | `/realms/{realm}/account/{any:.*}` | [CorsPreflightService.preflight](../services/src/main/java/org/keycloak/services/resources/account/CorsPreflightService.java#L21) |
| GET | `/realms/{realm}/account/{path:.*}` | [AccountConsole.getMainPage](../services/src/main/java/org/keycloak/services/resources/account/AccountConsole.java#L109) |

<a id="routes-7"></a>

## 07 · Account REST 显式版本

[AccountRestApiVersion](../common/src/main/java/org/keycloak/common/enums/AccountRestApiVersion.java#L27) 目前只定义 `v1alpha1` 且用作默认版本，不能把任意 `vN` 当作可用版本。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET / POST | `/realms/{realm}/account/v1alpha1` | [AccountRestService.account](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L138) · [AccountRestService.updateAccount](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L158) |
| GET | `/realms/{realm}/account/v1alpha1/applications` | [AccountRestService.applications](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L575) |
| GET / POST / PUT / DELETE | `/realms/{realm}/account/v1alpha1/applications/{clientId}/consent` | [AccountRestService.getConsent](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L351) · [AccountRestService.grantConsent](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L457) · [AccountRestService.updateConsent](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L474) · [AccountRestService.revokeConsent](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L377) |
| DELETE | `/realms/{realm}/account/v1alpha1/applications/{clientId}/sessions` | [AccountRestService.revokeApplicationSessions](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L408) |
| GET | `/realms/{realm}/account/v1alpha1/credentials` | [AccountCredentialResource.credentialTypes](../services/src/main/java/org/keycloak/services/resources/account/AccountCredentialResource.java#L161) |
| PUT | `/realms/{realm}/account/v1alpha1/credentials/{credentialId}/label` | [AccountCredentialResource.setLabel](../services/src/main/java/org/keycloak/services/resources/account/AccountCredentialResource.java#L268) |
| GET | `/realms/{realm}/account/v1alpha1/groups` | [AccountRestService.groupMemberships](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L566) |
| GET | `/realms/{realm}/account/v1alpha1/issued-verifiable-credentials` | [AccountIssuedVerifiableCredentialResource.getIssuedCredentials](../services/src/main/java/org/keycloak/services/resources/account/AccountIssuedVerifiableCredentialResource.java#L71) |
| DELETE | `/realms/{realm}/account/v1alpha1/issued-verifiable-credentials/{credentialId}` | [AccountIssuedVerifiableCredentialResource.revokeIssuedCredential](../services/src/main/java/org/keycloak/services/resources/account/AccountIssuedVerifiableCredentialResource.java#L96) |
| GET | `/realms/{realm}/account/v1alpha1/linked-accounts` | [LinkedAccountsResource.linkedAccounts](../services/src/main/java/org/keycloak/services/resources/account/LinkedAccountsResource.java#L125) |
| GET / DELETE | `/realms/{realm}/account/v1alpha1/linked-accounts/{providerAlias}` | [LinkedAccountsResource.buildLinkedAccountURI](../services/src/main/java/org/keycloak/services/resources/account/LinkedAccountsResource.java#L275) · [LinkedAccountsResource.removeLinkedAccount](../services/src/main/java/org/keycloak/services/resources/account/LinkedAccountsResource.java#L317) |
| GET | `/realms/{realm}/account/v1alpha1/organizations` | [OrganizationsResource.getOrganizations](../services/src/main/java/org/keycloak/services/resources/account/OrganizationsResource.java#L54) |
| GET | `/realms/{realm}/account/v1alpha1/resources` | [ResourcesService.getResources](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourcesService.java#L65) |
| GET | `/realms/{realm}/account/v1alpha1/resources/pending-requests` | [ResourcesService.getPendingRequests](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourcesService.java#L121) |
| GET | `/realms/{realm}/account/v1alpha1/resources/shared-with-me` | [ResourcesService.getSharedWithMe](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourcesService.java#L91) |
| GET | `/realms/{realm}/account/v1alpha1/resources/shared-with-others` | [ResourcesService.getSharedWithOthers](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourcesService.java#L110) |
| GET | `/realms/{realm}/account/v1alpha1/resources/{id}` | [ResourceService.getResource](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourceService.java#L71) |
| GET / PUT | `/realms/{realm}/account/v1alpha1/resources/{id}/permissions` | [ResourceService.toPermissions](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourceService.java#L83) · [ResourceService.revoke](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourceService.java#L144) |
| GET | `/realms/{realm}/account/v1alpha1/resources/{id}/permissions/requests` | [ResourceService.getPermissionRequests](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourceService.java#L226) |
| GET | `/realms/{realm}/account/v1alpha1/resources/{id}/user` | [ResourceService.user](../services/src/main/java/org/keycloak/services/resources/account/resources/ResourceService.java#L103) |
| GET / DELETE | `/realms/{realm}/account/v1alpha1/sessions` | [SessionResource.toRepresentation](../services/src/main/java/org/keycloak/services/resources/account/SessionResource.java#L82) · [SessionResource.logout](../services/src/main/java/org/keycloak/services/resources/account/SessionResource.java#L143) |
| GET | `/realms/{realm}/account/v1alpha1/sessions/devices` | [SessionResource.devices](../services/src/main/java/org/keycloak/services/resources/account/SessionResource.java#L95) |
| DELETE | `/realms/{realm}/account/v1alpha1/sessions/{id}` | [SessionResource.logout](../services/src/main/java/org/keycloak/services/resources/account/SessionResource.java#L171) |
| GET | `/realms/{realm}/account/v1alpha1/supportedLocales` | [AccountRestService.supportedLocales](../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L239) |
| GET | `/realms/{realm}/account/v1alpha1/verifiable-credentials` | [AccountVerifiableCredentialResource.getCredentials](../services/src/main/java/org/keycloak/services/resources/account/AccountVerifiableCredentialResource.java#L71) |
| DELETE | `/realms/{realm}/account/v1alpha1/verifiable-credentials/{credentialScopeName}` | [AccountVerifiableCredentialResource.revokeCredential](../services/src/main/java/org/keycloak/services/resources/account/AccountVerifiableCredentialResource.java#L95) |
| OPTIONS | `/realms/{realm}/account/v1alpha1/{any:.*}` | [CorsPreflightService.preflight](../services/src/main/java/org/keycloak/services/resources/account/CorsPreflightService.java#L21) |

<a id="routes-8"></a>

## 08 · 授权服务、UMA 与 AuthZEN

`authz/protection` 用于受保护资源和授权票据，申请 RPT 仍访问 OIDC `/token`。
`authzen` 是独立的实验特性，见 [授权决策](standards/authzen.md)。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| POST | `/realms/{realm}/authz/protection/permission` | [PermissionService.create](../services/src/main/java/org/keycloak/authorization/protection/permission/PermissionService.java#L49) |
| GET / POST / PUT | `/realms/{realm}/authz/protection/permission/ticket` | [PermissionTicketService.find](../services/src/main/java/org/keycloak/authorization/protection/permission/PermissionTicketService.java#L187) · [PermissionTicketService.create](../services/src/main/java/org/keycloak/authorization/protection/permission/PermissionTicketService.java#L72) · [PermissionTicketService.update](../services/src/main/java/org/keycloak/authorization/protection/permission/PermissionTicketService.java#L138) |
| GET | `/realms/{realm}/authz/protection/permission/ticket/count` | [PermissionTicketService.getPermissionCount](../services/src/main/java/org/keycloak/authorization/protection/permission/PermissionTicketService.java#L210) |
| DELETE | `/realms/{realm}/authz/protection/permission/ticket/{id}` | [PermissionTicketService.delete](../services/src/main/java/org/keycloak/authorization/protection/permission/PermissionTicketService.java#L157) |
| GET / POST | `/realms/{realm}/authz/protection/resource_set` | [ResourceService.find](../services/src/main/java/org/keycloak/authorization/protection/resource/ResourceService.java#L115) · [ResourceService.create](../services/src/main/java/org/keycloak/authorization/protection/resource/ResourceService.java#L68) |
| GET / PUT / DELETE | `/realms/{realm}/authz/protection/resource_set/{id}` | [ResourceService.findById](../services/src/main/java/org/keycloak/authorization/protection/resource/ResourceService.java#L107) · [ResourceService.update](../services/src/main/java/org/keycloak/authorization/protection/resource/ResourceService.java#L92) · [ResourceService.delete](../services/src/main/java/org/keycloak/authorization/protection/resource/ResourceService.java#L99) |
| GET | `/realms/{realm}/authz/protection/uma-policy` | [UserManagedPermissionService.find](../services/src/main/java/org/keycloak/authorization/protection/policy/UserManagedPermissionService.java#L145) |
| GET / PUT / DELETE | `/realms/{realm}/authz/protection/uma-policy/{policyId}` | [UserManagedPermissionService.findById](../services/src/main/java/org/keycloak/authorization/protection/policy/UserManagedPermissionService.java#L137) · [UserManagedPermissionService.update](../services/src/main/java/org/keycloak/authorization/protection/policy/UserManagedPermissionService.java#L104) · [UserManagedPermissionService.delete](../services/src/main/java/org/keycloak/authorization/protection/policy/UserManagedPermissionService.java#L128) |
| POST | `/realms/{realm}/authz/protection/uma-policy/{resourceId}` | [UserManagedPermissionService.create](../services/src/main/java/org/keycloak/authorization/protection/policy/UserManagedPermissionService.java#L78) |
| POST | `/realms/{realm}/authzen/access/v1/evaluation` | [AuthZenResource.evaluate](../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L83) |
| POST | `/realms/{realm}/authzen/access/v1/evaluations` | [AuthZenResource.evaluations](../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L92) |

<a id="routes-9"></a>

## 09 · SCIM 与共享安全信号

SCIM 的 `{resourceType}` 展开为 `Users`、`Groups`、`Schemas`、`ResourceTypes` 或 `ServiceProviderConfig`。
读写入口是类型分派的并集；仅 `Users`、`Groups` 是常规可写资源，后三者用于发现，不支持 `/Bulk`，见 [服务能力](../docs/guides/server-admin/partials/scim/accessing-service-config.adoc)。
`ssf` 为实验特性，需在 Realm 启用发送方并配置接收客户端，不能将管理流接口当成普通登录接口。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET / POST | `/realms/{realm}/scim/v2/{resourceType}` | [ScimResourceTypeResource.getAll](../scim/services/src/main/java/org/keycloak/scim/services/ScimResourceTypeResource.java#L117) · [ScimResourceTypeResource.create](../scim/services/src/main/java/org/keycloak/scim/services/ScimResourceTypeResource.java#L75) |
| POST | `/realms/{realm}/scim/v2/{resourceType}/.search` | [ScimResourceTypeResource.search](../scim/services/src/main/java/org/keycloak/scim/services/ScimResourceTypeResource.java#L138) |
| GET / PUT / PATCH / DELETE | `/realms/{realm}/scim/v2/{resourceType}/{id}` | [ScimResourceTypeResource.get](../scim/services/src/main/java/org/keycloak/scim/services/ScimResourceTypeResource.java#L97) · [ScimResourceTypeResource.update](../scim/services/src/main/java/org/keycloak/scim/services/ScimResourceTypeResource.java#L205) · [ScimResourceTypeResource.patch](../scim/services/src/main/java/org/keycloak/scim/services/ScimResourceTypeResource.java#L235) · [ScimResourceTypeResource.delete](../scim/services/src/main/java/org/keycloak/scim/services/ScimResourceTypeResource.java#L178) |
| POST | `/realms/{realm}/ssf/transmitter/receivers/{clientId}/streams/{streamId}/poll` | [SsfStreamPollResource.poll](../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/resources/SsfStreamPollResource.java#L85) |
| GET / POST / PUT / PATCH / DELETE | `/realms/{realm}/ssf/transmitter/streams` | [SsfStreamManagementResource.getStream](../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/resources/SsfStreamManagementResource.java#L129) · [SsfStreamManagementResource.createStream](../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/resources/SsfStreamManagementResource.java#L78) · [SsfStreamManagementResource.replaceStream](../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/resources/SsfStreamManagementResource.java#L250) · [SsfStreamManagementResource.updateStream](../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/resources/SsfStreamManagementResource.java#L190) · [SsfStreamManagementResource.deleteStream](../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/resources/SsfStreamManagementResource.java#L308) |
| GET / POST | `/realms/{realm}/ssf/transmitter/streams/status` | [SsfStreamStatusResource.getStreamStatus](../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/resources/SsfStreamStatusResource.java#L66) · [SsfStreamStatusResource.updateStreamStatus](../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/resources/SsfStreamStatusResource.java#L119) |
| POST | `/realms/{realm}/ssf/transmitter/subjects/add` | [SsfSubjectManagementResource.addSubject](../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/resources/SsfSubjectManagementResource.java#L73) |
| POST | `/realms/{realm}/ssf/transmitter/subjects/remove` | [SsfSubjectManagementResource.removeSubject](../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/resources/SsfSubjectManagementResource.java#L154) |
| POST | `/realms/{realm}/ssf/transmitter/verify` | [SsfStreamVerificationResource.triggerVerification](../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/resources/SsfStreamVerificationResource.java#L79) |

<a id="routes-10"></a>

## 10 · 管理控制台、服务器信息与域列表

`/admin/{realm}/console/` 是浏览器应用，不是管理 REST 根路径。
`/admin`、`/admin/index.html` 的跳转受管理控制台与主机配置影响，见 [AdminRoot](../services/src/main/java/org/keycloak/services/resources/admin/AdminRoot.java#L104)。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET | `/admin` | [AdminRoot.masterRealmAdminConsoleRedirect](../services/src/main/java/org/keycloak/services/resources/admin/AdminRoot.java#L104) |
| GET | `/admin/index.html` | [AdminRoot.masterRealmAdminConsoleRedirectHtml](../services/src/main/java/org/keycloak/services/resources/admin/AdminRoot.java#L141) |
| GET / POST | `/admin/realms` | [RealmsAdminResource.getRealms](../services/src/main/java/org/keycloak/services/resources/admin/RealmsAdminResource.java#L122) · [RealmsAdminResource.importRealm](../services/src/main/java/org/keycloak/services/resources/admin/RealmsAdminResource.java#L167) |
| OPTIONS | `/admin/realms/{any:.*}` | [RealmsAdminResourcePreflight.preFlight](../services/src/main/java/org/keycloak/services/resources/admin/RealmsAdminResourcePreflight.java#L44) |
| GET / PUT / DELETE | `/admin/realms/{realm}` | [RealmAdminResource.getRealm](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L433) · [RealmAdminResource.updateRealm](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L484) · [RealmAdminResource.deleteRealm](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L574) |
| GET | `/admin/serverinfo` | [ServerInfoAdminResource.getInfo](../services/src/main/java/org/keycloak/services/resources/admin/info/ServerInfoAdminResource.java#L127) |
| OPTIONS | `/admin/serverinfo/{any:.*}` | [AdminCorsPreflightService.preflight](../services/src/main/java/org/keycloak/services/resources/admin/AdminCorsPreflightService.java#L21) |
| OPTIONS | `/admin/{any:.*}` | [AdminRoot.preFlight](../services/src/main/java/org/keycloak/services/resources/admin/AdminRoot.java#L279) |
| GET | `/admin/{realm}/console` | [AdminConsole.getMainPage](../services/src/main/java/org/keycloak/services/resources/admin/AdminConsole.java#L338) |
| GET | `/admin/{realm}/console/index.html` | [AdminConsole.getIndexHtmlRedirect](../services/src/main/java/org/keycloak/services/resources/admin/AdminConsole.java#L424) |
| GET | `/admin/{realm}/console/logout` | [AdminConsole.logout](../services/src/main/java/org/keycloak/services/resources/admin/AdminConsole.java#L321) |
| GET | `/admin/{realm}/console/messages.json` | [AdminConsole.getMessages](../services/src/main/java/org/keycloak/services/resources/admin/AdminConsole.java#L437) |
| GET / OPTIONS | `/admin/{realm}/console/whoami` | [AdminConsole.whoAmI](../services/src/main/java/org/keycloak/services/resources/admin/AdminConsole.java#L205) · [AdminConsole.whoAmIPreFlight](../services/src/main/java/org/keycloak/services/resources/admin/AdminConsole.java#L188) |
| GET | `/admin/{realm}/console/{path:.*}` | [AdminConsole.getMainPageForPath](../services/src/main/java/org/keycloak/services/resources/admin/AdminConsole.java#L345) |

<a id="routes-11"></a>

## 11 · Realm 设置、会话、缓存、事件和本地化

从 [RealmsAdminResource.getRealmAdmin](../services/src/main/java/org/keycloak/services/resources/admin/RealmsAdminResource.java#L220) 进入具体管理域。
管理资源需具备相应权限，表中列出的是路由存在性，不是匿名访问许可。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET / DELETE | `/admin/realms/{realm}/admin-events` | [RealmAdminResource.getEvents](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1025) · [RealmAdminResource.clearAdminEvents](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1144) |
| POST | `/admin/realms/{realm}/clear-crl-cache` | [ClearCrlCacheResource.clearCrlCache](../model/storage-services/src/main/java/org/keycloak/services/resources/admin/ClearCrlCacheResource.java#L48) |
| POST | `/admin/realms/{realm}/clear-keys-cache` | [ClearKeysCacheResource.clearKeysCache](../model/storage-services/src/main/java/org/keycloak/services/resources/admin/ClearKeysCacheResource.java#L48) |
| POST | `/admin/realms/{realm}/clear-realm-cache` | [ClearRealmCacheResource.clearRealmCache](../model/storage-services/src/main/java/org/keycloak/services/resources/admin/ClearRealmCacheResource.java#L50) |
| POST | `/admin/realms/{realm}/clear-user-cache` | [ClearUserCacheResource.clearUserCache](../model/storage-services/src/main/java/org/keycloak/services/resources/admin/ClearUserCacheResource.java#L50) |
| GET | `/admin/realms/{realm}/credential-registrators` | [RealmAdminResource.getCredentialRegistrators](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1460) |
| GET / DELETE | `/admin/realms/{realm}/events` | [RealmAdminResource.getEvents](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L922) · [RealmAdminResource.clearEvents](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1125) |
| GET / PUT | `/admin/realms/{realm}/events/config` | [RealmAdminResource.getRealmEventsConfig](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L853) · [RealmAdminResource.updateRealmEventsConfig](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L883) |
| GET | `/admin/realms/{realm}/keys` | [KeyResource.getKeyMetadata](../services/src/main/java/org/keycloak/services/resources/admin/KeyResource.java#L66) |
| GET | `/admin/realms/{realm}/localization` | [RealmLocalizationResource.getRealmLocalizationLocales](../services/src/main/java/org/keycloak/services/resources/admin/RealmLocalizationResource.java#L182) |
| GET / POST / DELETE | `/admin/realms/{realm}/localization/{locale}` | [RealmLocalizationResource.getRealmLocalizationTexts](../services/src/main/java/org/keycloak/services/resources/admin/RealmLocalizationResource.java#L197) · [RealmLocalizationResource.createOrUpdateRealmLocalizationTextsFromFile](../services/src/main/java/org/keycloak/services/resources/admin/RealmLocalizationResource.java#L110) 或 [RealmLocalizationResource.createOrUpdateRealmLocalizationTexts](../services/src/main/java/org/keycloak/services/resources/admin/RealmLocalizationResource.java#L136) · [RealmLocalizationResource.deleteRealmLocalizationTexts](../services/src/main/java/org/keycloak/services/resources/admin/RealmLocalizationResource.java#L151) |
| GET / PUT / DELETE | `/admin/realms/{realm}/localization/{locale}/{key}` | [RealmLocalizationResource.getRealmLocalizationText](../services/src/main/java/org/keycloak/services/resources/admin/RealmLocalizationResource.java#L228) · [RealmLocalizationResource.saveRealmLocalizationText](../services/src/main/java/org/keycloak/services/resources/admin/RealmLocalizationResource.java#L84) · [RealmLocalizationResource.deleteRealmLocalizationText](../services/src/main/java/org/keycloak/services/resources/admin/RealmLocalizationResource.java#L167) |
| POST | `/admin/realms/{realm}/logout-all` | [RealmAdminResource.logoutAll](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L731) |
| POST | `/admin/realms/{realm}/partial-export` | [RealmAdminResource.partialExport](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1409) |
| POST | `/admin/realms/{realm}/partialImport` | [RealmAdminResource.partialImport](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1351) |
| POST | `/admin/realms/{realm}/push-revocation` | [RealmAdminResource.pushRevocation](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L709) |
| DELETE | `/admin/realms/{realm}/sessions/{session}` | [RealmAdminResource.deleteSession](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L755) |
| POST | `/admin/realms/{realm}/testSMTPConnection` | [RealmAdminResource.testSMTPConnection](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1169) 或 [RealmAdminResource.testSMTPConnection](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1185) |

<a id="routes-12"></a>

## 12 · 用户、凭据、用户属性和安全状态

`{user-id}` 为用户模型 ID；用户配置的 `profile` 是固定路径，不能当成用户 ID。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| DELETE | `/admin/realms/{realm}/attack-detection/brute-force/users` | [AttackDetectionResource.clearAllBruteForce](../services/src/main/java/org/keycloak/services/resources/admin/AttackDetectionResource.java#L177) |
| GET / DELETE | `/admin/realms/{realm}/attack-detection/brute-force/users/{userId}` | [AttackDetectionResource.bruteForceUserStatus](../services/src/main/java/org/keycloak/services/resources/admin/AttackDetectionResource.java#L89) · [AttackDetectionResource.clearBruteForceForUser](../services/src/main/java/org/keycloak/services/resources/admin/AttackDetectionResource.java#L153) |
| GET / POST | `/admin/realms/{realm}/users` | [UsersResource.getUsers](../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L286) · [UsersResource.createUser](../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L143) |
| GET / PUT | `/admin/realms/{realm}/users-management-permissions` | [RealmAdminResource.getUserMgmtPermissions](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L612) · [RealmAdminResource.setUsersManagementPermissionsEnabled](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L635) |
| GET | `/admin/realms/{realm}/users/count` | [UsersResource.getUsersCount](../services/src/main/java/org/keycloak/services/resources/admin/UsersResource.java#L426) |
| GET / PUT | `/admin/realms/{realm}/users/profile` | [UserProfileResource.getConfiguration](../services/src/main/java/org/keycloak/services/resources/admin/UserProfileResource.java#L80) · [UserProfileResource.update](../services/src/main/java/org/keycloak/services/resources/admin/UserProfileResource.java#L115) |
| GET | `/admin/realms/{realm}/users/profile/metadata` | [UserProfileResource.getMetadata](../services/src/main/java/org/keycloak/services/resources/admin/UserProfileResource.java#L97) |
| GET / PUT / DELETE | `/admin/realms/{realm}/users/{user-id}` | [UserResource.getUser](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L370) · [UserResource.updateUser](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L206) · [UserResource.deleteUser](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L859) |
| GET | `/admin/realms/{realm}/users/{user-id}/configured-user-storage-credential-types` | [UserResource.getConfiguredUserStorageCredentialTypes](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1011) |
| GET | `/admin/realms/{realm}/users/{user-id}/consents` | [UserResource.getConsents](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L721) |
| DELETE | `/admin/realms/{realm}/users/{user-id}/consents/{client}` | [UserResource.revokeConsent](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L799) |
| GET | `/admin/realms/{realm}/users/{user-id}/credentials` | [UserResource.credentials](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L978) |
| DELETE | `/admin/realms/{realm}/users/{user-id}/credentials/{credentialId}` | [UserResource.removeCredential](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1032) |
| POST | `/admin/realms/{realm}/users/{user-id}/credentials/{credentialId}/moveAfter/{newPreviousCredentialId}` | [UserResource.moveCredentialAfter](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1114) |
| POST | `/admin/realms/{realm}/users/{user-id}/credentials/{credentialId}/moveToFirst` | [UserResource.moveCredentialToFirst](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1096) |
| PUT | `/admin/realms/{realm}/users/{user-id}/credentials/{credentialId}/userLabel` | [UserResource.setCredentialUserLabel](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1066) |
| PUT | `/admin/realms/{realm}/users/{user-id}/disable-credential-types` | [UserResource.disableCredentialType](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L896) |
| PUT | `/admin/realms/{realm}/users/{user-id}/execute-actions-email` | [UserResource.executeActionsEmail](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1159) |
| GET | `/admin/realms/{realm}/users/{user-id}/federated-identity` | [UserResource.getFederatedIdentity](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L525) |
| GET | `/admin/realms/{realm}/users/{user-id}/federated-identity-links` | [UserResource.getFederatedIdentityLinks](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L558) |
| POST / DELETE | `/admin/realms/{realm}/users/{user-id}/federated-identity/{provider}` | [UserResource.addFederatedIdentity](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L667) · [UserResource.removeFederatedIdentity](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L698) |
| GET | `/admin/realms/{realm}/users/{user-id}/groups` | [UserResource.groupMembership](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1266) |
| GET | `/admin/realms/{realm}/users/{user-id}/groups/count` | [UserResource.getGroupMembershipCount](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1292) |
| PUT / DELETE | `/admin/realms/{realm}/users/{user-id}/groups/{groupId}` | [UserResource.joinGroup](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1360) · [UserResource.removeMembership](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1318) |
| POST | `/admin/realms/{realm}/users/{user-id}/impersonation` | [UserResource.impersonate](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L409) |
| POST | `/admin/realms/{realm}/users/{user-id}/logout` | [UserResource.logout](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L833) |
| GET | `/admin/realms/{realm}/users/{user-id}/offline-sessions/{clientUuid}` | [UserResource.getOfflineSessions](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L496) |
| PUT | `/admin/realms/{realm}/users/{user-id}/reset-password` | [UserResource.resetPassword](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L927) |
| GET | `/admin/realms/{realm}/users/{user-id}/role-mappings` | [RoleMapperResource.getRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L141) |
| GET / POST / DELETE | `/admin/realms/{realm}/users/{user-id}/role-mappings/clients/{client-id}` | [ClientRoleMappingsResource.getClientRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L108) · [ClientRoleMappingsResource.addClientRoleMapping](../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L175) · [ClientRoleMappingsResource.deleteClientRoleMapping](../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L210) |
| GET | `/admin/realms/{realm}/users/{user-id}/role-mappings/clients/{client-id}/available` | [ClientRoleMappingsResource.getAvailableClientRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L156) |
| GET | `/admin/realms/{realm}/users/{user-id}/role-mappings/clients/{client-id}/composite` | [ClientRoleMappingsResource.getCompositeClientRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L129) |
| GET / POST / DELETE | `/admin/realms/{realm}/users/{user-id}/role-mappings/realm` | [RoleMapperResource.getRealmRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L189) · [RoleMapperResource.addRealmRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L281) · [RoleMapperResource.deleteRealmRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L325) |
| GET | `/admin/realms/{realm}/users/{user-id}/role-mappings/realm/available` | [RoleMapperResource.getAvailableRealmRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L255) |
| GET | `/admin/realms/{realm}/users/{user-id}/role-mappings/realm/composite` | [RoleMapperResource.getCompositeRealmRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L216) |
| PUT | `/admin/realms/{realm}/users/{user-id}/send-verify-email` | [UserResource.sendVerifyEmail](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1224) |
| GET | `/admin/realms/{realm}/users/{user-id}/sessions` | [UserResource.getSessions](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L473) |
| GET | `/admin/realms/{realm}/users/{user-id}/unmanagedAttributes` | [UserResource.getUnmanagedAttributes](../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1394) |
| GET / POST | `/admin/realms/{realm}/users/{user-id}/vc/credentials` | [UserVerifiableCredentialResource.getCredentials](../services/src/main/java/org/keycloak/protocol/oid4vc/resources/admin/UserVerifiableCredentialResource.java#L137) · [UserVerifiableCredentialResource.createCredential](../services/src/main/java/org/keycloak/protocol/oid4vc/resources/admin/UserVerifiableCredentialResource.java#L95) |
| PUT | `/admin/realms/{realm}/users/{user-id}/vc/credentials/send-credential-offer` | [UserVerifiableCredentialResource.sendCredentialOffer](../services/src/main/java/org/keycloak/protocol/oid4vc/resources/admin/UserVerifiableCredentialResource.java#L281) |
| PUT / DELETE | `/admin/realms/{realm}/users/{user-id}/vc/credentials/{credentialScopeName}` | [UserVerifiableCredentialResource.updateCredential](../services/src/main/java/org/keycloak/protocol/oid4vc/resources/admin/UserVerifiableCredentialResource.java#L158) · [UserVerifiableCredentialResource.revokeCredential](../services/src/main/java/org/keycloak/protocol/oid4vc/resources/admin/UserVerifiableCredentialResource.java#L205) |
| GET | `/admin/realms/{realm}/users/{user-id}/vc/issued-credentials` | [UserVerifiableCredentialResource.getIssuedCredentials](../services/src/main/java/org/keycloak/protocol/oid4vc/resources/admin/UserVerifiableCredentialResource.java#L234) |
| DELETE | `/admin/realms/{realm}/users/{user-id}/vc/issued-credentials/{id}` | [UserVerifiableCredentialResource.revokeIssuedCredential](../services/src/main/java/org/keycloak/protocol/oid4vc/resources/admin/UserVerifiableCredentialResource.java#L253) |

<a id="routes-13"></a>

## 13 · Realm 角色与按 ID 查角色

`roles/{role-name}` 按名称，`roles-by-id/{role-id}` 按内部 ID，客户端角色还可从对应客户端进入。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET / POST | `/admin/realms/{realm}/roles` | [RoleContainerResource.getRoles](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L122) · [RoleContainerResource.createRole](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L152) |
| GET / PUT / DELETE | `/admin/realms/{realm}/roles-by-id/{role-id}` | [RoleByIdResource.getRole](../services/src/main/java/org/keycloak/services/resources/admin/RoleByIdResource.java#L102) · [RoleByIdResource.updateRole](../services/src/main/java/org/keycloak/services/resources/admin/RoleByIdResource.java#L156) · [RoleByIdResource.deleteRole](../services/src/main/java/org/keycloak/services/resources/admin/RoleByIdResource.java#L129) |
| GET / POST / DELETE | `/admin/realms/{realm}/roles-by-id/{role-id}/composites` | [RoleByIdResource.getRoleComposites](../services/src/main/java/org/keycloak/services/resources/admin/RoleByIdResource.java#L204) · [RoleByIdResource.addComposites](../services/src/main/java/org/keycloak/services/resources/admin/RoleByIdResource.java#L178) · [RoleByIdResource.deleteComposites](../services/src/main/java/org/keycloak/services/resources/admin/RoleByIdResource.java#L274) |
| GET | `/admin/realms/{realm}/roles-by-id/{role-id}/composites/clients/{clientUuid}` | [RoleByIdResource.getClientRoleComposites](../services/src/main/java/org/keycloak/services/resources/admin/RoleByIdResource.java#L253) |
| GET | `/admin/realms/{realm}/roles-by-id/{role-id}/composites/realm` | [RoleByIdResource.getRealmRoleComposites](../services/src/main/java/org/keycloak/services/resources/admin/RoleByIdResource.java#L231) |
| GET / PUT | `/admin/realms/{realm}/roles-by-id/{role-id}/management/permissions` | [RoleByIdResource.getManagementPermissions](../services/src/main/java/org/keycloak/services/resources/admin/RoleByIdResource.java#L299) · [RoleByIdResource.setManagementPermissionsEnabled](../services/src/main/java/org/keycloak/services/resources/admin/RoleByIdResource.java#L337) |
| GET / PUT / DELETE | `/admin/realms/{realm}/roles/{role-name}` | [RoleContainerResource.getRole](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L181) · [RoleContainerResource.updateRole](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L231) · [RoleContainerResource.deleteRole](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L201) |
| GET / POST / DELETE | `/admin/realms/{realm}/roles/{role-name}/composites` | [RoleContainerResource.getRoleComposites](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L280) · [RoleContainerResource.addComposites](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L256) · [RoleContainerResource.deleteComposites](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L345) |
| GET | `/admin/realms/{realm}/roles/{role-name}/composites/clients/{targetClientUuid}` | [RoleContainerResource.getClientRoleComposites](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L323) |
| GET | `/admin/realms/{realm}/roles/{role-name}/composites/realm` | [RoleContainerResource.getRealmRoleComposites](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L301) |
| GET | `/admin/realms/{realm}/roles/{role-name}/groups` | [RoleContainerResource.getGroupsInRole](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L498) |
| GET / PUT | `/admin/realms/{realm}/roles/{role-name}/management/permissions` | [RoleContainerResource.getManagementPermissions](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L373) · [RoleContainerResource.setManagementPermissionsEnabled](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L407) |
| GET | `/admin/realms/{realm}/roles/{role-name}/users` | [RoleContainerResource.getUsersInRole](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L445) |

<a id="routes-14"></a>

## 14 · 用户组与默认组

`group-by-path` 的尾部可包含多级路径；`{group-id}` 则使用模型 ID。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET | `/admin/realms/{realm}/default-groups` | [RealmAdminResource.getDefaultGroups](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1254) |
| PUT / DELETE | `/admin/realms/{realm}/default-groups/{groupId}` | [RealmAdminResource.addDefaultGroup](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1272) · [RealmAdminResource.removeDefaultGroup](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1295) |
| GET | `/admin/realms/{realm}/group-by-path/{path:.*}` | [RealmAdminResource.getGroupByPath](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1324) |
| GET / POST | `/admin/realms/{realm}/groups` | [GroupsResource.getGroups](../services/src/main/java/org/keycloak/services/resources/admin/GroupsResource.java#L94) · [GroupsResource.addTopLevelGroup](../services/src/main/java/org/keycloak/services/resources/admin/GroupsResource.java#L207) |
| GET | `/admin/realms/{realm}/groups/count` | [GroupsResource.getGroupCount](../services/src/main/java/org/keycloak/services/resources/admin/GroupsResource.java#L175) |
| GET / PUT / DELETE | `/admin/realms/{realm}/groups/{group-id}` | [GroupResource.getGroup](../services/src/main/java/org/keycloak/services/resources/admin/GroupResource.java#L107) · [GroupResource.updateGroup](../services/src/main/java/org/keycloak/services/resources/admin/GroupResource.java#L131) · [GroupResource.deleteGroup](../services/src/main/java/org/keycloak/services/resources/admin/GroupResource.java#L177) |
| GET / POST | `/admin/realms/{realm}/groups/{group-id}/children` | [GroupResource.getSubGroups](../services/src/main/java/org/keycloak/services/resources/admin/GroupResource.java#L193) · [GroupResource.addChild](../services/src/main/java/org/keycloak/services/resources/admin/GroupResource.java#L243) |
| GET / PUT | `/admin/realms/{realm}/groups/{group-id}/management/permissions` | [GroupResource.getManagementPermissions](../services/src/main/java/org/keycloak/services/resources/admin/GroupResource.java#L387) · [GroupResource.setManagementPermissionsEnabled](../services/src/main/java/org/keycloak/services/resources/admin/GroupResource.java#L420) |
| GET | `/admin/realms/{realm}/groups/{group-id}/members` | [GroupResource.getMembers](../services/src/main/java/org/keycloak/services/resources/admin/GroupResource.java#L362) |
| GET | `/admin/realms/{realm}/groups/{group-id}/role-mappings` | [RoleMapperResource.getRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L141) |
| GET / POST / DELETE | `/admin/realms/{realm}/groups/{group-id}/role-mappings/clients/{client-id}` | [ClientRoleMappingsResource.getClientRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L108) · [ClientRoleMappingsResource.addClientRoleMapping](../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L175) · [ClientRoleMappingsResource.deleteClientRoleMapping](../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L210) |
| GET | `/admin/realms/{realm}/groups/{group-id}/role-mappings/clients/{client-id}/available` | [ClientRoleMappingsResource.getAvailableClientRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L156) |
| GET | `/admin/realms/{realm}/groups/{group-id}/role-mappings/clients/{client-id}/composite` | [ClientRoleMappingsResource.getCompositeClientRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L129) |
| GET / POST / DELETE | `/admin/realms/{realm}/groups/{group-id}/role-mappings/realm` | [RoleMapperResource.getRealmRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L189) · [RoleMapperResource.addRealmRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L281) · [RoleMapperResource.deleteRealmRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L325) |
| GET | `/admin/realms/{realm}/groups/{group-id}/role-mappings/realm/available` | [RoleMapperResource.getAvailableRealmRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L255) |
| GET | `/admin/realms/{realm}/groups/{group-id}/role-mappings/realm/composite` | [RoleMapperResource.getCompositeRealmRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L216) |

<a id="routes-15"></a>

## 15 · 客户端、角色、映射器与作用域评估

`{client-uuid}` 指内部 ID，与 OIDC 请求的 `client_id` 区分，客户端的授权服务管理见下一节。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET / POST | `/admin/realms/{realm}/clients` | [ClientsResource.getClients](../services/src/main/java/org/keycloak/services/resources/admin/ClientsResource.java#L128) · [ClientsResource.createClient](../services/src/main/java/org/keycloak/services/resources/admin/ClientsResource.java#L216) |
| GET / PUT / DELETE | `/admin/realms/{realm}/clients/{client-uuid}` | [ClientResource.getClient](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L217) · [ClientResource.update](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L164) · [ClientResource.deleteClient](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L280) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/available-client-scopes` | [ClientResource.getAvailableClientScopes](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L441) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/certificates/{attr}` | [ClientAttributeCertificateResource.getKeyInfo](../services/src/main/java/org/keycloak/services/resources/admin/ClientAttributeCertificateResource.java#L84) |
| POST | `/admin/realms/{realm}/clients/{client-uuid}/certificates/{attr}/upload` | [ClientAttributeCertificateResource.uploadJks](../services/src/main/java/org/keycloak/services/resources/admin/ClientAttributeCertificateResource.java#L104) |
| POST | `/admin/realms/{realm}/clients/{client-uuid}/certificates/{attr}/upload-certificate` | [ClientAttributeCertificateResource.uploadJksCertificate](../services/src/main/java/org/keycloak/services/resources/admin/ClientAttributeCertificateResource.java#L130) |
| GET / POST | `/admin/realms/{realm}/clients/{client-uuid}/client-secret` | [ClientResource.getClientSecret](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L385) · [ClientResource.regenerateSecret](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L318) |
| GET / DELETE | `/admin/realms/{realm}/clients/{client-uuid}/client-secret/rotated` | [ClientResource.getClientRotatedSecret](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L845) · [ClientResource.invalidateRotatedSecret](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L809) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/default-client-scopes` | [ClientResource.getDefaultClientScopes](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L422) |
| PUT / DELETE | `/admin/realms/{realm}/clients/{client-uuid}/default-client-scopes/{clientScopeId}` | [ClientResource.addDefaultClientScope](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L453) · [ClientResource.removeDefaultClientScope](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L484) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/evaluate-scopes/generate-example-access-token` | [ClientScopeEvaluateResource.generateExampleAccessToken](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopeEvaluateResource.java#L274) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/evaluate-scopes/generate-example-id-token` | [ClientScopeEvaluateResource.generateExampleIdToken](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopeEvaluateResource.java#L236) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/evaluate-scopes/generate-example-saml-response` | [ClientScopeEvaluateResource.generateExampleSamlResponse](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopeEvaluateResource.java#L302) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/evaluate-scopes/generate-example-userinfo` | [ClientScopeEvaluateResource.generateExampleUserinfo](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopeEvaluateResource.java#L204) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/evaluate-scopes/protocol-mappers` | [ClientScopeEvaluateResource.getGrantedProtocolMappers](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopeEvaluateResource.java#L159) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/evaluate-scopes/scope-mappings/{roleContainerId}/granted` | [ClientScopeEvaluateScopeMappingsResource.getGrantedScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopeEvaluateScopeMappingsResource.java#L91) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/evaluate-scopes/scope-mappings/{roleContainerId}/not-granted` | [ClientScopeEvaluateScopeMappingsResource.getNotGrantedScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopeEvaluateScopeMappingsResource.java#L113) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/installation/providers/{providerId}` | [ClientResource.getInstallationProvider](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L263) |
| GET / PUT | `/admin/realms/{realm}/clients/{client-uuid}/management/permissions` | [ClientResource.getManagementPermissions](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L753) · [ClientResource.setManagementPermissionsEnabled](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L786) |
| POST | `/admin/realms/{realm}/clients/{client-uuid}/nodes` | [ClientResource.registerNode](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L667) |
| DELETE | `/admin/realms/{realm}/clients/{client-uuid}/nodes/{node}` | [ClientResource.unregisterNode](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L700) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/offline-session-count` | [ClientResource.getOfflineSessionCount](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L620) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/offline-sessions` | [ClientResource.getOfflineUserSessions](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L643) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/optional-client-scopes` | [ClientResource.getOptionalClientScopes](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L509) |
| PUT / DELETE | `/admin/realms/{realm}/clients/{client-uuid}/optional-client-scopes/{clientScopeId}` | [ClientResource.addOptionalClientScope](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L518) · [ClientResource.removeOptionalClientScope](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L527) |
| POST | `/admin/realms/{realm}/clients/{client-uuid}/protocol-mappers/add-models` | [ProtocolMappersResource.createMapper](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L180) |
| GET / POST | `/admin/realms/{realm}/clients/{client-uuid}/protocol-mappers/models` | [ProtocolMappersResource.getMappers](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L215) · [ProtocolMappersResource.createMapper](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L149) |
| GET / PUT / DELETE | `/admin/realms/{realm}/clients/{client-uuid}/protocol-mappers/models/{id}` | [ProtocolMappersResource.getMapperById](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L235) · [ProtocolMappersResource.update](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L269) · [ProtocolMappersResource.delete](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L310) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/protocol-mappers/protocol/{protocol}` | [ProtocolMappersResource.getMappersPerProtocol](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L126) |
| POST | `/admin/realms/{realm}/clients/{client-uuid}/push-revocation` | [ClientResource.pushRevocation](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L546) |
| POST | `/admin/realms/{realm}/clients/{client-uuid}/registration-access-token` | [ClientResource.regenerateRegistrationAccessToken](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L361) |
| GET / POST | `/admin/realms/{realm}/clients/{client-uuid}/roles` | [RoleContainerResource.getRoles](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L122) · [RoleContainerResource.createRole](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L152) |
| GET / PUT / DELETE | `/admin/realms/{realm}/clients/{client-uuid}/roles/{role-name}` | [RoleContainerResource.getRole](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L181) · [RoleContainerResource.updateRole](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L231) · [RoleContainerResource.deleteRole](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L201) |
| GET / POST / DELETE | `/admin/realms/{realm}/clients/{client-uuid}/roles/{role-name}/composites` | [RoleContainerResource.getRoleComposites](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L280) · [RoleContainerResource.addComposites](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L256) · [RoleContainerResource.deleteComposites](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L345) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/roles/{role-name}/composites/clients/{targetClientUuid}` | [RoleContainerResource.getClientRoleComposites](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L323) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/roles/{role-name}/composites/realm` | [RoleContainerResource.getRealmRoleComposites](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L301) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/roles/{role-name}/groups` | [RoleContainerResource.getGroupsInRole](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L498) |
| GET / PUT | `/admin/realms/{realm}/clients/{client-uuid}/roles/{role-name}/management/permissions` | [RoleContainerResource.getManagementPermissions](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L373) · [RoleContainerResource.setManagementPermissionsEnabled](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L407) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/roles/{role-name}/users` | [RoleContainerResource.getUsersInRole](../services/src/main/java/org/keycloak/services/resources/admin/RoleContainerResource.java#L445) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/scope-mappings` | [ScopeMappedResource.getScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L105) |
| GET / POST / DELETE | `/admin/realms/{realm}/clients/{client-uuid}/scope-mappings/clients/{client}` | [ScopeMappedClientResource.getClientScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedClientResource.java#L97) · [ScopeMappedClientResource.addClientScopeMapping](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedClientResource.java#L161) · [ScopeMappedClientResource.deleteClientScopeMapping](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedClientResource.java#L185) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/scope-mappings/clients/{client}/available` | [ScopeMappedClientResource.getAvailableClientScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedClientResource.java#L118) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/scope-mappings/clients/{client}/composite` | [ScopeMappedClientResource.getCompositeClientScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedClientResource.java#L142) |
| GET / POST / DELETE | `/admin/realms/{realm}/clients/{client-uuid}/scope-mappings/realm` | [ScopeMappedResource.getRealmScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L144) · [ScopeMappedResource.addRealmScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L222) · [ScopeMappedResource.deleteRealmScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L251) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/scope-mappings/realm/available` | [ScopeMappedResource.getAvailableRealmScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L167) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/scope-mappings/realm/composite` | [ScopeMappedResource.getCompositeRealmScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L198) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/session-count` | [ClientResource.getApplicationSessionCount](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L571) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/test-nodes-available` | [ClientResource.testNodesAvailable](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L726) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/user-sessions` | [ClientResource.getUserSessions](../services/src/main/java/org/keycloak/services/resources/admin/ClientResource.java#L594) |

<a id="routes-16"></a>

## 16 · 客户端授权服务管理

[PolicyService.getResource](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L96) 对同一段路径先查类型工厂，再按策略 ID 查对象。
表中用 `{type}` 和 `{policy-id}` 表示这两种含义；[PermissionService](../services/src/main/java/org/keycloak/authorization/admin/PermissionService.java) 与 [PolicyTypeService](../services/src/main/java/org/keycloak/authorization/admin/PolicyTypeService.java) 都继承策略路由。
类型层只展开一次，不递归重复类型，`/{type}/provider` 返回何种资源依赖具体策略工厂。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET / PUT | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server` | [ResourceServerService.findById](../services/src/main/java/org/keycloak/authorization/admin/ResourceServerService.java#L118) · [ResourceServerService.update](../services/src/main/java/org/keycloak/authorization/admin/ResourceServerService.java#L95) |
| POST | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/import` | [ResourceServerService.importSettings](../services/src/main/java/org/keycloak/authorization/admin/ResourceServerService.java#L136) |
| GET / POST | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission` | [PolicyService.findAll](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L210) · [PolicyService.create](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L126) |
| POST | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/evaluate` | [PolicyEvaluationService.evaluate](../services/src/main/java/org/keycloak/authorization/admin/PolicyEvaluationService.java#L121) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/providers` | [PolicyService.findPolicyProviders](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L324) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/search` | [PolicyService.findByName](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L180) |
| GET / PUT / DELETE | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/{policy-id}` | [PolicyResourceService.findById](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L136) · [PolicyResourceService.update](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L82) · [PolicyResourceService.delete](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L106) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/{policy-id}/associatedPolicies` | [PolicyResourceService.getAssociatedPolicies](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L235) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/{policy-id}/dependentPolicies` | [PolicyResourceService.getDependentPolicies](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L160) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/{policy-id}/resources` | [PolicyResourceService.getResources](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L209) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/{policy-id}/scopes` | [PolicyResourceService.getScopes](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L186) |
| GET / POST | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/{type}` | [PolicyService.findAll](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L210) · [PolicyService.create](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L126) |
| POST | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/{type}/evaluate` | [PolicyEvaluationService.evaluate](../services/src/main/java/org/keycloak/authorization/admin/PolicyEvaluationService.java#L121) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/{type}/providers` | [PolicyService.findPolicyProviders](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L324) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/{type}/search` | [PolicyService.findByName](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L180) |
| GET / PUT / DELETE | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/{type}/{policy-id}` | [PolicyResourceService.findById](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L136) · [PolicyResourceService.update](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L82) · [PolicyResourceService.delete](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L106) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/{type}/{policy-id}/associatedPolicies` | [PolicyResourceService.getAssociatedPolicies](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L235) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/{type}/{policy-id}/dependentPolicies` | [PolicyResourceService.getDependentPolicies](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L160) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/{type}/{policy-id}/resources` | [PolicyResourceService.getResources](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L209) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/{type}/{policy-id}/scopes` | [PolicyResourceService.getScopes](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L186) |
| GET / POST | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy` | [PolicyService.findAll](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L210) · [PolicyService.create](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L126) |
| POST | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/evaluate` | [PolicyEvaluationService.evaluate](../services/src/main/java/org/keycloak/authorization/admin/PolicyEvaluationService.java#L121) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/providers` | [PolicyService.findPolicyProviders](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L324) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/search` | [PolicyService.findByName](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L180) |
| GET / PUT / DELETE | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/{policy-id}` | [PolicyResourceService.findById](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L136) · [PolicyResourceService.update](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L82) · [PolicyResourceService.delete](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L106) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/{policy-id}/associatedPolicies` | [PolicyResourceService.getAssociatedPolicies](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L235) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/{policy-id}/dependentPolicies` | [PolicyResourceService.getDependentPolicies](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L160) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/{policy-id}/resources` | [PolicyResourceService.getResources](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L209) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/{policy-id}/scopes` | [PolicyResourceService.getScopes](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L186) |
| GET / POST | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/{type}` | [PolicyService.findAll](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L210) · [PolicyService.create](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L126) |
| POST | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/{type}/evaluate` | [PolicyEvaluationService.evaluate](../services/src/main/java/org/keycloak/authorization/admin/PolicyEvaluationService.java#L121) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/{type}/providers` | [PolicyService.findPolicyProviders](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L324) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/{type}/search` | [PolicyService.findByName](../services/src/main/java/org/keycloak/authorization/admin/PolicyService.java#L180) |
| GET / PUT / DELETE | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/{type}/{policy-id}` | [PolicyResourceService.findById](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L136) · [PolicyResourceService.update](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L82) · [PolicyResourceService.delete](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L106) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/{type}/{policy-id}/associatedPolicies` | [PolicyResourceService.getAssociatedPolicies](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L235) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/{type}/{policy-id}/dependentPolicies` | [PolicyResourceService.getDependentPolicies](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L160) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/{type}/{policy-id}/resources` | [PolicyResourceService.getResources](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L209) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/policy/{type}/{policy-id}/scopes` | [PolicyResourceService.getScopes](../services/src/main/java/org/keycloak/authorization/admin/PolicyResourceService.java#L186) |
| GET / POST | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/resource` | [ResourceSetService.find](../services/src/main/java/org/keycloak/authorization/admin/ResourceSetService.java#L398) · [ResourceSetService.createPost](../services/src/main/java/org/keycloak/authorization/admin/ResourceSetService.java#L116) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/resource/search` | [ResourceSetService.find](../services/src/main/java/org/keycloak/authorization/admin/ResourceSetService.java#L374) |
| GET / PUT / DELETE | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/resource/{resource-id}` | [ResourceSetService.findById](../services/src/main/java/org/keycloak/authorization/admin/ResourceSetService.java#L222) · [ResourceSetService.update](../services/src/main/java/org/keycloak/authorization/admin/ResourceSetService.java#L166) · [ResourceSetService.delete](../services/src/main/java/org/keycloak/authorization/admin/ResourceSetService.java#L196) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/resource/{resource-id}/attributes` | [ResourceSetService.getAttributes](../services/src/main/java/org/keycloak/authorization/admin/ResourceSetService.java#L350) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/resource/{resource-id}/permissions` | [ResourceSetService.getPermissions](../services/src/main/java/org/keycloak/authorization/admin/ResourceSetService.java#L292) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/resource/{resource-id}/scopes` | [ResourceSetService.getScopes](../services/src/main/java/org/keycloak/authorization/admin/ResourceSetService.java#L242) |
| GET / POST | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/scope` | [ScopeService.findAll](../services/src/main/java/org/keycloak/authorization/admin/ScopeService.java#L283) · [ScopeService.create](../services/src/main/java/org/keycloak/authorization/admin/ScopeService.java#L94) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/scope/search` | [ScopeService.find](../services/src/main/java/org/keycloak/authorization/admin/ScopeService.java#L263) |
| GET / PUT / DELETE | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/scope/{scope-id}` | [ScopeService.findById](../services/src/main/java/org/keycloak/authorization/admin/ScopeService.java#L177) · [ScopeService.update](../services/src/main/java/org/keycloak/authorization/admin/ScopeService.java#L110) · [ScopeService.delete](../services/src/main/java/org/keycloak/authorization/admin/ScopeService.java#L130) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/scope/{scope-id}/permissions` | [ScopeService.getPermissions](../services/src/main/java/org/keycloak/authorization/admin/ScopeService.java#L229) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/scope/{scope-id}/resources` | [ScopeService.getResources](../services/src/main/java/org/keycloak/authorization/admin/ScopeService.java#L199) |
| GET | `/admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/settings` | [ResourceServerService.exportSettings](../services/src/main/java/org/keycloak/authorization/admin/ResourceServerService.java#L126) |

<a id="routes-17"></a>

## 17 · 客户端作用域及兼容路径

已弃用的 `client-templates` 与推荐的 `client-scopes` 都由 [RealmAdminResource](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L221) 返回同一资源类型，保留两个入口以便反查旧调用。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET / POST | `/admin/realms/{realm}/client-scopes` | [ClientScopesResource.getClientScopes](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopesResource.java#L102) · [ClientScopesResource.createClientScope](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopesResource.java#L128) |
| GET / PUT / DELETE | `/admin/realms/{realm}/client-scopes/{client-scope-id}` | [ClientScopeResource.getClientScope](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopeResource.java#L177) · [ClientScopeResource.update](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopeResource.java#L128) · [ClientScopeResource.deleteClientScope](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopeResource.java#L196) |
| POST | `/admin/realms/{realm}/client-scopes/{client-scope-id}/protocol-mappers/add-models` | [ProtocolMappersResource.createMapper](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L180) |
| GET / POST | `/admin/realms/{realm}/client-scopes/{client-scope-id}/protocol-mappers/models` | [ProtocolMappersResource.getMappers](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L215) · [ProtocolMappersResource.createMapper](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L149) |
| GET / PUT / DELETE | `/admin/realms/{realm}/client-scopes/{client-scope-id}/protocol-mappers/models/{id}` | [ProtocolMappersResource.getMapperById](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L235) · [ProtocolMappersResource.update](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L269) · [ProtocolMappersResource.delete](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L310) |
| GET | `/admin/realms/{realm}/client-scopes/{client-scope-id}/protocol-mappers/protocol/{protocol}` | [ProtocolMappersResource.getMappersPerProtocol](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L126) |
| GET | `/admin/realms/{realm}/client-scopes/{client-scope-id}/scope-mappings` | [ScopeMappedResource.getScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L105) |
| GET / POST / DELETE | `/admin/realms/{realm}/client-scopes/{client-scope-id}/scope-mappings/clients/{client}` | [ScopeMappedClientResource.getClientScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedClientResource.java#L97) · [ScopeMappedClientResource.addClientScopeMapping](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedClientResource.java#L161) · [ScopeMappedClientResource.deleteClientScopeMapping](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedClientResource.java#L185) |
| GET | `/admin/realms/{realm}/client-scopes/{client-scope-id}/scope-mappings/clients/{client}/available` | [ScopeMappedClientResource.getAvailableClientScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedClientResource.java#L118) |
| GET | `/admin/realms/{realm}/client-scopes/{client-scope-id}/scope-mappings/clients/{client}/composite` | [ScopeMappedClientResource.getCompositeClientScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedClientResource.java#L142) |
| GET / POST / DELETE | `/admin/realms/{realm}/client-scopes/{client-scope-id}/scope-mappings/realm` | [ScopeMappedResource.getRealmScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L144) · [ScopeMappedResource.addRealmScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L222) · [ScopeMappedResource.deleteRealmScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L251) |
| GET | `/admin/realms/{realm}/client-scopes/{client-scope-id}/scope-mappings/realm/available` | [ScopeMappedResource.getAvailableRealmScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L167) |
| GET | `/admin/realms/{realm}/client-scopes/{client-scope-id}/scope-mappings/realm/composite` | [ScopeMappedResource.getCompositeRealmScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L198) |
| GET / POST | `/admin/realms/{realm}/client-templates` | [ClientScopesResource.getClientScopes](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopesResource.java#L102) · [ClientScopesResource.createClientScope](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopesResource.java#L128) |
| GET / PUT / DELETE | `/admin/realms/{realm}/client-templates/{client-scope-id}` | [ClientScopeResource.getClientScope](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopeResource.java#L177) · [ClientScopeResource.update](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopeResource.java#L128) · [ClientScopeResource.deleteClientScope](../services/src/main/java/org/keycloak/services/resources/admin/ClientScopeResource.java#L196) |
| POST | `/admin/realms/{realm}/client-templates/{client-scope-id}/protocol-mappers/add-models` | [ProtocolMappersResource.createMapper](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L180) |
| GET / POST | `/admin/realms/{realm}/client-templates/{client-scope-id}/protocol-mappers/models` | [ProtocolMappersResource.getMappers](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L215) · [ProtocolMappersResource.createMapper](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L149) |
| GET / PUT / DELETE | `/admin/realms/{realm}/client-templates/{client-scope-id}/protocol-mappers/models/{id}` | [ProtocolMappersResource.getMapperById](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L235) · [ProtocolMappersResource.update](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L269) · [ProtocolMappersResource.delete](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L310) |
| GET | `/admin/realms/{realm}/client-templates/{client-scope-id}/protocol-mappers/protocol/{protocol}` | [ProtocolMappersResource.getMappersPerProtocol](../services/src/main/java/org/keycloak/services/resources/admin/ProtocolMappersResource.java#L126) |
| GET | `/admin/realms/{realm}/client-templates/{client-scope-id}/scope-mappings` | [ScopeMappedResource.getScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L105) |
| GET / POST / DELETE | `/admin/realms/{realm}/client-templates/{client-scope-id}/scope-mappings/clients/{client}` | [ScopeMappedClientResource.getClientScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedClientResource.java#L97) · [ScopeMappedClientResource.addClientScopeMapping](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedClientResource.java#L161) · [ScopeMappedClientResource.deleteClientScopeMapping](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedClientResource.java#L185) |
| GET | `/admin/realms/{realm}/client-templates/{client-scope-id}/scope-mappings/clients/{client}/available` | [ScopeMappedClientResource.getAvailableClientScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedClientResource.java#L118) |
| GET | `/admin/realms/{realm}/client-templates/{client-scope-id}/scope-mappings/clients/{client}/composite` | [ScopeMappedClientResource.getCompositeClientScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedClientResource.java#L142) |
| GET / POST / DELETE | `/admin/realms/{realm}/client-templates/{client-scope-id}/scope-mappings/realm` | [ScopeMappedResource.getRealmScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L144) · [ScopeMappedResource.addRealmScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L222) · [ScopeMappedResource.deleteRealmScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L251) |
| GET | `/admin/realms/{realm}/client-templates/{client-scope-id}/scope-mappings/realm/available` | [ScopeMappedResource.getAvailableRealmScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L167) |
| GET | `/admin/realms/{realm}/client-templates/{client-scope-id}/scope-mappings/realm/composite` | [ScopeMappedResource.getCompositeRealmScopeMappings](../services/src/main/java/org/keycloak/services/resources/admin/ScopeMappedResource.java#L198) |
| GET | `/admin/realms/{realm}/default-default-client-scopes` | [RealmAdminResource.getDefaultDefaultClientScopes](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L259) |
| PUT / DELETE | `/admin/realms/{realm}/default-default-client-scopes/{clientScopeId}` | [RealmAdminResource.addDefaultDefaultClientScope](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L285) · [RealmAdminResource.removeDefaultDefaultClientScope](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L322) |
| GET | `/admin/realms/{realm}/default-optional-client-scopes` | [RealmAdminResource.getDefaultOptionalClientScopes](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L350) |
| PUT / DELETE | `/admin/realms/{realm}/default-optional-client-scopes/{clientScopeId}` | [RealmAdminResource.addDefaultOptionalClientScope](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L364) · [RealmAdminResource.removeDefaultOptionalClientScope](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L378) |

<a id="routes-18"></a>

## 18 · 客户端策略、类型和初始访问令牌

这里管理注册与策略配置，和应用自己调用的动态注册协议入口不同。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| POST | `/admin/realms/{realm}/client-description-converter` | [RealmAdminResource.convertClientDescription](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L180) |
| GET / PUT | `/admin/realms/{realm}/client-policies/policies` | [ClientPoliciesResource.getPolicies](../services/src/main/java/org/keycloak/services/resources/admin/ClientPoliciesResource.java#L70) · [ClientPoliciesResource.updatePolicies](../services/src/main/java/org/keycloak/services/resources/admin/ClientPoliciesResource.java#L84) |
| GET / PUT | `/admin/realms/{realm}/client-policies/profiles` | [ClientProfilesResource.getProfiles](../services/src/main/java/org/keycloak/services/resources/admin/ClientProfilesResource.java#L70) · [ClientProfilesResource.updateProfiles](../services/src/main/java/org/keycloak/services/resources/admin/ClientProfilesResource.java#L84) |
| GET | `/admin/realms/{realm}/client-registration-policy/providers` | [ClientRegistrationPolicyResource.getProviders](../services/src/main/java/org/keycloak/services/resources/admin/ClientRegistrationPolicyResource.java#L78) |
| GET | `/admin/realms/{realm}/client-session-stats` | [RealmAdminResource.getClientSessionStats](../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L797) |
| GET / PUT | `/admin/realms/{realm}/client-types` | [ClientTypesResource.getClientTypes](../services/src/main/java/org/keycloak/services/resources/admin/ClientTypesResource.java#L69) · [ClientTypesResource.updateClientTypes](../services/src/main/java/org/keycloak/services/resources/admin/ClientTypesResource.java#L87) |
| GET / POST | `/admin/realms/{realm}/clients-initial-access` | [ClientInitialAccessResource.list](../services/src/main/java/org/keycloak/services/resources/admin/ClientInitialAccessResource.java#L117) · [ClientInitialAccessResource.create](../services/src/main/java/org/keycloak/services/resources/admin/ClientInitialAccessResource.java#L84) |
| DELETE | `/admin/realms/{realm}/clients-initial-access/{id}` | [ClientInitialAccessResource.delete](../services/src/main/java/org/keycloak/services/resources/admin/ClientInitialAccessResource.java#L127) |

<a id="routes-19"></a>

## 19 · 认证流程、执行项与必需动作

这里修改 Realm 的认证定义，实际用户提交凭据走 `login-actions`。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET | `/admin/realms/{realm}/authentication/authenticator-providers` | [AuthenticationManagementResource.getAuthenticatorProviders](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L152) |
| GET | `/admin/realms/{realm}/authentication/client-authenticator-providers` | [AuthenticationManagementResource.getClientAuthenticatorProviders](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L170) |
| POST | `/admin/realms/{realm}/authentication/config` | [AuthenticationManagementResource.createAuthenticatorConfig](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1602) |
| GET | `/admin/realms/{realm}/authentication/config-description/{providerId}` | [AuthenticationManagementResource.getAuthenticatorConfigDescription](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1530) |
| GET / PUT / DELETE | `/admin/realms/{realm}/authentication/config/{id}` | [AuthenticationManagementResource.getAuthenticatorConfig](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1631) · [AuthenticationManagementResource.updateAuthenticatorConfig](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1684) · [AuthenticationManagementResource.removeAuthenticatorConfig](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1652) |
| POST | `/admin/realms/{realm}/authentication/executions` | [AuthenticationManagementResource.addExecution](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L904) |
| GET / DELETE | `/admin/realms/{realm}/authentication/executions/{executionId}` | [AuthenticationManagementResource.getExecution](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L878) · [AuthenticationManagementResource.removeExecution](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1035) |
| POST | `/admin/realms/{realm}/authentication/executions/{executionId}/config` | [AuthenticationManagementResource.newExecutionConfig](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1078) |
| GET | `/admin/realms/{realm}/authentication/executions/{executionId}/config/{id}` | [AuthenticationManagementResource.getAuthenticatorConfig](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1134) |
| POST | `/admin/realms/{realm}/authentication/executions/{executionId}/lower-priority` | [AuthenticationManagementResource.lowerPriority](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L992) |
| POST | `/admin/realms/{realm}/authentication/executions/{executionId}/raise-priority` | [AuthenticationManagementResource.raisePriority](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L949) |
| GET / POST | `/admin/realms/{realm}/authentication/flows` | [AuthenticationManagementResource.getFlows](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L229) · [AuthenticationManagementResource.createFlow](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L253) |
| POST | `/admin/realms/{realm}/authentication/flows/{flowAlias}/copy` | [AuthenticationManagementResource.copy](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L423) |
| GET / PUT | `/admin/realms/{realm}/authentication/flows/{flowAlias}/executions` | [AuthenticationManagementResource.getExecutions](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L679) · [AuthenticationManagementResource.updateExecutions](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L800) |
| POST | `/admin/realms/{realm}/authentication/flows/{flowAlias}/executions/execution` | [AuthenticationManagementResource.addExecutionToFlow](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L595) |
| POST | `/admin/realms/{realm}/authentication/flows/{flowAlias}/executions/flow` | [AuthenticationManagementResource.addExecutionFlow](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L529) |
| GET / PUT / DELETE | `/admin/realms/{realm}/authentication/flows/{id}` | [AuthenticationManagementResource.getFlow](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L294) · [AuthenticationManagementResource.updateFlow](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L322) · [AuthenticationManagementResource.deleteFlow](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L384) |
| GET | `/admin/realms/{realm}/authentication/form-action-providers` | [AuthenticationManagementResource.getFormActionProviders](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L210) |
| GET | `/admin/realms/{realm}/authentication/form-providers` | [AuthenticationManagementResource.getFormProviders](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L134) |
| GET | `/admin/realms/{realm}/authentication/per-client-config-description` | [AuthenticationManagementResource.getPerClientConfigDescription](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1571) |
| POST | `/admin/realms/{realm}/authentication/register-required-action` | [AuthenticationManagementResource.registerRequiredAction](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1186) |
| GET | `/admin/realms/{realm}/authentication/required-actions` | [AuthenticationManagementResource.getRequiredActions](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1227) |
| GET / PUT / DELETE | `/admin/realms/{realm}/authentication/required-actions/{alias}` | [AuthenticationManagementResource.getRequiredAction](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1256) · [AuthenticationManagementResource.updateRequiredAction](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1279) · [AuthenticationManagementResource.removeRequiredAction](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1309) |
| GET / PUT / DELETE | `/admin/realms/{realm}/authentication/required-actions/{alias}/config` | [AuthenticationManagementResource.getRequiredActionConfig](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1434) · [AuthenticationManagementResource.updateRequiredActionConfig](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1492) · [AuthenticationManagementResource.removeRequiredActionConfig](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1460) |
| GET | `/admin/realms/{realm}/authentication/required-actions/{alias}/config-description` | [AuthenticationManagementResource.getRequiredActionConfigDescription](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1405) |
| POST | `/admin/realms/{realm}/authentication/required-actions/{alias}/lower-priority` | [AuthenticationManagementResource.lowerRequiredActionPriority](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1368) |
| POST | `/admin/realms/{realm}/authentication/required-actions/{alias}/raise-priority` | [AuthenticationManagementResource.raiseRequiredActionPriority](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1332) |
| GET | `/admin/realms/{realm}/authentication/unregistered-required-actions` | [AuthenticationManagementResource.getUnregisteredRequiredActions](../services/src/main/java/org/keycloak/services/resources/admin/AuthenticationManagementResource.java#L1157) |

<a id="routes-20"></a>

## 20 · 身份提供商、组件、用户存储与 LDAP

LDAP 端点由联邦模块注册；`user-storage` 与缓存管理端点来自存储扩展，并非全部直接声明在 Realm 管理类中。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET / POST | `/admin/realms/{realm}/components` | [ComponentResource.getComponents](../services/src/main/java/org/keycloak/services/resources/admin/ComponentResource.java#L115) · [ComponentResource.create](../services/src/main/java/org/keycloak/services/resources/admin/ComponentResource.java#L150) |
| GET / PUT / DELETE | `/admin/realms/{realm}/components/{id}` | [ComponentResource.getComponent](../services/src/main/java/org/keycloak/services/resources/admin/ComponentResource.java#L174) · [ComponentResource.updateComponent](../services/src/main/java/org/keycloak/services/resources/admin/ComponentResource.java#L189) · [ComponentResource.removeComponent](../services/src/main/java/org/keycloak/services/resources/admin/ComponentResource.java#L229) |
| GET | `/admin/realms/{realm}/components/{id}/sub-component-types` | [ComponentResource.getSubcomponentConfig](../services/src/main/java/org/keycloak/services/resources/admin/ComponentResource.java#L271) |
| POST | `/admin/realms/{realm}/identity-provider/import-config` | [IdentityProvidersResource.importFrom](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProvidersResource.java#L139) 或 [IdentityProvidersResource.importFrom](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProvidersResource.java#L194) |
| GET / POST | `/admin/realms/{realm}/identity-provider/instances` | [IdentityProvidersResource.getIdentityProviders](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProvidersResource.java#L256) · [IdentityProvidersResource.create](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProvidersResource.java#L315) |
| GET / PUT / DELETE | `/admin/realms/{realm}/identity-provider/instances/{alias}` | [IdentityProviderResource.getIdentityProvider](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProviderResource.java#L119) · [IdentityProviderResource.update](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProviderResource.java#L175) · [IdentityProviderResource.delete](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProviderResource.java#L140) |
| GET | `/admin/realms/{realm}/identity-provider/instances/{alias}/export` | [IdentityProviderResource.export](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProviderResource.java#L313) |
| GET / PUT | `/admin/realms/{realm}/identity-provider/instances/{alias}/management/permissions` | [IdentityProviderResource.getManagementPermissions](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProviderResource.java#L533) · [IdentityProviderResource.setManagementPermissionsEnabled](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProviderResource.java#L570) |
| GET | `/admin/realms/{realm}/identity-provider/instances/{alias}/mapper-types` | [IdentityProviderResource.getMapperTypes](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProviderResource.java#L340) |
| GET / POST | `/admin/realms/{realm}/identity-provider/instances/{alias}/mappers` | [IdentityProviderResource.getMappers](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProviderResource.java#L375) · [IdentityProviderResource.addMapper](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProviderResource.java#L397) |
| GET / PUT / DELETE | `/admin/realms/{realm}/identity-provider/instances/{alias}/mappers/{id}` | [IdentityProviderResource.getMapperById](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProviderResource.java#L440) · [IdentityProviderResource.update](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProviderResource.java#L464) · [IdentityProviderResource.delete](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProviderResource.java#L507) |
| GET | `/admin/realms/{realm}/identity-provider/instances/{alias}/reload-keys` | [IdentityProviderResource.reloadKeys](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProviderResource.java#L593) |
| GET | `/admin/realms/{realm}/identity-provider/providers/{provider_id}` | [IdentityProvidersResource.getIdentityProviderFactory](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProvidersResource.java#L121) |
| POST | `/admin/realms/{realm}/identity-provider/upload-certificate` | [IdentityProvidersResource.uploadCertificate](../services/src/main/java/org/keycloak/services/resources/admin/IdentityProvidersResource.java#L160) |
| POST | `/admin/realms/{realm}/ldap-server-capabilities` | [LdapServerCapabilitiesResource.ldapServerCapabilities](../federation/ldap/src/main/java/org/keycloak/services/resources/admin/LdapServerCapabilitiesResource.java#L76) |
| POST | `/admin/realms/{realm}/testLDAPConnection` | [TestLdapConnectionResource.testLDAPConnection](../federation/ldap/src/main/java/org/keycloak/services/resources/admin/TestLdapConnectionResource.java#L66) 或 [TestLdapConnectionResource.testLDAPConnection](../federation/ldap/src/main/java/org/keycloak/services/resources/admin/TestLdapConnectionResource.java#L90) |
| GET | `/admin/realms/{realm}/user-storage/{id}/name` | [UserStorageProviderResource.getSimpleName](../model/storage-services/src/main/java/org/keycloak/services/resources/admin/UserStorageProviderResource.java#L104) |
| POST | `/admin/realms/{realm}/user-storage/{id}/remove-imported-users` | [UserStorageProviderResource.removeImportedUsers](../model/storage-services/src/main/java/org/keycloak/services/resources/admin/UserStorageProviderResource.java#L196) |
| POST | `/admin/realms/{realm}/user-storage/{id}/sync` | [UserStorageProviderResource.syncUsers](../model/storage-services/src/main/java/org/keycloak/services/resources/admin/UserStorageProviderResource.java#L135) |
| POST | `/admin/realms/{realm}/user-storage/{id}/unlink-users` | [UserStorageProviderResource.unlinkUsers](../model/storage-services/src/main/java/org/keycloak/services/resources/admin/UserStorageProviderResource.java#L219) |
| POST | `/admin/realms/{realm}/user-storage/{parentId}/mappers/{id}/sync` | [UserStorageProviderResource.syncMapperData](../model/storage-services/src/main/java/org/keycloak/services/resources/admin/UserStorageProviderResource.java#L244) |

<a id="routes-21"></a>

## 21 · 组织、成员、邀请与组织组

依赖组织特性、Realm 配置和管理权限，组织 ID 与组 ID 分别解析。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET / POST | `/admin/realms/{realm}/organizations` | [OrganizationsResource.search](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationsResource.java#L149) · [OrganizationsResource.create](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationsResource.java#L103) |
| GET | `/admin/realms/{realm}/organizations/count` | [OrganizationsResource.getOrganizationCount](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationsResource.java#L236) |
| GET | `/admin/realms/{realm}/organizations/members/{member-id}/organizations` | [OrganizationsResource.getOrganizations](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationsResource.java#L272) |
| GET / PUT / DELETE | `/admin/realms/{realm}/organizations/{org-id}` | [OrganizationResource.get](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationResource.java#L87) · [OrganizationResource.update](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationResource.java#L120) · [OrganizationResource.delete](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationResource.java#L99) |
| GET / POST | `/admin/realms/{realm}/organizations/{org-id}/groups` | [OrganizationGroupsResource.getGroups](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationGroupsResource.java#L188) · [OrganizationGroupsResource.addTopLevelGroup](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationGroupsResource.java#L103) |
| GET | `/admin/realms/{realm}/organizations/{org-id}/groups/group-by-path/{path:.*}` | [OrganizationGroupsResource.getGroupByPath](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationGroupsResource.java#L241) |
| GET / PUT / DELETE | `/admin/realms/{realm}/organizations/{org-id}/groups/{group-id}` | [OrganizationGroupResource.getGroup](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationGroupResource.java#L111) · [OrganizationGroupResource.updateGroup](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationGroupResource.java#L152) · [OrganizationGroupResource.deleteGroup](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationGroupResource.java#L135) |
| GET / POST | `/admin/realms/{realm}/organizations/{org-id}/groups/{group-id}/children` | [OrganizationGroupResource.getSubGroups](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationGroupResource.java#L214) · [OrganizationGroupResource.addSubGroup](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationGroupResource.java#L248) |
| GET | `/admin/realms/{realm}/organizations/{org-id}/groups/{group-id}/members` | [OrganizationGroupResource.getMembers](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationGroupResource.java#L338) |
| PUT / DELETE | `/admin/realms/{realm}/organizations/{org-id}/groups/{group-id}/members/{userId}` | [OrganizationGroupResource.joinGroup](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationGroupResource.java#L380) · [OrganizationGroupResource.leaveGroup](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationGroupResource.java#L426) |
| GET | `/admin/realms/{realm}/organizations/{org-id}/groups/{group-id}/role-mappings` | [RoleMapperResource.getRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L141) |
| GET / POST / DELETE | `/admin/realms/{realm}/organizations/{org-id}/groups/{group-id}/role-mappings/clients/{client-id}` | [ClientRoleMappingsResource.getClientRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L108) · [ClientRoleMappingsResource.addClientRoleMapping](../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L175) · [ClientRoleMappingsResource.deleteClientRoleMapping](../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L210) |
| GET | `/admin/realms/{realm}/organizations/{org-id}/groups/{group-id}/role-mappings/clients/{client-id}/available` | [ClientRoleMappingsResource.getAvailableClientRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L156) |
| GET | `/admin/realms/{realm}/organizations/{org-id}/groups/{group-id}/role-mappings/clients/{client-id}/composite` | [ClientRoleMappingsResource.getCompositeClientRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/ClientRoleMappingsResource.java#L129) |
| GET / POST / DELETE | `/admin/realms/{realm}/organizations/{org-id}/groups/{group-id}/role-mappings/realm` | [RoleMapperResource.getRealmRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L189) · [RoleMapperResource.addRealmRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L281) · [RoleMapperResource.deleteRealmRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L325) |
| GET | `/admin/realms/{realm}/organizations/{org-id}/groups/{group-id}/role-mappings/realm/available` | [RoleMapperResource.getAvailableRealmRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L255) |
| GET | `/admin/realms/{realm}/organizations/{org-id}/groups/{group-id}/role-mappings/realm/composite` | [RoleMapperResource.getCompositeRealmRoleMappings](../services/src/main/java/org/keycloak/services/resources/admin/RoleMapperResource.java#L216) |
| GET / POST | `/admin/realms/{realm}/organizations/{org-id}/identity-providers` | [OrganizationIdentityProvidersResource.getIdentityProviders](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationIdentityProvidersResource.java#L138) · [OrganizationIdentityProvidersResource.addIdentityProvider](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationIdentityProvidersResource.java#L103) |
| GET / PUT / DELETE | `/admin/realms/{realm}/organizations/{org-id}/identity-providers/{alias}` | [OrganizationIdentityProvidersResource.getIdentityProvider](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationIdentityProvidersResource.java#L157) · [OrganizationIdentityProvidersResource.updateIdentityProviderLink](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationIdentityProvidersResource.java#L228) · [OrganizationIdentityProvidersResource.delete](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationIdentityProvidersResource.java#L269) |
| GET | `/admin/realms/{realm}/organizations/{org-id}/identity-providers/{alias}/groups` | [OrganizationIdentityProvidersResource.getGroups](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationIdentityProvidersResource.java#L198) |
| GET | `/admin/realms/{realm}/organizations/{org-id}/invitations` | [OrganizationInvitationResource.getInvitations](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationInvitationResource.java#L355) |
| GET / DELETE | `/admin/realms/{realm}/organizations/{org-id}/invitations/{id}` | [OrganizationInvitationResource.getInvitation](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationInvitationResource.java#L403) · [OrganizationInvitationResource.deleteInvitation](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationInvitationResource.java#L419) |
| POST | `/admin/realms/{realm}/organizations/{org-id}/invitations/{id}/resend` | [OrganizationInvitationResource.resendInvitation](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationInvitationResource.java#L442) |
| GET / POST | `/admin/realms/{realm}/organizations/{org-id}/members` | [OrganizationMemberResource.search](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationMemberResource.java#L187) · [OrganizationMemberResource.addMember](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationMemberResource.java#L107) |
| GET | `/admin/realms/{realm}/organizations/{org-id}/members/count` | [OrganizationMemberResource.count](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationMemberResource.java#L413) |
| POST | `/admin/realms/{realm}/organizations/{org-id}/members/invite-existing-user` | [OrganizationMemberResource.inviteExistingUser](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationMemberResource.java#L168) |
| POST | `/admin/realms/{realm}/organizations/{org-id}/members/invite-user` | [OrganizationMemberResource.inviteUser](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationMemberResource.java#L147) |
| GET / DELETE | `/admin/realms/{realm}/organizations/{org-id}/members/{member-id}` | [OrganizationMemberResource.get](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationMemberResource.java#L234) · [OrganizationMemberResource.delete](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationMemberResource.java#L301) |
| GET | `/admin/realms/{realm}/organizations/{org-id}/members/{member-id}/groups` | [OrganizationMemberResource.groupMemberships](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationMemberResource.java#L382) |
| PUT | `/admin/realms/{realm}/organizations/{org-id}/members/{member-id}/membership-type` | [OrganizationMemberResource.updateMembershipType](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationMemberResource.java#L255) |
| GET | `/admin/realms/{realm}/organizations/{org-id}/members/{member-id}/organizations` | [OrganizationMemberResource.getOrganizations](../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationMemberResource.java#L343) |

<a id="routes-22"></a>

## 22 · 工作流

工作流对资源执行计划与动作，区别于登录时执行的认证流程。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET / POST | `/admin/realms/{realm}/workflows` | [WorkflowsResource.list](../services/src/main/java/org/keycloak/workflow/admin/resource/WorkflowsResource.java#L130) · [WorkflowsResource.create](../services/src/main/java/org/keycloak/workflow/admin/resource/WorkflowsResource.java#L76) |
| POST | `/admin/realms/{realm}/workflows/migrate` | [WorkflowsResource.migrate](../services/src/main/java/org/keycloak/workflow/admin/resource/WorkflowsResource.java#L175) |
| GET | `/admin/realms/{realm}/workflows/scheduled/{resource-id}` | [WorkflowsResource.getScheduledWorkflows](../services/src/main/java/org/keycloak/workflow/admin/resource/WorkflowsResource.java#L157) |
| GET / PUT / DELETE | `/admin/realms/{realm}/workflows/{id}` | [WorkflowResource.toRepresentation](../services/src/main/java/org/keycloak/workflow/admin/resource/WorkflowResource.java#L123) · [WorkflowResource.update](../services/src/main/java/org/keycloak/workflow/admin/resource/WorkflowResource.java#L91) · [WorkflowResource.delete](../services/src/main/java/org/keycloak/workflow/admin/resource/WorkflowResource.java#L66) |
| POST | `/admin/realms/{realm}/workflows/{id}/activate/{type}/{resourceId}` | [WorkflowResource.activate](../services/src/main/java/org/keycloak/workflow/admin/resource/WorkflowResource.java#L157) |
| POST | `/admin/realms/{realm}/workflows/{id}/deactivate/{type}/{resourceId}` | [WorkflowResource.deactivate](../services/src/main/java/org/keycloak/workflow/admin/resource/WorkflowResource.java#L211) |

<a id="routes-23"></a>

## 23 · 管理控制台 UI 扩展

由 [AdminExtProvider](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AdminExtProvider.java) 以 `ui-ext` 挂载，属于控制台使用的接口，不能替代稳定管理 API。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| PUT | `/admin/realms/{realm}/ui-ext` | [UIRealmResource.updateRealm](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/UIRealmResource.java#L71) |
| GET | `/admin/realms/{realm}/ui-ext/authentication-management/flows` | [AuthenticationManagementResource.listIdentityProviders](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AuthenticationManagementResource.java#L69) |
| GET | `/admin/realms/{realm}/ui-ext/authentication-management/required-actions` | [AuthenticationManagementResource.getRequiredActions](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AuthenticationManagementResource.java#L138) |
| GET | `/admin/realms/{realm}/ui-ext/authentication-management/{type}/{id}` | [AuthenticationManagementResource.listUsed](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AuthenticationManagementResource.java#L98) |
| GET | `/admin/realms/{realm}/ui-ext/available-event-listeners` | [AvailableEventListenersResource.listAvailableEventListeners](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AvailableEventListenersResource.java#L67) |
| GET | `/admin/realms/{realm}/ui-ext/available-roles/clientScopes/{id}` | [AvailableRoleMappingResource.listAvailableClientScopeRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AvailableRoleMappingResource.java#L71) |
| GET | `/admin/realms/{realm}/ui-ext/available-roles/clients/{id}` | [AvailableRoleMappingResource.listAvailableClientRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AvailableRoleMappingResource.java#L110) |
| GET | `/admin/realms/{realm}/ui-ext/available-roles/groups/{id}` | [AvailableRoleMappingResource.listAvailableGroupRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AvailableRoleMappingResource.java#L149) |
| GET | `/admin/realms/{realm}/ui-ext/available-roles/roles/{id}` | [AvailableRoleMappingResource.listAvailableRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AvailableRoleMappingResource.java#L231) |
| GET | `/admin/realms/{realm}/ui-ext/available-roles/users/{id}` | [AvailableRoleMappingResource.listAvailableUserRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AvailableRoleMappingResource.java#L188) |
| GET | `/admin/realms/{realm}/ui-ext/brute-force-user` | [BruteForceUsersResource.searchUser](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/BruteForceUsersResource.java#L69) |
| GET | `/admin/realms/{realm}/ui-ext/effective-roles-all/clientScopes/{id}` | [AllEffectiveRoleMappingResource.listAllEffectiveClientScopeRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AllEffectiveRoleMappingResource.java#L58) |
| GET | `/admin/realms/{realm}/ui-ext/effective-roles-all/clients/{id}` | [AllEffectiveRoleMappingResource.listAllEffectiveClientsRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AllEffectiveRoleMappingResource.java#L87) |
| GET | `/admin/realms/{realm}/ui-ext/effective-roles-all/groups/{id}` | [AllEffectiveRoleMappingResource.listAllEffectiveGroupsRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AllEffectiveRoleMappingResource.java#L117) |
| GET | `/admin/realms/{realm}/ui-ext/effective-roles-all/roles/{id}` | [AllEffectiveRoleMappingResource.listAllEffectiveRealmRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AllEffectiveRoleMappingResource.java#L181) |
| GET | `/admin/realms/{realm}/ui-ext/effective-roles-all/users/{id}` | [AllEffectiveRoleMappingResource.listAllEffectiveUsersRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/AllEffectiveRoleMappingResource.java#L147) |
| GET | `/admin/realms/{realm}/ui-ext/effective-roles/clientScopes/{id}` | [EffectiveRoleMappingResource.listCompositeClientScopeRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/EffectiveRoleMappingResource.java#L58) |
| GET | `/admin/realms/{realm}/ui-ext/effective-roles/clients/{id}` | [EffectiveRoleMappingResource.listCompositeClientsRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/EffectiveRoleMappingResource.java#L87) |
| GET | `/admin/realms/{realm}/ui-ext/effective-roles/groups/{id}` | [EffectiveRoleMappingResource.listCompositeGroupsRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/EffectiveRoleMappingResource.java#L117) |
| GET | `/admin/realms/{realm}/ui-ext/effective-roles/roles/{id}` | [EffectiveRoleMappingResource.listCompositeRealmRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/EffectiveRoleMappingResource.java#L181) |
| GET | `/admin/realms/{realm}/ui-ext/effective-roles/users/{id}` | [EffectiveRoleMappingResource.listCompositeUsersRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/EffectiveRoleMappingResource.java#L147) |
| GET | `/admin/realms/{realm}/ui-ext/info` | [UIRealmResource.getInfo](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/UIRealmResource.java#L87) |
| GET | `/admin/realms/{realm}/ui-ext/realms/names` | [UIRealmsResource.getRealms](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/UIRealmsResource.java#L55) |
| POST | `/admin/realms/{realm}/ui-ext/role-mapping-delete/clientScopes/{id}` | [RoleMappingDeleteResource.deleteClientScopeRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/RoleMappingDeleteResource.java#L96) |
| POST | `/admin/realms/{realm}/ui-ext/role-mapping-delete/clients/{id}` | [RoleMappingDeleteResource.deleteClientRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/RoleMappingDeleteResource.java#L115) |
| POST | `/admin/realms/{realm}/ui-ext/role-mapping-delete/groups/{id}` | [RoleMappingDeleteResource.deleteGroupRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/RoleMappingDeleteResource.java#L57) |
| POST | `/admin/realms/{realm}/ui-ext/role-mapping-delete/roles/{id}` | [RoleMappingDeleteResource.deleteCompositeRoles](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/RoleMappingDeleteResource.java#L134) |
| POST | `/admin/realms/{realm}/ui-ext/role-mapping-delete/users/{id}` | [RoleMappingDeleteResource.deleteUserRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/RoleMappingDeleteResource.java#L76) |
| GET | `/admin/realms/{realm}/ui-ext/role-mappings/roles/{id}` | [RoleCompositeResource.getCompositeRoleMappings](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/RoleCompositeResource.java#L56) |
| GET | `/admin/realms/{realm}/ui-ext/sessions` | [SessionsResource.realmSessions](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/SessionsResource.java#L65) |
| GET | `/admin/realms/{realm}/ui-ext/sessions/client` | [SessionsResource.clientSessions](../rest/admin-ui-ext/src/main/java/org/keycloak/admin/ui/rest/SessionsResource.java#L98) |

<a id="routes-24"></a>

## 24 · 共享信号管理

管理端 `/admin/realms/{realm}/ssf` 与接收方使用的 `/realms/{realm}/ssf/transmitter` 是不同入口。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| DELETE | `/admin/realms/{realm}/ssf/clients/{clientId}/events` | [SsfAdminResource.deleteClientEvents](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L1557) |
| POST | `/admin/realms/{realm}/ssf/clients/{clientId}/events/emit` | [SsfAdminResource.emitEvent](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L985) |
| DELETE | `/admin/realms/{realm}/ssf/clients/{clientId}/events/queued` | [SsfAdminResource.deleteClientQueuedEvents](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L1655) |
| GET | `/admin/realms/{realm}/ssf/clients/{clientId}/events/stats` | [SsfAdminResource.getClientEventStats](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L1513) |
| GET | `/admin/realms/{realm}/ssf/clients/{clientId}/pending-events/{jti}` | [SsfAdminResource.getPendingEvent](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L1284) |
| GET / POST / PATCH / DELETE | `/admin/realms/{realm}/ssf/clients/{clientId}/stream` | [SsfAdminResource.getClientStream](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L304) · [SsfAdminResource.createClientStream](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L364) · [SsfAdminResource.updateClientStream](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L623) · [SsfAdminResource.deleteClientStream](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L666) |
| POST | `/admin/realms/{realm}/ssf/clients/{clientId}/stream/status` | [SsfAdminResource.updateClientStreamStatus](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L551) |
| POST | `/admin/realms/{realm}/ssf/clients/{clientId}/stream/verify` | [SsfAdminResource.verifyClientStream](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L475) |
| POST | `/admin/realms/{realm}/ssf/clients/{clientId}/subjects/add` | [SsfAdminResource.addSubject](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L721) |
| POST | `/admin/realms/{realm}/ssf/clients/{clientId}/subjects/check` | [SsfAdminResource.checkSubject](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L889) |
| POST | `/admin/realms/{realm}/ssf/clients/{clientId}/subjects/ignore` | [SsfAdminResource.ignoreSubject](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L827) |
| POST | `/admin/realms/{realm}/ssf/clients/{clientId}/subjects/remove` | [SsfAdminResource.removeSubject](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L775) |
| GET | `/admin/realms/{realm}/ssf/config` | [SsfAdminResource.getConfig](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L257) |
| DELETE | `/admin/realms/{realm}/ssf/events` | [SsfAdminResource.deleteEvents](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L1372) |
| DELETE | `/admin/realms/{realm}/ssf/events/queued` | [SsfAdminResource.deleteQueuedEvents](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L1469) |
| GET | `/admin/realms/{realm}/ssf/events/stats` | [SsfAdminResource.getEventStats](../ssf/services/src/main/java/org/keycloak/ssf/services/admin/SsfAdminResource.java#L1333) |

<a id="routes-25"></a>

## 25 · 管理 API V2

`CLIENT_ADMIN_API_V2` 为预览特性，当前从 [AdminRootV2](../rest/admin-v2/api/src/main/java/org/keycloak/admin/api/AdminRootV2.java) 挂载客户端资源。
[JS 管理客户端的 OpenAPI 快照](../js/libs/keycloak-admin-client/openapi.json) 只包含这里的两个客户端路径，不能据此统计全站接口。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET / POST | `/admin/api/{realmName}/clients/v2` | [ClientsApi.getClients](../rest/admin-v2/api/src/main/java/org/keycloak/admin/api/client/ClientsApi.java#L45) · [ClientsApi.createClient](../rest/admin-v2/api/src/main/java/org/keycloak/admin/api/client/ClientsApi.java#L58) |
| GET / PUT / PATCH / DELETE | `/admin/api/{realmName}/clients/v2/{id}` | [ClientApi.getClient](../rest/admin-v2/api/src/main/java/org/keycloak/admin/api/client/ClientApi.java#L37) · [ClientApi.createOrUpdateClient](../rest/admin-v2/api/src/main/java/org/keycloak/admin/api/client/ClientApi.java#L47) · [ClientApi.patchClient](../rest/admin-v2/api/src/main/java/org/keycloak/admin/api/client/ClientApi.java#L69) · [ClientApi.deleteClient](../rest/admin-v2/api/src/main/java/org/keycloak/admin/api/client/ClientApi.java#L77) |
| OPTIONS | `/admin/api/{realmName}/{any:.*}` | [AdminRootV2.preFlight](../rest/admin-v2/api/src/main/java/org/keycloak/admin/api/AdminRootV2.java#L20) |

<a id="routes-26"></a>

## 26 · 附录：共享子资源推导出的路径

`auth`、`registrations`、`forgot-credentials` 都返回 [AuthorizationEndpoint](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L131)，其 `device` 子资源还声明了 `status`。
以下是静态拼接结果，不是发现文档承诺的接入地址，未验证运行时是否接受；请使用第 02 节列出的设备授权地址。

| 方法 | 完整路径模板 | 处理器（按左侧顺序） |
| --- | --- | --- |
| GET | `/realms/{realm}/protocol/openid-connect/auth/device/status` | [DeviceEndpoint.status](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L299) |
| GET / POST / OPTIONS | `/realms/{realm}/protocol/openid-connect/forgot-credentials/device` | [DeviceEndpoint.verifyUserCode](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L237) · [DeviceEndpoint.handleDeviceRequest](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L123) 或 [DeviceEndpoint.verifyUserCode](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L285) · [DeviceEndpoint.preflight](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L223) |
| GET | `/realms/{realm}/protocol/openid-connect/forgot-credentials/device/status` | [DeviceEndpoint.status](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L299) |
| GET / POST / OPTIONS | `/realms/{realm}/protocol/openid-connect/registrations/device` | [DeviceEndpoint.verifyUserCode](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L237) · [DeviceEndpoint.handleDeviceRequest](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L123) 或 [DeviceEndpoint.verifyUserCode](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L285) · [DeviceEndpoint.preflight](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L223) |
| GET | `/realms/{realm}/protocol/openid-connect/registrations/device/status` | [DeviceEndpoint.status](../services/src/main/java/org/keycloak/protocol/oidc/grants/device/endpoints/DeviceEndpoint.java#L299) |
