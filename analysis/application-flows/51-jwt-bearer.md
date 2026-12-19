# 51｜JWT 断言授权与客户端认证

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**合作系统持有受信的用户授权断言，需要申请本域访问资格**

- 入口：`POST O/token` + JWT Bearer Grant。
- 前提：配置可信 issuer、验签密钥、允许的身份提供商与授权客户端，当前实现要求客户端认证。
- 结果：本域按断言身份、客户端及范围签发新结果。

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
    C->>K: POST O/token，JWT 授权断言及独立的客户端认证
    K->>K: 确认客户端身份和该 Grant 的许可
    K->>S: 按 issuer 查受信提供商和客户端允许列表
    K->>K: 验证断言签名、受众、时效与主体条件
    alt 断言不符合信任策略
        K-->>C: 拒绝，不创建本域授权结果
    else 允许
        K->>S: 解析本域用户与授权范围，创建所需上下文
        K-->>C: 返回本域签发的访问令牌
        C->>C: 仅用于令牌指定的目标
    end
```

## 关键判断与应用处理

`assertion` 是授权依据，`client_assertion` 用于证明调用者，两者角色不同。
签名 JWT 只是封装，仍需核对有效期、受众、主体、可信来源与允许的范围。
跨信任域组合见 [63 跨信任域身份授权链与 ID-JAG](63-cross-domain.md)。

## 源码与验证

- [JWTAuthorizationGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/JWTAuthorizationGrantType.java#L69) 与 [DefaultJWTAuthorizationGrantValidator.validateClient()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/DefaultJWTAuthorizationGrantValidator.java#L52)，客户端认证另看 [JWTClientAuthenticator.authenticateClient()](../../services/src/main/java/org/keycloak/authentication/authenticators/client/JWTClientAuthenticator.java#L69)。
- 参考 [AbstractJWTAuthorizationGrantTest.testSuccessGrant()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AbstractJWTAuthorizationGrantTest.java#L338) 和 [ClientAuthSignedJWTTest.testCodeToTokenRequestSuccess()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/ClientAuthSignedJWTTest.java#L103)。

验收：对比只使用签名客户端认证的普通换码请求和 JWT 授权请求，验证不匹配身份源或受众会失败。
