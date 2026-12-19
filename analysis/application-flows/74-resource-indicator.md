# 74｜指定目标资源与结构化授权请求

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**一个客户端能访问多个服务，怎样明确这次申请的资源和权限细节？**

- 入口：授权请求的 `resource` 或 `authorization_details`。
- 前提：`RESOURCE_INDICATORS` 为实验特性，RAR 还需要匹配 `type` 的详情处理器，这两个扩展可以单独使用。
- 结果：签发方按支持的参数和策略限制授权结果。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant A as 业务 API
    C->>C: 根据业务操作选择目标服务或结构化权限
    C->>B: 构造授权请求及本次事务
    B->>K: GET O/auth，提交已启用的扩展参数
    K->>K: 校验请求并按 type 查找相应处理器
    K->>S: 保存获受理的原始授权上下文
    K-->>B: 展示适用的认证与授权页面
    B->>K: 完成用户交互
    K-->>B: 回调授权码
    B->>C: 交付授权结果
    C->>K: POST O/token，按约定提交目标或授权详情
    K->>S: 恢复并核对原始授权数据
    alt 目标或详情不匹配
        K-->>C: 返回相应的授权错误
    else 允许签发
        K-->>C: 输出符合目标和范围约束的令牌
        C->>A: 提交令牌，仍由资源方检查授权
    end
```

## 关键判断与应用处理

`scope` 表达范围，`resource` 指定目标，`authorization_details` 描述结构化的申请。
本实现会比较授权时保存的目标与换码时的目标，不能假设允许任意多资源。
二者不是同时强制的参数，也不会自行创建业务权限。

## 源码与验证

- [AuthorizationEndpointChecker.checkValidResource()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpointChecker.java#L303) → [ResourceIndicatorsPostProcessor.process()](../../services/src/main/java/org/keycloak/protocol/oidc/resourceindicators/ResourceIndicatorsPostProcessor.java#L21)，详情处理看 [AuthorizationDetailsProcessorManager.processAuthorizationDetails()](../../services/src/main/java/org/keycloak/protocol/oidc/rar/AuthorizationDetailsProcessorManager.java#L31)。
- 参考 [ResourceIndicatorsTest.testValidResourceByUrl()](../../tests/base/src/test/java/org/keycloak/tests/oauth/ResourceIndicatorsTest.java#L74) 和 [OID4VCAuthorizationDetailsFlowTestBase.testAuthorizationDetails_OnAuthRequest()](../../tests/base/src/test/java/org/keycloak/tests/oid4vc/issuance/signing/OID4VCAuthorizationDetailsFlowTestBase.java#L51)。

验收：比较指定不同目标时的 `aud`，并对照受支持的详情处理器查看声明，未满足条件时不得静默扩大权限。
