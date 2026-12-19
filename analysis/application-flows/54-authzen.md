# 54｜AuthZEN 服务端实时权限判断

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**业务 API 想询问某用户此刻能否执行目标操作**

- 入口：`POST R/authzen/access/v1/evaluation`。
- 前提：实验特性 AUTHZEN 已开启，调用方有权执行评估，已配置资源、范围、策略和权限。
- 结果：获得 `decision`，由调用方执行允许或拒绝。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant A as 业务 API
    participant K as Keycloak
    participant S as 会话与用户存储
    participant DB as 业务数据
    C->>A: 请求审批订单
    A->>A: 校验访问身份并从可信数据确定租户和目标资源
    A->>K: 以获准客户端提交 subject、resource、action、context
    K->>K: 验证调用者和请求结构
    K->>S: 查对应资源、操作范围和约束策略
    S-->>K: 返回评估所需模型
    K-->>A: 返回 decision 或调用错误
    alt 具备可验证的允许结果
        A->>DB: 在相同租户与资源边界内执行审批
        DB-->>A: 返回操作结果
        A-->>C: 返回实际审批状态
    else 拒绝或无法取得有效决策
        A-->>C: 拒绝或报告暂不可用，不执行写入
    end
```

## 关键判断与应用处理

决策请求的调用凭据与被评估的 `subject` 是两个概念。
批量场景使用 `evaluations` 并逐项解释结果，不把 HTTP 200 当成全部允许。
请求失败或上下文不足时不能默认授权。

## 源码与验证

- [AuthZenResource.evaluate()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L83) → [AuthZenResource.evaluateSingle()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L149)，批量入口为 [AuthZenResource.evaluations()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L92)。
- [AuthZenEvaluationTest.testContextMismatchDeniesAccess()](../../authzen/tests/base/src/test/java/org/keycloak/tests/authzen/AuthZenEvaluationTest.java#L183)、[AuthZenEvaluationsTest.testEvaluationsBatchMixedDecisions()](../../authzen/tests/base/src/test/java/org/keycloak/tests/authzen/AuthZenEvaluationsTest.java#L138)。

验收：对照一组有权与无权对象，以及相同主体在不同上下文下的结果，确认 API 的资源读取仅发生在获准分支。
