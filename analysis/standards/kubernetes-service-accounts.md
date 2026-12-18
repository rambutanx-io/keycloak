# Kubernetes ServiceAccount Token

[规范索引](README.md) · [规范原文](https://kubernetes.io/docs/concepts/security/service-accounts/) · 补充 · 平台集成

让集群内工作负载使用服务账号令牌证明客户端身份。

## 从功能到代码

1. [FederatedJWTClientAuthenticator.findStrategy()](../../services/src/main/java/org/keycloak/authentication/authenticators/client/FederatedJWTClientAuthenticator.java#L123) 查找联邦认证策略。
2. [KubernetesIdentityProvider.verifyClientAssertion()](../../services/src/main/java/org/keycloak/broker/kubernetes/KubernetesIdentityProvider.java#L32) 接收服务账号断言，[KubernetesJwksEndpointLoader.loadKeys()](../../services/src/main/java/org/keycloak/broker/kubernetes/KubernetesJwksEndpointLoader.java#L31) 从配置或发现信息取得验证密钥。
3. [KubernetesIdentityProvider.verifySignature()](../../services/src/main/java/org/keycloak/broker/kubernetes/KubernetesIdentityProvider.java#L42) 使用对应公钥校验签名。

区分 Kubernetes 签发的工作负载凭据和最终由 Keycloak 签发的访问令牌，两个发行者并不相同。

## 实现边界与验证

`KUBERNETES_SERVICE_ACCOUNTS` 默认启用，仍需配置受信发行者及客户端映射，这里不实现 Kubernetes RBAC。

比较 [KubernetesClientAuthTest.testValidTokenWithClientId()](../../tests/base/src/test/java/org/keycloak/tests/client/authentication/external/KubernetesClientAuthTest.java#L81) 和 [KubernetesClientAuthTest.testInvalidIssuer()](../../tests/base/src/test/java/org/keycloak/tests/client/authentication/external/KubernetesClientAuthTest.java#L65)，区分客户端识别与发行者信任。
