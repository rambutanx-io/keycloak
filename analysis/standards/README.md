# Keycloak 功能、规范与实现对照

[返回源码阅读指南](../README.md) · [仓库规范清单](../../docs/guides/securing-apps/specifications.adoc) · [特性定义](../../common/src/main/java/org/keycloak/common/Profile.java) · [OpenID 一致性测试](../../tests/conformance/README.md)

这里按**一份规范一篇文档**组织，共 93 篇，覆盖当前仓库清单的 **52 项**，另外补充 41 项能定位到源码的协议、行业配置和平台集成。
如果已经知道要研究的标准，可以从[标准与规范反查应用流程](../application-flows/README.md#by-standard)，按图中的步骤号找到 HTTP 请求、Java 入口和适用条款。
基线为 `f6404f22b0` 的 Keycloak 实现，行号用于定位该快照，后续版本优先按类名和方法名搜索。
每篇先解释用户可见的功能，再按顺序列出入口、处理方法、输出或状态变化，最后给出实现边界和可核对的测试。

## 第一次读：从一次应用登录出发

一次授权码登录会同时使用多份规范，通常不会有一个同名 Java 类负责整份标准。
以下按请求先后顺序列出常见的参数和操作，从任意一行都可以跳到相关实现。

| 看到什么 | 应该翻哪一篇 | 在源码中观察什么 |
| --- | --- | --- |
| 不知道登录和换码的端点地址 | [OIDC Discovery](oidc-discovery.md) 或 [RFC 8414](rfc-8414.md) | 两种 `.well-known` 路径与同一个 Realm 的 `issuer` |
| `response_type=code` | [OAuth 2.0](rfc-6749.md) | 浏览器收到授权码，应用后端再换取访问令牌 |
| `scope=openid`、`nonce` | [OIDC Core](oidc-core.md) | `id_token` 如何表达用户身份以及与请求的关联 |
| `code_challenge` | [PKCE](rfc-7636.md) | 授权参数如何保存到换码阶段，与 `code_verifier` 核对 |
| `request`、`request_uri`、`response_mode=*.jwt` | [JAR](rfc-9101.md)、[PAR](rfc-9126.md)、[JARM](jarm.md) | 分别追请求封装、推送引用和响应封装，`request_uri` 不一定来自 PAR |
| `access_token` 形如 JWT，头中有 `kid` | [JWT](rfc-7519.md)、[JWS](rfc-7515.md)、[JWK](rfc-7517.md) | 声明、签名、找验证密钥是三件事 |
| `Authorization: Bearer …` | [Bearer](rfc-6750.md)、[内省](rfc-7662.md)、[撤销](rfc-7009.md) | 携带、查询、撤销令牌是三个独立操作 |
| 用户退出应用 | [RP 发起注销](oidc-rp-logout.md)、[前通道](oidc-frontchannel.md)、[后通道](oidc-backchannel.md) | 区分谁发起、是否经过浏览器、谁接收通知 |

## 如何解释“支持”

- **清单内**：每篇页首的状态链接直接指向 `specifications.adoc` 对应条目，表示该仓库对实现的描述，不代表当前部署已经开启或符合全部可选条款。
- **补充**：来自其他模块或专题指南，状态表示本文实际核对的角色和范围，不是项目新增的官方支持或认证声明。
- **配置**：服务端 Feature、Realm 开关、客户端许可和 Client Policy 分属不同层次，例如 [SCIM](rfc-7644.md) 的服务端默认特性与规范表中的技术预览并不矛盾。
- **验证**：链接指向已有测试或共享测试基类，部分旧场景仍在 `testsuite/`；测试代码存在、某一版本通过一致性计划、当前部署获认证是三个不同结论。

本文聚焦身份、授权、凭证、账号同步及直接相关的互操作接口，不枚举每个依赖库实现的基础 RFC。
Realm、SPI、`KeycloakSession`、认证 Flow 和管理控制台属于 Keycloak 自身的设计，分别见 [仓库地图](../01-repository-map.md)、[SPI](../03-session-spi.md)、[认证流程](../06-browser-flow.md)、[管理端](../09-admin-realm.md) 与 [会话](../11-session-models.md)，不能强行为每个内部类分配一个标准编号。

### 怎样核对一项实现

以 [PKCE](rfc-7636.md) 为例，先读规范 §4.3 和 §4.6，再在源码中分别找授权请求的挑战值和换码请求的验证值。
最后读测试类的客户端配置以及结果断言，区分“支持该参数”和“要求该客户端必须提供”。
运行单个用例的方法见 [测试与调试](../10-tests.md)，外部一致性套件另有依赖，不要把两类命令混用。

| 外部一致性测试入口 | 当前测试角色 |
| --- | --- |
| [OIDC Core](../../tests/conformance/src/test/java/org/keycloak/tests/conformance/suites/OidcTestSuite.java)、[Form Post](../../tests/conformance/src/test/java/org/keycloak/tests/conformance/suites/OidcFormPostTestSuite.java)、[动态注册](../../tests/conformance/src/test/java/org/keycloak/tests/conformance/suites/OidcDynamicTestSuite.java) | OpenID Provider，分别使用各自的客户端和响应模式 |
| [HAIP 签发](../../tests/conformance/src/test/java/org/keycloak/tests/conformance/suites/Oid4VciHaipTestSuite.java)、[非 HAIP 签发](../../tests/conformance/src/test/java/org/keycloak/tests/conformance/suites/Oid4VciNonHaipTestSuite.java) | OID4VCI Issuer，客户端认证方法不同 |
| [凭证出示](../../tests/conformance/src/test/java/org/keycloak/tests/conformance/suites/Oid4VpTestSuite.java) | OID4VP Verifier，钱包由测试系统模拟 |

## 从功能查规范

- **登录与企业用户**：[OIDC](oidc-core.md) · [SAML](saml-2.md) · [LDAP](rfc-4511.md) · [Kerberos](rfc-4120.md) · [WebAuthn](webauthn-2.md) · [TOTP](rfc-6238.md)
- **应用注册与授权**：[应用注册](rfc-7591.md) · [设备登录](rfc-8628.md) · [令牌交换](rfc-8693.md) · [FAPI](fapi-2-security.md) · [MCP](mcp-authorization.md)
- **权限与账号同步**：[RBAC](rbac.md) · [UMA](uma-grant.md) · [AuthZEN](authzen.md) · [SCIM](rfc-7643.md)
- **数字凭证与风险信号**：[签发](oid4vci.md) · [出示](oid4vp.md) · [SSF](ssf.md) · [CAEP](caep.md) · [RISC](risc.md)
- **工作负载与运维**：[SPIFFE](spiffe-jwt-svid.md) · [Kubernetes](kubernetes-service-accounts.md) · [Registry](docker-registry.md) · [OpenAPI](openapi.md) · [OpenTelemetry](opentelemetry-traces.md)

## 登录、发现与会话

| Keycloak 功能 | 规范与源码 | 状态或范围 |
| --- | --- | --- |
| 登录应用、签发 ID Token、通过 UserInfo 取得用户声明 | [OpenID Connect Core 1.0](oidc-core.md) | 支持 |
| 应用如何从 Realm 地址发现登录、换码和公钥端点 | [OpenID Connect Discovery 1.0](oidc-discovery.md) | 支持 |
| 注册 OIDC 应用，描述其响应类型、授权方式和 ID Token 参数 | [OpenID Connect Dynamic Client Registration 1.0](oidc-registration.md) | 支持 |
| 浏览器通过 iframe 检查单点登录状态是否改变 | [OpenID Connect Session Management 1.0](oidc-session.md) | 支持 |
| 应用发起单点注销，并在完成后返回应用 | [OpenID Connect RP-Initiated Logout 1.0](oidc-rp-logout.md) | 支持 |
| 身份提供方从服务端向应用发送注销通知 | [OpenID Connect Back-Channel Logout 1.0](oidc-backchannel.md) | 支持 |
| 通过用户浏览器通知多个已登录应用退出 | [OpenID Connect Front-Channel Logout 1.0](oidc-frontchannel.md) | 支持 |
| 在另一台设备上确认身份，让发起应用轮询登录结果 | [OpenID Connect CIBA Core 1.0](oidc-ciba.md) | 支持 |
| 解释 `code id_token` 等组合响应及默认返回位置 | [OAuth 2.0 Multiple Response Type Encoding Practices](oauth-response-types.md) | 支持 |
| 不用查询串传递授权结果，而由浏览器向应用回调地址提交表单 | [OAuth 2.0 Form Post Response Mode](oauth-form-post.md) | 支持 |
| 应用从授权端点直接引导新用户进入注册页 | [Initiating User Registration via OpenID Connect 1.0](oidc-prompt-create.md) | 支持 |
| 把本次使用的认证方法写入 `amr` 声明 | [RFC 8176 · Authentication Method Reference Values](rfc-8176.md) | 补充 · 声明映射 |

## OAuth 授权、注册与令牌生命周期

| Keycloak 功能 | 规范与源码 | 状态或范围 |
| --- | --- | --- |
| 授权码登录后换取访问令牌，或通过其他授权类型获取令牌 | [RFC 6749 · OAuth 2.0 授权框架](rfc-6749.md) | 支持 |
| 按公开客户端和机密客户端收紧 OAuth 2.0 行为 | [OAuth 2.1 授权框架（草案）](oauth-2-1.md) | 支持 · 草案 |
| 应用携带访问令牌调用受保护资源 | [RFC 6750 · Bearer Token Usage](rfc-6750.md) | 支持 |
| 资源服务器在线查询令牌是否活跃 | [RFC 7662 · Token Introspection](rfc-7662.md) | 支持 |
| 客户端通知授权服务器撤销令牌 | [RFC 7009 · Token Revocation](rfc-7009.md) | 支持 |
| 把授权码兑换与最初发起授权的客户端实例关联起来 | [RFC 7636 · PKCE](rfc-7636.md) | 支持 |
| 移动端或桌面应用使用系统浏览器并接收回调 | [RFC 8252 · OAuth 2.0 for Native Apps](rfc-8252.md) | 补充 · 原生客户端最佳实践 |
| 客户端用标准元数据申请创建应用注册 | [RFC 7591 · Dynamic Client Registration](rfc-7591.md) | 支持 |
| 客户端读取、修改和删除自己的注册信息 | [RFC 7592 · Dynamic Client Registration Management](rfc-7592.md) | 支持 |
| 客户端使用证书认证，或要求出示令牌时持有对应证书 | [RFC 8705 · OAuth mTLS 与证书绑定令牌](rfc-8705.md) | 支持 |
| 先由客户端后端推送授权参数，再让浏览器携带引用发起登录 | [RFC 9126 · Pushed Authorization Requests](rfc-9126.md) | 支持 |
| 区分“用断言获取授权”和“用断言认证客户端” | [RFC 7521 · OAuth Assertion Framework](rfc-7521.md) | 支持 |
| 验证签名 JWT 并将断言关联到用户或客户端 | [RFC 7523 · JWT Bearer 授权与客户端认证](rfc-7523.md) | 支持 |
| 按 OAuth 发行者地址发现授权服务器能力 | [RFC 8414 · Authorization Server Metadata](rfc-8414.md) | 支持 |
| 电视等输入受限设备显示用户码，用户在另一台设备上确认 | [RFC 8628 · Device Authorization Grant](rfc-8628.md) | 支持 |
| 为另一个目标服务交换令牌 | [RFC 8693 · OAuth Token Exchange](rfc-8693.md) | 支持 · 部分场景 |
| 把授权参数封装为 JWT Request Object | [RFC 9101 · JWT-Secured Authorization Request（JAR）](rfc-9101.md) | 支持 |
| 在授权响应中告诉应用究竟是哪一个发行者作了响应 | [RFC 9207 · Authorization Server Issuer Identification](rfc-9207.md) | 支持 |
| 把令牌绑定到客户端持有的密钥，并校验每次请求的证明 | [RFC 9449 · Demonstrating Proof of Possession（DPoP）](rfc-9449.md) | 支持 |
| 让两个信任域在保留用户身份的前提下衔接授权 | [OAuth Identity and Authorization Chaining Across Domains（草案）](oauth-chaining.md) | 支持 · 草案 |

## OAuth 扩展与金融级 API

| Keycloak 功能 | 规范与源码 | 状态或范围 |
| --- | --- | --- |
| 通过 URL 形式的客户端标识发现应用元数据 | [OAuth Client ID Metadata Document（CIMD 草案）](oauth-cimd.md) | 实验性 · 草案 |
| 客户端用 `resource` 明确希望令牌访问的目标服务 | [RFC 8707 · Resource Indicators](rfc-8707.md) | 补充 · 实验性 |
| 用 `authorization_details` 表示结构化授权需求 | [RFC 9396 · Rich Authorization Requests（RAR）](rfc-9396.md) | 补充 · 按类型扩展 |
| 用客户端策略限制旧授权流程并约束重定向地址 | [RFC 9700 · OAuth 2.0 Security Best Current Practice](rfc-9700.md) | 补充 · 安全实践 |
| 在跨应用授权中使用专门的身份断言 | [Identity Assertion JWT Authorization Grant（ID-JAG）](oauth-id-jag.md) | 补充 · 实验性草案 |
| 通过客户端证明及持有证明认证钱包等客户端实例 | [Attestation-Based Client Authentication](oauth-attestation.md) | 补充 · 实验性草案 |
| 把 Keycloak 作为 MCP 客户端与工具服务之间的授权服务器 | [Model Context Protocol · Authorization](mcp-authorization.md) | 补充 · 授权服务器角色 |
| 为金融接口配置基础客户端安全约束 | [FAPI 1.0 Part 1 · Baseline](fapi-1-baseline.md) | 支持 |
| 为高要求客户端约束请求对象、响应类型和令牌持有者 | [FAPI 1.0 Part 2 · Advanced](fapi-1-advanced.md) | 支持 |
| 把授权响应参数封装在一个 JWT 中返给应用 | [JARM · JWT Secured Authorization Response Mode](jarm.md) | 支持 |
| 在 CIBA 流程上附加金融级请求签名和会话要求 | [FAPI · Client Initiated Backchannel Authentication Profile](fapi-ciba.md) | 支持 · 草案 |
| 组合 PAR、PKCE、客户端认证和发送者约束 | [FAPI 2.0 Security Profile](fapi-2-security.md) | 支持 |
| 在 FAPI 2.0 安全配置基础上加强消息签名 | [FAPI 2.0 Message Signing](fapi-2-signing.md) | 支持 |

## 令牌、密钥与密码模块

| Keycloak 功能 | 规范与源码 | 状态或范围 |
| --- | --- | --- |
| 把令牌载荷签名并校验签名 | [RFC 7515 · JSON Web Signature（JWS）](rfc-7515.md) | 支持 |
| 按接收客户端配置加密身份令牌等消息 | [RFC 7516 · JSON Web Encryption（JWE）](rfc-7516.md) | 支持 |
| 公开 Realm 的验证密钥集合，解析外部公钥 | [RFC 7517 · JSON Web Key（JWK）](rfc-7517.md) | 支持 |
| 把 JOSE 算法标识映射到具体实现 | [RFC 7518 · JSON Web Algorithms（JWA）](rfc-7518.md) | 支持 |
| 用标准声明表达签发者、主体、受众和有效期 | [RFC 7519 · JSON Web Token（JWT）](rfc-7519.md) | 支持 |
| 用 OKP 公钥表示和 EdDSA 处理签名 | [RFC 8037 · JOSE 中的 OKP 与 EdDSA](rfc-8037.md) | 支持 |
| 把同一公钥的不同 JWK 表示关联到同一指纹 | [RFC 7638 · JSON Web Key Thumbprint](rfc-7638.md) | 补充 · 密钥指纹 |
| 为 JWT 访问令牌选择显式的 `at+jwt` 类型 | [RFC 9068 · JWT Profile for OAuth 2.0 Access Tokens](rfc-9068.md) | 补充 · 可选头部 |
| 在指定运行环境下使用 FIPS 密码模块 | [FIPS 140-2 · 密码模块安全要求](fips-140-2.md) | 支持 |

## 企业单点登录、身份联邦与认证器

| Keycloak 功能 | 规范与源码 | 状态或范围 |
| --- | --- | --- |
| 企业应用用 XML 断言登录，或把登录转交上游 SAML IdP | [OASIS SAML 2.0 · SSO 与 SLO](saml-2.md) | 支持 · 部分场景 |
| 在 HTTP Redirect、POST、Artifact 等方式间传送 SAML 消息 | [SAML 2.0 Bindings](saml-bindings.md) | 补充 · 绑定子集 |
| 判断 SP、IdP 或增强客户端在登录和注销中的交互顺序 | [SAML 2.0 Profiles](saml-profiles.md) | 补充 · 场景子集 |
| 发布或导入实体标识、服务端点、绑定与证书 | [SAML 2.0 Metadata](saml-metadata.md) | 补充 · 元数据交换 |
| 使用公钥凭据做第二因素或无密码登录 | [W3C Web Authentication Level 2](webauthn-2.md) | 支持 |
| 基于递增计数器的动态口令 | [RFC 4226 · HOTP](rfc-4226.md) | 补充 · 计数器凭据 |
| 验证手机认证器随时间变化的动态口令 | [RFC 6238 · TOTP](rfc-6238.md) | 补充 · 时间型凭据 |
| 联邦用户查询、目录检索与属性更新 | [RFC 4511 · LDAPv3 Protocol](rfc-4511.md) | 补充 · 目录客户端 |
| 通过 LDAP 扩展操作更新目录用户的密码 | [RFC 3062 · LDAP Password Modify](rfc-3062.md) | 补充 · 可选扩展 |
| 使用 Kerberos 服务身份验证用户并关联本地账户 | [RFC 4120 · Kerberos V5](rfc-4120.md) | 补充 · 联邦认证 |
| 浏览器与服务端通过 GSS 协商已有的桌面身份 | [RFC 4178 · SPNEGO](rfc-4178.md) | 补充 · GSS协商 |
| 从浏览器的 HTTP 挑战和应答开始桌面单点登录 | [RFC 4559 · HTTP Negotiate](rfc-4559.md) | 补充 · HTTP接入 |
| 从客户端证书识别用户，检查证书用途与信任关系 | [RFC 5280 · Internet X.509 PKI Certificate and CRL Profile](rfc-5280.md) | 补充 · 证书使用 |
| 在受信反向代理终止 TLS 后传递客户端证书信息 | [RFC 9440 · Client-Cert HTTP Header Field](rfc-9440.md) | 补充 · 代理集成 |

## 权限决策与跨系统账号管理

| Keycloak 功能 | 规范与源码 | 状态或范围 |
| --- | --- | --- |
| 以权限票据申请带资源权限的 RPT | [UMA 2.0 Grant for OAuth 2.0 Authorization](uma-grant.md) | 支持 |
| 资源服务器注册受保护资源并为访问请求申请权限票据 | [UMA 2.0 Federated Authorization](uma-federated.md) | 支持 |
| 策略执行点询问某个主体能否对资源执行动作 | [OpenID AuthZEN Authorization API 1.0](authzen.md) | 实验性 |
| 用角色、角色层次和用户组表达授权关系 | [NIST RBAC 模型](rbac.md) | 补充 · 模型映射 |
| 把目录用户、组及企业用户扩展映射到 Realm 数据 | [RFC 7643 · SCIM Core Schema](rfc-7643.md) | 技术预览 |
| 外部系统通过标准 REST 接口创建、搜索、更新用户和组 | [RFC 7644 · SCIM Protocol](rfc-7644.md) | 技术预览 |

## 数字凭证与钱包

| Keycloak 功能 | 规范与源码 | 状态或范围 |
| --- | --- | --- |
| 让钱包从 Keycloak 签发方取得可验证凭证 | [OpenID for Verifiable Credential Issuance 1.0](oid4vci.md) | 预览 |
| 让用户在钱包中出示凭证，Keycloak 验证后继续代理登录 | [OpenID for Verifiable Presentations 1.0](oid4vp.md) | 补充 · 实验性 |
| 将钱包客户端认证、密钥绑定与签发流程组合成高保证互操作场景 | [OpenID4VC High Assurance Interoperability Profile 1.0](haip.md) | 补充 · 签发方测试配置 |
| 让持有者只披露选定的 JWT 声明 | [RFC 9901 · Selective Disclosure for JWTs](rfc-9901.md) | 补充 · 格式实现 |
| 按 `dc+sd-jwt` 格式组织和签发可选择披露的凭证 | [SD-JWT-based Verifiable Credentials（草案）](sd-jwt-vc.md) | 补充 · 格式草案 |

## 共享安全信号与事件投递

| Keycloak 功能 | 规范与源码 | 状态或范围 |
| --- | --- | --- |
| 配置事件流，把安全状态变化发送给下游系统 | [OpenID Shared Signals Framework 1.0](ssf.md) | 补充 · 实验性 |
| 向订阅方传递会话撤销、凭据变更事件 | [OpenID Continuous Access Evaluation Profile 1.0](caep.md) | 补充 · 实验性 |
| 把账号禁用、启用和删除映射成风险事件 | [OpenID Risk Incident Sharing and Coordination 1.0](risc.md) | 补充 · 实验性 |
| 把安全事件封装为签名 JWT | [RFC 8417 · Security Event Token（SET）](rfc-8417.md) | 补充 · SSF实验性 |
| 由 Keycloak 主动向接收方 HTTP 端点投递安全事件 | [RFC 8935 · Push-Based SET Delivery](rfc-8935.md) | 补充 · SSF实验性 |
| 由接收方轮询事件并确认处理结果 | [RFC 8936 · Poll-Based SET Delivery](rfc-8936.md) | 补充 · SSF实验性 |
| 让不同系统识别事件所指的用户或其他主体 | [RFC 9493 · Subject Identifiers for Security Event Tokens](rfc-9493.md) | 补充 · SSF实验性 |

## 工作负载、基础设施与行业配置

| Keycloak 功能 | 规范与源码 | 状态或范围 |
| --- | --- | --- |
| 让工作负载使用 SPIFFE 身份断言认证客户端 | [SPIFFE JWT-SVID](spiffe-jwt-svid.md) | 补充 · 预览 |
| 让集群内工作负载使用服务账号令牌证明客户端身份 | [Kubernetes ServiceAccount Token](kubernetes-service-accounts.md) | 补充 · 平台集成 |
| 给访问镜像仓库的 Docker 客户端签发仓库访问令牌 | [Distribution Registry v2 Token Authentication](docker-registry.md) | 补充 · 默认关闭 |
| 把管理 API 的资源、操作和数据结构发布为机器可读的接口说明 | [OpenAPI Specification](openapi.md) | 补充 · 实验性 |
| 为请求和内部操作创建可关联的追踪跨度 | [OpenTelemetry Trace API](opentelemetry-traces.md) | 补充 · 可观测性 |
| 为澳大利亚 CDR 接入组合金融级客户端策略 | [Australia Consumer Data Right · Security Profile](australia-cdr.md) | 补充 · 配置组合 |
| 为巴西开放金融场景核对请求对象与签名算法策略 | [Open Finance Brasil · FAPI Security Profile 1.0 Draft 3](open-finance-brasil.md) | 补充 · 配置组合 |
