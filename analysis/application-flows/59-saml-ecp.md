# 59｜SAML ECP 非浏览器场景

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**支持增强客户端规范的企业终端如何取得 SAML 身份结果？**

- 入口：SOAP `POST /realms/{realm}/protocol/saml`。
- 前提：部署和终端均支持该 Profile，客户端、消息签名与 ECP 认证流程已配置。
- 结果：增强客户端中转 SAML 结果，由 SP 验证。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant RP as SAML 应用
    participant K as Keycloak
    participant S as 会话与用户存储
    C->>RP: GET /reports（SP 示例）<br/>声明支持 PAOS / ECP
    RP-->>C: 返回用于认证的 SAML 请求与接收服务信息
    C->>C: 选择受信 IdP，保存请求上下文
    C->>K: POST /realms/{realm}/protocol/saml<br/>SamlService.soapBinding()<br/>SOAP 请求，Content-Type 为 application/soap+xml 或 text/xml
    K->>K: SamlEcpProfileService.authenticate()<br/>解析 SOAP，检查客户端是否允许 ECP
    K->>S: SamlEcpProfileService.newBrowserAuthentication()<br/>被动认证，标记为临时用户会话
    alt 请求或认证不符合配置
        K-->>C: 返回错误或 SOAP Fault
        C->>C: 放弃本次访问
    else 生成身份响应
        K-->>C: 返回包含 SAML 结果与响应接收地址的 SOAP 消息
        C->>C: 检查目标接收服务与原上下文
        C->>RP: POST {SP 的响应接收地址}（配置地址）<br/>转发经过确认的响应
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
