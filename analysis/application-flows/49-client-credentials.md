# 49｜服务账号与机器授权

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**对账程序没有用户在场，需要以应用自身身份访问 API**

- 入口：`POST O/token` + `grant_type=client_credentials`。
- 前提：机密客户端启用服务账号，明确服务主体角色、客户端作用域和 API 受众。
- 结果：服务获得受限的应用访问令牌。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant K as Keycloak
    participant S as 会话与用户存储
    participant A as 业务 API
    C->>C: 定时任务读取受控客户端认证配置
    C->>K: POST O/token，client_credentials 与所需 scope
    K->>K: 认证客户端并检查服务账号开关
    K->>S: 定位关联的服务账号用户及其角色
    alt 不允许服务账号或主体不可用
        K-->>C: 返回客户端或授权错误
    else 通过
        K->>S: 组装临时会话和客户端上下文
        K->>K: 过滤角色与范围，签发访问令牌
        K-->>C: 返回 Access Token 和有效期
        C->>A: 请求对账 API
        A->>A: 验证签名、受众与服务角色
        A-->>C: 返回允许的数据或拒绝操作
    end
```

## 关键判断与应用处理

服务账号可能由用户模型表示，但它并不代表某位员工。
客户端认证可以是密钥、签名断言或受支持的联邦凭据，不能硬编码到公开 SPA。
本实现不签发此 Grant 的刷新令牌，临近过期时重新申请。

## 源码与验证

- [ClientCredentialsGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ClientCredentialsGrantType.java#L63)、[ClientCredentialsGrantType.useRefreshToken()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ClientCredentialsGrantType.java#L153) 和 [TokenManager.getAccess()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L601)。
- 参考 [ServiceAccountClientTest.testServiceAccountEnableDisable()](../../tests/base/src/test/java/org/keycloak/tests/admin/client/ServiceAccountClientTest.java#L77) 与 [UserSessionProviderTest.testTransientUserSession()](../../tests/base/src/test/java/org/keycloak/tests/model/UserSessionProviderTest.java#L483)。

验收：确认后台任务可以读对账数据但不能审批，服务主体禁用后不能获取新令牌。
