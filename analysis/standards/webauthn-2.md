# W3C Web Authentication Level 2

[规范索引](README.md) · [规范原文](https://www.w3.org/TR/webauthn-2/) · [支持](../../docs/guides/securing-apps/specifications.adoc#L125)

使用公钥凭据做第二因素或无密码登录。

## 从功能到代码

1. 注册从 [WebAuthnRegister.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/WebAuthnRegister.java#L146) 发起，[WebAuthnRegister.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/WebAuthnRegister.java#L247) 处理注册结果。
2. 登录由 [WebAuthnAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/WebAuthnAuthenticator.java#L94) 生成挑战，[WebAuthnAuthenticator.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/WebAuthnAuthenticator.java#L162) 处理客户端返回的断言。
3. 在 [WebAuthnCredentialProvider.isValid()](../../services/src/main/java/org/keycloak/credential/WebAuthnCredentialProvider.java#L205) 跟到凭据验证，无密码流程另看 [WebAuthnPasswordlessAuthenticator](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/WebAuthnPasswordlessAuthenticator.java)。

对照 §7.1 与 §7.2，注册保存凭据标识及公钥，认证时验证本次挑战对应的签名结果。

## 实现边界与验证

Keycloak 扮演依赖方 RP，不是硬件认证器，`WEB_AUTHN` 和 `PASSKEYS` 的默认启用也不会代替 Realm 的流程配置。

从 [WebAuthnRegisterAndLoginTest.registerUserSuccess()](../../tests/webauthn/src/test/java/org/keycloak/tests/webauthn/WebAuthnRegisterAndLoginTest.java#L83) 看注册，再看 [WebAuthnRegisterAndLoginTest.webAuthnTwoFactorAndWebAuthnPasswordlessTogether()](../../tests/webauthn/src/test/java/org/keycloak/tests/webauthn/WebAuthnRegisterAndLoginTest.java#L423) 的两套配置。
