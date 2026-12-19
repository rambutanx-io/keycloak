# 75｜CIMD 与按 URL 标识的客户端接入

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**应用尚未预先登记，如何在策略允许时通过元数据建立客户端关系？**

- 入口：`O/auth`，`client_id` 为受信元数据文档 URL。
- 前提：实验性 `CIMD`，需显式配置客户端策略、可信来源与元数据要求。
- 结果：受理并解析客户端，或阻止进入登录。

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
    B->>K: 访问授权端点
    K->>K: 按可信客户端策略判断是否允许解析
    alt 请求未命中允许策略或地址不合规
        K-->>B: 终止，不向不可信回调发送结果
    else 策略允许
        K->>S: 查询已有元数据与缓存有效期
        opt 需要获取受信文档
            K->>C: 在服务端读取受信的客户端元数据文档
            C-->>K: 返回客户端声明
            K->>K: 检查注册属性和允许的回调
            K->>S: 保存或更新符合策略的配置
        end
        K-->>B: 按普通授权流程展示应用和请求范围
        U->>B: 决定是否继续
        B->>K: 提交授权操作
        K-->>B: 返回协议结果，客户端仍须完成标准换码
    end
```

## 关键判断与应用处理

这是授权服务器按受控配置读取客户端发布的信息，与 [02 动态注册客户端](02-client-registration.md) 的主动注册方向不同。
元数据被识别不代表用户已经授权。
MCP 客户端使用该能力时，工具服务仍要单独验证目标受众。

## 源码与验证

- [AbstractClientIdMetadataDocumentExecutor.verifyAuthorizationRequest()](../../services/src/main/java/org/keycloak/protocol/oauth2/cimd/clientpolicy/executor/AbstractClientIdMetadataDocumentExecutor.java#L493) 与 [AbstractPersistentClientIdMetadataDocumentProvider.determineFetchOperation()](../../services/src/main/java/org/keycloak/protocol/oauth2/cimd/provider/AbstractPersistentClientIdMetadataDocumentProvider.java#L106)。
- 参考 [ClientIdMetadataDocumentTest.testClientIdMetadataDocumentExecutorForPublicClient()](../../tests/base/src/test/java/org/keycloak/tests/client/policies/ClientIdMetadataDocumentTest.java#L362) 和 [CIMD 专题](../standards/oauth-cimd.md)。

验收：在专用测试域核对允许的应用、未获批准的来源及客户端配置更新，不以首次成功发现代替后续策略检查。
