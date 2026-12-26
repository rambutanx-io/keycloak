# 75｜CIMD 与按 URL 标识的客户端接入

[所有场景](README.md) · [路径与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用尚未预先登记，如何在策略允许时通过元数据建立客户端关系？**

- 入口：`/realms/{realm}/protocol/openid-connect/auth`，`client_id` 为受信元数据文档 URL。
- 前提：实验性 `CIMD`，需显式配置客户端策略、可信来源与元数据要求。
- 结果：受理并解析客户端，或阻止进入登录。

## 背景介绍

工具生态中的客户端可能由不同团队独立发布，授权服务器在第一次看到请求时还没有它的本地登记信息。
实验性的客户端标识元数据文档（CIMD）允许服务器按受控策略读取客户端发布的描述，是否接纳这些声明仍由服务器决定。

## 使用场景

- **新工具首次接入**：在隔离环境中，获准的 MCP 客户端以元数据文档地址标识自己，Keycloak 核实来源和回调条件后才让用户决定是否授权访问工具服务。
- **对比客户端接入方式**：平台团队验证客户端发布信息变更后的刷新行为；若组织要求安装程序先提交资料并取得分配的标识，则应选择[动态客户端注册](02-client-registration.md)或预登记。

<a id="specs"></a>

## 标准与规范对照

| 步骤 | 实现专题与规范原文 | 对应的消息与边界 |
| --- | --- | --- |
| 2、6、8 | [Client ID Metadata Document（草案 -00）](../standards/oauth-cimd.md) [§3](https://www.ietf.org/archive/id/draft-ietf-oauth-client-id-metadata-document-00.html#section-3)、[§4.1](https://www.ietf.org/archive/id/draft-ietf-oauth-client-id-metadata-document-00.html#section-4.1)、[§4.5](https://www.ietf.org/archive/id/draft-ietf-oauth-client-id-metadata-document-00.html#section-4.5) | `client_id` 是元数据 URL，由授权服务器按受信策略读取；这里按仓库清单引用的草案 -00 标注，功能为实验性 |
| 5、9 | [KC · 客户端策略](../../docs/guides/server-admin/managing-clients.adoc) | 元数据缓存和持久化客户端记录由当前 Provider 决定，不能假定每次授权都重新下载 |
| 11、14 | [KC · 同意记录](../business-domains/13-consent.md) | 本域展示和处理同意页面，元数据发现不意味着得到用户批准 |
| 15、16、17 | [RFC 6749 · OAuth 2.0](../standards/rfc-6749.md) [§4.1.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2)、[§4.1.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.3) | 元数据被接受之后，应用仍须完成授权事务和换码 |

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant U as 用户
    C->>B: 发起以元数据 URL 为 client_id 的授权
    B->>K: GET /realms/{realm}/protocol/openid-connect/auth<br/>AuthorizationEndpoint.buildGet()<br/>client_id 为获准的元数据 URL<br/>〔CIMD 草案〕
    K->>K: AbstractClientIdMetadataDocumentExecutor.verifyAuthorizationRequest()<br/>先检查当前请求和客户端策略
    alt 请求未命中允许策略或地址不合规
        K-->>B: 终止，不向不可信回调发送结果
    else 策略允许
        K->>S: AbstractPersistentClientIdMetadataDocumentProvider.determineFetchOperation()<br/>判定创建、刷新或复用元数据<br/>〔KC〕
        opt 需要获取受信文档
            K->>C: GET {受信 client_id URL}（客户端发布的地址）<br/>AbstractClientIdMetadataDocumentExecutor.fetchClientMetadata()<br/>〔CIMD 草案〕
            C-->>K: 返回客户端声明
            K->>K: AbstractClientIdMetadataDocumentExecutor.verifyClientMetadata()<br/>核对客户端属性与回调条件<br/>〔CIMD 草案〕
            K->>S: 保存或更新符合策略的配置<br/>〔KC〕
        end
        K-->>B: 完成身份认证后，本例需要用户同意
        B->>K: GET /realms/{realm}/login-actions/required-action<br/>LoginActionsService.requiredActionGET()<br/>进入待授权步骤<br/>〔KC〕
        K-->>B: 展示申请的范围
        U->>B: 决定是否继续
        B->>K: POST /realms/{realm}/login-actions/consent<br/>LoginActionsService.processConsent()<br/>提交决定<br/>〔KC〕
        K-->>B: 返回授权码或拒绝结果<br/>〔RFC 6749〕
        opt 已取得 code 并验证回调
            B->>C: GET /callback（应用示例）<br/>〔RFC 6749〕
            C->>K: POST /realms/{realm}/protocol/openid-connect/token<br/>TokenEndpoint.processGrantRequest()<br/>→ AuthorizationCodeGrantType.process()<br/>按标准授权码流程换码<br/>〔RFC 6749〕
            K-->>C: 返回令牌或错误
        end
    end
```

## HTTP 请求与源码断点

| 步骤 | Keycloak 请求 | Java 入口与关键处理方法 |
| --- | --- | --- |
| 2 | `GET /realms/{realm}/protocol/openid-connect/auth` | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122) → [AbstractClientIdMetadataDocumentExecutor.verifyAuthorizationRequest()](../../services/src/main/java/org/keycloak/protocol/oauth2/cimd/clientpolicy/executor/AbstractClientIdMetadataDocumentExecutor.java#L493) |
| 11 | `GET /realms/{realm}/login-actions/required-action` | [LoginActionsService.requiredActionGET()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1202) → [AuthenticationManager.nextActionAfterAuthentication()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1111) |
| 14 | `POST /realms/{realm}/login-actions/consent` | [LoginActionsService.processConsent()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1070) |
| 17 | `POST /realms/{realm}/protocol/openid-connect/token` | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129) → [AuthorizationCodeGrantType.process()](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L77) |

图中其他断点：

- 第 6 步：[AbstractClientIdMetadataDocumentExecutor.fetchClientMetadata()](../../services/src/main/java/org/keycloak/protocol/oauth2/cimd/clientpolicy/executor/AbstractClientIdMetadataDocumentExecutor.java#L629)。
- 第 8 步：[AbstractClientIdMetadataDocumentExecutor.verifyClientMetadata()](../../services/src/main/java/org/keycloak/protocol/oauth2/cimd/clientpolicy/executor/AbstractClientIdMetadataDocumentExecutor.java#L699)。

## 关键判断与应用处理

这是授权服务器按受控配置读取客户端发布的信息，与 [02 动态注册客户端](02-client-registration.md) 的主动注册方向不同。
元数据被识别不代表用户已经授权。
MCP 客户端使用该能力时，工具服务仍要单独验证目标受众。

## 源码与验证

- [AbstractClientIdMetadataDocumentExecutor.verifyAuthorizationRequest()](../../services/src/main/java/org/keycloak/protocol/oauth2/cimd/clientpolicy/executor/AbstractClientIdMetadataDocumentExecutor.java#L493) 与 [AbstractPersistentClientIdMetadataDocumentProvider.determineFetchOperation()](../../services/src/main/java/org/keycloak/protocol/oauth2/cimd/provider/AbstractPersistentClientIdMetadataDocumentProvider.java#L106)。
- 参考 [ClientIdMetadataDocumentTest.testClientIdMetadataDocumentExecutorForPublicClient()](../../tests/base/src/test/java/org/keycloak/tests/client/policies/ClientIdMetadataDocumentTest.java#L362) 和 [CIMD 专题](../standards/oauth-cimd.md)。

验收：在专用测试域核对允许的应用、未获批准的来源及客户端配置更新，不以首次成功发现代替后续策略检查。
