# OpenID Shared Signals Framework 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-sharedsignals-framework-1_0-final.html) · 补充 · 实验性

配置事件流，把安全状态变化发送给下游系统。

## 从功能到代码

1. `GET /.well-known/ssf-configuration/realms/{realm}` 由 [SsfTransmitterMetadataWellKnownProvider.getConfig()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/metadata/SsfTransmitterMetadataWellKnownProvider.java#L21) 组织元数据。
2. `POST /realms/{realm}/ssf/transmitter/streams` 经 [SsfTransmitterResource.getStreamManagementEndpoint()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/resources/SsfTransmitterResource.java#L25) 到 [StreamService.createStream()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/stream/StreamService.java#L116)。
3. [SsfTransmitterEventListener.onEvent()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/event/SsfTransmitterEventListener.java#L49) 处理本地事件，按流配置选择 [推送](rfc-8935.md) 或 [轮询](rfc-8936.md)。

先看控制面的 Stream 订阅，再看数据面的事件，不要把建立流与已经收到通知视为一件事。

## 实现边界与验证

这里是 Transmitter 端，`SSF` 为实验特性，还需要 Realm 和接收客户端的配置，参见 [共享信号指南](../../docs/guides/securing-apps/ssf-support.adoc#L98)。

读 [SsfTransmitterMetadataTests.testWellKnownMetadata()](../../ssf/tests/base/src/test/java/org/keycloak/tests/ssf/transmitter/SsfTransmitterMetadataTests.java#L60) 和 [SsfTransmitterStreamManagementTests.testCreateStreamReturnsFullEventTypeUris()](../../ssf/tests/base/src/test/java/org/keycloak/tests/ssf/transmitter/SsfTransmitterStreamManagementTests.java#L207)。
