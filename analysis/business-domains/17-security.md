# 17｜安全防护与异常登录处置

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/threat-mitigation.adoc)

**员工无法登录时，怎样区分账号停用、临时锁定、凭据错误和额外认证要求？**

登录失败是外部现象，运维人员需要根据可信的内部状态选择处置方式。
用户页面可以刻意使用相同错误文案以减少账号信息泄露，不能只凭提示判断账号是否存在。

## 分层配置

| 控制点 | 建议做法 | 观察对象 |
| --- | --- | --- |
| 网络入口 | 使用 TLS、明确可信代理和主机名，限制管理端点暴露范围 | 发行者、回调基础 URL、来源地址是否正确 |
| 认证入口 | 按风险配置第二因素，核对恢复路径与常规登录要求相称 | 用户当前凭据、待执行动作和有效认证等级 |
| 失败处置 | 在 **Realm settings → Security defenses** 明确选择登录失败防护模式及解锁流程 | 临时等待、永久锁定、管理员停用不能混用 |
| 客户端接入 | 通过 Client Policies 约束回调、PKCE 和授权类型 | 哪个客户端与哪项策略匹配，拒绝发生在哪个阶段 |

[当前指南](../../docs/guides/server-admin/partials/threat-mitigation/brute-force.adoc#L16) 说明暴力登录防护默认关闭；存在登录失败存储特性并不意味着已打开 Realm 的锁定策略。

## 从故障单反查源码

1. 由有权限的管理员通过 `GET /admin/realms/{realm}/attack-detection/brute-force/users/{userId}` 查状态，入口为 [AttackDetectionResource.bruteForceUserStatus()](../../services/src/main/java/org/keycloak/services/resources/admin/AttackDetectionResource.java#L89)。
2. 结合 [DefaultBruteForceProtector.failure()](../../services/src/main/java/org/keycloak/services/managers/DefaultBruteForceProtector.java#L72)、[DefaultBruteForceProtector.isTemporarilyDisabled()](../../services/src/main/java/org/keycloak/services/managers/DefaultBruteForceProtector.java#L237) 和 [DefaultBruteForceProtector.isPermanentlyLockedOut()](../../services/src/main/java/org/keycloak/services/managers/DefaultBruteForceProtector.java#L254) 区分暂时限制与持久状态。
3. 查看用户事件与管理员变更，若源头为 LDAP 或上游 IdP，还应在对应系统核对禁用状态与目录策略。
4. 经身份核验和审批后只恢复受影响的对象，再检查正常登录与审计记录，避免把临时解锁当作账号重新授权。

## 验收与边界

参考 [LoginFailureExpirationTest.testLoginFailureExpirationWithPermanentLockout()](../../tests/base/src/test/java/org/keycloak/tests/loginfailures/LoginFailureExpirationTest.java#L188) 区分失败记录过期与账号永久锁定，[LoginTest.testBrowserSecurityHeaders()](../../tests/base/src/test/java/org/keycloak/tests/forms/LoginTest.java#L177) 检查登录响应的安全头。
Keycloak 的账号级控制不能替代入口流量治理、上游身份系统的策略或应用自身的对象权限检查。

关联领域：[01 身份认证与单点登录](01-authentication.md) · [10 凭据、注册与账号恢复](10-credentials.md) · [16 事件、审计与外部监听器](16-events-auditing.md)。
