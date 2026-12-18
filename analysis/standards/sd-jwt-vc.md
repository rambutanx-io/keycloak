# SD-JWT-based Verifiable Credentials（草案）

[规范索引](README.md) · [规范原文](https://www.ietf.org/archive/id/draft-ietf-oauth-sd-jwt-vc-13.html) · 补充 · 格式草案

按 `dc+sd-jwt` 格式组织和签发可选择披露的凭证。

## 从功能到代码

1. [SdJwtCredentialBuilder.getSupportedFormat()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/credentialbuilder/SdJwtCredentialBuilder.java#L40) 声明格式，[SdJwtCredentialBuilder.buildCredentialBody()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/credentialbuilder/SdJwtCredentialBuilder.java#L45) 准备声明。
2. [SdJwtCredentialSigner.signCredential()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/signing/SdJwtCredentialSigner.java#L53) 生成凭证，[SdJwtCredentialSigner.addHaipX5cHeader()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/signing/SdJwtCredentialSigner.java#L81) 按要求处理证书信息。
3. 验证方向参考 [OID4VPIdentityProviderEndpoint.verifyPresentation()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L450)。

从凭证类型 `vct` 出发，区分格式定义、底层 [选择性披露](rfc-9901.md) 和外层 [OID4VCI](oid4vci.md) 传输。

## 实现边界与验证

[仓库文档](../../docs/guides/server-admin/oid4vci.adoc#L32) 引用 draft-13，版本与支持的格式必须按签发方元数据判断。

[OID4VCSdJwtAuthorizationCodeFlowTest.verifyCredentialStructure()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/issuance/OID4VCSdJwtAuthorizationCodeFlowTest.java#L44) 关注最终结构，授权详情场景可对照 [OID4VCSdJwtAuthorizationDetailsFlowTest.verifyCredentialStructure()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/issuance/signing/OID4VCSdJwtAuthorizationDetailsFlowTest.java#L26)。
