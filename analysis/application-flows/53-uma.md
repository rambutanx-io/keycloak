# 53｜UMA 权限票据与资源授权

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户需要访问别人共享的文档，普通登录并不能直接获准**

- 入口：`/realms/{realm}/authz/protection/permission` + `/realms/{realm}/protocol/openid-connect/token` 的 UMA Grant。
- 前提：资源服务器已登记资源、操作范围和策略，并具备访问 Protection API 的资格。
- 结果：取得含允许权限的 RPT，或权限仍未授予。

## 背景介绍

协作平台里的文档可能由某位用户拥有，项目成员能否读取其中一份文档，不一定能从全局角色推断出来。
UMA 让资源服务器把具体资源和操作交给授权服务评估，需要时还可以让资源所有者稍后处理权限申请。

## 使用场景

- **访问同事分享的合同**：员工打开合同链接，服务端发现尚无相应权限，客户端根据返回的票据申请访问，取得包含该合同读取权限的结果后再重试。
- **从只读升级到编辑**：外部顾问已有查看权限但需要修改文档，若策略要求所有者批准，应明确显示待处理状态；若只需服务端立即询问当前能否编辑，则比较[实时权限判断](54-authzen.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、4 | [UMA 2.0 Federated Authorization](../standards/uma-federated.md) [§4.1](https://docs.kantarainitiative.org/uma/wg/rec-oauth-uma-federated-authz-2.0.html#rfc.section.4.1)、[§4.2](https://docs.kantarainitiative.org/uma/wg/rec-oauth-uma-federated-authz-2.0.html#rfc.section.4.2) | 资源服务器用 Protection API 权限申请票据，`ticket` 不直接授予访问权 |
| 5、6、13、14 | [UMA 2.0 Grant](../standards/uma-grant.md) [§3.2](https://docs.kantarainitiative.org/uma/wg/rec-oauth-uma-grant-2.0.html#rfc.section.3.2)、[§3.3](https://docs.kantarainitiative.org/uma/wg/rec-oauth-uma-grant-2.0.html#rfc.section.3.3)、[§3.4](https://docs.kantarainitiative.org/uma/wg/rec-oauth-uma-grant-2.0.html#rfc.section.3.4) | 客户端收到挑战后以票据请求 RPT，再用获准的 RPT 访问资源 |
| 9、11 | [KC · 共享权限管理](../../services/src/main/java/org/keycloak/services/resources/account/resources/ResourceService.java#L144) | 账户中心查看申请和修改共享权限的具体路径由 Keycloak 提供，不是 UMA 的票据端点 |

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
    RB->>K: POST /realms/{realm}/authz/protection/permission<br/>PermissionService.create()<br/>使用保护 API 凭据申请权限票据<br/>〔UMA Federated〕
    K->>S: PermissionService.create()<br/>核对资源和操作范围，生成票据
    K-->>RB: 返回 ticket<br/>〔UMA Federated〕
    RB-->>C: 返回 UMA 挑战和票据<br/>〔UMA Grant〕
    C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ PermissionGrantType.process()<br/>提交 UMA ticket 和请求方上下文<br/>〔UMA Grant〕
    K->>S: AuthorizationTokenService.authorize()<br/>评估资源、权限及关联策略
    alt 暂无授权
        K-->>C: 按策略拒绝或记录待批准请求
        opt 启用了资源所有者批准
            Y->>K: GET /realms/{realm}/account/resources/{id}/permissions/requests<br/>ResourceService.getPermissionRequests()<br/>账户中心读取当前资源的申请<br/>〔KC〕
            K-->>Y: 返回待处理请求
            Y->>K: PUT /realms/{realm}/account/resources/{id}/permissions<br/>ResourceService.revoke()<br/>提交所有者决定后的权限列表<br/>〔KC〕
            K->>S: ResourceService.revoke()<br/>按新权限集合更新授权，客户端另行重试
        end
    else 获准
        K-->>C: 返回 RPT<br/>〔UMA Grant〕
        C->>RB: GET /documents/{id}（资源 API 示例），携带 RPT<br/>〔UMA Grant〕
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
