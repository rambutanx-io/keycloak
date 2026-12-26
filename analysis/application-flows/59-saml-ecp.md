# 59｜SAML ECP 非浏览器场景

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**支持增强客户端规范的企业终端如何取得 SAML 身份结果？**

- 入口：SOAP `POST /realms/{realm}/protocol/saml`。
- 前提：部署和终端均支持该 Profile，客户端、消息签名与 ECP 认证流程已配置。
- 结果：增强客户端中转 SAML 结果，由 SP 验证。

## 背景介绍

某些存量桌面程序需要访问受 SAML 保护的资源，却不能像普通网页那样依靠浏览器完成跳转和表单提交。
增强客户端或代理（ECP）必须理解服务提供方的认证请求，并能在受信的接收方之间传递 SOAP 消息。

## 使用场景

- **兼容企业桌面工具**：既有报表客户端与报表服务都支持 ECP 时，程序接收认证请求、选择企业 IdP，再把经过目标检查的响应交还报表服务。
- **评估终端升级**：旧工具新增的登录要求无法通过现有 ECP 认证流程完成时，应评估服务是否支持[SAML 浏览器登录](55-saml-sp.md)或[原生 OIDC 接入](05-native-pkce.md)，而不是让终端模拟网页表单。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1、2、11 | [SAML 2.0 Profiles](../standards/saml-profiles.md) [§4.2](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf#page=21)；[SAML 2.0 Bindings](../standards/saml-bindings.md) [§3.3](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf#page=13) | SP 与增强客户端间使用 ECP 的 PAOS 交互，终端按已确认的地址交回响应 |
| 4、9 | [SAML 2.0 Bindings](../standards/saml-bindings.md) [§3.2](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf#page=9)；[SAML 2.0 Profiles](../standards/saml-profiles.md) [§4.2](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf#page=21) | 终端与 IdP 之间使用 SOAP；同一 SAML 端点的表单 POST 不代表 SOAP Binding |
| 6 | [KC · 会话实现](../11-session-models.md) | 当前实现把 ECP 用户会话标记为临时状态 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant RP as SAML 应用
    participant K as Keycloak
    participant S as 会话与用户存储
    C->>RP: GET /reports（SP 示例）<br/>声明支持 PAOS / ECP<br/>〔SAML Profiles · SAML Bindings〕
    RP-->>C: 返回用于认证的 SAML 请求与接收服务信息<br/>〔SAML Profiles · SAML Bindings〕
    C->>C: 选择受信 IdP，保存请求上下文
    C->>K: POST /realms/{realm}/protocol/saml<br/>SamlService.soapBinding()<br/>SOAP 请求，Content-Type 为 application/soap+xml 或 text/xml<br/>〔SAML Bindings · SAML Profiles〕
    K->>K: SamlEcpProfileService.authenticate()<br/>解析 SOAP，检查客户端是否允许 ECP
    K->>S: SamlEcpProfileService.newBrowserAuthentication()<br/>被动认证，标记为临时用户会话<br/>〔KC〕
    alt 请求或认证不符合配置
        K-->>C: 返回错误或 SOAP Fault
        C->>C: 放弃本次访问
    else 生成身份响应
        K-->>C: 返回包含 SAML 结果与响应接收地址的 SOAP 消息<br/>〔SAML Bindings · SAML Profiles〕
        C->>C: 检查目标接收服务与原上下文
        C->>RP: POST {SP 的响应接收地址}（配置地址）<br/>转发经过确认的响应<br/>〔SAML Profiles · SAML Bindings〕
        RP-->>C: 验证断言后允许访问或拒绝
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 4 | `POST /realms/{realm}/protocol/saml` | [SamlService.soapBinding()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1268) → [SamlEcpProfileService.authenticate()](../../services/src/main/java/org/keycloak/protocol/saml/profile/ecp/SamlEcpProfileService.java#L69) |

图中其他断点：

- 第 6 步：[SamlEcpProfileService.newBrowserAuthentication()](../../services/src/main/java/org/keycloak/protocol/saml/profile/ecp/SamlEcpProfileService.java#L126)。

## 关键判断与应用处理

这是 SOAP 交互而非普通浏览器 POST 表单，不能用 OIDC 令牌端点替代。
[SAML 规范对照](../standards/saml-2.md) 并未承诺所有客户端都能使用所有绑定。
认证要求若无法由该协议承载应停止，不在终端模拟网页步骤。

## 源码与验证

- [SamlService.soapBinding()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1268) → [SamlEcpProfileService.authenticate()](../../services/src/main/java/org/keycloak/protocol/saml/profile/ecp/SamlEcpProfileService.java#L69) → [SamlEcpProfileService.loginRequest()](../../services/src/main/java/org/keycloak/protocol/saml/profile/ecp/SamlEcpProfileService.java#L106)。
- [SOAPBindingTest.soapBindingAuthnWithSignatureTest()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/saml/SOAPBindingTest.java#L69) 提供服务端 SOAP 请求证据，外部终端仍需互操作测试。

验收：区分 SOAP 层错误、SAML 协议状态和 SP 自身登录状态，分别检查请求方与接收地址约束。
