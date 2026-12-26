# 应用发起的登录、授权与注册：流程清单与时序图

[源码阅读总入口](../README.md) · [按业务领域阅读](../business-domains/README.md) · [协议规范](../standards/README.md) · [HTTP 路径](../12-http-paths.md) · [默认页面](../13-default-pages.md)

## 一、先选场景

以下 **80 个场景** 每项链接到一篇独立说明，每篇都有带步骤编号的 Mermaid 时序图。
每篇先列入口、前提与结果，再用「背景介绍」解释为什么需要这条流程，用「使用场景」给出两个具体例子，帮助判断谁来发起、要解决什么问题，以及何时改选其他流程。
例如，同样是夜间执行任务，按员工个人权限生成订阅报表看 [39 离线委托](39-offline.md)，以财务系统自身权限对账看 [49 服务账号](49-client-credentials.md)。
场景中的业务规则是接入示例，不代表 Keycloak 默认配置；历史流程用于迁移对照，预览或实验性功能的启用条件见各篇前提。
登录、同意、注册和找回密码等主线还单独拆解了服务端内部时序。
按用户或应用这一次想完成的事情划分，不按接口数量计数：一个 `O/auth` 端点能进入登录、注册、重新认证或账号操作，同一次登录也可串联多篇。
场景清单中 `R` 是 `/realms/{realm}`，`O` 是 `R/protocol/openid-connect`，`L` 是 `R/login-actions`。
每篇的「标准与规范对照」、时序图和「HTTP 请求与源码断点」共用步骤编号，可以从同一条请求查到**规范条款、完整路径和 Java 处理方法**。
已有标准编号时，可以直接[按标准反查场景](#by-standard)；图中 `〔KC〕` 表示 Keycloak 自有机制，详见[读图约定](#legend)。
例如 [Web 登录](03-web-code.md) 的第一张图里，第 5 步开始授权，第 10 步提交登录表单，第 22 步才由应用后端换码。

| 如果要设计这个功能 | 首先跟读 | 接着检查 |
| --- | --- | --- |
| Web 应用登录后查订单 | [03 服务端 Web 应用登录：授权码与 PKCE](03-web-code.md) → [36 调用受保护 API 与在线内省](36-api-access.md) | [38 在线刷新与会话失效](38-refresh.md) → [43 应用发起 OIDC 单点注销](43-rp-logout.md) |
| SPA 或手机登录 | [04 单页应用直接换码](04-spa-pkce.md) 或 [05 移动端与桌面应用登录](05-native-pkce.md) | [07 静默登录与未登录探测](07-silent-login.md)、[12 WebAuthn、Passkey 与无密码登录](12-passkey-login.md)、[40 浏览器会话状态检查](40-session-iframe.md) |
| 新用户注册并激活 | [20 从登录页进入自助注册](20-register-from-login.md) 或 [21 应用直接发起注册](21-register-direct.md) → [23 注册后验证邮箱与主动重发](23-verify-email.md) | [26 登录中的强制操作、条款与资料校验](26-required-actions.md)、[09 首次授权、增量授权与用户拒绝](09-consent.md) |
| 供应商受邀用企业账号登录 | [22 组织邀请注册与已有账号入组](22-organization-invite.md) → [17 企业 IdP 或社交账号登录](17-identity-broker.md) → [18 首次外部登录、建号与同名账号确认](18-first-broker-login.md) | [19 组织选择与租户登录](19-organization.md)、[36 调用受保护 API 与在线内省](36-api-access.md) |
| 更换手机或恢复账号 | 有备用因素走 [13 使用恢复码替代第二因素](13-recovery-code.md)，忘记密码走 [24 忘记密码与恢复登录凭据](24-forgot-password.md) | [29 登记 OTP 认证器](29-enroll-totp.md) 或 [30 登记安全密钥与 Passkey](30-enroll-webauthn.md) → [32 移除已登记凭据](32-remove-credential.md) |
| 支付前重新验证 | 时间要求看 [08 强制重新认证与认证新鲜度](08-reauthentication.md)，强度要求看 [10 提高认证等级（Step-up）](10-step-up.md) | [11 密码后的动态口令验证](11-otp-login.md)、[12 WebAuthn、Passkey 与无密码登录](12-passkey-login.md) |
| 电视扫码或手机批准 | [47 设备码授权](47-device-code.md) 与 [48 CIBA 后台发起、独立设备确认](48-ciba.md) 对比 | 确认用户在哪台设备操作，最终令牌由谁接收 |
| 夜间任务访问 API | 代表用户看 [39 离线委托与后台续期](39-offline.md)，代表程序本身看 [49 服务账号与机器授权](49-client-credentials.md) | 需要换目标 API 看 [52 标准 Token Exchange V2](52-token-exchange.md) |
| 第三方只需 API 委托，不建立自己的用户登录态 | [73 只授权访问 API，不请求 OIDC 身份](73-oauth-only.md) → [09 首次授权、增量授权与用户拒绝](09-consent.md) | [41 撤销访问令牌或刷新令牌](41-revocation.md)、[42 撤回应用同意与断开应用访问](42-revoke-consent.md) |
| 接入已有企业 SAML 系统 | [55 SAML SP 发起浏览器单点登录](55-saml-sp.md) → [58 SAML 应用发起单点注销](58-saml-slo.md) | [56 SAML IdP 发起登录（对照）](56-saml-idp.md)、[57 SAML Artifact 后端解析](57-saml-artifact.md)、[59 SAML ECP 非浏览器场景](59-saml-ecp.md) |

### 先分清谁发起下一步

| 发起方 | 典型例子 | 应用该做什么 |
| --- | --- | --- |
| 业务应用 | 点击登录、直接注册、重新认证、主动改密 | 用新的授权事务导航到公开协议入口，保存回调关联信息 |
| Keycloak 登录流程 | 展示 OTP、创建外部身份关联、要求验证资料或展示同意页 | 等待协议结果，不自行拼接 `login-actions` 下的表单地址 |
| 应用后端或 SDK | 兑换授权码、刷新令牌、读取 UserInfo | 通过已发现的端点调用，按客户端类型处理凭据和错误 |
| 身份系统或受权管理服务 | 发送邀请、初始化邮件、后通道注销 | 区分有权限的发起者、用户操作和应用接收通知三个阶段 |

### 完整场景表的范围

主线是本仓库 `d2a25af645` 快照内置的应用接入与用户交互，覆盖常规入口、可选步骤、协议变体和关键失败分支。
为了说明前后关系，同时列出门户、管理员、账户控制台、上游 IdP 或服务器通知发起的相邻场景，这些不是普通业务应用可以无条件调用的 API。
自定义 SPI、客户配置的 Flow 组合、第三方应用自身页面和所有参数排列无法穷举，以下不是官方固定的 80 种协议，也不是对某一部署已启用能力的承诺。
服务端能力基线见 [Profile.Feature](../../common/src/main/java/org/keycloak/common/Profile.java#L60)，协议注册参见 [LoginProtocolFactory](../../services/src/main/resources/META-INF/services/org.keycloak.protocol.LoginProtocolFactory)。

### A · 准备、登录、SSO 与用户授权

| 分篇与时序图 | 业务场景 | 发起入口 | 完成标志 | 主要标准与机制 |
| --- | --- | --- | --- | --- |
| [01 发现发行者与验证公钥](01-discovery.md) | 应用第一次连接指定 Realm，如何获得可信的端点与公钥？ | `GET R/.well-known/openid-configuration` | 确认发行者、可用端点和验证密钥 | [OIDC Discovery](../standards/oidc-discovery.md)、[RFC 7517](../standards/rfc-7517.md) |
| [02 动态注册客户端](02-client-registration.md) | 新接入的应用尚无 client_id，怎样在允许的策略下登记自身？ | `POST R/clients-registrations/openid-connect` | 得到客户端标识和获准返回的注册管理信息 | [OIDC DCR](../standards/oidc-registration.md)、[动态注册 (RFC 7591)](../standards/rfc-7591.md)、[注册管理 (RFC 7592)](../standards/rfc-7592.md) |
| [03 服务端 Web 应用登录：授权码与 PKCE](03-web-code.md) | 用户点击订单系统的“登录”，由后端换码并建立应用会话 | `GET O/auth`，`response_type=code` | 应用获得经过验证的用户身份并建立本地会话 | [OIDC Core](../standards/oidc-core.md)、[OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md)、[PKCE (RFC 7636)](../standards/rfc-7636.md)、[响应 iss (RFC 9207)](../standards/rfc-9207.md) |
| [04 单页应用直接换码](04-spa-pkce.md) | 没有可信后端的 SPA 如何登录并请求 API？ | `GET O/auth` → `POST O/token` | 浏览器中的 OIDC 客户端取得目标 API 访问令牌 | [OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md)、[OIDC Core](../standards/oidc-core.md)、[PKCE (RFC 7636)](../standards/rfc-7636.md) |
| [05 移动端与桌面应用登录](05-native-pkce.md) | 安装在用户设备上的应用如何通过系统浏览器完成登录？ | `O/auth` + 系统回调 + PKCE | 原生应用收到属于本次事务的令牌 | [RFC 8252](../standards/rfc-8252.md)、[PKCE (RFC 7636)](../standards/rfc-7636.md)、[OIDC Core](../standards/oidc-core.md) |
| [06 跨应用单点登录](06-browser-sso.md) | 跨应用如何免输密码，勾选“记住我”后重开浏览器会怎样？ | 应用 B 再发 `GET O/auth` | B 获得自己的授权码和应用会话 | [OIDC Core](../standards/oidc-core.md)、[OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md)、[KC · 记住我](../../docs/guides/server-admin/partials/configuring-realms/remember-me.adoc) |
| [07 静默登录与未登录探测](07-silent-login.md) | 页面加载时想知道用户是否已登录，但不能弹出交互界面 | `O/auth` + `prompt=none` | 返回授权结果或明确的交互需求 | [OIDC Core](../standards/oidc-core.md)、[PKCE (RFC 7636)](../standards/rfc-7636.md) |
| [08 强制重新认证与认证新鲜度](08-reauthentication.md) | 敏感操作前需要用户重新证明身份，旧 SSO 是否足够？ | `O/auth` + `prompt=login` 或 `max_age` | 得到本次可核实的认证时间或拒绝结果 | [OIDC Core](../standards/oidc-core.md) |
| [09 首次授权、增量授权与用户拒绝](09-consent.md) | 第三方应用新增邮箱访问范围，用户能否拒绝？ | `O/auth` 的 `scope`，可含 `prompt=consent` | 同意后继续授权，拒绝时不颁发本次授权码 | [OIDC Core](../standards/oidc-core.md)、[OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md)、[KC · 同意记录](../business-domains/13-consent.md) |

### B · 登录中的认证分支、身份源与组织

| 分篇与时序图 | 业务场景 | 发起入口 | 完成标志 | 主要标准与机制 |
| --- | --- | --- | --- | --- |
| [10 提高认证等级（Step-up）](10-step-up.md) | 日常登录后发起付款，应用要求本次达到更高认证等级 | `O/auth` + `acr_values` 或 `claims` 中的 `acr` | 取得满足业务门槛的身份结果，或暂停原操作 | [OIDC Core](../standards/oidc-core.md)、[KC · 认证等级策略](../../docs/guides/server-admin/partials/authentication/flows.adoc#L252) |
| [11 密码后的动态口令验证](11-otp-login.md) | 登录表单通过后，用户还要用认证器应用输入一次性口令 | Browser Flow 的 OTP 步骤 | 当前认证执行项通过，或继续挑战 | [TOTP (RFC 6238)](../standards/rfc-6238.md)、[HOTP (RFC 4226)](../standards/rfc-4226.md)、[KC · OTP 策略](../../docs/guides/server-admin/partials/authentication/otp-policies.adoc) |
| [12 WebAuthn、Passkey 与无密码登录](12-passkey-login.md) | 用户用设备解锁完成登录，或在密码后出示安全密钥 | Browser Flow 中的 WebAuthn 或无密码步骤 | 验证本次挑战的断言，继续认证 | [WebAuthn L2](../standards/webauthn-2.md)、[OIDC Core](../standards/oidc-core.md) |
| [13 使用恢复码替代第二因素](13-recovery-code.md) | 手机丢失，用户使用预先保存的一次性恢复码继续登录 | 认证器选择页 → Recovery Authentication Code | 本次备用验证完成，已使用的码不能重放 | [KC · 恢复码](../../docs/guides/server-admin/partials/authentication/recovery-codes.adoc) |
| [14 LDAP 或 AD 员工登录](14-ldap-login.md) | 业务应用使用 Keycloak 登录页，但员工密码仍由企业目录验证 | `O/auth` → Keycloak 用户名密码表单 | 外部账号映射为本域用户并参与授权 | [LDAP (RFC 4511)](../standards/rfc-4511.md)、[OIDC Core](../standards/oidc-core.md) |
| [15 企业桌面单点登录](15-kerberos.md) | 员工已经登录企业桌面，浏览器能否静默完成域身份验证？ | `O/auth` → HTTP Negotiate | Kerberos 主体映射为 Keycloak 用户 | [HTTP Negotiate (RFC 4559)](../standards/rfc-4559.md)、[SPNEGO (RFC 4178)](../standards/rfc-4178.md)、[Kerberos (RFC 4120)](../standards/rfc-4120.md) |
| [16 用户客户端证书登录](16-x509.md) | 员工使用企业证书而不是密码证明身份 | TLS 客户端证书 + X.509 Browser Flow | 证书映射到用户并通过流程要求 | [X.509 (RFC 5280)](../standards/rfc-5280.md)、[OIDC Core](../standards/oidc-core.md)、[KC · 证书映射](../../docs/guides/server-admin/partials/authentication/x509.adoc) |
| [17 企业 IdP 或社交账号登录](17-identity-broker.md) | 谁接收上游回调，代理登录后何时仍需本地验证？ | `O/auth`，可带 `kc_idp_hint` | 上游身份被转换成本域的授权结果 | [OIDC Core](../standards/oidc-core.md)、[OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md)、[KC · 身份代理](../../docs/guides/server-admin/identity-brokering.adoc) |
| [18 首次外部登录、建号与同名账号确认](18-first-broker-login.md) | 第一次使用外部身份登录，如何决定新建还是关联既有用户？ | [17 企业 IdP 或社交账号登录](17-identity-broker.md) 的 `First Broker Login` 分支 | 创建或验证一条外部身份关联 | [OIDC Core](../standards/oidc-core.md)、[KC · 首次代理登录](../../docs/guides/server-admin/partials/identity-brokering/first-login-flow.adoc) |
| [19 组织选择与租户登录](19-organization.md) | 同一账号属于多家客户，应用要在指定组织下启动会话 | `O/auth` + `scope=openid organization` 或指定组织别名 | 得到可验证的组织上下文或拒绝 | [OIDC Core](../standards/oidc-core.md)、[OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md)、[KC · 组织作用域](../../docs/guides/server-admin/partials/organizations/mapping-organization-claims.adoc) |

### C · 用户注册、邀请、验证与恢复

| 分篇与时序图 | 业务场景 | 发起入口 | 完成标志 | 主要标准与机制 |
| --- | --- | --- | --- | --- |
| [20 从登录页进入自助注册](20-register-from-login.md) | 新用户在应用登录页发现自己还没有账号 | 登录表单中的注册链接 → `L/registration` | 创建本域用户，满足后续要求后继续原应用授权 | [KC · 自助注册](../../docs/guides/server-admin/partials/managing-users/con-user-registration.adoc)、[OIDC Core](../standards/oidc-core.md) |
| [21 应用直接发起注册](21-register-direct.md) | 用户在业务应用点击“创建账号”，不先经过登录页 | `O/auth?prompt=create` 或 `O/registrations` | 进入注册流程并保留原客户端上下文 | [OIDC prompt=create](../standards/oidc-prompt-create.md)、[OIDC Core](../standards/oidc-core.md)、[OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md) |
| [22 组织邀请注册与已有账号入组](22-organization-invite.md) | 企业邀请新供应商或已有用户加入指定组织 | 管理服务邀请 → 邮件中的注册或确认链接 | 目标账号与组织建立对应成员关系 | [KC · 组织邀请](../../docs/guides/server-admin/partials/organizations/managing-members.adoc) |
| [23 注册后验证邮箱与主动重发](23-verify-email.md) | 用户刚注册或应用要求确认当前邮箱所有权 | 注册必需动作或 `kc_action=VERIFY_EMAIL` | 目标邮箱验证状态更新，后续流程按原会话决定 | [KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14)、[OIDC Core](../standards/oidc-core.md) |
| [24 忘记密码与恢复登录凭据](24-forgot-password.md) | 用户不记得密码，无法先登录再修改密码 | 登录页 Forgot password 或 `O/forgot-credentials` | 按恢复策略重设凭据，默认需重新登录 | [KC · 找回密码](../../docs/guides/server-admin/partials/configuring-realms/forgot-password.adoc) |
| [25 受权应用发送初始化或必需操作邮件](25-admin-action-email.md) | 后台开户后邀请用户设置初始密码、补资料或验证邮箱 | 管理 API 的 `execute-actions-email` 或 `send-verify-email` | 用户实际完成指定操作，邮件请求本身不签发用户令牌 | [KC · 动作邮件](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1159) |
| [26 登录中的强制操作、条款与资料校验](26-required-actions.md) | 密码已通过，为什么应用还收不到回调？ | 登录后由 Realm、用户或认证会话触发，`L/required-action` | 待办条件满足后才继续授权 | [KC · 必需动作](../../docs/guides/server-admin/partials/managing-users/con-required-actions.adoc)、[OIDC Core](../standards/oidc-core.md) |

### D · 应用发起的账号操作（OIDC AIA，必要时先登录）

| 分篇与时序图 | 业务场景 | 发起入口 | 完成标志 | 主要标准与机制 |
| --- | --- | --- | --- | --- |
| [27 已登录用户主动改密](27-change-password.md) | 用户从业务应用的安全设置进入 Keycloak 修改密码 | `O/auth` + `kc_action=UPDATE_PASSWORD` | 凭据提供商确认修改，应用处理动作结果 | [KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14)、[OIDC Core](../standards/oidc-core.md) |
| [28 修改个人资料与更换邮箱](28-profile-email.md) | 应用让用户维护姓名或申请修改邮箱，何时才能使用新值？ | `kc_action=UPDATE_PROFILE` 或 `UPDATE_EMAIL` | 按 User Profile 与邮箱确认策略完成变更 | [KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14)、[OIDC Core](../standards/oidc-core.md) |
| [29 登记 OTP 认证器](29-enroll-totp.md) | 用户想在手机上启用动态口令 | `O/auth` + `kc_action=CONFIGURE_TOTP` | 成功验证首个口令后新增凭据 | [KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14)、[TOTP (RFC 6238)](../standards/rfc-6238.md) |
| [30 登记安全密钥与 Passkey](30-enroll-webauthn.md) | 用户在应用添加新设备，供以后免密码或二次验证使用 | `kc_action=webauthn-register` 或 `webauthn-register-passwordless` | 写入新的公钥凭据关联 | [WebAuthn L2](../standards/webauthn-2.md)、[KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) |
| [31 生成并保存恢复码](31-enroll-recovery.md) | 用户为认证器丢失提前准备备用登录方式 | `kc_action=CONFIGURE_RECOVERY_AUTHN_CODES` 或服务端必需动作 | 用户确认后建立恢复码凭据 | [KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14)、[KC · 恢复码](../../docs/guides/server-admin/partials/authentication/recovery-codes.adoc) |
| [32 移除已登记凭据](32-remove-credential.md) | 更换设备后只删除旧 OTP 或安全密钥，保留其他登录方式 | `kc_action=delete_credential:{credentialId}` | 指定凭据删除，或明确取消与拒绝 | [KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) |
| [33 绑定与解除第三方账号](33-link-identity.md) | 已登录用户主动关联一个新的企业或社交账号 | `kc_action=idp_link:{alias}`，解除走账户接口 | 新增或移除一条身份关联 | [KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14)、[OIDC Core](../standards/oidc-core.md)、[KC · 账号关联](../../docs/guides/securing-apps/identity-brokering.adoc#L147) |
| [34 用户主动删除账号](34-delete-account.md) | 用户申请永久删除当前 Realm 账号，而不是退出登录 | `O/auth` + `kc_action=delete_account` | 删除成功显示结果页，或取消及明确拒绝 | [KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14)、[KC · 删除账号](../../docs/guides/server-admin/partials/managing-users/proc-allow-user-to-delete-account.adoc) |
| [35 AIA 通用分派、取消与失败](35-aia-dispatch.md) | 应用要求完成一个指定动作，怎样判断登录成功和动作成功是否相同？ | `O/auth` + `kc_action={动作名}` | 按独立的协议结果与动作状态作决定 | [KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14)、[OIDC Core](../standards/oidc-core.md) |

### E · 应用使用授权结果、续期和撤销

| 分篇与时序图 | 业务场景 | 发起入口 | 完成标志 | 主要标准与机制 |
| --- | --- | --- | --- | --- |
| [36 调用受保护 API 与在线内省](36-api-access.md) | 用户登录成功，服务如何决定是否允许读取具体订单？ | 应用请求 API，按需 `POST O/token/introspect` | 有效令牌通过身份检查，业务 API 再作授权决定 | [Bearer (RFC 6750)](../standards/rfc-6750.md)、[令牌内省 (RFC 7662)](../standards/rfc-7662.md)、[RFC 7519](../standards/rfc-7519.md) |
| [37 读取当前登录用户资料](37-userinfo.md) | 应用拿到令牌后，需要补充昵称、姓名或邮箱 | `GET / POST O/userinfo`，使用访问令牌 | 返回获准的用户声明或拒绝 | [OIDC Core](../standards/oidc-core.md)、[Bearer (RFC 6750)](../standards/rfc-6750.md) |
| [38 在线刷新与会话失效](38-refresh.md) | 访问令牌临近过期，怎样无须反复弹出登录页？ | `POST O/token` + `grant_type=refresh_token` | 签发新令牌，或结束本地刷新流程 | [OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md)、[BCP 240 (RFC 9700)](../standards/rfc-9700.md) |
| [39 离线委托与后台续期](39-offline.md) | 用户不在线时，已授权的报表任务如何代表用户继续工作？ | `O/auth` 请求 `offline_access`，后续 `O/token` 刷新 | 形成独立离线会话及受约束的刷新能力 | [OIDC Core](../standards/oidc-core.md)、[OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md)、[KC · 离线会话](../../docs/guides/server-admin/partials/managing-sessions/offline.adoc) |
| [40 浏览器会话状态检查](40-session-iframe.md) | 应用已打开多个标签页，如何感知其他页面的 SSO 状态变化？ | `O/login-status-iframe.html` 和 `/init` | 得到状态提示，不产生新令牌 | [OIDC Session](../standards/oidc-session.md)、[OIDC Discovery](../standards/oidc-discovery.md) |
| [41 撤销访问令牌或刷新令牌](41-revocation.md) | 用户停用一项集成，应用不应继续用原令牌换取访问 | `POST O/revoke` | 授权服务器处理撤销，客户端停止使用本地凭据 | [令牌撤销 (RFC 7009)](../standards/rfc-7009.md)、[令牌内省 (RFC 7662)](../standards/rfc-7662.md) |
| [42 撤回应用同意与断开应用访问](42-revoke-consent.md) | 用户在账户中心收回对某个客户端的长期授权 | 账户中心 → `DELETE R/account/applications/{clientId}/consent` | 删除对应同意并处理相关离线访问和会话 | [KC · 账户 API](../../docs/guides/server-admin/account-console.adoc)、[后通道注销](../standards/oidc-backchannel.md) |

### F · 单点注销、设备与应用会话管理

| 分篇与时序图 | 业务场景 | 发起入口 | 完成标志 | 主要标准与机制 |
| --- | --- | --- | --- | --- |
| [43 应用发起 OIDC 单点注销](43-rp-logout.md) | 用户要退出当前应用并结束对应的 Keycloak SSO 会话 | 浏览器 `GET / POST O/logout` | 处理 SSO 注销，按配置返回应用或显示结果页 | [RP Logout](../standards/oidc-rp-logout.md) |
| [44 前通道注销通知](44-frontchannel-logout.md) | 同一浏览器登录多个站点，Keycloak 如何借浏览器通知下游？ | 由 [43 应用发起 OIDC 单点注销](43-rp-logout.md) 等退出流程触发，访问各客户端 Front-Channel Logout URL | 参与的应用尝试清理对应本地会话 | [RP Logout](../standards/oidc-rp-logout.md)、[前通道注销](../standards/oidc-frontchannel.md) |
| [45 后通道注销通知与上游退出联动](45-backchannel-logout.md) | 应用服务器需要在浏览器不可用时也能收到身份系统的退出通知 | Keycloak → 应用登记的 Back-Channel Logout URL | 接收端验证 Logout Token 并清理关联会话 | [后通道注销](../standards/oidc-backchannel.md) |
| [46 单设备、单应用和旧式令牌注销](46-session-end.md) | 用户只想踢出一台设备，或旧客户端通过刷新令牌退出 | 账户会话 API 或兼容 `POST O/logout` | 按选定范围结束会话，其他会话分别验证 | [KC · 账户 API](../../docs/guides/server-admin/account-console.adoc)、[KC · 兼容注销](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/LogoutEndpoint.java#L357) |

### G · 无浏览器、跨设备与代表用户访问

| 分篇与时序图 | 业务场景 | 发起入口 | 完成标志 | 主要标准与机制 |
| --- | --- | --- | --- | --- |
| [47 设备码授权](47-device-code.md) | 电视或 CLI 无法方便地输入密码，用户在手机上批准登录 | `POST O/auth/device` + `R/device` + `O/token` | 发起设备取得访问资格，或收到拒绝和过期结果 | [设备授权 (RFC 8628)](../standards/rfc-8628.md) |
| [48 CIBA 后台发起、独立设备确认](48-ciba.md) | 客服工作台发起请求，员工通过已登记渠道确认身份 | `POST O/ext/ciba/auth` → `O/token` | 客户端用 auth_req_id 获取令牌或拒绝结果 | [CIBA](../standards/oidc-ciba.md)、[KC · 认证渠道适配](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ciba/endpoints/BackchannelAuthenticationCallbackEndpoint.java#L74) |
| [49 服务账号与机器授权](49-client-credentials.md) | 对账程序没有用户在场，需要以应用自身身份访问 API | `POST O/token` + `grant_type=client_credentials` | 服务获得受限的应用访问令牌 | [OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md)、[Bearer (RFC 6750)](../standards/rfc-6750.md) |
| [50 历史密码授权（Direct Grant）](50-direct-grant.md) | 已有系统仍使用密码授权，为什么不能弹出注册、代理登录或必需动作页面？ | 旧 `grant_type=password`，仅作迁移对照 | 历史路径返回令牌或协议错误，不提供浏览器交互 | [OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md)、[BCP 240 (RFC 9700)](../standards/rfc-9700.md) |
| [51 JWT 断言授权与客户端认证](51-jwt-bearer.md) | 合作系统持有受信的用户授权断言，需要申请本域访问资格 | `POST O/token` + JWT Bearer Grant | 本域按断言身份、客户端及范围签发新结果 | [RFC 7521](../standards/rfc-7521.md)、[JWT Bearer (RFC 7523)](../standards/rfc-7523.md) |
| [52 标准 Token Exchange V2](52-token-exchange.md) | 订单服务代表原调用上下文访问另一个内部 API | `POST O/token` + Token Exchange Grant | 得到目标受众的新令牌，或被策略拒绝 | [Token Exchange (RFC 8693)](../standards/rfc-8693.md)、[Bearer (RFC 6750)](../standards/rfc-6750.md) |
| [53 UMA 权限票据与资源授权](53-uma.md) | 用户需要访问别人共享的文档，普通登录并不能直接获准 | `R/authz/protection/permission` + `O/token` 的 UMA Grant | 取得含允许权限的 RPT，或权限仍未授予 | [UMA Federated](../standards/uma-federated.md)、[UMA Grant](../standards/uma-grant.md)、[KC · 共享权限管理](../../services/src/main/java/org/keycloak/services/resources/account/resources/ResourceService.java#L144) |
| [54 AuthZEN 服务端实时权限判断](54-authzen.md) | 业务 API 想询问某用户此刻能否执行目标操作 | `POST R/authzen/access/v1/evaluation` | 获得 `decision`，由调用方执行允许或拒绝 | [AuthZEN](../standards/authzen.md) |

### H · SAML 应用登录与注销

| 分篇与时序图 | 业务场景 | 发起入口 | 完成标志 | 主要标准与机制 |
| --- | --- | --- | --- | --- |
| [55 SAML SP 发起浏览器单点登录](55-saml-sp.md) | 企业应用生成 AuthnRequest，接收 XML 断言并建立本地登录态 | `GET / POST R/protocol/saml` | 应用的 ACS 验证响应后建立自身会话 | [SAML Profiles](../standards/saml-profiles.md)、[SAML Core](../standards/saml-2.md)、[SAML Bindings](../standards/saml-bindings.md) |
| [56 SAML IdP 发起登录（对照）](56-saml-idp.md) | 企业门户直接打开某一业务应用，不由 SP 先生成请求 | `GET R/protocol/saml/clients/{url-name}` | Keycloak 主动向目标 SP 交付 SAML 响应 | [SAML Profiles](../standards/saml-profiles.md)、[SAML Bindings](../standards/saml-bindings.md)、[KC · 门户启动地址](../../docs/guides/server-admin/partials/managing-clients/saml/idp-initiated-login.adoc) |
| [57 SAML Artifact 后端解析](57-saml-artifact.md) | 不把完整的 SAML 响应经浏览器传递时，SP 怎样取得断言？ | 前通道 `SAMLart` → 后端 `POST R/protocol/saml/resolve` | SP 收到 ArtifactResponse 并验证其中的登录结果 | [SAML Bindings](../standards/saml-bindings.md)、[SAML Core](../standards/saml-2.md)、[SAML Profiles](../standards/saml-profiles.md) |
| [58 SAML 应用发起单点注销](58-saml-slo.md) | 企业应用退出时希望其他参与同一登录的服务也退出 | `R/protocol/saml`，消息为 `LogoutRequest` | 处理会话注销并返回 SAML LogoutResponse | [SAML Profiles](../standards/saml-profiles.md)、[SAML Core](../standards/saml-2.md)、[SAML Bindings](../standards/saml-bindings.md) |
| [59 SAML ECP 非浏览器场景](59-saml-ecp.md) | 支持增强客户端规范的企业终端如何取得 SAML 身份结果？ | SOAP `POST R/protocol/saml` | 增强客户端中转 SAML 结果，由 SP 验证 | [SAML Profiles](../standards/saml-profiles.md)、[SAML Bindings](../standards/saml-bindings.md) |

### I · 协议变体、跨域链路与增强保护

| 分篇与时序图 | 业务场景 | 发起入口 | 完成标志 | 主要标准与机制 |
| --- | --- | --- | --- | --- |
| [60 隐式、混合与无令牌响应](60-implicit-hybrid.md) | 维护旧客户端时，哪些数据会出现在浏览器回调，哪些还需后端换取？ | `O/auth` 的 `response_type` 组合 | 按请求得到前通道令牌、授权码或仅状态 | [OAuth 响应类型](../standards/oauth-response-types.md)、[OIDC Core](../standards/oidc-core.md)、[OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md) |
| [61 授权响应模式：Query、Fragment、Form Post 与 JARM](61-response-modes.md) | 同一回调为何有时收到 GET、有时是 POST、有时只有一个 response 参数？ | `O/auth` + `response_mode` | 客户端按约定模式读取并验证授权响应 | [OAuth 响应类型](../standards/oauth-response-types.md)、[Form Post](../standards/oauth-form-post.md)、[JARM](../standards/jarm.md) |
| [62 推送授权请求与签名请求对象（PAR / JAR）](62-par-jar.md) | 应用希望提前提交授权参数或保护请求内容，浏览器只携带引用 | `POST O/ext/par/request`，再访问 `O/auth` | 引用还原为授权事务，后续仍按响应类型完成 | [PAR (RFC 9126)](../standards/rfc-9126.md)、[JAR (RFC 9101)](../standards/rfc-9101.md)、[OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md) |
| [63 跨信任域身份授权链与 ID-JAG](63-cross-domain.md) | 应用 A 代表用户访问信任域 B 的服务，两个发行者不同怎么办？ | 域 A 的 Token Exchange → 域 B 的 JWT Grant | B 按本域信任与权限签发目标令牌 | [跨域授权草案](../standards/oauth-chaining.md)、[Token Exchange (RFC 8693)](../standards/rfc-8693.md)、[JWT Bearer (RFC 7523)](../standards/rfc-7523.md) |
| [64 DPoP 发送者约束](64-dpop.md) | 应用希望使用访问令牌时还必须证明持有对应密钥 | 令牌请求和资源请求分别携带 `DPoP` 证明 | 访问令牌绑定密钥，API 核对每次请求的证明 | [DPoP (RFC 9449)](../standards/rfc-9449.md)、[PKCE (RFC 7636)](../standards/rfc-7636.md) |
| [65 客户端证书认证和证书绑定令牌](65-mtls.md) | 应用后端使用 mTLS，API 如何知道令牌由正确持有者出示？ | TLS 客户端证书 + 令牌端点及资源请求 | 按配置认证客户端或签发与证书绑定的访问令牌 | [OAuth mTLS (RFC 8705)](../standards/rfc-8705.md)、[OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md) |

### J · 数字钱包、企业集成及异常收尾

| 分篇与时序图 | 业务场景 | 发起入口 | 完成标志 | 主要标准与机制 |
| --- | --- | --- | --- | --- |
| [66 业务应用发起数字凭证邀约](66-credential-offer.md) | 用户在员工门户点击“领取员工证”，怎样把流程交给钱包？ | `kc_action=verifiable_credential_offer:{配置}` | 向用户展示凭证邀约，钱包领取是独立结果 | [OID4VCI](../standards/oid4vci.md)、[KC · 凭证邀约动作](../../docs/guides/server-admin/partials/oid4vci/credential-offer-aia.adoc) |
| [67 钱包通过授权码领取凭证](67-credential-issuance.md) | 钱包需要用户明确同意后才可取得指定的可验证凭证 | `O/auth` → `O/token` → `R/protocol/oid4vc/credential` | 钱包取得签发方返回的凭证 | [OID4VCI](../standards/oid4vci.md)、[AS 元数据 (RFC 8414)](../standards/rfc-8414.md)、[PKCE (RFC 7636)](../standards/rfc-7636.md) |
| [68 预授权码领取凭证](68-credential-preauthorized.md) | 签发方已预先核准资格，钱包如何按邀约领取？ | `O/token` 的 `pre-authorized_code` 分支 | 钱包取得限于本次签发的访问资格，再申请凭证 | [OID4VCI](../standards/oid4vci.md)、[KC · 生成邀约](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L466) |
| [69 出示数字凭证完成登录](69-wallet-presentation.md) | 应用允许用户用数字钱包证明特定属性或身份 | `O/auth` → OID4VP 代理入口与 `direct_post` | 验证方接受钱包出示结果，再继续本域登录 | [OID4VP](../standards/oid4vp.md)、[OIDC Core](../standards/oidc-core.md)、[KC · 钱包登录衔接](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L254) |
| [70 受权应用获取上游身份提供方令牌](70-broker-token.md) | 应用在企业登录后还需要调用上游提供商自己的 API | `POST R/broker/{alias}/token`，V2 | 取得经过授权的上游访问材料，或明确拒绝 | [KC · 上游令牌 API](../../docs/guides/securing-apps/identity-brokering.adoc#L51)、[OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md) |
| [71 Docker Registry v2 授权](71-registry.md) | 开发者使用镜像客户端访问私有仓库，由谁决定可拉取或推送？ | Registry 挑战 → `GET R/protocol/docker-v2/auth` | 镜像客户端取得仓库受限令牌并重试原操作 | [Registry v2](../standards/docker-registry.md)、[Bearer (RFC 6750)](../standards/rfc-6750.md) |
| [72 授权失败、页面过期、重启和多标签页](72-errors-restart.md) | 用户返回旧页面、重复点击或中途超时，应用如何安全收尾？ | 原授权请求、服务端生成的 `L/restart` 或新的 `O/auth` | 明确本次登录是继续、失败还是重新开始 | [OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md)、[BCP 240 (RFC 9700)](../standards/rfc-9700.md)、[KC · 流程重启](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L234) |

### K · 常见变体与接入边界

| 分篇与时序图 | 业务场景 | 发起入口 | 完成标志 | 主要标准与机制 |
| --- | --- | --- | --- | --- |
| [73 只授权访问 API，不请求 OIDC 身份](73-oauth-only.md) | 应用只想取得用户委托的访问权限，不需要充当登录客户端 | `O/auth` + `response_type=code`，不请求 `openid` | 客户端取得访问令牌，不应期待 OIDC ID Token | [OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md)、[PKCE (RFC 7636)](../standards/rfc-7636.md)、[Bearer (RFC 6750)](../standards/rfc-6750.md) |
| [74 指定目标资源与结构化授权请求](74-resource-indicator.md) | 一个客户端能访问多个服务，怎样明确这次申请的资源和权限细节？ | 授权请求的 `resource` 或 `authorization_details` | 签发方按支持的参数和策略限制授权结果 | [资源指示符 (RFC 8707)](../standards/rfc-8707.md)、[RAR (RFC 9396)](../standards/rfc-9396.md)、[OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md) |
| [75 CIMD 与按 URL 标识的客户端接入](75-client-metadata.md) | 应用尚未预先登记，如何在策略允许时通过元数据建立客户端关系？ | `O/auth`，`client_id` 为受信元数据文档 URL | 受理并解析客户端，或阻止进入登录 | [CIMD 草案](../standards/oauth-cimd.md)、[OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md) |
| [76 应用跳转账户中心与自助修改](76-account-self-service.md) | 业务系统不自建个人中心，让用户到 Keycloak 查看和维护资料 | 浏览器打开 `R/account/`，账户应用读取 Account API | 在当前用户的权限范围内查看或修改资料 | [KC · 账户 API](../../docs/guides/server-admin/account-console.adoc)、[OIDC Core](../standards/oidc-core.md) |
| [77 并发登录与会话数量限制](77-concurrent-logins.md) | 用户在新设备登录，策略要求限制同时在线的会话数量 | Browser Flow 中的 User Session Limits 执行项 | 按配置拒绝本次登录或结束较早的会话 | [KC · 会话数量限制](../../docs/guides/server-admin/partials/authentication/flows.adoc#L556)、[OIDC Core](../standards/oidc-core.md)、[OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md) |
| [78 登录提示、语言选择与偏好保存](78-locale-hints.md) | 应用已知语言或账号标识，能否让登录页提前展示正确内容？ | `O/auth` 中的 `ui_locales`、`login_hint`，可选 IdP 提示 | 选定显示语言或预填账号，仍需正常认证 | [OIDC Core](../standards/oidc-core.md)、[KC · 语言选择](../../docs/guides/server-admin/partials/configuring-realms/proc-configuring-internationalization.adoc) |
| [79 安装应用的带外回调兼容页](79-legacy-oob.md) | 维护历史 OOB 客户端时，为什么浏览器只显示结果而没有自动唤起应用？ | 安装应用历史 URI 对应的 `O/oauth/oob` | 浏览器显示兼容结果，未自动建立原生应用会话 | [KC · 带外兼容页](../../docs/guides/securing-apps/partials/oidc/recommendations.adoc#L34)、[OAuth 2.0 (RFC 6749)](../standards/rfc-6749.md) |
| [80 受权应用代建用户与首次激活](80-managed-onboarding.md) | HR 门户要提前建立员工账号，然后让员工本人完成首次登录 | 受权后端 `POST /admin/realms/{realm}/users` 或 SCIM 供应 | 创建用户资源，后续激活与应用登录仍需分开确认 | [KC · 管理 API](../business-domains/25-administration.md)、[OIDC Core](../standards/oidc-core.md) |

<a id="legend"></a>

## 二、读图约定与一次完整登录

实线箭头表示发起动作，虚线箭头表示结果、页面或重定向，`alt` 是互斥分支，`opt` 是按条件执行，`loop` 是重复交互，`par` 表示可能并行的参与方。
浏览器收到 302 或 303 后再访问目标地址，图里的两条箭头不代表 Keycloak 服务器直接请求了应用的回调。
`应用`、`浏览器`、`SPA` 是逻辑角色，可能运行在同一设备；`会话与用户存储` 是模型操作的合称，而非每次都会访问同一张数据库表。

### 如何读标准标记

每个进入 Keycloak 的 HTTP 请求都在箭头末尾标明依据，图中的其他关键交互也按需要标注。
**标记说明这一步适用的协议语义，不表示规范规定了 Keycloak 的 URL、页面、类名或数据库结构。**

| 标记 | 读法 | 具体例子 |
| --- | --- | --- |
| `〔RFC 6749 · OIDC Core · RFC 7636〕` | 同一请求同时涉及多个规范 | [Web 登录第 1.5 步](03-web-code.md#specs) 中，`response_type=code`、`scope=openid` 和 `code_challenge` 分别对应授权码、身份认证和 PKCE |
| `〔KC〕` | 产品自有的交互、接口或内部策略 | [直接注册](21-register-direct.md#specs) 的 `prompt=create` 是标准扩展，但 `/registrations` 和注册表单是 Keycloak 的入口 |
| `〔OIDC Core · KC〕` | 标准消息中带有产品扩展 | [主动改密](27-change-password.md#specs) 通过 OIDC 授权请求传入 `kc_action=UPDATE_PASSWORD`，后一个参数是 Keycloak 自定义的 |
| `〔应用〕` | 应用侧业务规则，不是身份协议的要求 | [组织登录](19-organization.md#specs) 后，订单服务仍要独立核对目标企业与订单归属 |
| `对照：` | 仅作比较或需要额外配置，不作为当前步骤已用该协议的证据 | [后台开户](80-managed-onboarding.md#specs) 用 Admin REST，不应因同样能建用户就标为 SCIM |

点表里的**规范名称**进入本仓库对应的源码分析，点 **§章节号** 跳到规范原文，SAML 的 PDF 链接定位到章节所在页。
草案按对照表注明的版本阅读；RFC 还可能是最佳实践或信息性说明，不能把所有编号都理解为强制要求。
列出实现不等于默认启用、完整支持或通过认证，具体状态见[规范索引](../standards/README.md)与[仓库支持清单](../../docs/guides/securing-apps/specifications.adoc)。

### 从箭头定位到 Java 方法

| 图上看到的内容 | 怎么读 |
| --- | --- |
| `POST /realms/{realm}/login-actions/authenticate` | 方法与路径相对于 Keycloak 的 HTTP 根路径；若根路径为 `/auth`、Realm 为 `corp`，实际路径是 `/auth/realms/corp/login-actions/authenticate` |
| `LoginActionsService.authenticateForm()` | 接收这次表单 POST 的 JAX-RS 方法；后续实际执行的验证器还取决于流程绑定和当前执行项 |
| `TokenEndpoint.processGrantRequest()` → `AuthorizationCodeGrantType.process()` | 同一次 HTTP 请求内部的分派，不是两次网络请求；换成 `grant_type=refresh_token` 则进入 `RefreshTokenGrantType.process()` |
| `GET /callback（应用示例）` 或 `POST {上游 token_endpoint}` | 目标分别由业务应用或上游提供商配置，不是本域 Keycloak 的固定接口 |
| 断点表中的 `1.10`、`2.6` | 第一张图第 10 步、第二张图第 6 步；只有一张图时直接使用步骤号 |

断点表中的箭头串起值得停下来的方法，省略了部分中间调用，不表示每个分支都执行整条链。
图中没有列出所有查询参数、请求头和重定向，登录页提交必须使用当前页面生成的 `form action`，不能只复制路径。
例如密码和 OTP 都可能提交到 [同一个 POST 入口](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407)，要结合 `tab_id`、`execution` 和本次 `session_code` 区分步骤。

### 为什么相同路径会进入不同的类？

| 路径 | 先看哪里 | 再看什么 |
| --- | --- | --- |
| `/realms/{realm}/protocol/openid-connect/auth` | [RealmsResource.getProtocol()](../../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L109) → [OIDCLoginProtocolFactory.createProtocolEndpoint()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolFactory.java#L718) → [OIDCLoginProtocolService.auth()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L152) | [GET](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) 和 [表单 POST](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L116) 都进入 [process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138)，`prompt=create` 改走注册分支 |
| `/realms/{realm}/login-actions/authenticate` | [RealmsResource.getLoginActionsService()](../../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L164) → [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) | [processFlow()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L358) 根据是否提交当前动作，进入 `authenticate()` 或 `authenticationAction()` |
| `/realms/{realm}/protocol/openid-connect/token` | [OIDCLoginProtocolService.token()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L178) → [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) | [checkGrantType()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L235) 按表单里的 `grant_type` 找提供商，见下方 10 个 Grant 的对照表 |
| `/realms/{realm}/protocol/saml` | [GET Redirect](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1023)、[表单 POST](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1038)、[SOAP POST](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1268) | 除了 HTTP 方法，还要看 `Content-Type` 与 SAML 消息类型，区分登录、注销和协议响应 |

### 从订单页面到业务 API

以订单系统为例：`orders-web` 需要登录用户，`orders-api` 需要读取订单权限，回调由 Web 后端接收。

```mermaid
sequenceDiagram
    autonumber
    actor U as 员工
    participant B as 浏览器
    participant W as orders-web 后端
    participant K as Keycloak
    participant A as orders-api
    U->>B: 打开订单详情
    B->>W: GET /orders/42（应用示例）
    W->>W: 保存 state、nonce、verifier 和原站内目标<br/>〔RFC 7636〕
    W-->>B: 302 Location 指向本域授权端点<br/>登记的回调和 S256 challenge
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>response_type=code，scope=openid<br/>〔RFC 6749 · OIDC Core · RFC 7636〕
    alt 已有符合要求的 SSO
        K->>K: CookieAuthenticator.authenticate()<br/>复用现有身份，继续检查授权条件
    else 需要身份交互
        K-->>B: UsernamePasswordForm.authenticate()<br/>200 登录页，本图以本地密码为例
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交表单，使用页面提供的 action<br/>〔KC〕
        opt 需要补充资料
            K-->>B: 302 转向必需动作
            B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>以更新资料为例<br/>〔KC〕
            K-->>B: 200 返回当前动作表单
            B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>提交更新资料的表单<br/>〔KC〕
        end
    end
    opt 本次请求需要用户同意
        K-->>B: 302 进入同意步骤
        B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=OAUTH_GRANT<br/>〔KC〕
        K-->>B: 200 login-oauth-grant.ftl
        B->>K: POST /realms/{realm}/login-actions/consent<br/>LoginActionsService.processConsent()<br/>允许或取消<br/>〔KC〕
    end
    alt 授权失败且回调已受信
        K-->>B: 302 /callback（应用示例）<br/>error、state<br/>〔RFC 6749 · OIDC Core〕
        B->>W: GET /callback（应用示例）<br/>核对 state 并终止对应事务<br/>〔RFC 6749 · OIDC Core〕
    else 授权成功
        K-->>B: OIDCLoginProtocol.authenticated()<br/>302 /callback（应用示例），附 code、state<br/>〔RFC 6749 · OIDC Core〕
        B->>W: GET /callback（应用示例）<br/>〔RFC 6749 · OIDC Core〕
        W->>W: 校验事务关联和预期发行者
        W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>code、verifier、回调与客户端认证<br/>〔RFC 6749 · OIDC Core · RFC 7636〕
        K-->>W: 验证成功才返回令牌集<br/>〔OIDC Core〕
        W->>W: 校验身份令牌并建立应用会话<br/>〔OIDC Core〕
        W->>A: GET /orders/42（业务 API 示例）<br/>Access Token 的受众为 orders-api<br/>〔RFC 6750〕
        A->>A: 验证令牌、受众、角色、租户和资源归属
        A-->>W: 返回允许的数据或明确拒绝
        W-->>B: 返回订单页或无权访问提示
    end
```

### 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 5、19、20、22 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1)；[OIDC Core 1.0](../standards/oidc-core.md) [§3.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1) | 订单应用发起授权码登录，回调与后端换码属于两次独立的协议交互 |
| 3、5、22 | [RFC 7636 · PKCE](../standards/rfc-7636.md) [§4.3](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.3)、[§4.5](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.5)、[§4.6](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.6) | 浏览器带走 `code_challenge`，后端保留并在换码时提交 `code_verifier` |
| 8、10、12、14、16 | [KC · 登录表单](../06-browser-flow.md) | 密码、补资料和同意表单由 Keycloak 托管，业务应用不调用这些表单接口 |
| 17、18 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.2.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2.1)；[OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.6](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.6) | 可信回调上的 `error` 与 `state` 表示授权未成功，不可当成 `code` 使用 |
| 23、24 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.3.3](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.3.3)、[§3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.3.7) | 取得身份令牌后核对发行者、受众、有效期和本次请求的 `nonce` |
| 25 | [RFC 6750 · Bearer](../standards/rfc-6750.md) [§2.1](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1) | 以 Bearer 方式调用目标资源；订单的归属与读权限由 API 自行检查 |

### HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 5 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) |
| 8 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [UsernamePasswordForm.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L56) |
| 10、14 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [AuthenticationManager.nextActionAfterAuthentication()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1111) |
| 12 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [UpdateProfile.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateProfile.java#L69) |
| 16 | `POST /realms/{realm}/login-actions/consent` | [LoginActionsService.processConsent()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1070) |
| 22 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |

图中其他断点：

- 第 6 步：[CookieAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/CookieAuthenticator.java#L54)。
- 第 7 步：[UsernamePasswordForm.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L88)。
- 第 19 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。

### 一次授权请求该有哪些参数

下面是按字段拆行的示意，不是可直接复制的 URL，动态值必须由可信客户端库按每次授权事务产生和校验。

```text
GET /realms/corp/protocol/openid-connect/auth
  client_id=orders-web
  redirect_uri=https://orders.example.org/callback
  response_type=code
  scope=openid profile
  state=<本次请求的随机关联值>
  nonce=<与 ID Token 核对的随机值>
  code_challenge=<由本次 verifier 按 S256 计算>
  code_challenge_method=S256
```

| 修改哪个字段 | 用户体验及约束 | 对应实现 |
| --- | --- | --- |
| 不设置 prompt | 允许按现有会话和策略复用登录 | [06 跨应用单点登录](06-browser-sso.md) |
| `prompt=none` | 不允许交互，无法满足时返回错误 | [07 静默登录与未登录探测](07-silent-login.md) |
| `prompt=login` 或 `max_age` | 主动登录或检查认证时间 | [08 强制重新认证与认证新鲜度](08-reauthentication.md) |
| `prompt=consent` | 请求重新展示同意交互 | [09 首次授权、增量授权与用户拒绝](09-consent.md) |
| `prompt=create` | 在允许注册时直接进入注册 | [21 应用直接发起注册](21-register-direct.md) |
| `acr_values`、`claims` | 表达所需认证等级和强制条件 | [10 提高认证等级（Step-up）](10-step-up.md) |
| `scope` | 选择 OIDC、可选数据范围、组织或离线权限 | [19 组织选择与租户登录](19-organization.md)、[39 离线委托与后台续期](39-offline.md)、[73 只授权访问 API，不请求 OIDC 身份](73-oauth-only.md) |
| `login_hint`、`ui_locales`、`kc_idp_hint` | 提示用户名、语言或外部 IdP，不是身份凭据 | [17 企业 IdP 或社交账号登录](17-identity-broker.md)、[78 登录提示、语言选择与偏好保存](78-locale-hints.md) |
| `kc_action` | 让支持 AIA 的提供商执行一项操作 | [35 AIA 通用分派、取消与失败](35-aia-dispatch.md) |
| `response_type`、`response_mode` | 分别决定返回内容和交付方式 | [60 隐式、混合与无令牌响应](60-implicit-hybrid.md)、[61 授权响应模式：Query、Fragment、Form Post 与 JARM](61-response-modes.md) |
| `request`、`request_uri` | 提交受保护的请求对象或引用 | [62 推送授权请求与签名请求对象（PAR / JAR）](62-par-jar.md) |

不要把每一行拼在同一个请求中，合法组合由协议、客户端配置、特性版本和当前所需动作共同决定。
比如 `prompt=none` 要求禁止交互，不能和要求展示登录页的 `prompt=login` 一起使用。

## 三、从源码注册表反查覆盖范围

### 令牌端点：10 个 Grant 工厂

[当前服务注册表](../../services/src/main/resources/META-INF/services/org.keycloak.protocol.oidc.grants.OAuth2GrantTypeFactory) 列出 10 个工厂。
[TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) 分派的是 `grant_type`，而授权端点的 `response_type` 决定前通道结果，两者不能混为一个参数。

| `grant_type` 实际值 | 主要流程 | 注意事项 | 规范条款 |
| --- | --- | --- | --- |
| `authorization_code` | [03 服务端 Web 应用登录：授权码与 PKCE](03-web-code.md)、[04 单页应用直接换码](04-spa-pkce.md)、[05 移动端与桌面应用登录](05-native-pkce.md) | Web 后端、SPA、原生客户端持有 verifier 的位置不同 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1)；[RFC 7636 · PKCE](../standards/rfc-7636.md) [§4](https://www.rfc-editor.org/rfc/rfc7636.html#section-4) |
| `client_credentials` | [49 服务账号与机器授权](49-client-credentials.md) | 没有浏览器用户身份 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.4](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.4) |
| `urn:ietf:params:oauth:grant-type:uma-ticket` | [53 UMA 权限票据与资源授权](53-uma.md) | 权限票据不是授权码 | [UMA 2.0 Grant](../standards/uma-grant.md) [§3.3](https://docs.kantarainitiative.org/uma/wg/rec-oauth-uma-grant-2.0.html#rfc.section.3.3) |
| `refresh_token` | [38 在线刷新与会话失效](38-refresh.md)、[39 离线委托与后台续期](39-offline.md) | 在线和离线共用授权类型，会话策略不同 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§6](https://www.rfc-editor.org/rfc/rfc6749.html#section-6)；[OIDC Core 1.0](../standards/oidc-core.md) [§12](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.12) |
| `password` | [50 历史密码授权（Direct Grant）](50-direct-grant.md) | 旧式兼容，仅供迁移识别 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.3)；[RFC 9700 · OAuth 安全最佳实践](../standards/rfc-9700.md) [§2.4](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.4) |
| `urn:ietf:params:oauth:grant-type:token-exchange` | [52 标准 Token Exchange V2](52-token-exchange.md)、[63 跨信任域身份授权链与 ID-JAG](63-cross-domain.md) | Provider 和目标受众另有约束 | [RFC 8693 · 令牌交换](../standards/rfc-8693.md) [§2](https://www.rfc-editor.org/rfc/rfc8693.html#section-2) |
| `urn:openid:params:grant-type:ciba` | [48 CIBA 后台发起、独立设备确认](48-ciba.md) | 使用 `auth_req_id` | [OIDC CIBA Core 1.0](../standards/oidc-ciba.md) [§10.1](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html#rfc.section.10.1) |
| `urn:ietf:params:oauth:grant-type:device_code` | [47 设备码授权](47-device-code.md) | 使用 `device_code` 而非用户看到的码 | [RFC 8628 · 设备授权](../standards/rfc-8628.md) [§3.4](https://www.rfc-editor.org/rfc/rfc8628.html#section-3.4) |
| `urn:ietf:params:oauth:grant-type:pre-authorized_code` | [68 预授权码领取凭证](68-credential-preauthorized.md) | 实验性的数字凭证签发路径 | [OpenID4VCI 1.0](../standards/oid4vci.md) [§6.1](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-6.1) |
| `urn:ietf:params:oauth:grant-type:jwt-bearer` | [51 JWT 断言授权与客户端认证](51-jwt-bearer.md)、[63 跨信任域身份授权链与 ID-JAG](63-cross-domain.md) | 用户授权断言不同于客户端认证断言 | [RFC 7523 · JWT Bearer](../standards/rfc-7523.md) [§2.1](https://www.rfc-editor.org/rfc/rfc7523.html#section-2.1) |

实际值参见 [OAuth2Constants](../../core/src/main/java/org/keycloak/OAuth2Constants.java#L78) 和 [PreAuthorizedCodeGrant](../../services/src/main/java/org/keycloak/protocol/oid4vc/model/PreAuthorizedCodeGrant.java)。

### 用户动作：15 个 Required Action 工厂

[注册表](../../services/src/main/resources/META-INF/services/org.keycloak.authentication.RequiredActionFactory) 描述可装配的实现，实际启用情况还受 Realm、提供商和用户条件限制。
下表的动作 ID 和 [AIA 的 `kc_action`、`kc_action_status`](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) 属于 Keycloak，不是 OIDC Core 标准参数。
动作内部仍可使用标准协议，例如登记安全密钥涉及 [WebAuthn §7.1](https://www.w3.org/TR/webauthn-2/#sctn-registering-a-new-credential)，领取数字凭证涉及 [OID4VCI §4](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-4)。
[RequiredActionProvider.initiatedActionSupport()](../../server-spi-private/src/main/java/org/keycloak/authentication/RequiredActionProvider.java#L46) 默认不支持 AIA，因此注册表中的动作并非都能由应用主动发起。

| ID | `kc_action` 支持情况 | 时序说明 |
| --- | --- | --- |
| `UPDATE_PASSWORD` | 支持，受重新认证策略限制 | [27 已登录用户主动改密](27-change-password.md) |
| `UPDATE_PROFILE` | 支持，按资料权限更新 | [28 修改个人资料与更换邮箱](28-profile-email.md) |
| `CONFIGURE_TOTP` | 支持 | [29 登记 OTP 认证器](29-enroll-totp.md) |
| `VERIFY_EMAIL` | 支持，主动触发和自动发信有区别 | [23 注册后验证邮箱与主动重发](23-verify-email.md) |
| `TERMS_AND_CONDITIONS` | 由登录策略安排，不直接支持 AIA | [26 登录中的强制操作、条款与资料校验](26-required-actions.md) |
| `webauthn-register` | 支持，登记第二因素 | [30 登记安全密钥与 Passkey](30-enroll-webauthn.md) |
| `webauthn-register-passwordless` | 支持，登记无密码凭据 | [30 登记安全密钥与 Passkey](30-enroll-webauthn.md) |
| `update_user_locale` | 内部偏好处理，不直接支持 AIA | [78 登录提示、语言选择与偏好保存](78-locale-hints.md) |
| `delete_account` | 支持，要求主动重新认证和对应用户权限 | [34 用户主动删除账号](34-delete-account.md) |
| `delete_credential:{id}` | 参数化，指定要移除的一个凭据 | [32 移除已登记凭据](32-remove-credential.md) |
| `VERIFY_PROFILE` | 检查用户资料规则，不直接支持 AIA | [26 登录中的强制操作、条款与资料校验](26-required-actions.md) |
| `CONFIGURE_RECOVERY_AUTHN_CODES` | 支持，需相应能力 | [31 生成并保存恢复码](31-enroll-recovery.md) |
| `UPDATE_EMAIL` | 支持，取决于字段与邮箱验证配置 | [28 修改个人资料与更换邮箱](28-profile-email.md) |
| `idp_link:{alias}` | 参数化，关联上游身份 | [33 绑定与解除第三方账号](33-link-identity.md) |
| `verifiable_credential_offer:{配置}` | 参数化，依赖 OID4VCI | [66 业务应用发起数字凭证邀约](66-credential-offer.md) |

AIA 的共同入口和取消逻辑见 [35 AIA 通用分派、取消与失败](35-aia-dispatch.md) 及 [仓库 AIA 指南](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc)。

## 四、如何对照源码验证一条时序

1. 在隔离 Realm 选一个测试客户端，从 [应用回调白名单与授权请求](../05-authorization.md) 开始，核实实际 `issuer`、`client_id`、流程开关和目标受众。
2. 打开浏览器网络记录并保留跨页面导航，识别应用、Keycloak 和上游 IdP 三组来源，后端换码和后通道通知需要在对应服务器观察。
3. 从 [会话对象](../11-session-models.md) 区分认证进度、用户 SSO 会话、客户端会话和应用自己保存的会话，必要时对照 [登录页面](../13-default-pages.md)。
4. 对每篇的验收场景同时检查用户界面、协议结果和实际持久化状态，既测试正常完成，也测试拒绝、取消、过期或权限不足。
5. 参照 [测试运行指南](../10-tests.md) 选择相应模块，`tests/`、`testsuite/` 和单独的功能模块有不同运行前提，不要把测试方法链接当成已通过的运行记录。

不要保存或在排障记录中粘贴原始密码、Cookie、重置链接、授权码、PKCE verifier、恢复码和完整令牌。
源码引用和时序图是静态阅读结果，实际部署的协议互操作、用户界面、权限和会话行为仍需单独验证。

<a id="by-standard"></a>

## 五、从标准与规范反查场景

下表按分篇的标注反查场景，点击流程编号直接打开该篇的「标准与规范对照」。
“对应流程编号”包含时序图中画出的可选分支，例如后通道通知仅在客户端已配置时执行。
“条件或对照”列表示需要额外条件才适用，或用于说明另一种做法，不表示图中已执行该协议。
Keycloak 自有流程不计作外部规范，完整的产品与协议索引见 [standards](../standards/README.md)。

| 规范与实现专题 | 对应流程编号 | 条件或对照 |
| --- | --- | --- |
| [OIDC Core 1.0](../standards/oidc-core.md) | [03](03-web-code.md#specs)、[04](04-spa-pkce.md#specs)、[05](05-native-pkce.md#specs)、[06](06-browser-sso.md#specs)、[07](07-silent-login.md#specs)、[08](08-reauthentication.md#specs)、[09](09-consent.md#specs)、[10](10-step-up.md#specs)、[12](12-passkey-login.md#specs)、[14](14-ldap-login.md#specs)、[15](15-kerberos.md#specs)、[16](16-x509.md#specs)、[17](17-identity-broker.md#specs)、[18](18-first-broker-login.md#specs)、[19](19-organization.md#specs)、[20](20-register-from-login.md#specs)、[21](21-register-direct.md#specs)、[23](23-verify-email.md#specs)、[26](26-required-actions.md#specs)、[27](27-change-password.md#specs)、[28](28-profile-email.md#specs)、[29](29-enroll-totp.md#specs)、[30](30-enroll-webauthn.md#specs)、[31](31-enroll-recovery.md#specs)、[32](32-remove-credential.md#specs)、[33](33-link-identity.md#specs)、[34](34-delete-account.md#specs)、[35](35-aia-dispatch.md#specs)、[37](37-userinfo.md#specs)、[39](39-offline.md#specs)、[60](60-implicit-hybrid.md#specs)、[66](66-credential-offer.md#specs)、[69](69-wallet-presentation.md#specs)、[76](76-account-self-service.md#specs)、[77](77-concurrent-logins.md#specs)、[78](78-locale-hints.md#specs)、[80](80-managed-onboarding.md#specs) | — |
| [OIDC Discovery 1.0](../standards/oidc-discovery.md) | [01](01-discovery.md#specs)、[02](02-client-registration.md#specs)、[40](40-session-iframe.md#specs) | — |
| [OIDC Dynamic Client Registration 1.0](../standards/oidc-registration.md) | [02](02-client-registration.md#specs) | — |
| [OIDC Session Management 1.0](../standards/oidc-session.md) | [40](40-session-iframe.md#specs) | — |
| [OIDC RP-Initiated Logout 1.0](../standards/oidc-rp-logout.md) | [43](43-rp-logout.md#specs)、[44](44-frontchannel-logout.md#specs) | — |
| [OIDC Front-Channel Logout 1.0](../standards/oidc-frontchannel.md) | [44](44-frontchannel-logout.md#specs) | — |
| [OIDC Back-Channel Logout 1.0](../standards/oidc-backchannel.md) | [42](42-revoke-consent.md#specs)、[45](45-backchannel-logout.md#specs)、[46](46-session-end.md#specs) | — |
| [OIDC CIBA Core 1.0](../standards/oidc-ciba.md) | [48](48-ciba.md#specs) | — |
| [Initiating User Registration via OIDC 1.0](../standards/oidc-prompt-create.md) | [21](21-register-direct.md#specs) | [20](20-register-from-login.md#specs)、[22](22-organization-invite.md#specs) |
| [OAuth Multiple Response Type Encoding Practices](../standards/oauth-response-types.md) | [60](60-implicit-hybrid.md#specs)、[61](61-response-modes.md#specs) | — |
| [OAuth Form Post Response Mode](../standards/oauth-form-post.md) | [61](61-response-modes.md#specs) | — |
| [JARM · JWT 授权响应模式](../standards/jarm.md) | [61](61-response-modes.md#specs) | — |
| [OAuth 跨域身份与授权链（草案 -17）](../standards/oauth-chaining.md) | [63](63-cross-domain.md#specs) | — |
| [Identity Assertion JWT Grant（草案 -01）](../standards/oauth-id-jag.md) | — | [63](63-cross-domain.md#specs) |
| [Client ID Metadata Document（草案 -00）](../standards/oauth-cimd.md) | [75](75-client-metadata.md#specs) | — |
| [W3C WebAuthn Level 2](../standards/webauthn-2.md) | [12](12-passkey-login.md#specs)、[30](30-enroll-webauthn.md#specs) | — |
| [UMA 2.0 Grant](../standards/uma-grant.md) | [53](53-uma.md#specs) | — |
| [UMA 2.0 Federated Authorization](../standards/uma-federated.md) | [53](53-uma.md#specs) | — |
| [OpenID AuthZEN Authorization API 1.0](../standards/authzen.md) | [54](54-authzen.md#specs) | — |
| [OpenID4VCI 1.0](../standards/oid4vci.md) | [66](66-credential-offer.md#specs)、[67](67-credential-issuance.md#specs)、[68](68-credential-preauthorized.md#specs) | — |
| [OpenID4VP 1.0](../standards/oid4vp.md) | [69](69-wallet-presentation.md#specs) | — |
| [SAML 2.0 Core](../standards/saml-2.md) | [55](55-saml-sp.md#specs)、[57](57-saml-artifact.md#specs)、[58](58-saml-slo.md#specs) | — |
| [SAML 2.0 Bindings](../standards/saml-bindings.md) | [55](55-saml-sp.md#specs)、[56](56-saml-idp.md#specs)、[57](57-saml-artifact.md#specs)、[58](58-saml-slo.md#specs)、[59](59-saml-ecp.md#specs) | — |
| [SAML 2.0 Profiles](../standards/saml-profiles.md) | [55](55-saml-sp.md#specs)、[56](56-saml-idp.md#specs)、[57](57-saml-artifact.md#specs)、[58](58-saml-slo.md#specs)、[59](59-saml-ecp.md#specs) | — |
| [Distribution Registry v2 Token Authentication](../standards/docker-registry.md) | [71](71-registry.md#specs) | — |
| [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) | [03](03-web-code.md#specs)、[04](04-spa-pkce.md#specs)、[05](05-native-pkce.md#specs)、[06](06-browser-sso.md#specs)、[07](07-silent-login.md#specs)、[08](08-reauthentication.md#specs)、[09](09-consent.md#specs)、[10](10-step-up.md#specs)、[14](14-ldap-login.md#specs)、[17](17-identity-broker.md#specs)、[19](19-organization.md#specs)、[20](20-register-from-login.md#specs)、[21](21-register-direct.md#specs)、[26](26-required-actions.md#specs)、[38](38-refresh.md#specs)、[39](39-offline.md#specs)、[46](46-session-end.md#specs)、[49](49-client-credentials.md#specs)、[50](50-direct-grant.md#specs)、[60](60-implicit-hybrid.md#specs)、[62](62-par-jar.md#specs)、[64](64-dpop.md#specs)、[65](65-mtls.md#specs)、[70](70-broker-token.md#specs)、[72](72-errors-restart.md#specs)、[73](73-oauth-only.md#specs)、[74](74-resource-indicator.md#specs)、[75](75-client-metadata.md#specs)、[76](76-account-self-service.md#specs)、[77](77-concurrent-logins.md#specs)、[79](79-legacy-oob.md#specs) | [24](24-forgot-password.md#specs) |
| [RFC 6750 · Bearer](../standards/rfc-6750.md) | [04](04-spa-pkce.md#specs)、[36](36-api-access.md#specs)、[37](37-userinfo.md#specs)、[38](38-refresh.md#specs)、[39](39-offline.md#specs)、[49](49-client-credentials.md#specs)、[52](52-token-exchange.md#specs)、[71](71-registry.md#specs)、[73](73-oauth-only.md#specs) | [70](70-broker-token.md#specs) |
| [RFC 7009 · 令牌撤销](../standards/rfc-7009.md) | [41](41-revocation.md#specs) | — |
| [RFC 7636 · PKCE](../standards/rfc-7636.md) | [03](03-web-code.md#specs)、[04](04-spa-pkce.md#specs)、[05](05-native-pkce.md#specs)、[06](06-browser-sso.md#specs)、[07](07-silent-login.md#specs)、[20](20-register-from-login.md#specs)、[21](21-register-direct.md#specs)、[39](39-offline.md#specs)、[62](62-par-jar.md#specs)、[64](64-dpop.md#specs)、[67](67-credential-issuance.md#specs)、[72](72-errors-restart.md#specs)、[73](73-oauth-only.md#specs)、[74](74-resource-indicator.md#specs)、[76](76-account-self-service.md#specs) | — |
| [RFC 8252 · 原生应用最佳实践](../standards/rfc-8252.md) | [05](05-native-pkce.md#specs) | [79](79-legacy-oob.md#specs) |
| [RFC 9700 · OAuth 安全最佳实践](../standards/rfc-9700.md) | [04](04-spa-pkce.md#specs)、[38](38-refresh.md#specs)、[50](50-direct-grant.md#specs)、[60](60-implicit-hybrid.md#specs)、[72](72-errors-restart.md#specs) | — |
| [RFC 9207 · 授权响应发行者](../standards/rfc-9207.md) | [03](03-web-code.md#specs) | — |
| [RFC 7515 · JWS](../standards/rfc-7515.md) | [36](36-api-access.md#specs) | — |
| [RFC 7517 · JWK / JWKS](../standards/rfc-7517.md) | [01](01-discovery.md#specs)、[36](36-api-access.md#specs) | — |
| [RFC 7519 · JWT](../standards/rfc-7519.md) | [36](36-api-access.md#specs) | — |
| [RFC 7521 · OAuth 断言框架](../standards/rfc-7521.md) | [51](51-jwt-bearer.md#specs) | — |
| [RFC 7523 · JWT Bearer](../standards/rfc-7523.md) | [51](51-jwt-bearer.md#specs)、[63](63-cross-domain.md#specs) | — |
| [RFC 7591 · 动态注册](../standards/rfc-7591.md) | [02](02-client-registration.md#specs) | [21](21-register-direct.md#specs) |
| [RFC 7592 · 注册管理](../standards/rfc-7592.md) | [02](02-client-registration.md#specs) | — |
| [RFC 7643 · SCIM Schema](../standards/rfc-7643.md) | — | [80](80-managed-onboarding.md#specs) |
| [RFC 7644 · SCIM Protocol](../standards/rfc-7644.md) | — | [25](25-admin-action-email.md#specs)、[34](34-delete-account.md#specs)、[80](80-managed-onboarding.md#specs) |
| [RFC 7662 · 令牌内省](../standards/rfc-7662.md) | [36](36-api-access.md#specs)、[41](41-revocation.md#specs) | — |
| [RFC 8176 · AMR 值](../standards/rfc-8176.md) | — | [10](10-step-up.md#specs) |
| [RFC 8414 · 授权服务器元数据](../standards/rfc-8414.md) | [67](67-credential-issuance.md#specs) | — |
| [RFC 8628 · 设备授权](../standards/rfc-8628.md) | [47](47-device-code.md#specs) | — |
| [RFC 8693 · 令牌交换](../standards/rfc-8693.md) | [52](52-token-exchange.md#specs)、[63](63-cross-domain.md#specs) | — |
| [RFC 8705 · OAuth mTLS](../standards/rfc-8705.md) | [65](65-mtls.md#specs) | — |
| [RFC 8707 · 资源指示符](../standards/rfc-8707.md) | [74](74-resource-indicator.md#specs) | — |
| [RFC 9101 · JAR](../standards/rfc-9101.md) | [62](62-par-jar.md#specs) | — |
| [RFC 9126 · PAR](../standards/rfc-9126.md) | [62](62-par-jar.md#specs) | — |
| [RFC 9396 · RAR](../standards/rfc-9396.md) | [74](74-resource-indicator.md#specs) | [67](67-credential-issuance.md#specs) |
| [RFC 9440 · 证书转发头](../standards/rfc-9440.md) | — | [16](16-x509.md#specs)、[65](65-mtls.md#specs) |
| [RFC 9449 · DPoP](../standards/rfc-9449.md) | [64](64-dpop.md#specs) | — |
| [RFC 4120 · Kerberos V5](../standards/rfc-4120.md) | [15](15-kerberos.md#specs) | — |
| [RFC 4178 · SPNEGO](../standards/rfc-4178.md) | [15](15-kerberos.md#specs) | — |
| [RFC 4226 · HOTP](../standards/rfc-4226.md) | [11](11-otp-login.md#specs) | — |
| [RFC 4511 · LDAPv3](../standards/rfc-4511.md) | [14](14-ldap-login.md#specs) | — |
| [RFC 4559 · HTTP Negotiate](../standards/rfc-4559.md) | [15](15-kerberos.md#specs) | — |
| [RFC 5280 · X.509 PKI](../standards/rfc-5280.md) | [16](16-x509.md#specs) | — |
| [RFC 6238 · TOTP](../standards/rfc-6238.md) | [11](11-otp-login.md#specs)、[29](29-enroll-totp.md#specs) | [13](13-recovery-code.md#specs) |
