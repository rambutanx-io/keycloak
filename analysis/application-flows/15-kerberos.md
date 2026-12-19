# 15｜企业桌面单点登录

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**员工已经登录企业桌面，浏览器能否静默完成域身份验证？**

- 入口：`O/auth` → HTTP Negotiate。
- 前提：已配置 Kerberos 或 LDAP 集成、服务主体、浏览器协商策略及 Browser Flow 的 SPNEGO 执行项。
- 结果：Kerberos 主体映射为 Keycloak 用户。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant KD as Kerberos 服务
    participant S as 会话与用户存储
    U->>B: 从桌面打开应用并被引导至 Keycloak
    B->>K: GET O/auth
    K-->>B: 返回 WWW-Authenticate Negotiate 挑战
    alt 浏览器具备相应域身份
        B->>KD: 通过操作系统取得或复用服务票据
        KD-->>B: 返回可用于目标服务的票据结果
        B->>K: 携带 Negotiate 认证数据继续请求
        K->>K: 通过服务端 GSS 上下文验证
        K->>S: 查找或映射 Kerberos 主体
        S-->>K: 对应的 Realm 用户
        K-->>B: 按流程继续额外验证或返回应用
    else 浏览器不具备协商条件
        B->>K: 进入配置允许的替代步骤
        K-->>B: 显示表单或终止登录
    end
```

## 关键判断与应用处理

这里的 Negotiate 指浏览器与 Keycloak 间的认证，不是业务 API 的 Bearer 令牌。
是否能退回表单取决于替代执行项。
不要假定支持 NTLM，参见 [Kerberos 管理指南](../../docs/guides/server-admin/partials/authentication/kerberos.adoc)。

## 源码与验证

- [SpnegoAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/SpnegoAuthenticator.java#L64) → [SPNEGOAuthenticator.establishContext()](../../federation/kerberos/src/main/java/org/keycloak/federation/kerberos/impl/SPNEGOAuthenticator.java#L160) → [KerberosFederationProvider.findOrCreateAuthenticatedUser()](../../federation/kerberos/src/main/java/org/keycloak/federation/kerberos/KerberosFederationProvider.java#L252)。
- 参考 [KerberosStandaloneTest.spnegoLoginTest()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/federation/kerberos/KerberosStandaloneTest.java#L109) 与 [KerberosLdapTest.spnegoLoginTest()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/federation/kerberos/KerberosLdapTest.java#L84)。

验收：比较已有域登录和未加入域的浏览器，确认失败路径与既定的备用登录策略一致。
