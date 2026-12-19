# 66｜业务应用发起数字凭证邀约

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户在员工门户点击“领取员工证”，怎样把流程交给钱包？**

- 入口：`kc_action=verifiable_credential_offer:{配置}`。
- 前提：OID4VCI 预览特性及 AIA 已启用，用户具备可签发凭证，配置按 [邀约指南](../../docs/guides/server-admin/partials/oid4vci/credential-offer-aia.adoc) 编码。
- 结果：向用户展示凭证邀约，钱包领取是独立结果。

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
    B->>K: GET O/auth，完成所需身份验证
    K->>K: 核对凭证配置与用户可领取资格
    alt 不具备资格
        K-->>B: 显示错误或回调操作失败
    else 可生成邀约
        K-->>B: 返回邀约链接或二维码页面
        par 钱包侧
            U->>L: 打开本机链接或在另一台设备扫码
            L->>K: GET R/protocol/oid4vc/credential-offer/{nonce}
            K-->>L: 返回邀约及可用授权方式
        and 门户侧
            U->>B: 确认已查看或取消
            B->>K: 提交原动作表单
            K-->>B: 返回门户授权结果及动作状态
            B->>AP: 只更新邀约交互状态
        end
    end
```

## 关键判断与应用处理

动作参数是 Base64Url 编码的配置，凭证配置 ID 不是某一张已签发凭证的 ID。
门户结束 AIA 和钱包成功领取之间没有必然的先后关系。
授权码领取见 [67 钱包通过授权码领取凭证](67-credential-issuance.md)，预授权见 [68 预授权码领取凭证](68-credential-preauthorized.md)。

## 源码与验证

- [VerifiableCredentialOfferAction.requiredActionChallenge()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/requiredactions/VerifiableCredentialOfferAction.java#L87) → [VerifiableCredentialOfferAction.createCredentialsOffer()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/requiredactions/VerifiableCredentialOfferAction.java#L163) → [OID4VCIssuerEndpoint.getCredentialOffer()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L668)。
- 参考 [OID4VCActionTest.testCredentialOfferAIASuccess_authorizationCodeFlow()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/OID4VCActionTest.java#L96) 和 [OID4VCActionTest.testCredentialOfferAIACancel()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/OID4VCActionTest.java#L267)。

验收：核对门户确认、钱包实际签发记录与取消三个状态，不用一次 `kc_action_status=success` 推断钱包已经收到凭证。
