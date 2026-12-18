# OpenID4VC High Assurance Interoperability Profile 1.0

[规范索引](README.md) · [规范原文](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0-final.html) · 补充 · 签发方测试配置

将钱包客户端认证、密钥绑定与签发流程组合成高保证互操作场景。

## 从功能到代码

1. 客户端实例认证看 [AttestationBasedClientAuthenticator.authenticateClient()](../../services/src/main/java/org/keycloak/authentication/authenticators/client/AttestationBasedClientAuthenticator.java#L108)，访问令牌持有者证明看 [DPoPUtil.handleDPoPHeader()](../../services/src/main/java/org/keycloak/services/util/DPoPUtil.java#L146)。
2. 凭证端点通过 [JwtProofValidator.checkCryptographicKeyBinding()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/keybinding/JwtProofValidator.java#L213) 检查密钥绑定。
3. SD-JWT VC 场景的证书链信息看 [SdJwtCredentialSigner.addHaipX5cHeader()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/signing/SdJwtCredentialSigner.java#L81)。

先读 [README.md](../../tests/conformance/README.md) 的 HAIP 与 non-HAIP 两行，对比客户端认证方式，再去读共享的签发端点。

## 实现边界与验证

这里记录 issuer 侧实现和测试组合，不宣称所有凭证格式、钱包或部署都已获得 HAIP 认证。

[HAIPIssuerConformanceTest.testIssuerHappyFlow()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/abca/HAIPIssuerConformanceTest.java#L116) 展示整条流程，[HAIPIssuerConformanceTest.testHolderOfKeyRequired()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/abca/HAIPIssuerConformanceTest.java#L431) 检查持有者约束。
