# OAuth Client ID Metadata Document（CIMD 草案）

[规范索引](README.md) · [规范原文](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-client-id-metadata-document-00) · [实验性 · 草案](../../docs/guides/securing-apps/specifications.adoc#L37)

通过 URL 形式的客户端标识发现应用元数据。

## 从功能到代码

1. 读取 [AbstractClientIdMetadataDocumentExecutor.executeOnEvent()](../../services/src/main/java/org/keycloak/protocol/oauth2/cimd/clientpolicy/executor/AbstractClientIdMetadataDocumentExecutor.java#L363)，定位授权请求匹配策略的时机。
2. [AbstractClientIdMetadataDocumentExecutor.validateClientId()](../../services/src/main/java/org/keycloak/protocol/oauth2/cimd/clientpolicy/executor/AbstractClientIdMetadataDocumentExecutor.java#L606) 核对 URL，[AbstractPersistentClientIdMetadataDocumentProvider.determineFetchOperation()](../../services/src/main/java/org/keycloak/protocol/oauth2/cimd/provider/AbstractPersistentClientIdMetadataDocumentProvider.java#L106) 判断是否需要获取元数据。
3. 比较 [AbstractPersistentClientIdMetadataDocumentProvider.createClientMetadata()](../../services/src/main/java/org/keycloak/protocol/oauth2/cimd/provider/AbstractPersistentClientIdMetadataDocumentProvider.java#L138) 和 [AbstractPersistentClientIdMetadataDocumentProvider.updateClientMetadata()](../../services/src/main/java/org/keycloak/protocol/oauth2/cimd/provider/AbstractPersistentClientIdMetadataDocumentProvider.java#L202) 对客户端模型的处理。

CIMD 中客户端负责发布文档，授权服务器按策略读取；[动态注册](rfc-7591.md) 则由客户端主动提交注册请求。

## 实现边界与验证

`CIMD` 为实验特性，需配置信任范围和客户端策略，清单引用 draft-00，[MCP 指南](../../docs/guides/securing-apps/mcp-authz-server.adoc#L245) 已引用 draft-01。

看 [ClientIdMetadataDocumentTest.testClientIdMetadataDocumentExecutorForConfidentialClient()](../../tests/base/src/test/java/org/keycloak/tests/client/policies/ClientIdMetadataDocumentTest.java#L188)，核对元数据最终如何成为机密客户端配置。
