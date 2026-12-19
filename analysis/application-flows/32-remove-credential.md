# 32｜移除已登记凭据

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**更换设备后只删除旧 OTP 或安全密钥，保留其他登录方式**

- 入口：`kc_action=delete_credential:{credentialId}`。
- 前提：已有可用的替代验证方式，用户有权管理目标凭据，优先使用账户控制台发起。
- 结果：指定凭据删除，或明确取消与拒绝。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant AP as 应用
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>AP: 选择要移除的旧设备
    AP->>B: 请求参数化删除动作
    B->>K: GET O/auth，附 delete_credential 与凭据 ID
    K->>S: 查询当前用户的目标凭据并核对可删除条件
    alt 不存在或不允许移除
        K-->>B: 返回失败，不删除其他凭据
    else 允许继续
        opt 需要再次验证已有因素
            K-->>B: 显示验证页
            B->>K: 完成验证
        end
        K-->>B: 显示 delete-credential.ftl
        U->>B: 确认或取消
        B->>K: 提交当前动作
        K->>S: 仅在确认并验证通过后移除目标凭据
        K-->>B: 返回相应动作结果
        B->>AP: 回调后刷新凭据列表
    end
```

## 关键判断与应用处理

参数是用户具体凭据的 ID，不是 `otp` 等类型名称。
页面可能要求已有的强认证，即使在同一 SSO 会话中。
删除凭据不等于删除账号或结束所有历史会话。

## 源码与验证

- [DeleteCredentialAction.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/DeleteCredentialAction.java#L110) 和 [DeleteCredentialAction.processAction()](../../services/src/main/java/org/keycloak/authentication/requiredactions/DeleteCredentialAction.java#L146)。
- 参考 [AppInitiatedActionDeleteCredentialTest.removeOtpSuccess()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionDeleteCredentialTest.java#L111)、[AppInitiatedActionDeleteCredentialTest.removeOtpCancel()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionDeleteCredentialTest.java#L147) 与 [AppInitiatedActionDeleteCredentialTest.removePasswordShouldFail()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionDeleteCredentialTest.java#L168)。

验收：测试目标凭据消失、其他凭据保留和取消不删除，另确认应用没有把普通密码重置错当作此动作。
