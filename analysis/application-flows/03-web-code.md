# 03｜服务端 Web 应用登录：授权码与 PKCE

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户点击订单系统的“登录”，由后端换码并建立应用会话**

- 入口：`GET O/auth`，`response_type=code`。
- 前提：机密客户端启用 Standard Flow，已登记精确回调 URI，后端可安全保存客户端凭据。
- 结果：应用获得经过验证的用户身份并建立本地会话。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>B: 访问受保护的订单页
    B->>W: GET /orders
    W->>W: 保存原目标、state、nonce 和 PKCE verifier
    W-->>B: 302 到 O/auth，包含 client_id、redirect_uri、scope=openid 和 S256 challenge
    B->>K: 发起授权请求
    K->>K: 核对 Realm、客户端、回调、范围和响应类型
    K->>S: 创建根认证会话与本次 tab 的子会话
    K-->>B: 返回登录页和本次表单 action
    U->>B: 在 Keycloak 页面输入凭据
    B->>K: POST L/authenticate，携带执行项与认证上下文
    K->>S: 查找用户并委托凭据验证
    alt 凭据无效
        K-->>B: 返回重试或错误页，不发授权码
    else 身份通过
        opt 需要额外验证或同意
            K-->>B: 展示所需操作
            B->>K: 完成额外步骤
        end
        K->>S: 挂接用户及客户端会话，保存一次性授权码数据
        K-->>B: 302 到已登记的应用回调，携带 code、state、iss
        B->>W: GET /callback，传递授权响应
        W->>W: 核对请求关联、发行者与错误字段
        W->>K: POST O/token，授权码、相同回调、verifier 和客户端认证
        K->>S: 消费授权码，核对客户端、会话和授权范围
        alt 换码失败
            K-->>W: 令牌端点错误
            W-->>B: 清理本次事务，不建立应用会话
        else 换码成功
            K-->>W: Access Token、ID Token 和可选 Refresh Token
            W->>W: 用可信配置验证 ID Token，建立本地会话
            W-->>B: 设置应用会话 Cookie 并重定向到已验证的原页面
            B->>W: 使用应用会话重新请求订单页
            W-->>B: 返回授权范围内的页面
        end
    end
```

## 服务端时序：浏览器拿到 code 时，哪些状态已经存在？

第一张图中的 `Keycloak` 在下面拆为认证编排、OIDC 协议、一次性数据存储与令牌端点。
图中展示已通过 Browser Flow 的授权码路径，`POST O/token` 是应用后端发起的另一次 HTTP 请求，不共享浏览器请求的 `KeycloakSession`。

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant F as 认证编排
    participant P as OIDCLoginProtocol
    participant S as 会话与一次性数据
    participant W as 应用后端
    participant T as 令牌端点
    B->>F: POST L/authenticate，最终认证步骤完成
    F->>F: authenticationComplete 计算有效范围与下一个动作
    opt 仍有必需操作或同意
        F-->>B: 先转入对应页面，不生成授权码
        B->>F: 提交并通过所需动作
    end
    F->>S: attachSession 创建或复用用户会话，挂接客户端会话
    S-->>F: ClientSessionContext
    F->>P: redirectAfterSuccessfulFlow 交给 authenticated
    P->>S: persistCode 保存期限、回调、scope、nonce 与 PKCE 数据
    P-->>B: 回调已登记地址，携带 code
    B->>W: 交给原授权事务的回调处理器
    W->>T: POST O/token，grant_type=authorization_code
    T->>T: 选择 Grant，检查客户端、参数与适用的证明
    T->>S: parseCode 定位关联会话，取出并移除一次性数据
    alt 无法使用该授权码
        T-->>W: invalid_grant，不建立新的应用会话
    else 存在可用的关联数据
        T->>T: 检查用户、客户端、回调、会话时间和 PKCE
        T->>S: 恢复有效范围并复核所需同意
        alt 任一后置条件不成立
            T-->>W: 返回对应错误，不保证原 code 可再次使用
        else 允许签发
            T->>T: 生成访问令牌，按配置添加刷新令牌和 ID Token
            T-->>W: 返回令牌响应，禁止缓存
        end
    end
```

| 调试时停在哪里 | 希望看到什么 |
| --- | --- |
| [AuthenticationProcessor.authenticationComplete()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1281) | 用户已确定，但接下来可能是动作页而非授权回调 |
| [AuthenticationProcessor.attachSession()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1159) | 用户会话与客户端会话如何关联，已有 SSO 与首次登录的路径在哪里汇合 |
| [OAuth2CodeParser.persistCode()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2CodeParser.java#L49) 与 [一次性读取](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2CodeParser.java#L98) | 换码时读取会移除一次性数据，不是可无限重试的普通查询 |
| [令牌响应构造](../../services/src/main/java/org/keycloak/protocol/oidc/grants/OAuth2GrantTypeBase.java#L119) | `useRefreshToken()` 与 `TokenUtil.isOIDCRequest()` 分别决定是否追加刷新令牌和身份令牌 |

如果后端在换码后超时，不能因为没有收到响应就认定服务端尚未消费授权码。
应用应结束不确定的事务，必要时发起新的授权请求，不要在多个请求线程同时尝试兑换同一个 `code`。

## 关键判断与应用处理

密码只提交给身份提供方，不经过业务后端。
`state` 关联发起请求与回调，`nonce` 关联 ID Token，PKCE 关联授权请求与换码请求，三者不能互换。
Keycloak SSO Cookie 与订单应用自己的会话 Cookie 由各自的服务管理，作用范围和生命周期可以不同。

## 源码与验证

- [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) → [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationComplete()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1281)。
- [OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77)，参考 [AuthorizationCodeTest.authorizationCodeExchange()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L587) 与 [PkceEnforcedClientTest.codeFromAuthorizationEndpointIsExchangedWithCodeVerifier()](../../tests/base/src/test/java/org/keycloak/tests/oidc/PkceEnforcedClientTest.java#L78)。

验收：在测试中区分授权回调成功、换码成功、应用会话成功三个结果，并核对 `LOGIN` 和 `CODE_TO_TOKEN` 两类事件。
