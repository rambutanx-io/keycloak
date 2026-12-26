# 74｜指定目标资源与结构化授权请求

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**一个客户端能访问多个服务，怎样明确这次申请的资源和权限细节？**

- 入口：授权请求的 `resource` 或 `authorization_details`。
- 前提：`RESOURCE_INDICATORS` 为实验特性，RAR 还需要匹配 `type` 的详情处理器，这两个扩展可以单独使用。
- 结果：签发方按支持的参数和策略限制授权结果。

## 背景介绍

一个客户端可以访问多个 API，仅用“读取”这样的范围有时说不清本次要读哪个服务、哪类资源或执行哪些特定操作。
`resource` 用来指出访问目标，而 `authorization_details` 可以按约定结构表达更细的申请，两者解决不同问题。

## 使用场景

- **限定目标 API**：在启用实验性资源指示符的测试域中，报表工具本次只需要订单数据，申请时指定订单服务，再由[资源端](36-api-access.md)核对令牌受众。
- **表达具体授权内容**：合作方希望把一类操作的目标和限制一起交给用户确认，只有双方事先约定详情类型并具备相应处理器时才适用，不能把任意 JSON 当成已生效的业务规则。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3、12、15 | [RFC 8707 · 资源指示符](../standards/rfc-8707.md) [§2.1](https://www.rfc-editor.org/rfc/rfc8707.html#section-2.1)、[§2.2](https://www.rfc-editor.org/rfc/rfc8707.html#section-2.2) | `resource` 指定令牌目标；Keycloak 的资源指示符功能为实验性，不等于支持所有多资源组合 |
| 3、12、13 | [RFC 9396 · RAR](../standards/rfc-9396.md) [§2](https://www.rfc-editor.org/rfc/rfc9396.html#section-2)、[§6.1](https://www.rfc-editor.org/rfc/rfc9396.html#section-6.1) | `authorization_details` 描述按类型解释的授权，换码时对比允许的细节，具体类型仍依赖处理器 |
| 7、9 | [KC · 同意记录](../business-domains/13-consent.md) | 同意页是本域交互步骤，两个扩展均未要求采用这一表单 URL |
| 10、11、12 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2)、[§4.1.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.3) | 扩展请求最终仍可按授权码路径返回并换取令牌 |
| 12 | [RFC 7636 · PKCE](../standards/rfc-7636.md) [§4.5](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.5) | verifier 关联授权码，不能代替 `resource` 或 `authorization_details` |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant A as 业务 API
    C->>C: 根据业务操作选择目标服务或结构化权限
    C->>B: 构造授权请求及本次事务
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>根据业务需要传递 resource 或 authorization_details<br/>〔RFC 8707 · RFC 9396〕
    K->>K: AuthorizationEndpointChecker.checkAuthorizationDetails()<br/>校验结构化申请，另检查目标资源
    K->>S: AuthorizationEndpoint.updateAuthenticationSession()<br/>保存受理的授权上下文
    K-->>B: 本例在登录后要求用户确认申请
    B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>按生成的确认地址访问<br/>〔KC〕
    K-->>B: 展示客户端申请的访问能力
    B->>K: POST /realms/{realm}/login-actions/consent<br/>LoginActionsService.processConsent()<br/>提交用户的授权选择<br/>〔KC〕
    K-->>B: OIDCLoginProtocol.authenticated()<br/>允许时返回授权码<br/>〔RFC 6749〕
    B->>C: GET /callback（应用示例），核对事务<br/>〔RFC 6749〕
    C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>携带 code、verifier 与允许的资源或详情参数<br/>〔RFC 8707 · RFC 9396 · RFC 6749 · RFC 7636〕
    K->>S: AuthorizationCodeGrantType.process()<br/>恢复并核对授权阶段的数据<br/>〔RFC 9396〕
    alt 目标或详情不匹配
        K-->>C: 返回相应的授权错误
    else 允许签发
        K-->>C: ResourceIndicatorsPostProcessor.process()<br/>请求 resource 时限制目标受众，成功后返回令牌<br/>〔RFC 8707〕
        C->>A: GET /orders（业务 API 示例），由资源方检查令牌与权限
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpointChecker.checkAuthorizationDetails()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L281) → [AuthorizationEndpointChecker.checkValidResource()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L303) |
| 7 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [AuthenticationManager.nextActionAfterAuthentication()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1111) |
| 9 | `POST /realms/{realm}/login-actions/consent` | [LoginActionsService.processConsent()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1070) |
| 12 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |

图中其他断点：

- 第 5 步：[AuthorizationEndpoint.updateAuthenticationSession()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L356)。
- 第 10 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。

## 关键判断与应用处理

`scope` 表达范围，`resource` 指定目标，`authorization_details` 描述结构化的申请。
本实现会比较授权时保存的目标与换码时的目标，不能假设允许任意多资源。
二者不是同时强制的参数，也不会自行创建业务权限。

## 源码与验证

- [AuthorizationEndpointChecker.checkValidResource()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L303) → [ResourceIndicatorsPostProcessor.process()](../../services/src/main/java/org/keycloak/protocol/oidc/resourceindicators/ResourceIndicatorsPostProcessor.java#L21)，详情处理看 [AuthorizationDetailsProcessorManager.processAuthorizationDetails()](../../services/src/main/java/org/keycloak/protocol/oidc/rar/AuthorizationDetailsProcessorManager.java#L31)。
- 参考 [ResourceIndicatorsTest.testValidResourceByUrl()](../../tests/base/src/test/java/org/keycloak/tests/oauth/ResourceIndicatorsTest.java#L74) 和 [OID4VCAuthorizationDetailsFlowTestBase.testAuthorizationDetails_OnAuthRequest()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/issuance/signing/OID4VCAuthorizationDetailsFlowTestBase.java#L51)。

验收：比较指定不同目标时的 `aud`，并对照受支持的详情处理器查看声明，未满足条件时不得静默扩大权限。
