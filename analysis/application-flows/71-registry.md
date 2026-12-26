# 71｜Docker Registry v2 授权

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**开发者使用镜像客户端访问私有仓库，由谁决定可拉取或推送？**

- 入口：Registry 挑战 → `GET /realms/{realm}/protocol/docker-v2/auth`。
- 前提：Docker 协议默认关闭，需要启用并让 Registry 信任正确的签发者和验证材料。
- 结果：镜像客户端取得仓库受限令牌并重试原操作。

## 背景介绍

镜像客户端请求私有镜像时，仓库需要区分访问者要操作哪个项目，以及这次是拉取还是推送。
在显式启用 Docker 协议的部署中，Registry 告诉客户端应向哪个令牌服务申请访问，Keycloak 负责签发，仓库负责执行资源和操作限制。

## 使用场景

- **开发者拉取基础镜像**：工程师执行镜像拉取时，客户端按仓库的认证挑战取得目标仓库的读取资格，再回到原仓库请求镜像清单。
- **流水线发布镜像**：构建作业需要向一个项目推送制品，团队应分别核对目标仓库和推送权限；普通业务 API 的[服务账号令牌](49-client-credentials.md)不能直接替代仓库要求的令牌。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、3 | [Distribution Registry v2 Token Authentication](../standards/docker-registry.md) [认证挑战](https://distribution.github.io/distribution/spec/auth/token/#how-to-authenticate)；[RFC 6750 · Bearer](../standards/rfc-6750.md) [§3](https://www.rfc-editor.org/rfc/rfc6750.html#section-3) | 先从 Registry 的 Bearer 挑战读取令牌服务地址和授权范围 |
| 4、8 | [Distribution Registry v2 Token Authentication](../standards/docker-registry.md) [令牌请求](https://distribution.github.io/distribution/spec/auth/token/#requesting-a-token) | 仓库协议约定的 `service`、`scope` 和令牌响应，不是 OAuth 授权码换码 |
| 6 | [KC · 会话实现](../11-session-models.md) | Docker 使用临时用户上下文，不建立持续的浏览器 SSO 会话 |
| 9 | [Distribution Registry v2 Token Authentication](../standards/docker-registry.md) [出示令牌](https://distribution.github.io/distribution/spec/auth/token/#using-the-bearer-token)；[RFC 6750 · Bearer](../standards/rfc-6750.md) [§2.1](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1) | 客户端向镜像仓库出示令牌，实际镜像权限仍由仓库核对 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant C as 客户端
    participant Z as 镜像仓库
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>C: 请求拉取目标镜像
    C->>Z: GET /v2/{name}/manifests/{reference}（镜像仓库示例）<br/>〔Registry v2 · RFC 6750〕
    Z-->>C: 401 Bearer 挑战，包含 realm、service 和 scope<br/>〔Registry v2 · RFC 6750〕
    C->>K: GET /realms/{realm}/protocol/docker-v2/auth<br/>DockerEndpoint.build()<br/>按受信挑战提供 service、scope 和适用的认证信息<br/>〔Registry v2〕
    K->>K: DockerEndpoint.checkService()<br/>验证目标服务和客户端，核对 scope
    K->>S: DockerEndpoint.updateAuthenticationSession()<br/>设置 Docker 协议及临时会话，执行认证流程<br/>〔KC〕
    alt 认证不成立
        K-->>C: 返回错误，不提供有效令牌
    else 允许签发
        K-->>C: DockerAuthV2Protocol.authenticated()<br/>返回仓库令牌及获准的访问范围<br/>〔Registry v2〕
        C->>Z: GET /v2/{name}/manifests/{reference}（镜像仓库示例）<br/>携带 Bearer 令牌重试<br/>〔Registry v2 · RFC 6750〕
        Z->>Z: 核对令牌与目标仓库操作
        Z-->>C: 返回镜像数据或权限拒绝
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 4 | `GET /realms/{realm}/protocol/docker-v2/auth` | [DockerEndpoint.build()](../../services/src/main/java/org/keycloak/protocol/docker/DockerEndpoint.java#L53) → [DockerEndpoint.checkService()](../../services/src/main/java/org/keycloak/protocol/docker/DockerEndpoint.java#L134) → [DockerEndpoint.checkScopes()](../../services/src/main/java/org/keycloak/protocol/docker/DockerEndpoint.java#L100) |

图中其他断点：

- 第 6 步：[DockerEndpoint.updateAuthenticationSession()](../../services/src/main/java/org/keycloak/protocol/docker/DockerEndpoint.java#L119)。

## 关键判断与应用处理

这里 Keycloak 是仓库令牌服务，不是镜像仓库。
用户看到的 login 成功不保证对任意仓库有 push 权限。
`service`、仓库资源和动作范围必须由 Registry 正确解释。

## 源码与验证

- [DockerV2LoginProtocolService.auth()](../../services/src/main/java/org/keycloak/protocol/docker/DockerV2LoginProtocolService.java#L48) → [DockerEndpoint.build()](../../services/src/main/java/org/keycloak/protocol/docker/DockerEndpoint.java#L53) → [DockerAuthV2Protocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/docker/DockerAuthV2Protocol.java#L99)。
- 参考 [DockerClientTest.shouldPerformDockerAuthAgainstRegistry()](../../tests/base/src/test/java/org/keycloak/tests/docker/DockerClientTest.java#L158) 与 [仓库测试前提](../../tests/docs/DOCKER_AUTHENTICATION_TEST.md)。

验收：在允许的测试仓库中区分可拉取、不可推送、客户端未启用三种结果，测试需额外容器环境。
