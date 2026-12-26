# 30｜登记安全密钥与 Passkey

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户在应用添加新设备，供以后免密码或二次验证使用**

- 入口：`kc_action=webauthn-register` 或 `webauthn-register-passwordless`。
- 前提：配置对应 WebAuthn 策略、RP ID、浏览器安全上下文和已启用的登记动作。
- 结果：写入新的公钥凭据关联。

## 背景介绍

安全密钥或通行密钥需要先与账号和站点建立关联，后续登录时服务器才知道应使用哪份公钥验证证明。
企业应当先确定凭据是用来补充密码，还是允许替代密码，再选择相应的登记动作和认证流程。

## 使用场景

- **为管理员配发硬件密钥**：管理员已能登录，在安全设置中登记公司配发的密钥，之后访问管理应用时可按照策略在密码后出示该密钥。
- **为移动端开通无密码登录**：用户在支持通行密钥的设备上完成登记，再通过[无密码登录](12-passkey-login.md)确认可用；仅登记成第二因素并不会自动切换整个登录流程。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 4 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1)；[KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) | 动作名由 Keycloak 定义，不是 W3C WebAuthn 的 HTTP 参数 |
| 7、12、14 | [KC · WebAuthn 流程](../../docs/guides/server-admin/partials/authentication/webauthn.adoc) | 获取登记页面、提交或取消操作是 Keycloak 的页面交互 |
| 8、9、13、14、15 | [W3C WebAuthn Level 2](../standards/webauthn-2.md) [§7.1](https://www.w3.org/TR/webauthn-2/#sctn-registering-a-new-credential) | 这里执行注册仪式，浏览器创建公钥凭据，服务端检查登记结果；已有凭据登录对应 §7.2 |
| 18 | [KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) | 浏览器带回动作状态，不把认证器的私钥交给应用 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    participant F as 认证器
    U->>B: 选择新增认证器
    B->>W: GET /settings/security-keys（应用示例）
    W-->>B: 按登记类型发起 OIDC 动作
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>kc_action=webauthn-register<br/>或 webauthn-register-passwordless<br/>〔OIDC Core · KC〕
    K->>S: 核对身份与登记策略
    K-->>B: 302 至登记动作
    B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>由当前 execution 选择登记类型<br/>〔KC〕
    K-->>B: 200 webauthn-register.ftl 和注册挑战<br/>〔WebAuthn〕
    B->>F: 调用浏览器凭据创建接口<br/>〔WebAuthn〕
    F-->>U: 请求用户在设备上确认
    alt 用户取消或设备不支持
        F-->>B: 返回错误或取消结果
        B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>选择取消时提交当前页面的取消动作<br/>〔KC〕
    else 成功创建
        F-->>B: 返回凭据标识、公钥相关数据及证明<br/>〔WebAuthn〕
        B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>提交浏览器登记结果<br/>〔KC · WebAuthn〕
        K->>K: WebAuthnRegister.processAction()<br/>检查挑战、来源、RP 与注册策略<br/>〔WebAuthn〕
        K->>S: 仅验证成功后保存凭据
        K-->>B: 继续回调或显示验证失败
    end
    B->>W: 收到回调时 GET /callback（应用示例）<br/>核对动作状态<br/>〔KC〕
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 4 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.performActionOnParameters()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L475) |
| 7 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [WebAuthnRegister.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/WebAuthnRegister.java#L146) |
| 12 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [LoginActionsService.isCancelAppInitiatedAction()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1311) |
| 14 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [WebAuthnRegister.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/WebAuthnRegister.java#L247) |

## 关键判断与应用处理

两种动作选用的凭据类型与后续认证流程不同，应按实际用途选择。
私钥由认证器或其凭据管理体系保管，不返回业务应用。
取消登记和密钥不符合策略不能视为已启用。

## 源码与验证

- [WebAuthnRegister.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/WebAuthnRegister.java#L146) → [WebAuthnRegister.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/WebAuthnRegister.java#L247)，另见 [WebAuthnPasswordlessRegister.getWebAuthnPolicy()](../../services/src/main/java/org/keycloak/authentication/requiredactions/WebAuthnPasswordlessRegister.java#L41)。
- 参考 [AppInitiatedActionWebAuthnTest.cancelSetupWebAuthn()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/webauthn/AppInitiatedActionWebAuthnTest.java#L160) 与 [WebAuthnRegisterAndLoginTest.registerUserSuccess()](../../tests/webauthn/src/test/java/org/keycloak/tests/webauthn/WebAuthnRegisterAndLoginTest.java#L83)。

验收：注册后从新浏览器事务按 [12 WebAuthn、Passkey 与无密码登录](12-passkey-login.md) 登录，分别验证第二因素和无密码分支，并核对取消不改变已有凭据。
