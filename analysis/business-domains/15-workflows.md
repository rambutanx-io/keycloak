# 15｜工作流与资源自动化

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/workflows.adoc)

**怎样在用户创建后发送通知，并让失败的后台步骤可以被发现和恢复？**

Workflows 编排用户、客户端等资源的后续操作，不负责决定当前浏览器显示哪张认证表单。
当前代码将 [WORKFLOWS](../../common/src/main/java/org/keycloak/common/Profile.java#L174) 列为默认特性，具体自动化仍需在 Realm 中定义并启用。

## 用最小流程验证事件链

在测试 Realm 配好 SMTP 和测试收件人，进入 **Workflows → Create**，从只发送通知的流程开始，先不附带任何授权动作。

```yaml
name: Welcome new order users
on: user-created
steps:
  - uses: notify-user
    with:
      message: "Welcome to the order portal."
```

这段定义会匹配域内的用户创建事件，名称中的 `order` 并不会限制触发对象。
如果只针对某一群体，需要明确 `if` 条件或选择更窄的事件，并确认条件所依据的字段不能由普通用户自行伪造。

## 从定义到执行

```mermaid
flowchart LR
    Event[资源事件] --> Filter[匹配 on 与 if]
    Filter --> Run[创建或推进执行]
    Run --> Step{步骤到期了吗}
    Step -->|是| Worker[后台线程执行]
    Step -->|否| Store[记录计划状态]
    Worker -->|失败保留待执行步骤| Store
    Store --> Scan[定时检查到期步骤]
    Scan --> Worker
```

1. [WorkflowsResource.create()](../../services/src/main/java/org/keycloak/workflow/admin/resource/WorkflowsResource.java#L76) 接收管理端的流程定义，[Workflow.getSteps()](../../server-spi-private/src/main/java/org/keycloak/models/workflow/Workflow.java#L142) 用组件关系读取有序步骤。
2. [WorkflowEventListener.onEvent()](../../services/src/main/java/org/keycloak/models/workflow/WorkflowEventListener.java#L32) 处理相关事件，[DefaultWorkflowProvider.submit()](../../model/jpa/src/main/java/org/keycloak/models/workflow/DefaultWorkflowProvider.java#L179) 进入工作流处理；没有配置 `on` 的流程还可通过 [WorkflowResource.activate()](../../services/src/main/java/org/keycloak/workflow/admin/resource/WorkflowResource.java#L157) 手工启动。
3. [JpaWorkflowStateProvider.scheduleStep()](../../model/jpa/src/main/java/org/keycloak/models/workflow/JpaWorkflowStateProvider.java#L68) 保存待执行状态，[DefaultWorkflowProvider.runScheduledSteps()](../../model/jpa/src/main/java/org/keycloak/models/workflow/DefaultWorkflowProvider.java#L184) 处理到期步骤，实际发送通知看 [NotifyUserStepProvider.run()](../../services/src/main/java/org/keycloak/models/workflow/NotifyUserStepProvider.java#L52)。

## 时序、失败和验收

[执行引擎说明](../../docs/guides/server-admin/partials/workflows/understanding-workflows-engine.adoc) 明确即时步骤也在后台运行；`after` 表示延迟条件，实际执行还取决于扫描周期与队列负载。
[失败处理](../../docs/guides/server-admin/partials/workflows/handling-failures.adoc) 说明失败的步骤可被重试，因此通知和外部写入都要考虑幂等，不能把管理员保存成功当成邮件已送达。
测试时分别核对工作流状态、收件箱与日志，再关闭流程验证新事件不再触发。
参考 [UserCreationWorkflowTest.testActivateWorkflowOnUserCreation()](../../tests/base/src/test/java/org/keycloak/tests/workflow/activation/UserCreationWorkflowTest.java#L31) 和 [WorkflowScheduleTest.testScheduleWithDisabledWorkflow()](../../tests/base/src/test/java/org/keycloak/tests/workflow/WorkflowScheduleTest.java#L69)；涉及授权的设计还应读 [工作流安全边界](../../docs/guides/server-admin/partials/workflows/security-considerations.adoc)。

关联领域：[04 身份生命周期管理](04-identity-lifecycle.md) · [16 事件、审计与外部监听器](16-events-auditing.md) · [24 扩展机制与 Provider 生命周期](24-provider-spi.md)。
