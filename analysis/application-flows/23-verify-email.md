# 23｜注册后验证邮箱与主动重发

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户刚注册或应用要求确认当前邮箱所有权**

- 入口：注册必需动作或 `kc_action=VERIFY_EMAIL`。
- 前提：用户有可用邮箱，已配置验证动作和 SMTP，AIA 本身只适用于 OIDC。
- 结果：目标邮箱验证状态更新，后续流程按原会话决定。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant M as 邮箱
    B->>K: 完成注册或带 VERIFY_EMAIL 的授权请求
    K->>S: 读取账号和邮箱验证状态
    alt 已验证或无需执行
        K-->>B: 按当前会话继续或提示重新进入
    else 仍需验证
        opt 需要用户主动发信
            K-->>B: 显示验证页与发送操作
            B->>K: POST L/required-action
        end
        K->>M: 发送有时效的邮箱验证链接
        M-->>U: 收到邮件
        U->>B: 打开链接
        B->>K: GET L/action-token，携带邮件中的动作令牌
        K->>K: 验证用途、有效期、用户和目标邮箱
        opt 新认证会话需确认
            K-->>B: 显示确认页
            B->>K: 确认继续验证
        end
        K->>S: 成功时更新验证状态并移除对应待办
        K-->>B: 恢复认证或显示结果，失效时提示重新申请
    end
```

## 关键判断与应用处理

注册触发的验证可以自动发送邮件，AIA 首次挑战可先显示发送页面，重发受冷却控制。
新浏览器打开动作链接可能需要再次确认，完成验证不自动给原应用建立登录。
点击链接不是在 `/token` 兑换授权码。

## 源码与验证

- [VerifyEmail.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/VerifyEmail.java#L98) → [LoginActionsService.executeActionToken()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L549) → [VerifyEmailActionTokenHandler.handleToken()](../../services/src/main/java/org/keycloak/authentication/actiontoken/verifyemail/VerifyEmailActionTokenHandler.java#L82)。
- 参考 [RegisterWithEmailVerificationTest.registerUserSuccessWithEmailVerification()](../../tests/base/src/test/java/org/keycloak/tests/forms/RegisterWithEmailVerificationTest.java#L131)、[RequiredActionEmailVerificationTest.verifyEmailRegisterWithSecondBrowser()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/RequiredActionEmailVerificationTest.java#L269) 和 [AppInitiatedActionVerifyEmailTest.sendVerifyEmail()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionVerifyEmailTest.java#L66)。

验收：核对同浏览器和第二浏览器两种情况，验证 `emailVerified` 和待办动作状态，而不是仅看邮件投递成功。
