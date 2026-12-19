# 16｜事件、审计与外部监听器

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/events.adoc)

**怎样还原“谁改了 Alice 的账号，随后登录或换码是否成功”？**

同一件业务变更通常留下多类证据，不能把服务器日志、管理员操作记录和用户事件当成同一份数据。

| 证据 | 典型内容 | 查询入口 |
| --- | --- | --- |
| 用户事件 | `LOGIN`、`LOGIN_ERROR`、`CODE_TO_TOKEN`、`REFRESH_TOKEN`，可能包含用户、客户端、会话和错误 | `GET /admin/realms/{realm}/events` |
| 管理事件 | `CREATE`、`UPDATE`、`DELETE`、`ACTION`，包括执行者、目标资源路径和操作类型 | `GET /admin/realms/{realm}/admin-events` |
| 外部监听与诊断 | 日志、通知、指标或自定义投递 | 依赖选定的 Event Listener 及其后端 |

## 配置与调查步骤

1. 在 **Realm settings → Events** 分别设置用户事件和管理员事件的保存策略；用户事件按类型与保留期取舍，不要事后才假设历史已经入库。
2. 评估是否需要 `Include representation`，它可能扩大个人数据留存范围；限制查看、导出和删除审计记录的权限。
3. 用目标用户内部 ID、域和时间窗口定位管理操作，区分管理员认证域与目标域，再查用户事件的类型和客户端。
4. 如果登录成功但订单应用仍报错，继续核对同一时间段内是否成功换码及业务 API 的决策记录。

## 源码中的两条分支

[RealmAdminResource.updateRealmEventsConfig()](../../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L883) 接收保存配置，[AdminEventBuilder.success()](../../services/src/main/java/org/keycloak/services/resources/admin/AdminEventBuilder.java#L293) 负责管理操作完成后的事件处理。
用户路径中，[EventBuilder.success()](../../server-spi-private/src/main/java/org/keycloak/events/EventBuilder.java#L245) 和 [EventBuilder.error()](../../server-spi-private/src/main/java/org/keycloak/events/EventBuilder.java#L250) 的默认发送时机不同，错误事件可通过独立事务记录，即使原业务事务回滚也可能看到失败记录。
[EventBuilder.sendNow()](../../server-spi-private/src/main/java/org/keycloak/events/EventBuilder.java#L292) 将事件存储与监听器调用分开，[JpaEventStoreProvider.onEvent()](../../model/jpa/src/main/java/org/keycloak/events/jpa/JpaEventStoreProvider.java#L115) 是数据库落点之一。

## 验收与边界

在测试域分别执行成功登录、取消授权和管理员资料修改，确认用户事件与管理事件各自出现，并验证保留策略。
参考 [EventStoreProviderTest.testEventBuilder()](../../tests/base/src/test/java/org/keycloak/tests/events/EventStoreProviderTest.java#L217)、[AdminEventStoreProviderTest.queryResourcePath()](../../tests/base/src/test/java/org/keycloak/tests/events/AdminEventStoreProviderTest.java#L191) 与 [EmailEventListenerTest.testFailedLoginEmailEvent()](../../tests/base/src/test/java/org/keycloak/tests/admin/event/EmailEventListenerTest.java#L57)。
数据库里的事件可被授权管理员清理，若需要防篡改归档，应另接受控的外部审计存储；监听器代码可从 [事件扩展指南](../../docs/guides/extensions/event-listener-spi.adoc) 开始。

关联领域：[04 身份生命周期管理](04-identity-lifecycle.md) · [21 共享安全信号与下游响应](21-shared-signals.md) · [26 健康检查、指标与分布式追踪](26-observability.md)。
