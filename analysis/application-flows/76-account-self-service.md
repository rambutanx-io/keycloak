# 76｜应用跳转账户中心与自助修改

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**业务系统不自建个人中心，让用户到 Keycloak 查看和维护资料**

- 入口：浏览器打开 `R/account/`，账户应用读取 Account API。
- 前提：账户控制台、Account API 与目标功能启用，用户拥有相应账户权限。
- 结果：在当前用户的权限范围内查看或修改资料。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant AP as 应用
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>AP: 点击个人中心
    AP->>B: 导航到受信的账户控制台地址
    B->>K: GET R/account/，请求 HTML
    K-->>B: 返回账户应用外壳与环境配置
    opt 账户应用没有有效登录
        B->>K: 由账户客户端发起自己的 OIDC 授权
        K-->>B: 按 SSO 状态返回登录交互或授权结果
        B->>K: 由账户客户端完成换码
    end
    B->>K: GET R/account，Accept 为 application/json，带账户访问凭据
    K->>S: 读取当前用户和可见资料元数据
    K-->>B: 返回允许的字段及限制
    U->>B: 修改允许更新的资料
    B->>K: POST R/account，提交 JSON
    K->>S: 通过用户资料规则与存储层写入
    K-->>B: 返回 204 或字段校验错误
    B->>K: 保存成功后重新读取资料
```

## 关键判断与应用处理

页面地址与 JSON 请求可共享路径，媒体类型、账户客户端与用户身份决定分派。
进入账户中心不是向业务应用回调，原应用需按策略重新读取已更新数据。
只要修改单一字段也可考虑 [28 修改个人资料与更换邮箱](28-profile-email.md)。

## 源码与验证

- [AccountLoader.getAccountService()](../../services/src/main/java/org/keycloak/services/resources/account/AccountLoader.java#L75) → [AccountConsole.getMainPage()](../../services/src/main/java/org/keycloak/services/resources/account/AccountConsole.java#L109) → [AccountRestService.account()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L138) 和 [AccountRestService.updateAccount()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L158)。
- 参考 [AccountRestServiceTest.testUpdateSingleField()](../../tests/base/src/test/java/org/keycloak/tests/account/AccountRestServiceTest.java#L237) 与 [页面清单](../13-default-pages.md#account)。

验收：验证不同用户可见字段、只读映射属性和回到应用后的新声明，确认账户应用没有使用业务应用的管理凭据。
