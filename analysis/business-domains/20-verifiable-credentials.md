# 20｜数字身份与可验证凭证

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/oid4vci.adoc)

**怎样给员工签发数字员工证，又怎样在另一次登录时验证钱包出示的凭证？**

数字员工证是持有者可向验证方出示的声明集合，不是用来登录 Keycloak 的密码，也不是用于调用订单 API 的访问令牌。
在当前 [特性定义](../../common/src/main/java/org/keycloak/common/Profile.java#L148) 中，签发 `OID4VC_VCI` 为预览，出示 `OID4VC_VP` 为实验性；部分凭证格式和预授权流程还有独立开关。

## 两次交互，三种角色

```mermaid
sequenceDiagram
    participant I as 凭证签发方
    participant W as 员工钱包
    participant V as 业务验证方
    W->>I: 获取签发元数据并完成授权
    W->>I: 请求指定凭证并按配置提供证明
    I-->>W: 返回签发的员工凭证
    V->>W: 另一次业务请求中说明所需声明
    W-->>V: 用户同意后出示凭证或部分声明
    V->>V: 核对可信来源、请求绑定与业务资格
```

Keycloak 可在不同部署或配置中扮演签发方与验证方，钱包是另一方，不能把三个角色合成一个服务端端点。

## 实现定位

1. 签发前在测试域确定凭证类型、声明来源、签发密钥和允许请求的客户端，[OID4VCIssuerWellKnownProvider.getIssuerMetadata()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerWellKnownProvider.java#L132) 发布可用能力。
2. 钱包先获得访问凭据，再调用 `POST /realms/{realm}/protocol/oid4vc/credential`，由 [OID4VCIssuerEndpoint.requestCredential()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L785) 接收请求并选择签发逻辑。
3. 出示方向从 [OID4VPIdentityProvider.performLogin()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProvider.java#L101) 发起，[OID4VPIdentityProviderEndpoint.directPost()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L161) 接收钱包响应，`verifyPresentations` 核对出示结果后继续相应身份流程。
4. [签发记录模型](../14-model-relationships.md#domain-9) 区分用户可用的凭证配置与实际签发记录，不能把记录删除等同于已经从所有钱包收回凭证。

## 验收与边界

先确认钱包与签发方支持相同的格式和证明方式，再用已授权与未授权人员、正确与不匹配的业务上下文进行对照。
[OID4VCIssuerEndpointTest.testCredentialIssuanceWithAuthZCodeFlow()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/OID4VCIssuerEndpointTest.java#L242) 是授权码签发辅助流程，[OID4VPDirectPostJwtTest.happyFlowDecryptsPresentationAndContinuesLogin()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/presentation/OID4VPDirectPostJwtTest.java#L84) 覆盖加密响应消费。
对于员工离职后的凭证有效性，应明确验证方支持的到期、状态查询和撤销机制，不能依赖浏览器退出登录。

关联领域：[01 身份认证与单点登录](01-authentication.md) · [10 凭据、注册与账号恢复](10-credentials.md) · [18 密钥、证书与信任管理](18-keys-certificates.md)。
