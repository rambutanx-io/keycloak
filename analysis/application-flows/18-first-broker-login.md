# 18｜首次外部登录、建号与同名账号确认

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**第一次使用外部身份登录，如何决定新建还是关联既有用户？**

- 入口：[17 企业 IdP 或社交账号登录](17-identity-broker.md) 的 `First Broker Login` 分支。
- 前提：上游结果已经验证，但尚未找到该提供商下的本地身份链接。
- 结果：创建或验证一条外部身份关联。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant M as 邮箱
    B->>K: 携带已校验的上游回调事务进入代理流程
    K->>S: 按提供商别名和外部主体查询关联
    S-->>K: 未找到已绑定用户
    opt 配置要求审阅资料
        K-->>B: 展示资料审阅页面
        U->>B: 补齐必填字段
        B->>K: POST L/first-broker-login
    end
    K->>S: 查本域用户名或邮箱冲突
    alt 无冲突且允许创建
        K->>S: 创建本地用户并保存关联
    else 已有候选账号
        K-->>B: 要求确认关联并证明既有账号身份
        opt 流程使用邮件确认
            K->>M: 发送验证链接
            M-->>U: 用户收到并打开
        end
        B->>K: 完成配置要求的证明
        K->>S: 仅验证成功后建立链接，否则停止
    end
    opt 已成功建立关联
        K->>K: 完成首次代理及可选登录后流程
        K-->>B: 继续原应用的认证事务
    end
```

## 关键判断与应用处理

同邮箱不能自动证明控制同一账号。
是否展示资料、需要何种确认由 First Login Flow 定义。
主动为已登录用户新增关联看 [33 绑定与解除第三方账号](33-link-identity.md)。

## 源码与验证

- [IdpCreateUserIfUniqueAuthenticator.checkExistingUser()](../../services/src/main/java/org/keycloak/authentication/authenticators/broker/IdpCreateUserIfUniqueAuthenticator.java#L187)、[IdpConfirmLinkAuthenticator.actionImpl()](../../services/src/main/java/org/keycloak/authentication/authenticators/broker/IdpConfirmLinkAuthenticator.java#L73) 与 [IdentityBrokerService.afterFirstBrokerLogin()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L886)。
- 参考 [KcOidcFirstBrokerLoginTest.testLinkAccountByReauthenticationWithDifferentBroker()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/broker/KcOidcFirstBrokerLoginTest.java#L181)。

验收：分别测试全新身份、已有同邮箱账号、已关联身份三类用户，核对再次登录没有重复创建用户。
