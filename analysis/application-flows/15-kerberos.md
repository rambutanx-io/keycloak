# 15｜企业桌面单点登录

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**员工已经登录企业桌面，浏览器能否静默完成域身份验证？**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` → HTTP Negotiate。
- 前提：已配置 Kerberos 或 LDAP 集成、服务主体、浏览器协商策略及 Browser Flow 的 SPNEGO 执行项。
- 结果：Kerberos 主体映射为 Keycloak 用户。

## 背景介绍

员工登录域内工作站时已经完成了一次企业身份验证，再打开每个内网站点都要求输入域密码会重复打断工作。
在受管浏览器和服务主体配置正确的环境中，浏览器可以通过 Negotiate 向 Keycloak 证明当前域身份。

## 使用场景

- **办公网无感进入门户**：员工登录公司电脑后第一次打开门户，即使当前浏览器还没有 Keycloak 会话，也可能凭已有 Kerberos 票据完成认证。
- **混合终端接入**：同一门户还要服务未加入域的电脑，管理员可根据策略配置表单作为备用路径；若需求只是让员工用目录密码登录，可直接看[LDAP 登录](14-ldap-login.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1) | 触发协商的是访问本域授权端点的浏览器请求 |
| 3、6 | [RFC 4559 · HTTP Negotiate](../standards/rfc-4559.md) [§4.1](https://www.rfc-editor.org/rfc/rfc4559.html#section-4.1)、[§4.2](https://www.rfc-editor.org/rfc/rfc4559.html#section-4.2) | 浏览器处理 HTTP `WWW-Authenticate: Negotiate` 挑战，在原请求地址提交协商数据 |
| 4、5 | [RFC 4120 · Kerberos V5](../standards/rfc-4120.md) [§3.3](https://www.rfc-editor.org/rfc/rfc4120.html#section-3.3)、[§3.2](https://www.rfc-editor.org/rfc/rfc4120.html#section-3.2) | 域身份与服务票据由 Kerberos 体系提供，浏览器可复用已有票据 |
| 6、7 | [RFC 4178 · SPNEGO](../standards/rfc-4178.md) [§3](https://www.rfc-editor.org/rfc/rfc4178.html#section-3) | SPNEGO 在 GSS 层选择安全机制，和 HTTP 头部传输分层 |
| 11 | [KC · 桌面协商接入](../../docs/guides/server-admin/partials/authentication/kerberos.adoc) | 不支持协商时是否有备用表单由本域执行项要求决定 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant KD as Kerberos 服务
    participant S as 会话与用户存储
    U->>B: 从桌面打开应用并被引导至 Keycloak
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>普通浏览器授权请求<br/>〔OIDC Core〕
    K-->>B: SpnegoAuthenticator.challengeNegotiation()<br/>401 WWW-Authenticate: Negotiate<br/>〔RFC 4559〕
    alt 浏览器具备相应域身份
        B->>KD: 通过操作系统取得或复用服务票据<br/>〔RFC 4120〕
        KD-->>B: 返回可用于目标服务的票据结果<br/>〔RFC 4120〕
        B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>带 Authorization: Negotiate 重试受挑战的原地址<br/>〔RFC 4559 · RFC 4178〕
        K->>K: SPNEGOAuthenticator.establishContext()<br/>通过 GSS 上下文验证<br/>〔RFC 4178〕
        K->>S: KerberosFederationProvider.findOrCreateAuthenticatedUser()<br/>查找或映射 Kerberos 主体
        S-->>K: 对应的 Realm 用户
        K-->>B: 按流程继续额外验证或返回应用
    else 浏览器不具备协商条件
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>可选 SPNEGO 挑战页提交备用表单<br/>〔KC〕
        K-->>B: 显示表单或终止登录
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [SpnegoAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/SpnegoAuthenticator.java#L64) |
| 6 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [SpnegoAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/SpnegoAuthenticator.java#L64) → [UserStorageManager.getUserByCredential()](../../model/storage-private/src/main/java/org/keycloak/storage/UserStorageManager.java#L226) |
| 11 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [SpnegoAuthenticator.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/SpnegoAuthenticator.java#L58) |

图中其他断点：

- 第 3 步：[SpnegoAuthenticator.challengeNegotiation()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/SpnegoAuthenticator.java#L127)。

## 关键判断与应用处理

这里的 Negotiate 指浏览器与 Keycloak 间的认证，不是业务 API 的 Bearer 令牌。
是否能退回表单取决于替代执行项。
不要假定支持 NTLM，参见 [Kerberos 管理指南](../../docs/guides/server-admin/partials/authentication/kerberos.adoc)。

## 源码与验证

- [SpnegoAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/SpnegoAuthenticator.java#L64) → [SPNEGOAuthenticator.establishContext()](../../federation/kerberos/src/main/java/org/keycloak/federation/kerberos/impl/SPNEGOAuthenticator.java#L160) → [KerberosFederationProvider.findOrCreateAuthenticatedUser()](../../federation/kerberos/src/main/java/org/keycloak/federation/kerberos/KerberosFederationProvider.java#L252)。
- 参考 [KerberosStandaloneTest.spnegoLoginTest()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/federation/kerberos/KerberosStandaloneTest.java#L109) 与 [KerberosLdapTest.spnegoLoginTest()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/federation/kerberos/KerberosLdapTest.java#L84)。

验收：比较已有域登录和未加入域的浏览器，确认失败路径与既定的备用登录策略一致。
