# 06｜跨应用单点登录

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**同一浏览器已登录应用 A，访问 B 时如何免输密码？**

- 入口：应用 B 再发 `GET O/auth`。
- 前提：A、B 位于同一 Realm 的信任范围，浏览器保留有效身份 Cookie，B 允许复用本次认证等级。
- 结果：B 获得自己的授权码和应用会话。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant AS as 应用 A
    participant BS as 应用 B
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>B: 已通过应用 A 登录
    B->>AS: 使用 A 自己的会话访问页面
    AS-->>B: 页面中提供应用 B 链接
    B->>BS: 打开 B，尚无 B 的本地会话
    BS-->>B: 302 到 O/auth，使用 B 的 client_id、回调和新事务
    B->>K: 携带 Keycloak 身份 Cookie 发起 B 的请求
    K->>S: 验证用户会话与 B 所需认证等级
    alt 身份失效或强度不足
        K-->>B: 要求登录或追加验证
        B->>K: 完成验证
    else 可直接复用
        K->>K: 关联现有用户会话，无需密码页
    end
    opt B 还需要独立同意
        K-->>B: 显示 B 请求的范围
        B->>K: 用户同意
    end
    K->>S: 建立或复用 B 的客户端会话
    K-->>B: 返回 B 的授权码
    B->>BS: 访问 B 回调并提交结果
    BS->>K: 使用 B 的凭据和 verifier 换码
    K-->>BS: 为 B 签发令牌
    BS-->>B: 建立 B 的本地会话
```

## 变体：勾选“记住我”后关闭并重新打开浏览器

在 **Realm settings → Login** 开启 Remember Me 后，登录页可以让用户选择是否持久保留登录状态。
需要分别观察身份 Cookie 的有效期和服务端会话的有效期，用户名仍被预填并不等于 SSO 仍可用。

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant S as 用户会话
    U->>B: 在登录表单选择记住我
    B->>K: 提交本次登录表单
    K->>S: 认证成功，按本次选择记录 Remember Me 状态
    K-->>B: 按 Realm 的期限设置身份 Cookie，另保存用户名提示
    Note over U,S: 用户关闭浏览器，之后重新进入另一个应用
    B->>K: 发起新的 OIDC 授权请求，携带浏览器仍保留的 Cookie
    K->>S: 核对用户会话、空闲时间、最长时间与本次认证要求
    alt 身份有效且无需额外交互
        K-->>B: 复用身份，按新应用要求完成授权
    else 已过期、身份 Cookie 不可用或必须重新验证
        K-->>B: 转入正常认证，可按配置预填用户名
        U->>B: 仍须完成本次身份验证
    end
```

[身份 Cookie 写入](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L940) 和[用户名提示写入](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L959) 是两段独立逻辑。
对照 [登录并记住用户](../../tests/base/src/test/java/org/keycloak/tests/forms/LoginTest.java#L612)、[空闲超时](../../tests/base/src/test/java/org/keycloak/tests/forms/LoginTest.java#L981) 与 [最长会话期限](../../tests/base/src/test/java/org/keycloak/tests/forms/LoginTest.java#L1016)。
此功能仍是浏览器登录，不是允许后台代表用户执行任务的 [离线授权](39-offline.md)。

## 关键判断与应用处理

SSO 复用的是 Keycloak 的登录状态，绝不把 A 的访问令牌当成 B 的登录凭据。
B 的回调、PKCE、同意和角色范围仍单独检查。
若要完全禁止显示页面，另看 [07 静默登录与未登录探测](07-silent-login.md)。

## 源码与验证

- [CookieAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/CookieAuthenticator.java#L54) 和 [TokenManager.attachAuthenticationSession()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L530) 负责复用身份并挂接客户端。
- [SSOTest.loginSuccess()](../../tests/base/src/test/java/org/keycloak/tests/forms/SSOTest.java#L101) 验证重复登录，[UserSessionProviderTest.testAuthenticatedClientSessions()](../../tests/base/src/test/java/org/keycloak/tests/model/UserSessionProviderTest.java#L705) 验证同一用户会话下的多个客户端。

验收：比较两个应用的 client_id、授权码、受众与本地会话，核对用户会话和客户端会话是不同层次。
