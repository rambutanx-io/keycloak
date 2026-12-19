# 71｜Docker Registry v2 授权

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**开发者使用镜像客户端访问私有仓库，由谁决定可拉取或推送？**

- 入口：Registry 挑战 → `GET R/protocol/docker-v2/auth`。
- 前提：Docker 协议默认关闭，需要启用并让 Registry 信任正确的签发者和验证材料。
- 结果：镜像客户端取得仓库受限令牌并重试原操作。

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
    C->>Z: 请求 Registry v2 资源
    Z-->>C: 401 Bearer 挑战，包含 realm、service 和 scope
    C->>K: 根据受信挑战请求 docker-v2/auth
    K->>K: 校验目标服务、请求范围和客户端配置
    K->>S: 通过 Docker 认证流程解析用户和可用权限
    alt 认证不成立
        K-->>C: 返回错误，不提供有效令牌
    else 允许签发
        K-->>C: 返回包含获准操作的仓库令牌
        C->>Z: 使用 Bearer 令牌重试拉取
        Z->>Z: 核对令牌与目标仓库操作
        Z-->>C: 返回镜像数据或权限拒绝
    end
```

## 关键判断与应用处理

这里 Keycloak 是仓库令牌服务，不是镜像仓库。
用户看到的 login 成功不保证对任意仓库有 push 权限。
`service`、仓库资源和动作范围必须由 Registry 正确解释。

## 源码与验证

- [DockerV2LoginProtocolService.auth()](../../services/src/main/java/org/keycloak/protocol/docker/DockerV2LoginProtocolService.java#L48) → [DockerEndpoint.build()](../../services/src/main/java/org/keycloak/protocol/docker/DockerEndpoint.java#L53) → [DockerAuthV2Protocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/docker/DockerAuthV2Protocol.java#L99)。
- 参考 [DockerClientTest.shouldPerformDockerAuthAgainstRegistry()](../../tests/base/src/test/java/org/keycloak/tests/docker/DockerClientTest.java#L158) 与 [仓库测试前提](../../tests/docs/DOCKER_AUTHENTICATION_TEST.md)。

验收：在允许的测试仓库中区分可拉取、不可推送、客户端未启用三种结果，测试需额外容器环境。
