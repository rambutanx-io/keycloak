# 62｜推送授权请求与签名请求对象（PAR / JAR）

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用希望提前提交授权参数或保护请求内容，浏览器只携带引用**

- 入口：`POST O/ext/par/request`，再访问 `O/auth`。
- 前提：启用 PAR 或适用的 Request Object 策略，客户端按要求认证，JAR 使用已登记的验证材料。
- 结果：引用还原为授权事务，后续仍按响应类型完成。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant W as 应用后端
    participant B as 浏览器
    participant K as Keycloak
    participant O as 一次性数据存储
    participant S as 会话与用户存储
    W->>W: 生成 state、nonce、PKCE 和业务授权参数
    opt 使用 JAR
        W->>W: 按客户端策略生成受保护的 Request Object
    end
    W->>K: POST O/ext/par/request，认证并推送参数
    K->>K: 校验客户端与推送内容
    K->>O: 暂存推送的授权请求
    K-->>W: 返回 request_uri 与 expires_in
    W-->>B: 302 到 O/auth，携带 client_id 与引用
    B->>K: 请求授权
    K->>O: 检查引用有效性和客户端关联
    alt 引用不可接受
        K-->>B: 停止本次授权，使用允许的错误处理路径
    else 引用有效
        K->>S: 建立用于浏览器后续交互的认证会话
        K-->>B: 认证和同意页面
        B->>K: 提交所需操作
        K->>O: 完成授权时消费引用
        K-->>B: 重定向并返回 code
        B->>W: 应用回调，后端继续标准换码
    end
```

## 关键判断与应用处理

PAR 和 JAR 可以单独使用，`request_uri` 也可能是允许的外部请求对象地址。
本图展示 PAR 携带可选的 JAR，非 PAR 的 `request` 可直接由授权端点解析。
推送引用有效期、认证时长与授权码有效期互不等价。

## 源码与验证

- [ParEndpoint.request()](../../services/src/main/java/org/keycloak/protocol/oidc/par/endpoints/ParEndpoint.java#L91) → [AuthzEndpointParParser.parseRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/par/endpoints/request/AuthzEndpointParParser.java#L85) → [OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)，JAR 解析看 [AuthzEndpointRequestObjectParser](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/request/AuthzEndpointRequestObjectParser.java#L44)。
- [ParTest.requestUriLifetimeDoesNotLimitAuthenticationSessionLength()](../../tests/base/src/test/java/org/keycloak/tests/oauth/par/ParTest.java#L132) 和 [OIDCAdvancedRequestParamsTest.requestObjectRequiredProvidedInRequestParam()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L393)。

验收：对照引用所属客户端、过期、允许的重启行为和授权完成后的一次性消费，区分取出引用与最终消费。
