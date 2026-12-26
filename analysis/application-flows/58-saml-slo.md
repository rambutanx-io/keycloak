# 58｜SAML 应用发起单点注销

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**企业应用退出时希望其他参与同一登录的服务也退出**

- 入口：`/realms/{realm}/protocol/saml`，消息为 `LogoutRequest`。
- 前提：SP 和 IdP 配置了注销地址、绑定、签名及会话关联，双方保留必要的 NameID 或 SessionIndex。
- 结果：处理会话注销并返回 SAML LogoutResponse。

## 背景介绍

员工通过同一个身份提供方进入多个 SAML 应用后，各应用仍然各自维护登录会话。
若退出操作需要通知其他参与方，发起应用、Keycloak 和接收应用都要能识别本次注销对应的身份与会话。

## 使用场景

- **从财务系统统一退出**：员工在财务应用点击“退出全部系统”，该应用发出注销请求，其他参与本次登录且支持单点注销的应用收到通知后分别清理会话。
- **多应用退出验收**：用户已经回到退出页但培训系统仍能使用时，分别核对通知是否到达、目标会话是否匹配以及本地会话是否清除；OIDC 系统的通知方式见[后通道注销](45-backchannel-logout.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 5、6、12、15 | [SAML 2.0 Profiles](../standards/saml-profiles.md) [§4.4](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf#page=32)；[SAML 2.0 Core](../standards/saml-2.md) [§3.7](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf#page=59) | 区分注销发起方、其他参与方及 `LogoutRequest`、`LogoutResponse` 的方向 |
| 5 | [SAML 2.0 Bindings](../standards/saml-bindings.md) [§3.4](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf#page=15) | GET 分支使用 HTTP Redirect Binding 传递请求 |
| 6、10、12、15 | [SAML 2.0 Bindings](../standards/saml-bindings.md) [§3.5](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf#page=21) | POST 分支以表单运送注销消息，不是 ECP 的 SOAP 请求 |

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
    B->>RP: POST /signout（SP 示例），请求注销本地会话
    RP->>RP: 保存协议关联并构造 LogoutRequest
    RP-->>B: 按绑定生成跳转地址或自动提交表单
    alt Redirect Binding
        B->>K: GET /realms/{realm}/protocol/saml<br/>SamlService.redirectBinding()<br/>查询参数 SAMLRequest 携带 LogoutRequest<br/>〔SAML Core · Profiles · Bindings〕
    else POST Binding
        B->>K: POST /realms/{realm}/protocol/saml<br/>SamlService.postBinding()<br/>表单中的 SAMLRequest 携带 LogoutRequest<br/>〔SAML Core · Profiles · Bindings〕
    end
    K->>K: SamlService.BindingProtocol.handleSamlRequest()<br/>核对发送方、请求目标与适用签名策略
    K->>S: SamlService.BindingProtocol.logoutRequest()<br/>按身份和会话线索定位参与方
    opt 有其他需通知的服务，示意前通道
        K-->>B: SamlProtocol.frontchannelLogout()<br/>本例使用 POST Binding 转发注销请求
        B->>R: POST {其他 SP 的 SLO 地址}（配置地址）<br/>表单携带 LogoutRequest<br/>〔SAML Bindings〕
        R-->>B: 清理本地关联并回复 LogoutResponse
        B->>K: POST /realms/{realm}/protocol/saml<br/>SamlService.postBinding()<br/>表单中 SAMLResponse 为 LogoutResponse<br/>〔SAML Core · Profiles · Bindings〕
    end
    K->>S: AuthenticationManager.browserLogout()<br/>继续处理参与注销的客户端与本域会话
    K-->>B: SamlProtocol.finishBrowserLogout()<br/>按发起 SP 的绑定构造 LogoutResponse
    B->>RP: POST {发起 SP 的 SLO 地址}（POST 示例）<br/>交付最终 SAMLResponse<br/>〔SAML Core · Profiles · Bindings〕
    RP-->>B: 核对请求关联与状态后显示退出页
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 5 | `GET /realms/{realm}/protocol/saml` | [SamlService.redirectBinding()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1023) → [SamlService.BindingProtocol.logoutRequest()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L637) |
| 6 | `POST /realms/{realm}/protocol/saml` | [SamlService.postBinding()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1038) → [SamlService.BindingProtocol.logoutRequest()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L637) |
| 12 | `POST /realms/{realm}/protocol/saml` | [SamlService.postBinding()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1038) → [SamlService.BindingProtocol.handleSamlResponse()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L226) |

图中其他断点：

- 第 7 步：[SamlService.BindingProtocol.handleSamlRequest()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L315)。
- 第 9 步：[SamlProtocol.frontchannelLogout()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L714)。
- 第 13 步：[AuthenticationManager.browserLogout()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L781)。

## 关键判断与应用处理

与 OIDC 的 `id_token_hint`、`logout_token` 不是同一套消息。
发起 SP、身份提供方和其他参与应用各自持有独立状态。
前通道可能被浏览器中断，需记录未完成通知。

## 源码与验证

- [SamlService.logoutRequest()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L637) → [SamlSessionUtils.getClientSession()](../../services/src/main/java/org/keycloak/protocol/saml/SamlSessionUtils.java#L50) → [SamlProtocol.finishBrowserLogout()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L756)。
- 参考 [SAMLLogoutAdapterTest.employeeGlobalLogoutTest()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/adapter/servlet/SAMLLogoutAdapterTest.java#L112) 和 [SamlProtocol.buildLogoutResponse()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L811)。

验收：用两个已登录应用验证发起方退出、接收方清理和最终响应三件事，不能只确认一个页面跳转成功。
