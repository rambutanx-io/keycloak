# 55｜SAML SP 发起浏览器单点登录

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**企业应用生成 AuthnRequest，接收 XML 断言并建立本地登录态**

- 入口：`GET / POST /realms/{realm}/protocol/saml`。
- 前提：双方已交换可信元数据并登记实体 ID、ACS、允许的绑定和签名要求。
- 结果：应用的 ACS 验证响应后建立自身会话。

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
    RP->>RP: 生成请求 ID，保存本次返回目标
    RP-->>B: 302 引导浏览器使用 Redirect Binding
    B->>K: GET /realms/{realm}/protocol/saml<br/>SamlService.redirectBinding()<br/>SAMLRequest=AuthnRequest，附 RelayState
    K->>K: SamlService.BindingProtocol.loginRequest()<br/>校验 SP、目标、绑定与允许的 ACS
    K->>S: SamlService.newBrowserAuthentication()<br/>进入本域 Browser Flow，检查现有 SSO
    opt 需要身份交互
        K-->>B: 200 登录页，本例采用本地密码验证
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交当前认证步骤，保留 SAML 上下文
    end
    K->>S: AuthenticationProcessor.attachSession()<br/>挂接用户和客户端会话
    K->>K: SamlProtocol.authenticated()<br/>构造断言并按策略签名或加密
    K-->>B: SamlProtocol.buildAuthenticatedResponse()<br/>200 返回指向登记 ACS 的自动提交表单
    B->>RP: POST {SP 的 ACS 地址}（配置地址）<br/>SAMLResponse 与 RelayState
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
