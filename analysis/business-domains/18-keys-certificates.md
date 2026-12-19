# 18｜密钥、证书与信任管理

[业务领域总览](README.md) · [源码阅读指南](../README.md) · [仓库专题指南](../../docs/guides/server-admin/partials/configuring-realms/keys.adoc)

**怎样轮换 Realm 签名密钥，同时让正常生命周期内的旧令牌仍可被验证？**

先确定正在轮换的是哪一种材料，错误地把 TLS 证书替换当作令牌签名密钥轮换，会得到完全不同的结果。

| 材料 | 谁使用 | 修改后重点检查 |
| --- | --- | --- |
| Realm 签名密钥 | Keycloak 签发令牌，应用通过 JWKS 获取验证公钥 | 新令牌头 `kid`、公钥集合和旧令牌的验证窗口 |
| HTTPS 证书与私钥 | 浏览器或客户端访问 Keycloak 的 TLS 连接 | 主机名、链与到期时间，见 [TLS 指南](../../docs/guides/server/enabletls.adoc) |
| 出站信任库 | Keycloak 连接 LDAP、上游 IdP 等远端服务 | 是否信任目标证书链，见 [信任库](../../docs/guides/server/keycloak-truststore.adoc) |
| 客户端密钥或证书 | 应用向 Keycloak 证明自己的身份 | 新旧客户端认证方式的切换和退役，不能拿 Realm 私钥替代 |

## 一次计划轮换

1. 在 **Realm settings → Keys** 查看现有 Provider、用途和算法，记录当前公钥标识及验证方缓存策略，不导出私钥。
2. 在隔离环境添加同用途的新密钥提供商，以优先级让新签发选中新密钥；对照 [DefaultKeyManager.getActiveKey()](../../services/src/main/java/org/keycloak/keys/DefaultKeyManager.java#L59) 的选择过程。
3. 通过发现文档取得 `jwks_uri`，从 [OIDCLoginProtocolService.certs()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L203) 和 [JWKSServerUtils.getRealmJwks()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/JWKSServerUtils.java#L38) 核对公开材料，确认消费方能处理多个 `kid`。
4. 让旧密钥在计划的兼容期内仍可用于验证，再按旧令牌、身份 Cookie、离线使用和缓存窗口决定退役时间。

## 验收与边界

管理侧 `GET /admin/realms/{realm}/keys` 返回 [KeyResource.getKeyMetadata()](../../services/src/main/java/org/keycloak/services/resources/admin/KeyResource.java#L66) 组织的元数据，并非私钥下载服务。
对照 [KeyRotationTest.testTokens()](../../tests/base/src/test/java/org/keycloak/tests/keys/KeyRotationTest.java#L120) 与 [KeyRotationTest.testIdentityCookie()](../../tests/base/src/test/java/org/keycloak/tests/keys/KeyRotationTest.java#L89)，分别检查轮换前后令牌和浏览器登录连续性。
计划轮换与疑似密钥泄露的应急处置不同，后者不能机械地按平滑轮换继续信任旧密钥，应按事件响应计划处理受影响会话和验证方缓存。

关联领域：[11 令牌签发、刷新与撤销](11-tokens.md) · [17 安全防护与异常登录处置](17-security.md) · [25 管理权限、配置与交付](25-administration.md)。
