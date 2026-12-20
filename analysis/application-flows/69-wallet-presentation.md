# 69｜出示数字凭证完成登录

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用允许用户用数字钱包证明特定属性或身份**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` → OID4VP 代理入口与 `direct_post`。
- 前提：实验性 OID4VP，配置可信签发方、请求的数据项、客户端标识和本地用户映射。
- 结果：验证方接受钱包出示结果，再继续本域登录。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant L as 钱包
    W-->>B: 应用发起登录，选择钱包提供商
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>通过 kc_idp_hint 选择钱包提供商
    K-->>B: 303 转入所选提供商的代理入口
    B->>K: GET /realms/{realm}/broker/{provider_alias}/login<br/>IdentityBrokerService.performLogin()<br/>关联本次浏览器认证会话
    K-->>B: OID4VPIdentityProvider.performLogin()<br/>展示同设备链接或跨设备二维码
    U->>L: 选择钱包并发起出示
    L->>K: GET /realms/{realm}/broker/{provider_alias}/endpoint/request-object/{state}<br/>OID4VPIdentityProviderEndpoint.requestObject()<br/>按钱包收到的 request_uri 获取请求对象
    K-->>L: 返回本次请求对象，包含查询和响应要求
    L-->>U: 展示需要披露的信息并征求确认
    alt 用户同意
        L->>K: POST /realms/{realm}/broker/{provider_alias}/endpoint<br/>OID4VPIdentityProviderEndpoint.directPost()<br/>提交 direct_post 或 direct_post.jwt 响应
        K->>K: OID4VPIdentityProviderEndpoint.verifyPresentations()<br/>校验后暂存结果，钱包不直接完成浏览器登录
        K-->>L: 同设备时返回继续地址，跨设备时由原页面轮询
        opt 跨设备模式
            B->>K: GET /realms/{realm}/broker/{provider_alias}/endpoint/status<br/>OID4VPIdentityProviderEndpoint.status()<br/>原浏览器带 state 检查进度
            K-->>B: 返回 pending、complete 及适用的后续地址
        end
        B->>K: GET /realms/{realm}/broker/{provider_alias}/endpoint/complete-auth<br/>OID4VPIdentityProviderEndpoint.completeAuth()<br/>原浏览器按返回地址携带 state 和 response_code
        K-->>B: IdentityBrokerService.authenticated()<br/>完成账号关联及后续验证后 302 回应用
        B->>W: GET /callback（应用示例），交付本域登录结果
    else 用户拒绝或请求到期
        K-->>B: 结束或提示重试，不产生成功身份结果
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [IdentityProviderAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/IdentityProviderAuthenticator.java#L51) |
| 4 | `GET /realms/{realm}/broker/{provider_alias}/login` | [IdentityBrokerService.performLogin()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L409) → [OID4VPIdentityProvider.performLogin()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProvider.java#L101) |
| 7 | `GET /realms/{realm}/broker/{provider_alias}/endpoint/request-object/{state}` | [OID4VPIdentityProviderEndpoint.requestObject()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L139) |
| 10 | `POST /realms/{realm}/broker/{provider_alias}/endpoint` | [OID4VPIdentityProviderEndpoint.directPost()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L161) → [OID4VPIdentityProviderEndpoint.verifyPresentations()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L428) |
| 13 | `GET /realms/{realm}/broker/{provider_alias}/endpoint/status` | [OID4VPIdentityProviderEndpoint.status()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L254) |
| 15 | `GET /realms/{realm}/broker/{provider_alias}/endpoint/complete-auth` | [OID4VPIdentityProviderEndpoint.completeAuth()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L288) → [IdentityBrokerService.authenticated()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L722) |

## 关键判断与应用处理

此时 Keycloak 是验证方，不是向钱包签发证件的一方。
请求对象与钱包响应都属于钱包交互，业务应用收到的仍是自己发起的授权结果。
不同设备场景还要协调原浏览器进度，不用钱包提交成功替代业务回调。

## 源码与验证

- [OID4VPIdentityProvider.performLogin()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProvider.java#L101) → [OID4VPIdentityProviderEndpoint.requestObject()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L139) → [OID4VPIdentityProviderEndpoint.directPost()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L161) → [OID4VPIdentityProviderEndpoint.completeAuth()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L288)。
- 参考 [OID4VPCrossDeviceTest.happyFlowCompletesViaStatusPolling()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/presentation/OID4VPCrossDeviceTest.java#L91) 与 [OID4VPDirectPostJwtTest.happyFlowDecryptsPresentationAndContinuesLogin()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/presentation/OID4VPDirectPostJwtTest.java#L84)。

验收：分别验证同设备链接和跨设备二维码，用户拒绝或出示未满足条件时，应用不得自行创建已认证会话。
