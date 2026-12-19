# 55｜SAML SP 发起浏览器单点登录

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**企业应用生成 AuthnRequest，接收 XML 断言并建立本地登录态**

- 入口：`GET / POST R/protocol/saml`。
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
    B->>RP: 请求受保护页面
    RP->>RP: 生成请求 ID，保存本次返回目标
    RP-->>B: 跳转 IdP，携带 SAMLRequest 与 RelayState
    B->>K: GET R/protocol/saml
    K->>K: 解析并按客户端配置检查请求及 ACS
    K->>S: 创建认证进度，检查现有 SSO
    opt 需要身份交互
        K-->>B: 登录或额外认证页面
        B->>K: 完成 IdP 的认证流程
    end
    K->>S: 挂接用户和客户端会话
    K->>K: 构造 Response、Assertion 与属性，并按策略签名或加密
    K-->>B: 返回指向登记 ACS 的自动 POST 表单
    B->>RP: POST SAMLResponse 和 RelayState
    alt 请求关联、签名或断言条件不通过
        RP-->>B: 不创建应用会话
    else 验证通过
        RP->>RP: 映射本地用户与权限
        RP-->>B: 设置应用会话并回到站内目标
    end
```

## 关键判断与应用处理

前端可能经 Redirect 或 POST，图中采用 Redirect 请求和 POST 响应。
`RelayState` 用于业务状态关联，不等于可信身份。
SP 应按所选 Profile 验证签名、发行者、目标、受众、时间和请求关联。

## 源码与验证

- [SamlService.redirectBinding()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1023) 或 [SamlService.postBinding()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L1038) → [SamlService.loginRequest()](../../services/src/main/java/org/keycloak/protocol/saml/SamlService.java#L481) → [SamlProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/saml/SamlProtocol.java#L488)。
- 参考 [SAMLLoginResponseHandlingTest.testAttributes()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/adapter/servlet/SAMLLoginResponseHandlingTest.java#L139) 与 [绑定方式](../standards/saml-bindings.md)。

验收：同时检查发起请求 ID 和返回关联、NameID、允许的属性及应用会话，失败响应不能创建会话。
