# 10｜提高认证等级（Step-up）

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**日常登录后发起付款，应用要求本次达到更高认证等级**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` + `acr_values` 或 `claims` 中的 `acr`。
- 前提：Realm 已配置认证等级与流程条件，客户端与资源方对 `acr` 的含义达成约定。
- 结果：取得满足业务门槛的身份结果，或暂停原操作。

## 背景介绍

同一套身份系统常同时服务查询和审批两类操作，后者可能要求比日常登录更强的身份证明。
应用和 Realm 需要先约定认证等级的含义，业务服务再根据实际达到的等级决定是否放行。

## 使用场景

- **从查账切换到付款**：出纳用密码查看账单，准备提交大额付款时应用申请更高等级，只有实际结果达到门槛才进入付款确认。
- **临时进入高权限页面**：运维人员从只读看板进入生产配置页面，已有会话等级足够时可按策略复用，否则补做验证；若只关心是否刚刚认证，选[认证新鲜度检查](08-reauthentication.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 4、14 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1)、[§5.5.1.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.5.5.1.1)、[§2](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.2) | `acr_values` 表达偏好，`claims` 可要求特定 `acr`；接收方核对实际结果 |
| 5、10 | [KC · 认证等级策略](../../docs/guides/server-admin/partials/authentication/flows.adoc#L252) | 本例由应用主动提高验证要求，本域决定等级、可复用期限及补做的因素 |
| 11、12、13 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2)、[§4.1.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.3) | 增强验证没有改变授权码的返回和兑换方式 |
| 16 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.6](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.6) | 不满足条件时按错误响应处理；不能仅因收到回调就执行付款 |
| 14 | 对照：[RFC 8176 · AMR 值](../standards/rfc-8176.md) [§2](https://www.rfc-editor.org/rfc/rfc8176.html#section-2) | 若另有 `amr`，其值表示使用的方法，不等于 `acr` 等级 |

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
    U->>B: 选择需要更高认证等级的操作
    B->>W: POST /payments/confirm（应用示例）<br/>先暂存操作，不立即扣款
    W-->>B: 保存操作与关联值，跳转带 acr 要求的授权请求
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>acr_values 或 claims 中的 acr，携带 SSO Cookie<br/>〔OIDC Core〕
    K->>S: CookieAuthenticator.authenticate()<br/>读取已达等级及有效期<br/>〔KC〕
    alt 现有认证满足本次要求
        K->>K: 沿用仍有效的验证结果
    else 需要升级且允许交互
        K-->>B: 要求额外因素
        B->>F: 触发一次认证器交互
        F-->>B: 返回本次证明
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>由当前执行项验证额外因素<br/>〔KC〕
    end
    alt 达到所要求的等级
        K-->>B: OIDCLoginProtocol.authenticated()<br/>302 带授权码回调<br/>〔RFC 6749〕
        B->>W: GET /callback（应用示例），核验事务<br/>〔RFC 6749〕
        W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>兑换本次授权码<br/>〔RFC 6749〕
        K-->>W: 返回含实际认证上下文的身份结果<br/>〔OIDC Core〕
        W->>W: 再核对主体、acr、操作权限和业务状态
    else 必需等级未满足或必须交互
        K-->>B: OIDCLoginProtocol.sendError()<br/>未满足要求时返回协议错误或停止流程<br/>〔OIDC Core〕
        B->>W: 有安全回调时 GET /callback（应用示例）<br/>不继续敏感操作
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 4 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpoint.updateAuthenticationSession()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L356) → [CookieAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/CookieAuthenticator.java#L54) |
| 10 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |
| 13 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |

图中其他断点：

- 第 11 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。
- 第 16 步：[OIDCLoginProtocol.sendError()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L390)。

## 关键判断与应用处理

`acr_values` 是请求偏好，不是成功证明，应用必须核对已验证令牌中的实际等级。
`amr` 描述验证方式，不能直接代替等级。
只需最近登录时间时看 [08 强制重新认证与认证新鲜度](08-reauthentication.md)。

## 源码与验证

- [AuthorizationEndpoint.updateAuthenticationSession()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L356) 保存认证要求，[CookieAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/CookieAuthenticator.java#L54) 判断是否继续验证。
- [LevelOfAssuranceEssentialAcrTest.essentialAcrNotReachedWithSsoAndPromptNoneFails()](../../tests/base/src/test/java/org/keycloak/tests/forms/LevelOfAssuranceEssentialAcrTest.java#L166) 与 [AuthenticationMethodReferenceTest.testAmrStepUp()](../../tests/base/src/test/java/org/keycloak/tests/oidc/AuthenticationMethodReferenceTest.java#L229)。

验收：以仅密码的会话分别请求普通访问与高级操作，再验证无法交互时的错误处理，绝不能在等级不足时执行付款。
