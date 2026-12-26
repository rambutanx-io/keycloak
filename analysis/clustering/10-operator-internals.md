# 10｜Keycloak Operator 工作原理与工作流程

[集群专题](README.md) · [09｜官方 V2 部署蓝图与 CR](09-operator-blueprint.md#manifest) · [05｜请求和故障切换路径](05-multi-cluster-v2.md#k8s-path) · [Operator 模块](../../operator/README.md)

**Keycloak Operator 的工作是让 Kubernetes 中的实际部署逐步符合 `Keycloak` 资源声明的目标，而不是代替 Keycloak 处理认证请求。**
例如，修改 `spec.instances: 3` 为 `4` 时，Operator 更新 StatefulSet 的期望副本数，但创建第四个 Pod、把它调度到节点、判断它是否就绪和给它分配登录流量，分别由其他组件完成。
本文以当前仓库 `f6404f22b0` 的业务源码和 [09 的双站点模板](09-operator-blueprint.md#manifest)为例，沿 `Keycloak/keycloak` 的生命周期跟读；相同机制也适用于单集群部署。

**源码分篇：** [11｜CRD 如何生成](11-keycloak-crd.md) · [12｜CR 如何表达目标](12-keycloak-cr.md) · [13｜三者联合工作流程与 API Server 实验](13-operator-lifecycle.md)。

**按问题跳转：** [谁负责什么](#principle) · [Realm 导入](#realm-import) · [客户端控制器](#client-controller) · [什么触发协调](#events) · [一次 reconcile](#reconcile) · [首次部署](#first-run) · [配置转换](#mapping) · [扩容与证书轮换](#changes) · [升级决策](#updates) · [故障与删除](#recovery) · [状态排查](#status) · [测试证据](#tests)。

<a id="principle"></a>

## 1. 工作原理：声明目标，而不是给服务器逐条发命令

### 1.1 `kubectl apply` 之后发生了什么

假设维护人员提交 `kind: Keycloak`、`metadata.name: keycloak`、`spec.instances: 3`。
API Server 接受对象，只说明这份资源已经过准入并保存，不代表三个服务器已经创建，更不代表外部用户可以登录。

| 名词 | 在本例中是什么 | 如何观察 |
| --- | --- | --- |
| CRD（CustomResourceDefinition） | API Server 接受的资源类型、版本和字段结构，本例为 `keycloaks.k8s.keycloak.org` | [Keycloak Java 类型](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/Keycloak.java#L32)声明 API 组、版本及命名空间范围 |
| CR（Custom Resource） | `keycloak` 命名空间中名为 `keycloak` 的对象 | `metadata` 标识资源，`spec` 声明目标，`status` 记录控制器最近的观察 |
| Operator | 独立运行的控制器程序，使用 [Quarkus Operator SDK](../../operator/pom.xml#L81) 和 Kubernetes 客户端 | 观察 Operator 的 Deployment、权限、日志和所监听的命名空间 |
| Reconciler | 处理某类主资源的协调器，本例是 `KeycloakController` | [reconcile()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L112) 每次拿到当前 CR 和本轮上下文 |
| Dependent Resource | 由主资源派生或关联的对象，例如 StatefulSet、Service、Ingress | 看对象的 `ownerReferences`、标签、实际规格与状态，不能只按名字判断归属 |
| Operand | 被 Operator 管理的 Keycloak 服务端实例 | 查看 StatefulSet、Pod、探针和真实的 OIDC 请求 |

```mermaid
flowchart TB
    Admin[运维或 GitOps] -->|写入 Keycloak CR 的 spec| API[Kubernetes API Server]
    API -.->|主资源与关联资源变化| O[Keycloak Operator]
    O -->|提交期望资源并回写 CR status| API
    API -->|StatefulSet 期望副本| STS[StatefulSet 控制器]
    STS -->|创建或替换 Pod 对象| PO[Pod]
    SCH[调度器与 kubelet] -->|调度、启动、探测| PO
    PO -.->|经 kubelet 和控制器反馈状态| API
    API -.->|Service 与就绪端点| R[站点 Router]
    U[浏览器或应用后端] -->|业务 HTTPS| L[外部 LB]
    L --> R
    R -->|仅转给可服务的后端| PO
    PO -->|JDBC| D[(共享数据库)]
```

实线中的两条入口分别是运维人员访问 Kubernetes API，以及用户访问身份服务；两者不会串成一次请求。
如果 Operator 暂时停机，已在运行的 Pod 仍可处理登录，原生 StatefulSet 控制器仍可按已保存的规格补副本；新 CR 变更、被引用配置变化的协调和 CR 状态回写则会延后。
反过来，Operator 进程健康也不能证明 PostgreSQL、上游 IdP 或用户登录路径健康。

### 1.2 一个 Operator 里不只有一种控制器

| 资源 | 主要入口 | 负责的事情 |
| --- | --- | --- |
| `Keycloak` | [KeycloakController](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L85) | 管理服务端工作负载及配套资源，是本文主线 |
| `KeycloakRealmImport` | [KeycloakRealmImportController.reconcile()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakRealmImportController.java#L55) | 找到目标 Keycloak 和 StatefulSet，具备就绪副本后才协调导入 Secret 与 Job，不是持续同步所有 Realm 数据 |
| `KeycloakOIDCClient`、`KeycloakSAMLClient` | [OIDC 控制器](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakOIDCClientController.java#L36)、[SAML 控制器](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakSAMLClientController.java#L27) | 在满足对应功能和授权条件时，通过[客户端协调逻辑](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakClientBaseController.java#L156)转换客户端表示并调用管理接口 |

因此不能把“服务器部署控制器不处理登录请求”误读为“Operator 永远不会调用 Keycloak HTTP API”。
在 V2 中，两个控制平面各有一份服务器 CR，共享数据库中的 Realm、用户和客户端却不是两套独立数据，应指定一个明确的配置来源，避免两站点同时管理同一业务对象。

### 1.3 从安装产物找到控制器入口

在默认构建的 `operator/target/kubernetes/kubernetes.yml` 里，先找 `Deployment/keycloak-operator` 以及它使用的 `ServiceAccount/keycloak-operator`，不要把它们与运行身份服务的 `StatefulSet/keycloak` 混在一起。
[operator/pom.xml](../../operator/pom.xml#L25) 默认生成监听当前命名空间的配置，[cluster-wide 构建分支](../../operator/pom.xml#L455)则选择所有命名空间，实际范围还应核对安装方式、运行配置和 RBAC。
本次默认构建生成了四个控制器对应的 ClusterRole 和命名空间 RoleBinding，另有源模板中的[集群级授权](../../operator/src/main/kubernetes/kubernetes.yml#L2)，不能仅因看到 ClusterRole 就推断能在所有命名空间管理服务器。

源码调试可从 `Reconciler<T>` 的类型参数反查主资源，从 `@Workflow` 看有哪些依赖，再到单个依赖类的 `desired()` 查看目标对象如何生成。
例如 `KeycloakController` 能显式执行工作流，而 `KeycloakClientBaseController` 还实现了 `Cleaner<R>`，后者需要处理 Kubernetes 对象之外的服务器端客户端删除。

<a id="events"></a>

## 2. 谁触发下一轮协调

Operator 不是每分钟重新部署一次所有资源，也不是只在执行 `kubectl apply` 时运行一次。
SDK 把主资源变化、关联资源事件和定时重查转成针对相应 CR 的协调请求，控制器根据**当时观察到的状态**决定怎么做。
事件可能合并，缓存中的状态也可能暂时滞后；不能把一次事件等同于一次更新或一次 Pod 重启。

| 触发来源 | 本仓库的实现 | 举例 |
| --- | --- | --- |
| 主 CR 创建、规格和注解变化 | [ControllerConfiguration](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L84) 设置 `generationAwareEventProcessing=false`，允许处理不改变 `generation` 的注解变化 | 修改 `spec.instances`，或请求暂停协调 |
| 受管资源变化 | [Workflow 声明](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L69)与各依赖的 Informer，如 [StatefulSet 的标签选择器](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L82) | StatefulSet 的就绪数、修订版本变化，或受管 Service 需要纠正 |
| 更新检查 Job | [prepareEventSources()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L107) 显式增加 Job 事件源，使用[专用标签选择器](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakUpdateJobDependentResource.java#L67) | 兼容性检查运行或结束后，控制器可以继续此前中断的决策 |
| 未就绪时重查 | [正常返回分支](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L201)使用 [RETRY_DURATION](../../operator/src/main/java/org/keycloak/operator/Constants.java#L96)，当前为 10 秒 | 首次部署暂时没有足够的就绪副本 |
| 已就绪且有受监控引用 | [isWatching()](../../operator/src/main/java/org/keycloak/operator/controllers/WatchedResources.java#L111) 为真时按[默认 60 秒](../../operator/src/main/resources/application.properties#L11)安排下一轮 | 同名 TLS Secret 已换证，但 `Keycloak.spec` 没变 |

10 秒和 60 秒是这两个分支的重调度间隔，不是所有协调的固定周期，更不是用户请求的重试时间。
其他事件可以更早触发协调；发生异常时走 `updateErrorStatus()` 和框架的错误处理，不能把异常重试也简单理解成每 10 秒一次。
这里的 `WatchedResources` 是引用收集与重新读取逻辑，不要据名称推断它对每个外部 Secret 都建立了即时推送通道。

<a id="reconcile"></a>

## 3. 核心工作流程：一次 `KeycloakController.reconcile()`

```mermaid
flowchart TD
    E[收到某个 Keycloak CR 的协调请求] --> P{请求暂停或刚解除暂停}
    P -->|是| PA[更新暂停标记或直接返回]
    P -->|否| D{需要补全默认字段}
    D -->|是| PATCH[仅修补 spec，立即重新调度]
    D -->|否| OLD[读取属于当前 CR 的 StatefulSet]
    OLD --> NEW[initialDesired 构造目标模板]
    NEW --> U[UpdateLogicFactory 选择更新逻辑]
    U --> WAIT{本轮需先等更新检查吗}
    WAIT -->|是| JOB[创建或等待 Job，提前返回]
    WAIT -->|否| W[显式执行受管资源工作流]
    W --> S[聚合当前可见的状态]
    S --> CH{status 与上次不同}
    CH -->|是| WRITE[patchStatus]
    CH -->|否| NO[noUpdate]
    WRITE --> NEXT[根据就绪与引用状态决定是否重调度]
    NO --> NEXT
```

### 3.1 逐段对照源码

| 步骤 | 代码与数据 | 本轮可能在哪里结束 |
| --- | --- | --- |
| 1. 暂停检查 | [第 113 行起](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L113)读取 `operator.keycloak.org/pause` 与 `operator.keycloak.org/paused` | 请求暂停时写入确认注解或直接返回；解除时先移除确认注解，再重调度 |
| 2. 补默认值 | [第 136 行起](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L136)检查 `instances`，特定 OpenShift 入口还会尝试补 hostname | 需要补值时返回 `patchResource(...).rescheduleAfter(0L)`，这一轮不继续生成工作负载 |
| 3. 取当前状态 | [第 165 行](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L165)从上下文取 StatefulSet，并检查 `hasOwnerReferenceFor(kc)` | 同名但不属于该 CR 的对象不被当作当前受管实例，名称冲突仍需排查 |
| 4. 算期望状态 | [initialDesired()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L123) 根据 CR、Operator 配置及外部引用构造目标 StatefulSet | 此时只是生成 Java 对象，不表示 API Server 已接收，更不表示 Pod 已启动 |
| 5. 选更新方式 | [UpdateLogicFactory.create()](../../operator/src/main/java/org/keycloak/operator/update/UpdateLogicFactory.java#L40) 与 [BaseUpdateLogic.decideUpdate()](../../operator/src/main/java/org/keycloak/operator/update/impl/BaseUpdateLogic.java#L60) | 如果返回非空的 `Optional<UpdateControl>`，控制器直接返回，例如等待 `Auto` 检查 |
| 6. 执行工作流 | `@Workflow(explicitInvocation = true)` 对应显式调用 [reconcileManagedWorkflow()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L180) | 依赖有各自的条件和生命周期，注解中的排列不等于强制串行创建顺序 |
| 7. 汇总与回写 | [updateStatus()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L234) 读取本轮之前取得的工作负载状态，更新逻辑补充决策原因 | [状态相同不回写](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L191)，变化时才 `patchStatus`；是否重调度另作决定 |

控制器使用 [ContextUtils](../../operator/src/main/java/org/keycloak/operator/ContextUtils.java#L46) 在同一轮里传递当前 StatefulSet、期望 StatefulSet、更新类型和原因。
这个上下文不是登录请求的 `KeycloakSession`，也不是用于跨进程恢复的持久数据库。
进程重启后能重新判断，是因为 CR、StatefulSet、引用资源、注解和 Job 状态仍可从 Kubernetes 读取。

### 3.2 三种“返回”不要混淆

- `patchResource` 修改主资源本身，例如补上缺失的期望副本数；管理员可能看到 `spec` 被写回。
- `patchStatus` 回写观察结果，不表示请求修改了 `spec`，也不表示全局 LB 已开始转发。
- `noUpdate` 只表示不需要再写主资源；本轮可能已创建检查 Job、改过子资源，或者安排了下一次协调。

**暂停不是停机。**
`pause=true` 使这条部署协调路径提前返回，`paused=true` 是控制器的确认标记，常量见 [Constants](../../operator/src/main/java/org/keycloak/operator/Constants.java#L41)。
已经存在的 StatefulSet、Pod 和站点路由仍按各自控制器的规则运行；计划维护要独立摘流，不能用暂停注解代替。

<a id="first-run"></a>

## 4. 工作流程一：从空命名空间中的 CR 到三个可服务副本

假定 Operator、CRD、数据库、TLS Secret 与 CA 等[前置依赖](09-operator-blueprint.md#prepare)已经就绪，首次提交的 CR 明确写了 `instances: 3`，未指定自定义引导账号。
以下是一种可能的协调顺序，图中特意把“提交资源”和“观察到资源已就绪”分开。

```mermaid
sequenceDiagram
    autonumber
    participant A as 维护人员
    participant K as Kubernetes API
    participant O as KeycloakController
    participant W as 受管资源工作流
    participant S as StatefulSet 控制器与 kubelet
    participant P as Keycloak Pods
    A->>K: kubectl apply，写入 Keycloak CR
    K-->>O: 主资源事件触发 reconcile()
    O->>O: initialDesired()，未找到已有 StatefulSet
    O->>O: decideUpdate() 首次创建跳过兼容性检查
    O->>W: reconcileManagedWorkflow()
    W->>K: 按条件管理初始 Secret、Service、Ingress 等
    opt 本轮还没有观察到初始 Secret
        W-->>O: StatefulSet 的前置条件尚未满足
        O->>K: 回写未就绪状态
        K-->>O: 依赖变化或重调度触发下一轮
        O->>W: 重新计算目标并执行工作流
    end
    W->>K: 提交 StatefulSet，replicas 为 3
    K-->>S: 观察到期望副本数
    S->>P: 创建并调度 Pod，启动容器并执行探针
    P-->>S: GET /health/ready 逐个成功
    S->>K: 更新 Pod 条件和 StatefulSet 的 readyReplicas
    K-->>O: 状态变化触发新的协调
    O->>K: 汇总并回写 Ready、HasErrors、RollingUpdate
```

1. **引导 Secret 有前置条件**：[KeycloakAdminSecretDependentResource](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakAdminSecretDependentResource.java#L26) 是按需创建的资源；默认生成 `<CR 名>-initial-admin`，不是每轮重新设置数据库管理员密码。
2. **服务器可能晚一轮创建**：[ReconcilePrecondition.isMet()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L112) 要求已观察到默认引导 Secret，或 CR 明确引用自定义引导用户 Secret；后者仍要由部署方确保对象和键实际存在。
3. **创建 StatefulSet 不等于启动 Pod**：Operator 提交目标资源，原生控制器维护副本，调度器选择节点，kubelet 拉取镜像、挂载依赖、启动容器并检查探针。
4. **接流量与 CR 就绪不是同一时刻**：A1 就绪后可先成为站点入口的可用后端，但目标为 3 个时，[readyReplicas 小于期望值](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L245)仍会导致 CR 未就绪。

如果 CR 没有明确填写 `instances`，本基线会先补为 1，并不是从多集群蓝图自动推算为 3。
如果多个站点共用已初始化的 `master`，第二站点的默认 Secret 也不代表数据库会再接受另一套管理员口令，见[引导账号限制](../../docs/guides/operator/advanced-configuration.adoc#L405)。

<a id="mapping"></a>

## 5. 一份 CR 如何变成 Kubernetes 对象

### 5.1 目标模板先计算，再按更新决策调整

[initialDesired()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L123) 先创建基础模板，加入证书、信任库、环境变量、资源要求、缓存文件和引用摘要，再设置版本注解与 StatefulSet 的 Service 名。
[desired()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L164) 随后读取本轮决策；如果需要重建，它可能先返回副本数为零的中间状态，而不是直接提交最终目标。

| 输入 | 生成结果 | 具体实现 |
| --- | --- | --- |
| `metadata.name: keycloak`，`spec.instances: 3` | `StatefulSet/keycloak`，`spec.replicas=3`，服务端容器名为 `keycloak` | [createBaseDeployment()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L289) |
| `spec.image`、`startOptimized` | 选择镜像及是否给启动命令附加 `--optimized`；自定义镜像未显式设置该字段时有不同默认行为 | [镜像和启动参数](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L344) |
| `spec.hostname.hostname`、`spec.features.enabled` | `KC_HOSTNAME`、`KC_FEATURES`，特性列表合为逗号分隔的字符串 | [configureHostname()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDistConfigurator.java#L122)、[configureFeatures()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDistConfigurator.java#L132) |
| `spec.db` | `KC_DB_URL`、连接池参数和通过 `secretKeyRef` 取值的账号、口令 | [configureDatabase()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDistConfigurator.java#L179) |
| `spec.http.tlsSecret` | 挂载 `/mnt/certificates`，指定 `tls.crt`、`tls.key`，影响 Service、Ingress 和探针协议 | [configureTLS()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L260)、[configureHttp()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDistConfigurator.java#L165) |
| `spec.truststores` | 从 Secret 或 ConfigMap 挂载到 `/opt/keycloak/conf/truststores/` 下 | [addTruststores()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L213) |
| `additionalOptions` 的 `cache-embedded-cluster-name` | `KC_CACHE_EMBEDDED_CLUSTER_NAME=iam-a`，另有保留原始选项名的 `KCKEY_...` 变量 | [getDefaultAndAdditionalEnvVars()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L541) |
| Pod 与节点身份 | Downward API 取 `status.podIP`、`metadata.name`、`spec.nodeName`，分别用于绑定、节点名与机器拓扑信息 | [字段引用](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L582) |
| 健康检查与管理接口 | 按协议、端口和相对路径构造 startup、readiness、liveness，不是把外层 `/lb-check` 作为 kubelet 探针 | [探针生成](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L363)、[managementEndpoint()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L664) |

[addEnvVars()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L459) 合并同名环境变量时保留先出现的值，本基线顺序是 `unsupported.podTemplate`、专属字段、默认及附加选项、`spec.env`。
这描述的是模板合并规则，不是所有 Keycloak 配置源的全局优先级，也不是建议使用 `unsupported` 覆盖专属字段。
若配置了 `spec.db.url`，就不要再通过 `additionalOptions` 重复定义 `db-url`，排查时从最终 StatefulSet 模板和状态提示入手。

### 5.2 同一份 CR 的七类受管资源

| 资源 | 本例名称或条件 | 协调边界 |
| --- | --- | --- |
| StatefulSet | `keycloak` | 管理服务器 Pod 模板与副本数，不直接分配用户请求 |
| 引导 Secret | `keycloak-initial-admin` | 与用户自备的数据库、TLS Secret 不同，按引导条件创建 |
| Ingress | `keycloak-ingress` | [入口生成器](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakIngressDependentResource.java#L98)生成规则，真正转发由入口控制器负责 |
| 业务 Service | `keycloak-service` | [选择器和端口](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakServiceDependentResource.java#L50)关联本实例，TLS 示例使用 `https:8443` 和管理端口 `9000` |
| 发现 Service | `keycloak-discovery` | [Headless 配置](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDiscoveryServiceDependentResource.java#L41)允许发布未就绪地址，不能作为业务就绪证明 |
| NetworkPolicy | 默认启用时为 `keycloak-network-policy` | [入站规则](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakNetworkPolicyDependentResource.java#L71)按 CR 生成，实际隔离取决于来源选择器、其他策略与 CNI |
| ServiceMonitor | 功能、指标和监控 CRD 满足条件时 | [ActivationCondition.isMet()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakServiceMonitorDependentResource.java#L48)判断是否启用，缺少前置条件时检查状态消息 |

升级检查 Job 是另一条按需执行的路径，不是首次部署时固定存在的第八个常驻服务。
同样，`KeycloakRealmImport` 创建的导入 Job 与 `keycloak-update-job` 用途不同，不能用其中一个的完成状态判断另一个是否成功。

<a id="changes"></a>

## 6. 工作流程二：扩容、修改配置和轮换证书

### 6.1 改 `instances`，为什么没有更新检查 Job

假设当前三个副本全部就绪，维护人员将同一 CR 的 `spec.instances` 改为 4。

```mermaid
sequenceDiagram
    autonumber
    participant G as GitOps
    participant O as Operator
    participant K as Kubernetes 控制面
    participant P as 新 Pod keycloak-3
    participant R as 站点入口
    G->>K: 修改 Keycloak.spec.instances 为 4
    K-->>O: CR 变更事件
    O->>O: initialDesired() 生成 replicas=4 的目标
    O->>O: decideUpdate() 比较更新哈希，跳过兼容性检查
    O->>K: 仍然协调 StatefulSet 的 replicas 为 4
    K->>P: 创建新 Pod 并启动 Keycloak
    K-->>O: 当前只有 3 个 readyReplicas
    O->>K: 记录尚未达到目标副本数
    P-->>K: 就绪探针通过
    K-->>R: 新就绪端点可供选择
    K-->>O: readyReplicas 达到 4
    O->>K: 条件满足时回写 Ready=True
```

[更新哈希的计算](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakUpdateJobDependentResource.java#L227)会排除副本数、探针、资源要求、调度、NetworkPolicy、Ingress、镜像拉取凭据列表、导入和监控等字段。
这里跳过的是**更新方式选择**，不是跳过工作流本身，最终 `spec.replicas` 仍要从 3 变为 4。
若只手改底层 StatefulSet 的副本数而 CR 仍是 3，后续协调可能将它改回；扩缩容应通过受控的主资源或合适的伸缩接口进行。
V2 下 A 扩为 4 个副本不会自动把 B 也扩为 4 个，两个站点的容量和数据库连接上限要分别核算。

### 6.2 同名 TLS Secret 换证，为什么 CR 没改也会重启

```mermaid
sequenceDiagram
    autonumber
    participant M as 证书管理系统
    participant K as Kubernetes API
    participant O as KeycloakController
    participant W as WatchedResources
    participant S as StatefulSet 控制器
    M->>K: 更新 keycloak-tls-secret 的 data，名称不变
    O->>O: 到期重查或其他事件触发 reconcile()
    O->>W: annotateDeployment() 汇总本轮引用
    W->>K: 按命名空间和名称读取 Secret 与 ConfigMap
    K-->>W: 返回当前资源或缺失结果
    W-->>O: 将内容摘要写入目标 Pod 模板注解
    alt 摘要变化
        O->>K: 协调包含新注解的 StatefulSet
        K-->>S: Pod 模板修订发生变化
        S->>S: 按工作负载策略逐步替换 Pod
    else 仅修改引用对象的标签且内容不变
        O->>O: 这项摘要不触发模板变更
    end
```

[WatchedResources.annotateDeployment()](../../operator/src/main/java/org/keycloak/operator/controllers/WatchedResources.java#L78) 记录受关注的资源类型、缺失的必需对象和模板摘要。
[Utils.getData()](../../operator/src/main/java/org/keycloak/operator/Utils.java#L126) 对 `Secret` 和 `ConfigMap` 取 `getData()`，不是对整个 Kubernetes 对象或 `resourceVersion` 计算摘要。
因此只改标签通常不触发这条重启路径，而同一 Secret 中其他数据键变化也可能影响摘要；不能把 `ConfigMap.binaryData` 自动视为 `getData()` 的一部分。

| 记录位置 | 示例注解，省略 `operator.keycloak.org/` | 回答的问题 |
| --- | --- | --- |
| StatefulSet `metadata.annotations` | `watching-secrets`、`watching-configmaps`、`missing-secrets` | 还要不要定时重查，哪些受监控资源没找到 |
| StatefulSet `spec.template.metadata.annotations` | `watched-secret-hash`、`watched-configmap-hash` | 受引用内容变化是否改变了 Pod 模板 |
| StatefulSet `metadata.annotations` | `update-hash`、`update-revision`、`recreate-update`、`update-reason` | 哪类规格参与升级判断，上次采用了什么更新方式 |
| 检查 Job `metadata.annotations` | `keycloak-hash` | 此 Job 是否还对应当前要检查的 CR 规格 |

这三类摘要分别服务于模板滚动、兼容性决策以及 Job 复用，不能只观察一个 `update-hash` 就判断证书有没有更新。
轮换时应保留新旧证书链兼容窗口，先观察 A 的新修订、就绪与实际 TLS 握手，再处理 B，不要把 `Secret` 更新成功当作两站点都已换证。

<a id="updates"></a>

## 7. 工作流程三：镜像或服务器参数改变，滚动还是重建

### 7.1 先判断需不需要选策略

```mermaid
flowchart TD
    A[已有和期望 StatefulSet] --> F{首次创建}
    F -->|是| W[不执行兼容性判定，继续资源协调]
    F -->|否| H{更新哈希相同}
    H -->|是| W
    H -->|否| C{主容器镜像、参数和相关环境变量相同}
    C -->|是| W
    C -->|否| U{配置的策略}
    U -->|RecreateOnImageChange| I{镜像字符串改变}
    U -->|Explicit| V{旧 revision 存在且相同}
    U -->|Auto| J[启动或等待更新检查 Job]
    I -->|否| R[滚动更新]
    I -->|是| X[先缩到零，再恢复目标副本]
    V -->|是| R
    V -->|否| X
    J -->|检查兼容| R
    J -->|判为不兼容或检查结果异常| X
```

[BaseUpdateLogic.isContainerEquals()](../../operator/src/main/java/org/keycloak/operator/update/impl/BaseUpdateLogic.java#L135) 比较首个容器的镜像、参数和相关环境变量，比较环境变量时排除注入的 Pod IP、机器名和节点名。
只有通过这层筛选后，才执行对应 `onUpdate()`，因此不能仅凭策略名称断言每次 CR 更新都会创建 Job 或重启服务。

| 策略 | 进入策略分支后的实际决策 | 适用边界 |
| --- | --- | --- |
| [RecreateOnImageChange](../../operator/src/main/java/org/keycloak/operator/update/impl/RecreateOnImageChangeUpdateLogic.java#L45) | 镜像字符串不同则重建，相同则滚动 | [当前默认策略](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/spec/UpdateSpec.java#L45)，不能靠同一可变标签识别镜像内容变化 |
| [Explicit](../../operator/src/main/java/org/keycloak/operator/update/impl/ExplicitUpdateLogic.java#L26) | 旧 revision 存在且与新值相同则滚动，缺失或不同则重建 | 运维方承担兼容性判断；仅修改一个不影响容器的字段可能在前面的比较中被跳过 |
| [Auto](../../operator/src/main/java/org/keycloak/operator/update/impl/AutoUpdateLogic.java#L51) | 需要时运行兼容性检查 Job，检查兼容才选择滚动 | [V2 官方样例](09-operator-blueprint.md#manifest)显式选择的策略，不等于任何升级都不停机 |

### 7.2 `Auto` 的两个容器和多轮协调

```mermaid
sequenceDiagram
    autonumber
    participant O as Operator
    participant J as keycloak-update-job
    participant A as actual 初始化容器
    participant F as 共享 emptyDir
    participant D as desired 主容器
    participant S as StatefulSet
    O->>J: onUpdate() 找不到匹配 Job，创建检查任务
    O->>O: 本轮提前返回，不立即替换服务器
    J->>A: 使用当前 StatefulSet 的主容器配置
    A->>F: update-compatibility metadata --file updates.json
    J->>D: 使用期望 StatefulSet 的主容器配置
    D->>F: update-compatibility check --file updates.json
    D-->>J: 检查进程退出，留下容器终止状态
    J-->>O: Job 状态事件触发后续协调
    O->>O: 检查 owner、规格摘要和两个容器的退出码
    alt 兼容
        O->>S: 提交目标 Pod 模板，走滚动更新
    else 需要重建
        O->>S: 保留旧镜像与旧标记，先提交 replicas=0
        S-->>O: 后续协调观察到实际副本数为零
        O->>S: 提交新镜像并恢复目标副本数
    end
```

1. [AutoUpdateLogic.onUpdate()](../../operator/src/main/java/org/keycloak/operator/update/impl/AutoUpdateLogic.java#L51) 在没有 Job 时调用 `updateJobResource.reconcile()`，返回包含 `noUpdate()` 的结果，外层控制器据此提前结束这一轮。
2. [KeycloakUpdateJobDependentResource.createPodSpec()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakUpdateJobDependentResource.java#L144) 使用旧容器生成 `actual`，用目标容器生成 `desired`，移除服务器探针和生命周期钩子，两个容器通过共享 `emptyDir` 传递 `updates.json`。
3. [检查命令与卷路径](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakUpdateJobDependentResource.java#L59)中的实际文件是 `/mnt/keycloak-update-job-temporary-workdir/updates.json`；该 Job 判断能否共存，不直接改数据库、不负责导入 Realm，也不服务登录流量。
4. 控制器复查 [Job 所有者与规格摘要](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakUpdateJobDependentResource.java#L105)，过期 Job 会被删除并等待后续协调；运行中则继续等待，结束但找不到结果 Pod 时也会请求重建检查 Job。
5. [checkUpdateType()](../../operator/src/main/java/org/keycloak/operator/update/impl/AutoUpdateLogic.java#L90) 先看初始化容器，成功后再看主容器；主容器 `0` 表示兼容，`3` 表示不兼容，`1`、`2`、`4` 等错误或能力缺失也会走重建决策。

[Job 配置](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakUpdateJobDependentResource.java#L78)中 `backoffLimit=0`，完成后 TTL 为 30 分钟，检查 Pod 还有[默认 300 秒的运行期限](../../operator/src/main/resources/application.properties#L13)。
Job 不自动重试和控制器因规格变化重新创建 Job 是两件事，排查时要及时保留已脱敏的退出状态与原因。

### 7.3 更新决策如何落实到 Pod

- **滚动**：[handleRollingUpdate()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L622) 标注非重建，返回期望模板，实际 Pod 更新由 Kubernetes StatefulSet 控制器执行。
- **重建**：[handleRecreateUpdate()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L629) 在旧副本仍存在时保留旧镜像、旧 revision 和旧哈希，设置 `migrating=true` 与 `replicas=0`，后续看到实际副本归零才恢复目标状态。
- **双站点**：两个 Operator 不会自动互相排程，某一站的兼容性检查通过也不替另一站批准升级，按[官方 V2 升级规则](../../docs/guides/high-availability/multi-cluster-v2/upgrades.adoc#L15)控制站点顺序与数据库兼容性。

<a id="recovery"></a>

## 8. 工作流程四：故障、自愈、暂停和删除

以站点 A 的 `keycloak-1` 故障为例，先判断进程退出、Pod 被删除，还是整个站点无法接流量。

| 现象 | 首先采取动作的组件 | Operator 在做什么 |
| --- | --- | --- |
| 容器退出或存活探针连续失败 | kubelet 按重启策略处理容器 | 根据后续观察到的副本和错误状态回写条件，不亲自重启进程 |
| Pod 存在但 readiness 失败 | kubelet 更新 Ready，后端端点条件变化，入口控制器更新可选目标 | 当就绪数不足时报告未就绪，不应仅因依赖暂时失败就删除 Pod |
| Pod 对象被删除 | StatefulSet 控制器按已有 `replicas` 补建，调度器与 kubelet 完成运行 | 即使 Operator 暂停，这一层也可以继续工作 |
| 受管 Service 被误改或误删 | Operator 在后续协调中对照 CR 和实际受管对象 | 具备权限且满足条件时纠正差异；若有其他控制器同时修改相同字段，应先解决所有权冲突 |
| A 整站不可达 | 站外负载均衡器按独立检查结果摘掉 A | A 的 Operator 可能同时失联，B 不会因为本地 CR 未改而自动增加副本 |
| 数据库 writer 失效 | 数据库 HA 组件隔离故障并接管，连接池重新连接 | Operator 不选 writer，也不负责复制业务数据 |
| 删除 `Keycloak` 主 CR | Kubernetes 按所有者引用和删除传播策略回收受管对象 | 不会把已有外部 PostgreSQL 当作子资源删除，也不会自动清空业务用户数据 |

删除 CR 与暂停协调完全不同：前者撤销期望对象，后者保留它和已有工作负载。
尤其不要为重新安装 Operator 而删除整个 CRD，[官方安装说明](../../docs/guides/operator/installation.adoc#L304)指出这样会连带清理对应的自定义资源。
与此相关的真实部署删除测试是 [KeycloakDeploymentTest.testBasicKeycloakDeploymentAndDeletion()](../../operator/src/test/java/org/keycloak/operator/testsuite/integration/KeycloakDeploymentTest.java#L94)，不在本文已运行的用例之内。

<a id="status"></a>

## 9. 怎样判断控制器卡在哪一步

### 9.1 不要只看 `Ready`

| 观察项 | 语义 | 常见误读 |
| --- | --- | --- |
| `metadata.generation` | 主资源期望规格的代次 | 注解、Secret 或 ConfigMap 内容变化不必改变这个数字 |
| `status.observedGeneration` | 控制器在状态中记录的已观察代次 | 与 generation 相等不证明所有 Pod 都已换到新版本，也不证明全球入口可用 |
| `status.instances` | 本基线从 StatefulSet 的 `readyReplicas` 汇总的就绪数 | 不能当作 `spec.instances` 的期望值或所有运行中进程数 |
| `Ready` | 期望副本与部署条件的聚合判断 | 不等于每个站点均可写入同一个数据库 |
| `HasErrors` | 协调错误或探测到的部署错误 | 警告也可能在 `False` 时写入 `message` |
| `RollingUpdate` | 对比 StatefulSet 的 `currentRevision` 与 `updateRevision` 等条件 | 为 `False` 时也可能正在缩容重建，不能单独作为成功条件 |
| `RecreateUpdateUsed` | 最近可用的更新决策和原因，初期可为 `Unknown` | 不是当前上线进度百分比，未发生新决策时可能保留旧结果 |

[KeycloakStatusAggregator.build()](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakStatusAggregator.java#L135) 为本轮状态计算默认值，[updateConditionFromExisting()](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakStatusAggregator.java#L173) 对未重新判断的条件可沿用旧值。
排查时还要看每个条件自己的 `observedGeneration`、`lastTransitionTime` 和 `message`，不能只检查最外层代次。
[checkForPodErrors()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L325) 还可能读取异常容器的上一次日志片段写入状态，向外分享诊断信息前先脱敏。

### 9.2 从 CR 到 Job 逐层检查

以下只读命令使用 [09 的资源名](09-operator-blueprint.md#rollout)，在两个站点分别执行，默认不输出 Secret 值、环境变量或完整错误日志。

```bash
set -euo pipefail
for ctx in ocp-a ocp-b; do
  echo "$ctx"
  kc=(kubectl --context "$ctx" -n keycloak)
  "${kc[@]}" get keycloaks.k8s.keycloak.org/keycloak -o json | jq '{
    desired: .spec.instances, ready: .status.instances,
    generation: .metadata.generation, observed: .status.observedGeneration,
    pause: .metadata.annotations["operator.keycloak.org/pause"],
    paused: .metadata.annotations["operator.keycloak.org/paused"],
    conditions: [.status.conditions[]? | {type,status,observedGeneration,lastTransitionTime}]}'
  "${kc[@]}" get statefulset/keycloak -o json | jq '{
    owner: [.metadata.ownerReferences[]? | {kind,name,uid}],
    replicas: .spec.replicas, ready: .status.readyReplicas,
    current: .status.currentRevision, target: .status.updateRevision,
    migrating: .metadata.annotations["operator.keycloak.org/migrating"],
    recreate: .metadata.annotations["operator.keycloak.org/recreate-update"]}'
  "${kc[@]}" get pods -l app.kubernetes.io/instance=keycloak -o wide
  "${kc[@]}" get jobs -l app=keycloak-update-job
  "${kc[@]}" get pods -l job-name=keycloak-update-job -o json | jq '
    .items[] | {pod: .metadata.name,
      exits: [(.status.initContainerStatuses[]?, .status.containerStatuses[]?) |
        {name, code: .state.terminated.exitCode, waiting: .state.waiting.reason}]}'
done
```

如果 `StatefulSet` 不存在，上面的命令会在该处失败，先检查 Operator 监听范围、暂停标志、RBAC、引导 Secret 和主资源的状态消息。
如果工作负载存在而 `currentRevision` 与 `updateRevision` 长期不同，按修订版本定位异常 Pod，核对镜像拉取、证书挂载、数据库连接和就绪探针。
如果 `Ready=True` 但用户仍不能登录，转到 [Router、站点 VIP 与全局入口验收](09-operator-blueprint.md#acceptance)，不要只重复提交 CR。

<a id="realm-import"></a>

## 10. 另一种执行路径：Realm 导入控制器与一次性 Job

以 [12 的 `KeycloakRealmImport/import-acme`](12-keycloak-cr.md#other-crs) 为例，目标是把名为 `acme` 的新 Realm 写入现有服务器使用的数据库，不是创建另一个 Keycloak 集群。

```mermaid
sequenceDiagram
    autonumber
    participant K as Kubernetes API
    participant R as KeycloakRealmImportController
    participant S as Secret 与 Job 依赖
    participant J as 导入 Pod
    participant DB as Keycloak 数据库
    K-->>R: KeycloakRealmImport / import-acme 资源事件
    R->>K: 读取同命名空间 Keycloak 和 StatefulSet
    alt 尚无就绪副本
        R->>K: 回写等待或错误状态并安排重查
    else 至少一个副本就绪且需要创建导入 Job
        R->>S: reconcileManagedWorkflow()
        S->>K: 写入 Secret keycloak-acme-realm，键 acme-realm.json
        S->>K: 提交 Job import-acme 并挂载 Secret
        K-->>J: Job 控制器和 kubelet 启动导入容器
        J->>DB: kc.sh import --file=.../acme-realm.json --override=false
        J-->>K: 进程退出，Job 更新成功或失败计数
        K-->>R: Job 变化触发后续协调
        R->>K: updateStatus() 汇总 Started / Done / HasErrors
    end
```

| 断点 | 如何处理输入 | 可以核对的结果 |
| --- | --- | --- |
| [KeycloakRealmImportController.reconcile()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakRealmImportController.java#L55) | 按 `spec.keycloakCRName` 查找同名 StatefulSet 与 `Keycloak`，同时检查现有 Job 是否属于导入 CR | 条件是 `readyReplicas > 0`，无需等目标 3 个 Pod 全部就绪；找不到目标 CR 时 `require()` 可抛出异常 |
| [工作流依赖](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakRealmImportController.java#L46) | Job 的 `dependsOn` 明确依赖 `realm-import-secret` | 这是代码声明的依赖，不是根据注解书写顺序猜测 |
| [KeycloakRealmImportSecretDependentResource.desired()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakRealmImportSecretDependentResource.java#L27) | 将 `spec.realm` 序列化为 JSON，编码后写入受管 Secret | Secret 名从服务器名与 Realm 名派生，文件名为 `acme-realm.json`，Base64 不是加密 |
| [KeycloakRealmImportJobDependentResource.desired()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakRealmImportJobDependentResource.java#L64) | 以服务器 Pod 模板为基础改写容器，注入占位符引用，重设 `KC_CACHE=local`，令 `app=keycloak-realm-import` | 导入容器不是业务 Service 的后端，也不是新增的常驻 Keycloak 节点 |
| [buildKeycloakJobContainer()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakRealmImportJobDependentResource.java#L150) | 启动 `/opt/keycloak/bin/kc.sh --verbose import --file=/mnt/realm-import/acme-realm.json --override=false` 并移除三个服务器探针 | 导入走独立命令进程，不是向运行中的服务器发送 `POST /admin/realms` |
| [KeycloakRealmImportController.updateStatus()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakRealmImportController.java#L111) | 检查工作负载和 Job 的 `succeeded`、`failed`，由 [StatusBuilder](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/realmimport/KeycloakRealmImportStatusBuilder.java#L47) 汇总状态 | `Done` 说明 Job 报告成功，不代表已有 Realm 被覆盖或后续手工修改会同步回 CR |

[导入 Job 的依赖类](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakRealmImportJobDependentResource.java#L57) 实现的是 `Creator` 与 `GarbageCollected`，不像服务器 StatefulSet 那样持续更新一个运行中模板。
按[官方导入指南](../../docs/guides/operator/realm-import.adoc#L18)，完成并验证后可清理导入 CR 及其 Job，不应通过反复提交同名导入 CR 维护 Realm 配置。

<a id="client-controller"></a>

## 11. 客户端控制器：从 Kubernetes CR 到 Keycloak Admin API v2

### 11.1 协议子类与公共控制器

[KeycloakClientBaseController](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakClientBaseController.java#L100) 用三个泛型参数分别表达 Kubernetes 主资源、服务器端客户端表示、CR 中裁剪过的表示。
公共 `reconcile()` 实现管理调用与状态更新，子类决定协议类型和凭据预处理，当前为[预览功能](../../docs/guides/operator/managing-clients.adoc#L7)。

| 分支 | 输入与转换 | 是否需要再次轮询 |
| --- | --- | --- |
| [KeycloakOIDCClientController.prepareRepresentation()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakOIDCClientController.java#L44) | 从 `auth` 中取 `secretRef`，读取同命名空间 Secret，核对 `operator.keycloak.org/kind: KeycloakOIDCClient` **标签**与键，把值传入目标表示并移除引用字段 | 有 Secret 引用时返回 `true`，以便定时检测引用变化；缺失的必需引用会报错 |
| [KeycloakSAMLClientController.prepareRepresentation()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakSAMLClientController.java#L35) | 使用 `SAMLClientRepresentation`，没有上述 OIDC 密钥展开步骤 | 返回 `false`，不因该预处理分支安排轮询 |

`Secret/keycloak-admin` 用来让 Operator 以管理服务账号登录，OIDC 的 `spec.client.auth.secretRef` 则属于被管理的业务客户端，不能互换。

### 11.2 `orders-web` 创建或更新的调用链

```mermaid
sequenceDiagram
    autonumber
    participant K as Kubernetes API
    participant O as 客户端控制器
    participant A as Keycloak Admin Client
    participant S as Keycloak Server
    K-->>O: KeycloakOIDCClient / orders-web 发生变化
    O->>K: 同命名空间读取 Keycloak CR 及按需引用的 Secret
    O->>O: 核对特性、转换表示、写入 clientId、计算摘要
    alt 目标表示摘要与既有状态一致
        O->>O: 跳过本轮 createOrUpdateClient()
    else 目标表示变化，且控制器检查通过
        O->>K: 读取就绪副本及 keycloak-admin 凭据引用
        O->>A: 构造 master Realm 管理客户端
        A->>S: POST /realms/master/protocol/openid-connect/token<br/>grant_type=client_credentials
        S-->>A: 200 管理访问令牌
        A->>S: PUT /admin/api/acme/clients/v2/orders-web
        S-->>A: 201 创建或 200 更新，返回客户端表示
        A-->>O: 读取服务端 UUID
    end
    O->>K: 必要时回写 status，按引用决定是否重查
```

1. [hasFeatureEnabled()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakClientBaseController.java#L232) 读取目标 `Keycloak.spec.features.enabled`，要求显式包含 `client-admin-api:v2` 或者列表只有 `preview`，不是远程探测服务器的实际构建能力。
2. [reconcile()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakClientBaseController.java#L156) 转为目标表示，补协议判别字段，把 `metadata.name` 写入 `clientId`；目标表示的摘要与既有 `status.hash` 不同时才发起写入。
3. [invoke()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakClientBaseController.java#L304) 先确认至少一个就绪副本，[getAdminClient()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakClientBaseController.java#L329) 读取 `<服务器 CR 名>-admin` 中的 `client-id`、`client-secret`，用 `master` 的客户端凭据流程获取管理权限。
4. [getAdminUrl()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakClientBaseController.java#L444) 在没有地址覆盖时选用站内 Service，按本文示例为 `https://keycloak-service.keycloak.svc:8443`，若配置相对路径则在其后追加，默认不走全局 LB。
5. [AdminRootV2](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakClientBaseController.java#L289) 拼接 [clients/v2](../../rest/admin-v2/api/src/main/java/org/keycloak/admin/api/AdminApi.java#L12)、[客户端标识](../../rest/admin-v2/api/src/main/java/org/keycloak/admin/api/client/ClientsApi.java#L71) 和 [PUT](../../rest/admin-v2/api/src/main/java/org/keycloak/admin/api/client/ClientApi.java#L39)，这里的 `orders-web` 是 `clientId`，不是内部 UUID。
6. [DefaultClientApi.createOrUpdateClient()](../../rest/admin-v2/services/src/main/java/org/keycloak/rest/admin/api/client/DefaultClientApi.java#L77) 读取现有客户端、检查路径与请求体 ID，创建返回 201，更新返回 200；[控制器成功分支](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakClientBaseController.java#L186)读取返回值，错误路径则通过 [updateErrorStatus()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakClientBaseController.java#L279) 记录并安排重试。

**比较目标摘要不等于读取服务器实际配置。**
如果管理员绕过 CR 直接修改服务器客户端，控制器不会据此立即发现差异，之后的声明式写入又可能覆盖手工变更，见[官方警告](../../docs/guides/operator/managing-clients.adoc#L14)。

### 11.3 删除客户端为什么不同于删除 Realm 导入 CR

[cleanup()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakClientBaseController.java#L246) 是客户端控制器的清理入口，正常情况下通过 finalizer 在 Kubernetes 最终移除 CR 前执行 `DELETE /admin/api/acme/clients/v2/orders-web`。
[DefaultClientApi.deleteClient()](../../rest/admin-v2/services/src/main/java/org/keycloak/rest/admin/api/client/DefaultClientApi.java#L161) 删除成功返回 204，控制器把已不存在的 404 视为清理完成，其他管理调用异常则不会在这个分支被当作成功。
如果指向的 `Keycloak` CR 已不存在，或当前特性检查不通过，代码可能直接允许 Kubernetes 删除客户端 CR 而没有清理服务器对象。
因此应先处理客户端 CR 并核实业务对象，再下线服务器 CR，参考[官方删除顺序说明](../../docs/guides/operator/managing-clients.adoc#L196)。

<a id="tests"></a>

## 12. 运行测试与证据边界

原有服务器部署与更新专题使用 Maven Wrapper 运行以下两组测试，新增的 CRD、导入及客户端路径验证另见 [13 的验证记录](13-operator-lifecycle.md#experiment)，两份记录包含重复的单元测试，不能相加。
`-Poperator` 将模块加入构建，`verify` 对应[模块中的测试执行阶段](../../operator/pom.xml#L368)。

```bash
./mvnw -B -ntp -Poperator -pl :keycloak-operator -am verify \
  -Dtest='org.keycloak.operator.testsuite.unit.*Test' \
  -Dsurefire.failIfNoSpecifiedTests=false

./mvnw -B -ntp -Poperator -pl :keycloak-operator -am verify \
  -Dtest='KeycloakUpdateJobDependentResourceTest,WatchedSecretsTest,UpdateTest' \
  -Dsurefire.failIfNoSpecifiedTests=false
```

| 测试范围 | 本次结果 | 主要证据 |
| --- | --- | --- |
| `testsuite.unit` 下 9 个类 | 105 通过 | [默认值与暂停](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/KeycloakControllerTest.java#L45)、[Pod 模板与探针](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/PodTemplateTest.java#L517)、[状态](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/KeycloakStatusTest.java#L55) |
| `KeycloakUpdateJobDependentResourceTest` | 2 通过 | [副本数变化不改变更新哈希](../../operator/src/test/java/org/keycloak/operator/controllers/KeycloakUpdateJobDependentResourceTest.java#L31)，[功能开关变化会改变哈希](../../operator/src/test/java/org/keycloak/operator/controllers/KeycloakUpdateJobDependentResourceTest.java#L41) |
| `WatchedSecretsTest` | 3 通过、1 跳过 | [Secret 数据和元数据的差异](../../operator/src/test/java/org/keycloak/operator/testsuite/integration/WatchedSecretsTest.java#L54)、[多 CR 引用同一 Secret](../../operator/src/test/java/org/keycloak/operator/testsuite/integration/WatchedSecretsTest.java#L125)；真实服务器读取变更凭据的用例跳过 |
| `UpdateTest` | 5 通过、4 跳过 | [Explicit 与配置变更](../../operator/src/test/java/org/keycloak/operator/testsuite/integration/UpdateTest.java#L188)等分支通过；两项 `Auto` 参数组合、优化镜像和 Job 不复用用例跳过 |

合计 120 个用例，115 通过、5 跳过、0 失败；第一组与 [09 的测试记录](09-operator-blueprint.md)为同一次运行，不能重复累计。
本次集成测试采用 `local_apiserver`，其中 [ApiServerHelper](../../operator/src/test/java/org/keycloak/operator/testsuite/apiserver/ApiServerHelper.java#L52) 模拟 StatefulSet 控制器及修订变化，并没有真的调度 Keycloak Pod。
因此第 7 节对 `Auto` 容器退出码的描述来自源码，不能据此宣称已经在真实集群执行了自动升级、容器换证或双站点故障切换。
