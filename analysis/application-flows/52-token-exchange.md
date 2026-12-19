# 52｜标准 Token Exchange V2

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**订单服务代表原调用上下文访问另一个内部 API**

- 入口：`POST O/token` + Token Exchange Grant。
- 前提：请求方有权进行标准交换，原令牌可被接受，目标客户端、范围和受众已配置。
- 结果：得到目标受众的新令牌，或被策略拒绝。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant A as 业务 API
    participant K as Keycloak
    participant S as 会话与用户存储
    participant RB as 资源服务器
    C->>A: 用面向订单 API 的用户令牌发起业务请求
    A->>A: 验证来源和调用资格，确定下一跳目标
    A->>K: 后端认证并提交 subject_token、类型和目标 audience
    K->>K: 选择支持本次请求的交换 Provider
    K->>S: 验证原令牌与主体会话，检查同意和权限范围
    alt 目标或授权条件不允许
        K-->>A: 返回交换错误
        A-->>C: 不转发原令牌，返回业务失败
    else 允许
        K-->>A: 返回新令牌与 issued_token_type
        A->>RB: 使用面向下一跳的令牌
        RB->>RB: 核对自身受众、主体和可用操作
        RB-->>A: 返回授权结果
        A-->>C: 汇总业务响应
    end
```

## 关键判断与应用处理

这是内部目标令牌转换，不是用原 JWT 在所有服务间转发，也不是刷新过期令牌。
标准 V2、旧版 V1 与预览委托扩展不能混作一种能力。
授权范围不能只看客户端请求的字符串，查看最终 `aud` 和输出类型。

## 源码与验证

- [TokenExchangeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/TokenExchangeGrantType.java#L55) → [StandardTokenExchangeProvider.tokenExchange()](../../services/src/main/java/org/keycloak/protocol/oidc/tokenexchange/StandardTokenExchangeProvider.java#L121) → [StandardTokenExchangeProvider.validateAudience()](../../services/src/main/java/org/keycloak/protocol/oidc/tokenexchange/StandardTokenExchangeProvider.java#L232)。
- 参考 [StandardTokenExchangeV2Test.testExchange()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/tokenexchange/StandardTokenExchangeV2Test.java#L322) 与 [支持范围](../standards/rfc-8693.md)。

验收：将可接受与不允许的目标分别交给测试客户端，检查换得令牌的发行者、受众和有效权限。
