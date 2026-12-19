# 73｜只授权访问 API，不请求 OIDC 身份

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用只想取得用户委托的访问权限，不需要充当登录客户端**

- 入口：`O/auth` + `response_type=code`，不请求 `openid`。
- 前提：目标客户端和策略允许 OAuth 请求，已配置有效回调和所需访问范围。
- 结果：客户端取得访问令牌，不应期待 OIDC ID Token。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant C as 客户端
    participant K as Keycloak
    participant A as 业务 API
    U->>C: 请求连接一个外部 API
    C->>B: 创建独立授权事务和 PKCE，申请已配置的 API scope
    B->>K: GET O/auth，response_type=code，不含 openid
    K-->>B: 需要时展示账号验证与授权确认
    U->>B: 确认申请的访问范围
    B->>K: 提交授权选择
    alt 用户拒绝或范围不允许
        K-->>B: 返回受控错误，应用不获得该授权
    else 授权通过
        K-->>B: 重定向应用回调并带 code
        B->>C: 交付回调结果
        C->>K: POST O/token，交换授权码
        K-->>C: 返回访问令牌和适用的刷新凭据，不生成 OIDC 身份结果
        C->>A: 使用目标访问令牌调用 API
        A-->>C: 返回授权范围内的数据
    end
```

## 关键判断与应用处理

即使不请求 OIDC 身份，授权服务器仍可能要求用户登录和同意。
路径中的 `openid-connect` 不能证明本次请求是 OIDC。
若业务需要建立可验证的用户登录，改用 [03 服务端 Web 应用登录：授权码与 PKCE](03-web-code.md) 或 [04 单页应用直接换码](04-spa-pkce.md)。

## 源码与验证

- [AuthorizationEndpointChecker.checkOIDCRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L275) 与 [OAuth2GrantTypeBase.createTokenResponseBuilder()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/OAuth2GrantTypeBase.java#L119) 中的范围判断。
- 参考 [OAuth2OnlyTest.testMissingIDToken()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/OAuth2OnlyTest.java#L99) 和 [OAuth 框架](../standards/rfc-6749.md)。

验收：比较带和不带 openid 的两次授权，检查令牌响应而不是从前端是否出现登录页面推断协议。
