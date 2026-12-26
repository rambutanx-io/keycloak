# 33｜绑定与解除第三方账号

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**已登录用户主动关联一个新的企业或社交账号**

- 入口：`kc_action=idp_link:{alias}`，解除走账户接口。
- 前提：上游 IdP 可用，用户和客户端范围满足账号关联权限，解除前保留可用登录方式。
- 结果：新增或移除一条身份关联。

## 背景介绍

用户已经拥有本地账号，希望以后也能用企业或社交账号进入同一份个人空间，保留原有订单与历史记录。
建立关联时要核对本地账号的管理资格和对上游身份的控制权，解除关联时则要考虑以后还能怎样登录。

## 使用场景

- **增加登录方式**：用户先通过原账号登录商城，再从安全设置连接社交账号，授权成功后下次选择该提供方应回到原档案，而不是创建第二个账号。
- **离开合作企业**：顾问不再使用原公司的登录入口，先确认其他方式可用，再解除本地关联；如果目标是停止第三方应用访问本域数据，则看[撤回应用同意](42-revoke-consent.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1)；[KC · AIA 扩展](../../docs/guides/server-admin/partials/managing-users/con-aia.adoc#L14) | 应用向本域授权端点提交 `kc_action=idp_link:{alias}`，这是 Keycloak 主动关联扩展 |
| 6、8、10、18、20 | [KC · 账号关联](../../docs/guides/securing-apps/identity-brokering.adoc#L147) | 关联确认、取消和动作收尾由本域实现，不是上游标准登录的必需步骤 |
| 12、14、15、16 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2)、[§3.1.3](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.3) | 上游为 OIDC 时，本域作为客户端接收授权响应并兑换上游授权码 |
| 21 | [KC · 账户 API](../../docs/guides/server-admin/account-console.adoc) | 解除本地身份链接走账户 API，不是对上游令牌调用 RFC 7009 撤销端点 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant AP as 应用
    participant K as Keycloak
    participant I as 上游 IdP
    participant S as 会话与用户存储
    U->>AP: 在安全设置选择关联提供商
    AP->>B: 导航到授权端点，选择要关联的提供商
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>kc_action=idp_link:{alias}<br/>〔OIDC Core · KC〕
    K->>S: 核对当前账号和客户端作用域
    K-->>B: 302 进入关联动作
    B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=idp_link<br/>〔KC〕
    K-->>B: 200 link-idp-action.ftl
    alt 用户取消
        B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>取消关联<br/>〔KC〕
        K-->>B: 返回取消结果
    else 确认关联
        B->>K: POST /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionPOST()<br/>用户同意继续<br/>〔KC〕
        K-->>B: 跳到选定的上游 IdP
        B->>I: GET {上游 authorization_endpoint}（配置地址）<br/>在上游完成登录和授权<br/>〔OIDC Core〕
        I-->>B: 重定向到 Keycloak Broker 回调
        B->>K: GET /realms/{realm}/broker/{provider_alias}/endpoint<br/>AbstractOAuth2IdentityProvider.Endpoint.authResponse()<br/>以 OIDC 上游回调为例<br/>〔OIDC Core〕
        K->>I: POST {上游 token_endpoint}（配置地址）<br/>用上游授权码换取身份结果<br/>〔OIDC Core〕
        I-->>K: 返回上游令牌和身份数据<br/>〔OIDC Core〕
        K->>S: IdentityBrokerService.performAccountLinking()<br/>核对账号归属与冲突，更新本地链接
        K->>K: IdentityBrokerService.redirectAfterIDPLinking()<br/>内部调用 LoginActionsService.requiredActionPOST()<br/>此处不是浏览器再发一个 POST<br/>〔KC〕
        K-->>B: 回到本域动作，再返回原应用
        B->>AP: GET /callback（应用示例），核对动作状态<br/>〔KC〕
    end
    opt 日后经账户控制台解除关联
        B->>K: DELETE /realms/{realm}/account/linked-accounts/{providerAlias}<br/>LinkedAccountsResource.removeLinkedAccount()<br/>移除指定关联<br/>〔KC〕
        K->>S: 通过资格检查后移除本地链接
        K-->>B: 返回结果并重新读取列表
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.performActionOnParameters()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L475) |
| 6 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [IdpLinkAction.requiredActionChallenge()](../../services/src/main/java/org/keycloak/broker/provider/IdpLinkAction.java#L105) |
| 8 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [LoginActionsService.isCancelAppInitiatedAction()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1311) |
| 10 | `POST /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [IdpLinkAction.processAction()](../../services/src/main/java/org/keycloak/broker/provider/IdpLinkAction.java#L148) → [IdentityBrokerService.performClientInitiatedAccountLogin()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L373) |
| 14 | `GET /realms/{realm}/broker/{provider_alias}/endpoint` | [AbstractOAuth2IdentityProvider.Endpoint.authResponse()](../../services/src/main/java/org/keycloak/broker/oidc/AbstractOAuth2IdentityProvider.java#L1010) → [IdentityBrokerService.authenticated()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L722) → [IdentityBrokerService.performAccountLinking()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L1196) |
| 21 | `DELETE /realms/{realm}/account/linked-accounts/{providerAlias}` | [LinkedAccountsResource.removeLinkedAccount()](../../services/src/main/java/org/keycloak/services/resources/account/LinkedAccountsResource.java#L317) |

图中其他断点：

- 第 18 步：[IdentityBrokerService.redirectAfterIDPLinking()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L1289)。

## 关键判断与应用处理

不应把首次上游登录的同名冲突自动合并当成主动绑定。
旧 `/broker/{alias}/link` 协议有独立启用条件，优先采用 [当前 AIA 接口](../../docs/guides/securing-apps/identity-brokering.adoc#L147)。
解绑本域关联不保证关闭上游账号或撤销上游已发行凭据。

## 源码与验证

- [IdpLinkAction.processAction()](../../services/src/main/java/org/keycloak/broker/provider/IdpLinkAction.java#L148) → [IdentityBrokerService.performAccountLinking()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L1196)，解绑看 [LinkedAccountsResource.removeLinkedAccount()](../../services/src/main/java/org/keycloak/services/resources/account/LinkedAccountsResource.java#L317)。
- 对照 [KcOidcBrokerIdpLinkActionTest.testAccountLinkingSuccess()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/broker/KcOidcBrokerIdpLinkActionTest.java#L144) 和 [LinkedAccountsRestServiceTest.testRemoveLinkedAccount()](../../tests/base/src/test/java/org/keycloak/tests/account/LinkedAccountsRestServiceTest.java#L301)。

验收：比较正常完成、取消、外部身份已关联其他账号和解除后的再次登录，账户本人身份不能被上游返回的展示名替换。
