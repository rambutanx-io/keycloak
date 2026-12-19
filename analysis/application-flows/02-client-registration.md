# 02｜动态注册客户端

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**新接入的应用尚无 client_id，怎样在允许的策略下登记自身？**

- 入口：`POST R/clients-registrations/openid-connect`。
- 前提：服务端允许对应的动态注册方式，并已明确应用类型、回调地址和认证方法。
- 结果：得到客户端标识和获准返回的注册管理信息。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant K as Keycloak
    participant S as 会话与用户存储
    C->>K: 从发现文档读取 registration_endpoint
    K-->>C: 返回本域注册端点
    C->>K: POST 注册元数据与策略要求的注册凭据
    K->>K: 核对调用权限、回调、授权方式及注册策略
    alt 不符合策略
        K-->>C: 返回注册错误，不进入用户登录
    else 允许注册
        K->>S: 保存客户端及协议设置
        S-->>K: 返回内部模型和 client_id
        K-->>C: 201，返回获准的客户端元数据
        opt 允许后续注册管理
            C->>K: 使用注册管理凭据访问 registration_client_uri
            K-->>C: 返回当前客户端登记信息
        end
    end
```

## 关键判断与应用处理

这是应用注册，不是个人注册，个人入口看 [20 从登录页进入自助注册](20-register-from-login.md) 或 [21 应用直接发起注册](21-register-direct.md)。
初始访问令牌、注册管理令牌和登录用户的 Access Token 用途不同。
若只允许管理员预注册，应用直接使用预先配置的 client_id 即可。

## 源码与验证

- [ClientRegistrationService.provider()](../../services/src/main/java/org/keycloak/services/clientregistration/ClientRegistrationService.java#L45) → [OIDCClientRegistrationProvider.createOIDC()](../../services/src/main/java/org/keycloak/services/clientregistration/oidc/OIDCClientRegistrationProvider.java#L88) → [DescriptionConverter.toInternal()](../../services/src/main/java/org/keycloak/services/clientregistration/oidc/DescriptionConverter.java#L79)。
- 管理阶段看 [OIDCClientRegistrationProvider.updateOIDC()](../../services/src/main/java/org/keycloak/services/clientregistration/oidc/OIDCClientRegistrationProvider.java#L135) 和 [OIDCClientRegistrationTest.createClient()](../../tests/base/src/test/java/org/keycloak/tests/client/OIDCClientRegistrationTest.java#L143)。

验收：注册后按返回 URI 读取配置，与请求的回调和授权方式对照，并确认未授权应用不能随意登记。
