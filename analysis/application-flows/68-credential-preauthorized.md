# 68｜预授权码领取凭证

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**签发方已预先核准资格，钱包如何按邀约领取？**

- 入口：`/realms/{realm}/protocol/openid-connect/token` 的 `pre-authorized_code` 分支。
- 前提：实验性，仅用于隔离验证，除 OID4VCI 之外还需开启预授权特性，REST 创建邀约另有开关。
- 结果：钱包取得限于本次签发的访问资格，再申请凭证。

## 背景介绍

在柜台先核验身份、稍后用钱包领证的流程中，签发方需要把已经批准的领取资格交给钱包。
预授权码把核准结果和领取请求关联起来，当前实现属于实验特性，以下两种情境都只适合隔离验证。

## 使用场景

- **模拟柜台交付**：测试人员为指定账号生成限时邀约，模拟用户用钱包读取邀约，并在策略要求时输入另行提供的交易码，确认签发结果对应预先核准的证件。
- **核准后延迟领取**：模拟用户隔一段时间再打开邀约，观察过期后是否需要重新申请；若业务要求用户领取时在线登录并明确同意，则对照[授权码领取](67-credential-issuance.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1 | [KC · 生成邀约](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L466) | 为用户生成邀约的 REST 管理能力需要额外实验开关，不是标准 Credential Endpoint |
| 6、8 | [OpenID4VCI 1.0](../standards/oid4vci.md) [§4.1.3](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-4.1.3)、[§12.2.2](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-12.2.2) | 钱包按 URI 读取邀约与签发方元数据，不把邀约 URL 当作授权码 |
| 10、11、15 | [OpenID4VCI 1.0](../standards/oid4vci.md) [§3.5](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-3.5)、[§6.1](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-6.1)、[§6.2](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-6.2) | 预授权码及可选 `tx_code` 由 OID4VCI 规定；Keycloak 的该分支仍为实验性 |
| 16、17 | [OpenID4VCI 1.0](../standards/oid4vci.md) [§8.2](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-8.2)、[§8.3](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-8.3) | 兑换访问资格后再请求凭证，令牌响应不等于签发结果 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant G as 管理服务
    participant K as Keycloak
    participant O as 一次性数据存储
    participant U as 用户
    participant L as 钱包
    G->>K: GET /realms/{realm}/protocol/oid4vc/create-credential-offer<br/>OID4VCIssuerEndpoint.createCredentialOffer()<br/>本例启用单独的 REST 邀约特性<br/>指定 credential_configuration_id、pre_authorized=true 与目标用户<br/>〔KC〕
    K->>O: OID4VCIssuerEndpoint.createCredentialOffer()<br/>保存资格、有效期和关联信息
    K-->>G: 返回受控邀约引用
    G->>U: 通过约定渠道交付邀约
    U->>L: 让钱包读取邀约
    L->>K: GET /realms/{realm}/protocol/oid4vc/credential-offer/{nonce}<br/>OID4VCIssuerEndpoint.getCredentialOffer()<br/>依据受控邀约链接读取凭证邀约<br/>〔OID4VCI〕
    K-->>L: 返回 Credential Offer 与授权选项
    L->>K: GET /.well-known/openid-credential-issuer/realms/{realm}<br/>ServerMetadataResource.getWellKnown()<br/>读取相应签发者能力<br/>〔OID4VCI〕
    K-->>L: 返回凭证配置与服务地址
    opt 需要交易确认
        U->>L: 按要求完成额外确认<br/>〔OID4VCI〕
    end
    L->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ PreAuthorizedCodeGrantType.process()<br/>预授权码、按需提交的 tx_code 和客户端材料<br/>〔OID4VCI〕
    K->>O: PreAuthorizedCodeGrantType.verifyPreAuthCode()<br/>核对授权码及适用的签发条件
    alt 已失效或条件不满足
        K-->>L: 拒绝兑换，不调用凭证端点
    else 兑换成功
        K->>O: PreAuthorizedCodeGrantType.markPreAuthCodeAsUsed()<br/>完成校验后标记为已使用
        K-->>L: 200 返回访问令牌<br/>〔OID4VCI〕
        L->>K: POST /realms/{realm}/protocol/oid4vc/credential<br/>OID4VCIssuerEndpoint.requestCredential()<br/>使用访问令牌申请凭证，并按策略出示证明<br/>〔OID4VCI〕
        K-->>L: 返回凭证或签发错误<br/>〔OID4VCI〕
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1 | `GET /realms/{realm}/protocol/oid4vc/create-credential-offer` | [OID4VCIssuerEndpoint.createCredentialOffer()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L466) |
| 6 | `GET /realms/{realm}/protocol/oid4vc/credential-offer/{nonce}` | [OID4VCIssuerEndpoint.getCredentialOffer()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L668) |
| 8 | `GET /.well-known/openid-credential-issuer/realms/{realm}` | [ServerMetadataResource.getWellKnown()](../../services/src/main/java/org/keycloak/services/resources/ServerMetadataResource.java#L60) → [OID4VCIssuerWellKnownProvider.getIssuerMetadata()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerWellKnownProvider.java#L132) |
| 11 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [PreAuthorizedCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/PreAuthorizedCodeGrantType.java#L81) → [PreAuthorizedCodeGrantType.verifyPreAuthCode()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/PreAuthorizedCodeGrantType.java#L301) |
| 16 | `POST /realms/{realm}/protocol/oid4vc/credential` | [OID4VCIssuerEndpoint.requestCredential()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L785) |

图中其他断点：

- 第 14 步：[PreAuthorizedCodeGrantType.markPreAuthCodeAsUsed()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/PreAuthorizedCodeGrantType.java#L325)。

## 关键判断与应用处理

此码不是 OIDC 浏览器授权码，也不是设备登录用户码。
按邀约与策略可能需要独立交易码或客户端证明。
[当前指南](../../docs/guides/server-admin/oid4vci.adoc#L105) 明确该功能不用于生产。

## 源码与验证

- [PreAuthorizedCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/PreAuthorizedCodeGrantType.java#L81) → [PreAuthorizedCodeGrantType.verifyPreAuthCode()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/PreAuthorizedCodeGrantType.java#L301) → [OID4VCIssuerEndpoint.requestCredential()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L785)。
- 参考 [OID4VCJWTIssuerEndpointPreAuthTest.testCredentialIssuancePreAuth()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/preauth/OID4VCJWTIssuerEndpointPreAuthTest.java#L65) 和 [PreAuthorizedCodeGrantTypeTest.shouldAcceptOfferWithinConfiguredLifespan()](../../services/src/test/java/org/keycloak/protocol/oidc/grants/PreAuthorizedCodeGrantTypeTest.java#L30)。

验收：验证邀约到期和正常领取两个路径，分别核对访问令牌和最终凭证，不能把邀约已下载等同于完成兑换。
