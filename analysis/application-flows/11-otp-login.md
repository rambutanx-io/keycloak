# 11｜密码后的动态口令验证

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**登录表单通过后，用户还要用认证器应用输入一次性口令**

- 入口：Browser Flow 的 OTP 步骤。
- 前提：Browser Flow 选用 OTP 表单或条件子流程，用户已登记 OTP 或允许后续登记。
- 结果：当前认证执行项通过，或继续挑战。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant F as 认证器
    B->>K: POST L/authenticate，完成第一因素
    K->>S: 记录用户、执行状态并查询 OTP 凭据
    K->>K: 评估条件子流程与当前必需步骤
    alt 需要验证已有 OTP
        K-->>B: 返回 login-otp.ftl 和新的表单 action
        U->>F: 获取当前口令
        F-->>U: 显示动态码
        U->>B: 输入动态码并选择对应凭据
        B->>K: POST 当前表单 action
        K->>S: 按凭据类型和策略验证口令
        alt 口令被接受
            K->>S: 记录该执行项成功并继续剩余流程
            K-->>B: 下一页或授权响应
        else 不通过
            K-->>B: 返回错误提示或适用的失败处置
        end
    else 未配置且该流程要求登记
        K-->>B: 在允许的后续操作中引导登记
    end
```

## 关键判断与应用处理

这是交互式登录的一步，不是新的 OAuth Grant。
OTP 由 Keycloak 页面接收，应用只看最终协议结果。
尚无凭据时是否跳过、要求设置还是失败由绑定流程决定，登记见 [29 登记 OTP 认证器](29-enroll-totp.md)。

## 源码与验证

- [DefaultAuthenticationFlow.processFlow()](../../services/src/main/java/org/keycloak/authentication/DefaultAuthenticationFlow.java#L266) → [OTPFormAuthenticator.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/OTPFormAuthenticator.java#L58) → [OTPCredentialProvider.isValid()](../../services/src/main/java/org/keycloak/credential/OTPCredentialProvider.java#L87)。
- 参考 [LoginTotpTest.loginWithTotpSuccess()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/forms/LoginTotpTest.java#L137) 与 [LoginHotpTest.loginWithHotpSuccess()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/forms/LoginHotpTest.java#L134)。

验收：对比已登记和未登记用户；有效 OTP 之后仍需通过后续动作，错误 OTP 不能产生成功的客户端回调。
