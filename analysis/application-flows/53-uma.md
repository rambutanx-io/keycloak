# 53｜UMA 权限票据与资源授权

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户需要访问别人共享的文档，普通登录并不能直接获准**

- 入口：`R/authz/protection/permission` + `O/token` 的 UMA Grant。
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
    C->>RB: 请求共享文档的 read 操作
    RB->>K: 使用保护 API 凭据申请权限票据
    K->>S: 核对资源和作用域并记录票据
    K-->>RB: 返回 ticket
    RB-->>C: 返回 UMA 挑战和票据
    C->>K: 向 O/token 提交 UMA 票据授权请求及请求方上下文
    K->>S: 评估关联策略、资源所有者和权限
    alt 暂无授权
        K-->>C: 按策略拒绝或记录待批准请求
        opt 启用了资源所有者批准
            Y->>K: 在账户资源页处理请求
            K->>S: 保存授权决定，客户端按协议重新请求
        end
    else 获准
        K-->>C: 返回 RPT
        C->>RB: 携带 RPT 重试访问
        RB->>RB: 验证令牌及资源和操作范围
        RB-->>C: 返回允许读取的文档
    end
```

## 关键判断与应用处理

PAT 供资源服务器访问保护接口，ticket 标识一次权限申请，RPT 才表达允许访问的权限。
用户管理授权可能需要资源所有者稍后同意，不应在请求线程中无限等待。
Keycloak 的无票据 permission 参数是扩展，见 [UMA](../standards/uma-grant.md)。

## 源码与验证

- [PermissionService.create()](../../services/src/main/java/org/keycloak/authorization/protection/permission/PermissionService.java#L49) → [PermissionGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/PermissionGrantType.java#L51) → [AuthorizationTokenService.authorize()](../../services/src/main/java/org/keycloak/authorization/authorization/AuthorizationTokenService.java#L207)。
- 对照 [UserManagedAccessTest.testUserGrantsAccessToResource()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/authz/UserManagedAccessTest.java#L292) 与 [UserManagedAccessTest.testOnlyOwnerCanAccess()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/authz/UserManagedAccessTest.java#L88)。

验收：分别测试拥有者、已授权分享对象和未授权对象，用同一资源的读写操作核对最小权限。
