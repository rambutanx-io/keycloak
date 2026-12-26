# 49｜服务账号与机器授权

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**对账程序没有用户在场，需要以应用自身身份访问 API**

- 入口：`POST /realms/{realm}/protocol/openid-connect/token` + `grant_type=client_credentials`。
- 前提：机密客户端启用服务账号，明确服务主体角色、客户端作用域和 API 受众。
- 结果：服务获得受限的应用访问令牌。

## 背景介绍

对账、库存同步和服务巡检通常没有一个正在操作页面的用户，调用方本身才是需要被识别和授权的主体。
为每个程序分配独立客户端和服务账号，可以把权限、审计和停用范围落到具体服务，不必借用某位员工的账号。

## 使用场景

- **夜间财务对账**：作业调度器以对账服务的身份读取日结数据，授予它读取汇总所需的权限，但不给它人工审批付款的权限。
- **仓储系统定期同步**：库存连接器定时申请面向仓储 API 的访问令牌，人员调岗不会改变程序的身份；若任务必须受某位员工个人权限约束，改看[离线委托](39-offline.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、8 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.4.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.4.2)、[§4.4.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.4.3) | 客户端用自身身份申请令牌，无浏览器用户；规范不建议在该响应中附加刷新令牌 |
| 4、6 | [KC · 服务账号](../../docs/guides/server-admin/partials/managing-clients/oidc/proc-using-a-service-account.adoc) | 将客户端关联服务账号用户并构建临时上下文是本域实现 |
| 9 | [RFC 6750 · Bearer](../standards/rfc-6750.md) [§2.1](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1) | 本例把机器身份的 Bearer 访问令牌发给资源服务 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant K as Keycloak
    participant S as 会话与用户存储
    participant A as 业务 API
    C->>C: 定时任务读取受控客户端认证配置
    C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ ClientCredentialsGrantType.process()<br/>grant_type=client_credentials 和所需范围<br/>〔RFC 6749〕
    K->>K: ClientCredentialsGrantType.process()<br/>确认客户端已认证并允许服务账号
    K->>S: 定位关联的服务账号用户及其角色<br/>〔KC〕
    alt 不允许服务账号或主体不可用
        K-->>C: 返回客户端或授权错误
    else 通过
        K->>S: 组装临时会话和客户端上下文<br/>〔KC〕
        K->>K: TokenManager.getAccess()<br/>过滤有效角色，按客户端映射后签发
        K-->>C: 返回 Access Token 和有效期<br/>〔RFC 6749〕
        C->>A: GET /reconciliation（业务 API 示例）<br/>以机器身份发起请求<br/>〔RFC 6750〕
        A->>A: 验证签名、受众与服务角色
        A-->>C: 返回允许的数据或拒绝操作
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [ClientCredentialsGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ClientCredentialsGrantType.java#L63) |

## 关键判断与应用处理

服务账号可能由用户模型表示，但它并不代表某位员工。
客户端认证可以是密钥、签名断言或受支持的联邦凭据，不能硬编码到公开 SPA。
本实现不签发此 Grant 的刷新令牌，临近过期时重新申请。

## 源码与验证

- [ClientCredentialsGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ClientCredentialsGrantType.java#L63)、[ClientCredentialsGrantType.useRefreshToken()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ClientCredentialsGrantType.java#L153) 和 [TokenManager.getAccess()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L601)。
- 参考 [ServiceAccountClientTest.testServiceAccountEnableDisable()](../../tests/base/src/test/java/org/keycloak/tests/admin/client/ServiceAccountClientTest.java#L77) 与 [UserSessionProviderTest.testTransientUserSession()](../../tests/base/src/test/java/org/keycloak/tests/model/UserSessionProviderTest.java#L483)。

验收：确认后台任务可以读对账数据但不能审批，服务主体禁用后不能获取新令牌。
