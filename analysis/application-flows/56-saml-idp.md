# 56｜SAML IdP 发起登录（对照）

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**企业门户直接打开某一业务应用，不由 SP 先生成请求**

- 入口：`GET /realms/{realm}/protocol/saml/clients/{url-name}`。
- 前提：目标配置 IDP Initiated SSO URL Name，SP 明确允许此类无先行 AuthnRequest 的登录。
- 结果：Keycloak 主动向目标 SP 交付 SAML 响应。

## 背景介绍

员工可能习惯先进入统一门户，再从应用目录打开工资或培训系统，此时目标应用还没有发出自己的认证请求。
身份提供方（IdP）可以按已配置的目标主动发送 SAML 响应，前提是接收方明确允许这类没有原始请求可供关联的登录。

## 使用场景

- **门户应用磁贴**：员工点击“工资查询”，门户将浏览器引到预先配置的应用入口，Keycloak 选择登记的接收地址，工资系统校验断言后建立自己的会话。
- **旧系统接入验收**：管理员发现门户入口失败，但从业务系统首页进入正常，应先确认 SP 是否要求关联自己发出的请求；若要求，门户应改链接到[SP 发起入口](55-saml-sp.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、7 | [KC · 门户启动地址](../../docs/guides/server-admin/partials/managing-clients/saml/idp-initiated-login.adoc) | 门户 URL 名及登录表单由 Keycloak 提供，不是标准定义的 SP 请求 |
| 8、9、10 | [SAML 2.0 Profiles](../standards/saml-profiles.md) [§4.1.5](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf#page=20)；[SAML 2.0 Bindings](../standards/saml-bindings.md) [§3.5](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf#page=21) | IdP 主动发送未由 SP 请求的响应，示例使用 HTTP POST，接收方须支持该模式 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant RP as SAML 应用
    U->>B: 在企业门户点击目标应用
    B->>K: GET /realms/{realm}/protocol/saml/clients/{client}<br/>SamlService.idpInitiatedSSO()<br/>client 为配置的 URL 名，可带 RelayState<br/>〔KC〕
    K->>S: SamlService.getUrlAndBindingForIdpInitiatedSso()<br/>选择客户端允许的 ACS 和响应绑定
    alt 客户端或目标绑定不可用
        K-->>B: 返回错误，不向任意地址发送断言
    else 允许主动登录
        K->>S: SamlService.getOrCreateLoginSessionForIdpInitiatedSso()<br/>建立登录事务，检查是否已有 SSO
        opt 需要交互
            K-->>B: 返回登录页
            B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交当前验证步骤<br/>〔KC〕
        end
        K-->>B: SamlProtocol.authenticated()<br/>生成发往目标 SP 的响应，本例为 POST Binding<br/>〔SAML Profiles · SAML Bindings〕
        B->>RP: POST {SP 的 ACS 地址}（配置地址）<br/>提交 SAMLResponse 和适用的 RelayState<br/>〔SAML Profiles · SAML Bindings〕
        RP->>RP: 按允许的主动登录配置验证断言<br/>〔SAML Profiles · SAML Bindings〕
        RP-->>B: 成功后建立应用会话，否则拒绝
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/protocol/saml/clients/{client}` | [SamlService.idpInitiatedSSO()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1108) → [SamlService.getUrlAndBindingForIdpInitiatedSso()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1148) |
| 7 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |

图中其他断点：

- 第 5 步：[SamlService.getOrCreateLoginSessionForIdpInitiatedSso()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1177)。

## 关键判断与应用处理

这是门户或 IdP 入口，单列用来与 [55 SAML SP 发起浏览器单点登录](55-saml-sp.md) 区分。
`url-name` 是配置的 URL 名，不是内部 UUID。
未先发请求的 SP 不能照搬原请求 ID 比对，应按专门策略校验来源、受众、目的地与重放防护。

## 源码与验证

- [SamlService.idpInitiatedSSO()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1108) → [SamlService.getUrlAndBindingForIdpInitiatedSso()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1148) → [SamlProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L488)。
- [IdpInitiatedLoginTest.testIdpInitiatedLoginPost()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/saml/IdpInitiatedLoginTest.java#L66) 与 [配置说明](../../docs/guides/server-admin/partials/managing-clients/saml/idp-initiated-login.adoc)。

验收：确认目标 URL 名、优先绑定和允许的站内返回地址，SP 不支持该模式时回到标准 SP 发起流程。
