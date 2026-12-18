# OpenID AuthZEN Authorization API 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/authorization-api-1_0.html) · [实验性](../../docs/guides/securing-apps/specifications.adoc#L38)

策略执行点询问某个主体能否对资源执行动作。

## 从功能到代码

1. [AuthZenWellKnownProvider.getConfig()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenWellKnownProvider.java#L36) 发布可用的决策地址。
2. `POST /realms/{realm}/authzen/access/v1/evaluation` 经 [AuthZenResource.evaluate()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L83) 到 [AuthZenResource.evaluateSingle()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L149)。
3. 批量路径 `evaluations` 则由 [AuthZenResource.evaluations()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L92) 和 [AuthZenResource.mergeDefaults()](../../authzen/services/src/main/java/org/keycloak/authorization/authzen/AuthZenResource.java#L128) 合并默认项。

逐项对应 `subject`、`resource`、`action`、`context` 和返回的 `decision`，注意发起查询的客户端与被查询主体可以不同。

## 实现边界与验证

`AUTHZEN` 为实验性特性，依赖配置好的资源、作用域与策略，返回决策并不代替应用执行授权结果。

从 [AuthZenEvaluationTest.testContextMismatchDeniesAccess()](../../authzen/tests/base/src/test/java/org/keycloak/tests/authzen/AuthZenEvaluationTest.java#L183) 和 [AuthZenEvaluationsTest.testEvaluationsBatchMixedDecisions()](../../authzen/tests/base/src/test/java/org/keycloak/tests/authzen/AuthZenEvaluationsTest.java#L138) 看上下文和批量结果。
