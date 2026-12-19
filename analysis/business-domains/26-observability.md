# 26｜健康检查、指标与分布式追踪

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/observability/metrics-for-troubleshooting.adoc)

**员工反馈登录变慢时，如何判断问题在 Keycloak、LDAP、数据库还是应用回调？**

把一次登录拆成多次请求来观察：加载授权页、提交登录动作、完成额外验证、回调、后端换码。
不要把用户输入密码的思考时间算作 Keycloak 单次请求耗时，也不要只看一个 Pod 的 CPU。

## 四类信号分别能证明什么

| 信号 | 观察内容 | 不能单独证明 |
| --- | --- | --- |
| 健康检查 | `/health/started`、`/health/live`、`/health/ready` 分别反映启动、存活、就绪 | 每个 LDAP 提供商和每笔业务请求都正常 |
| 服务器指标 | `/metrics` 的 HTTP 请求、连接池、JVM、缓存等趋势 | 某个具体用户为什么被拒绝 |
| 事件和日志 | 登录、换码、管理操作及对应错误 | 整个调用链上每一步的耗时 |
| 追踪 | 请求与内部调用的跨度、时间和父子关系 | 审计记录完整保存或每次请求都被采样 |

## 排查顺序

1. 先确认受影响的时间段、Realm、应用和操作阶段，比较其他 Realm 与节点是否同步变慢。
2. 若就绪失败，检查启动和依赖状态，区分 [KeycloakReadyHealthCheck.call()](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/services/health/KeycloakReadyHealthCheck.java#L68) 与 [KeycloakClusterReadyHealthCheck.call()](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/services/health/KeycloakClusterReadyHealthCheck.java#L41) 的检测范围。
3. 若就绪正常而登录动作变慢，对比 HTTP 延迟、数据库连接等待和目录调用，查看 [OTelTracingProvider.startSpan()](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/tracing/OTelTracingProvider.java#L63) 与 [LDAPOperationManager.authenticate()](../../federation/ldap/src/main/java/org/keycloak/storage/ldap/idm/store/ldap/LDAPOperationManager.java#L539) 的追踪入口。
4. 若只有授权回调之后慢，分开量应用处理、令牌请求和外部资源 API；用同一时间范围核对变更前后分位数和错误率。

## 配置与验收

[管理监听器](../../docs/guides/server/management-interface.adoc) 通常使用 `9000` 端口，健康和指标需要相应开关，主监听器与管理路径可能被重新配置。
[OpenTelemetry 特性与启用追踪](../../docs/guides/observability/tracing.adoc#L17) 是不同层次，还要确认采样与导出目的地。
参考 [EventMetricsProviderTest.shouldCountSingleEventWithTagsAndFilter()](../../tests/base/src/test/java/org/keycloak/tests/events/EventMetricsProviderTest.java#L50) 和 [TracingProviderTest.traceNestedSpans()](../../tests/base/src/test/java/org/keycloak/tests/tracing/TracingProviderTest.java#L190)，验证计数维度和调用关系。
指标标签避免直接使用用户 ID 等高基数数据，日志和 Trace 中不要记录密码、完整 Cookie 或令牌。

关联领域：[05 用户联邦与外部存储](05-user-federation.md) · [16 事件、审计与外部监听器](16-events-auditing.md) · [27 缓存、集群与高可用](27-high-availability.md)。
