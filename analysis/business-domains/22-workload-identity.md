# 22｜服务账号与工作负载身份

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/partials/managing-clients/oidc/proc-using-a-service-account.adoc)

**夜间对账程序没有登录用户，怎样取得只能读取订单的访问令牌？**

机器身份表示“这次操作由哪个工作负载发起”，而不是借用某位员工的密码或浏览器会话。
如果任务必须代表某位用户访问其个人数据，则应单独评估用户委托、离线访问和授权撤销，不能直接用一个高权限服务账号替代所有用户。

## 最小接入流程

1. 为 `orders-reconciler` 创建独立的机密客户端，打开 Client authentication 与 Service account roles，关闭无关的浏览器授权方式。
2. 在 **Service account roles** 只授予 `orders-api` 的 `orders.read`，在专属 Client Scope 中显式允许该角色，再核对目标受众。
3. 通过受控密钥或受信工作负载断言完成客户端认证，向 `/realms/{realm}/protocol/openid-connect/token` 提交 `grant_type=client_credentials`。
4. 对账程序向订单 API 出示访问令牌，API 验证发行者、时效、受众、角色和可操作的数据范围，记录服务身份及任务批次。

## 为什么服务账号在源码里也像用户

[ClientManager.enableServiceAccount()](../../services/src/main/java/org/keycloak/services/managers/ClientManager.java#L158) 创建或关联服务账号用户，通过 `SERVICE_ACCOUNT_CLIENT_LINK` 关联客户端内部 ID。
[ClientCredentialsGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ClientCredentialsGrantType.java#L63) 使用该用户和临时会话上下文运行作用域与映射逻辑，本实现的 [ClientCredentialsGrantType.useRefreshToken()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ClientCredentialsGrantType.java#L153) 返回 `false`。
因此该授权成功不等于有人登录了浏览器，也不应依赖刷新令牌或离线令牌维持后台进程。

## 选择认证材料

| 方式 | 适用场景 | 额外管理责任 |
| --- | --- | --- |
| 客户端密钥或签名断言 | 有受控密钥存储和轮换安排的后端 | 限定密钥使用者、有效期与轮换窗口 |
| [Kubernetes ServiceAccount](../standards/kubernetes-service-accounts.md) | 有受信集群发行者的工作负载 | 配置服务账号与客户端对应关系，核对受众和信任材料 |
| [SPIFFE JWT-SVID](../standards/spiffe-jwt-svid.md) | 已有 SPIFFE 信任域的工作负载 | 当前为预览特性，需明确谁发行身份以及可信域范围 |

## 验收与边界

检查读取允许、审批拒绝、禁用服务账号后不能继续获取新令牌，以及业务日志能区分服务与人工操作。
参考 [ServiceAccountClientTest.testServiceAccountEnableDisable()](../../tests/base/src/test/java/org/keycloak/tests/admin/client/ServiceAccountClientTest.java#L77) 和 [KubernetesClientAuthTest.testValidTokenWithClientId()](../../tests/base/src/test/java/org/keycloak/tests/client/authentication/external/KubernetesClientAuthTest.java#L81)，后者只验证工作负载认证的一部分，不代表已经授予 API 权限。

关联领域：[02 访问授权与权限决策](02-authorization.md) · [11 令牌签发、刷新与撤销](11-tokens.md) · [12 客户端、协议与作用域管理](12-clients.md)。
