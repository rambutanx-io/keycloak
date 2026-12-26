# 02｜动态注册客户端

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**新接入的应用尚无 client_id，怎样在允许的策略下登记自身？**

- 入口：`POST /realms/{realm}/clients-registrations/openid-connect`。
- 前提：服务端允许对应的动态注册方式，并已明确应用类型、回调地址和认证方法。
- 结果：得到客户端标识和获准返回的注册管理信息。

## 背景介绍

应用在登录前就需要一个登记身份，Keycloak 据此判断它能使用哪些回调地址和客户端认证方式。
当不同客户的安装实例有各自的域名时，由受信的安装程序按策略登记，比让所有实例共用一组回调和凭据更容易分别管理。

## 使用场景

- **客户首次安装**：报表系统部署到客户域名后，安装程序用获准的注册凭据提交该实例的回调地址，保存返回的 `client_id`，再配置[用户登录](03-web-code.md)。
- **实例交付复核**：运维平台接管部署时，使用该实例的注册管理凭据读取实际获准的配置，核对回调和认证方式，不为已登记的实例重复建客户端。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1 | [OIDC Discovery 1.0](../standards/oidc-discovery.md) [§3](https://openid.net/specs/openid-connect-discovery-1_0.html#rfc.section.3) | 发现元数据中的 `registration_endpoint` 指向客户端注册服务 |
| 3、8 | [OIDC Dynamic Client Registration 1.0](../standards/oidc-registration.md) [§2](https://openid.net/specs/openid-connect-registration-1_0.html#rfc.section.2)、[§3](https://openid.net/specs/openid-connect-registration-1_0.html#rfc.section.3)；[RFC 7591 · 动态注册](../standards/rfc-7591.md) [§3](https://www.rfc-editor.org/rfc/rfc7591.html#section-3) | 提交 `redirect_uris` 等客户端元数据，成功时得到 `client_id`，不是个人账号 |
| 9、10 | [RFC 7592 · 注册管理](../standards/rfc-7592.md) [§2.1](https://www.rfc-editor.org/rfc/rfc7592.html#section-2.1)；[OIDC Dynamic Client Registration 1.0](../standards/oidc-registration.md) [§4.2](https://openid.net/specs/openid-connect-registration-1_0.html#rfc.section.4.2) | 在获准时按 `registration_client_uri` 读取现有配置，不能把注册管理令牌当用户令牌 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant K as Keycloak
    participant S as 会话与用户存储
    C->>K: GET /realms/{realm}/.well-known/openid-configuration<br/>RealmsResource.getWellKnown()<br/>读取 registration_endpoint<br/>〔OIDC Discovery〕
    K-->>C: 返回本域注册端点
    C->>K: POST /realms/{realm}/clients-registrations/openid-connect<br/>OIDCClientRegistrationProvider.createOIDC()<br/>提交注册元数据及所需凭据<br/>〔OIDC DCR · RFC 7591〕
    K->>K: ClientRegistrationAuth.requireCreate()<br/>检查创建资格及客户端注册策略
    alt 不符合策略
        K-->>C: 返回注册错误，不进入用户登录
    else 允许注册
        K->>S: DescriptionConverter.toInternal()<br/>转换为本域表示，再按策略创建客户端
        S-->>K: 返回内部模型和 client_id
        K-->>C: 201，返回获准的客户端元数据<br/>〔OIDC DCR · RFC 7591〕
        opt 允许后续注册管理
            C->>K: GET /realms/{realm}/clients-registrations/openid-connect/{clientId}<br/>OIDCClientRegistrationProvider.getOIDC()<br/>使用获准的注册管理凭据<br/>〔RFC 7592 · OIDC DCR〕
            K-->>C: 返回当前客户端登记信息<br/>〔RFC 7592 · OIDC DCR〕
        end
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1 | `GET /realms/{realm}/.well-known/openid-configuration` | [RealmsResource.getWellKnown()](../../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L231) → [OIDCWellKnownProvider.getConfig()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCWellKnownProvider.java#L106) |
| 3 | `POST /realms/{realm}/clients-registrations/openid-connect` | [OIDCClientRegistrationProvider.createOIDC()](../../services/src/main/java/org/keycloak/services/clientregistration/oidc/OIDCClientRegistrationProvider.java#L88) → [ClientRegistrationAuth.requireCreate()](../../services/src/main/java/org/keycloak/services/clientregistration/ClientRegistrationAuth.java#L163) |
| 9 | `GET /realms/{realm}/clients-registrations/openid-connect/{clientId}` | [OIDCClientRegistrationProvider.getOIDC()](../../services/src/main/java/org/keycloak/services/clientregistration/oidc/OIDCClientRegistrationProvider.java#L120) → [ClientRegistrationAuth.requireView()](../../services/src/main/java/org/keycloak/services/clientregistration/ClientRegistrationAuth.java#L203) |

## 关键判断与应用处理

这是应用注册，不是个人注册，个人入口看 [20 从登录页进入自助注册](20-register-from-login.md) 或 [21 应用直接发起注册](21-register-direct.md)。
初始访问令牌、注册管理令牌和登录用户的 Access Token 用途不同。
若只允许管理员预注册，应用直接使用预先配置的 client_id 即可。

## 源码与验证

- [ClientRegistrationService.provider()](../../services/src/main/java/org/keycloak/services/clientregistration/ClientRegistrationService.java#L45) → [OIDCClientRegistrationProvider.createOIDC()](../../services/src/main/java/org/keycloak/services/clientregistration/oidc/OIDCClientRegistrationProvider.java#L88) → [DescriptionConverter.toInternal()](../../services/src/main/java/org/keycloak/services/clientregistration/oidc/DescriptionConverter.java#L79)。
- 管理阶段看 [OIDCClientRegistrationProvider.updateOIDC()](../../services/src/main/java/org/keycloak/services/clientregistration/oidc/OIDCClientRegistrationProvider.java#L135) 和 [OIDCClientRegistrationTest.createClient()](../../tests/base/src/test/java/org/keycloak/tests/client/OIDCClientRegistrationTest.java#L143)。

验收：注册后按返回 URI 读取配置，与请求的回调和授权方式对照，并确认未授权应用不能随意登记。
