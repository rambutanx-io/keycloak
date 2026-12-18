# Attestation-Based Client Authentication

[规范索引](README.md) · [规范原文](https://www.ietf.org/archive/id/draft-ietf-oauth-attestation-based-client-auth-07.html) · 补充 · 实验性草案

通过客户端证明及持有证明认证钱包等客户端实例。

## 从功能到代码

1. 从 [AttestationBasedClientAuthenticator.authenticateClient()](../../services/src/main/java/org/keycloak/authentication/authenticators/client/AttestationBasedClientAuthenticator.java#L108) 追踪 `OAuth-Client-Attestation` 和 `OAuth-Client-Attestation-PoP`。
2. 在 [validateClientAttestationJwt()](../../services/src/main/java/org/keycloak/authentication/authenticators/client/AttestationBasedClientAuthenticator.java#L359) 与 [validateClientAttestationPoPJwt()](../../services/src/main/java/org/keycloak/authentication/authenticators/client/AttestationBasedClientAuthenticator.java#L439) 对照草案 §5.1、§5.2 的两份 JWT 检查。

前一份 JWT 由可信签发方说明客户端实例及其密钥，后一份说明本次请求方持有相应密钥。

## 实现边界与验证

`CLIENT_AUTH_ABCA` 是实验特性，源码注明对齐 draft-07 与 HAIP 的使用场景，和资源请求上的 DPoP 不是同一种证明。

读 [OIDCAttestationBasedClientAuthenticationTest.testClientAttestationHappyFlow()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/abca/OIDCAttestationBasedClientAuthenticationTest.java#L155)，再分开看 [OIDCAttestationBasedClientAuthenticationTest.testClientAttestationPoPJWT()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/abca/OIDCAttestationBasedClientAuthenticationTest.java#L135)。
