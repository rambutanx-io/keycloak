# 09｜首次授权、增量授权与用户拒绝

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**第三方应用新增邮箱访问范围，用户能否拒绝？**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` 的 `scope`，可含 `prompt=consent`。
- 前提：客户端和范围正确配置同意要求及展示文字，用户知道正在授权哪个应用。
- 结果：同意后继续授权，拒绝时不颁发本次授权码。

## 背景介绍

用户同意让应用读取姓名，不一定也愿意让它读取邮箱，即使这两项资料都属于同一个账号。
客户端可以在启用新功能时再申请相应范围，由 Keycloak 综合该客户端的同意策略和用户已有决定判断是否需要再次展示页面。

## 使用场景

- **首次连接第三方应用**：员工第一次把日历接到工作台，核对应用名称和申请范围后选择允许或拒绝，工作台按实际结果展示连接状态。
- **后来开启邮件提醒**：报表应用原来只展示基本资料，用户启用提醒时才申请邮箱；如果本次未获授权，就不启用提醒，用户也可日后[撤回已有同意](42-revoke-consent.md)。

<a id="specs"></a>

## 标准与规范对照

| 图号.步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1.2、1.3、2.1 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§3.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-3.3)；[OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1)、[§3.1.2.4](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.4) | `scope` 表达申请范围，`prompt=consent` 表达交互要求，授权服务器取得授权决定 |
| 1.5、1.8、2.6、2.8、2.13 | [KC · 同意记录](../business-domains/13-consent.md) | 同意页、`OAUTH_GRANT` 执行项与可复用记录属于 Keycloak；表单 POST 不是 OAuth 令牌端点 |
| 1.10、1.11、2.10 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.2.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2.1)；[OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.6](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.6) | 用户拒绝时按受信回调处理 `access_denied` 和 `state` |
| 1.13、1.14、1.15、2.15、2.16 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2)、[§4.1.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.3) | 成功才有 `code`，换码还须满足原请求条件及本域同意检查 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    W-->>B: 302 到授权端点，请求 openid profile email
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>提交授权请求，假设已有 SSO<br/>〔RFC 6749 · OIDC Core〕
    K->>S: AuthenticationManager.nextRequiredAction()<br/>核对必需动作、当前范围与既有同意<br/>〔RFC 6749 · OIDC Core〕
    alt 本次需要展示同意页
        K-->>B: 302 转向同意步骤
        B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=OAUTH_GRANT<br/>〔KC〕
        K-->>B: AuthenticationManager.getClientScopesToApproveOnConsentScreen()<br/>显示应用与待批准的数据范围
        U->>B: 决定接受或拒绝
        B->>K: POST /realms/{realm}/login-actions/consent<br/>LoginActionsService.processConsent()<br/>提交表单上下文与选择<br/>〔KC〕
    else 无需新增同意
        K->>K: AuthenticationManager.getEffectiveGrantedConsent()<br/>沿用有效的已有授权
    end
    alt 用户拒绝
        K-->>B: OIDCLoginProtocol.sendError()<br/>302 回调 access_denied 和 state<br/>〔RFC 6749 · OIDC Core〕
        B->>W: GET /callback（应用示例），处理 error 与 state<br/>〔RFC 6749 · OIDC Core〕
    else 用户接受或已有同意
        K->>S: UserConsentManager.updateConsent()<br/>仅在确有新增持久范围时更新
        K-->>B: OIDCLoginProtocol.authenticated()<br/>302 重定向回调并附授权码<br/>〔RFC 6749〕
        B->>W: GET /callback（应用示例），交付授权结果<br/>〔RFC 6749〕
        W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>grant_type=authorization_code<br/>〔RFC 6749〕
        K->>S: TokenManager.verifyConsentStillAvailable()<br/>核对已授予范围仍可用
        K-->>W: 返回获准的令牌集或范围错误
    end
```

## 服务端时序：展示什么、保存什么、换码时还查什么？

假设 `orders-web` 已获准访问基础资料，现在用户选择启用邮件通知，应用额外申请可选的 `email` 范围。
在 **Clients → orders-web** 检查同意要求，并确认 `email` 已分配为可选 Client Scope、允许展示且有可理解的说明。

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant M as AuthenticationManager
    participant L as LoginActionsService
    participant S as 用户同意存储
    participant W as 应用后端
    participant T as 授权码 Grant
    M->>M: AuthenticationManager.nextRequiredAction()<br/>先处理优先执行的其他必需动作<br/>〔RFC 6749 · OIDC Core〕
    M->>S: AuthenticationManager.getEffectiveGrantedConsent()<br/>读取适用的既有同意
    M->>M: AuthenticationManager.getClientScopesToApproveOnConsentScreen()<br/>计算需要展示的范围
    alt 无待批准范围且不必再确认
        M-->>B: 按原协议继续
    else 需要用户选择
        M-->>B: AuthenticationManager.redirectToRequiredActions()<br/>302 转向同意步骤
        B->>L: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=OAUTH_GRANT<br/>〔KC〕
        L-->>B: 200 login-oauth-grant.ftl
        B->>L: POST /realms/{realm}/login-actions/consent<br/>LoginActionsService.processConsent()<br/>带当前表单上下文<br/>〔KC〕
        L->>L: SessionCodeChecks.verifyRequiredAction()<br/>校验会话和当前 OAUTH_GRANT 动作
        alt 用户取消
            L-->>B: OIDCLoginProtocol.sendError()<br/>302 回调 access_denied，不追加同意<br/>〔RFC 6749 · OIDC Core〕
        else 用户同意
            L->>S: UserConsentManager.getConsentByClient()<br/>读取或创建用户对本应用的同意
            L->>L: LoginActionsService.checkGranted()<br/>区分持久授权与每次都需确认的范围
            opt 存在新授予的可保存范围
                L->>S: UserConsentManager.updateConsent()<br/>更新获准范围<br/>〔KC〕
            end
            L->>M: AuthenticationManager.redirectAfterSuccessfulFlow()<br/>挂接会话后交给具体协议
            M-->>B: OIDCLoginProtocol.authenticated()<br/>302 给应用的回调带授权码<br/>〔RFC 6749〕
        end
    end
    opt 应用已经收到 code 并发起换码
        W->>T: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>grant_type=authorization_code<br/>〔RFC 6749〕
        T->>S: TokenManager.verifyConsentStillAvailable()<br/>核对换码时的状态
        S-->>T: 返回当前状态，决定是否继续签发
    end
```

| 场景 | 当前实现的判断 |
| --- | --- |
| 同一用户只申请已批准范围 | 可复用同意，不必每次重复展示 |
| 应用新增可展示的可选范围 | 根据新旧差异决定要展示的项目，既有批准并不覆盖新增范围 |
| `prompt=consent` | 在需要同意的处理路径中忽略已有同意来计算提示内容，而不是给所有客户端强制打开同意功能 |
| 范围标记 Always Consent | 记录本次已确认信息，不能当作永久授予 |
| 设备验证 | 需要向用户展示设备授权，即使没有新增范围也可能需要确认 |

实现定位：[选择下一个动作](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1225) → [临时忽略已有同意](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1260) → [区分持久同意与本次确认](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1046) → [换码时重新检查](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L229)。
`/realms/{realm}/login-actions/consent` 处理的是 Keycloak 已有认证事务里的表单，应用不能直接调用它替用户批准权限。

## HTTP 请求与源码断点

| 图号.步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1.2 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) |
| 1.5、2.6 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [AuthenticationManager.nextActionAfterAuthentication()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1111) |
| 1.8、2.8 | `POST /realms/{realm}/login-actions/consent` | [LoginActionsService.processConsent()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1070) → [LoginActionsService.checkGranted()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1046) |
| 1.15 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |
| 2.16 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) → [TokenManager.verifyConsentStillAvailable()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L916) |

图中其他断点：

- 第 1.3、2.1 步：[AuthenticationManager.nextRequiredAction()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1225)。
- 第 1.9、2.2 步：[AuthenticationManager.getEffectiveGrantedConsent()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1260)。
- 第 1.10、2.10 步：[OIDCLoginProtocol.sendError()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L390)。
- 第 1.12、2.13 步：[UserConsentManager.updateConsent()](../../services/src/main/java/org/keycloak/services/managers/UserConsentManager.java#L128)。
- 第 1.13、2.15 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。
- 第 2.5 步：[AuthenticationManager.redirectToRequiredActions()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1128)。
- 第 2.9 步：[SessionCodeChecks.verifyRequiredAction()](../../services/src/main/java/org/keycloak/services/resources/SessionCodeChecks.java#L405)。
- 第 2.11 步：[UserConsentManager.getConsentByClient()](../../services/src/main/java/org/keycloak/services/managers/UserConsentManager.java#L94)。
- 第 2.14 步：[AuthenticationManager.redirectAfterSuccessfulFlow()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1029)。

## 关键判断与应用处理

范围表示应用申请的数据或访问能力，不会凭空给用户增加角色。
已批准的范围可能不重复提示，新增范围与显式同意请求要重新判断。
后续撤销见 [42 撤回应用同意与断开应用访问](42-revoke-consent.md)。

## 源码与验证

- [AuthenticationManager.getClientScopesToApproveOnConsentScreen()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1334) → [LoginActionsService.processConsent()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1070) → [TokenManager.verifyConsentStillAvailable()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L916)。
- 参考 [OAuthGrantTest.oauthGrantAddAnotherScope()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/OAuthGrantTest.java#L206) 与 [ConsentsTest.testConsentCancel()](../../tests/base/src/test/java/org/keycloak/tests/admin/ConsentsTest.java#L254)。

验收：比较首次允许、同范围再次访问、新增 scope、取消四种路径，同时检查最终令牌声明与同意记录。
