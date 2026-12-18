# OpenID Continuous Access Evaluation Profile 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-caep-1_0-final.html) · 补充 · 实验性

向订阅方传递会话撤销、凭据变更事件。

## 从功能到代码

1. [SsfTransmitterEventListener.convertUserEventToSecurityEventToken()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/event/SsfTransmitterEventListener.java#L212) 选择用户事件的映射。
2. [SecurityEventTokenMapper.generateSessionRevokedEvent()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/event/SecurityEventTokenMapper.java#L233) 构造会话撤销信号，[SecurityEventTokenMapper.generateCredentialChangeEvent()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/event/SecurityEventTokenMapper.java#L309) 负责凭据变更。
3. [CaepEvent](../../ssf/core/src/main/java/org/keycloak/ssf/event/caep/CaepEvent.java) 定义共用字段，具体撤销载荷见 [CaepSessionRevoked](../../ssf/core/src/main/java/org/keycloak/ssf/event/caep/CaepSessionRevoked.java)。

CAEP 描述发生了什么，[SET](rfc-8417.md) 是封装格式，[SSF](ssf.md) 负责协商与传递。

## 实现边界与验证

当前 [实现清单](../../docs/guides/securing-apps/ssf-support.adoc#L402) 列出 `session-revoked` 和 `credential-change`，不能推断实现了所有 CAEP 事件或下游自动阻断。

从 [SsfTransmitterPushDeliveryTests.testPushDeliversCaepSessionRevokedOnUserLogout()](../../ssf/tests/base/src/test/java/org/keycloak/tests/ssf/transmitter/SsfTransmitterPushDeliveryTests.java#L194) 到 [SsfTransmitterPushDeliveryTests.testPushDeliversCredentialChangeUpdateOnUpdateCredential()](../../ssf/tests/base/src/test/java/org/keycloak/tests/ssf/transmitter/SsfTransmitterPushDeliveryTests.java#L705) 比较两类载荷。
