# 05｜移动端与桌面应用登录

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**安装在用户设备上的应用如何通过系统浏览器完成登录？**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` + 系统回调 + PKCE。
- 前提：应用已登记系统支持的回调地址，使用外部用户代理和适用的原生 OIDC 库。
- 结果：原生应用收到属于本次事务的令牌。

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
    N->>B: 使用系统浏览器打开授权端点
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>challenge、state、nonce 和系统回调地址
    K-->>B: 200 展示登录页面，本图以表单登录为例
    U->>B: 完成所需认证
    B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交本次交互结果
    alt 用户取消或回调未交给应用
        N->>N: 结束待处理事务，不使用不相关的回调
    else 收到登记的回调
        K-->>B: OIDCLoginProtocol.authenticated()<br/>302 到已登记的应用链接或回环地址
        B->>N: 操作系统分发应用链接或交给本地回调监听器
        N->>N: 核对 state、issuer 与原事务
        N->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>code、client_id 与 code_verifier
        K-->>N: 返回令牌或换码错误
        N->>N: 验证结果后按平台安全策略保存必要状态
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
