# 10｜凭据、注册与账号恢复

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/authentication.adoc)

**用户更换手机后，怎样恢复访问，又不让已丢失的设备继续充当认证因素？**

凭据是用于证明身份的材料，认证流程决定在哪一步要求它，恢复流程则决定旧认证器不可用时如何重新建立信任。
一个用户可以有多个不同类型的凭据，进入管理界面看到的凭据标签不等于凭据内容。

## 规划四个阶段

| 阶段 | 主要动作 | 要确认的限制 |
| --- | --- | --- |
| 首次登记 | 配置密码策略、OTP 策略或 WebAuthn RP 设置，安排相应 Required Action | 新用户是否能完成第一次登记，哪些客户端要求第二因素 |
| 登录验证 | 根据 Browser Flow 验证密码、OTP 或 WebAuthn 断言 | 是否已注册、是否允许替代路径、是否需要更高认证等级 |
| 遗失与恢复 | 依赖预先登记的替代因素、恢复码或经批准的人工验证 | 不能只凭一条未经核验的邮箱变更申请重置 MFA |
| 替换与撤销 | 验证新设备可用，再移除丢失设备的凭据，视风险另行注销旧会话 | 删除凭据与结束已登录会话是两项操作 |

## 一次换机如何落到源码

- `Users → Credentials` 和账户安全页面展示的是当前允许操作的凭据元数据，入口可从 [UserResource.credentials()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L978) 与 [AccountCredentialResource.credentialTypes()](../../services/src/main/java/org/keycloak/services/resources/account/AccountCredentialResource.java#L161) 对照。
- [UserCredentialManager.isValid()](../../model/storage/src/main/java/org/keycloak/credential/UserCredentialManager.java#L72) 按凭据能力分派；密码可能委托给联邦存储，本地实现参见 [PasswordCredentialProvider.isValid()](../../services/src/main/java/org/keycloak/credential/PasswordCredentialProvider.java#L218)。
- [OTPCredentialProvider.isValid()](../../services/src/main/java/org/keycloak/credential/OTPCredentialProvider.java#L87) 区分计数器与时间型口令，[WebAuthnRegister.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/WebAuthnRegister.java#L247) 接收公钥凭据注册结果，[WebAuthnCredentialProvider.isValid()](../../services/src/main/java/org/keycloak/credential/WebAuthnCredentialProvider.java#L205) 校验后续登录断言。
- `DELETE /admin/realms/{realm}/users/{user-id}/credentials/{credentialId}` 进入 [UserResource.removeCredential()](../../services/src/main/java/org/keycloak/services/resources/admin/UserResource.java#L1032)，请先确认凭据属于目标用户并且还有可用的重新登录方式。

## 验收与边界

用隔离测试账号确认注册、重新登录、使用替代因素、移除旧凭据和重新登录的完整路径，记录凭据类型与状态，不收集恢复码或密钥材料。
[UserCredentialTest.loginShouldFailAfterPasswordDeleted()](../../tests/base/src/test/java/org/keycloak/tests/admin/user/UserCredentialTest.java#L108) 验证删除后的密码路径，[WebAuthnRegisterAndLoginTest.registerUserSuccess()](../../tests/webauthn/src/test/java/org/keycloak/tests/webauthn/WebAuthnRegisterAndLoginTest.java#L83) 验证注册成功。
[HOTP](../standards/rfc-4226.md)、[TOTP](../standards/rfc-6238.md) 和 [WebAuthn](../standards/webauthn-2.md) 的凭据形态不同，不能按同一种密码字段迁移。

关联领域：[01 身份认证与单点登录](01-authentication.md) · [14 账户控制台与用户自助服务](14-account-console.md) · [17 安全防护与异常登录处置](17-security.md)。
