# 10｜用测试复盘，独立跟读下一条链路

[上一篇：管理端字段追踪](09-admin-realm.md) · [返回总览](README.md)

目标：把阅读过程中的推断变成可以核对的断言。
第一步和第四步只需阅读源码；第二步和第三步需要本地构建环境。

## 第一步：先读断言，不急着进框架

从 [AuthorizationCodeTest.authorizationCodeExchange()](../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L587) 开始，把测试分成两段。

| 测试动作 | 可观察的结果 | 对应的服务端逻辑 |
| --- | --- | --- |
| `oauth.doLogin(...)` | 发生重定向，`response.getCode()` 非空，有登录成功事件 | [05](05-authorization.md) 解析请求 → [06](06-browser-flow.md) 完成表单 → [07](07-sessions-and-code.md) 返回授权码 |
| `oauth.accessTokenRequest(code).send()` | 响应成功，`getAccessToken()` 非空，事件为 `CODE_TO_TOKEN` | [08](08-token.md) 处理授权码并构造令牌响应 |

如果两段都看懂了，再看类顶部的 `@InjectRealm`、`@InjectOAuthClient`、`@InjectEvents` 和末尾的 `AuthzCodeRealmConfig`，弄清测试数据和事件来自哪里。
测试用的 [AccessTokenResponse](../tests/utils-shared/src/main/java/org/keycloak/testsuite/util/oauth/AccessTokenResponse.java) 与服务端的 [同名响应对象](../core/src/main/java/org/keycloak/representations/AccessTokenResponse.java) 是两个类，前者用 `getAccessToken()`，后者用 `getToken()`。

按问题选一个补充测试：

| 想核实的结论 | 现有测试 | 证据边界 |
| --- | --- | --- |
| 默认发现文档返回 JSON | [WellKnownMediaTypeTest.defaultMediaTypeUnchanged](../tests/base/src/test/java/org/keycloak/tests/oidc/WellKnownMediaTypeTest.java#L52) | 检查状态码与媒体类型，不逐个断言端点地址 |
| 请求里的 `state` 由谁返回 | [AuthorizationCodeTest.authorizationRequest](../tests/base/src/test/java/org/keycloak/tests/oauth/AuthorizationCodeTest.java#L123) | 检查回调中的 `state`、授权码和签发者，不包含换码 |
| 换码后是否可以刷新令牌 | [RefreshTokenTest.refreshTokenRequest](../tests/base/src/test/java/org/keycloak/tests/oauth/RefreshTokenTest.java#L336) | 比较该场景的令牌、会话标识及有效期 |
| Realm 显示名称能否修改并读回 | [RealmAttributesTest.updateRealmAttributes](../tests/base/src/test/java/org/keycloak/tests/admin/realm/RealmAttributesTest.java#L237) | 检查标准管理 API 的读写和管理事件，不执行浏览器表单 |

## 第二步：从仓库根目录运行单个测试

按 [构建说明](../docs/building.md) 使用 JDK 21 或 25 和 Maven Wrapper。
首次在干净仓库中运行时，先构建当前快照依赖、测试支持模块与发行版；若已安装同一提交产物，可跳过这一步。
只构建 [02](02-bootstrap.md) 的服务器不一定包含测试框架和自定义测试 Provider。

```bash
./mvnw clean install -DskipTests
```

按需选择一条，命令中的 `#` 分隔类名和方法名。

```bash
./mvnw test -pl tests/base -Dtest='WellKnownMediaTypeTest#defaultMediaTypeUnchanged'
./mvnw test -pl tests/base -Dtest='AuthorizationCodeTest#authorizationCodeExchange'
./mvnw test -pl tests/base -Dtest='RealmAttributesTest#updateRealmAttributes'
```

根据 [测试框架运行说明](../test-framework/docs/RUNNING_TESTS.md)，默认 `distribution` 模式从发行包启动独立进程，默认数据库为内存 H2，浏览器为 HtmlUnit。
先停止手动启动的开发服务器，确保 `8080`、`8443` 和 `9001` 端口空闲。
检查 Maven 末尾的 `Tests run`、`Failures`、`Errors` 和 `Skipped`，确认指定方法确实执行。

## 第三步：在 IDE 里按顺序打断点

按照 [调试指南](../test-framework/docs/DEBUGGING.md)，在 IDE 的 JUnit 运行配置设置环境变量 `KC_TEST_SERVER=embedded`，然后以调试模式运行 `authorizationCodeExchange()`。
这样测试和服务端在同一个 JVM；若仍用发行版模式，只调试测试进程不会停在服务端代码中。

| 序号 | 断点 | 只观察这些信息 |
| --- | --- | --- |
| 1 | `RealmsResource.getProtocol()` | Realm 名、协议 ID、返回的子资源类型 |
| 2 | `AuthorizationEndpoint.updateAuthenticationSession()` | 当前客户端、响应类型、Client Note 的键名 |
| 3 | `UsernamePasswordForm.authenticate()` | 是否进入表单分支、执行项类型 |
| 4 | `LoginActionsService.authenticateForm()` | 是否回到同一认证进度，是否换了工作会话 |
| 5 | `AuthenticationManager.finishedRequiredActions()` | 挂接前后，客户端会话是否已存在 |
| 6 | `OIDCLoginProtocol.authenticated()` | 是否进入 `CODE` 分支、是否产生回调 |
| 7 | `TokenEndpoint.checkGrantType()` | 分派后的 Grant 实现类 |
| 8 | `TokenManager.AccessTokenResponseBuilder.build()` | 哪几种令牌对象非空、响应字段是否生成 |

若启动阶段也命中断点，可以按调试指南用 `DebugHelper.isInTest("AuthorizationCodeTest#authorizationCodeExchange")` 限定测试范围。
记录类型、分支和布尔结果即可，不在日志或笔记中保存密码、Cookie、授权码或令牌原文。

## 第四步：独立练习 refresh_token

先做一个预测：从换码切换到刷新时，URL、授权类型、处理类和会话标识分别有什么变化？
再按下列顺序核对：

1. 在 [RefreshTokenTest](../tests/base/src/test/java/org/keycloak/tests/oauth/RefreshTokenTest.java#L380) 找 `doRefreshTokenRequest()`，记下刷新后关于 `sessionId` 的断言。
2. 回到 [TokenEndpoint.checkGrantType()](../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L235)，确认仍然进入相同端点，但选择了不同的 Provider。
3. 对照 [RefreshTokenGrantTypeFactory](../services/src/main/java/org/keycloak/protocol/oidc/grants/RefreshTokenGrantTypeFactory.java#L36) 的 `getId()` 和 `create()`。
4. 在 [RefreshTokenGrantType.process()](../services/src/main/java/org/keycloak/protocol/oidc/grants/RefreshTokenGrantType.java#L56) 找 `verifyRefreshToken()`、`supports()`、`refreshAccessToken()`，然后回到熟悉的 `responseBuilder.build()`。

**对照答案**：这个测试中仍然请求 `/token`，`grant_type` 换为 `refresh_token`，处理类是 `RefreshTokenGrantType`，新的访问令牌及刷新令牌仍关联原会话。
这说明不同授权类型可以共用路由与响应构建，但采用不同的输入处理逻辑。

## 继续阅读

每换一个功能，先找一条能观察结果的测试，再记录「输入 → 分派依据 → 状态变化 → 输出断言」。
新集成测试优先看 [tests 模块说明](../tests/docs/README.md) 和 [框架编写指南](../test-framework/docs/WRITING_TESTS.md)，需要查历史用例时再看 [testsuite/](../testsuite/)。
