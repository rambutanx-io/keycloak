# 22｜组织邀请注册与已有账号入组

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**企业邀请新供应商或已有用户加入指定组织**

- 入口：管理服务邀请 → 邮件中的注册或确认链接。
- 前提：特权管理服务具备组织邀请权限，已配置组织、邮件和可用目标客户端。
- 结果：目标账号与组织建立对应成员关系。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant G as 管理服务
    participant K as Keycloak
    participant S as 会话与用户存储
    participant M as 邮箱
    participant U as 用户
    participant B as 浏览器
    G->>K: POST /admin/realms/{realm}/organizations/{id}/members/invite-user 或 invite-existing-user
    K->>S: 检查目标组织、邀请对象和客户端，记录邀请
    K->>M: 发送与本次邀请关联的链接
    K-->>G: 返回邀请处理结果，而不是用户令牌
    M-->>U: 呈现邀请邮件
    U->>B: 打开邮件链接
    B->>K: 进入带邀请上下文的注册或动作入口
    K->>S: 核对邀请状态、组织和目标账号条件
    alt 链接失效或组织不可用
        K-->>B: 返回不可继续的提示
    else 可接受邀请
        alt 新用户
            K-->>B: 展示注册或配置的身份代理入口
            B->>K: 完成建号与必要验证
        else 已有账号
            K-->>B: 要求确认身份或接受邀请
            B->>K: 按当前流程确认
        end
        K->>S: 完成成员关系并消费对应邀请
        K-->>B: 完成提示或返回已配置的应用目标
    end
```

## 关键判断与应用处理

这是受权管理入口发起的邀请，不是公开应用直接管理组织。
新用户与已有用户可能走不同页面，邀请链接绑定组织身份，不能以请求中自报的组织名代替。
邀请已发送、已消费、已授予业务角色要分别判断。

## 源码与验证

- [OrganizationMemberResource.inviteUser()](../../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationMemberResource.java#L147)、[OrganizationInvitationResource.createRegistrationLink()](../../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationInvitationResource.java#L229) 与 [InviteOrgActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/inviteorg/InviteOrgActionTokenHandler.java#L120)。
- 参考 [OrganizationInvitationTokenTest.testInvitationIsConsumedOnlyAfterConfirmation()](../../tests/base/src/test/java/org/keycloak/tests/organization/admin/OrganizationInvitationTokenTest.java#L95) 和 [OrganizationInvitationTokenTest.testRegistrationConsumesInvitation()](../../tests/base/src/test/java/org/keycloak/tests/organization/admin/OrganizationInvitationTokenTest.java#L119)。

验收：使用一个新地址和一个已有用户测试，确认不重复建号，未确认邀请不计作已入组，另测已过期邀请。
