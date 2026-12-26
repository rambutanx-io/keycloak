# 01｜发现发行者与验证公钥

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用第一次连接指定 Realm，如何获得可信的端点与公钥？**

- 入口：`GET /realms/{realm}/.well-known/openid-configuration`。
- 前提：应用已经从部署配置取得可信的 Realm issuer，而不是从未验证的令牌决定信任谁。
- 结果：确认发行者、可用端点和验证密钥。

## 背景介绍

订单应用知道要信任哪个 Realm，但不必把授权、换码和取公钥的地址分别写死在代码里。
应用从预先信任的发行者读取发现文档，再按其中的 `jwks_uri` 取得公钥，后续才能核验这个发行者签发的令牌。

## 使用场景

- **新环境上线**：应用从测试环境切换到生产环境时，先核对发现文档中的 `issuer` 与预先配置的完整发行者地址是否一致，再确认浏览器能访问授权端点、后端能访问令牌端点。
- **签名密钥轮换**：订单 API 在本地找不到令牌头中的 `kid` 时，可按缓存策略从已信任的密钥地址刷新公钥集合，再进行[令牌校验](36-api-access.md)，仍找不到匹配密钥就拒绝请求。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、4、5 | [OIDC Discovery 1.0](../standards/oidc-discovery.md) [§3](https://openid.net/specs/openid-connect-discovery-1_0.html#rfc.section.3)、[§4.1](https://openid.net/specs/openid-connect-discovery-1_0.html#rfc.section.4.1)、[§4.3](https://openid.net/specs/openid-connect-discovery-1_0.html#rfc.section.4.3) | 根据可信 issuer 取得 OP 元数据，并核对返回的 `issuer`；不包含 WebFinger 用户发现 |
| 6、9 | [RFC 7517 · JWK / JWKS](../standards/rfc-7517.md) [§5](https://www.rfc-editor.org/rfc/rfc7517.html#section-5)；[OIDC Discovery 1.0](../standards/oidc-discovery.md) [§3](https://openid.net/specs/openid-connect-discovery-1_0.html#rfc.section.3) | `jwks_uri` 来自元数据，返回的是 JWK Set，`/certs` 是本域端点名 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant K as Keycloak
    participant J as 密钥服务
    C->>C: 读取可信 issuer 和配置的客户端标识
    C->>K: GET /realms/{realm}/.well-known/openid-configuration<br/>RealmsResource.getWellKnown()<br/>〔OIDC Discovery〕
    K->>K: OIDCWellKnownProvider.getConfig()<br/>解析本域的端点与协商能力
    K-->>C: 返回 issuer、授权端点、令牌端点和 jwks_uri<br/>〔OIDC Discovery〕
    alt 发行者与预期不一致
        C->>C: 拒绝该配置，停止发起登录<br/>〔OIDC Discovery〕
    else 匹配
        C->>K: GET /realms/{realm}/protocol/openid-connect/certs<br/>OIDCLoginProtocolService.certs()<br/>读取发现文档中的 jwks_uri<br/>〔RFC 7517 · OIDC Discovery〕
        K->>J: JWKSServerUtils.getRealmJwks()<br/>选择允许公开的 Realm 验证密钥
        J-->>K: 返回公钥集合
        K-->>C: 返回 JWKS<br/>〔RFC 7517 · OIDC Discovery〕
        C->>C: 缓存元数据和密钥，按库策略处理轮换
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/.well-known/openid-configuration` | [RealmsResource.getWellKnown()](../../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L231) → [OIDCWellKnownProvider.getConfig()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCWellKnownProvider.java#L106) |
| 6 | `GET /realms/{realm}/protocol/openid-connect/certs` | [OIDCLoginProtocolService.certs()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L203) → [JWKSServerUtils.getRealmJwks()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/JWKSServerUtils.java#L38) |

## 关键判断与应用处理

发现文档提供配置，不证明任何用户已登录。
`jwks_uri` 指向验证密钥集合，轮换时可能同时包含多个 `kid`。
OAuth 元数据的另一种路径见 [RFC 8414](../standards/rfc-8414.md)。

## 源码与验证

- [RealmsResource.getWellKnown()](../../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L231) → [OIDCWellKnownProvider.getConfig()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCWellKnownProvider.java#L106) 组装元数据。
- [OIDCLoginProtocolService.certs()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L203) 发布 JWKS，参考 [AbstractWellKnownProviderTest.testIssuerMatches()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oidc/AbstractWellKnownProviderTest.java#L260) 和 [AbstractWellKnownProviderTest.certsWithJwks()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oidc/AbstractWellKnownProviderTest.java#L311)。

验收：检查响应中 `issuer` 与配置一致，`authorization_endpoint` 和 `token_endpoint` 可由对应发起方访问，取到公钥后仍没有用户会话。
