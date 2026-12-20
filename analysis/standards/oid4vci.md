# OpenID for Verifiable Credential Issuance 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html) · [预览](../../docs/guides/securing-apps/specifications.adoc#L36)

让钱包从 Keycloak 签发方取得可验证凭证。

## 从功能到代码

1. [§12.2.2](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-12.2.2) 要求将发现路径插在主机与签发者路径之间，本域 `GET /.well-known/openid-credential-issuer/realms/{realm}` 先到 [ServerMetadataResource.getWellKnown()](../../services/src/main/java/org/keycloak/services/resources/ServerMetadataResource.java#L60)，再由 [OID4VCIssuerWellKnownProvider.getIssuerMetadata()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerWellKnownProvider.java#L132) 发布签发能力，钱包据此选取凭证配置。
2. `POST /realms/{realm}/protocol/oid4vc/credential` 进入 [OID4VCIssuerEndpoint.requestCredential()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L785)。
3. 沿 [JwtProofValidator.validateProof()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/keybinding/JwtProofValidator.java#L93) 检查 JWT 证明处理，[OID4VCIssuerEndpoint.signCredential()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L1749) 组织签发。

旧地址 `/realms/{realm}/.well-known/openid-credential-issuer` 仍可用于兼容，当前实现会[设置弃用提示及后继地址](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerWellKnownProvider.java#L588)。
对照 [旧路径响应头测试](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/OID4VCIssuerWellKnownProviderTest.java#L830) 和 [新路径构造](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/OID4VCIssuerWellKnownProviderTest.java#L1144)，再看 [钱包授权码领取的第 2、4 步](../application-flows/67-credential-issuance.md#specs)。
授权阶段给钱包的是访问令牌，凭证端点才给出凭证本身，资源请求与凭证签发结果不能混用。

## 实现边界与验证

`OID4VC_VCI` 为预览特性，预授权码及 REST 创建凭证邀约另有实验开关，见 [签发指南](../../docs/guides/server-admin/oid4vci.adoc#L105)。

读 [OID4VCIssuerEndpointTest.testCredentialIssuanceWithAuthZCodeFlow()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/OID4VCIssuerEndpointTest.java#L242) 与 [OID4VCJWTIssuerEndpointDisabledTest.testRealmDisabledEndpoints()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/issuance/signing/OID4VCJWTIssuerEndpointDisabledTest.java#L52)，再查 [README.md](../../tests/conformance/README.md) 的两组 issuer 计划。
