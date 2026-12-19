# 12｜客户端、协议与作用域管理

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/managing-clients.adoc)

**同一用户访问两个应用时，为什么一个令牌里带部门和角色，另一个没有？**

Client 是 Realm 内注册的应用或服务，Client Scope 是可复用的协议配置，Protocol Mapper 决定哪些数据被输出到哪个协议结果。
分配给用户的角色、允许某个客户端请求的角色、最终写进令牌的声明，是三层不同的判断。

## 示例：注册 `orders-web` 与 `orders-api`

1. 在 **Clients** 创建 `orders-web`，按运行环境决定它能否安全保管客户端凭据，使用授权码流程并配置精确的回调地址、Web Origins 与 PKCE。
2. 将 `orders-api` 作为目标服务设置客户端角色，只启用真正需要的能力；给业务组分配 `orders.read`，而不是把权限分配给浏览器本身。
3. 在 `orders-web` 的 Client scopes 中检查专属及共享配置，区分默认附加的范围和需在 `scope` 中请求的可选范围。
4. 通过 Mapper 配置目标受众、角色和所需属性，用 **Evaluate** 对同一用户比较带与不带某个可选范围的示例结果。

## 源码定位

| 层次 | 入口 | 看什么 |
| --- | --- | --- |
| 创建客户端 | [ClientsResource.createClient()](../../services/src/main/java/org/keycloak/services/resources/admin/ClientsResource.java#L216) | 协议与基本配置，区分 `CLIENT.ID` 和协议 `client_id` |
| 策略 | [DefaultClientPolicyManager.triggerOnEvent()](../../services/src/main/java/org/keycloak/services/clientpolicy/DefaultClientPolicyManager.java#L49) | 哪些客户端命中既有策略，是否会拒绝配置或请求 |
| 有效范围 | [TokenManager.getRequestedClientScopes()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L639) 和 [TokenManager.getAccess()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L601) | 客户端自身、默认范围、当前请求的可选范围和角色过滤 |
| 协议输出 | [TokenManager.transformAccessToken()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L937) | 哪些映射器对 Access Token 生效 |
| 预览 | [ClientScopeEvaluateResource.generateExampleAccessToken()](../../services/src/main/java/org/keycloak/services/resources/admin/ClientScopeEvaluateResource.java#L274) | 为什么预览不等于实际登录和资源服务器验证 |

## 验收与边界

给 `reports-web` 复用同一份共享作用域后再修改它，观察两个客户端是否一起改变；若只希望影响单个应用，则使用其专属配置。
参考 [ClientScopeEvaluateTest.testGenerateAccessTokenWithOptionalScope()](../../tests/base/src/test/java/org/keycloak/tests/admin/client/ClientScopeEvaluateTest.java#L99) 和 [ClientProtocolValidationTest.testCreateClientWithSamlProtocol()](../../tests/base/src/test/java/org/keycloak/tests/admin/client/ClientProtocolValidationTest.java#L74)，区分 OIDC 声明映射与 SAML 客户端配置。
管理端的 `{client-uuid}` 与令牌中的 `azp` 不必相等，参见 [客户端作用域模型图](../14-model-relationships.md#domain-3)。

关联领域：[02 访问授权与权限决策](02-authorization.md) · [11 令牌签发、刷新与撤销](11-tokens.md) · [22 服务账号与工作负载身份](22-workload-identity.md)。
