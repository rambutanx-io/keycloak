# 11｜密码后的动态口令验证

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**登录表单通过后，用户还要用认证器应用输入一次性口令**

- 入口：Browser Flow 的 OTP 步骤。
- 前提：Browser Flow 选用 OTP 表单或条件子流程，用户已登记 OTP 或允许后续登记。
- 结果：当前认证执行项通过，或继续挑战。

## 背景介绍

企业希望即使员工密码泄露，拿到密码的人也不能仅凭它完成登录。
账号已经绑定动态口令凭据时，Keycloak 可以在密码通过后继续要求用户出示认证器当前生成的口令。

## 使用场景

- **员工远程访问**：员工在家打开采购系统，按企业配置先输入目录密码，再在 Keycloak 页面填写手机认证器上的口令，采购系统只接收最终登录结果。
- **逐步推广双因素认证**：试点部门的已登记员工会看到口令挑战，新加入的员工若尚无可用凭据，应按部署策略引导[登记认证器](29-enroll-totp.md)，而不是反复要求输入一个不存在的口令。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 1、4、8、14 | [KC · OTP 策略](../../docs/guides/server-admin/partials/authentication/otp-policies.adoc) | 第一因素、OTP 和登记页的顺序由 Browser Flow 决定，动态口令规范不定义这些 HTTP 路由 |
| 5、9 | [RFC 6238 · TOTP](../standards/rfc-6238.md) [§4](https://www.rfc-editor.org/rfc/rfc6238.html#section-4)、[§5.2](https://www.rfc-editor.org/rfc/rfc6238.html#section-5.2) | 时间型凭据根据时间步生成并校验，是否允许时间偏差取决于策略 |
| 5、9 | [RFC 4226 · HOTP](../standards/rfc-4226.md) [§5](https://www.rfc-editor.org/rfc/rfc4226.html#section-5)、[§7.2](https://www.rfc-editor.org/rfc/rfc4226.html#section-7.2) | 计数器型凭据采用 HOTP，和 TOTP 是两种可选分支，不是串联的两次验证 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant F as 认证器
    B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交第一因素<br/>〔KC〕
    K->>S: 记录用户、执行状态并查询 OTP 凭据
    K->>K: DefaultAuthenticationFlow.processFlow()<br/>评估条件子流程与当前必需步骤
    alt 需要验证已有 OTP
        K-->>B: OTPFormAuthenticator.authenticate()<br/>返回 login-otp.ftl 与新的表单 action<br/>〔KC〕
        U->>F: 获取当前口令<br/>〔RFC 6238 或 RFC 4226〕
        F-->>U: 显示动态码
        U->>B: 输入动态码并选择对应凭据
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>使用 OTP 执行项对应的 session_code 和 execution<br/>〔KC〕
        K->>S: OTPCredentialProvider.isValid()<br/>按凭据类型和策略验证动态码<br/>〔RFC 6238 或 RFC 4226〕
        alt 口令被接受
            K->>S: 记录该执行项成功并继续剩余流程
            K-->>B: 下一页或授权响应
        else 不通过
            K-->>B: 返回错误提示或适用的失败处置
        end
    else 未配置且该流程要求登记
        K-->>B: 进入登记分支时返回 302
        B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>execution=CONFIGURE_TOTP<br/>〔KC〕
        K-->>B: 显示登记页面，后续见第 29 篇
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 1 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [UsernamePasswordForm.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/UsernamePasswordForm.java#L56) |
| 8 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [OTPFormAuthenticator.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/OTPFormAuthenticator.java#L58) → [OTPCredentialProvider.isValid()](../../services/src/main/java/org/keycloak/credential/OTPCredentialProvider.java#L87) |
| 14 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [UpdateTotp.requiredActionChallenge()](../../services/src/main/java/org/keycloak/authentication/requiredactions/UpdateTotp.java#L104) |

图中其他断点：

- 第 4 步：[OTPFormAuthenticator.authenticate()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/OTPFormAuthenticator.java#L64)。

## 关键判断与应用处理

这是交互式登录的一步，不是新的 OAuth Grant。
OTP 由 Keycloak 页面接收，应用只看最终协议结果。
尚无凭据时是否跳过、要求设置还是失败由绑定流程决定，登记见 [29 登记 OTP 认证器](29-enroll-totp.md)。

## 源码与验证

- [DefaultAuthenticationFlow.processFlow()](../../services/src/main/java/org/keycloak/authentication/DefaultAuthenticationFlow.java#L266) → [OTPFormAuthenticator.action()](../../services/src/main/java/org/keycloak/authentication/authenticators/browser/OTPFormAuthenticator.java#L58) → [OTPCredentialProvider.isValid()](../../services/src/main/java/org/keycloak/credential/OTPCredentialProvider.java#L87)。
- 参考 [LoginTotpTest.loginWithTotpSuccess()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/forms/LoginTotpTest.java#L137) 与 [LoginHotpTest.loginWithHotpSuccess()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/forms/LoginHotpTest.java#L134)。

验收：对比已登记和未登记用户；有效 OTP 之后仍需通过后续动作，错误 OTP 不能产生成功的客户端回调。
