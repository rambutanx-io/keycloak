# Distribution Registry v2 Token Authentication

[规范索引](README.md) · [规范原文](https://distribution.github.io/distribution/spec/auth/token/) · 补充 · 默认关闭

给访问镜像仓库的 Docker 客户端签发仓库访问令牌。

## 从功能到代码

1. 客户端根据仓库挑战访问 `/realms/{realm}/protocol/docker-v2/auth`，入口为 [DockerV2LoginProtocolService.auth()](../../services/src/main/java/org/keycloak/protocol/docker/DockerV2LoginProtocolService.java#L48)。
2. [DockerEndpoint.build()](../../services/src/main/java/org/keycloak/protocol/docker/DockerEndpoint.java#L53) 读取 `service` 和 `scope`，[DockerEndpoint.checkScopes()](../../services/src/main/java/org/keycloak/protocol/docker/DockerEndpoint.java#L100) 核对请求范围。
3. [DockerAuthV2Protocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/docker/DockerAuthV2Protocol.java#L99) 将授权结果组装为仓库需要的响应。

跟踪 `service` 指向哪个仓库以及 `scope` 所描述的资源与操作，区分登录成功和获得指定镜像操作权限。

## 实现边界与验证

`DOCKER` 默认关闭，Keycloak 扮演令牌服务而非镜像仓库，双方配置见 [Registry 指南](../../docs/guides/securing-apps/distribution-registry.adoc)。

[DockerClientTest.shouldPerformDockerAuthAgainstRegistry()](../../tests/base/src/test/java/org/keycloak/tests/docker/DockerClientTest.java#L158) 展示实际客户端和仓库交互，运行前先看 [环境要求](../../tests/docs/DOCKER_AUTHENTICATION_TEST.md)。
