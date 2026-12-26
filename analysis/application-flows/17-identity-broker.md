# 17｜企业 IdP 或社交账号登录

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户从订单应用选企业身份提供商，谁接收上游回调？**

- 入口：`/realms/{realm}/protocol/openid-connect/auth`，可带 `kc_idp_hint`。
- 前提：已配置上游提供商别名和独立的 Broker 回调，图中用上游 OIDC 为例。
- 结果：上游身份被转换成本域的授权结果。

## 背景介绍

采购平台同时服务自有员工和多家供应商，各家公司已经有独立的登录系统，平台不希望接管所有人的密码。
Keycloak 在上游充当登录客户端，在下游充当发行者，让采购应用只处理本域签发的登录结果。

## 使用场景

- **供应商使用企业账号**：供应商从专属入口进入采购平台，浏览器转到其公司身份提供方，成功后先回到 Keycloak，再回到采购应用。
- **消费者使用社交账号**：用户选择社交平台登录，若该外部身份从未在本域出现，Keycloak 还需走[首次代理登录](18-first-broker-login.md)，不能在上游刚返回时就展示本地订单。

<a id="specs"></a>

## 标准与规范对照

| 图号.步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1.2、1.29、1.30、1.31 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1)；[RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1) | 下游应用是 RP，Keycloak 是 OP；应用只兑换本域授权码 |
| 1.2、1.5 | [KC · 身份代理](../../docs/guides/server-admin/identity-brokering.adoc) | `kc_idp_hint` 和选择上游的路由是 Keycloak 扩展，不是 OIDC Core 参数 |
| 1.18、1.20、1.22、2.3、2.5、2.7 | [KC · 首次代理登录](../../docs/guides/server-admin/partials/identity-brokering/first-login-flow.adoc) | 首次登录后的建号、资料审阅与身份关联由本域编排 |
| 1.7、1.12、1.14、1.15 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2)、[§3.1.3](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.3) | 上游 OIDC 交互中 Keycloak 反过来是 RP，接收上游响应并向上游令牌端点换码 |
| 1.24、1.26、1.28、2.11、2.13、2.15 | [KC · 代理登录后流程](../../docs/guides/server-admin/partials/identity-brokering/post-login-flow.adoc) | 上游身份验证成功后，本域仍可要求用户完成后置认证 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant I as 上游 IdP
    participant S as 会话与用户存储
    W-->>B: 302 到本域授权端点
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>以 kc_idp_hint 选择上游为例<br/>〔OIDC Core · RFC 6749 · KC〕
    K->>S: AuthorizationEndpointBase.createAuthenticationSession()<br/>保存客户端与本次认证进度
    K-->>B: 303 指向该提供商的代理登录地址
    B->>K: GET /realms/{realm}/broker/{provider_alias}/login<br/>IdentityBrokerService.performLogin()<br/>原客户端、tab_id 与登录上下文<br/>〔KC〕
    K-->>B: 303 到上游 authorization_endpoint（OIDC 示例）
    B->>I: GET {上游 authorization_endpoint}（配置地址）<br/>〔OIDC Core〕
    I-->>B: 展示企业认证或已登录确认页
    U->>B: 完成上游要求的认证
    B->>I: POST {上游表单 action}（上游决定）
    I-->>B: 重定向到 Keycloak Broker 回调
    B->>K: GET /realms/{realm}/broker/{provider_alias}/endpoint<br/>AbstractOAuth2IdentityProvider.Endpoint.authResponse()<br/>上游 code 与独立的 state<br/>〔OIDC Core〕
    alt 上游拒绝或结果无效
        K-->>B: 显示错误或向安全回调返回失败
    else 上游返回有效授权码
        K->>I: POST {上游 token_endpoint}（配置地址）<br/>使用 Keycloak 在上游的客户端身份<br/>〔OIDC Core〕
        I-->>K: 返回上游身份令牌和获准的数据<br/>〔OIDC Core〕
        K->>S: IdentityBrokerService.authenticated()<br/>校验结果并查找本地账号关联
        opt 首次使用此身份
            K-->>B: 302 转入首次代理登录
            B->>K: GET /realms/{realm}/login-actions/first-broker-login<br/>LoginActionsService.firstBrokerLoginGet()<br/>获取首登页面或继续自动步骤<br/>〔KC〕
            K-->>B: 如需交互，返回资料确认表单
            B->>K: POST /realms/{realm}/login-actions/first-broker-login<br/>LoginActionsService.firstBrokerLoginPost()<br/>有表单时提交必要资料<br/>〔KC〕
            K-->>B: 成功后 302 至首登收尾地址
            B->>K: GET /realms/{realm}/broker/after-first-broker-login<br/>IdentityBrokerService.afterFirstBrokerLogin()<br/>恢复代理身份和本域用户<br/>〔KC〕
        end
        opt 配置了代理登录后流程
            K-->>B: 302 进入已绑定的 Post Login Flow
            B->>K: GET /realms/{realm}/login-actions/post-broker-login<br/>LoginActionsService.postBrokerLoginGet()<br/>获取后置验证页<br/>〔KC〕
            K-->>B: 本域追加验证，例如 OTP
            B->>K: POST /realms/{realm}/login-actions/post-broker-login<br/>LoginActionsService.postBrokerLoginPost()<br/>完成后置验证<br/>〔KC〕
            K-->>B: 302 到代理收尾入口
            B->>K: GET /realms/{realm}/broker/after-post-broker-login<br/>IdentityBrokerService.afterPostBrokerLoginFlow()<br/>核对完成状态<br/>〔KC〕
        end
        K-->>B: OIDCLoginProtocol.authenticated()<br/>302 返回应用回调和本域 code<br/>〔OIDC Core · RFC 6749〕
        B->>W: GET /callback（应用示例）<br/>〔OIDC Core · RFC 6749〕
        W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>使用本域 code 换码<br/>〔OIDC Core · RFC 6749〕
        K-->>W: 本域令牌，发行者为 Keycloak
    end
```

## 变体：首次代理登录与每次代理登录后的额外验证

假设供应商使用企业 IdP 登录，但订单系统仍要求在本域完成额外的 OTP 验证。
在该 IdP 配置的 Post Login Flow 中绑定相应流程，不要仅修改 First Login Flow，否则已关联的老用户可能根本不进入首次登录分支。

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant I as IdentityBrokerService
    participant L as LoginActionsService
    participant S as 认证会话
    I->>S: IdentityBrokerService.authenticated()<br/>按外部身份解析已关联的本域用户
    opt 尚未建立关联
        I-->>B: 302 转入首次登录流程
        B->>L: GET /realms/{realm}/login-actions/first-broker-login<br/>LoginActionsService.firstBrokerLoginGet()<br/>进入首次代理登录<br/>〔KC〕
        L-->>B: 如需用户交互，返回首登表单
        B->>L: POST /realms/{realm}/login-actions/first-broker-login<br/>LoginActionsService.firstBrokerLoginPost()<br/>提交建号或关联信息<br/>〔KC〕
        L-->>B: 302 至首登完成入口
        B->>I: GET /realms/{realm}/broker/after-first-broker-login<br/>IdentityBrokerService.afterFirstBrokerLogin()<br/>恢复当前代理事务<br/>〔KC〕
    end
    I->>I: IdentityBrokerService.finishOrRedirectToPostBrokerLogin()<br/>读取 Post Login Flow 绑定
    alt 已配置且本次需要验证
        I->>S: 保存代理上下文和是否首次登录的标志
        I-->>B: 302 到后置认证步骤
        B->>L: GET /realms/{realm}/login-actions/post-broker-login<br/>LoginActionsService.postBrokerLoginGet()<br/>进入后置认证<br/>〔KC〕
        L-->>B: 展示 OTP 表单（示例）
        B->>L: POST /realms/{realm}/login-actions/post-broker-login<br/>LoginActionsService.postBrokerLoginPost()<br/>提交追加验证<br/>〔KC〕
        L-->>B: 302 引导返回代理完成入口
        B->>I: GET /realms/{realm}/broker/after-post-broker-login<br/>IdentityBrokerService.afterPostBrokerLoginFlow()<br/>校验当前事务<br/>〔KC〕
        I->>S: 验证成功标志，恢复并清理临时上下文
    else 未配置后置流程
        I->>I: IdentityBrokerService.afterPostBrokerLoginFlowSuccess()<br/>继续本域认证收尾
    end
    I-->>B: 仅全部满足后才继续原应用授权
```

内部判断见 [finishOrRedirectToPostBrokerLogin()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L1012) 与 [afterPostBrokerLoginFlow()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L1043)。
对照 [已有用户在后置流程达到所需认证等级](../../tests/base/src/test/java/org/keycloak/tests/broker/oidc/KcOidcBrokerEssentialAcrTest.java#L75) 与 [静默请求遇到 OTP 需交互](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/broker/KcOidcBrokerPromptNoneRedirectTest.java#L212)。

## HTTP 请求与源码断点

| 图号.步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1.2 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [IdentityProviderAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/IdentityProviderAuthenticator.java#L51) |
| 1.5 | `GET /realms/{realm}/broker/{provider_alias}/login` | [IdentityBrokerService.performLogin()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L409) → [AbstractOAuth2IdentityProvider.performLogin()](../../services/src/main/java/org/keycloak/broker/oidc/AbstractOAuth2IdentityProvider.java#L210) |
| 1.12 | `GET /realms/{realm}/broker/{provider_alias}/endpoint` | [AbstractOAuth2IdentityProvider.Endpoint.authResponse()](../../services/src/main/java/org/keycloak/broker/oidc/AbstractOAuth2IdentityProvider.java#L1010) → [IdentityBrokerService.authenticated()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L722) |
| 1.18、2.3 | `GET /realms/{realm}/login-actions/first-broker-login` | [LoginActionsService.firstBrokerLoginGet()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L855) |
| 1.20 | `POST /realms/{realm}/login-actions/first-broker-login` | [LoginActionsService.firstBrokerLoginPost()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L866) → [IdpReviewProfileAuthenticator.actionImpl()](../../services/src/main/java/org/keycloak/authentication/authenticators/broker/IdpReviewProfileAuthenticator.java#L114) |
| 1.22、2.7 | `GET /realms/{realm}/broker/after-first-broker-login` | [IdentityBrokerService.afterFirstBrokerLogin()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L886) |
| 1.24、2.11 | `GET /realms/{realm}/login-actions/post-broker-login` | [LoginActionsService.postBrokerLoginGet()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L877) |
| 1.26、2.13 | `POST /realms/{realm}/login-actions/post-broker-login` | [LoginActionsService.postBrokerLoginPost()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L888) → [OTPFormAuthenticator.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/OTPFormAuthenticator.java#L58) |
| 1.28 | `GET /realms/{realm}/broker/after-post-broker-login` | [IdentityBrokerService.afterPostBrokerLoginFlow()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L1043) |
| 1.31 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |
| 2.5 | `POST /realms/{realm}/login-actions/first-broker-login` | [LoginActionsService.firstBrokerLoginPost()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L866) |
| 2.15 | `GET /realms/{realm}/broker/after-post-broker-login` | [IdentityBrokerService.afterPostBrokerLoginFlow()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L1043) → [IdentityBrokerService.afterPostBrokerLoginFlowSuccess()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L1076) |

图中其他断点：

- 第 1.3 步：[AuthorizationEndpointBase.createAuthenticationSession()](../../services/src/main/java/org/keycloak/protocol/AuthorizationEndpointBase.java#L181)。
- 第 1.29 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。
- 第 2.8 步：[IdentityBrokerService.finishOrRedirectToPostBrokerLogin()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L1012)。

## 关键判断与应用处理

外部 IdP 的回调指向 Keycloak，不是订单应用。
上游返回的 code 和 Keycloak 给应用的 code 属于两次独立授权。
`login_hint` 提示用户标识，`kc_idp_hint` 指定路由偏好，均不能证明身份。

## 源码与验证

- [IdentityBrokerService.performLogin()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L409) → [IdentityBrokerService.getEndpoint()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L477) → [IdentityBrokerService.authenticated()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L722)。
- [KcOidcBrokerLoginHintTest.loginHintWithExistingUser()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/broker/KcOidcBrokerLoginHintTest.java#L98) 和 [KcOidcBrokerPromptNoneRedirectTest.testUnauthenticatedUserReturnsLoginRequired()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/broker/KcOidcBrokerPromptNoneRedirectTest.java#L141)。

验收：核对两次回调的接收者、发行者与客户端，取消上游授权时应用不得建立本地会话。
