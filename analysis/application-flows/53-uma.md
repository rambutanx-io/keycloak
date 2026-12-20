# 53｜UMA 权限票据与资源授权

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户需要访问别人共享的文档，普通登录并不能直接获准**

- 入口：`/realms/{realm}/authz/protection/permission` + `/realms/{realm}/protocol/openid-connect/token` 的 UMA Grant。
- 前提：资源服务器已登记资源、操作范围和策略，并具备访问 Protection API 的资格。
- 结果：取得含允许权限的 RPT，或权限仍未授予。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant RB as 资源服务器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant Y as 资源所有者
    C->>RB: GET /documents/{id}（资源 API 示例）
    RB->>K: POST /realms/{realm}/authz/protection/permission<br/>PermissionService.create()<br/>使用保护 API 凭据申请权限票据
    K->>S: PermissionService.create()<br/>核对资源和操作范围，生成票据
    K-->>RB: 返回 ticket
    RB-->>C: 返回 UMA 挑战和票据
    C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ PermissionGrantType.process()<br/>提交 UMA ticket 和请求方上下文
    K->>S: AuthorizationTokenService.authorize()<br/>评估资源、权限及关联策略
    alt 暂无授权
        K-->>C: 按策略拒绝或记录待批准请求
        opt 启用了资源所有者批准
            Y->>K: GET /realms/{realm}/account/resources/{id}/permissions/requests<br/>ResourceService.getPermissionRequests()<br/>账户中心读取当前资源的申请
            K-->>Y: 返回待处理请求
            Y->>K: PUT /realms/{realm}/account/resources/{id}/permissions<br/>ResourceService.revoke()<br/>提交所有者决定后的权限列表
            K->>S: ResourceService.revoke()<br/>按新权限集合更新授权，客户端另行重试
        end
    else 获准
        K-->>C: 返回 RPT
        C->>RB: GET /documents/{id}（资源 API 示例），携带 RPT
        RB->>RB: 验证令牌及资源和操作范围
        RB-->>C: 返回允许读取的文档
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `POST /realms/{realm}/authz/protection/permission` | [PermissionService.create()](../../services/src/main/java/org/keycloak/authorization/protection/permission/PermissionService.java#L49) |
| 6 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [PermissionGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/PermissionGrantType.java#L51) → [AuthorizationTokenService.authorize()](../../services/src/main/java/org/keycloak/authorization/authorization/AuthorizationTokenService.java#L207) |
| 9 | `GET /realms/{realm}/account/resources/{id}/permissions/requests` | [ResourceService.getPermissionRequests()](../../services/src/main/java/org/keycloak/services/resources/account/resources/ResourceService.java#L226) |
| 11 | `PUT /realms/{realm}/account/resources/{id}/permissions` | [ResourceService.revoke()](../../services/src/main/java/org/keycloak/services/resources/account/resources/ResourceService.java#L144) |

## 关键判断与应用处理

PAT 供资源服务器访问保护接口，ticket 标识一次权限申请，RPT 才表达允许访问的权限。
用户管理授权可能需要资源所有者稍后同意，不应在请求线程中无限等待。
Keycloak 的无票据 permission 参数是扩展，见 [UMA](../standards/uma-grant.md)。

## 源码与验证

- [PermissionService.create()](../../services/src/main/java/org/keycloak/authorization/protection/permission/PermissionService.java#L49) → [PermissionGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/PermissionGrantType.java#L51) → [AuthorizationTokenService.authorize()](../../services/src/main/java/org/keycloak/authorization/authorization/AuthorizationTokenService.java#L207)。
- 对照 [UserManagedAccessTest.testUserGrantsAccessToResource()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/authz/UserManagedAccessTest.java#L292) 与 [UserManagedAccessTest.testOnlyOwnerCanAccess()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/authz/UserManagedAccessTest.java#L88)。

验收：分别测试拥有者、已授权分享对象和未授权对象，用同一资源的读写操作核对最小权限。
