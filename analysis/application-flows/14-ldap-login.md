# 14｜LDAP 或 AD 员工登录

[所有场景](README.md) · [端点缩写与读图约定](README.md#legend) · [完整路径](../12-http-paths.md)

**业务应用使用 Keycloak 登录页，但员工密码仍由企业目录验证**

- 入口：`O/auth` → Keycloak 用户名密码表单。
- 前提：已配置 LDAP 提供商、可信连接、查询范围以及组或角色 Mapper，本例没有本地密码覆盖。
- 结果：外部账号映射为本域用户并参与授权。

## 交互时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant B as 浏览器
    participant W as 应用后端
    participant K as Keycloak
    participant S as 会话与用户存储
    participant D as 企业目录
    W-->>B: 302 到 O/auth
    B->>K: 开始认证
    K-->>B: 返回 Keycloak 登录页
    U->>B: 在该页输入员工凭据
    B->>K: POST L/authenticate
    K->>S: 查询缓存与本地用户及联邦关联
    opt 首次查询或需要刷新目录数据
        K->>D: 用查询账号查找目录条目与稳定标识
        D-->>K: 返回属性、用户 DN 与映射信息
        K->>S: 建立代理或按需导入关联记录
    end
    K->>D: 通过受保护连接以员工 DN 验证密码
    alt 目录验证不通过
        D-->>K: 拒绝或返回目录策略错误
        K-->>B: 停止或引导适用的后续动作
    else 通过
        D-->>K: 确认身份
        K->>S: 汇总映射、认证要求和会话
        K-->>B: 完成流程后回调授权码
        B->>W: 访问回调，应用再独立换码
    end
```

## 关键判断与应用处理

查询用的服务账号与员工绑定是不同身份，应用不接收二者密码。
首查可能创建本地用户副本，不会复制目录密码。
目录组进入令牌还要经过客户端作用域与 Mapper，详见 [用户联邦](../15-user-federation.md)。

## 源码与验证

- [UserStorageManager.getUserByAttribute()](../../model/storage-private/src/main/java/org/keycloak/storage/UserStorageManager.java#L1313) → [LDAPStorageProvider.getUserByUsername()](../../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java#L675) → [LDAPStorageProvider.validPassword()](../../federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProvider.java#L824) → [LDAPOperationManager.authenticate()](../../federation/ldap/src/main/java/org/keycloak/storage/ldap/idm/store/ldap/LDAPOperationManager.java#L539)。
- [LDAPGroupMapperFgapTest.assertLoginAndTokens()](../../tests/base/src/test/java/org/keycloak/tests/federation/ldap/LDAPGroupMapperFgapTest.java#L256) 覆盖组与令牌，[LDAPUserLoginTest.loginLDAPUserAuthenticationSimpleEncryptionSSL()](../../testsuite/integration-arquillian/tests/base/src/test/java/org/keycloak/testsuite/federation/ldap/LDAPUserLoginTest.java#L224) 覆盖目录认证。

验收：比较目录成员和非成员的登录结果及新令牌，确认二人可以登录但不一定具备同一 API 的角色。
