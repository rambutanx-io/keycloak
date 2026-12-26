# 60｜隐式、混合与无令牌响应

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**维护旧客户端时，哪些数据会出现在浏览器回调，哪些还需后端换取？**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` 的 `response_type` 组合。
- 前提：仅用于理解现有客户端；选择新方案时优先授权码和 PKCE，避免隐式授权。
- 结果：按请求得到前通道令牌、授权码或仅状态。

## 背景介绍

维护旧版客户端时，浏览器回调里可能已经带有令牌，也可能同时出现授权码，甚至只返回本次请求的状态。
要判断客户端下一步是否还需换码，先看它请求了哪些返回内容，再判断谁负责验证这些结果。

## 使用场景

- **清点旧前端依赖**：维护人员发现旧页面从浏览器回调直接取得访问令牌，应查清哪些脚本能读到它，并规划迁移到[授权码与 PKCE](04-spa-pkce.md)。
- **核对特殊返回组合**：同一套回调组件处理混合响应与 `response_type=none` 时，前者要关联前后两次结果，后者没有授权码可换；若只要求不弹出页面，实际需求是[静默登录](07-silent-login.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、7、10、15 | [OAuth Multiple Response Type Encoding Practices](../standards/oauth-response-types.md) [§2](https://openid.net/specs/oauth-v2-multiple-response-types-1_0.html#rfc.section.2)、[§4](https://openid.net/specs/oauth-v2-multiple-response-types-1_0.html#rfc.section.4)、[§5](https://openid.net/specs/oauth-v2-multiple-response-types-1_0.html#rfc.section.5) | 分别理解多值组合与 `none`；后者不是静默登录参数 `prompt=none` |
| 6 | [KC · 登录表单](../06-browser-flow.md) | 登录表单取决于本域的浏览器认证流程 |
| 7 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.2)；[OIDC Core 1.0](../standards/oidc-core.md) [§3.2](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.2) | 区分 OAuth `token` 与 OIDC 隐式身份响应；支持历史请求不代表建议使用 |
| 10、12、14 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.3](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.3)；[RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.3) | 混合模式同时包含前通道结果和后端授权码兑换 |
| 7、10 | [RFC 9700 · OAuth 安全最佳实践](../standards/rfc-9700.md) [§2.1.2](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.1.2) | 安全最佳实践限制授权响应直接返回访问令牌的方式，不要套用于仅返回授权码的流程 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    C->>B: 打开已登记的历史授权组合
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>指定 response_type，按所选流程携带 nonce<br/>〔OAuth Response Types〕
    K->>K: AuthorizationEndpointChecker.checkResponseType()<br/>检查允许的组合和客户端开关
    K->>S: 检查当前用户会话与授权条件
    opt 需要用户认证
        K-->>B: 返回当前浏览器登录表单
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交验证结果<br/>〔KC〕
    end
    alt 隐式组合
        K-->>B: OIDCLoginProtocol.authenticated()<br/>按约定模式返回请求的前通道令牌<br/>〔OAuth Response Types · RFC 6749 · OIDC Core · RFC 9700〕
        B->>C: 交由能读取该响应模式的客户端逻辑
        C->>C: 核对返回结果，不执行授权码兑换
    else 混合组合
        K-->>B: OIDCLoginProtocol.authenticated()<br/>返回 code 和指定的前通道令牌<br/>〔OAuth Response Types · OIDC Core · RFC 6749 · RFC 9700〕
        B->>C: 传递结果并核对关联
        C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>grant_type=authorization_code，后通道兑换 code<br/>〔OIDC Core · RFC 6749〕
        K-->>C: 返回后通道结果
        C->>C: 验证各结果的一致性<br/>〔OIDC Core · RFC 6749〕
    else response_type 为 none
        K-->>B: OIDCLoginProtocol.authenticated()<br/>仅返回协议状态，不附 code 或令牌<br/>〔OAuth Response Types〕
        B->>C: 完成当前事务，不据此建立 API 访问资格
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpointChecker.checkResponseType()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L183) |
| 6 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |
| 12 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |

## 关键判断与应用处理

`id_token`、`id_token token` 属于 OIDC 隐式组合，`token` 单独出现属于 OAuth 兼容场景。
`code id_token`、`code token`、`code id_token token` 属于混合组合，`none` 必须独立使用。
`response_type=none` 控制返回内容，而 `prompt=none` 控制能否交互，两者不同。

## 源码与验证

- [AuthorizationEndpointChecker.checkResponseType()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L183) → [OIDCResponseType.validateAllowedTypes()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCResponseType.java#L76) → [OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。
- 对照 [OIDCImplicitResponseTypeIDTokenTest.testAuthzResponseAndRetrieveIDTokens()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oidc/flows/OIDCImplicitResponseTypeIDTokenTest.java#L55)、[OIDCHybridResponseTypeCodeIDTokenTest.testAuthzResponseAndRetrieveIDTokens()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oidc/flows/OIDCHybridResponseTypeCodeIDTokenTest.java#L56) 和 [OIDCBasicResponseTypeNoneTest.testAuthzResponseAndRetrieveIDTokens()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oidc/flows/OIDCBasicResponseTypeNoneTest.java#L54)。

验收：核对回调实际字段，`none` 不应返回 code、Access Token 或 ID Token，混合分支需分别校验前后通道关联。
