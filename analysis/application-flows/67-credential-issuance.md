# 67｜钱包通过授权码领取凭证

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**钱包需要用户明确同意后才可取得指定的可验证凭证**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` → `/realms/{realm}/protocol/openid-connect/token` → `/realms/{realm}/protocol/oid4vc/credential`。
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
    L->>K: GET /realms/{realm}/.well-known/openid-credential-issuer<br/>RealmsResource.getWellKnown()<br/>查询可签发的凭证及证明要求
    K-->>L: 返回签发方元数据与授权服务器信息
    L->>K: GET /realms/{realm}/.well-known/oauth-authorization-server<br/>RealmsResource.getWellKnown()<br/>查询授权与令牌端点，本例授权服务器也在本域
    K-->>L: 返回授权服务器能力
    L->>B: 发起带 PKCE 的授权请求及所需凭证范围
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>带 PKCE、范围或相应的授权详情
    opt 需要用户登录
        K-->>B: 返回认证表单
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交登录
    end
    opt 本次要求授权确认
        K-->>B: 引导用户进入确认页
        B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>获取待授权内容
        K-->>B: 展示凭证相关授权
        B->>K: POST /realms/{realm}/login-actions/consent<br/>LoginActionsService.processConsent()<br/>用户批准本次申请
    end
    K-->>B: OIDCLoginProtocol.authenticated()<br/>允许时 302 返回授权码
    B->>L: 打开 {钱包登记的回调 URI}，核对本次事务
    L->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>授权码、code_verifier 与钱包客户端信息
    K-->>L: 返回可用于签发的访问资格
    opt 配置要求持有者证明
        L->>K: POST /realms/{realm}/protocol/oid4vc/nonce<br/>OID4VCIssuerEndpoint.getCNonce()<br/>获取凭证证明所需的挑战值
        K-->>L: 返回签发证明使用的 nonce
        L->>L: 由钱包生成适用证明
    end
    L->>K: POST /realms/{realm}/protocol/oid4vc/credential<br/>OID4VCIssuerEndpoint.requestCredential()<br/>提交访问令牌、凭证请求和适用的持有者证明
    K->>S: 核对资格、配置与必要的用户数据
    K->>K: JwtProofValidator.validateProof()<br/>以 JWT 证明为例，通过验证后按格式签发
    K-->>L: 返回实际凭证结果
    L-->>U: 成功保存后再报告领取完成
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/.well-known/openid-credential-issuer` | [RealmsResource.getWellKnown()](../../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L231) → [OID4VCIssuerWellKnownProvider.getIssuerMetadata()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerWellKnownProvider.java#L132) |
| 4 | `GET /realms/{realm}/.well-known/oauth-authorization-server` | [RealmsResource.getWellKnown()](../../services/src/main/java/org/keycloak/services/resources/RealmsResource.java#L231) → [OIDCWellKnownProvider.getConfig()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCWellKnownProvider.java#L106) |
| 7 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AuthorizationEndpointChecker.checkAuthorizationDetails()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L281) |
| 9 | `POST /realms/{realm}/login-actions/authenticate` | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407) → [AuthenticationProcessor.authenticationAction()](../../services/src/main/java/org/keycloak/authentication/AuthenticationProcessor.java#L1057) |
| 11 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [AuthenticationManager.nextActionAfterAuthentication()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1111) |
| 13 | `POST /realms/{realm}/login-actions/consent` | [LoginActionsService.processConsent()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1070) |
| 16 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |
| 18 | `POST /realms/{realm}/protocol/oid4vc/nonce` | [OID4VCIssuerEndpoint.getCNonce()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L342) |
| 21 | `POST /realms/{realm}/protocol/oid4vc/credential` | [OID4VCIssuerEndpoint.requestCredential()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L785) → [JwtProofValidator.validateProof()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/keybinding/JwtProofValidator.java#L93) |

图中其他断点：

- 第 14 步：[OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。

## 关键判断与应用处理

授权阶段的访问令牌只允许继续请求签发，凭证端点才交付目标凭证。
`authorization_details` 可携带结构化凭证申请，按已支持的配置和范围处理。
凭证请求中的证明 nonce 与 OIDC 登录的 nonce 不是同一个用途。

## 源码与验证

- [OID4VCIssuerWellKnownProvider.getIssuerMetadata()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerWellKnownProvider.java#L132)、[JwtProofValidator.validateProof()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/keybinding/JwtProofValidator.java#L93) 与 [OID4VCIssuerEndpoint.requestCredential()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L785)。
- 参考 [OID4VCIssuerEndpointTest.testCredentialIssuanceWithAuthZCodeFlow()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/OID4VCIssuerEndpointTest.java#L242) 与 [OID4VCAuthorizationDetailsFlowTestBase.testAuthorizationDetails_OnAuthRequest()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/issuance/signing/OID4VCAuthorizationDetailsFlowTestBase.java#L51)。

验收：验证授权成功但证明不符合要求时不把操作记为签发成功，并检查钱包中实际得到的类型与用户选择一致。
