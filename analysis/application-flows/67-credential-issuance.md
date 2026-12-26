# 67｜钱包通过授权码领取凭证

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**钱包需要用户明确同意后才可取得指定的可验证凭证**

- 入口：`/realms/{realm}/protocol/openid-connect/auth` → `/realms/{realm}/protocol/openid-connect/token` → `/realms/{realm}/protocol/oid4vc/credential`。
- 前提：OID4VCI 预览，钱包是获准的 OIDC 客户端，凭证配置与证明策略已就绪。
- 结果：钱包取得签发方返回的凭证。

## 背景介绍

钱包知道可以领取某种凭证时，签发方还可能需要现场核实用户身份与领取意愿。
在这个 OID4VCI 预览场景中，授权码流程给钱包的是申请签发的资格，真正交付给用户的凭证来自后续签发请求。

## 使用场景

- **首次领取员工证**：员工从[门户邀约](66-credential-offer.md)进入钱包，在浏览器中完成单位要求的登录和同意，再由钱包按签发方要求提交证明并接收员工证。
- **钱包主动申请证件**：在联调环境中，钱包从受信的签发方元数据中选择支持的证件类型，用户只批准本次申请；若前面已经核准资格，则可对照[预授权流程](68-credential-preauthorized.md)。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2 | [OpenID4VCI 1.0](../standards/oid4vci.md) [§12.2.2](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-12.2.2) | 根据 Credential Issuer Identifier 构造签发方元数据地址，`.well-known` 在发行者路径之前 |
| 4 | [RFC 8414 · 授权服务器元数据](../standards/rfc-8414.md) [§3.1](https://www.rfc-editor.org/rfc/rfc8414.html#section-3.1)；[OpenID4VCI 1.0](../standards/oid4vci.md) [§12.3](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-12.3) | 查询 OAuth 授权服务器元数据，不要沿用 OIDC Discovery 的路径拼接规则 |
| 7、16 | [OpenID4VCI 1.0](../standards/oid4vci.md) [§5.1](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-5.1)、[§6.1](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-6.1)；[RFC 7636 · PKCE](../standards/rfc-7636.md) [§4.3](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.3)、[§4.5](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.5) | 申请可签发的凭证配置并按授权码流程换得访问资格，PKCE 关联两次请求 |
| 7 | 对照：[RFC 9396 · RAR](../standards/rfc-9396.md) [§2](https://www.rfc-editor.org/rfc/rfc9396.html#section-2)、[§3](https://www.rfc-editor.org/rfc/rfc9396.html#section-3) | 显式传 `authorization_details` 时才涉及结构化授权，使用范围表示需求是另一种选择 |
| 9、11、13 | [KC · 同意记录](../business-domains/13-consent.md) | 钱包触发的浏览器认证与同意页面由本域实现，不是钱包直接调用的签发接口 |
| 18、21、24 | [OpenID4VCI 1.0](../standards/oid4vci.md) [§7](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-7)、[§8.2](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-8.2)、[§8.3](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#section-8.3) | 按证明要求获取 nonce，向 Credential Endpoint 提交请求，成功响应才交付凭证 |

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
    L->>K: GET /.well-known/openid-credential-issuer/realms/{realm}<br/>ServerMetadataResource.getWellKnown()<br/>查询可签发的凭证及证明要求<br/>〔OID4VCI〕
    K-->>L: 返回签发方元数据与授权服务器信息
    L->>K: GET /.well-known/oauth-authorization-server/realms/{realm}<br/>ServerMetadataResource.getWellKnown()<br/>查询授权与令牌端点，本例授权服务器也在本域<br/>〔RFC 8414 · OID4VCI〕
    K-->>L: 返回授权服务器能力
    L->>B: 发起带 PKCE 的授权请求及所需凭证范围
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>带 PKCE、范围或相应的授权详情<br/>〔OID4VCI · RFC 7636〕
    opt 需要用户登录
        K-->>B: 返回认证表单
        B->>K: POST /realms/{realm}/login-actions/authenticate<br/>LoginActionsService.authenticateForm()<br/>提交登录<br/>〔KC〕
    end
    opt 本次要求授权确认
        K-->>B: 引导用户进入确认页
        B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>获取待授权内容<br/>〔KC〕
        K-->>B: 展示凭证相关授权
        B->>K: POST /realms/{realm}/login-actions/consent<br/>LoginActionsService.processConsent()<br/>用户批准本次申请<br/>〔KC〕
    end
    K-->>B: OIDCLoginProtocol.authenticated()<br/>允许时 302 返回授权码
    B->>L: 打开 {钱包登记的回调 URI}，核对本次事务
    L->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>授权码、code_verifier 与钱包客户端信息<br/>〔OID4VCI · RFC 7636〕
    K-->>L: 返回可用于签发的访问资格
    opt 配置要求持有者证明
        L->>K: POST /realms/{realm}/protocol/oid4vc/nonce<br/>OID4VCIssuerEndpoint.getCNonce()<br/>获取凭证证明所需的挑战值<br/>〔OID4VCI〕
        K-->>L: 返回签发证明使用的 nonce
        L->>L: 由钱包生成适用证明
    end
    L->>K: POST /realms/{realm}/protocol/oid4vc/credential<br/>OID4VCIssuerEndpoint.requestCredential()<br/>提交访问令牌、凭证请求和适用的持有者证明<br/>〔OID4VCI〕
    K->>S: 核对资格、配置与必要的用户数据
    K->>K: JwtProofValidator.validateProof()<br/>以 JWT 证明为例，通过验证后按格式签发
    K-->>L: 返回实际凭证结果<br/>〔OID4VCI〕
    L-->>U: 成功保存后再报告领取完成
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /.well-known/openid-credential-issuer/realms/{realm}` | [ServerMetadataResource.getWellKnown()](../../services/src/main/java/org/keycloak/services/resources/ServerMetadataResource.java#L60) → [OID4VCIssuerWellKnownProvider.getIssuerMetadata()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerWellKnownProvider.java#L132) |
| 4 | `GET /.well-known/oauth-authorization-server/realms/{realm}` | [ServerMetadataResource.getWellKnown()](../../services/src/main/java/org/keycloak/services/resources/ServerMetadataResource.java#L60) → [OIDCWellKnownProvider.getConfig()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCWellKnownProvider.java#L106) |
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

图中假设服务部署在站点根路径，发行者地址包含 `/realms/{realm}`。
第 2、4 步都将各自的 `.well-known` 名称放在发行者路径之前，这和 [OIDC Discovery](../standards/oidc-discovery.md) 的追加方式不同。
旧地址 `/realms/{realm}/.well-known/openid-credential-issuer` 是 [Keycloak 标记为弃用的兼容入口](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerWellKnownProvider.java#L588)。
授权阶段的访问令牌只允许继续请求签发，凭证端点才交付目标凭证。
`authorization_details` 可携带结构化凭证申请，按已支持的配置和范围处理。
凭证请求中的证明 nonce 与 OIDC 登录的 nonce 不是同一个用途。

## 源码与验证

- [OID4VCIssuerWellKnownProvider.getIssuerMetadata()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerWellKnownProvider.java#L132)、[JwtProofValidator.validateProof()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/keybinding/JwtProofValidator.java#L93) 与 [OID4VCIssuerEndpoint.requestCredential()](../../services/src/main/java/org/keycloak/protocol/oid4vc/issuance/OID4VCIssuerEndpoint.java#L785)。
- 参考 [OID4VCIssuerEndpointTest.testCredentialIssuanceWithAuthZCodeFlow()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/OID4VCIssuerEndpointTest.java#L242) 与 [OID4VCAuthorizationDetailsFlowTestBase.testAuthorizationDetails_OnAuthRequest()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/issuance/signing/OID4VCAuthorizationDetailsFlowTestBase.java#L51)。

验收：验证授权成功但证明不符合要求时不把操作记为签发成功，并检查钱包中实际得到的类型与用户选择一致。
