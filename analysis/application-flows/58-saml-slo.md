# 58｜SAML 应用发起单点注销

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**企业应用退出时希望其他参与同一登录的服务也退出**

- 入口：`R/protocol/saml`，消息为 `LogoutRequest`。
- 前提：SP 和 IdP 配置了注销地址、绑定、签名及会话关联，双方保留必要的 NameID 或 SessionIndex。
- 结果：处理会话注销并返回 SAML LogoutResponse。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant RP as SAML 应用
    participant K as Keycloak
    participant S as 会话与用户存储
    participant R as 下游应用
    U->>B: 点击 SAML 应用退出
    B->>RP: 请求注销本地会话
    RP->>RP: 保存协议关联并构造 LogoutRequest
    RP-->>B: 转发请求到 IdP 注销服务
    B->>K: GET 或 POST R/protocol/saml
    K->>K: 校验发送方、目标和消息要求
    K->>S: 按会话上下文定位参与的客户端
    opt 有其他需通知的服务，示意前通道
        K-->>B: 转发给其他参与应用的注销请求
        B->>R: 交付 LogoutRequest
        R-->>B: 清理本地关联并回复 LogoutResponse
        B->>K: 将响应送回 IdP
    end
    K->>S: 完成本域会话处理并汇总通知状态
    K-->>B: 返回指向发起 SP 的 LogoutResponse
    B->>RP: 交付注销结果
    RP-->>B: 核对请求关联与状态后显示退出页
```

## 关键判断与应用处理

与 OIDC 的 `id_token_hint`、`logout_token` 不是同一套消息。
发起 SP、身份提供方和其他参与应用各自持有独立状态。
前通道可能被浏览器中断，需记录未完成通知。

## 源码与验证

- [SamlService.logoutRequest()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L637) → [SamlSessionUtils.getClientSession()](../../services/src/main/java/org/keycloak/protocol/saml/SamlSessionUtils.java#L50) → [SamlProtocol.finishBrowserLogout()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L756)。
- 参考 [SAMLLogoutAdapterTest.employeeGlobalLogoutTest()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/adapter/servlet/SAMLLogoutAdapterTest.java#L112) 和 [SamlProtocol.buildLogoutResponse()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L811)。

验收：用两个已登录应用验证发起方退出、接收方清理和最终响应三件事，不能只确认一个页面跳转成功。
