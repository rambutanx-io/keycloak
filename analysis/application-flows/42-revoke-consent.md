# 42｜撤回应用同意与断开应用访问

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户在账户中心收回对某个客户端的长期授权**

- 入口：账户中心 → `DELETE R/account/applications/{clientId}/consent`。
- 前提：使用账户控制台或获准的账户 API，上下文必须指向当前用户和指定应用。
- 结果：删除对应同意并处理相关离线访问和会话。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant R as 下游应用
    U->>B: 在账户中心查看已授权应用
    B->>K: GET R/account/applications，使用账户 API 上下文
    K->>S: 读取当前用户的应用、同意与会话关联
    K-->>B: 返回可管理列表
    U->>B: 选择指定应用并确认撤销
    B->>K: DELETE R/account/applications/{clientId}/consent
    K->>K: 校验当前用户的管理权限并解析客户端
    K->>S: 尝试撤销同意与对应离线资格
    opt 实际撤销了同意
        K->>R: 按适用协议通知客户端注销
        K->>K: 调用协议提供商的同意撤销回调
    end
    K-->>B: 返回操作结果
    B->>K: 重新读取授权记录
    K-->>B: 反馈当前状态，不承诺删除第三方已保存数据
```

## 关键判断与应用处理

只想结束该应用会话时另有 `/applications/{clientId}/sessions`。
撤销同意的实现还尝试撤销离线访问，不能简化成仅删除一行记录。
已经同步到第三方的数据需要应用自身处理。

## 源码与验证

- [AccountRestService.revokeConsent()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L377) → [UserConsentManager.revokeConsentToClient()](../../services/src/main/java/org/keycloak/services/managers/UserConsentManager.java#L48) → [UserSessionManager.revokeOfflineToken()](../../services/src/main/java/org/keycloak/services/managers/UserSessionManager.java#L102)。
- 参照 [UserConsentModelTest.revokeTest()](../../tests/base/src/test/java/org/keycloak/tests/model/UserConsentModelTest.java#L277) 与 [AccountRestService.applications()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L575)。

验收：先给两个应用授予同意，只撤销其中一个，验证另一应用仍保留原本应有的访问关系。
