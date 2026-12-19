# 67｜钱包通过授权码领取凭证

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**钱包需要用户明确同意后才可取得指定的可验证凭证**

- 入口：`O/auth` → `O/token` → `R/protocol/oid4vc/credential`。
- 前提：OID4VCI 预览，钱包是获准的 OIDC 客户端，凭证配置与证明策略已就绪。
- 结果：钱包取得签发方返回的凭证。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant L as 钱包
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    U->>L: 选择希望领取的员工凭证
    L->>K: 读取签发方和授权服务器元数据
    K-->>L: 返回凭证配置、端点与证明要求
    L->>B: 发起带 PKCE 的授权请求及所需凭证范围
    B->>K: GET O/auth，按请求进行用户认证与授权确认
    K-->>B: 允许时返回授权码
    B->>L: 由钱包接收回调并核对事务
    L->>K: POST O/token，授权码与 verifier
    K-->>L: 返回可用于签发的访问资格
    opt 配置要求持有者证明
        L->>K: POST R/protocol/oid4vc/nonce
        K-->>L: 返回签发证明使用的 nonce
        L->>L: 由钱包生成适用证明
    end
    L->>K: POST R/protocol/oid4vc/credential，访问令牌与凭证请求
    K->>S: 核对资格、配置与必要的用户数据
    K->>K: 验证证明后按格式签发或返回错误
    K-->>L: 返回实际凭证结果
    L-->>U: 成功保存后再报告领取完成
```

## 关键判断与应用处理

授权阶段的访问令牌只允许继续请求签发，凭证端点才交付目标凭证。
`authorization_details` 可携带结构化凭证申请，按已支持的配置和范围处理。
凭证请求中的证明 nonce 与 OIDC 登录的 nonce 不是同一个用途。

## 源码与验证

- [OID4VCIssuerWellKnownProvider.getIssuerMetadata()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerWellKnownProvider.java#L132)、[JwtProofValidator.validateProof()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/keybinding/JwtProofValidator.java#L93) 与 [OID4VCIssuerEndpoint.requestCredential()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L785)。
- 参考 [OID4VCIssuerEndpointTest.testCredentialIssuanceWithAuthZCodeFlow()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/OID4VCIssuerEndpointTest.java#L242) 与 [OID4VCAuthorizationDetailsFlowTestBase.testAuthorizationDetails_OnAuthRequest()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/issuance/signing/OID4VCAuthorizationDetailsFlowTestBase.java#L51)。

验收：验证授权成功但证明不符合要求时不把操作记为签发成功，并检查钱包中实际得到的类型与用户选择一致。
