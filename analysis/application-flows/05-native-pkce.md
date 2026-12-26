# 05｜移动端与桌面应用登录

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**安装在用户设备上的应用如何通过系统浏览器完成登录？**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` + 系统回调 + PKCE。
- 前提：应用已登记系统支持的回调地址，使用外部用户代理和适用的原生 OIDC 库。
- 结果：原生应用收到属于本次事务的令牌。

## 背景介绍

手机和桌面应用离开自己的界面去系统浏览器登录后，操作系统还要把结果交回正确的应用实例。
因此接入时既要决定如何返回应用，也要让接收回调的进程能找到发起授权时保存的那笔请求。

## 使用场景

- **移动端查订单**：用户在手机商城点击登录，系统浏览器完成认证后通过已验证的应用链接唤起商城，商城校验回调再恢复原订单页。
- **桌面开发工具**：工具在用户电脑上临时监听回环地址并打开系统浏览器，收到回调后自行换码；若工具实际运行在另一台无浏览器的主机上，可比较[设备码授权](47-device-code.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3、4、9、10 | [RFC 8252 · 原生应用最佳实践](../standards/rfc-8252.md) [§4.1](https://www.rfc-editor.org/rfc/rfc8252.html#section-4.1)、[§6](https://www.rfc-editor.org/rfc/rfc8252.html#section-6)、[§7](https://www.rfc-editor.org/rfc/rfc8252.html#section-7) | 原生应用交给外部浏览器授权，再用适合平台的回调 URI 接管响应 |
| 4、12 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1)；[RFC 7636 · PKCE](../standards/rfc-7636.md) [§4.3](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.3)、[§4.5](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.5) | 应用进程保留 verifier，回调拿到授权码后才用它换码 |
| 7 | [KC · 登录表单](../06-browser-flow.md) | 认证页面属于 Keycloak，不是应用内的密码收集界面 |
| 11、14 | [OIDC Core 1.0](../standards/oidc-core.md) [§3.1.2.7](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.2.7)、[§3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.3.1.3.7) | 验证授权响应与身份令牌是不同步骤，操作系统唤起应用不等于已验证身份 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant N as 原生应用
    participant B as 浏览器
    participant K as Keycloak
    U->>N: 点击使用企业账号登录
    N->>N: 记录事务、回调和 PKCE verifier
    N->>B: 使用系统浏览器打开授权端点<br/>〔RFC 8252〕
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>challenge、state、nonce 和系统回调地址<br/>〔RFC 8252 · RFC 6749 · RFC 7636〕
    K-->>B: 200 展示登录页面，本图以表单登录为例
    U->>B: 完成所需认证
    B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交本次交互结果<br/>〔KC〕
    alt 用户取消或回调未交给应用
        N->>N: 结束待处理事务，不使用不相关的回调
    else 收到登记的回调
        K-->>B: OIDCLoginProtocol.authenticated()<br/>302 到已登记的应用链接或回环地址<br/>〔RFC 8252〕
        B->>N: 操作系统分发应用链接或交给本地回调监听器<br/>〔RFC 8252〕
        N->>N: 核对 state、issuer 与原事务<br/>〔OIDC Core〕
        N->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>code、client_id 与 code_verifier<br/>〔RFC 6749 · RFC 7636〕
        K-->>N: 返回令牌或换码错误
        N->>N: 验证结果后按平台安全策略保存必要状态<br/>〔OIDC Core〕
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 4 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpointChecker.checkRedirectUri()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L148) |
| 7 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [UsernamePasswordForm.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L56) |
| 12 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |

图中其他断点：

- 第 9 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。

## 关键判断与应用处理

系统浏览器保管的是 Keycloak 的登录状态，原生进程只接管登记的回调。
桌面 loopback 与移动端受验证的应用链接有不同平台约束，必须按平台和客户端配置选择。
[历史带外回调页](79-legacy-oob.md) 是兼容路径，不是新接入原生应用的推荐返回方式。

## 源码与验证

- [RedirectUtils.verifyRedirectUri()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/RedirectUtils.java#L71) 和 [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) 是服务端校验点。
- [SecureRedirectUrisLoopbackTest.authorizationAcceptsResolvedRedirectUri()](../../tests/base/src/test/java/org/keycloak/tests/client/policies/SecureRedirectUrisLoopbackTest.java#L176) 仅覆盖回调检查，原生应用接管由平台测试验证。

验收：在应用被挂起再恢复的情况下核对事务关联，关闭浏览器或收不到回调时让本次事务超时，不把前台恢复当作登录成功。
