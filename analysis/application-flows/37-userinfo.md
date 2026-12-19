# 37｜读取当前登录用户资料

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用拿到令牌后，需要补充昵称、姓名或邮箱**

- 入口：`GET / POST O/userinfo`，使用访问令牌。
- 前提：应用使用 OIDC 登录并有对应范围，已通过可信发现文档取得 UserInfo 端点。
- 结果：返回获准的用户声明或拒绝。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant K as Keycloak
    participant S as 会话与用户存储
    C->>C: 读取当前 OIDC 会话中的 Access Token
    C->>K: GET O/userinfo，Authorization Bearer
    K->>K: 检查令牌、签名、客户端与适用的持有者约束
    K->>S: 查用户、会话与客户端上下文
    alt 无效令牌或不可用的会话
        K-->>C: 返回认证错误
        C->>C: 按刷新资格决定续期或重新授权
    else 请求有效
        K->>K: 根据范围和 UserInfo 映射器生成声明
        K-->>C: 返回包含 sub 的 JSON 或协商的签名结果
        C->>C: 检查主体一致性，仅使用业务必需字段
    end
```

## 关键判断与应用处理

用访问令牌调用，不使用授权码或 ID Token。
将返回的 `sub` 与本次有效 ID Token 的 `sub` 比较，不能只凭邮箱合并。
可见字段取决于 scope、客户端和 Mapper 配置。

## 源码与验证

- [OIDCLoginProtocolService.issueUserInfo()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L221) → [UserInfoEndpoint.issueUserInfoGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/UserInfoEndpoint.java#L133) → [UserInfoEndpoint.issueUserInfo()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/UserInfoEndpoint.java#L174)。
- 参考 [UserInfoTest.testSuccess_getMethod_header()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oidc/UserInfoTest.java#L176) 和 [UserInfoTest.testSuccess_postMethod_header()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oidc/UserInfoTest.java#L186)。

验收：以相同用户对照请求 `openid` 和 `openid email` 时的实际返回，未获准的字段不应被业务应用假定存在。
