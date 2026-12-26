# 79｜安装应用的带外回调兼容页

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**维护历史 OOB 客户端时，为什么浏览器只显示结果而没有自动唤起应用？**

- 入口：安装应用历史 URI 对应的 `/realms/{realm}/protocol/openid-connect/oauth/oob`。
- 前提：仅说明历史兼容代码，现代安装应用使用 [05 移动端与桌面应用登录](05-native-pkce.md) 的应用链接或受支持的 loopback 与 PKCE。
- 结果：浏览器显示兼容结果，未自动建立原生应用会话。

## 背景介绍

部分早期安装程序无法把浏览器中的授权结果自动交回原进程，因此使用带外回调（OOB）兼容页显示结果。
这里保留该流程是为了识别存量客户端和制定迁移计划，不是给新程序设计登录入口。

## 使用场景

- **排查旧安装工具**：用户看到浏览器已经显示成功页，但桌面工具仍在等待，维护人员应区分页面展示结果与客户端完成换码，排障记录中不要收集授权码。
- **淘汰历史回调**：能够接收系统回调的桌面工具迁往[原生应用授权码流程](05-native-pkce.md)，实际运行在远程主机上的交互式 CLI 则评估[设备码授权](47-device-code.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、7 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.1](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.1)、[§4.1.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2) | 原请求和授权码仍沿用 OAuth 授权码语义，但 RFC 没有规定这个结果页 |
| 6、8、9、10 | [KC · 带外兼容页](../../docs/guides/securing-apps/partials/oidc/recommendations.adoc#L34) | 旧的安装应用标识和 `/oauth/oob` 页面是 Keycloak 的兼容行为，不能当成设备码授权 |
| 9 | 对照：[RFC 8252 · 原生应用最佳实践](../standards/rfc-8252.md) [§7](https://www.rfc-editor.org/rfc/rfc8252.html#section-7) | 新的原生应用应选用合适的平台回调，RFC 8252 没有规定这种带外展示页 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant N as 原生应用
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant U as 用户
    N->>B: 历史客户端启动安装应用授权流程
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>使用登记的带外回调标识<br/>〔RFC 6749〕
    K->>K: AuthorizationEndpointChecker.checkRedirectUri()<br/>核对回调与客户端策略
    K-->>B: 返回认证交互
    U->>B: 完成或拒绝登录
    B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交本次认证表单<br/>〔KC〕
    alt 授权成功且允许该兼容目标
        K->>S: OAuth2CodeParser.persistCode()<br/>保存一次性授权码数据<br/>〔RFC 6749〕
        K-->>B: OIDCLoginProtocol.authenticated()<br/>重定向至兼容结果页<br/>〔KC〕
        B->>K: GET /realms/{realm}/protocol/openid-connect/oauth/oob<br/>OIDCLoginProtocolService.installedAppUrnCallback()<br/>访问协议生成的结果地址<br/>〔KC〕
        K-->>B: 由 code.ftl 展示结果，不自动建立应用会话<br/>〔KC〕
    else 授权出错
        K-->>B: 本地错误页或兼容错误结果
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpointChecker.checkRedirectUri()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L148) |
| 6 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |
| 9 | `GET /realms/{realm}/protocol/openid-connect/oauth/oob` | [OIDCLoginProtocolService.installedAppUrnCallback()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L237) |

图中其他断点：

- 第 7 步：[OAuth2CodeParser.persistCode()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2CodeParser.java#L49)。

## 关键判断与应用处理

OOB 结果页和设备授权中供用户确认的 user_code 是不同内容。
页面显示授权结果不能证明客户端已经换码成功。
不把授权码复制到工单、命令日志或外部网页。

## 源码与验证

- [OIDCLoginProtocolService.installedAppUrnCallback()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L237) 与 [OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。
- 对照 [AuthorizationCodeTest.authorizationRequestInstalledApp()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L137) 和 [AuthorizationCodeTest.authorizationRequestInstalledAppErrors()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L151)。

验收：结合仓库的成功和错误页测试识别历史使用者，迁移时单独验证浏览器回到正确的原生应用。
