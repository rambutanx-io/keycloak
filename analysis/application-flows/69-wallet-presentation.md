# 69｜出示数字凭证完成登录

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用允许用户用数字钱包证明特定属性或身份**

- 入口：`O/auth` → OID4VP 代理入口与 `direct_post`。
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
    B->>K: 开始代理登录
    K-->>B: 提供钱包链接或二维码与当前事务
    U->>L: 选择钱包并发起出示
    L->>K: GET R/broker/{alias}/endpoint/request-object/{state}
    K-->>L: 返回本次请求对象，包含查询和响应要求
    L-->>U: 展示需要披露的信息并征求确认
    alt 用户同意
        L->>K: POST R/broker/{alias}/endpoint，提交相应呈现结果
        K->>K: 按模式解密并验证签发者、请求关联和凭证证明
        K-->>L: 返回与交互模式匹配的响应
        opt 跨设备模式
            B->>K: 查询当前代理事务的 status
            K-->>B: 提示可以继续或仍在等待
        end
        B->>K: 通过协议提供的完成入口继续登录
        K-->>B: 通过账号关联和后续检查后回调应用
        B->>W: 交付本域登录结果
    else 用户拒绝或请求到期
        K-->>B: 结束或提示重试，不产生成功身份结果
    end
```

## 关键判断与应用处理

此时 Keycloak 是验证方，不是向钱包签发证件的一方。
请求对象与钱包响应都属于钱包交互，业务应用收到的仍是自己发起的授权结果。
不同设备场景还要协调原浏览器进度，不用钱包提交成功替代业务回调。

## 源码与验证

- [OID4VPIdentityProvider.performLogin()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProvider.java#L101) → [OID4VPIdentityProviderEndpoint.requestObject()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L139) → [OID4VPIdentityProviderEndpoint.directPost()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L161) → [OID4VPIdentityProviderEndpoint.completeAuth()](../../services/src/main/java/org/keycloak/broker/oid4vp/OID4VPIdentityProviderEndpoint.java#L288)。
- 参考 [OID4VPCrossDeviceTest.happyFlowCompletesViaStatusPolling()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/presentation/OID4VPCrossDeviceTest.java#L91) 与 [OID4VPDirectPostJwtTest.happyFlowDecryptsPresentationAndContinuesLogin()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/presentation/OID4VPDirectPostJwtTest.java#L84)。

验收：分别验证同设备链接和跨设备二维码，用户拒绝或出示未满足条件时，应用不得自行创建已认证会话。
