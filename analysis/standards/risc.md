# OpenID Risk Incident Sharing and Coordination 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-risc-1_0-final.html) · 补充 · 实验性

把账号禁用、启用和删除映射成风险事件。

## 从功能到代码

1. [SsfTransmitterEventListener.convertAdminEventToSecurityEventToken()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/event/SsfTransmitterEventListener.java#L443) 解释管理操作。
2. [SecurityEventTokenMapper.generateAccountDisabledEvent()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/event/SecurityEventTokenMapper.java#L369) 与 [SecurityEventTokenMapper.generateAccountEnabledEvent()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/event/SecurityEventTokenMapper.java#L407) 区分状态变更。
3. 查看 [RiscAccountDisabled](../../ssf/core/src/main/java/org/keycloak/ssf/event/risc/RiscAccountDisabled.java) 的原因与时间字段，以及 [SecurityEventTokenMapper.generateAccountPurgedEvent()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/event/SecurityEventTokenMapper.java#L454) 的删除通知。

账号被禁用与某个登录会话被撤销是不同事件，后者对应 [CAEP](caep.md)。

## 实现边界与验证

[项目说明](../../docs/guides/securing-apps/ssf-support.adoc#L404) 限定了删除事件的触发来源，不能期待每条内部清理路径都产生通知。

对照 [SsfTransmitterAccountStateEventTests.adminDisablesUser_deliversAccountDisabledEvent()](../../ssf/tests/base/src/test/java/org/keycloak/tests/ssf/transmitter/SsfTransmitterAccountStateEventTests.java#L145) 与 [SsfTransmitterAccountStateEventTests.adminUpdatesUserWithoutEnabledChange_noPush()](../../ssf/tests/base/src/test/java/org/keycloak/tests/ssf/transmitter/SsfTransmitterAccountStateEventTests.java#L181)。
