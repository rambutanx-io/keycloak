# 76｜应用跳转账户中心与自助修改

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**业务系统不自建个人中心，让用户到 Keycloak 查看和维护资料**

- 入口：浏览器打开 `/realms/{realm}/account/`，账户应用读取 Account API。
- 前提：账户控制台、Account API 与目标功能启用，用户拥有相应账户权限。
- 结果：在当前用户的权限范围内查看或修改资料。

## 背景介绍

多个业务应用共用一个身份账号时，分别开发资料、凭据和设备管理页面会让用户面对多套不一致的入口。
应用可以把用户引导至由 Keycloak 提供的账户中心，让用户在自己的权限范围内完成多项管理操作。

## 使用场景

- **统一个人中心**：员工从门户头像菜单进入账户中心，检查个人资料、登录设备和已授权应用，返回门户后由门户按需重新读取相关信息。
- **精简业务系统设置页**：报销系统不维护独立的安全设置页面，只提供通往账户中心的链接；若用户只想修改密码并返回原页面，[定向改密](27-change-password.md)更直接。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3、7、10、14、17 | [KC · 账户 API](../../docs/guides/server-admin/account-console.adoc) | 控制台 HTML、登录动作和个人资料 JSON 接口由本域提供；账户 API 不是 OIDC UserInfo 写接口 |
| 5、8、9 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1)；[RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1) | 账户应用作为独立客户端使用自己的重定向地址和授权码，不复用调用方的管理凭据 |
| 9 | [RFC 7636 · PKCE](../standards/rfc-7636.md) [§4.5](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.5) | 账户客户端使用本次 PKCE 事务的 verifier，不是业务应用的 verifier |
| 10 | 对照：[OIDC Core 1.0](../standards/oidc-core.md) [§5.3](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.5.3) | 只需读取获准的登录声明时可改用 UserInfo；本图的资料维护并没有调用它 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant AP as 应用
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>AP: 点击个人中心
    AP->>B: 导航到受信的账户控制台地址
    B->>K: GET /realms/{realm}/account/<br/>AccountConsole.getMainPage()<br/>Accept: text/html，请求控制台页面<br/>〔KC〕
    K-->>B: AccountConsole.getMainPage()<br/>200 HTML 应用外壳与环境配置
    opt 账户应用没有有效登录
        B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>由账户客户端发起新的授权请求<br/>〔OIDC Core · RFC 6749〕
        K-->>B: 按当前 SSO 状态要求交互或直接回调
        opt 需要交互
            B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交登录表单<br/>〔KC〕
            K-->>B: 302 回到登记的控制台地址<br/>〔OIDC Core · RFC 6749〕
        end
        B->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>账户客户端使用自己的 code 和 verifier<br/>〔OIDC Core · RFC 6749 · RFC 7636〕
    end
    B->>K: GET /realms/{realm}/account<br/>AccountRestService.account()<br/>Accept: application/json，带账户访问令牌<br/>〔KC〕
    K->>S: AccountRestService.account()<br/>读取用户及可见资料元数据
    K-->>B: 返回允许的字段及限制
    U->>B: 修改允许更新的资料
    B->>K: POST /realms/{realm}/account<br/>AccountRestService.updateAccount()<br/>Content-Type: application/json<br/>〔KC〕
    K->>S: AccountRestService.updateAccount()<br/>校验 User Profile 字段权限与写入条件
    K-->>B: 返回 204 或字段校验错误
    B->>K: GET /realms/{realm}/account<br/>AccountRestService.account()<br/>保存后重新读取资料<br/>〔KC〕
    K-->>B: 200 返回当前用户允许查看的数据
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `GET /realms/{realm}/account/` | [AccountLoader.getAccountService()](../../services/src/main/java/org/keycloak/services/resources/account/AccountLoader.java#L75) → [AccountConsole.getMainPage()](../../services/src/main/java/org/keycloak/services/resources/account/AccountConsole.java#L109) |
| 5 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) |
| 7 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |
| 9 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |
| 10、17 | `GET /realms/{realm}/account` | [AccountLoader.getAccountService()](../../services/src/main/java/org/keycloak/services/resources/account/AccountLoader.java#L75) → [AccountRestService.account()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L138) |
| 14 | `POST /realms/{realm}/account` | [AccountLoader.getAccountService()](../../services/src/main/java/org/keycloak/services/resources/account/AccountLoader.java#L75) → [AccountRestService.updateAccount()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L158) |

## 关键判断与应用处理

页面地址与 JSON 请求可共享路径，媒体类型、账户客户端与用户身份决定分派。
进入账户中心不是向业务应用回调，原应用需按策略重新读取已更新数据。
只要修改单一字段也可考虑 [28 修改个人资料与更换邮箱](28-profile-email.md)。

## 源码与验证

- [AccountLoader.getAccountService()](../../services/src/main/java/org/keycloak/services/resources/account/AccountLoader.java#L75) → [AccountConsole.getMainPage()](../../services/src/main/java/org/keycloak/services/resources/account/AccountConsole.java#L109) → [AccountRestService.account()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L138) 和 [AccountRestService.updateAccount()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L158)。
- 参考 [AccountRestServiceTest.testUpdateSingleField()](../../tests/base/src/test/java/org/keycloak/tests/account/AccountRestServiceTest.java#L237) 与 [页面清单](../13-default-pages.md#account)。

验收：验证不同用户可见字段、只读映射属性和回到应用后的新声明，确认账户应用没有使用业务应用的管理凭据。
