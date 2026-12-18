# Model Context Protocol · Authorization

[规范索引](README.md) · [规范原文](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) · 补充 · 授权服务器角色

把 Keycloak 作为 MCP 客户端与工具服务之间的授权服务器。

## 从功能到代码

1. MCP 客户端从 [ServerMetadataResource.getWellKnown()](../../services/src/main/java/org/keycloak/services/resources/ServerMetadataResource.java#L60) 获取 OAuth 授权服务器元数据。
2. 应用注册可走 [OIDCClientRegistrationProvider.createOIDC()](../../services/src/main/java/org/keycloak/services/clientregistration/oidc/OIDCClientRegistrationProvider.java#L88) 或按策略用 [CIMD](oauth-cimd.md)。
3. 启用资源指示器时，[ResourceIndicatorsPostProcessor.process()](../../services/src/main/java/org/keycloak/protocol/oidc/resourceindicators/ResourceIndicatorsPostProcessor.java#L21) 把目标 MCP 服务关联到令牌受众。

从客户端需要访问哪个服务出发，反查 `resource`、`aud` 和授权范围，而不是在 Keycloak 搜索工具调用处理器。

## 实现边界与验证

[仓库的 MCP 指南](../../docs/guides/securing-apps/mcp-authz-server.adoc#L85) 明确区分角色：受保护资源元数据由 MCP 服务提供，这里不实现工具调用协议。

[ClientIdMetadataDocumentTest.testResourceIndicatorAllowedForNewClientAssignsAudienceMapper()](../../tests/base/src/test/java/org/keycloak/tests/client/policies/ClientIdMetadataDocumentTest.java#L295) 展示两个扩展的连接点，不是完整 MCP 客户端互操作测试。
