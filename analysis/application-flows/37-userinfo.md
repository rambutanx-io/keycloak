# 37｜读取当前登录用户资料

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用拿到令牌后，需要补充昵称、姓名或邮箱**

- 入口：`GET / POST /realms/{realm}/protocol/openid-connect/userinfo`，使用访问令牌。
- 前提：应用使用 OIDC 登录并有对应范围，已通过可信发现文档取得 UserInfo 端点。
- 结果：返回获准的用户声明或拒绝。

## 背景介绍

应用首次登录时可能只拿到识别用户所需的最少声明，而个人首页还想显示昵称或联系邮箱。
如果用户授予的范围和客户端映射允许，可以用当前用户的访问令牌读取 UserInfo，不需要给应用开放管理端的用户查询权限。

## 使用场景

- **补全个人首页**：知识库登录后按需显示作者姓名和头像，缺少非必需字段时使用默认展示，不要求用户为了看文章重新注册。
- **资料变更后重新展示**：用户在[统一资料页](28-profile-email.md)完成修改后，应用重新请求可见声明并核对主体，防止另一个登录会话的资料覆盖当前档案。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、3 | [OIDC Core 1.0](../standards/oidc-core.md) [§5.3.1](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.5.3.1)；[RFC 6750 · Bearer](../standards/rfc-6750.md) [§2.1](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1) | OIDC 定义 UserInfo 的 GET 与 POST；本例可用 Authorization 头传递访问令牌 |
| 6、9、10 | [OIDC Core 1.0](../standards/oidc-core.md) [§5.3.2](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.5.3.2)、[§5.3.3](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.5.3.3)、[§5.3.4](https://openid.net/specs/openid-connect-core-1_0.html#rfc.section.5.3.4) | 处理成功、错误及主体一致性；不能用返回的邮箱代替 `sub` 核对 |
| 8 | [KC · 用户资料规则](../../docs/guides/server-admin/partials/managing-users/user-profile.adoc) | 哪些属性最终写入声明取决于有效范围与协议映射器 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant K as Keycloak
    participant S as 会话与用户存储
    C->>C: 读取当前 OIDC 会话中的 Access Token
    alt 使用 GET
        C->>K: GET /realms/{realm}/protocol/openid-connect/userinfo<br/>UserInfoEndpoint.issueUserInfoGet()<br/>Authorization: Bearer<br/>〔OIDC Core · RFC 6750〕
    else 使用 POST
        C->>K: POST /realms/{realm}/protocol/openid-connect/userinfo<br/>UserInfoEndpoint.issueUserInfoPost()<br/>使用同一受信端点，按协议提交令牌<br/>〔OIDC Core · RFC 6750〕
    end
    K->>K: UserInfoEndpoint.issueUserInfo()<br/>检查令牌、客户端与适用的持有者约束
    K->>S: 查用户、会话与客户端上下文
    alt 无效令牌或不可用的会话
        K-->>C: 返回认证错误<br/>〔OIDC Core〕
        C->>C: 按刷新资格决定续期或重新授权
    else 请求有效
        K->>K: TokenManager.transformUserInfoAccessToken()<br/>按范围和映射器转换 UserInfo 声明<br/>〔KC〕
        K-->>C: 返回包含 sub 的 JSON 或协商的签名结果<br/>〔OIDC Core〕
        C->>C: 检查主体一致性，仅使用业务必需字段<br/>〔OIDC Core〕
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/protocol/openid-connect/userinfo` | [UserInfoEndpoint.issueUserInfoGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/UserInfoEndpoint.java#L133) → [UserInfoEndpoint.issueUserInfo()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/UserInfoEndpoint.java#L174) |
| 3 | `POST /realms/{realm}/protocol/openid-connect/userinfo` | [UserInfoEndpoint.issueUserInfoPost()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/UserInfoEndpoint.java#L146) → [UserInfoEndpoint.issueUserInfo()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/UserInfoEndpoint.java#L174) |

图中其他断点：

- 第 8 步：[TokenManager.transformUserInfoAccessToken()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L967)。

## 关键判断与应用处理

用访问令牌调用，不使用授权码或 ID Token。
将返回的 `sub` 与本次有效 ID Token 的 `sub` 比较，不能只凭邮箱合并。
可见字段取决于 scope、客户端和 Mapper 配置。

## 源码与验证

- [OIDCLoginProtocolService.issueUserInfo()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L221) → [UserInfoEndpoint.issueUserInfoGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/UserInfoEndpoint.java#L133) → [UserInfoEndpoint.issueUserInfo()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/UserInfoEndpoint.java#L174)。
- 参考 [UserInfoTest.testSuccess_getMethod_header()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oidc/UserInfoTest.java#L176) 和 [UserInfoTest.testSuccess_postMethod_header()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oidc/UserInfoTest.java#L186)。

验收：以相同用户对照请求 `openid` 和 `openid email` 时的实际返回，未获准的字段不应被业务应用假定存在。
