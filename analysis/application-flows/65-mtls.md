# 65｜客户端证书认证和证书绑定令牌

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用后端使用 mTLS，API 如何知道令牌由正确持有者出示？**

- 入口：TLS 客户端证书 + 令牌端点及资源请求。
- 前提：已配置可信证书链、端点别名、客户端身份规则和资源服务的绑定验证。
- 结果：按配置认证客户端或签发与证书绑定的访问令牌。

## 背景介绍

机构之间调用 API 时，双方可能已有给后台服务签发、更新和撤销客户端证书的基础设施。
这些证书既可用于在令牌端点识别调用程序，也可作为资源服务器检查令牌持有者的依据，两项要求应分别约定。

## 使用场景

- **企业对账接口**：合作方的对账程序通过双向 TLS 申请服务令牌，调用对账 API 时使用与绑定信息匹配的证书，API 据此核对调用方出示的证书与令牌是否匹配。
- **证书轮换联调**：新证书已能用于客户端认证，旧令牌却仍可能绑定旧证书，团队需验证切换顺序并按需重新取令牌；若目标是用员工证书登录，见[用户证书认证](16-x509.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3、4 | [RFC 8705 · OAuth mTLS](../standards/rfc-8705.md) [§2](https://www.rfc-editor.org/rfc/rfc8705.html#section-2)；[RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.4](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.4) | 客户端证书认证与授权类型是两个维度，图中以客户端凭据授权为例 |
| 5、6、7、8 | [RFC 8705 · OAuth mTLS](../standards/rfc-8705.md) [§3](https://www.rfc-editor.org/rfc/rfc8705.html#section-3)、[§3.1](https://www.rfc-editor.org/rfc/rfc8705.html#section-3.1) | 令牌的 `cnf` 可包含证书指纹，资源服务器核验出示证书与令牌是否绑定 |
| 2 | 对照：[RFC 9440 · 证书转发头](../standards/rfc-9440.md) [§2](https://www.rfc-editor.org/rfc/rfc9440.html#section-2) | 只有使用受信代理和规定的证书转发头时才适用，不是 mTLS 的必要步骤 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant W as 应用后端
    participant CA as 证书验证层
    participant K as Keycloak
    participant A as 业务 API
    W->>CA: 向受信令牌端点建立 mTLS 连接
    CA->>K: TLS 层传递已检查的客户端证书上下文
    W->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ ClientCredentialsGrantType.process()<br/>本例为 client_credentials，走受信 mTLS 连接<br/>〔RFC 8705 · RFC 6749〕
    K->>K: X509ClientAuthenticator.authenticateClient()<br/>先验证客户端证书与注册信息，再处理 Grant<br/>〔RFC 8705 · RFC 6749〕
    K->>K: OAuth2GrantTypeBase.checkAndBindMtlsHoKToken()<br/>按配置把证书指纹放入 cnf<br/>〔RFC 8705〕
    K-->>W: 返回证书绑定的访问令牌<br/>〔RFC 8705〕
    W->>A: GET /orders（业务 API 示例）<br/>使用对应证书建立连接并出示令牌<br/>〔RFC 8705〕
    A->>A: 核验签名、受众、时效与证书指纹<br/>〔RFC 8705〕
    alt 证书和令牌绑定均有效
        A-->>W: 继续业务权限检查并返回结果
    else 证明不成立
        A-->>W: 拒绝请求
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [ClientCredentialsGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/ClientCredentialsGrantType.java#L63) → [OAuth2GrantTypeBase.checkAndBindMtlsHoKToken()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/OAuth2GrantTypeBase.java#L201) |

## 关键判断与应用处理

图中同时启用客户端认证与证书绑定，实际二者可独立配置。
用户通过证书登录见 [16 用户客户端证书登录](16-x509.md)，不应把用户证书当作应用身份。
代理终止 TLS 时应单独验证可信转发边界。

## 源码与验证

- [X509ClientAuthenticator.authenticateClient()](../../services/src/main/java/org/keycloak/authentication/authenticators/client/X509ClientAuthenticator.java#L37) → [OAuth2GrantTypeBase.checkAndBindMtlsHoKToken()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/OAuth2GrantTypeBase.java#L201) → [MtlsHoKTokenUtil.verifyTokenBindingWithClientCertificate()](../../services/src/main/java/org/keycloak/services/util/MtlsHoKTokenUtil.java#L76)。
- 参考 [HoKTest.accessTokenRequestWithClientCertificate()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/hok/HoKTest.java#L219) 与 [RFC 8705](../standards/rfc-8705.md)。

验收：检查令牌中证书绑定声明与 API 看到的客户端证书对应，并验证轮换期间的兼容策略。
