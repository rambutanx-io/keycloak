# 54｜AuthZEN 服务端实时权限判断

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**业务 API 想询问某用户此刻能否执行目标操作**

- 入口：`POST /realms/{realm}/authzen/access/v1/evaluation`。
- 前提：实验特性 AUTHZEN 已开启，调用方有权执行评估，已配置资源、范围、策略和权限。
- 结果：获得 `decision`，由调用方执行允许或拒绝。

## 背景介绍

审批系统可能需要在用户点击按钮的那一刻，根据具体订单、操作和当前上下文判断是否放行。
AuthZEN 将权限判断交给决策服务，而实际写入仍由业务 API 控制，以下案例用于评估当前仓库的实验性实现。

## 使用场景

- **单笔审批验证**：订单服务从可信来源确定审批人和目标订单，请求一次决策，只有明确允许且订单仍符合业务条件时才提交审批。
- **批量操作预检**：工作台为一批订单分别查询可用操作，逐行显示哪些可以批准；真正提交时仍由后端执行检查，不能把界面按钮状态当成持久授权。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3、8 | [OpenID AuthZEN Authorization API 1.0](../standards/authzen.md) [§6.1](https://openid.net/specs/authorization-api-1_0.html#section-6.1)、[§6.2](https://openid.net/specs/authorization-api-1_0.html#section-6.2) | 单项评估提交主体、资源、动作和上下文，读取 `decision`，不是把 HTTP 200 当允许 |
| 4、8 | [OpenID AuthZEN Authorization API 1.0](../standards/authzen.md) [§7.1](https://openid.net/specs/authorization-api-1_0.html#section-7.1)、[§7.2](https://openid.net/specs/authorization-api-1_0.html#section-7.2) | 批量评估要按每项返回值解释结果，不能把一项的允许推广到整批 |
| 5、6 | [KC · 客户端策略](../../docs/guides/server-admin/managing-clients.adoc) | Keycloak 的调用者许可和策略求值属于实验性实现，协议不定义具体策略库 |
| 9、12 | 应用规则 | 执行或拒绝订单写入是业务系统职责，决策服务不代为执行 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant A as 业务 API
    participant K as Keycloak
    participant S as 会话与用户存储
    participant DB as 业务数据
    C->>A: POST /orders/{id}/approve（业务 API 示例）
    A->>A: 校验访问身份并从可信数据确定租户和目标资源
    alt 单项评估
        A->>K: POST /realms/{realm}/authzen/access/v1/evaluation<br/>AuthZenResource.evaluate()<br/>发送 subject、resource、action、context<br/>〔AuthZEN〕
    else 多项评估
        A->>K: POST /realms/{realm}/authzen/access/v1/evaluations<br/>AuthZenResource.evaluations()<br/>提交多个请求，逐项处理 decision<br/>〔AuthZEN〕
    end
    K->>K: AuthZenResource.authenticateClient()<br/>核验调用方，不将其与被评估主体混淆<br/>〔KC〕
    K->>S: AuthZenResource.evaluateSingle()<br/>查资源、范围与策略，按上下文评估<br/>〔KC〕
    S-->>K: 返回评估所需模型
    K-->>A: 返回 decision 或调用错误<br/>〔AuthZEN〕
    alt 具备可验证的允许结果
        A->>DB: 在相同租户与资源边界内执行审批<br/>〔应用〕
        DB-->>A: 返回操作结果
        A-->>C: 返回实际审批状态
    else 拒绝或无法取得有效决策
        A-->>C: 拒绝或报告暂不可用，不执行写入<br/>〔应用〕
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `POST /realms/{realm}/authzen/access/v1/evaluation` | [AuthZenResource.evaluate()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L83) → [AuthZenResource.evaluateSingle()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L149) |
| 4 | `POST /realms/{realm}/authzen/access/v1/evaluations` | [AuthZenResource.evaluations()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L92) → [AuthZenResource.evaluateSingle()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L149) |

图中其他断点：

- 第 5 步：[AuthZenResource.authenticateClient()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L136)。

## 关键判断与应用处理

决策请求的调用凭据与被评估的 `subject` 是两个概念。
批量场景使用 `evaluations` 并逐项解释结果，不把 HTTP 200 当成全部允许。
请求失败或上下文不足时不能默认授权。

## 源码与验证

- [AuthZenResource.evaluate()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L83) → [AuthZenResource.evaluateSingle()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L149)，批量入口为 [AuthZenResource.evaluations()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L92)。
- [AuthZenEvaluationTest.testContextMismatchDeniesAccess()](../../authzen/tests/base/src/test/java/org/keycloak/tests/authzen/AuthZenEvaluationTest.java#L183)、[AuthZenEvaluationsTest.testEvaluationsBatchMixedDecisions()](../../authzen/tests/base/src/test/java/org/keycloak/tests/authzen/AuthZenEvaluationsTest.java#L138)。

验收：对照一组有权与无权对象，以及相同主体在不同上下文下的结果，确认 API 的资源读取仅发生在获准分支。
