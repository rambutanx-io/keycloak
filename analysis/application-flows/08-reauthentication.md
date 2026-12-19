# 08｜强制重新认证与认证新鲜度

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**敏感操作前需要用户重新证明身份，旧 SSO 是否足够？**

- 入口：`O/auth` + `prompt=login` 或 `max_age`。
- 前提：应用保存待处理业务操作和预期主体，并明确允许的最大认证年龄。
- 结果：得到本次可核实的认证时间或拒绝结果。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>B: 点击查看敏感账单
    B->>W: 请求业务操作
    W->>W: 保存目标、当前用户和新授权事务
    W-->>B: 302 到带重新认证条件的 O/auth
    B->>K: 提交授权参数和当前身份 Cookie
    K->>S: 查原用户会话及认证时间
    alt 强制认证或超过最大年龄
        K-->>B: 要求符合当前流程的主动验证
        U->>B: 提供验证材料
        B->>K: 提交认证结果
    else 会话仍符合 max_age
        K->>K: 在满足其他条件时复用
    end
    K-->>B: 返回本次授权结果
    B->>W: 访问回调
    W->>K: 校验关联后换码
    K-->>W: 返回 ID Token 等结果
    W->>W: 核对主体与 auth_time，仍需检查原操作权限
```

## 关键判断与应用处理

`prompt=login` 主动请求重新认证，`max_age` 按年龄决定是否需要交互。
`auth_time` 与令牌签发时间 `iat` 不同，刷新令牌不等于重新验证用户。
需要更强因素而非更近时间时见 [10 提高认证等级（Step-up）](10-step-up.md)。

## 源码与验证

- [CookieAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/CookieAuthenticator.java#L54) 取得有效的 Cookie 身份后，调用 [OIDCLoginProtocol.requireReauthentication()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L527) 判断能否沿用。
- 参考 [OIDCAdvancedRequestParamsTest.promptLogin()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L251) 和 [OIDCAdvancedRequestParamsTest.testMaxAge1()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L139)。

验收：用同一会话分别在年龄阈值内外请求，比较认证页面与 `auth_time`，不同主体返回时不要延续原敏感操作。
