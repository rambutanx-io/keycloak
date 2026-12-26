# 42｜撤回应用同意与断开应用访问

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**用户在账户中心收回对某个客户端的长期授权**

- 入口：账户中心 → `DELETE /realms/{realm}/account/applications/{clientId}/consent`。
- 前提：使用账户控制台或获准的账户 API，上下文必须指向当前用户和指定应用。
- 结果：删除对应同意并处理相关离线访问和会话。

## 背景介绍

用户可能已经卸载第三方应用，却仍在账户中心看到以前批准过的数据访问范围。
此时用户关心的是撤回对该应用的授权关系，即使自己已经拿不到应用保存的令牌，也能从统一账户入口管理同意记录。

## 使用场景

- **停用外部报表工具**：用户找到曾获准读取订单的报表客户端，撤回同意并核对后续离线同步是否停止，历史导出文件另向工具提供方处理。
- **只断开其中一个应用**：用户保留日历接入但收回通讯录工具的权限，按客户端分别核对结果；如果只是暂时退出应用而保留同意，则看[结束指定应用会话](46-session-end.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、6、8、12 | [KC · 账户 API](../../docs/guides/server-admin/account-console.adoc) | 浏览和删除同意记录使用当前用户的账户 API，不等于 RFC 7009 的令牌撤销请求 |
| 9 | [OIDC Back-Channel Logout 1.0](../standards/oidc-backchannel.md) [§2.5](https://openid.net/specs/openid-connect-backchannel-1_0.html#rfc.section.2.5) | 在配置并实际触发 OIDC 后通道时，下游接收 `logout_token`，其余注销实现不一定适用 |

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
    B->>K: GET /realms/{realm}/account/applications<br/>AccountRestService.applications()<br/>使用当前用户的账户 API 上下文<br/>〔KC〕
    K->>S: 读取当前用户的应用、同意与会话关联
    K-->>B: 返回可管理列表
    U->>B: 选择指定应用并确认撤销
    B->>K: DELETE /realms/{realm}/account/applications/{clientId}/consent<br/>AccountRestService.revokeConsent()<br/>指定目标客户端标识<br/>〔KC〕
    K->>K: 校验当前用户的管理权限并解析客户端
    K->>S: UserConsentManager.revokeConsentToClient()<br/>尝试撤销同意及对应的离线资格<br/>〔KC〕
    opt 实际撤销了同意
        K->>R: POST {应用登记的后通道注销地址}（如已配置）<br/>OIDCLoginProtocol.backchannelLogout()<br/>〔Back-Channel Logout〕
        K->>K: 调用协议提供商的同意撤销回调
    end
    K-->>B: 204 操作已处理
    B->>K: GET /realms/{realm}/account/applications/{clientId}/consent<br/>AccountRestService.getConsent()<br/>重新读取同意记录<br/>〔KC〕
    K-->>B: 无同意记录时返回 204，不表示第三方数据已删除
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/account/applications` | [AccountRestService.applications()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L575) |
| 6 | `DELETE /realms/{realm}/account/applications/{clientId}/consent` | [AccountRestService.revokeConsent()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L377) → [UserConsentManager.revokeConsentToClient()](../../services/src/main/java/org/keycloak/services/managers/UserConsentManager.java#L48) |
| 12 | `GET /realms/{realm}/account/applications/{clientId}/consent` | [AccountRestService.getConsent()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L351) → [UserConsentManager.getConsentByClient()](../../services/src/main/java/org/keycloak/services/managers/UserConsentManager.java#L94) |

图中其他断点：

- 第 9 步：[OIDCLoginProtocol.backchannelLogout()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L485)。

## 关键判断与应用处理

只想结束该应用会话时另有 `/applications/{clientId}/sessions`。
撤销同意的实现还尝试撤销离线访问，不能简化成仅删除一行记录。
已经同步到第三方的数据需要应用自身处理。

## 源码与验证

- [AccountRestService.revokeConsent()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L377) → [UserConsentManager.revokeConsentToClient()](../../services/src/main/java/org/keycloak/services/managers/UserConsentManager.java#L48) → [UserSessionManager.revokeOfflineToken()](../../services/src/main/java/org/keycloak/services/managers/UserSessionManager.java#L102)。
- 参照 [UserConsentModelTest.revokeTest()](../../tests/base/src/test/java/org/keycloak/tests/model/UserConsentModelTest.java#L277) 与 [AccountRestService.applications()](../../services/src/main/java/org/keycloak/services/resources/account/AccountRestService.java#L575)。

验收：先给两个应用授予同意，只撤销其中一个，验证另一应用仍保留原本应有的访问关系。
