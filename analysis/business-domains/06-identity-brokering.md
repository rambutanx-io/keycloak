# 06｜身份代理与外部账号关联

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/identity-brokering.adoc)

**供应商已经有自己的登录站，怎样让他们使用订单系统而不把密码同步过来？**

Keycloak 在上游企业 IdP 面前是依赖方或服务提供商，在下游订单应用面前是身份提供方。
两段协议可以不同，例如上游走 SAML，下游仍然只信任 `corp` 的 OIDC issuer。

## 建立双向信任配置

1. 在 **Identity providers** 选择 OIDC 或 SAML，设定稳定的别名，例如 `supplier-sso`，录入可信元数据或明确配置发行者、端点和验证密钥。
2. 把控制台显示的回调地址登记到上游应用，常见形式为 `/realms/corp/broker/supplier-sso/endpoint`；它不同于 `orders-web` 自己的回调地址。
3. 设定 First Login Flow、属性 Mapper、同步模式及是否需要后续认证，先只映射最少且可信的身份字段。
4. 让一名新供应商和一个已有本地同邮箱账号分别登录，观察自动创建、确认关联、重新证明已有身份三种分支。

```mermaid
sequenceDiagram
    participant A as 业务应用
    participant K as Keycloak
    participant I as 企业 IdP
    A->>K: 发起本地授权请求
    K->>I: 浏览器转到上游登录
    I-->>K: 经代理回调返回身份结果
    K->>K: 校验上游结果并解析账号关联
    K-->>A: 返回本域的授权结果
```

## 关联比邮箱更重要

[IdentityBrokerService.performLogin()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L409) 发起上游流程，[IdentityBrokerService.authenticated()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L722) 收到标准化的上游身份上下文。
找不到既有关联时，[IdpCreateUserIfUniqueAuthenticator.checkExistingUser()](../../services/src/main/java/org/keycloak/authentication/authenticators/broker/IdpCreateUserIfUniqueAuthenticator.java#L187) 检查潜在重复账号，随后由 First Broker Login 策略决定是否创建或要求验证。
[外部身份链接](../../model/jpa/src/main/java/org/keycloak/models/jpa/entities/FederatedIdentityEntity.java) 记录本地用户、提供商与外部用户标识；员工目录的 `FEDERATION_LINK` 则指向存储组件。

## 验收与边界

- 首次登录和再次登录应关联同一本地用户，不能仅凭来自不同上游的相同邮箱自动合并账号。
- 上游资料更新是否覆盖本地编辑取决于 Mapper 的同步模式，注销传播也要独立配置和验证。
- 对照 [KcOidcFirstBrokerLoginTest.loginWithFirstnameLastnamePopulatedFromClaims()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/broker/KcOidcFirstBrokerLoginTest.java#L154) 与 [KcOidcFirstBrokerLoginTest.testLinkAccountByReauthenticationWithDifferentBroker()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/broker/KcOidcFirstBrokerLoginTest.java#L181)，继续阅读 [首次登录处理](../../docs/guides/server-admin/partials/identity-brokering/first-login-flow.adoc)。

关联领域：[01 身份认证与单点登录](01-authentication.md) · [05 用户联邦与外部存储](05-user-federation.md) · [07 组织、成员与企业身份上下文](07-organizations.md)。
