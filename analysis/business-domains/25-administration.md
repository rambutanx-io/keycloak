# 25｜管理权限、配置与交付

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/realm-access.adoc)

**谁能替某个部门维护用户，又怎样把已有 Realm 配置交付到新环境？**

管理面控制的是谁可以修改身份系统本身，而不只是哪些员工可以使用订单功能。
管理权限、业务角色、运维平台权限应分别授予，并为每一次变更留下可审计记录。

## 最小委派示例

1. 把“查看某个部门的用户”“重置其凭据”“管理全部客户端”拆成三种管理动作，不因为需要其中一项就授予服务器管理员。
2. 在目标 Realm 评估内置管理角色和 [细粒度管理权限 V2](../../docs/guides/server-admin/partials/realm-access/fine-grain-v2.adoc)，同时检查是否已有更宽泛的管理角色。
3. 分别通过管理控制台与 Admin REST 验证被委派管理员可操作的资源和明确应被拒绝的资源，不能只验证菜单可见性。
4. 从 [AdminRoot.authenticateRealmAdminRequest()](../../services/src/main/java/org/keycloak/services/resources/admin/AdminRoot.java#L192) 追踪管理员身份，到 [RealmsAdminResource.getRealmAdmin()](../../services/src/main/java/org/keycloak/services/resources/admin/RealmsAdminResource.java#L220) 核对目标域，再看 [UserResource.updateUser()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L206) 对目标用户的管理权限检查。

## 交付配置的几个入口

| 场景 | 方式 | 需要注意 |
| --- | --- | --- |
| 在新环境初始化 Realm | 启动时 `--import-realm` | [已存在的同名 Realm 会跳过](../../docs/guides/server/importExport.adoc#L144)，不是持续同步 |
| 变更现有资源 | 管理 REST、CLI 或按资源做部分导入 | 显式决定冲突策略，查看 [RealmAdminResource.partialImport()](../../services/src/main/java/org/keycloak/services/resources/admin/RealmAdminResource.java#L1351) 与导入结果 |
| 审阅配置 | 管理控制台部分导出 | [不含用户，组织不含成员，敏感值会掩码](../../docs/guides/server/importExport.adoc#L161)，不能据此完整恢复环境 |
| Kubernetes 初始化 | `KeycloakRealmImport` | [KeycloakRealmImportController.reconcile()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakRealmImportController.java#L55) 负责导入资源，按 [Operator 指南](../../docs/guides/operator/realm-import.adoc) 不负责持续更新或删除已存在的 Realm |

离线导入、导出与生产恢复应另读 [操作前提](../../docs/guides/server/importExport.adoc#L18)，尤其是覆盖导入要求停止所有节点，Realm 文件不能替代整套数据库与密钥恢复计划。

## 验收与边界

在独立环境重复执行初始化，确认第二次不会意外覆盖已有修改；再对同一个资源比较部分导入的跳过和覆盖策略。
[PartialImportRealmTest.testEverythingSkip()](../../tests/base/src/test/java/org/keycloak/tests/admin/partialimport/PartialImportRealmTest.java#L27)、[PartialImportRealmTest.testEverythingOverwrite()](../../tests/base/src/test/java/org/keycloak/tests/admin/partialimport/PartialImportRealmTest.java#L44) 与 [RealmImportTest.testWorkingRealmImport()](../../operator/src/test/java/org/keycloak/operator/testsuite/integration/RealmImportTest.java#L110) 对应不同操作方式，不能相互替代为验证证据。

关联领域：[08 多租户与 Realm 边界](08-multi-tenancy.md) · [16 事件、审计与外部监听器](16-events-auditing.md) · [27 缓存、集群与高可用](27-high-availability.md)。
