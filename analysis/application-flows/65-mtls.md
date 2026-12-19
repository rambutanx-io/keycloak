# 65｜客户端证书认证和证书绑定令牌

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用后端使用 mTLS，API 如何知道令牌由正确持有者出示？**

- 入口：TLS 客户端证书 + 令牌端点及资源请求。
- 前提：已配置可信证书链、端点别名、客户端身份规则和资源服务的绑定验证。
- 结果：按配置认证客户端或签发与证书绑定的访问令牌。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant W as 应用后端
    participant CA as 证书验证层
    participant K as Keycloak
    participant A as 业务 API
    W->>CA: 向受信令牌端点建立 mTLS 连接
    CA->>K: 提供已核验的客户端证书上下文
    W->>K: 在该连接上提交获准的授权类型
    K->>K: 根据注册信息验证客户端并处理 Grant
    K->>K: 按配置把证书指纹放入访问令牌的 cnf
    K-->>W: 返回证书绑定的访问令牌
    W->>A: 使用对应客户端证书建立受保护连接并出示令牌
    A->>A: 核验签名、受众、时效与证书指纹
    alt 证书和令牌绑定均有效
        A-->>W: 继续业务权限检查并返回结果
    else 证明不成立
        A-->>W: 拒绝请求
    end
```

## 关键判断与应用处理

图中同时启用客户端认证与证书绑定，实际二者可独立配置。
用户通过证书登录见 [16 用户客户端证书登录](16-x509.md)，不应把用户证书当作应用身份。
代理终止 TLS 时应单独验证可信转发边界。

## 源码与验证

- [X509ClientAuthenticator.authenticateClient()](../../services/src/main/java/org/keycloak/authentication/authenticators/client/X509ClientAuthenticator.java#L37) → [OAuth2GrantTypeBase.checkAndBindMtlsHoKToken()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/OAuth2GrantTypeBase.java#L201) → [MtlsHoKTokenUtil.verifyTokenBindingWithClientCertificate()](../../services/src/main/java/org/keycloak/services/util/MtlsHoKTokenUtil.java#L76)。
- 参考 [HoKTest.accessTokenRequestWithClientCertificate()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/hok/HoKTest.java#L219) 与 [RFC 8705](../standards/rfc-8705.md)。

验收：检查令牌中证书绑定声明与 API 看到的客户端证书对应，并验证轮换期间的兼容策略。
