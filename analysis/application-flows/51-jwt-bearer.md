# 51｜JWT 断言授权与客户端认证

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**合作系统持有受信的用户授权断言，需要申请本域访问资格**

- 入口：`POST /realms/{realm}/protocol/openid-connect/token` + JWT Bearer Grant。
- 前提：配置可信 issuer、验签密钥、允许的身份提供商与授权客户端，当前实现要求客户端认证。
- 结果：本域按断言身份、客户端及范围签发新结果。

## 背景介绍

合作平台已经完成用户授权，可以向接入程序提供一份专门签给本域的 JWT 断言，本域仍需自行决定是否接受这份授权依据。
同一个令牌请求还可能携带客户端自己的签名断言，前者说明授权来自哪里，后者证明是谁在申请令牌。

## 使用场景

- **受信合作平台代办**：员工在合作方门户完成授权后，获准的后端提交面向本域的断言，本域核对来源与用户映射，再决定是否签发访问资格。
- **客户端更换认证方式**：订单后端从共享密钥改为签名 JWT 进行客户端认证，用户仍然通过[授权码登录](03-web-code.md)；这只改变调用方的证明方式，不需要把用户授权类型也换掉。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3 | [RFC 7521 · OAuth 断言框架](../standards/rfc-7521.md) [§4.1](https://www.rfc-editor.org/rfc/rfc7521.html#section-4.1)；[RFC 7523 · JWT Bearer](../standards/rfc-7523.md) [§2.1](https://www.rfc-editor.org/rfc/rfc7523.html#section-2.1) | `assertion` 是此 JWT Bearer Grant 的授权依据 |
| 4 | 对照：[RFC 7523 · JWT Bearer](../standards/rfc-7523.md) [§2.2](https://www.rfc-editor.org/rfc/rfc7523.html#section-2.2) | 若同时选择 JWT 客户端认证，`client_assertion` 证明调用方；它不是本次授权断言 |
| 6、7 | [RFC 7523 · JWT Bearer](../standards/rfc-7523.md) [§3](https://www.rfc-editor.org/rfc/rfc7523.html#section-3) | 检查签发者、受众、主体与有效期，信任哪个上游仍由授权服务器配置 |
| 8 | [KC · 身份代理](../../docs/guides/server-admin/identity-brokering.adoc) | 本地用户映射和会话创建不由断言格式规定 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant I as 上游 IdP
    participant C as 客户端
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>I: 完成上游要求的用户授权
    I-->>C: 提供面向本域的受信授权断言
    C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ JWTAuthorizationGrantType.process()<br/>JWT Bearer Grant 的 assertion 与独立的客户端认证<br/>〔RFC 7521 · RFC 7523〕
    K->>K: TokenEndpoint.checkClient()<br/>核对客户端身份及适用的认证方法
    K->>S: 按 issuer 查受信提供商和客户端允许列表
    K->>K: DefaultJWTAuthorizationGrantValidator.validateClient()<br/>核对允许的客户端，另验证签名、受众和时效<br/>〔RFC 7523〕
    alt 断言不符合信任策略
        K-->>C: 拒绝，不创建本域授权结果<br/>〔RFC 7523〕
    else 允许
        K->>S: JWTAuthorizationGrantType.createSessionModel()<br/>根据用户与范围创建相应上下文<br/>〔KC〕
        K-->>C: 返回本域签发的访问令牌
        C->>C: 仅用于令牌指定的目标
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 3 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [JWTAuthorizationGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/JWTAuthorizationGrantType.java#L69) |

图中其他断点：

- 第 4 步：[TokenEndpoint.checkClient()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L215)。
- 第 8 步：[JWTAuthorizationGrantType.createSessionModel()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/JWTAuthorizationGrantType.java#L220)。

## 关键判断与应用处理

`assertion` 是授权依据，`client_assertion` 用于证明调用者，两者角色不同。
签名 JWT 只是封装，仍需核对有效期、受众、主体、可信来源与允许的范围。
跨信任域组合见 [63 跨信任域身份授权链与 ID-JAG](63-cross-domain.md)。

## 源码与验证

- [JWTAuthorizationGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/JWTAuthorizationGrantType.java#L69) 与 [DefaultJWTAuthorizationGrantValidator.validateClient()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/DefaultJWTAuthorizationGrantValidator.java#L52)，客户端认证另看 [JWTClientAuthenticator.authenticateClient()](../../services/src/main/java/org/keycloak/authentication/authenticators/client/JWTClientAuthenticator.java#L69)。
- 参考 [AbstractJWTAuthorizationGrantTest.testSuccessGrant()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AbstractJWTAuthorizationGrantTest.java#L338) 和 [ClientAuthSignedJWTTest.testCodeToTokenRequestSuccess()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/ClientAuthSignedJWTTest.java#L103)。

验收：对比只使用签名客户端认证的普通换码请求和 JWT 授权请求，验证不匹配身份源或受众会失败。
