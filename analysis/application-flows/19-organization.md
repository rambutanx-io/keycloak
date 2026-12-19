# 19｜组织选择与租户登录

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**同一账号属于多家客户，应用要在指定组织下启动会话**

- 入口：`O/auth` + `scope=openid organization` 或指定组织别名。
- 前提：Realm 已启用组织，用户具备成员关系，客户端已分配组织作用域和所需 Mapper。
- 结果：得到可验证的组织上下文或拒绝。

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
    B->>K: 开始登录，建立本次认证上下文
    K->>S: 查身份来源与可用组织关系
    opt 需要选择组织
        K-->>B: 展示可选组织
        U->>B: 选择本次工作组织
        B->>K: 提交选择并按绑定方式完成身份验证
    end
    K->>S: 以已验证用户核对目标组织成员关系
    alt 指定组织不存在或用户不是成员
        K-->>B: 返回失败，不建立该组织下的业务访问
    else 条件满足
        K-->>B: 应用回调及授权码
        B->>W: 提交回调
        W->>K: 兑换授权码
        K-->>W: 依据 Mapper 输出 organization 声明
        W->>A: 在已确定的租户下请求订单
        A->>A: 验证令牌并核对订单所属企业
        A-->>W: 返回结果或拒绝跨租户访问
    end
```

## 关键判断与应用处理

`organization` 可触发单组织解析或多组织选择，`organization:alias` 指定组织，`organization:*` 是成员集合而非唯一租户。
不混用不同形式，若业务需要稳定 ID 应显式配置输出。
API 仍需要按业务租户隔离数据。

## 源码与验证

- [OrganizationAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/organization/authentication/authenticators/browser/OrganizationAuthenticator.java#L85) → [OrganizationScope.valueOfScope()](../../services/src/main/java/org/keycloak/organization/protocol/mappers/oidc/OrganizationScope.java#L313) → [OrganizationMembershipMapper.setClaim()](../../services/src/main/java/org/keycloak/organization/protocol/mappers/oidc/OrganizationMembershipMapper.java#L122)。
- 对照 [OrganizationAuthenticationTest.testRequiresUserMembership()](../../tests/base/src/test/java/org/keycloak/tests/organization/authentication/OrganizationAuthenticationTest.java#L343) 和 [OrganizationAuthenticationTest.testConsentScreenRendersForMultiOrgUser()](../../tests/base/src/test/java/org/keycloak/tests/organization/authentication/OrganizationAuthenticationTest.java#L1119)。

验收：核对单组织、多组织、非成员和切换组织后的结果，不能从页面提交的企业名直接推断访问权。
