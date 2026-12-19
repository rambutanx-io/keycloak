# 21｜共享安全信号与下游响应

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/securing-apps/ssf-support.adoc)

**Keycloak 知道某个员工的账号已被禁用，业务系统如何得知并结束自己的本地会话？**

[SSF](../standards/ssf.md) 在当前仓库是实验性功能，本文只讨论 Keycloak 作为 Transmitter 的实现。
用户操作或管理员变更是事件来源，应用是接收方；发送通知本身不代表应用已经完成撤权。

## 先决定事件语义，再决定交付方式

| 需求 | 对应机制 | 下游建议 |
| --- | --- | --- |
| 某次登录被撤销，或凭据发生变化 | [CAEP](../standards/caep.md) | 定位会话或要求重新验证，不要把每次凭据变更都解释为账号删除 |
| 账号禁用、重新启用或删除 | [RISC](../standards/risc.md) | 关联本地账号并更新状态，重新启用不代表恢复历史特权 |
| 希望尽快收到通知 | [HTTP Push](../standards/rfc-8935.md) | 准备可接收的 HTTPS 端点、验证和重试处理 |
| 接收方不能暴露回调 | [HTTP Poll](../standards/rfc-8936.md) | 轮询待处理集合，处理后按事件标识确认，允许重复送达 |

## 配置与实现链路

1. 显式启用服务端 `SSF` 和 Realm 的发送能力，为接收应用启用对应客户端设置，限制订阅的事件和主体范围。
2. 接收方读 `/.well-known/ssf-configuration/realms/{realm}`，向 `/realms/{realm}/ssf/transmitter/streams` 建立事件流，见 [SsfStreamManagementResource.createStream()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/resources/SsfStreamManagementResource.java#L78)。
3. [SsfTransmitterEventListener.onEvent()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/event/SsfTransmitterEventListener.java#L49) 处理本地事件，[SecurityEventTokenMapper.generateSessionRevokedEvent()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/event/SecurityEventTokenMapper.java#L233) 等方法构造相应 SET，投递路径看 [PushDeliveryService.deliverEvent()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/delivery/push/PushDeliveryService.java#L51) 与 [PollDeliveryService.poll()](../../ssf/transmitter/src/main/java/org/keycloak/ssf/transmitter/delivery/poll/PollDeliveryService.java#L70)。
4. 接收方验证签名、发送方、目标受众和事件语义，以可信发送方和事件标识去重，按主体映射处理本地会话并记录处理结果。

## 验收与边界

让隔离测试用户退出登录，分别确认事件生成、接收方收到、业务执行成功三项记录；再通过重复确认或短暂不可用验证幂等和补偿。
参考 [SsfTransmitterPushDeliveryTests.testPushDeliversCaepSessionRevokedOnUserLogout()](../../ssf/tests/base/src/test/java/org/keycloak/tests/ssf/transmitter/SsfTransmitterPushDeliveryTests.java#L194) 和 [SsfTransmitterPollDeliveryTests.poll_ackOfAlreadyAckedJti_isIdempotent()](../../ssf/tests/base/src/test/java/org/keycloak/tests/ssf/transmitter/SsfTransmitterPollDeliveryTests.java#L217)。
若应用只需 OIDC 单点退出，还应比较 [后通道注销](../standards/oidc-backchannel.md)，不要为单一注销场景强行引入一套事件订阅系统。

关联领域：[04 身份生命周期管理](04-identity-lifecycle.md) · [09 会话、设备与注销](09-sessions.md) · [16 事件、审计与外部监听器](16-events-auditing.md)。
