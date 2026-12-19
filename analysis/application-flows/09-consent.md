# 09｜首次授权、增量授权与用户拒绝

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**第三方应用新增邮箱访问范围，用户能否拒绝？**

- 入口：`O/auth` 的 `scope`，可含 `prompt=consent`。
- 前提：客户端和范围正确配置同意要求及展示文字，用户知道正在授权哪个应用。
- 结果：同意后继续授权，拒绝时不颁发本次授权码。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    W-->>B: 302 到 O/auth，请求 openid profile email
    B->>K: 提交授权请求并建立或复用身份
    K->>S: 读取本次有效范围和既有同意
    alt 本次需要展示同意页
        K-->>B: 展示应用与待批准的数据范围
        U->>B: 决定接受或拒绝
        B->>K: POST L/consent，提交页面给出的交互上下文
    else 无需新增同意
        K->>K: 沿用有效的已有授权
    end
    alt 用户拒绝
        K-->>B: 回调 access_denied 和本次 state
        B->>W: 交付错误，应用停止依赖该授权的功能
    else 用户接受或已有同意
        K->>S: 按需保存或更新授予范围
        K-->>B: 重定向回调并附授权码
        B->>W: 交付授权结果
        W->>K: POST O/token
        K->>S: 核对已授予范围仍然可用
        K-->>W: 返回获准的令牌集或范围错误
    end
```

## 服务端时序：展示什么、保存什么、换码时还查什么？

假设 `orders-web` 已获准访问基础资料，现在用户选择启用邮件通知，应用额外申请可选的 `email` 范围。
在 **Clients → orders-web** 检查同意要求，并确认 `email` 已分配为可选 Client Scope、允许展示且有可理解的说明。

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant M as AuthenticationManager
    participant L as LoginActionsService
    participant S as 用户同意存储
    participant T as 授权码 Grant
    M->>M: 先处理比同意更早的必需动作
    M->>S: 读取当前用户与客户端的既有同意
    M->>M: 计算本次有效且应展示的待批准范围
    alt 无待批准范围且不必再确认
        M-->>B: 按原协议继续
    else 需要用户选择
        M-->>B: 渲染 login-oauth-grant.ftl
        B->>L: POST L/consent，带本次表单上下文
        L->>L: 校验会话和当前 OAUTH_GRANT 动作
        alt 用户取消
            L-->>B: 回调 access_denied，不追加同意
        else 用户同意
            L->>S: 读取或创建用户对本应用的同意对象
            L->>L: 区分可持久授予和每次都需确认的范围
            opt 存在新授予的可保存范围
                L->>S: 更新获准范围
            end
            L->>M: 挂接会话后按协议完成授权
            M-->>B: 给应用的回调带授权码
        end
    end
    opt 应用已经收到 code 并发起换码
        T->>S: 重新核实授权所需的同意仍可用
        S-->>T: 返回当前状态，决定是否继续签发
    end
```

| 场景 | 当前实现的判断 |
| --- | --- |
| 同一用户只申请已批准范围 | 可复用同意，不必每次重复展示 |
| 应用新增可展示的可选范围 | 根据新旧差异决定要展示的项目，既有批准并不覆盖新增范围 |
| `prompt=consent` | 在需要同意的处理路径中忽略已有同意来计算提示内容，而不是给所有客户端强制打开同意功能 |
| 范围标记 Always Consent | 记录本次已确认信息，不能当作永久授予 |
| 设备验证 | 需要向用户展示设备授权，即使没有新增范围也可能需要确认 |

实现定位：[选择下一个动作](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1225) → [临时忽略已有同意](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1260) → [区分持久同意与本次确认](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1046) → [换码时重新检查](../../services/src/main/java/org/keycloak/protocol/oidc/grants/AuthorizationCodeGrantType.java#L229)。
`L/consent` 处理的是 Keycloak 已有认证事务里的表单，应用不能直接调用它替用户批准权限。

## 关键判断与应用处理

范围表示应用申请的数据或访问能力，不会凭空给用户增加角色。
已批准的范围可能不重复提示，新增范围与显式同意请求要重新判断。
后续撤销见 [42 撤回应用同意与断开应用访问](42-revoke-consent.md)。

## 源码与验证

- [AuthenticationManager.getClientScopesToApproveOnConsentScreen()](../../services/src/main/java/org/keycloak/services/managers/AuthenticationManager.java#L1334) → [LoginActionsService.processConsent()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L1070) → [TokenManager.verifyConsentStillAvailable()](../../services/src/main/java/org/keycloak/protocol/oidc/TokenManager.java#L916)。
- 参考 [OAuthGrantTest.oauthGrantAddAnotherScope()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/oauth/OAuthGrantTest.java#L206) 与 [ConsentsTest.testConsentCancel()](../../tests/base/src/test/java/org/keycloak/tests/admin/ConsentsTest.java#L254)。

验收：比较首次允许、同范围再次访问、新增 scope、取消四种路径，同时检查最终令牌声明与同意记录。
