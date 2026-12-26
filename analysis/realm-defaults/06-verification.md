# 06｜默认对象验证：空白快照、开户对照和管理权限矩阵

[专题总览](README.md) · [用户](01-users.md) · [客户端](02-clients.md) · [组](03-groups.md) · [角色](04-roles.md) · [权限](05-permissions.md)

本次实际运行了当前仓库构建的 Keycloak 服务端，测试流量只发往本机回环地址，数据保存在一次性 H2 内存库。
本页区分本次已执行的 REST 实验和可供进一步阅读的仓库测试，避免把测试类存在写成已通过。

## 1. 环境与构建限制

| 项目 | 本次条件 |
| --- | --- |
| 源码 | 分支 `code-analysis`，验证开始时 HEAD 为 `ca03fde7ba`，版本 `999.0.0-SNAPSHOT` |
| 构建与运行 | Maven Wrapper、JDK 21、服务器分发包、`start-dev`、`--db=dev-mem`、`--cache=local` |
| 身份 | 显式创建 `master` 临时管理员 `probe-admin`，随机凭据，没有默认共享密码 |
| 业务域 | 首次快照仅提供 `realm=acme`、`enabled=true`，之后才创建测试用户及额外对象 |
| 功能 | 不额外开启预览组合，管理细粒度权限在初始采样和角色矩阵之后单独启用 |

首次构建在 `keycloak-model-infinispan` 的 ProtoStream 兼容性检查中报出 `IPROTO000035`，涉及 `State`、`ExecutionStatus` 等枚举字段号变化。
本次只为本机默认对象实验，按[构建指导中的跳过选项](../../docs/building.md#L62)使用 `-DskipProtoLock=true` 重新构建成功，没有修改业务源码，也没有验证或解决上述兼容性问题。
以下是实际成功的构建参数，不应据此认定该分发包适合跨版本缓存升级或生产发行。

```bash
./mvnw -B -ntp -pl quarkus/deployment,quarkus/dist -am \
  -DskipTests -DskipProtoLock=true install
```

在临时目录解压 `quarkus/dist/target/keycloak-999.0.0-SNAPSHOT.tar.gz` 后从分发包根目录启动，示例用 18080 代替本次随机空闲端口。
以下命令只适用于本机隔离实验，不应在已有业务数据库或公网监听环境运行。

```bash
set -euo pipefail
export KC_BOOTSTRAP_ADMIN_USERNAME=probe-admin
KC_BOOTSTRAP_ADMIN_PASSWORD=$(openssl rand -hex 24)
export KC_BOOTSTRAP_ADMIN_PASSWORD
bin/kc.sh start-dev --http-host=127.0.0.1 --http-port=18080 --db=dev-mem --cache=local &
server_pid=$!
```

测试完成后关闭该临时服务器并清理凭据；下列命令需在同一个 Bash 会话执行，避免丢失变量。

## 2. 如何读取初始清单

下面提供与本次 Python REST 调用等价的 Bash、curl 和 jq 检查示例，依赖本机隔离开发服务已完成启动。
示例利用内置 `admin-cli` 的 Direct Access Grants 只为隔离实验换取短期令牌，**不是新业务应用的登录或长期自动化方案**。
不要开启 `set -x`，不要把完整令牌、用户资料或客户端密钥写进日志。

```bash
base=http://127.0.0.1:18080
refresh_admin() {
  admin_token=$(printf '%s' "$KC_BOOTSTRAP_ADMIN_PASSWORD" | curl --noproxy '*' -fsS \
    --data-urlencode 'password@-' --data-urlencode "username=$KC_BOOTSTRAP_ADMIN_USERNAME" \
    -d client_id=admin-cli -d grant_type=password \
    "$base/realms/master/protocol/openid-connect/token" | jq -er .access_token)
}
admin() {
  local path="$1"
  shift
  printf 'Authorization: Bearer %s\n' "$admin_token" | curl --noproxy '*' -fsS \
    -H @- "$base/admin/realms$path" "$@"
}
snapshot() {
  local realm="$1" row id cid
  printf '\nRealm: %s\n' "$realm"
  admin "/$realm" | jq '{realm,defaultRole:.defaultRole.name,adminPermissionsEnabled}'
  admin "/$realm/users?max=100" | jq 'length'
  admin "/$realm/groups?max=100" | jq 'length'
  admin "/$realm/default-groups" | jq 'length'
  admin "/$realm/roles" | jq 'map(.name) | sort'
  admin "/$realm/client-scopes" | jq 'map(.name) | sort'
  admin "/$realm/clients?max=100" | jq -r '.[] | [.id,.clientId] | @tsv' |
    while IFS=$'\t' read -r id cid; do
      admin "/$realm/clients/$id/roles" | jq --arg client "$cid" \
        '{client:$client,count:length,roles:(map(.name) | sort)}'
    done
}
refresh_admin
snapshot master
```

只有在临时实例里才执行下面的写入步骤，若目标 Realm 已存在应换一个全新环境，而不是先删除它。

```bash
refresh_admin
admin '' -H 'Content-Type: application/json' -d '{"realm":"acme","enabled":true}'
snapshot acme
admin '/master/clients?max=100' | jq 'map(.clientId) | sort'
admin '/master/roles/admin/composites' | jq 'length'
admin '/acme/roles/default-roles-acme/composites' | jq 'map(.name) | sort'
```

本次先后观察到 `master` 有 6 → 7 个客户端、`admin` 有 22 → 43 个直接子角色、`acme` 有 6 个客户端和 3 个 Realm Role，完整清单见[初始快照](README.md)。
上述计数脚本只适用于本例小数据集，`/groups` 默认展示层次结构，`/users` 也会受服务账号和权限过滤影响，生产盘点需完整分页、处理层级并分别核对服务账号。
引导域令牌较短，分步执行遇到认证过期时先重新执行 `refresh_admin`，不要把 401 当成对象权限不足。

<a id="rbac"></a>

## 3. 同一目标、五种身份、四个管理请求

### 3.1 执行条件

1. 在 `acme` 创建已启用的 Alice 并记下用户 ID，另建五个一次性测试用户，为各自设置独立的测试密码和符合 User Profile 要求的资料。
2. 调用 `GET /admin/realms/acme/clients?clientId=realm-management` 读取管理客户端的内部 `id`，下文记为 `{rmId}`。
3. 保留一个对照用户不追加任何角色，其他四人分别通过 `GET /admin/realms/acme/clients/{rmId}/roles/{roleName}` 取得角色表示。
4. 将单个角色表示放入数组，以 `POST /admin/realms/acme/users/{testUserId}/role-mappings/clients/{rmId}` 写入，不能给五人复用同一个持续累加角色的账号。
5. 各自在 `POST /realms/acme/protocol/openid-connect/token` 使用 `admin-cli` 获取新令牌，不使用 `master` 管理员代替被测账号。
6. 对所有账号调用下表同一组接口；写操作使用每个测试主体独有的名称，避免成功创建后再触发 409 干扰判断。

| 调用 | 本次测试输入 | 判定方式 |
| --- | --- | --- |
| `GET /admin/realms/acme/users?username=alice&exact=true` | 精确用户名 `alice` | 同时记录 HTTP 状态和数组长度 |
| `GET /admin/realms/acme/users/{aliceId}` | 已确认存在的 ID | 区分搜索许可和对象详情许可 |
| `POST /admin/realms/acme/users` | 仅有唯一 `username` 的最小对象 | 只验证创建，不设置凭据或管理组 |
| `POST /admin/realms/acme/clients` | 唯一 `clientId` 以及 `enabled=false` | 验证的是经典管理 REST，不是动态客户端注册 |

### 3.2 结果

五种身份的令牌都带 `kc-admin-api` 和对应管理受众，20 个调用组合结果见[完整权限矩阵](05-permissions.md#admin)。
对照用户四次均为 403，`query-users` 只能搜到 200 空列表，`view-users` 能读到 Alice，`manage-users` 还能创建用户，单独的 `create-client` 未通过管理 REST 的应用创建检查。
身份通过认证并不等于获取某类对象全部管理权，列表返回 200 也不等于能读到所有匹配记录。

## 4. 对照实验与容易遗漏的现象

| 操作 | 本次观察 | 如何再次验证 |
| --- | --- | --- |
| 普通用户开户 | 直接只有 `default-roles-acme`，没有直接 `account` 角色；组合展开后 `account` 有 3 项 | 分别比较 `role-mappings/realm` 与 `role-mappings/realm/composite`，再对 `clients/{accountUuid}` 做同样比较 |
| 设置默认子组 | 已存在的 Alice 没有被补入，之后创建的 Bob 进入 `readers` 且继承父组 `staff-reader` | 参照[默认组操作表](03-groups.md)，分别检查直接组和有效角色 |
| 默认组有效期间启用 `sync` 服务账号 | `service-account-sync` 同样进入子组且有父组角色，普通用户列表未列出该服务用户 | 客户端详情取 `serviceAccountUserId`，再查用户详情和成员关系 |
| 取消默认组后再开户 | Bob 保留原成员关系和继承角色，Claire 未加入 | 对比两人的 `/groups` 和有效 Realm Role |
| 修改默认角色组合 | 早已存在的 Alice 在加入 `basic-staff` 组合边后获得该有效角色，移除后失去 | 比较 `POST`、`DELETE /admin/realms/acme/roles/default-roles-acme/composites` 前后结果 |
| 完整 Realm 导入 | 声明默认组 `/starter`，但没有 `groups`、角色字段的导入用户 `via-import` 直接组和直接 Realm Role 都为空 | 在另一个临时域用完整导入对象对比，不与普通开户路径混用 |
| 开启细粒度管理权限 | `admin-permissions` 下有 5 个资源、18 个去重 Scope，初始 Policy 和 Permission 为空 | 通过 `GET /admin/realms/acme/clients/{id}/authz/resource-server/{collection}` 分别取 `resource`、`scope`、`policy`、`permission` |
| 在另一个临时域开启再关闭细粒度权限 | 客户端数量 6 → 7 → 7，最后 `adminPermissionsEnabled=false` | 核对开关，不能仅从存在 `admin-permissions` 判断是否开启 |
| 另建 `orders-api`，开启服务账号和授权服务 | `uma_protection` 只映射给关联服务用户，业务授权四个集合均为空，默认组合不变 | 区分客户端角色和业务授权对象，见[条件角色](04-roles.md) |

这些结果反映本次默认特性和指定创建路径，不覆盖历史升级、LDAP 读写模式、自定义 SPI、其他数据库或管理 UI 额外提交的配置。

### 清理临时环境

```bash
kill -TERM "$server_pid"
wait "$server_pid" || true
unset KC_BOOTSTRAP_ADMIN_PASSWORD KC_BOOTSTRAP_ADMIN_USERNAME admin_token server_pid
```

本次临时服务已结束，内存库随进程释放，测试用户名、令牌、日志和辅助程序没有写入仓库。

## 5. 仓库已有测试入口

| 要复核的行为 | 对应源码测试 |
| --- | --- |
| 临时管理员与服务账号的引导 | [BootstrapAdminDistTest](../../quarkus/tests/integration/src/test/java/org/keycloak/it/cli/dist/BootstrapAdminDistTest.java#L64) |
| 启用与关闭客户端服务账号 | [ServiceAccountClientTest](../../tests/base/src/test/java/org/keycloak/tests/admin/client/ServiceAccountClientTest.java#L77) |
| 管理受众与 Scope 分开检查 | [AdminApiAudienceTest](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/rbac/AdminApiAudienceTest.java#L54) |
| `master` 中按目标域分配管理角色 | [RealmAdminMasterRealmTest](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/rbac/RealmAdminMasterRealmTest.java#L26) |
| 默认组及成员管理 | [GroupTest](../../tests/base/src/test/java/org/keycloak/tests/admin/group/GroupTest.java#L621) |
| 受保护的管理角色与组合角色映射 | [RealmAdminAccessTest](../../tests/base/src/test/java/org/keycloak/tests/admin/authz/rbac/RealmAdminAccessTest.java#L658) |

这些源码测试是后续深入验证的入口，本轮构建用了 `-DskipTests`，没有将它们记作已执行的 JUnit 测试。
