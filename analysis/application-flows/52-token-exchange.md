# 52｜标准 Token Exchange V2

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**订单服务代表原调用上下文访问另一个内部 API**

- 入口：`POST /realms/{realm}/protocol/openid-connect/token` + Token Exchange Grant。
- 前提：请求方有权进行标准交换，原令牌可被接受，目标客户端、范围和受众已配置。
- 结果：得到目标受众的新令牌，或被策略拒绝。

## 背景介绍

订单 API 接受的令牌可能只面向自己，而完成一次订单查询还需要访问库存服务。
若两个服务在同一发行域内，获准的中间服务可以基于原有用户上下文申请面向下一跳的令牌，避免所有服务都接受同一份凭据。

## 使用场景

- **聚合订单详情**：顾客打开订单页，订单后端先验证入站请求，再按允许的目标换取库存服务能接受的令牌，只查询本次展示所需的库存信息。
- **拆分单体服务**：将配送查询拆成独立 API 后，可逐个限定允许交换的目标和范围；如果配送平台只接受另一个发行者的令牌，则要评估[跨信任域授权链](63-cross-domain.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1、9 | [RFC 6750 · Bearer](../standards/rfc-6750.md) [§2.1](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1) | 本例两跳分别使用 Bearer 访问令牌，每一跳都要验证目标受众 |
| 3、6、8 | [RFC 8693 · 令牌交换](../standards/rfc-8693.md) [§2.1](https://www.rfc-editor.org/rfc/rfc8693.html#section-2.1)、[§2.2](https://www.rfc-editor.org/rfc/rfc8693.html#section-2.2) | `subject_token`、`audience` 与 `issued_token_type` 属于令牌交换，当前标准 V2 只覆盖内部到内部场景 |
| 4、5 | [KC · 客户端策略](../../docs/guides/server-admin/managing-clients.adoc) | 选择交换 Provider 和限制可用目标是产品策略，不保证任意外部令牌都可交换 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant A as 业务 API
    participant K as Keycloak
    participant S as 会话与用户存储
    participant RB as 资源服务器
    C->>A: GET /orders/{id}（业务 API 示例），提交原令牌<br/>〔RFC 6750〕
    A->>A: 验证来源和调用资格，确定下一跳目标
    A->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ TokenExchangeGrantType.process()<br/>认证请求方，提交 subject_token、类型和 audience<br/>〔RFC 8693〕
    K->>K: TokenExchangeGrantType.process()<br/>按本次请求选择交换 Provider<br/>〔KC〕
    K->>S: StandardTokenExchangeProvider.tokenExchange()<br/>处理授权上下文并限制目标与范围<br/>〔KC〕
    alt 目标或授权条件不允许
        K-->>A: 返回交换错误<br/>〔RFC 8693〕
        A-->>C: 不转发原令牌，返回业务失败
    else 允许
        K-->>A: 返回新令牌与 issued_token_type<br/>〔RFC 8693〕
        A->>RB: GET /inventory/{id}（下游 API 示例）<br/>仅使用面向该服务的新令牌<br/>〔RFC 6750〕
        RB->>RB: 核对自身受众、主体和可用操作
        RB-->>A: 返回授权结果
        A-->>C: 汇总业务响应
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [TokenExchangeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/TokenExchangeGrantType.java#L55) → [StandardTokenExchangeProvider.tokenExchange()](../../services/src/main/java/org/keycloak/protocol/oidc/tokenexchange/StandardTokenExchangeProvider.java#L121) |

## 关键判断与应用处理

这是内部目标令牌转换，不是用原 JWT 在所有服务间转发，也不是刷新过期令牌。
标准 V2、旧版 V1 与预览委托扩展不能混作一种能力。
授权范围不能只看客户端请求的字符串，查看最终 `aud` 和输出类型。

## 源码与验证

- [TokenExchangeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/TokenExchangeGrantType.java#L55) → [StandardTokenExchangeProvider.tokenExchange()](../../services/src/main/java/org/keycloak/protocol/oidc/tokenexchange/StandardTokenExchangeProvider.java#L121) → [StandardTokenExchangeProvider.validateAudience()](../../services/src/main/java/org/keycloak/protocol/oidc/tokenexchange/StandardTokenExchangeProvider.java#L232)。
- 参考 [StandardTokenExchangeV2Test.testExchange()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/tokenexchange/StandardTokenExchangeV2Test.java#L322) 与 [支持范围](../standards/rfc-8693.md)。

验收：将可接受与不允许的目标分别交给测试客户端，检查换得令牌的发行者、受众和有效权限。
