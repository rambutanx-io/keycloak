# 57｜SAML Artifact 后端解析

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**不把完整的 SAML 响应经浏览器传递时，SP 怎样取得断言？**

- 入口：前通道 `SAMLart` → 后端 `POST R/protocol/saml/resolve`。
- 前提：双方支持 Artifact Binding，已配置可信解析服务和请求方身份。
- 结果：SP 收到 ArtifactResponse 并验证其中的登录结果。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant RP as SAML 应用
    participant K as Keycloak
    participant O as 一次性数据存储
    B->>RP: 打开 SAML 应用
    RP-->>B: 发起 AuthnRequest，协商 Artifact 返回
    B->>K: 交付请求并完成登录
    K->>O: 暂存待解析结果与客户端关联
    K-->>B: 返回 SAMLart 和适用的 RelayState
    B->>RP: 将引用交给应用接收端
    RP->>K: SOAP ArtifactResolve，携带引用与请求方信息
    K->>O: 查找并消费对应数据，检查期限与归属
    alt 引用有效且请求方匹配
        K-->>RP: 返回包含协议响应的 ArtifactResponse
        RP->>RP: 校验返回结果与断言条件
        RP-->>B: 建立本地会话
    else 无法解析
        K-->>RP: 错误或无可用响应
        RP-->>B: 拒绝本次登录
    end
```

## 关键判断与应用处理

图中只展开 Keycloak 签发响应引用的方向，接收外部 Artifact 是另一个方向。
Artifact 是短期引用，不是 OAuth 授权码。
解析成功后 SP 仍须验证实际 SAML 响应。

## 源码与验证

- [SamlProtocol.buildArtifactAuthenticatedResponse()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L996) → [SamlService.artifactResolutionService()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1212)。
- 参考 [ArtifactBindingTest.testArtifactBindingWithResponseAndAssertionSignature()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/saml/ArtifactBindingTest.java#L118) 和 [ArtifactBindingTest.testArtifactBindingTimesOutAfterCodeToTokenLifespan()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/saml/ArtifactBindingTest.java#L92)。

验收：核对正常解析和超时后解析的结果，旧引用失败时应重新开始登录而不是复用旧断言。
