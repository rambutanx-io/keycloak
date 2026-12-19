# 79｜安装应用的带外回调兼容页

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**维护历史 OOB 客户端时，为什么浏览器只显示结果而没有自动唤起应用？**

- 入口：安装应用历史 URI 对应的 `O/oauth/oob`。
- 前提：仅说明历史兼容代码，现代安装应用使用 [05 移动端与桌面应用登录](05-native-pkce.md) 的应用链接或受支持的 loopback 与 PKCE。
- 结果：浏览器显示兼容结果，未自动建立原生应用会话。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant N as 原生应用
    participant B as 浏览器
    participant K as Keycloak
    participant S as 会话与用户存储
    participant U as 用户
    N->>B: 历史客户端启动安装应用授权流程
    B->>K: 发起使用已登记兼容回调的授权请求
    K->>K: 按客户端配置验证回调
    K-->>B: 返回认证交互
    U->>B: 完成或拒绝登录
    B->>K: 提交选择
    alt 授权成功且允许该兼容目标
        K->>S: 保存授权码关联
        K-->>B: 重定向至服务端带外结果页
        B->>K: GET O/oauth/oob
        K-->>B: 由 code.ftl 展示结果，不自动建立应用会话
    else 授权出错
        K-->>B: 本地错误页或兼容错误结果
    end
```

## 关键判断与应用处理

OOB 结果页和设备授权中供用户确认的 user_code 是不同内容。
页面显示授权结果不能证明客户端已经换码成功。
不把授权码复制到工单、命令日志或外部网页。

## 源码与验证

- [OIDCLoginProtocolService.installedAppUrnCallback()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocolService.java#L237) 与 [OIDCLoginProtocol.authenticated()](../../services/src/main/java/org/keycloak/protocol/oidc/OIDCLoginProtocol.java#L229)。
- 对照 [AuthorizationCodeTest.authorizationRequestInstalledApp()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L137) 和 [AuthorizationCodeTest.authorizationRequestInstalledAppErrors()](../../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L151)。

验收：结合仓库的成功和错误页测试识别历史使用者，迁移时单独验证浏览器回到正确的原生应用。
