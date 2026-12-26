# 22｜组织邀请注册与已有账号入组

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**企业邀请新供应商或已有用户加入指定组织**

- 入口：管理服务邀请 → 邮件中的注册或确认链接。
- 前提：特权管理服务具备组织邀请权限，已配置组织、邮件和可用目标客户端。
- 结果：目标账号与组织建立对应成员关系。

## 背景介绍

企业采购平台允许外部人员协作，但不能让任何知道公司名字的人自行加入该公司的工作区。
由有权限的管理服务先发出邀请，可以把目标组织、被邀请人和后续注册或确认动作关联起来。

## 使用场景

- **新供应商入驻**：采购主管邀请一名尚无平台账号的联系人，对方从邮件进入注册流程，接受后平台核实成员关系，再按采购规则分配可见的合同。
- **已有顾问加入第二家企业**：顾问已经有平台账号，另一家企业向该账号发出邀请，确认后沿用原来的身份并新增组织关系，下次登录时可[选择本次工作组织](19-organization.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1、2、8、9、13、15、16 | [KC · 组织邀请](../../docs/guides/server-admin/partials/organizations/managing-members.adoc) | 管理服务发邀请，用户以邀请上下文注册或确认成员资格；这不是标准客户端注册，也不是 SCIM 用户供应 |
| 8 | 对照：[Initiating User Registration via OIDC 1.0](../standards/oidc-prompt-create.md) [§4.1](https://openid.net/specs/openid-connect-prompt-create-1_0.html#section-4.1) | 邀请包含专用 `token` 参数，使用 Keycloak 注册入口不等于调用标准的 `prompt=create` |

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
    alt 通过邮箱发出新邀请
        G->>K: POST /admin/realms/{realm}/organizations/{org-id}/members/invite-user<br/>OrganizationMemberResource.inviteUser()<br/>email 和目标客户端<br/>〔KC〕
    else 明确邀请已有账号
        G->>K: POST /admin/realms/{realm}/organizations/{org-id}/members/invite-existing-user<br/>OrganizationMemberResource.inviteExistingUser()<br/>已有用户 id<br/>〔KC〕
    end
    K->>S: 检查目标组织、邀请对象和客户端，记录邀请
    K->>M: 发送与本次邀请关联的链接
    K-->>G: 返回邀请处理结果，而不是用户令牌
    M-->>U: 呈现邀请邮件
    U->>B: 打开邮件链接
    alt 新用户的注册邀请
        B->>K: GET /realms/{realm}/protocol/openid-connect/registrations<br/>AuthorizationEndpoint.buildGet()<br/>链接包含 token 与 client_id<br/>先由 AuthorizationEndpoint.register() 处理邀请<br/>〔KC〕
    else 已有用户的确认邀请
        B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>链接包含 key<br/>〔KC〕
    end
    K->>S: 核对邀请状态、组织和目标账号条件
    alt 链接失效或组织不可用
        K-->>B: 返回不可继续的提示
    else 可接受邀请
        alt 新用户
            K-->>B: 展示注册或配置的身份代理入口
            B->>K: POST /realms/{realm}/login-actions/registration<br/>LoginActionsService.processRegister()<br/>以本地注册分支为例，提交邀请上下文<br/>〔KC〕
        else 已有账号
            K-->>B: 要求确认身份或接受邀请
            B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>跟随确认页重新生成的 actionUri<br/>〔KC〕
        end
        K->>S: 完成成员关系并消费对应邀请<br/>〔KC〕
        K-->>B: 完成提示或返回已配置的应用目标
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1 | `POST /admin/realms/{realm}/organizations/{org-id}/members/invite-user` | [OrganizationMemberResource.inviteUser()](../../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationMemberResource.java#L147) → [OrganizationInvitationResource.inviteUser()](../../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationInvitationResource.java#L107) |
| 2 | `POST /admin/realms/{realm}/organizations/{org-id}/members/invite-existing-user` | [OrganizationMemberResource.inviteExistingUser()](../../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationMemberResource.java#L168) → [OrganizationInvitationResource.inviteExistingUser()](../../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationInvitationResource.java#L159) |
| 8 | `GET /realms/{realm}/protocol/openid-connect/registrations` | [OIDCLoginProtocolService.registrations()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L160) → [AuthorizationEndpoint.register()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L266) → [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) → [AuthorizationEndpoint.buildRegister()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L450) |
| 9、15 | `GET /realms/{realm}/login-actions/action-token` | [LoginActionsService.executeActionToken()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L549) → [InviteOrgActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/inviteorg/InviteOrgActionTokenHandler.java#L120) |
| 13 | `POST /realms/{realm}/login-actions/registration` | [LoginActionsService.processRegister()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L806) → [RegistrationUserCreation.success()](../../services/src/main/java/org/keycloak/authentication/forms/RegistrationUserCreation.java#L138) → [RegistrationUserCreation.addOrganizationMember()](../../services/src/main/java/org/keycloak/authentication/forms/RegistrationUserCreation.java#L355) |

## 关键判断与应用处理

这是受权管理入口发起的邀请，不是公开应用直接管理组织。
新用户与已有用户可能走不同页面，邀请链接绑定组织身份，不能以请求中自报的组织名代替。
邀请已发送、已消费、已授予业务角色要分别判断。

## 源码与验证

- [OrganizationMemberResource.inviteUser()](../../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationMemberResource.java#L147)、[OrganizationInvitationResource.createRegistrationLink()](../../services/src/main/java/org/keycloak/organization/admin/resource/OrganizationInvitationResource.java#L229) 与 [InviteOrgActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/inviteorg/InviteOrgActionTokenHandler.java#L120)。
- 参考 [OrganizationInvitationTokenTest.testInvitationIsConsumedOnlyAfterConfirmation()](../../tests/base/src/test/java/org/keycloak/tests/organization/admin/OrganizationInvitationTokenTest.java#L95) 和 [OrganizationInvitationTokenTest.testRegistrationConsumesInvitation()](../../tests/base/src/test/java/org/keycloak/tests/organization/admin/OrganizationInvitationTokenTest.java#L119)。

验收：使用一个新地址和一个已有用户测试，确认不重复建号，未确认邀请不计作已入组，另测已过期邀请。
