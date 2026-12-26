# 08｜强制重新认证与认证新鲜度

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**敏感操作前需要用户重新证明身份，旧 SSO 是否足够？**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` + `prompt=login` 或 `max_age`。
- 前提：应用保存待处理业务操作和预期主体，并明确允许的最大认证年龄。
- 结果：得到本次可核实的认证时间或拒绝结果。

## 背景介绍

用户早上登录后一直在浏览订单，下午才要更换收款账号，网站会话有效不代表本人刚刚确认过身份。
这里判断的是距离上次认证过去了多久，即使刚刷新过令牌，也要按真实认证时间判断。

## 使用场景

- **修改收款账号**：财务系统在保存前要求本人重新登录，返回后核对仍是原操作人，再把待确认的新账号展示给他确认。
- **短时间内连续操作**：用户刚验证过身份又要查看另一张敏感单据，应用可按允许的最长认证间隔决定是否还需交互；若必须增加第二因素，另看[提高认证等级](10-step-up.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 5、6 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.1) | `prompt=login` 主动要求认证；`max_age` 限制距实际认证的时间 |
| 9 | [KC · 登录表单](../06-browser-flow.md) | 由本域选定的认证器完成验证，规范未指定必须用密码或这一条 POST 路径 |
| 11、13 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2)、[§4.1.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.3) | 应用仍然接收新授权码并独立换码 |
| 14、15 | [OIDC Core 1.0](../standards/oidc-core.md) [§2](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.2)、[§3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.3.7) | 对照 `auth_time` 判断认证新鲜度，不能把签发时间 `iat` 当作认证时间 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>B: 点击查看敏感账单
    B->>W: GET /billing（应用示例），请求敏感页面
    W->>W: 保存目标、当前用户和新授权事务
    W-->>B: 302 到授权端点，附 prompt=login 或 max_age
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>提交本次参数和原身份 Cookie<br/>〔OIDC Core〕
    K->>S: OIDCLoginProtocol.requireReauthentication()<br/>判断会话年龄及是否强制重认证<br/>〔OIDC Core〕
    alt 强制认证或超过最大年龄
        K-->>B: 要求符合当前流程的主动验证
        U->>B: 提供验证材料
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交新的验证结果<br/>〔KC〕
    else 会话仍符合 max_age
        K->>K: 在满足其他条件时复用
    end
    K-->>B: OIDCLoginProtocol.authenticated()<br/>通过后 302 返回本次授权结果<br/>〔RFC 6749〕
    B->>W: GET /callback（应用示例），核对关联
    W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>按本次事务换码<br/>〔RFC 6749〕
    K-->>W: 返回 ID Token 等结果<br/>〔OIDC Core〕
    W->>W: 核对主体与 auth_time，仍需检查原操作权限<br/>〔OIDC Core〕
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 5 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [CookieAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/CookieAuthenticator.java#L54) → [OIDCLoginProtocol.requireReauthentication()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L527) |
| 9 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |
| 13 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |

图中其他断点：

- 第 11 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。

## 关键判断与应用处理

`prompt=login` 主动请求重新认证，`max_age` 按年龄决定是否需要交互。
`auth_time` 与令牌签发时间 `iat` 不同，刷新令牌不等于重新验证用户。
需要更强因素而非更近时间时见 [10 提高认证等级（Step-up）](10-step-up.md)。

## 源码与验证

- [CookieAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/CookieAuthenticator.java#L54) 取得有效的 Cookie 身份后，调用 [OIDCLoginProtocol.requireReauthentication()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L527) 判断能否沿用。
- 参考 [OIDCAdvancedRequestParamsTest.promptLogin()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L251) 和 [OIDCAdvancedRequestParamsTest.testMaxAge1()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L139)。

验收：用同一会话分别在年龄阈值内外请求，比较认证页面与 `auth_time`，不同主体返回时不要延续原敏感操作。
