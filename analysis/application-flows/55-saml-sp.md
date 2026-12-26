# 55｜SAML SP 发起浏览器单点登录

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**企业应用生成 AuthnRequest，接收 XML 断言并建立本地登录态**

- 入口：`GET / POST /realms/{realm}/protocol/saml`。
- 前提：双方已交换可信元数据并登记实体 ID、ACS、允许的绑定和签名要求。
- 结果：应用的 ACS 验证响应后建立自身会话。

## 背景介绍

不少企业采购、财务或人力系统只接受 SAML 断言，无法把 OIDC 的 ID Token 直接当作自己的登录凭据。
当员工先访问业务系统时，由服务提供方（SP）创建认证请求，可以把登录响应与用户原来要访问的页面对应起来。

## 使用场景

- **直达待审批单据**：主管点击邮件中的报销单链接，报销系统保存原目标并请求 Keycloak 认证，验证响应后恢复该单据，再判断能否审批。
- **接入已有供应商系统**：供应商软件只提供 SAML 登录插件，企业可让它作为 SP 发起请求；如果用户从统一门户的应用图标出发且 SP 允许无先行请求的响应，另看[IdP 发起登录](56-saml-idp.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 3、5、11 | [SAML 2.0 Profiles](../standards/saml-profiles.md) [§4.1](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf#page=14)；[SAML 2.0 Core](../standards/saml-2.md) [§3.4](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf#page=47) | SP 发起 Web Browser SSO，协议消息是 `AuthnRequest` 和带断言的 `Response` |
| 5 | [SAML 2.0 Bindings](../standards/saml-bindings.md) [§3.4](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf#page=15) | 用户浏览器通过 HTTP Redirect 传递 `SAMLRequest` 与可能的 `RelayState` |
| 9 | [KC · 登录表单](../06-browser-flow.md) | IdP 的本地身份验证表单不属于 SAML Binding |
| 12、13 | [SAML 2.0 Bindings](../standards/saml-bindings.md) [§3.5](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf#page=21) | 该示例以表单 POST 将 `SAMLResponse` 交给 SP 的 ACS，不能仅由请求绑定推断响应绑定 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant RP as SAML 应用
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>B: 访问企业应用
    B->>RP: GET /reports（SP 示例），访问受保护页面
    RP->>RP: 生成请求 ID，保存本次返回目标<br/>〔SAML Profiles · SAML Core〕
    RP-->>B: 302 引导浏览器使用 Redirect Binding
    B->>K: GET /realms/{realm}/protocol/saml<br/>SamlService.redirectBinding()<br/>SAMLRequest=AuthnRequest，附 RelayState<br/>〔SAML Core · Profiles · Bindings〕
    K->>K: SamlService.BindingProtocol.loginRequest()<br/>校验 SP、目标、绑定与允许的 ACS
    K->>S: SamlService.newBrowserAuthentication()<br/>进入本域 Browser Flow，检查现有 SSO
    opt 需要身份交互
        K-->>B: 200 登录页，本例采用本地密码验证
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交当前认证步骤，保留 SAML 上下文<br/>〔KC〕
    end
    K->>S: AuthenticationProcessor.attachSession()<br/>挂接用户和客户端会话
    K->>K: SamlProtocol.authenticated()<br/>构造断言并按策略签名或加密<br/>〔SAML Profiles · SAML Core〕
    K-->>B: SamlProtocol.buildAuthenticatedResponse()<br/>200 返回指向登记 ACS 的自动提交表单<br/>〔SAML Bindings〕
    B->>RP: POST {SP 的 ACS 地址}（配置地址）<br/>SAMLResponse 与 RelayState<br/>〔SAML Bindings〕
    alt 请求关联、签名或断言条件不通过
        RP-->>B: 不创建应用会话
    else 验证通过
        RP->>RP: 映射本地用户与权限
        RP-->>B: 设置应用会话并回到站内目标
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 5 | `GET /realms/{realm}/protocol/saml` | [SamlService.redirectBinding()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1023) → [SamlService.BindingProtocol.loginRequest()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L481) |
| 9 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |

图中其他断点：

- 第 7 步：[SamlService.newBrowserAuthentication()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1000)。
- 第 10 步：[AuthenticationProcessor.attachSession()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1159)。
- 第 12 步：[SamlProtocol.buildAuthenticatedResponse()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L624)。

## 关键判断与应用处理

前端可能经 Redirect 或 POST，图中采用 Redirect 请求和 POST 响应。
`RelayState` 用于业务状态关联，不等于可信身份。
SP 应按所选 Profile 验证签名、发行者、目标、受众、时间和请求关联。

## 源码与验证

- [SamlService.redirectBinding()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1023) 或 [SamlService.postBinding()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1038) → [SamlService.loginRequest()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L481) → [SamlProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L488)。
- 参考 [SAMLLoginResponseHandlingTest.testAttributes()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/adapter/servlet/SAMLLoginResponseHandlingTest.java#L139) 与 [绑定方式](../standards/saml-bindings.md)。

验收：同时检查发起请求 ID 和返回关联、NameID、允许的属性及应用会话，失败响应不能创建会话。
