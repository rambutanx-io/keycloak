# 63｜跨信任域身份授权链与 ID-JAG

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用 A 代表用户访问信任域 B 的服务，两个发行者不同怎么办？**

- 入口：域 A 的 Token Exchange → 域 B 的 JWT Grant。
- 前提：双方明确配置信任关系、客户端许可、主体对应与受众，ID-JAG 需独立的实验特性。
- 结果：B 按本域信任与权限签发目标令牌。

## 背景介绍

集团总部与子公司各有自己的发行者，子公司的资源服务只接受本域认可的访问令牌。
即使总部已经识别员工，子公司也要依据双方约定的信任关系、主体映射和授权范围独立判断能否发放本域令牌。

## 使用场景

- **跨公司查询库存**：总部订单系统在域 A 申请面向域 B 的授权材料，再向域 B 申请访问库存的资格；若两个服务其实同属一域，通常应先评估[本域令牌交换](52-token-exchange.md)。
- **验证 ID-JAG 互操作**：在隔离的两个信任域中核对草案版本、断言类型和接收方限制，分别记录第一跳交换与第二跳授权结果，不把普通登录得到的 ID Token 当成该专用断言。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、5 | [OAuth 跨域身份与授权链（草案 -17）](../standards/oauth-chaining.md) [§2.3](https://www.ietf.org/archive/id/draft-ietf-oauth-identity-chaining-17.html#section-2.3)、[§2.4](https://www.ietf.org/archive/id/draft-ietf-oauth-identity-chaining-17.html#section-2.4) | 两个域分别执行交换和断言授权；此处章节按跨域授权链草案 -17 定位 |
| 2、4 | [RFC 8693 · 令牌交换](../standards/rfc-8693.md) [§2.1](https://www.rfc-editor.org/rfc/rfc8693.html#section-2.1)、[§2.2](https://www.rfc-editor.org/rfc/rfc8693.html#section-2.2) | 域 A 接受原令牌并按策略签发面向另一域的授权材料 |
| 5、9 | [RFC 7523 · JWT Bearer](../standards/rfc-7523.md) [§2.1](https://www.rfc-editor.org/rfc/rfc7523.html#section-2.1)、[§3](https://www.rfc-editor.org/rfc/rfc7523.html#section-3) | 域 B 验证 JWT 断言和调用客户端，再签发本域访问令牌 |
| 4、6 | 对照：[Identity Assertion JWT Grant（草案 -01）](../standards/oauth-id-jag.md) [§4.3](https://www.ietf.org/archive/id/draft-ietf-oauth-identity-assertion-authz-grant-01.html#section-4.3)、[§4.4](https://www.ietf.org/archive/id/draft-ietf-oauth-identity-assertion-authz-grant-01.html#section-4.4) | 若使用 ID-JAG，还需符合该草案的专门断言类型及额外约束，本仓库该分支为实验性 |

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
    C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ TokenExchangeGrantType.process()<br/>域 A：在原授权服务器申请目标域可用的断言<br/>〔跨域授权草案 · RFC 8693〕
    K->>K: StandardTokenExchangeProvider.tokenExchange()<br/>核验原令牌、请求方和目标范围
    K-->>C: 受限的中间授权断言<br/>〔RFC 8693〕
    C->>X: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ JWTAuthorizationGrantType.process()<br/>域 B：在另一发行者提交 assertion 与客户端认证<br/>〔跨域授权草案 · RFC 7523〕
    X->>X: JWTAuthorizationGrantType.process()<br/>核对可信 issuer、受众、调用者与主体
    alt 目标域拒绝或无法映射
        X-->>C: 授权失败
        C-->>U: 停止跨域访问或提示补充授权
    else 目标域授予
        X-->>C: 返回面向目标 API 的域 B 访问令牌<br/>〔RFC 7523〕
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
