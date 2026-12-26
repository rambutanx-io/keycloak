# 04｜单页应用直接换码

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**没有可信后端的 SPA 如何登录并请求 API？**

- 入口：`GET /realms/{realm}/protocol/openid-connect/auth` → `POST /realms/{realm}/protocol/openid-connect/token`。
- 前提：公开客户端启用授权码与 PKCE S256，精确配置回调和允许的 Web Origins。
- 结果：浏览器中的 OIDC 客户端取得目标 API 访问令牌。

## 背景介绍

有些业务页面只部署在静态站点上，没有能接收回调并保管令牌的专用后端。
这时运行在用户浏览器里的程序本身就是客户端，打包进脚本的字符串不能充当机密凭据。

## 使用场景

- **静态报表站点**：分析员从收藏夹进入仪表盘，页面在浏览器内完成授权码兑换，随后以用户获准的范围直接读取报表 API。
- **独立部署的管理前端**：前端与 API 位于不同来源，联调时要分别确认登录回调、浏览器跨源请求和 API 受众；若要求令牌不进入页面脚本，改用[后端代换码](03-web-code.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 4、8、10 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§2.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-2.1)、[§4.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1)；[OIDC Core 1.0](../standards/oidc-core.md) [§3.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1) | 浏览器中的公开客户端处理回调并换码，不能把打包进前端的固定值当作机密客户端凭据 |
| 2、4、10 | [RFC 7636 · PKCE](../standards/rfc-7636.md) [§4.2](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.2)、[§4.3](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.3)、[§4.5](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.5)；[RFC 9700 · OAuth 安全最佳实践](../standards/rfc-9700.md) [§2.1.1](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.1.1) | 请求使用 S256；跨域读取响应所需的 CORS 配置不是 PKCE 的一部分 |
| 6 | [KC · 登录表单](../06-browser-flow.md) | 登录页由身份系统提供，浏览器提交凭据的目的地不是 SPA 回调 |
| 13 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.3.7) | 在建立身份状态前校验 ID Token 和原事务 |
| 14 | [RFC 6750 · Bearer](../standards/rfc-6750.md) [§2.1](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1) | 本例采用 Bearer 访问 API，用户身份令牌不是 API 凭据 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant P as SPA
    participant B as 浏览器
    participant K as Keycloak
    participant A as 业务 API
    U->>P: 点击登录
    P->>P: 创建独立 state、nonce 和 verifier，计算 S256 challenge<br/>〔RFC 7636 · RFC 9700〕
    P->>B: 通过顶层导航打开授权端点
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>response_type=code，code_challenge_method=S256<br/>〔RFC 6749 · OIDC Core · RFC 7636 · RFC 9700〕
    K-->>B: 需交互时返回登录页，已有合格 SSO 可跳过表单
    opt 需要登录交互
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>使用服务端生成的 action<br/>〔KC〕
    end
    K-->>B: OIDCLoginProtocol.authenticated()<br/>302 回到 SPA 的已登记回调
    B->>P: GET /callback（SPA 示例）<br/>脚本加载后读取 code 和 state<br/>〔RFC 6749 · OIDC Core〕
    P->>P: 校验事务与发行者，清理 URL 中的临时参数
    P->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>跨源提交 client_id、code、code_verifier 和回调<br/>〔RFC 6749 · OIDC Core · RFC 7636 · RFC 9700〕
    alt 验证失败或浏览器无法读取响应
        P->>P: 放弃本次事务，提示重新登录，检查 CORS 与服务器结果
    else 换码成功
        K-->>P: 返回令牌集
        P->>P: OIDC 库校验身份结果并管理令牌生命周期<br/>〔OIDC Core〕
        P->>A: GET /orders（业务 API 示例）<br/>携带 Access Token<br/>〔RFC 6750〕
        A-->>P: 返回业务结果或鉴权错误
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 4 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpointChecker.checkPKCEParams()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L330) |
| 6 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [UsernamePasswordForm.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L56) |
| 10 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) → [PkceUtils.verifyCodeVerifier()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/PkceUtils.java#L114) |

图中其他断点：

- 第 7 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。

## 关键判断与应用处理

与 [03 服务端 Web 应用登录：授权码与 PKCE](03-web-code.md) 的差异是持有 verifier 和换码的一方，SPA 不能保管机密客户端密钥。
Web Origins 控制跨源访问，不替代 redirect_uri 白名单或 API 的鉴权。
有 BFF 时优先按服务端模式划清浏览器与后端的凭据边界。

## 源码与验证

- [AuthorizationEndpointChecker.checkPKCEParams()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L330)、[PkceUtils.verifyCodeVerifier()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/PkceUtils.java#L114) 是两端检查点。
- [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) 与 [PkceEnforcedClientTest.codeFromAuthorizationEndpointIsExchangedWithCodeVerifier()](../../tests/base/src/test/java/org/keycloak/tests/oidc/PkceEnforcedClientTest.java#L78) 展示换码。

验收：检查回调处理完成后地址栏不再保留临时参数，API 能拒绝错误的受众或缺失角色。
