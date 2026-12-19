# 64｜DPoP 发送者约束

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用希望使用访问令牌时还必须证明持有对应密钥**

- 入口：令牌请求和资源请求分别携带 `DPoP` 证明。
- 前提：客户端库、Realm 策略及目标 API 均支持 DPoP，本例在授权码流程上增加约束。
- 结果：访问令牌绑定密钥，API 核对每次请求的证明。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant B as 浏览器
    participant K as Keycloak
    participant A as 业务 API
    C->>C: 为本次客户端实例准备密钥和独立的 PKCE 事务
    C->>B: 发起常规授权，可带 dpop_jkt
    B->>K: GET O/auth 并完成用户认证
    K-->>B: 回调授权码
    B->>C: 交付本次 code
    C->>K: POST O/token，提交 verifier 和目标为令牌端点的证明
    K->>K: 校验证明、授权参数与客户端绑定
    K-->>C: 返回带 cnf.jkt 的 DPoP 访问令牌
    C->>C: 为当前资源方法和目标地址创建新证明
    C->>A: 使用 DPoP 授权方案及资源请求证明
    A->>A: 验证令牌、请求绑定、时效和重放策略
    A-->>C: 返回授权数据或拒绝不满足约束的请求
```

## 关键判断与应用处理

授权请求可用 `dpop_jkt` 提前关联密钥，PKCE 仍负责兑换关联。
Token 请求的证明不能照搬到不同资源 URI，资源服务器还需核对访问令牌与证明的绑定。
用户认证与 DPoP 是两个独立层次。

## 源码与验证

- [DPoPUtil.handleDPoPHeader()](../../services/src/main/java/org/keycloak/services/util/DPoPUtil.java#L146) → [DPoPUtil.validateDPoPJkt()](../../services/src/main/java/org/keycloak/services/util/DPoPUtil.java#L303)，资源端示例看 [UserInfoEndpoint.issueUserInfo()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/UserInfoEndpoint.java#L174)。
- [DPoPTest.testDPoPByPublicClientWithDpopJkt()](../../tests/base/src/test/java/org/keycloak/tests/oauth/DPoPTest.java#L300) 和 [RFC 9449](../standards/rfc-9449.md)。

验收：验证正常持有者可访问，缺少适用证明时资源端不接受绑定令牌，不要把公钥指纹误当成用户 ID。
