# 04｜身份生命周期管理

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/workflows.adoc)

**员工入职、调岗、离职时，怎样证明该开的权限已开、该收回的访问已收回？**

生命周期管理是多个模块共同完成的业务流程，不是一个名为 Lifecycle 的总开关。
首先约定谁是账号状态的权威来源，例如 HR 决定雇佣状态、目录维护组成员，Keycloak 管理会话与协议，应用负责订单本地权限。

## 按对象追踪三类变化

| 阶段 | 输入与操作 | 验收证据 |
| --- | --- | --- |
| 入职 Joiner | 以稳定外部标识建立账号，分配经批准的初始组，要求验证邮箱或登记凭据 | 只有一条账户关联，首次登录完成预期动作，令牌没有超出岗位的角色 |
| 调岗 Mover | 先核对并回收原岗位组、直接角色和例外授权，再授予新岗位权限 | 原操作被拒绝，新操作可用，旧会话和已签发令牌的最长残留窗口有记录 |
| 离职 Leaver | 禁用权威来源账号，处理 Keycloak 在线及离线会话，通知下游并按政策归档 | 新登录与刷新不再成功，下游本地会话已清理，仍可关联审计事件 |

## 离职不能只做一次用户更新

```mermaid
flowchart TD
    A[人事状态变更] --> B[确认账号与所有身份来源]
    B --> C[禁用账号并收回分配]
    C --> D[处理在线会话与离线访问]
    D --> E[通知应用并核对旧令牌窗口]
    E --> F{验证是否全部通过}
    F -->|否| G[记录失败并补偿]
    F -->|是| H[按保留策略归档或删除]
```

- [DisableUserStepProvider.run()](../../services/src/main/java/org/keycloak/models/workflow/DisableUserStepProvider.java#L42) 改变 `enabled`，并不等于执行 [LogoutUserStepProvider.run()](../../services/src/main/java/org/keycloak/models/workflow/LogoutUserStepProvider.java#L56)；后者是否处理离线会话受 `include-offline-sessions` 控制，缺省为 `false`。
- 管理员显式调用 [UserResource.logout()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L833) 的路径会合并查询该用户在线与离线会话，不要把不同注销入口当成相同语义。
- `POST /admin/realms/{realm}/users/{user-id}/logout` 不能直接抹掉外部 API 持有的自包含 JWT，需另定短有效期、在线检查或撤权事件处理方式。

## 如何验证闭环

用一个测试员工重复发送同一入职通知，再模拟调岗和离职，逐次核对组、直接角色、在线会话、离线刷新和下游访问记录。
[GroupMembershipWorkflowTest.testActivateWorkflowOnGroupMembershipLeave()](../../tests/base/src/test/java/org/keycloak/tests/workflow/activation/GroupMembershipWorkflowTest.java#L94) 覆盖退组触发；[RefreshTokenTest.offlineRefreshAfterLogout()](../../tests/base/src/test/java/org/keycloak/tests/oauth/RefreshTokenTest.java#L239) 覆盖管理注销后的离线刷新。
入职审批、职责分离、定期权限复核及法定留存仍需组织流程或 IGA 系统负责。

关联领域：[03 用户、用户资料与组管理](03-user-management.md) · [15 工作流与资源自动化](15-workflows.md) · [19 身份供应、SCIM 与账号同步](19-identity-provisioning.md)。
