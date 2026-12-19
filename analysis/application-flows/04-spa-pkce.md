# 04｜单页应用直接换码

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**没有可信后端的 SPA 如何登录并请求 API？**

- 入口：`GET O/auth` → `POST O/token`。
- 前提：公开客户端启用授权码与 PKCE S256，精确配置回调和允许的 Web Origins。
- 结果：浏览器中的 OIDC 客户端取得目标 API 访问令牌。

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
    P->>P: 创建独立 state、nonce 和 verifier，计算 S256 challenge
    P->>B: 导航到授权端点
    B->>K: GET O/auth，response_type=code 和 code_challenge
    K-->>B: 提供登录或已有 SSO 交互
    B->>K: 完成认证与所需授权
    K-->>B: 跳转 SPA 回调
    B->>P: 加载应用路由并解析 code 和 state
    P->>P: 校验事务与发行者，清理 URL 中的临时参数
    P->>K: 跨源 POST O/token，client_id、code、verifier 和回调地址
    alt 验证失败或浏览器无法读取响应
        P->>P: 放弃本次事务，提示重新登录，检查 CORS 与服务器结果
    else 换码成功
        K-->>P: 返回令牌集
        P->>P: OIDC 库校验身份结果并管理令牌生命周期
        P->>A: 携带 Access Token 请求业务资源
        A-->>P: 返回业务结果或鉴权错误
    end
```

## 关键判断与应用处理

与 [03 服务端 Web 应用登录：授权码与 PKCE](03-web-code.md) 的差异是持有 verifier 和换码的一方，SPA 不能保管机密客户端密钥。
Web Origins 控制跨源访问，不替代 redirect_uri 白名单或 API 的鉴权。
有 BFF 时优先按服务端模式划清浏览器与后端的凭据边界。

## 源码与验证

- [AuthorizationEndpointChecker.checkPKCEParams()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L330)、[PkceUtils.verifyCodeVerifier()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/PkceUtils.java#L114) 是两端检查点。
- [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) 与 [PkceEnforcedClientTest.codeFromAuthorizationEndpointIsExchangedWithCodeVerifier()](../../tests/base/src/test/java/org/keycloak/tests/oidc/PkceEnforcedClientTest.java#L78) 展示换码。

验收：检查回调处理完成后地址栏不再保留临时参数，API 能拒绝错误的受众或缺失角色。
