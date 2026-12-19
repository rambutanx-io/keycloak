# 70｜受权应用获取上游身份提供方令牌

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用在企业登录后还需要调用上游提供商自己的 API**

- 入口：`POST R/broker/{alias}/token`，V2。
- 前提：V2 默认关闭，仅适用于获准的机密客户端，IdP 已配置相应令牌存储且用户有关联身份。
- 结果：取得经过授权的上游访问材料，或明确拒绝。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    participant I as 上游 IdP
    U->>W: 请求使用已关联的企业服务
    W->>K: POST Broker token，客户端认证和本域用户访问令牌
    K->>K: 核对调用方、令牌受众及允许的 IdP 别名
    K->>S: 查询用户链接与获准保存的上游材料
    alt 无权限或无可用记录
        K-->>W: 拒绝或提示需重新授权
        W-->>U: 可引导用户按正规流程重新关联
    else 存在可用授权
        opt 上游令牌需刷新且配置允许
            K->>I: 通过上游协议请求刷新
            I-->>K: 返回更新结果
        end
        K-->>W: 校验通过后交付允许使用的上游令牌
        W->>I: 请求上游业务 API
        I-->>W: 按上游权限返回数据
        W-->>U: 仅显示业务结果
    end
```

## 关键判断与应用处理

本域 Access Token 不能自动调用上游，获取外部令牌也不等于标准 Token Exchange。
V1 的旧 GET 接口已弃用，客户端授权、存储方式和令牌有效期见 [版本对照](../../docs/guides/securing-apps/identity-brokering.adoc)。
上游凭据只交给有合法用途的受信后端，不回显给浏览器。

## 源码与验证

- [IdentityBrokerService.retrieveTokenV2()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L505) 与旧 [IdentityBrokerService.retrieveTokenV1()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L498)。
- 参考 [IdentityProviderStoreTokenV2Test.testClientPoliciesWithIDPCondition()](../../tests/base/src/test/java/org/keycloak/tests/broker/IdentityProviderStoreTokenV2Test.java#L121) 和 [OAuth2IdentityProviderStoreTokenV2Test.testRefreshTransientFailurePreservesStoredToken()](../../tests/base/src/test/java/org/keycloak/tests/broker/OAuth2IdentityProviderStoreTokenV2Test.java#L143)。

验收：验证存储未启用、上游未关联、客户端未获准和成功读取四种情况，确保应用不记录完整凭据。
