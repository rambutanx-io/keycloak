# 18｜首次外部登录、建号与同名账号确认

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**第一次使用外部身份登录，如何决定新建还是关联既有用户？**

- 入口：[17 企业 IdP 或社交账号登录](17-identity-broker.md) 的 `First Broker Login` 分支。
- 前提：上游结果已经验证，但尚未找到该提供商下的本地身份链接。
- 结果：创建或验证一条外部身份关联。

## 背景介绍

身份提供方已经证明外部账号属于当前访问者，但本域还不知道应该把它接到哪份用户档案上。
这个决定会影响用户能否取回历史订单、组织关系和已有权限，因此第一次关联要比再次使用已有链接多做判断。

## 使用场景

- **全新合作方首次访问**：外部员工第一次进入平台，若本域允许自动建号且没有冲突，先补齐必填资料并建立关联，之后再用同一外部账号即可识别原用户。
- **旧账号改用企业登录**：采购员早先用邮箱注册过，后来企业接入统一登录，系统发现候选档案后要求证明原账号归属；已能登录原账号的用户也可以[主动绑定](33-link-identity.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1、2 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.5](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.5)、[§5.7](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.5.7) | 上游授权响应和经过验证的主体标识是输入，同名或同邮箱不能证明账号相同 |
| 5、8、12、15、16、19 | [KC · 首次代理登录](../../docs/guides/server-admin/partials/identity-brokering/first-login-flow.adoc) | 审阅资料、建号、已有账号重新验证和写入身份链接都是首次代理登录策略 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant M as 邮箱
    B->>K: GET /realms/{realm}/broker/{provider_alias}/endpoint<br/>AbstractOAuth2IdentityProvider.Endpoint.authResponse()<br/>以上游 OIDC code 回调为例<br/>〔OIDC Core〕
    K->>S: IdentityBrokerService.authenticated()<br/>按提供商别名和外部主体查询关联<br/>〔OIDC Core〕
    S-->>K: 未找到已绑定用户
    K-->>B: 302 转入 First Broker Login
    B->>K: GET /realms/{realm}/login-actions/first-broker-login<br/>LoginActionsService.firstBrokerLoginGet()<br/>进入首次登录流程<br/>〔KC〕
    opt 配置要求审阅资料
        K-->>B: 展示资料审阅页面
        U->>B: 补齐必填字段
        B->>K: POST /realms/{realm}/login-actions/first-broker-login<br/>LoginActionsService.firstBrokerLoginPost()<br/>提交审阅后的资料<br/>〔KC〕
    end
    K->>S: IdpCreateUserIfUniqueAuthenticator.checkExistingUser()<br/>查本域用户名或邮箱冲突
    alt 无冲突且允许创建
        K->>S: IdpCreateUserIfUniqueAuthenticator.authenticateImpl()<br/>创建本地用户，稍后由代理收尾写入链接
    else 已有候选账号
        K-->>B: 要求确认关联并证明已有账号身份
        B->>K: POST /realms/{realm}/login-actions/first-broker-login<br/>LoginActionsService.firstBrokerLoginPost()<br/>先确认关联意图<br/>〔KC〕
        opt 流程使用邮件确认
            K->>M: IdpEmailVerificationAuthenticator.authenticateImpl()<br/>发送验证链接
            M-->>U: 用户收到邮件
        end
        alt 使用邮件证明
            B->>K: GET /realms/{realm}/login-actions/action-token<br/>LoginActionsService.executeActionToken()<br/>使用邮件中的 key<br/>〔KC〕
        else 使用当前首登表单再次认证
            B->>K: POST /realms/{realm}/login-actions/first-broker-login<br/>LoginActionsService.firstBrokerLoginPost()<br/>提交当前验证步骤<br/>〔KC〕
        end
        K->>S: 核实既有身份，失败则终止
    end
    opt 首次登录步骤验证通过
        K-->>B: 302 回到代理服务
        B->>K: GET /realms/{realm}/broker/after-first-broker-login<br/>IdentityBrokerService.afterFirstBrokerLogin()<br/>完成本地身份关联，判断是否需要后置验证<br/>〔KC〕
        K-->>B: 继续原应用的认证事务
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1 | `GET /realms/{realm}/broker/{provider_alias}/endpoint` | [AbstractOAuth2IdentityProvider.Endpoint.authResponse()](../../services/src/main/java/org/keycloak/broker/oidc/AbstractOAuth2IdentityProvider.java#L1010) → [IdentityBrokerService.authenticated()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L722) |
| 5 | `GET /realms/{realm}/login-actions/first-broker-login` | [LoginActionsService.firstBrokerLoginGet()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L855) |
| 8 | `POST /realms/{realm}/login-actions/first-broker-login` | [LoginActionsService.firstBrokerLoginPost()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L866) → [IdpReviewProfileAuthenticator.actionImpl()](../../services/src/main/java/org/keycloak/authentication/authenticators/broker/IdpReviewProfileAuthenticator.java#L114) |
| 12 | `POST /realms/{realm}/login-actions/first-broker-login` | [LoginActionsService.firstBrokerLoginPost()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L866) → [IdpConfirmLinkAuthenticator.actionImpl()](../../services/src/main/java/org/keycloak/authentication/authenticators/broker/IdpConfirmLinkAuthenticator.java#L73) |
| 15 | `GET /realms/{realm}/login-actions/action-token` | [LoginActionsService.executeActionToken()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L549) → [IdpVerifyAccountLinkActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/idpverifyemail/IdpVerifyAccountLinkActionTokenHandler.java#L96) |
| 16 | `POST /realms/{realm}/login-actions/first-broker-login` | [LoginActionsService.firstBrokerLoginPost()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L866) |
| 19 | `GET /realms/{realm}/broker/after-first-broker-login` | [IdentityBrokerService.afterFirstBrokerLogin()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L886) → [IdentityBrokerService.finishOrRedirectToPostBrokerLogin()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L1012) |

图中其他断点：

- 第 10 步：[IdpCreateUserIfUniqueAuthenticator.authenticateImpl()](../../services/src/main/java/org/keycloak/authentication/authenticators/broker/IdpCreateUserIfUniqueAuthenticator.java#L67)。
- 第 13 步：[IdpEmailVerificationAuthenticator.authenticateImpl()](../../services/src/main/java/org/keycloak/authentication/authenticators/broker/IdpEmailVerificationAuthenticator.java#L76)。

## 关键判断与应用处理

同邮箱不能自动证明控制同一账号。
是否展示资料、需要何种确认由 First Login Flow 定义。
主动为已登录用户新增关联看 [33 绑定与解除第三方账号](33-link-identity.md)。

## 源码与验证

- [IdpCreateUserIfUniqueAuthenticator.checkExistingUser()](../../services/src/main/java/org/keycloak/authentication/authenticators/broker/IdpCreateUserIfUniqueAuthenticator.java#L187)、[IdpConfirmLinkAuthenticator.actionImpl()](../../services/src/main/java/org/keycloak/authentication/authenticators/broker/IdpConfirmLinkAuthenticator.java#L73) 与 [IdentityBrokerService.afterFirstBrokerLogin()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L886)。
- 参考 [KcOidcFirstBrokerLoginTest.testLinkAccountByReauthenticationWithDifferentBroker()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/broker/KcOidcFirstBrokerLoginTest.java#L181)。

验收：分别测试全新身份、已有同邮箱账号、已关联身份三类用户，核对再次登录没有重复创建用户。
