# 56｜SAML IdP 发起登录（对照）

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**企业门户直接打开某一业务应用，不由 SP 先生成请求**

- 入口：`GET R/protocol/saml/clients/{url-name}`。
- 前提：目标配置 IDP Initiated SSO URL Name，SP 明确允许此类无先行 AuthnRequest 的登录。
- 结果：Keycloak 主动向目标 SP 交付 SAML 响应。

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
    B->>K: GET R/protocol/saml/clients/{url-name}
    K->>S: 查目标客户端与登记的 ACS
    alt 客户端或目标绑定不可用
        K-->>B: 返回错误，不向任意地址发送断言
    else 允许主动登录
        K->>S: 建立认证事务或复用当前身份
        opt 需要交互
            K-->>B: 返回登录页
            B->>K: 完成认证
        end
        K-->>B: 返回向 SP 投递的响应
        B->>RP: 将 SAMLResponse 交给 ACS
        RP->>RP: 按允许的主动登录配置验证断言
        RP-->>B: 成功后建立应用会话，否则拒绝
    end
```

## 关键判断与应用处理

这是门户或 IdP 入口，单列用来与 [55 SAML SP 发起浏览器单点登录](55-saml-sp.md) 区分。
`url-name` 是配置的 URL 名，不是内部 UUID。
未先发请求的 SP 不能照搬原请求 ID 比对，应按专门策略校验来源、受众、目的地与重放防护。

## 源码与验证

- [SamlService.idpInitiatedSSO()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1108) → [SamlService.getUrlAndBindingForIdpInitiatedSso()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1148) → [SamlProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L488)。
- [IdpInitiatedLoginTest.testIdpInitiatedLoginPost()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/saml/IdpInitiatedLoginTest.java#L66) 与 [配置说明](../../docs/guides/server-admin/partials/managing-clients/saml/idp-initiated-login.adoc)。

验收：确认目标 URL 名、优先绑定和允许的站内返回地址，SP 不支持该模式时回到标准 SP 发起流程。
