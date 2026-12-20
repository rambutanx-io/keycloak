# 63｜跨信任域身份授权链与 ID-JAG

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用 A 代表用户访问信任域 B 的服务，两个发行者不同怎么办？**

- 入口：域 A 的 Token Exchange → 域 B 的 JWT Grant。
- 前提：双方明确配置信任关系、客户端许可、主体对应与受众，ID-JAG 需独立的实验特性。
- 结果：B 按本域信任与权限签发目标令牌。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant C as 客户端
    participant K as Keycloak
    participant X as 第二个授权域
    participant A as 业务 API
    U->>C: 授权应用调用第二个业务系统
    C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ TokenExchangeGrantType.process()<br/>域 A：在原授权服务器申请目标域可用的断言
    K->>K: StandardTokenExchangeProvider.tokenExchange()<br/>核验原令牌、请求方和目标范围
    K-->>C: 受限的中间授权断言
    C->>X: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ JWTAuthorizationGrantType.process()<br/>域 B：在另一发行者提交 assertion 与客户端认证
    X->>X: JWTAuthorizationGrantType.process()<br/>核对可信 issuer、受众、调用者与主体
    alt 目标域拒绝或无法映射
        X-->>C: 授权失败
        C-->>U: 停止跨域访问或提示补充授权
    else 目标域授予
        X-->>C: 返回面向目标 API 的域 B 访问令牌
        C->>A: GET /reports（域 B 业务 API 示例）<br/>使用域 B 签发的访问令牌
        A->>A: 按域 B 的信任与业务规则校验
        A-->>C: 返回获准结果
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [TokenExchangeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/TokenExchangeGrantType.java#L55) → [StandardTokenExchangeProvider.tokenExchange()](../../services/src/main/java/org/keycloak/protocol/oidc/tokenexchange/StandardTokenExchangeProvider.java#L121) |
| 5 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [JWTAuthorizationGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/JWTAuthorizationGrantType.java#L69) |

## 关键判断与应用处理

这是 [52 标准 Token Exchange V2](52-token-exchange.md) 与 [51 JWT 断言授权与客户端认证](51-jwt-bearer.md) 的组合，不能把外部令牌直接当作标准 V2 交换的任意输入。
ID-JAG 使用专门的身份断言类型与额外约束，和普通 ID Token 不同。
两个信任域授权的是不同对象，第二跳可以独立拒绝。

## 源码与验证

- [StandardTokenExchangeProvider.tokenExchange()](../../services/src/main/java/org/keycloak/protocol/oidc/tokenexchange/StandardTokenExchangeProvider.java#L121) 与 [JWTAuthorizationGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/JWTAuthorizationGrantType.java#L69) 构成两跳，特定断言见 [IDJWTAuthorizationGrantValidator.validateClient()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/IDJWTAuthorizationGrantValidator.java#L49)。
- 参考 [AuthChainingAcrossDomainsTest.authorizationChainingAcrossDomains()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AuthChainingAcrossDomainsTest.java#L158) 和 [IDJWTAuthorizationGrantTest.testSuccessGrant()](../../tests/base/src/test/java/org/keycloak/tests/oauth/IDJWTAuthorizationGrantTest.java#L145)。

验收：在两端分别核对签发者、目标受众和主体映射，验证第二个域拒绝时不会把域 A 的访问令牌误发给业务服务。
