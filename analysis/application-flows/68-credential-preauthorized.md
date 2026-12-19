# 68｜预授权码领取凭证

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**签发方已预先核准资格，钱包如何按邀约领取？**

- 入口：`O/token` 的 `pre-authorized_code` 分支。
- 前提：实验性，仅用于隔离验证，除 OID4VCI 之外还需开启预授权特性，REST 创建邀约另有开关。
- 结果：钱包取得限于本次签发的访问资格，再申请凭证。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant G as 管理服务
    participant K as Keycloak
    participant O as 一次性数据存储
    participant U as 用户
    participant L as 钱包
    G->>K: 通过获准渠道为目标用户建立预授权邀约
    K->>O: 保存资格、有效期及关联信息
    K-->>G: 返回受控邀约引用
    G->>U: 通过约定渠道交付邀约
    U->>L: 让钱包读取邀约
    L->>K: 获取本次 Credential Offer 与发行者能力
    K-->>L: 返回预授权 Grant 说明
    opt 需要交易确认
        U->>L: 按要求完成额外确认
    end
    L->>K: POST O/token，预授权码与要求的客户端材料
    K->>O: 验证状态、期限和必要条件，通过后标记使用
    alt 已失效或条件不满足
        K-->>L: 拒绝兑换，不调用凭证端点
    else 兑换成功
        K-->>L: 返回访问令牌
        L->>K: 请求具体凭证并按策略出示证明
        K-->>L: 返回凭证或签发错误
    end
```

## 关键判断与应用处理

此码不是 OIDC 浏览器授权码，也不是设备登录用户码。
按邀约与策略可能需要独立交易码或客户端证明。
[当前指南](../../docs/guides/server-admin/oid4vci.adoc#L105) 明确该功能不用于生产。

## 源码与验证

- [PreAuthorizedCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/PreAuthorizedCodeGrantType.java#L81) → [PreAuthorizedCodeGrantType.verifyPreAuthCode()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/PreAuthorizedCodeGrantType.java#L301) → [OID4VCIssuerEndpoint.requestCredential()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L785)。
- 参考 [OID4VCJWTIssuerEndpointPreAuthTest.testCredentialIssuancePreAuth()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/preauth/OID4VCJWTIssuerEndpointPreAuthTest.java#L65) 和 [PreAuthorizedCodeGrantTypeTest.shouldAcceptOfferWithinConfiguredLifespan()](../../services/src/test/java/org/keycloak/protocol/oidc/grants/PreAuthorizedCodeGrantTypeTest.java#L30)。

验收：验证邀约到期和正常领取两个路径，分别核对访问令牌和最终凭证，不能把邀约已下载等同于完成兑换。
