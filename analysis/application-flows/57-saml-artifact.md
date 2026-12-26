# 57｜SAML Artifact 后端解析

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**不把完整的 SAML 响应经浏览器传递时，SP 怎样取得断言？**

- 入口：前通道 `SAMLart` → 后端 `POST /realms/{realm}/protocol/saml/resolve`。
- 前提：双方支持 Artifact Binding，已配置可信解析服务和请求方身份。
- 结果：SP 收到 ArtifactResponse 并验证其中的登录结果。

## 背景介绍

传统 SAML 浏览器登录常把完整响应交给浏览器转送，有些企业集成则要求浏览器只携带短期引用。
Artifact Binding 让接收应用的服务器再向身份提供方解析引用，代价是两端必须具备受信的后端连接和解析能力。

## 使用场景

- **受控传递员工属性**：人力系统希望避免完整的身份响应经过浏览器表单，双方支持 Artifact 时，浏览器只交付引用，由人力系统后端取得断言并校验。
- **迁移应用网络区域**：业务页面能收到 `SAMLart` 却无法建立登录，运维人员要另外检查 SP 到解析服务的网络和身份配置，不能套用[浏览器直接提交响应](55-saml-sp.md)的排查方式。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3 | [SAML 2.0 Profiles](../standards/saml-profiles.md) [§4.1](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf#page=14)；[SAML 2.0 Bindings](../standards/saml-bindings.md) [§3.4](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf#page=15) | 本例仍从浏览器 SSO 请求开始，响应改用 Artifact 引用 |
| 5 | [KC · 登录表单](../06-browser-flow.md) | 登录校验发生在 IdP 本地，不向 SP 转发密码 |
| 7、8 | [SAML 2.0 Bindings](../standards/saml-bindings.md) [§3.6](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf#page=26) | 前通道传递 `SAMLart`，它是消息引用，不是授权码或完整断言 |
| 9、11 | [SAML 2.0 Core](../standards/saml-2.md) [§3.5](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf#page=55)；[SAML 2.0 Bindings](../standards/saml-bindings.md) [§3.2](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf#page=9) | SP 在后端以 SOAP 发送 `ArtifactResolve`，取得 `ArtifactResponse` 后仍需验证实际协议结果 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant RP as SAML 应用
    participant K as Keycloak
    participant O as 一次性数据存储
    B->>RP: GET /reports（SP 示例），打开应用
    RP-->>B: 发起 AuthnRequest，协商 Artifact 返回
    B->>K: GET /realms/{realm}/protocol/saml<br/>SamlService.redirectBinding()<br/>SAMLRequest，示例为 Redirect 请求<br/>〔SAML Profiles · SAML Bindings〕
    opt 没有可复用的登录
        K-->>B: 显示本域登录表单
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交本次登录<br/>〔KC〕
    end
    K->>O: SamlProtocol.buildArtifactAndStoreResponse()<br/>保存协议响应与关联的客户端会话
    K-->>B: SamlProtocol.buildArtifactAuthenticatedResponse()<br/>根据绑定返回 SAMLart 和 RelayState<br/>〔SAML Bindings〕
    B->>RP: GET {SP 的 ACS 地址}（Redirect 示例）<br/>传递 SAMLart 而不是整份断言<br/>〔SAML Bindings〕
    RP->>K: POST /realms/{realm}/protocol/saml/resolve<br/>SamlService.artifactResolutionService()<br/>SOAP ArtifactResolve，携带引用与请求方信息<br/>〔SAML Core · SAML Bindings〕
    K->>O: SamlService.artifactResolve()<br/>核对引用归属，查找并解析暂存结果
    alt 引用有效且请求方匹配
        K-->>RP: 返回包含协议响应的 ArtifactResponse<br/>〔SAML Core · SAML Bindings〕
        RP->>RP: 校验返回结果与断言条件
        RP-->>B: 建立本地会话
    else 无法解析
        K-->>RP: 错误或无可用响应
        RP-->>B: 拒绝本次登录
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `GET /realms/{realm}/protocol/saml` | [SamlService.redirectBinding()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1023) → [SamlService.BindingProtocol.loginRequest()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L481) |
| 5 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |
| 9 | `POST /realms/{realm}/protocol/saml/resolve` | [SamlService.artifactResolutionService()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1212) → [SamlService.artifactResolve()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1313) |

图中其他断点：

- 第 6 步：[SamlProtocol.buildArtifactAndStoreResponse()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L1064)。

## 关键判断与应用处理

图中只展开 Keycloak 签发响应引用的方向，接收外部 Artifact 是另一个方向。
Artifact 是短期引用，不是 OAuth 授权码。
解析成功后 SP 仍须验证实际 SAML 响应。

## 源码与验证

- [SamlProtocol.buildArtifactAuthenticatedResponse()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L996) → [SamlService.artifactResolutionService()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1212)。
- 参考 [ArtifactBindingTest.testArtifactBindingWithResponseAndAssertionSignature()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/saml/ArtifactBindingTest.java#L118) 和 [ArtifactBindingTest.testArtifactBindingTimesOutAfterCodeToTokenLifespan()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/saml/ArtifactBindingTest.java#L92)。

验收：核对正常解析和超时后解析的结果，旧引用失败时应重新开始登录而不是复用旧断言。
