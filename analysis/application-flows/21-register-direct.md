# 21｜应用直接发起注册

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户在业务应用点击“创建账号”，不先经过登录页**

- 入口：`O/auth?prompt=create` 或 `O/registrations`。
- 前提：OIDC 客户端具备常规授权码配置，Realm 当前允许自助注册或符合邀请规则。
- 结果：进入注册流程并保留原客户端上下文。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>B: 点击创建账号
    B->>W: 请求开始注册
    W->>W: 保存 state、nonce、verifier 和完成后的站内目标
    alt OIDC 直接注册
        W-->>B: 302 到 O/auth，带 prompt=create 和完整授权参数
        B->>K: GET O/auth
    else Keycloak 专用入口
        W-->>B: 302 到 O/registrations 并带客户端、回调及授权参数
        B->>K: GET O/registrations
    end
    K->>K: 校验请求、回调及注册许可
    alt 当前不允许注册
        K-->>B: 返回注册不可用或请求错误
    else 可以注册
        K->>S: 将 Registration Flow 与应用发起状态关联
        K-->>B: 直接返回注册表单
        B->>K: POST 表单到生成的 L/registration
        K->>S: 校验并创建用户，处理后续必需动作
        K-->>B: 按原协议返回授权结果
        B->>W: 访问回调，由应用独立完成换码
    end
```

## 关键判断与应用处理

`prompt=create` 是标准方式，`registrations` 是 Keycloak 专用入口，二者仍需完整授权请求参数。
当前代码进入 `buildRegister` 时会将身份 Cookie 设为过期，不应把注册按钮当成无副作用的登录探测。
两种入口最后都会进入注册表单处理，是否先验证邮箱再设置密码，见 [20 注册表单的服务端时序](20-register-from-login.md)。

## 源码与验证

- [AuthorizationEndpoint.process()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L138) 与 [OIDCLoginProtocolService.registrations()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L160) 汇合在 [AuthorizationEndpoint.buildRegister()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L450)。
- 参考 [OIDCAdvancedRequestParamsTest.promptCreate()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L295)、[OIDCAdvancedRequestParamsTest.promptCreateShouldFailWhenRegistrationsAreDisabled()](../../tests/base/src/test/java/org/keycloak/tests/oidc/OIDCAdvancedRequestParamsTest.java#L301) 和 [AppInitiatedRegistrationTest.ensureLocaleParameterIsPropagatedDuringAppInitiatedRegistration()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedRegistrationTest.java#L30)。

验收：对比开启与关闭注册的 Realm，检查登录语言、客户端和回调上下文，失败时不把用户送往未验证的地址。
