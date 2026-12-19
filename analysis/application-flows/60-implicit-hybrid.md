# 60｜隐式、混合与无令牌响应

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**维护旧客户端时，哪些数据会出现在浏览器回调，哪些还需后端换取？**

- 入口：`O/auth` 的 `response_type` 组合。
- 前提：仅用于理解现有客户端；选择新方案时优先授权码和 PKCE，避免隐式授权。
- 结果：按请求得到前通道令牌、授权码或仅状态。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    C->>B: 打开已登记的历史授权组合
    B->>K: GET O/auth，请求特定 response_type
    K->>K: 校验 Standard、Implicit 开关、响应模式和策略组合
    K->>S: 完成用户认证及所需同意
    alt 隐式组合
        K-->>B: 经允许的前通道返回所请求的令牌
        B->>C: 交由能读取该响应模式的客户端逻辑
        C->>C: 核对返回结果，不执行授权码兑换
    else 混合组合
        K-->>B: 返回 code 与请求的前通道令牌
        B->>C: 传递结果并核对关联
        C->>K: 通过令牌端点兑换 code
        K-->>C: 返回后通道结果
        C->>C: 验证各结果的一致性
    else response_type 为 none
        K-->>B: 返回状态信息，无 code 和令牌
        B->>C: 完成当前事务，不据此建立 API 访问资格
    end
```

## 关键判断与应用处理

`id_token`、`id_token token` 属于 OIDC 隐式组合，`token` 单独出现属于 OAuth 兼容场景。
`code id_token`、`code token`、`code id_token token` 属于混合组合，`none` 必须独立使用。
`response_type=none` 控制返回内容，而 `prompt=none` 控制能否交互，两者不同。

## 源码与验证

- [AuthorizationEndpointChecker.checkResponseType()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L183) → [OIDCResponseType.validateAllowedTypes()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OIDCResponseType.java#L76) → [OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。
- 对照 [OIDCImplicitResponseTypeIDTokenTest.testAuthzResponseAndRetrieveIDTokens()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oidc/flows/OIDCImplicitResponseTypeIDTokenTest.java#L55)、[OIDCHybridResponseTypeCodeIDTokenTest.testAuthzResponseAndRetrieveIDTokens()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oidc/flows/OIDCHybridResponseTypeCodeIDTokenTest.java#L56) 和 [OIDCBasicResponseTypeNoneTest.testAuthzResponseAndRetrieveIDTokens()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oidc/flows/OIDCBasicResponseTypeNoneTest.java#L54)。

验收：核对回调实际字段，`none` 不应返回 code、Access Token 或 ID Token，混合分支需分别校验前后通道关联。
