# 50｜历史密码授权（Direct Grant）

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**已有系统仍使用密码授权，为什么不能弹出注册、代理登录或必需动作页面？**

- 入口：旧 `grant_type=password`，仅作迁移对照。
- 前提：只分析已存在的兼容实现，不为新应用启用此路径，优先迁移到 [03 服务端 Web 应用登录：授权码与 PKCE](03-web-code.md)、[04 单页应用直接换码](04-spa-pkce.md)、[05 移动端与桌面应用登录](05-native-pkce.md) 或 [47 设备码授权](47-device-code.md)。
- 结果：历史路径返回令牌或协议错误，不提供浏览器交互。

## 背景介绍

一些早期客户端把用户名和密码输入框做在业务应用里，随后直接向令牌端点提交用户凭据。
这会让业务程序接触密码，也无法自然承接浏览器中的身份代理、条款确认或交互式验证，当前安全最佳实践已明确禁止使用这种授权方式。

## 使用场景

- **存量客户端排查**：企业启用必需动作后，网页版可以继续，旧桌面程序却只能显示登录失败，维护人员可对照本图定位缺少交互环节的原因。
- **安排迁移**：将能调用系统浏览器的客户端迁到[原生授权码流程](05-native-pkce.md)，把无法接收回调的交互式终端纳入[设备码方案](47-device-code.md)评估，验收时确认业务程序不再收集用户密码。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、6 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.3)、[§5.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-5.2) | 该节仅描述历史密码授权及错误响应，不代表推荐继续使用 |
| 2 | [RFC 9700 · OAuth 安全最佳实践](../standards/rfc-9700.md) [§2.4](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.4) | 当前安全最佳实践明确要求不得使用密码授权，旧实现仅供识别迁移范围 |
| 5 | [KC · 认证流程](../../docs/guides/server-admin/partials/authentication/flows.adoc) | Direct Grant Flow 是 Keycloak 内部非浏览器认证流程，不能承载交互式操作页 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant C as 客户端
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>C: 启动历史应用的旧登录功能
    C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ ResourceOwnerPasswordCredentialsGrantType.process()<br/>历史 password 授权，仅用于迁移对照<br/>〔RFC 6749 · RFC 9700 要求停用〕
    K->>K: TokenEndpoint.checkClient()<br/>认证客户端，后续按客户端与 Grant 策略检查
    alt 策略禁止
        K-->>C: 拒绝旧授权方式，应用应引导迁移
    else 兼容部署允许
        K->>S: AuthenticationFlowResolver.resolveDirectGrantFlow()<br/>选择 Direct Grant 流程执行非浏览器认证<br/>〔KC〕
        alt 需要交互页面、必需操作或验证失败
            K-->>C: 返回失败，无法转为浏览器交互<br/>〔RFC 6749〕
            C-->>U: 指向受支持的登录或账户恢复入口
        else 已有非交互条件满足
            K-->>C: 返回协议结果，不等于浏览器已有 SSO
        end
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [ResourceOwnerPasswordCredentialsGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ResourceOwnerPasswordCredentialsGrantType.java#L67) |

图中其他断点：

- 第 3 步：[TokenEndpoint.checkClient()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L215)。

## 关键判断与应用处理

与浏览器授权码模式不同，旧应用自己接触用户凭据，无法承接常规交互式登录步骤。
[安全指南](../../docs/guides/securing-apps/partials/oidc/supported-grant-types.adoc#L35) 明确不应再使用密码授权。
迁移时不要以机器凭据代替真实用户委托。

## 源码与验证

- [ResourceOwnerPasswordCredentialsGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ResourceOwnerPasswordCredentialsGrantType.java#L67) 与 [AuthenticationFlowResolver.resolveDirectGrantFlow()](../../server-spi-private/src/main/java/org/keycloak/models/utils/AuthenticationFlowResolver.java#L58)。
- 参照 [DirectGrantFlowTest.testDirectGrantLoginWithOTPFormShouldFail()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/forms/DirectGrantFlowTest.java#L81) 和 [OAuth2_1PublicClientTest.testOAuth2_1NotAllowResourceOwnerPasswordCredentialsGrant()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/client/OAuth2_1PublicClientTest.java#L130)。

验收：用现有回归测试厘清老应用行为，迁移后确认应用不再采集员工密码并可以走标准登录、额外验证和取消路径。
