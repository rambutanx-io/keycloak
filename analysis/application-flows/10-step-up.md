# 10｜提高认证等级（Step-up）

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**日常登录后发起付款，应用要求本次达到更高认证等级**

- 入口：`O/auth` + `acr_values` 或 `claims` 中的 `acr`。
- 前提：Realm 已配置认证等级与流程条件，客户端与资源方对 `acr` 的含义达成约定。
- 结果：取得满足业务门槛的身份结果，或暂停原操作。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    participant F as 认证器
    U->>B: 选择需要更高认证等级的操作
    B->>W: 请求执行
    W-->>B: 保存操作与关联值，跳转带 acr 要求的授权请求
    B->>K: GET O/auth，携带现有 SSO Cookie
    K->>S: 读取已达等级及各自有效期
    alt 现有认证满足本次要求
        K->>K: 沿用仍有效的验证结果
    else 需要升级且允许交互
        K-->>B: 要求额外因素
        B->>F: 触发一次认证器交互
        F-->>B: 返回本次证明
        B->>K: 提交并由服务端检查
    end
    alt 达到所要求的等级
        K-->>B: 回调授权码
        B->>W: 交付授权响应
        W->>K: 兑换并验证令牌
        K-->>W: 返回含实际认证上下文的身份结果
        W->>W: 再核对主体、acr、操作权限和业务状态
    else 必需等级未满足或必须交互
        K-->>B: 返回协议错误或停止当前流程
        B->>W: 不继续敏感操作
    end
```

## 关键判断与应用处理

`acr_values` 是请求偏好，不是成功证明，应用必须核对已验证令牌中的实际等级。
`amr` 描述验证方式，不能直接代替等级。
只需最近登录时间时看 [08 强制重新认证与认证新鲜度](08-reauthentication.md)。

## 源码与验证

- [AuthorizationEndpoint.updateAuthenticationSession()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L356) 保存认证要求，[CookieAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/CookieAuthenticator.java#L54) 判断是否继续验证。
- [LevelOfAssuranceEssentialAcrTest.essentialAcrNotReachedWithSsoAndPromptNoneFails()](../../tests/base/src/test/java/org/keycloak/tests/forms/LevelOfAssuranceEssentialAcrTest.java#L166) 与 [AuthenticationMethodReferenceTest.testAmrStepUp()](../../tests/base/src/test/java/org/keycloak/tests/oidc/AuthenticationMethodReferenceTest.java#L229)。

验收：以仅密码的会话分别请求普通访问与高级操作，再验证无法交互时的错误处理，绝不能在等级不足时执行付款。
