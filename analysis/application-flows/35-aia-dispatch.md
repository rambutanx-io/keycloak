# 35｜AIA 通用分派、取消与失败

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用要求完成一个指定动作，怎样判断登录成功和动作成功是否相同？**

- 入口：`O/auth` + `kc_action={动作名}`。
- 前提：仅 OIDC，必须检查目标动作是否启用并支持应用主动发起，普通强制动作另看 [26 登录中的强制操作、条款与资料校验](26-required-actions.md)。
- 结果：按独立的协议结果与动作状态作决定。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant AP as 应用
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>AP: 点击账户安全操作
    AP->>B: 构造新的授权请求和动作参数
    B->>K: GET O/auth，携带 kc_action
    K->>S: 写入客户端 Note，核对当前登录和动作要求
    K->>K: 选取适用 RequiredActionProvider
    alt 禁用、不支持或动作无法解析
        K-->>B: 按动作和强制策略返回错误状态或终止
    else 允许调用
        K-->>B: 展示动作页面
        U->>B: 完成或取消
        B->>K: POST L/required-action
        K->>S: 更新动作结果并继续其他强制步骤
        K-->>B: 回到已校验的回调或显示专用结果页
    end
    opt 应用收到了回调
        B->>AP: 提交授权结果和可能存在的动作状态
        AP->>AP: 检查事务和协议错误，再核验动作的实际结果
    end
```

## 关键判断与应用处理

带参数的动作还要满足特定提供商的参数约束。
`kc_action_status` 可出现 `success`、`cancelled`、`error`，字段也可能缺失，缺失不等于成功。
不能只依赖浏览器回调参数实施强制 MFA 或高风险授权，须核验真实状态与令牌声明。

## 源码与验证

- [AuthorizationEndpoint.performActionOnParameters()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L475) → [AuthenticationManager.executeAction()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1420) → [LoginActionsService.requiredActionPOST()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1191) → [AuthenticationManager.setKcActionStatus()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1830)。
- 参考 [AppInitiatedActionTest.executeDisabledAction()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionTest.java#L102) 与 [AppInitiatedActionTest.executeActionWithTermsAndConditionsUnsupportedAIA()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/actions/AppInitiatedActionTest.java#L123)。

验收：分别覆盖禁用、不支持、未知、可选取消、同时被服务端强制五种路径，检查应用未把“拿到 code”当成“已完成指定动作”。
