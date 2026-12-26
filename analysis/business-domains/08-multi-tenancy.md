# 08｜多租户与 Realm 边界

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/configuring-realms.adoc)

**接入第二家企业时，应新建 Realm，还是在现有 Realm 里新增 Organization？**

选型的关键是需要独立哪些信任和管理边界，而不是企业总数。
本例假设一个订单平台服务多家供应商，业务表中仍有自己的租户主键。

## 决策表

| 判断 | 每租户一个 Realm | 同一 Realm 多个 Organization |
| --- | --- | --- |
| 发行者与验证密钥 | 按 Realm 配置，应用维护可信 issuer 集合 | 同一发行者，需另外核对组织上下文 |
| 同一人跨企业任职 | 通常为不同 Realm 中的独立用户，可通过相同上游登录 | 同一 Realm 用户可有多条成员关系 |
| 密码策略、浏览器流程、客户端配置 | 可各自维护 | 域级配置共用，可按客户端、流程条件和组织上下文细分 |
| 运维代价 | 每次应用变更需要考虑多域配置一致性 | 统一维护，但应用要严格处理成员关系、切换和隔离 |
| 独立数据库、网络或监管隔离 | 一个实例中的不同 Realm 本身不提供物理隔离 | 也不提供物理隔离，必要时评估独立部署 |

若选择每租户一个 Realm，参见[管理域与业务域隔离实测](../realm-defaults/07-realm-isolation.md)，其中用三个域的同名用户对照平台管理员委派、客户本地授权和业务令牌的隔离边界。

## 两种访问路径

- **独立域**：由受信配置把租户 A 映射到其 Realm 及发现地址，验证令牌时要求发行者和目标 API 受众匹配，主体按 `iss + sub` 识别。
- **共享域**：验证同一 Realm 的令牌后，将已验证的组织成员关系映射到业务租户，再检查当前请求的目标资源属于该租户。
- **两种方案都要做**：将租户纳入数据查询、缓存键、异步作业和审计上下文，不能只隐藏管理菜单或接受浏览器提交的 `tenantId`。

## 源码中如何看到边界

[RealmsResource.resolveRealmAndUpdateSession()](../../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L184) 把 URL 路径中的 Realm 名称解析为本次请求的目标 Realm，[OIDCWellKnownProvider.getConfig()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCWellKnownProvider.java#L106) 构造该域的发行者及端点。
管理侧从 [RealmsAdminResource.getRealmAdmin()](../../services/src/main/java/org/keycloak/services/resources/admin/RealmsAdminResource.java#L220) 看目标域选择和管理权限评估器，而非按管理员登录域猜测操作目标。
组织模式的差异则在 [OrganizationMembershipMapper.resolveFromRequestedScopes()](../../services/src/main/java/org/keycloak/organization/protocol/mappers/oidc/OrganizationMembershipMapper.java#L150)，它在同一域内解释组织选择，不创建第二个 issuer。

## 验收与边界

在两域分别创建同名客户端和用户，验证查找不会串域；在共享域的两个组织中构造同名组，用同一用户切换组织后检查请求和缓存结果。
[CrossRealmCacheIsolationTest.testCannotReadMasterUserThroughOwnRealm()](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/rbac/CrossRealmCacheIsolationTest.java#L60) 覆盖域内查找隔离，[OrganizationGroupIsolationTest.testOrgGroupsSeparateFromRealmGroupsWithSameName()](../../tests/base/src/test/java/org/keycloak/tests/organization/group/OrganizationGroupIsolationTest.java#L215) 覆盖组织组与域组的分离。
两者都不验证订单数据库的行级隔离，这一点必须在业务系统中测试。

关联领域：[07 组织、成员与企业身份上下文](07-organizations.md) · [12 客户端、协议与作用域管理](12-clients.md) · [25 管理权限、配置与交付](25-administration.md)。
