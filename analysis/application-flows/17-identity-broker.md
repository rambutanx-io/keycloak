# 17｜企业 IdP 或社交账号登录

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户从订单应用选企业身份提供商，谁接收上游回调？**

- 入口：`O/auth`，可带 `kc_idp_hint`。
- 前提：已配置上游提供商别名和独立的 Broker 回调，图中用上游 OIDC 为例。
- 结果：上游身份被转换成本域的授权结果。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant I as 上游 IdP
    participant S as 会话与用户存储
    W-->>B: 302 到本域 O/auth
    B->>K: 开始登录，选择或提示上游别名
    K->>S: 保存原客户端和认证会话
    K-->>B: 返回上游授权地址
    B->>I: 访问企业 IdP
    I-->>B: 展示企业认证或已登录确认页
    U->>B: 完成上游要求的认证
    B->>I: 提交上游表单
    I-->>B: 重定向到 Keycloak Broker 回调
    B->>K: GET R/broker/alias/endpoint，传递上游结果
    alt 上游拒绝或结果无效
        K-->>B: 显示错误或向安全回调返回失败
    else 上游返回有效授权码
        K->>I: 在后端兑换上游 code
        I-->>K: 返回上游身份令牌和获准的数据
        K->>S: 校验并查找本地账号关联
        opt 首次使用此身份
            K-->>B: 转入首次代理登录流程
            B->>K: 完成必要的确认或资料补充
        end
        opt 配置了代理登录后流程
            K-->>B: 按本域要求继续验证
            B->>K: 完成 Post Broker Login
        end
        K-->>B: 其余要求满足后返回应用回调和本域 code
        B->>W: 访问原应用回调
        W->>K: 使用本域 code 换码
        K-->>W: 本域令牌，发行者为 Keycloak
    end
```

## 变体：首次代理登录与每次代理登录后的额外验证

假设供应商使用企业 IdP 登录，但订单系统仍要求在本域完成额外的 OTP 验证。
在该 IdP 配置的 Post Login Flow 中绑定相应流程，不要仅修改 First Login Flow，否则已关联的老用户可能根本不进入首次登录分支。

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant I as IdentityBrokerService
    participant L as LoginActionsService
    participant S as 认证会话
    I->>S: 按外部身份解析已关联的本域用户
    opt 尚未建立关联
        I-->>B: 转入首次登录流程
        B->>L: 完成 L/first-broker-login 中的建号或关联证明
        L-->>B: 引导返回 after-first-broker-login
        B->>I: 恢复当前代理事务
    end
    I->>I: 读取当前 IdP 的 Post Login Flow 绑定
    alt 已配置且本次需要验证
        I->>S: 保存代理上下文和是否首次登录的标志
        I-->>B: 302 至 L/post-broker-login
        B->>L: 执行本域追加验证，例如 OTP
        L-->>B: 通过后返回代理完成入口
        B->>I: GET R/broker/after-post-broker-login
        I->>S: 验证成功标志，恢复并清理临时上下文
    else 未配置后置流程
        I->>I: 继续本域认证收尾
    end
    I-->>B: 仅全部满足后才继续原应用授权
```

内部判断见 [finishOrRedirectToPostBrokerLogin()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L1012) 与 [afterPostBrokerLoginFlow()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L1043)。
对照 [已有用户在后置流程达到所需认证等级](../../tests/base/src/test/java/org/keycloak/tests/broker/oidc/KcOidcBrokerEssentialAcrTest.java#L75) 与 [静默请求遇到 OTP 需交互](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/broker/KcOidcBrokerPromptNoneRedirectTest.java#L212)。

## 关键判断与应用处理

外部 IdP 的回调指向 Keycloak，不是订单应用。
上游返回的 code 和 Keycloak 给应用的 code 属于两次独立授权。
`login_hint` 提示用户标识，`kc_idp_hint` 指定路由偏好，均不能证明身份。

## 源码与验证

- [IdentityBrokerService.performLogin()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L409) → [IdentityBrokerService.getEndpoint()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L477) → [IdentityBrokerService.authenticated()](../../services/src/main/java/org/keycloak/services/resources/IdentityBrokerService.java#L722)。
- [KcOidcBrokerLoginHintTest.loginHintWithExistingUser()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/broker/KcOidcBrokerLoginHintTest.java#L98) 和 [KcOidcBrokerPromptNoneRedirectTest.testUnauthenticatedUserReturnsLoginRequired()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/broker/KcOidcBrokerPromptNoneRedirectTest.java#L141)。

验收：核对两次回调的接收者、发行者与客户端，取消上游授权时应用不得建立本地会话。
