# 14｜LDAP 或 AD 员工登录

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**业务应用使用 Keycloak 登录页，但员工密码仍由企业目录验证**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` → Keycloak 用户名密码表单。
- 前提：已配置 LDAP 提供商、可信连接、查询范围以及组或角色 Mapper，本例没有本地密码覆盖。
- 结果：外部账号映射为本域用户并参与授权。

## 背景介绍

公司已经在 LDAP 或 Active Directory 中管理员工账号、密码和部门关系，不希望每接入一个应用就再维护一份密码。
Keycloak 可以向企业目录核验员工身份，并把目录属性和成员关系映射为本域应用能理解的用户信息与权限。

## 使用场景

- **内部系统统一登录**：员工首次进入订单系统时沿用公司目录密码，应用只对接 Keycloak，不需要知道目录服务器地址和查询账号。
- **按岗位开放数据**：Alice 与 Bob 都能通过目录认证，但只有订单查询组里的 Alice 应获得读权限；从目录组到最终 API 决策的完整示例见[用户联邦](../15-user-federation.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、15、16、17 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1)；[RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1) | 订单应用只同 Keycloak 交互；回调与换码不交给 LDAP |
| 5、9 | [KC · 目录映射](../15-user-federation.md) | 本地用户查找、导入和映射是 User Storage 实现，表单本身不是 LDAP 请求 |
| 7、10 | [RFC 4511 · LDAPv3](../standards/rfc-4511.md) [§4.5](https://www.rfc-editor.org/rfc/rfc4511.html#section-4.5)、[§4.2](https://www.rfc-editor.org/rfc/rfc4511.html#section-4.2) | 目录 Search 查找条目，Bind 验证目录身份，二者不使用 OIDC HTTP 端点 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    participant D as 企业目录
    W-->>B: 302 到 Keycloak 授权端点
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>开始认证<br/>〔OIDC Core · RFC 6749〕
    K-->>B: UsernamePasswordForm.authenticate()<br/>200 返回 Keycloak 登录页
    U->>B: 在该页输入员工凭据
    B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交员工凭据<br/>〔KC〕
    K->>S: UserStorageManager.getUserByAttribute()<br/>查本地用户与联邦关联
    opt 首次查询或需要刷新目录数据
        K->>D: 用查询账号查找目录条目与稳定标识<br/>〔RFC 4511〕
        D-->>K: 返回属性、用户 DN 与映射信息
        K->>S: LDAPStorageProvider.importUserFromLDAP()<br/>按配置建立本地用户表示<br/>〔KC〕
    end
    K->>D: LDAPOperationManager.authenticate()<br/>LDAP Bind：通过受保护连接验证员工密码<br/>〔RFC 4511〕
    alt 目录验证不通过
        D-->>K: 返回目录拒绝或验证错误
        K-->>B: 停止或引导适用的后续动作
    else 通过
        D-->>K: 确认身份
        K->>S: 汇总映射、认证要求和会话
        K-->>B: OIDCLoginProtocol.authenticated()<br/>完成流程后 302 返回授权码<br/>〔OIDC Core · RFC 6749〕
        B->>W: GET /callback（应用示例），核对事务<br/>〔OIDC Core · RFC 6749〕
        W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>由业务后端独立换码<br/>〔OIDC Core · RFC 6749〕
        K-->>W: 返回本域令牌，不返回 LDAP 密码
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) |
| 5 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [UsernamePasswordForm.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L56) → [UserCredentialManager.isValid()](../../model/storage/src/main/java/org/keycloak/credential/UserCredentialManager.java#L72) |
| 17 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |

图中其他断点：

- 第 3 步：[UsernamePasswordForm.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L88)。
- 第 9 步：[LDAPStorageProvider.importUserFromLDAP()](../../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java#L684)。
- 第 15 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。

## 关键判断与应用处理

查询用的服务账号与员工绑定是不同身份，应用不接收二者密码。
首查可能创建本地用户副本，不会复制目录密码。
目录组进入令牌还要经过客户端作用域与 Mapper，详见 [用户联邦](../15-user-federation.md)。

## 源码与验证

- [UserStorageManager.getUserByAttribute()](../../model/storage-private/src/main/java/org/keycloak/storage/UserStorageManager.java#L1313) → [LDAPStorageProvider.getUserByUsername()](../../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java#L675) → [LDAPStorageProvider.validPassword()](../../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java#L824) → [LDAPOperationManager.authenticate()](../../federation/ldap/src/main/java/org/keycloak/storage/ldap/idm/store/ldap/LDAPOperationManager.java#L539)。
- [LDAPGroupMapperFgapTest.assertLoginAndTokens()](../../tests/base/src/test/java/org/keycloak/tests/federation/ldap/LDAPGroupMapperFgapTest.java#L256) 覆盖组与令牌，[LDAPUserLoginTest.loginLDAPUserAuthenticationSimpleEncryptionSSL()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/federation/ldap/LDAPUserLoginTest.java#L224) 覆盖目录认证。

验收：比较目录成员和非成员的登录结果及新令牌，确认二人可以登录但不一定具备同一 API 的角色。
