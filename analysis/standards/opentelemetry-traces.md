# OpenTelemetry Trace API

[规范索引](README.md) · [规范原文](https://opentelemetry.io/docs/specs/otel/trace/) · 补充 · 可观测性

为请求和内部操作创建可关联的追踪跨度。

## 从功能到代码

1. [TracingPropertyMappers.getPropertyMappers()](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/configuration/mappers/TracingPropertyMappers.java#L51) 将 Keycloak 的追踪设置转为运行时属性。
2. [OTelTracingProviderFactory.create()](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/tracing/OTelTracingProviderFactory.java#L38) 选择具体 Provider，[OTelTracingProvider.startSpan()](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/tracing/OTelTracingProvider.java#L63) 建立跨度。
3. 通过 [OTelTracingProvider.trace()](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/tracing/OTelTracingProvider.java#L116) 和 [OTelTracingProvider.endSpan()](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/tracing/OTelTracingProvider.java#L81) 看正常与异常结束如何处理。

追踪中的父子跨度表示操作调用关系，不代表 [用户会话](../11-session-models.md) 的父子关系，不能用 Trace ID 替代用户身份。

## 实现边界与验证

`OPENTELEMETRY` 默认特性与运行时启用追踪、配置导出目标是不同层次，本页只覆盖 Traces，不把日志和指标一并视为默认启用。

对照 [TracingProviderTest.traceNestedSpans()](../../tests/base/src/test/java/org/keycloak/tests/tracing/TracingProviderTest.java#L190) 和 [TracingProviderTest.traceWithError()](../../tests/base/src/test/java/org/keycloak/tests/tracing/TracingProviderTest.java#L171)，检查嵌套与错误分支。
