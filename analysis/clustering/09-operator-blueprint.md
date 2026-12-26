# 09｜官方 Multi-Cluster V2 Operator 部署蓝图详解

[集群专题](README.md) · [官方发布页：Deploying Keycloak for HA with the Operator (v2)](https://www.keycloak.org/high-availability/multi-cluster-v2/deploy-keycloak-kubernetes) · [仓库指南原文](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-kubernetes.adoc) · [逐跳流量分析](05-multi-cluster-v2.md#k8s-path)

**这份蓝图要交付的是一个身份服务，而不是两套各自维护用户的 Keycloak。**
在两个独立的 Kubernetes 集群中各安装 Operator、各创建一份 `Keycloak` 自定义资源（CR），两边使用同一公共 URL、同一套同步复制数据库，但使用不同的 Keycloak 集群名。
外部负载均衡器（LB）选择站点，站点入口选择就绪的 Pod；Operator 负责维护部署，不代理登录流量，也不负责数据库选主。

如果要照着部署，依次检查[基础设施](#requirements)、[安装与依赖](#prepare)、[CR 模板](#manifest)、[逐站上线](#rollout)和[验收](#acceptance)。
如果要读源码，先对照[官方八个标注](#callouts)和[站内资源清单](#reconciliation)，再看 [CRD 如何定义字段](11-keycloak-crd.md)、[CR 如何声明实例](12-keycloak-cr.md)、[Operator 如何协调](10-operator-internals.md)以及[三者的完整工作流程](13-operator-lifecycle.md)。

## 1. 蓝图的适用范围与官方依据

| 依据 | 官方说明 | 不能据此推断 |
| --- | --- | --- |
| [HA 拓扑选择](../../docs/guides/high-availability/introduction.adoc#L48) | V2 面向需要站点或集群级隔离的场景，无需外部 Infinispan 集群 | 所有生产环境都必须上双集群，或两个命名空间就能抵御同一控制平面故障 |
| [V2 官方定期测试环境](../../docs/guides/high-availability/multi-cluster-v2/introduction.adoc#L65) | 同一 AWS Region 内两个单可用区 ROSA HCP 集群、Aurora PostgreSQL、AWS Global Accelerator | 只能使用 AWS，或部署 CR 后会自动创建这些云资源 |
| [V2 Operator 蓝图](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-kubernetes.adoc#L17) | 已有站内与站外负载均衡、共享同步数据库；示例使用 PostgreSQL 和 TLS 透传 | 所有入口控制器默认都能透传 TLS，或任意跨地域数据库都符合要求 |
| [官方示例 CR](../../docs/guides/high-availability/examples/generated/keycloak-stateless.yaml#L76) | 每站点 3 个副本，固定大小连接池，显式启用 `stateless`，设置镜像、证书和指标 | 3 个副本是产品最低要求，或这组资源值能承载任意业务负载 |

本文按仓库 `f6404f22b0` 的业务源码解读，根版本为 [999.0.0-SNAPSHOT](../../pom.xml#L28)，不是建议部署的生产镜像标签。
该基线的[升级说明](../../docs/documentation/upgrading/topics/changes/changes-26_8_0.adoc#L186)将 `stateless` 标为正式支持、默认关闭；其他版本应先核对对应发行版的指南、Operator 和 CRD。
下文的域名、站点 IP、资源名、命令执行顺序和验收步骤是为了复现蓝图而选的示例，不是额外的官方硬性要求。

<a id="requirements"></a>

## 2. 部署前先验收平台

### 2.1 两个站点哪些值相同，哪些必须不同

| 配置项 | 站点 A | 站点 B | 原因 |
| --- | --- | --- | --- |
| Kubernetes context | `ocp-a` | `ocp-b` | 两个独立控制平面，各自运行 Operator |
| Namespace / CR 名称 | `keycloak/keycloak` | `keycloak/keycloak` | 名称可复用，资源不跨集群共享 |
| 站点 Router 的入口地址 | `192.0.2.10:443` | `192.0.2.20:443` | 外部 LB 可独立探测、摘流和恢复每个站点 |
| `spec.hostname.hostname` | `https://auth.example.com` | `https://auth.example.com` | 对 `acme` 发布同一个 `https://auth.example.com/realms/acme` |
| TLS 服务端证书 | SAN 覆盖 `auth.example.com` | SAN 覆盖同一名称 | 可使用不同证书，但客户端和探测器必须均能验证 |
| `cache-embedded-cluster-name` | `iam-a` | `iam-b` | 同一站点各 Pod 同名成组，不同站点各有自己的视图和事件收件地址 |
| PostgreSQL | `db-writer.example.com:5432/keycloak` | 同一逻辑库、同一 schema 和可写入口 | 不让站点 B 从只读副本取可能陈旧的认证数据 |
| 版本、扩展、主题、认证策略 | 同一发行物与预期配置 | 与 A 一致 | 数据库不会替你同步镜像内的 Provider、页面或本地挂载文件 |

`hostname` 是客户端信任的身份地址，`cluster-name` 是 Keycloak 内部协调地址，两者不能互换。
若公开端口不是 443，两个站点的公开 URL 都要包含该端口，见[官方 hostname 要求](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-kubernetes.adoc#L66)。

```mermaid
flowchart TB
    Client[浏览器与应用后端] -->|auth.example.com:443| External[站外 LB]
    subgraph S1[站点 A · 独立 Kubernetes 集群]
        O1[Operator A] -.->|维护| K1[Keycloak A · 3 Pods · iam-a]
        R1[站点 A Router] -->|就绪后端 8443| K1
    end
    subgraph S2[站点 B · 独立 Kubernetes 集群]
        O2[Operator B] -.->|维护| K2[Keycloak B · 3 Pods · iam-b]
        R2[站点 B Router] -->|就绪后端 8443| K2
    end
    External -->|站点入口 A| R1
    External -->|站点入口 B| R2
    K1 -->|JDBC TLS| DB[(同一数据库可写入口)]
    K2 -->|JDBC TLS| DB
    DB -->|由数据库层保障| Replica[同步复制与故障接管]
```

### 2.2 上线前的停止条件

- **数据库没有同步复制或故障切换未经验证**：先由数据库团队验证写入、同步、提升新 writer、隔离旧 writer 和连接重建，Operator 不承担这些职责。
- **延迟不达标**：官方对数据库提交延迟要求低于 10 ms，建议低于 5 ms；从两侧分别测读、写和提交，不用一次网络 ping 代替数据库测量。
- **节点时钟不同步**：使用 NTP 或等效机制，官方指出站点间超过 10 秒的时钟偏差可能导致漏送失效通知，不应把 10 秒当作日常目标。
- **没有站点级健康信号**：必须能将单个站点独立摘流，仅能探测公共域名或 TCP 端口不足以判断 A 和 B 各自是否可用。
- **没有单站接管能力**：先确认一个站点撤出后，另一个站点有足够的计算资源和数据库连接预算，或明确扩容前可以接受的降级窗口。

前四项对照 [V2 基础设施要求](../../docs/guides/high-availability/multi-cluster-v2/introduction.adoc#L31)，最后一项对照[多集群容量策略](../../docs/guides/high-availability/multi-cluster/concepts-memory-and-cpu-sizing.adoc#L27)。
如果只要求单个 Pod 故障时继续服务，且不需要独立站点隔离，先比较[单集群方案](../../docs/guides/high-availability/introduction.adoc#L22)。

### 2.3 用官方样例做一次容量核算

| 项目 | 每个 Pod | 每站点 3 个 Pod | 双站点共 6 个 Pod |
| --- | ---: | ---: | ---: |
| CPU request / limit | 2 / 6 核 | 6 / 18 核 | 12 / 36 核 |
| 内存 request / limit | 1250M / 2250M | 3750M / 6750M | 7500M / 13500M |
| 数据库连接池上限 | 30 | 90 | 180 |

表中只统计 Keycloak 服务器，不包括 Operator、Router、监控和升级检查 Job；`M` 沿用原 YAML 的十进制单位，并非 `Mi`。
两个站点平时平分流量时，失去一站后，另一站每个 Pod 的平均负载可能接近原先两倍，连接池却仍是每个 Pod 30 条。
不能把“数据库可接受 180 个连接”等同于“剩余三个 Pod 的 90 个连接一定够用”。
[官方连接池建议](../../docs/guides/high-availability/partials/database-connections/configure-db-connection-pool-best-practices.adoc#L6)将初始、最小、最大值设为相同大小，减少按请求建连并利于复用预编译语句。
相对外部 Infinispan 方案，[V2 指南](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-kubernetes.adoc#L34)提示数据库 CPU 和写 IOPS 可能接近两倍，应以实际登录、刷新、令牌内省和管理写入比例压测。

<a id="prepare"></a>

## 3. 在每个集群安装 Operator 并准备依赖

### 3.1 安装顺序

1. 在两个集群各准备 `keycloak` 命名空间，确认 `ocp-a`、`ocp-b` 指向不同的 API Server，使用有相应权限的维护账号。
2. 按[官方推荐的 Operator Lifecycle Manager（OLM）方式](../../docs/guides/operator/installation.adoc#L20)安装 `keycloak-operator`，OpenShift 示例使用 `fast` 渠道，确保两个 Operator 都监听各自的目标命名空间。
3. 按[官方的手动审批建议](../../docs/guides/operator/installation.adoc#L69)选择 `Manual`，避免两个独立的 OLM 在不同时间自动升级关联的服务器镜像。
4. 没有 OLM 的环境可使用[官方 kubectl 安装步骤](../../docs/guides/operator/installation.adoc#L107)，应固定发行版本，不要让两个集群各自追随不受控的最新版本。

下列命令以 Bash、`kubectl`、`jq` 和 `envsubst` 为例，`ocp-a`、`ocp-b` 及后文示例地址均须替换为自己的环境值。

```bash
set -euo pipefail
for ctx in ocp-a ocp-b; do
  echo "Checking $ctx"
  kubectl --context "$ctx" get namespace keycloak
  kubectl --context "$ctx" get crd keycloaks.k8s.keycloak.org -o json \
    | jq -e 'any(.spec.versions[]; .name == "v2beta1" and .served == true)'
  kubectl --context "$ctx" -n keycloak get deployments
  kubectl --context "$ctx" get ingressclass openshift-default
done
```

如果 Operator 安装在独立管理命名空间，就到实际安装位置检查它的 Deployment，并另行确认监听范围和 RBAC。
CRD 被提供只说明 API Server 认识资源类型，不说明控制器已经运行或有权管理目标命名空间。

### 3.2 三份基础材料与一个引导账号

| 资源 | 需要的键 | 挂载或引用方式 |
| --- | --- | --- |
| `Secret/keycloak-db-secret` | `username`、`password` | `spec.db.usernameSecret`、`passwordSecret`，用于连接数据库 |
| `Secret/keycloak-tls-secret` | `tls.crt`、`tls.key` | `spec.http.tlsSecret`，Pod 使用 `/mnt/certificates/` 下的证书与私钥终止业务 TLS |
| `ConfigMap/keycloak-db-rootcert` | `db-ca.pem` | `spec.truststores.db.configMap`，用于验证 JDBC 服务端证书链，不是数据库口令或私钥 |
| `Secret/keycloak-initial-admin` | 默认引导用户和生成的密码 | 未自定义引导账号时由 Operator 创建；不是要提前复制到两站点的业务凭据 |

每个引用的 Secret 和 ConfigMap 都要存在于**该集群的 CR 所在命名空间**，同名不表示对象内容跨集群同步。
下面是首次部署时从本地受保护文件创建依赖的示例，已有企业 Secret 管理系统时优先由其下发，不要同时让两套工具维护相同资源。
数据库用户名、口令文件应只包含实际值，避免末尾换行被一并写入；不要把这些文件、生成的 Secret 或解码后的值提交到 Git。

```bash
set -euo pipefail
for ctx in ocp-a ocp-b; do
  kc=(kubectl --context "$ctx" -n keycloak)
  dir="/secure/keycloak/$ctx"
  "${kc[@]}" create secret generic keycloak-db-secret \
    --from-file=username="$dir/db-username" --from-file=password="$dir/db-password"
  "${kc[@]}" create secret tls keycloak-tls-secret \
    --cert="$dir/tls.crt" --key="$dir/tls.key"
  "${kc[@]}" create configmap keycloak-db-rootcert --from-file=db-ca.pem="$dir/db-ca.pem"
done
```

这里的 `create` 是一次性操作，若资源已存在应核对所有权和版本，不应删除后重建正在使用的凭据。
[Operator 引导说明](../../docs/guides/operator/advanced-configuration.adoc#L401)指出 `master` 已存在时启动引导不再创建管理员。
因此从空库首次上线时，可以先让 A 初始化，建立长期管理方式并[删除临时管理员](../../docs/guides/server/bootstrap-admin-recovery.adoc#L11)，再让 B 接入；B 本地生成的 Secret 并不意味着共享库中有第二套可用管理员密码。

<a id="manifest"></a>

## 4. 还原官方 Keycloak CR

### 4.1 读原文时，先看 `include` 的范围

[官方指南第 50 行](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-kubernetes.adoc#L50)只引用 `keycloak-stateless.yaml[tag=keycloak-stateless]`。
[生成文件](../../docs/guides/high-availability/examples/generated/keycloak-stateless.yaml#L76)里同名标签多次开闭，AsciiDoc 会拼接这些区段，而不是应用整个文件。
**不要直接对整份生成文件执行 `kubectl apply`**：其中还有示例凭据、调试 NodePort、压测 Provider 和不属于蓝图的 `unsupported.podTemplate`。

下面保留官方标签内的配置，替换四个占位符，并加上 OpenShift 的 IngressClass 和官方可选的[关闭粘性会话注解](../../docs/guides/high-availability/partials/building-blocks/sticky-sessions.adoc#L4)。
保存为 `keycloak-v2.yaml.in`，由第 6 节渲染；示例使用未预优化的自定义镜像，优化镜像的差异见第 4.3 节。

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  labels:
    app: keycloak
  name: keycloak
  namespace: keycloak
spec:
  hostname:
    hostname: "${KC_PUBLIC_URL}"
  resources:
    requests:
      cpu: "2"
      memory: "1250M"
    limits:
      cpu: "6"
      memory: "2250M"
  db:
    vendor: postgres
    url: "jdbc:postgresql://${KC_DB_HOST}:5432/keycloak" # 1
    poolMinSize: 30                                     # 2
    poolInitialSize: 30
    poolMaxSize: 30
    usernameSecret:
      name: keycloak-db-secret
      key: username
    passwordSecret:
      name: keycloak-db-secret
      key: password
  image: "${KC_IMAGE}"                                 # 3
  startOptimized: false
  update:
    strategy: Auto
  features:
    enabled:
      - stateless                                       # 4
  additionalOptions:
    - name: cache-embedded-cluster-name
      value: "${KC_CLUSTER}"                            # 5
    - name: log-console-output
      value: json
    - name: metrics-enabled                              # 6
      value: 'true'
    - name: event-metrics-user-enabled
      value: 'true'
    - name: db-tls-mode                                  # 7
      value: verify-server
  http:
    tlsSecret: keycloak-tls-secret
  instances: 3
  truststores:
    db:
      configMap:
        name: keycloak-db-rootcert                       # 8
  ingress:
    enabled: true
    className: openshift-default
    annotations:
      haproxy.router.openshift.io/balance: roundrobin
      haproxy.router.openshift.io/disable_cookies: 'true'
```

<a id="callouts"></a>

### 4.2 逐项解释官方标注 1–8

编号与[官方 Procedure](https://www.keycloak.org/high-availability/multi-cluster-v2/deploy-keycloak-kubernetes#_procedure)及[仓库原文](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-kubernetes.adoc#L52)一致。

| 标注 | 配置及目的 | 在实现和运行结果中检查什么 |
| --- | --- | --- |
| 1 | `db.url` 指向所有站点可访问的同一逻辑数据库 | [configureDatabase()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDistConfigurator.java#L179) 映射 JDBC URL 与身份引用，核对两站点最终连接同一 schema，不要各自初始化一套库 |
| 2 | 连接池三项都为 30，随实际负载调整 | 这是每个 Pod 的值，检查数据库可用连接、池等待、写入延迟和接管峰值，而不是只看 Pod CPU |
| 3 | `image` 与 `startOptimized` 必须匹配 | [创建容器参数](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L344)决定是否加 `--optimized`，检查两站点实际镜像摘要和构建期开关 |
| 4 | `features.enabled: [stateless]` | [configureFeatures()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDistConfigurator.java#L132) 把特性列表映射到服务器配置，认证进度、一次性对象等走数据库，仍保留嵌入式 `work` 和站内 JGroups |
| 5 | `cache-embedded-cluster-name` 按站点唯一 | 同组 Pod 共享相同名称，跨组不同；[当前校验](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/configuration/mappers/CachingPropertyMappers.java#L267)拒绝在 Stateless 下使用默认名 `ISPN` |
| 6 | `metrics-enabled` 开启指标，`event-metrics-user-enabled` 增加用户事件指标 | 数据库就绪检查[依赖 metrics](../../docs/guides/observability/health.adoc#L127)，开启服务端指标并不等于 Prometheus 已经抓取成功 |
| 7 | `db-tls-mode: verify-server` | 按[数据库 TLS 指南](../../docs/guides/server/db.adoc#L592)校验服务端身份，数据库证书应匹配 `KC_DB_HOST`，不要用关闭验证掩盖证书问题 |
| 8 | `truststores.db.configMap.name` 引入数据库 CA | [addTruststores()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L213) 挂载到 `/opt/keycloak/conf/truststores/configmap-keycloak-db-rootcert/db-ca.pem`，检查文件名与 CA 链 |

`spec.db`、`spec.http`、`spec.hostname` 等已有专属字段时，不要再把同一配置写入 `additionalOptions`。
[KeycloakDistConfigurator](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDistConfigurator.java#L95) 会校验选项，字符串、布尔值和数字也要遵守 CRD 类型，例如 `additionalOptions[].value` 中的 `'true'` 需要保留引号。

### 4.3 两个容易配错的开关

**镜像优化与功能开关。**
本模板显式设置 `startOptimized: false`，允许启动时重新增强镜像，代价是每次启动更慢。
若改用[预优化镜像](../../docs/guides/operator/customizing-keycloak.adoc#L18)，在镜像构建阶段执行与目标发行版匹配的构建命令，再将 CR 改为 `startOptimized: true`。

```bash
/opt/keycloak/bin/kc.sh build --db=postgres --features=stateless \
  --health-enabled=true --metrics-enabled=true --event-metrics-user-enabled=true
```

这是镜像构建步骤示意，不是在已运行的 Pod 内执行；保留部署所需的其他特性和扩展。
[用户事件指标](../../quarkus/config-api/src/main/java/org/keycloak/config/EventOptions.java#L7)也是构建期选项；只改 CR 不能让缺失该能力的优化镜像重新构建。
即使镜像里已有设置，也应在 CR 上声明 Operator 需要理解的特性、TLS 和监听信息，否则生成的服务、网络策略或探针可能与实际监听不一致。

**业务入口 TLS 与数据库 TLS。**
本例将证书放在 `spec.http.tlsSecret`，不设置 `spec.ingress.tlsSecret` 和 `spec.proxy.headers`，对应 [OpenShift 透传模式](../../docs/guides/operator/basic-deployment.adoc#L256)。
Router 根据 SNI 选择目标，不能解密请求后再按 URL 过滤 `/admin/`，单独设置管理主机名也不等于封锁公共入口上的管理路径。
如要求入口实施路径级限制，需另外评估[受信七层代理与重新加密](../../docs/guides/server/reverseproxy.adoc#L56)，不能沿用透传的转发头假设。
数据库 TLS 是从每个 Keycloak Pod 发起的另一条连接，站内 [JGroups mTLS](03-jgroups.md) 又是第三套连接。

<a id="reconciliation"></a>

## 5. 提交 CR 后，Operator 实际维护什么

CRD 是 API Server 接受的资源结构，CR 是某个站点的期望配置，Operator 负责反复比较期望与实际状态。
下表用于上线时核对产物，详细的[协调循环](10-operator-internals.md#reconcile)、[首次创建时序](10-operator-internals.md#first-run)和[更新决策](10-operator-internals.md#updates)单独展开。

| 观察点 | 源码入口 | 对部署人员的意义 |
| --- | --- | --- |
| 资源与控制器 | [依赖声明](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L72)、[KeycloakController.reconcile()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L112) | 未设置 `instances` 时控制器可补成 1；OpenShift 自动主机名也可能按站点生成，所以蓝图必须显式统一公共 URL |
| 目标工作负载 | [initialDesired()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L123)、[createBaseDeployment()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L289) | 类名含 Deployment，但创建的是 `StatefulSet/keycloak`；`stateless` 是会话存储特性，不是 Kubernetes 工作负载类型 |
| 服务器参数 | [configureDistOptions()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDistConfigurator.java#L341)、[addEnvVars()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L459) | `KC_HOSTNAME`、`KC_FEATURES`、`KC_DB_URL` 等来自 CR，默认配置还包含 [health-enabled 和 cache=ispn](../../operator/src/main/java/org/keycloak/operator/Constants.java#L60) |
| 服务与发现 | [业务 Service](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakServiceDependentResource.java#L50)、[发现 Service](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDiscoveryServiceDependentResource.java#L41) | `keycloak-service` 暴露业务与内部管理端口；`keycloak-discovery` 是允许发布未就绪地址的 Headless Service，不是登录入口 |
| 入口路由 | [KeycloakIngressDependentResource.desired()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakIngressDependentResource.java#L98) | Operator 创建 `keycloak-ingress`，从 URL 取 host、选 `https` 命名端口并设置 OpenShift 透传注解，平台控制器负责实际路由 |
| 策略与指标 | [网络策略生成](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakNetworkPolicyDependentResource.java#L71)、[ServiceMonitor 激活条件](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakServiceMonitorDependentResource.java#L48) | 默认 HTTP(S) 和管理端口来源并未自动收紧；可选 ServiceMonitor 还取决于指标开关、监控 CRD 和采集器配置 |
| 依赖变化 | [WatchedResources.annotateDeployment()](../../operator/src/main/java/org/keycloak/operator/controllers/WatchedResources.java#L78) | 受监控资源的内容哈希进入 Pod 模板，Secret 或 ConfigMap 的有效变更可引起重启，不能假定两站点同时热加载 |

[官方说明](../../docs/guides/operator/advanced-configuration.adoc#L139)给出约一分钟的引用检查周期，轮换时应留出检测、重新调度和探针通过的时间。
生产放流前按[官方网络策略示例](../../docs/guides/operator/advanced-configuration.adoc#L469)限制业务端口来源为可信入口，管理端口仅供探测与授权监控，并确认当前 CNI 实际执行这些策略。
不要在两站点分别手改 Operator 生成的 StatefulSet 或 Service 作为长期配置，后续协调可能覆盖手工修改。

<a id="rollout"></a>

## 6. 渲染、预检与逐站点上线

以下步骤用于**新建 V2 部署**，不是将运行中的 V1 原地滚动改为 V2。
若原来依赖外部 Infinispan，请先阅读[官方迁移流程](../../docs/guides/high-availability/multi-cluster-v2/migrate-from-v1-to-v2.adoc#L89)，评估进行中的认证、授权码和临时锁定状态丢失的影响。

### 6.1 渲染两个 CR，先对比再应用

在同一个 Bash 会话中执行，先把 `KC_IMAGE` 设为与 Operator 版本匹配、经过批准且两边均可拉取的未优化镜像地址，建议固定到不可变摘要。

```bash
set -euo pipefail
: "${KC_IMAGE:?请先设置 KC_IMAGE}"
export KC_IMAGE
export KC_PUBLIC_URL='https://auth.example.com'
export KC_DB_HOST='db-writer.example.com'
for site in a b; do
  KC_CLUSTER="iam-$site" envsubst '${KC_PUBLIC_URL} ${KC_DB_HOST} ${KC_IMAGE} ${KC_CLUSTER}' \
    < keycloak-v2.yaml.in > "keycloak-$site.yaml"
  kubectl --context "ocp-$site" -n keycloak apply --dry-run=server -f "keycloak-$site.yaml"
done
```

本例两份渲染结果应当只有 `iam-a` 与 `iam-b` 不同；若发现镜像、域名或数据库地址意外不同，先停止部署。
服务端 dry-run 不能替你验证镜像可拉取、数据库可写、Secret 内容正确或 LB 已经可达。

### 6.2 先上线 A，确认后再上线 B

```bash
apply_site() {
  local site="$1"
  local -a kc=(kubectl --context "ocp-$site" -n keycloak)
  "${kc[@]}" apply -f "keycloak-$site.yaml"
  "${kc[@]}" wait --for=condition=Ready --timeout=10m keycloaks.k8s.keycloak.org/keycloak
  "${kc[@]}" wait --for=condition=RollingUpdate=False --timeout=10m keycloaks.k8s.keycloak.org/keycloak
  "${kc[@]}" rollout status statefulset/keycloak --timeout=10m
  "${kc[@]}" get keycloaks.k8s.keycloak.org/keycloak -o json | jq -e '
    .metadata.generation as $g | .status as $s |
    {generation: $g, observed: $s.observedGeneration, conditions: $s.conditions},
    ($g != null and $s.observedGeneration == $g and
      all(["Ready", "HasErrors", "RollingUpdate"][]; . as $kind |
        any($s.conditions[]; .type == $kind and .observedGeneration == $g and
          .status == (if $kind == "Ready" then "True" else "False" end))))'
}
apply_site a
# A 的检查及必要的首次初始化完成后，在同一会话执行：apply_site b
```

官方[等待条件](../../docs/guides/high-availability/partials/building-blocks/verifying-deployment.adoc#L8)为 `Ready` 和 `RollingUpdate=False`，这里额外核对 `HasErrors`、`observedGeneration` 与 StatefulSet，防止误读前一版状态。
如果状态尚未收敛，先查本次变更和控制器状态，不要因上一版 `Ready=True` 就批准放流。

| 观察值 | 能证明什么 | 仍需确认 |
| --- | --- | --- |
| `Ready=True` | Operator 看见达到目标数量的就绪副本且没有阻止就绪的条件 | 该条件不替代用户侧端到端登录或跨站点检查 |
| `HasErrors=False` | 未记录阻断错误 | [警告也能写入 message](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakStatusAggregator.java#L98)，仍需查看缺失引用和配置提示 |
| `RollingUpdate=False` | 当前不处于控制器报告的滚动更新中 | 单独看这个值不能证明部署健康，重建时可能一度没有副本 |
| `RecreateUpdateUsed` | 上一次更新采取的策略及原因 | 不表示另一个站点也已经升级或数据库可以回退 |

判断逻辑见 [KeycloakController.updateStatus()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L234) 和 [KeycloakStatusAggregator.build()](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakStatusAggregator.java#L135)。
检查 A 通过后再执行 `apply_site b`，让 B 使用同一数据库；不要重复导入 Realm 或为两个站点各建一份 `orders-web`。

<a id="traffic"></a>

## 7. 站内与站外流量怎样接通

### 7.1 先区分四种网络连接

| 连接 | 路径 | 选择依据 |
| --- | --- | --- |
| 正常登录 | 浏览器 → `auth.example.com:443` → 外部 LB → A 或 B 的 Router → 就绪 Pod `:8443` | 外层选健康站点，Router 按 SNI 和 `keycloak-service` 的可用后端选 Pod，TLS 在 Pod 终止 |
| 节点探测 | kubelet → 该 Pod 的管理地址 `:9000` | `/health/started`、`/health/live`、`/health/ready` 分别用于启动、存活和服务资格 |
| 站点探测 | 外部 LB 的健康检查器 → 各自站点入口 `:443` → Router → 就绪 Pod `:8443/lb-check` | 对每站单独发 `GET /lb-check` 并要求 HTTP 200，不能两次都解析到同一个全局 LB |
| 内部状态与通知 | Pod → PostgreSQL `:5432`；同组 Pod 间使用 TCP `7800`、`57800` | 认证状态由共享库接续；本组缓存失效通过 `work`，跨站通过数据库事件传递 |

Service 和 EndpointSlice 描述候选后端，不一定存在一次额外的 ClusterIP 转发；图中 Router 代表实际入口数据通路。
[关闭粘性](https://www.keycloak.org/high-availability/multi-cluster-v2/deploy-keycloak-kubernetes#multi-cluster-v2-sticky-sessions)允许新连接选择其他后端，不表示每条 HTTP 请求都换站，长连接与连接池仍可复用原后端。
OpenShift 的两个 HAProxy 注解只作用于站内入口，外部 LB 的健康检查、连接分配和失败阈值要另外设置，具体示例见 [05 第 7 节](05-multi-cluster-v2.md#operator-blueprint)。

### 7.2 A 返回登录页后不可用，B 如何继续

```mermaid
sequenceDiagram
    autonumber
    participant U as 浏览器
    participant W as orders-web 后端
    participant G as 外部 LB 与站点检查器
    participant A as Router A 与就绪 Pod
    participant B as Router B 与就绪 Pod
    participant D as 共享数据库
    U->>G: GET /realms/acme/protocol/openid-connect/auth
    G->>A: 透传到 A 的 8443
    A->>D: 保存根认证会话和标签页进度
    A-->>U: 原路返回登录表单和 Cookie
    Note over G,A: A 的最后一个就绪后端退出，站点入口不再能转发
    G->>A: GET /lb-check，定向到 A
    A--xG: 无就绪后端，连接失败或非 200
    G->>B: GET /lb-check，定向到 B
    B-->>G: 200 UP
    Note over G,B: 达到摘流阈值后，后续新连接使用 B
    U->>G: POST /realms/acme/login-actions/authenticate<br/>浏览器向原公共域名提交有效表单
    G->>B: 站点 B 的 Router 选择就绪 Pod
    B->>D: 读取已提交进度，认证成功后保存会话和授权码数据
    B-->>U: 原路返回 302 到应用回调
    U->>W: GET https://orders.example.com/callback?code=…&state=…
    W->>G: POST /realms/acme/protocol/openid-connect/token
    G->>B: 应用后端独立连接
    B->>D: 核对会话与一次性授权码
    B-->>W: 原路返回令牌集
```

这个例子要求先前事务已提交，用户 Cookie、表单和应用的 `state`、PKCE 数据仍有效，且 B 能访问可写数据库及所需身份源。
站点切换不会搬迁现有 TCP 连接，也不会保证在途请求一定成功；换码响应丢失时，不能让代理盲目重放同一份授权码。
详细断点见 [Stateless 登录状态](01-stateless.md)、[应用侧登录时序](../application-flows/03-web-code.md)和[跨集群失效链路](06-invalidation.md)。

**站点检查的关键不是看到一次 `UP`，而是验证最后一个后端不就绪时，入口确实不再返回 `200`。**
[LoadBalancerResource.getStatusForLoadBalancer()](../../services/src/main/java/org/keycloak/services/resources/LoadBalancerResource.java#L66) 只汇总已安装检查器的 `isDown()`，本仓库的[远程检查工厂](../../model/infinispan/src/main/java/org/keycloak/connections/infinispan/remote/RemoteLoadBalancerCheckProviderFactory.java#L69)仅对旧 `multi-site` 启用。
不能用直接访问单个 Pod 的 `/lb-check` 替代通过站点 Router 的检查，更不能仅凭该结果判断数据库同步状态。

<a id="acceptance"></a>

## 8. 验收：从一个 Pod 到两个站点

### 8.1 确认 Operator 生成的对象

```bash
set -euo pipefail
for ctx in ocp-a ocp-b; do
  kc=(kubectl --context "$ctx" -n keycloak)
  echo "$ctx"
  "${kc[@]}" get statefulset/keycloak service/keycloak-service service/keycloak-discovery ingress/keycloak-ingress
  "${kc[@]}" get pods -l app.kubernetes.io/instance=keycloak -o wide
  "${kc[@]}" get endpointslices.discovery.k8s.io -l kubernetes.io/service-name=keycloak-service -o json \
    | jq -r '.items[].endpoints[] | [.targetRef.name, .addresses[0], .conditions.ready] | @tsv'
  "${kc[@]}" get statefulset/keycloak -o json | jq '
    .spec.template.spec.containers[] | select(.name == "keycloak") |
    {image, args, readiness: .readinessProbe.httpGet,
     options: [.env[] | select(.name == "KC_HOSTNAME" or .name == "KC_FEATURES" or
       .name == "KC_CACHE_EMBEDDED_CLUSTER_NAME" or .name == "KC_METRICS_ENABLED")]}'
done
```

先对照 Pod 名和地址确认每站有三个就绪副本，再比较实际镜像与关键开关，不要把未就绪的发现 Service 地址计入业务后端。
如果 Pod 已就绪但外部请求失败，检查 `Ingress` 的 host、OpenShift Route 的透传模式、业务 Service 端口、证书 SAN 和站内 NetworkPolicy。

### 8.2 固定站点验证，不关闭 TLS 校验

从能够直连站点入口并信任其证书链的维护环境执行，示例假设 `acme` 已创建且使用默认根路径和 443 端口。
`--resolve` 改变目标连接地址，保留 `auth.example.com` 的 SNI、Host 及证书验证，避免检查 A 时又被全局 LB 分配到 B。

```bash
set -euo pipefail
host=auth.example.com
for target in 192.0.2.10 192.0.2.20 global; do
  opts=(-sS --max-time 10 --noproxy "$host")
  if [[ "$target" != global ]]; then opts+=(--resolve "$host:443:$target"); fi
  echo "Checking $target"
  code=$(curl "${opts[@]}" -o /dev/null -w '%{http_code}' "https://$host/lb-check")
  test "$code" = 200
  curl -f "${opts[@]}" "https://$host/realms/acme/.well-known/openid-configuration" \
    | jq -e --arg issuer "https://$host/realms/acme" \
      '.issuer == $issuer and .authorization_endpoint == ($issuer + "/protocol/openid-connect/auth") and .token_endpoint == ($issuer + "/protocol/openid-connect/token")'
done
```

两个站点均通过后，确认公共 DNS 指向全局入口并检查实际连接分布；若首次上线尚未切换 DNS，先只检查两个 VIP，放流后再检查 `global`。
官方示例比较 issuer，本文还核对授权和令牌端点，避免将内部主机名或端口泄漏给客户端。

### 8.3 放量前必须能回答的五个问题

| 演练 | 合格证据 | 若不符合先检查 |
| --- | --- | --- |
| 单 Pod 不就绪 | 业务端点集排除该 Pod，本站 `/lb-check` 仍成功 | kubelet 探针、EndpointSlice、Router 后端刷新 |
| 整站摘流 | A 无就绪后端时定向检查失败，新连接转 B，B 的延迟与错误率仍在目标内 | 探测的是业务路径还是 Router 自身，SNI、Host、阈值和单站容量 |
| 跨站继续登录、换码及刷新 | 能完成第 7 节的登录，旧授权码不能再次消费，已注销会话不能继续刷新 | 两边 issuer、数据库和应用事务是否一致，是否有流量仍指向旧站点 |
| Realm 配置失效 | B 先预热配置，A 更新后，B 的不同 Pod 都能重新读到新值 | 集群名、时钟、`JGROUPS_PING` 和 `CLUSTER_EVENT`，见[只读观测 SQL](07-deployment.md) |
| 数据库 writer 切换与恢复 | 两站重连同一正确 writer、同步保护恢复，记录请求失败窗口和需重新登录人数 | 数据库厂商的接管与隔离流程、连接池重连、恢复后缓存清理 |

以上故障演练应在隔离环境进行，不能在生产库通过手动删除成员或事件记录来模拟站点退出。
同步复制也不意味着所有临时会话数据都必然零损失，见[官方对异步提交窗口的说明](../../docs/guides/high-availability/multi-cluster-v2/concepts.adoc#L117)。

## 9. 运行期变更与升级

**OLM 的 `Manual` 与 Keycloak CR 的 `update.strategy: Auto` 不冲突。**
前者决定谁批准安装新版本的 Operator，后者决定当前 Operator 如何更新它管理的服务器副本。

| 改动 | 谁决定 | 推荐操作 |
| --- | --- | --- |
| 升级 Operator | OLM 订阅与审批流程 | 先检查 CRD、服务器版本、默认镜像联动和数据库备份，分别审批两个集群 |
| 变更镜像或服务器配置 | [AutoUpdateLogic](../../operator/src/main/java/org/keycloak/operator/update/impl/AutoUpdateLogic.java#L90) 根据兼容性检查 Job 的结果决定滚动或重建 | `Auto` 是官方蓝图显式选择，不是[当前默认策略](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/spec/UpdateSpec.java#L45)，不兼容时可能[先缩容到零](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L643) |
| 轮换数据库 CA、业务证书或凭据 | 每个集群内的 Operator 分别检查引用变化 | 先建立新旧材料兼容窗口，再逐站更新和定向验证，确认所有实例切换后再撤旧材料 |
| 同一主次版本内升级补丁 | 站点运维流程和兼容性判断 | 官方建议逐站推进，尽快完成另一站，避免两个站点长时间版本不一致 |
| 主版本或次版本升级 | 共享数据库迁移和全站维护计划 | 按[官方 V2 升级指南](../../docs/guides/high-availability/multi-cluster-v2/upgrades.adoc#L15)先停其余站点，升级并验证保留站点，再部署其余站点，不支持不同主次版本跨站并行运行 |

不要把流量切回旧站点当作数据库迁移后的通用回滚方案，必须先确认旧版本能读取当前 schema 和数据，必要时按已演练的恢复方案处理。

## 10. 源码测试入口与验证边界

在仓库根目录可以运行 Operator 的单元测试，`operator` 需要单独的 Maven profile，且该模块将 Surefire 绑定在 [verify 阶段](../../operator/pom.xml#L360)。

```bash
./mvnw -B -ntp -Poperator -pl :keycloak-operator -am verify \
  -Dtest='org.keycloak.operator.testsuite.unit.*Test' \
  -Dsurefire.failIfNoSpecifiedTests=false
```

| 关注点 | 仓库测试 |
| --- | --- |
| 默认副本、OpenShift 默认主机名和状态 | [KeycloakControllerTest.testCRDefaults()](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/KeycloakControllerTest.java#L45)、[KeycloakStatusTest.testReadyWithWarning()](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/KeycloakStatusTest.java#L55) |
| 特性、数据库、主机名字段到环境变量 | [KeycloakDistConfiguratorTest.enabledFeatures()](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/KeycloakDistConfiguratorTest.java#L55)、[db()](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/KeycloakDistConfiguratorTest.java#L96)、[hostname()](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/KeycloakDistConfiguratorTest.java#L115) |
| 探针、入口 TLS、网络来源和依赖变化 | [PodTemplateTest.testDefaults()](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/PodTemplateTest.java#L517)、[IngressLogicTest.testHttpSpecWithTlsSecret()](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/IngressLogicTest.java#L165)、[NetworkPolicyLogicTest.testHttpsOnly()](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/NetworkPolicyLogicTest.java#L97)、[WatchedResourcesTest.testHashing()](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/WatchedResourcesTest.java#L50) |

本次运行上述命令，9 个测试类、105 个用例全部通过，没有跳过项。
两站点模板均通过本次构建生成的 `v2beta1` CRD 的 `spec` 结构校验，另用实际 Operator 类离线读取两份 CR，核对了主机名、特性、连接池、Service 端口、Ingress 透传注解和网络策略生成结果。
这些检查不能替代真实 Kubernetes 准入检查、站点 LB 选路、数据库接管和生产容量测试。
