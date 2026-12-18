# OpenAPI Specification

[规范索引](README.md) · [规范原文](https://spec.openapis.org/oas/latest.html) · 补充 · 实验性

把管理 API 的资源、操作和数据结构发布为机器可读的接口说明。

## 从功能到代码

1. [OpenApiOptions](../../quarkus/config-api/src/main/java/org/keycloak/config/OpenApiOptions.java) 定义服务启动选项，[OpenApiPropertyMappers](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/configuration/mappers/OpenApiPropertyMappers.java#L14) 转接到 Quarkus SmallRye OpenAPI。
2. [OASModelFilter.filterOpenAPI()](../../rest/admin-v2/services/src/main/java/org/keycloak/admin/internal/openapi/OASModelFilter.java#L66) 处理 Admin v2 的模式与引用，查看 [OASModelFilter.addSecurityScheme()](../../rest/admin-v2/services/src/main/java/org/keycloak/admin/internal/openapi/OASModelFilter.java#L240) 如何描述访问要求。
3. 比较管理接口上的 `/openapi` 和 `/openapi/ui`，前者是文档，后者是可选展示页。

从一个客户端资源的 `paths` 跳到 `components.schemas`，再回到服务端资源定义，不能把文档里的安全描述当作运行时权限检查。

## 实现边界与验证

本页限定于运行时 `OPENAPI` 实验特性，依赖 `CLIENT_ADMIN_API_V2`，与构建时生成的文档不是同一开关。

看 [OpenApiDistTest.testOpenApiEndpointEnabled()](../../quarkus/tests/integration/src/test/java/org/keycloak/it/cli/dist/OpenApiDistTest.java#L68) 和 [OpenApiDistTest.testOpenApiFilter()](../../quarkus/tests/integration/src/test/java/org/keycloak/it/cli/dist/OpenApiDistTest.java#L101) 对端点与模式引用的断言。
