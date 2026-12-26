# 66｜业务应用发起数字凭证邀约

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户在员工门户点击“领取员工证”，怎样把流程交给钱包？**

- 入口：`kc_action=verifiable_credential_offer:{配置}`。
- 前提：OID4VCI 预览特性及 AIA 已启用，用户具备可签发凭证，配置按 [邀约指南](../../docs/guides/server-admin/partials/oid4vci/credential-offer-aia.adoc) 编码。
- 结果：向用户展示凭证邀约，钱包领取是独立结果。

## 背景介绍

员工门户知道用户有资格申领哪类数字证件，但真正接收证件的是用户选择的钱包，两个应用未必运行在同一台设备上。
在 OID4VCI 预览环境中，门户可以让 Keycloak 展示领取邀约，把后续签发交给钱包，而不必自己代管员工的数字凭证。

## 使用场景

- **电脑展示邀约**：员工在办公电脑上选择“领取员工证”，用手机钱包扫描页面二维码，门户只记录邀约交互，钱包另行[申请签发](67-credential-issuance.md)。
- **手机打开钱包**：员工用手机访问门户时，通过同设备链接切换到钱包，返回门户后即使已确认看过邀约，也要把“已展示”和“已领证”分开显示。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1)；[KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) | 业务门户使用 OIDC 请求触发自定义 `verifiable_credential_offer` 动作 |
| 5、8、13、15 | [KC · 凭证邀约动作](../../docs/guides/server-admin/partials/oid4vci/credential-offer-aia.adoc) | 展示二维码与门户确认属于 Keycloak；门户动作成功不等于钱包已经取得凭证 |
| 9、10、11 | [OpenID4VCI 1.0](../standards/oid4vci.md) [§4.1](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-4.1)、[§4.1.3](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-4.1.3) | 钱包收到邀约引用后按 `credential_offer_uri` 获取 Credential Offer，后续领取另有单独流程 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant AP as 应用
    participant K as Keycloak
    participant L as 钱包
    U->>AP: 点击领取员工证
    AP->>B: 带凭证邀约动作和配置进入 OIDC 授权
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>kc_action=verifiable_credential_offer:{配置}<br/>〔OIDC Core · KC〕
    K-->>B: 身份验证完成后 302 转入邀约动作
    B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>按服务端给出的 execution 继续<br/>〔KC〕
    K->>K: VerifiableCredentialOfferAction.requiredActionChallenge()<br/>核对凭证配置与用户资格
    alt 不具备资格
        K-->>B: 显示错误或回调操作失败
    else 可生成邀约
        K-->>B: VerifiableCredentialOfferAction.createCredentialsOffer()<br/>生成邀约，向浏览器展示二维码或链接<br/>〔KC〕
        par 钱包侧
            U->>L: 打开本机链接或在另一台设备扫码<br/>〔OID4VCI〕
            L->>K: GET /realms/{realm}/protocol/oid4vc/credential-offer/{nonce}<br/>OID4VCIssuerEndpoint.getCredentialOffer()<br/>使用邀约中的 nonce 读取 Credential Offer<br/>〔OID4VCI〕
            K-->>L: 返回邀约及可用授权方式<br/>〔OID4VCI〕
        and 门户侧
            U->>B: 确认已查看或取消
            B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>提交邀约页面操作，取消与成功分别处理<br/>〔KC〕
            K-->>B: OIDCLoginProtocol.authenticated()<br/>继续 OIDC 回调，返回动作状态
            B->>AP: GET /callback（门户示例）<br/>只确认邀约交互结果，不能代替钱包侧签发结果<br/>〔KC〕
        end
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.performActionOnParameters()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L475) |
| 5 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [VerifiableCredentialOfferAction.requiredActionChallenge()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/requiredactions/VerifiableCredentialOfferAction.java#L87) |
| 10 | `GET /realms/{realm}/protocol/oid4vc/credential-offer/{nonce}` | [OID4VCIssuerEndpoint.getCredentialOffer()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L668) |
| 13 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [VerifiableCredentialOfferAction.processAction()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/requiredactions/VerifiableCredentialOfferAction.java#L196) |

图中其他断点：

- 第 14 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。

## 关键判断与应用处理

动作参数是 Base64Url 编码的配置，凭证配置 ID 不是某一张已签发凭证的 ID。
门户结束 AIA 和钱包成功领取之间没有必然的先后关系。
授权码领取见 [67 钱包通过授权码领取凭证](67-credential-issuance.md)，预授权见 [68 预授权码领取凭证](68-credential-preauthorized.md)。

## 源码与验证

- [VerifiableCredentialOfferAction.requiredActionChallenge()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/requiredactions/VerifiableCredentialOfferAction.java#L87) → [VerifiableCredentialOfferAction.createCredentialsOffer()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/requiredactions/VerifiableCredentialOfferAction.java#L163) → [OID4VCIssuerEndpoint.getCredentialOffer()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L668)。
- 参考 [OID4VCActionTest.testCredentialOfferAIASuccess_authorizationCodeFlow()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/OID4VCActionTest.java#L96) 和 [OID4VCActionTest.testCredentialOfferAIACancel()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/OID4VCActionTest.java#L267)。

验收：核对门户确认、钱包实际签发记录与取消三个状态，不用一次 `kc_action_status=success` 推断钱包已经收到凭证。
