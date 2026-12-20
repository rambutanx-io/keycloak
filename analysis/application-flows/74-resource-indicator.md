# 74｜指定目标资源与结构化授权请求

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**一个客户端能访问多个服务，怎样明确这次申请的资源和权限细节？**

- 入口：授权请求的 `resource` 或 `authorization_details`。
- 前提：`RESOURCE_INDICATORS` 为实验特性，RAR 还需要匹配 `type` 的详情处理器，这两个扩展可以单独使用。
- 结果：签发方按支持的参数和策略限制授权结果。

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
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>根据业务需要传递 resource 或 authorization_details
    K->>K: AuthorizationEndpointChecker.checkAuthorizationDetails()<br/>校验结构化申请，另检查目标资源
    K->>S: AuthorizationEndpoint.updateAuthenticationSession()<br/>保存受理的授权上下文
    K-->>B: 本例在登录后要求用户确认申请
    B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>按生成的确认地址访问
    K-->>B: 展示客户端申请的访问能力
    B->>K: POST /realms/{realm}/login-actions/consent<br/>LoginActionsService.processConsent()<br/>提交用户的授权选择
    K-->>B: OIDCLoginProtocol.authenticated()<br/>允许时返回授权码
    B->>C: GET /callback（应用示例），核对事务
    C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>携带 code、verifier 与允许的资源或详情参数
    K->>S: AuthorizationCodeGrantType.process()<br/>恢复并核对授权阶段的数据
    alt 目标或详情不匹配
        K-->>C: 返回相应的授权错误
    else 允许签发
        K-->>C: ResourceIndicatorsPostProcessor.process()<br/>请求 resource 时限制目标受众，成功后返回令牌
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
