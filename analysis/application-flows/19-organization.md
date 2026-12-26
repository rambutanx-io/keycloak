# 19｜组织选择与租户登录

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**同一账号属于多家客户，应用要在指定组织下启动会话**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` + `scope=openid organization` 或指定组织别名。
- 前提：Realm 已启用组织，用户具备成员关系，客户端已分配组织作用域和所需 Mapper。
- 结果：得到可验证的组织上下文或拒绝。

## 背景介绍

一个咨询顾问可能同时服务两家企业，仅知道他是谁，无法决定当前应展示哪家企业的合同。
应用需要在登录时确定本次工作的组织上下文，并在每次读取业务数据时把这个上下文与资源归属对应起来。

## 使用场景

- **从通用门户进入**：顾问在多个客户组织中都有成员资格，先选择本次服务的企业，再进入对应工作区，切换企业后重新核实上下文。
- **从企业专属链接进入**：供应商打开带企业别名的订单链接，应用请求指定组织并校验返回结果；尚非成员时可由管理员[发出组织邀请](22-organization-invite.md)，不能只凭链接里的别名放行。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、9、10、11 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1)；[RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§3.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-3.3)、[§4.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1) | 标准规定如何申请 scope 和交付身份结果，不指定某个企业组织的含义 |
| 2、6、7、12 | [KC · 组织作用域](../../docs/guides/server-admin/partials/organizations/mapping-organization-claims.adoc) | `organization`、`organization:alias` 和返回的组织声明是 Keycloak 扩展，API 仍要检查目标租户 |
| 13、14 | 应用规则 | 从已验证声明选择租户并隔离订单数据由业务系统实现 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    participant A as 业务 API
    W-->>B: 302 到包含组织 scope 的授权端点
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>scope=openid organization<br/>〔OIDC Core · RFC 6749 · KC〕
    K->>S: OrganizationAuthenticator.authenticate()<br/>查身份来源与可用组织关系
    opt 需要选择组织
        K-->>B: 展示可选组织
        U->>B: 选择本次工作组织
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交组织选择，按绑定方式验证用户<br/>〔KC〕
    end
    K->>S: 以已验证用户核对目标组织成员关系<br/>〔KC〕
    alt 指定组织不存在或用户不是成员
        K-->>B: 返回失败，不建立该组织下的业务访问
    else 条件满足
        K-->>B: OIDCLoginProtocol.authenticated()<br/>302 应用回调及授权码<br/>〔OIDC Core · RFC 6749〕
        B->>W: GET /callback（应用示例）<br/>〔OIDC Core · RFC 6749〕
        W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>兑换本次授权码<br/>〔OIDC Core · RFC 6749〕
        K-->>W: OrganizationMembershipMapper.setClaim()<br/>按配置输出组织上下文<br/>〔KC〕
        W->>A: GET /orders（业务 API 示例）<br/>在已确定的租户下查询<br/>〔应用〕
        A->>A: 验证令牌并核对订单所属企业<br/>〔应用〕
        A-->>W: 返回结果或拒绝跨租户访问
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [OrganizationAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/organization/authentication/authenticators/browser/OrganizationAuthenticator.java#L85) |
| 6 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [OrganizationAuthenticator.action()](../../services/src/main/java/org/keycloak/organization/authentication/authenticators/browser/OrganizationAuthenticator.java#L111) |
| 11 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) → [OrganizationMembershipMapper.setClaim()](../../services/src/main/java/org/keycloak/organization/protocol/mappers/oidc/OrganizationMembershipMapper.java#L122) |

图中其他断点：

- 第 9 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。

## 关键判断与应用处理

`organization` 可触发单组织解析或多组织选择，`organization:alias` 指定组织，`organization:*` 是成员集合而非唯一租户。
不混用不同形式，若业务需要稳定 ID 应显式配置输出。
API 仍需要按业务租户隔离数据。

## 源码与验证

- [OrganizationAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/organization/authentication/authenticators/browser/OrganizationAuthenticator.java#L85) → [OrganizationScope.valueOfScope()](../../services/src/main/java/org/keycloak/organization/protocol/mappers/oidc/OrganizationScope.java#L313) → [OrganizationMembershipMapper.setClaim()](../../services/src/main/java/org/keycloak/organization/protocol/mappers/oidc/OrganizationMembershipMapper.java#L122)。
- 对照 [OrganizationAuthenticationTest.testRequiresUserMembership()](../../tests/base/src/test/java/org/keycloak/tests/organization/authentication/OrganizationAuthenticationTest.java#L343) 和 [OrganizationAuthenticationTest.testConsentScreenRendersForMultiOrgUser()](../../tests/base/src/test/java/org/keycloak/tests/organization/authentication/OrganizationAuthenticationTest.java#L1119)。

验收：核对单组织、多组织、非成员和切换组织后的结果，不能从页面提交的企业名直接推断访问权。
