# 05｜移动端与桌面应用登录

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**安装在用户设备上的应用如何通过系统浏览器完成登录？**

- 入口：`O/auth` + 系统回调 + PKCE。
- 前提：应用已登记系统支持的回调地址，使用外部用户代理和适用的原生 OIDC 库。
- 结果：原生应用收到属于本次事务的令牌。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant N as 原生应用
    participant B as 浏览器
    participant K as Keycloak
    U->>N: 点击使用企业账号登录
    N->>N: 记录事务、回调和 PKCE verifier
    N->>B: 使用系统浏览器打开 O/auth
    B->>K: 提交带 challenge、state、nonce 的授权请求
    K-->>B: 展示登录或同意页面
    U->>B: 完成所需认证
    B->>K: 提交本次交互结果
    alt 用户取消或回调未交给应用
        N->>N: 结束待处理事务，不使用不相关的回调
    else 收到登记的回调
        K-->>B: 重定向到已登记 URI
        B->>N: 操作系统分发应用链接或交给本地回调监听器
        N->>N: 核对 state、issuer 与原事务
        N->>K: POST O/token，提交 code 与 verifier
        K-->>N: 返回令牌或换码错误
        N->>N: 验证结果后按平台安全策略保存必要状态
    end
```

## 关键判断与应用处理

系统浏览器保管的是 Keycloak 的登录状态，原生进程只接管登记的回调。
桌面 loopback 与移动端受验证的应用链接有不同平台约束，必须按平台和客户端配置选择。
[历史带外回调页](79-legacy-oob.md) 是兼容路径，不是新接入原生应用的推荐返回方式。

## 源码与验证

- [RedirectUtils.verifyRedirectUri()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/RedirectUtils.java#L71) 和 [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) 是服务端校验点。
- [SecureRedirectUrisLoopbackTest.authorizationAcceptsResolvedRedirectUri()](../../tests/base/src/test/java/org/keycloak/tests/client/policies/SecureRedirectUrisLoopbackTest.java#L176) 仅覆盖回调检查，原生应用接管由平台测试验证。

验收：在应用被挂起再恢复的情况下核对事务关联，关闭浏览器或收不到回调时让本次事务超时，不把前台恢复当作登录成功。
