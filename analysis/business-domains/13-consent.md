# 13｜用户同意与授权记录

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/managing-clients.adoc)

**用户曾经允许应用访问邮箱，后来应用又请求另一项数据，是否必须重新确认？**

用户同意记录的是某个用户针对某个应用已批准的范围。
它不创建业务角色，也不自动满足企业的数据用途登记、同意版本留档或法定留存要求。

## 从首次确认到撤销

1. 在客户端设置中开启 `Consent Required`，为可展示的 Client Scope 配置明确的用户可读说明，并将额外资料范围配置为可选。
2. 应用发起授权，Keycloak 根据本次请求、已授予范围和显示设置计算需要确认的内容，见 [AuthenticationManager.getClientScopesToApproveOnConsentScreen()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1334)。
3. 用户确认或取消时，`POST /realms/{realm}/login-actions/consent` 进入 [LoginActionsService.processConsent()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1070)；批准后形成或更新 [UserConsentModel](../../server-spi/src/main/java/org/keycloak/models/UserConsentModel.java)。
4. 后续仅请求已批准范围时可能不再显示相同确认页，新增范围或显式请求重新确认时要重新检查，不能把第一次批准视为永久全量同意。
5. 用户可以在账户控制台的应用页查看、撤销授权，管理员也能按用户检查已授予范围。

## 从三个接口分辨影响对象

| 动作 | 观察位置 | 影响 |
| --- | --- | --- |
| 读取已授权范围 | [AccountRestService.getConsent()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L351) | 当前用户与特定客户端的记录 |
| 撤销应用同意 | [UserConsentManager.revokeConsentToClient()](../../services/src/main/java/org/keycloak/services/managers/UserConsentManager.java#L48) | 尝试撤销同意及离线访问，实际撤销同意时还会处理客户端注销和协议回调 |
| 仅结束该应用会话 | [AccountRestService.revokeApplicationSessions()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L408) | 清理目标客户端关联，和改变授权记录不是同一个 API |

在标准本地存储中，`USER_CONSENT` 和 `USER_CONSENT_CLIENT_SCOPE` 分别描述主记录和获准的作用域明细，见 [关系图](../14-model-relationships.md#domain-3)。

## 验收与边界

分别测试首次拒绝、批准、增加可选范围和撤销后再次申请，并记录每次是否出示确认页、令牌是否包含目标字段。
[ConsentsTest.testConsentCancel()](../../tests/base/src/test/java/org/keycloak/tests/admin/ConsentsTest.java#L254) 检查取消路径，[UserConsentModelTest.updateWithClientScopeRemovalTest()](../../tests/base/src/test/java/org/keycloak/tests/model/UserConsentModelTest.java#L242) 验证范围移除对记录的影响。
撤销未来访问不等于删除客户端之前合法取得并保存的数据，应用还需要自己的删除和保留策略。

关联领域：[11 令牌签发、刷新与撤销](11-tokens.md) · [12 客户端、协议与作用域管理](12-clients.md) · [14 账户控制台与用户自助服务](14-account-console.md)。
