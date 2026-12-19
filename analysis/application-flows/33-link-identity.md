# 33｜绑定与解除第三方账号

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**已登录用户主动关联一个新的企业或社交账号**

- 入口：`kc_action=idp_link:{alias}`，解除走账户接口。
- 前提：上游 IdP 可用，用户和客户端范围满足账号关联权限，解除前保留可用登录方式。
- 结果：新增或移除一条身份关联。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant AP as 应用
    participant K as Keycloak
    participant I as 上游 IdP
    participant S as 会话与用户存储
    U->>AP: 在安全设置选择关联提供商
    AP->>B: 导航到 O/auth，kc_action=idp_link:alias
    B->>K: 进入本域认证及账号关联流程
    K->>S: 核实当前账号与操作要求
    K-->>B: 显示关联确认页
    alt 用户取消
        B->>K: 取消操作
        K-->>B: 返回取消结果
    else 确认关联
        B->>K: 同意继续
        K-->>B: 跳到选定的上游 IdP
        B->>I: 登录并授权对应外部身份
        I-->>B: 重定向到 Keycloak Broker 回调
        B->>K: 交付上游结果
        K->>S: 核对账号归属和冲突后写入链接
        K-->>B: 回到本域动作，再返回原应用
        B->>AP: 关联本次动作状态
    end
    opt 日后经账户控制台解除关联
        B->>K: DELETE R/account/linked-accounts/{providerAlias}
        K->>S: 通过资格检查后移除本地链接
        K-->>B: 返回结果并重新读取列表
    end
```

## 关键判断与应用处理

不应把首次上游登录的同名冲突自动合并当成主动绑定。
旧 `/broker/{alias}/link` 协议有独立启用条件，优先采用 [当前 AIA 接口](../../docs/guides/securing-apps/identity-brokering.adoc#L147)。
解绑本域关联不保证关闭上游账号或撤销上游已发行凭据。

## 源码与验证

- [IdpLinkAction.processAction()](../../services/src/main/java/org/keycloak/broker/provider/IdpLinkAction.java#L148) → [IdentityBrokerService.performAccountLinking()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L1196)，解绑看 [LinkedAccountsResource.removeLinkedAccount()](../../services/src/main/java/org/keycloak/services/resources/account/LinkedAccountsResource.java#L317)。
- 对照 [KcOidcBrokerIdpLinkActionTest.testAccountLinkingSuccess()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/broker/KcOidcBrokerIdpLinkActionTest.java#L144) 和 [LinkedAccountsRestServiceTest.testRemoveLinkedAccount()](../../tests/base/src/test/java/org/keycloak/tests/account/LinkedAccountsRestServiceTest.java#L301)。

验收：比较正常完成、取消、外部身份已关联其他账号和解除后的再次登录，账户本人身份不能被上游返回的展示名替换。
