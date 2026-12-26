# 13｜CRD、CR 与 Operator 的完整工作流程：从注册 API 到副本就绪

[专题总览](README.md) · [11｜CRD 源码](11-keycloak-crd.md) · [12｜CR 源码与四份 YAML](12-keycloak-cr.md) · [10｜Operator 源码](10-operator-internals.md) · [09｜双站点部署蓝图](09-operator-blueprint.md)

**CRD 决定 Kubernetes 能接受什么对象，CR 记录用户希望得到什么，Operator 把这个目标转换为工作负载并报告进度。**
这三者不是三个依次接收登录请求的服务，也不是一次 `kubectl apply` 就能同步完成的三个步骤。
本文用同一份 `Keycloak/keycloak` 从 3 个副本扩到 4 个，再用 `acme` Realm 和 `orders-web` 客户端解释其他类型的 CR 为什么走不同路径。

[三条流程](#overview) · [首次创建](#create) · [扩容与更新](#scale) · [Realm 与客户端](#business) · [暂停与删除](#delete) · [隔离实验与测试](#experiment)

<a id="overview"></a>

## 1. 先把三者各自的生命周期分开

| 对象 | 谁提供输入 | 核心流程 | 完成的证据 |
| --- | --- | --- | --- |
| CRD | Keycloak 的 Java 模型与构建工具 | 编译及 schema 生成 → 版本后处理 → 发布清单 → 平台安装 → API Server 注册资源类型 | CRD `Established=True`，目标版本可发现，字段与子资源可查询 |
| CR | 运维人员、GitOps 或其他客户端 | 提交具体 YAML → API Server 校验和持久化 → 后续以主资源或子资源 API 更新 | 能按 namespace、名称和 UID 读回，`spec` 与预期一致 |
| Operator | 主 CR 变化、受管资源变化、定时重查 | 观察当前对象 → 计算期望 → 执行或等待 → 回写 `status` → 继续观察 | 最新代次被处理，目标副本、实际副本与修订版本符合预期 |

```mermaid
flowchart TB
    subgraph Build[阶段一：构建与安装]
        Java[Java 类型与注解] --> Gen[CRD 生成与版本处理]
        Gen --> Install[安装 CRD]
        Install --> API[API Server 提供 k8s.keycloak.org 资源]
        OP[安装 Operator Deployment 和 RBAC]
    end
    subgraph Config[阶段二：实例声明]
        File[keycloak.yaml] -->|提交| API
        API -->|校验通过并保存| Obj[Keycloak CR：spec.instances = 3]
    end
    subgraph Control[阶段三：持续协调]
        OP --> C[KeycloakController]
        Obj -.->|事件与读取| C
        C -->|协调| S[StatefulSet / Service / Ingress 等]
        S --> K[原生控制器、调度器和 kubelet]
        K --> P[Keycloak Pods]
        P -.->|经原生控制器报告就绪| S
        S -.->|实际状态反馈| C
        C -.->|更新 status| Obj
    end
```

图中把 API Server 上保存的对象与读写它们的控制器分开绘制，实际状态交互都经过 Kubernetes API。
安装过 CRD 后可以先创建对象再启动 Operator；控制器启动并观察到已有对象后仍可协调，不要求它在线接收首次提交的瞬间事件。
多集群 V2 要在每个 Kubernetes 集群分别安装资源定义、控制器与服务器实例，两个 API Server 不会因为 Keycloak 共用业务库而共用 CR。

### 1.1 容易混淆的两套存储与四类接口

| 调用方向 | 代表性接口 | 状态去向 |
| --- | --- | --- |
| 安装工具 → Kubernetes API | `/apis/apiextensions.k8s.io/v1/customresourcedefinitions` | CRD 定义存入 Kubernetes 控制平面存储 |
| 运维与 Operator → Kubernetes API | `/apis/k8s.keycloak.org/v2beta1/namespaces/keycloak/keycloaks/keycloak` 及 `/status`、`/scale` | 保存部署期望与观察结果，通常由 etcd 支撑 |
| 客户端控制器 → Keycloak 管理接口 | `PUT /admin/api/acme/clients/v2/orders-web` | 经 Keycloak 写入目标 Realm 的客户端数据，不是修改 Kubernetes CRD |
| 浏览器、业务应用 → Keycloak | `GET /realms/acme/protocol/openid-connect/auth`、`POST /realms/acme/protocol/openid-connect/token` | 身份、认证进度与会话按服务器模式处理，业务请求不经过 Operator |

备份 Git 中的部署 YAML 不能恢复全部用户和会话，只备份 PostgreSQL 也不能恢复集群内所有 Secret、CR、入口与访问策略。

<a id="create"></a>

## 2. 完整流程一：首次创建服务器

### 2.1 建立资源类型与监听范围

1. [生成链](11-keycloak-crd.md#build)从 Java 类型、注解和构建配置输出四份 CRD，`MultiVersionCRDPostProcessor` 给服务器和 Realm 导入补上旧版兼容入口。
2. 平台按[官方安装指南](../../docs/guides/operator/installation.adoc#L20)安装版本匹配的 CRD、Operator 和授权对象，部署方检查实际服务的 API 版本与目标命名空间。
3. 在 `keycloak` 命名空间准备[服务器依赖](09-operator-blueprint.md#prepare)：数据库账号、TLS 证书、信任材料和已验证的数据库入口。
4. 使用 [12 的第一份 YAML](12-keycloak-cr.md#server-cr) 声明 `spec.instances: 3`，明确指定公共 hostname 和本站 `iam-a`，避免依赖自动生成站点域名。

若要先验证结构，可在确认目标 context 后运行以下命令，第一份服务器 YAML 保存为 `keycloak.yaml`。

```bash
set -euo pipefail
k=(kubectl --context ocp-a)
"${k[@]}" wait --for=condition=Established --timeout=90s crd/keycloaks.k8s.keycloak.org
"${k[@]}" api-resources --api-group=k8s.keycloak.org
"${k[@]}" -n keycloak apply --server-side --dry-run=server --validate=strict -f keycloak.yaml
```

`--dry-run=server` 不会持久化这次修改，因此不能用它验证 Operator 是否启动 Pod；实际应用应遵循批准过的发布方式，见 [09 的逐站上线流程](09-operator-blueprint.md#rollout)。

### 2.2 真实写入与状态反馈

下面以通过 Server-Side Apply 提交命名资源为例，路径中的第一个 `keycloak` 是 namespace，第二个是 CR 名，`keycloaks` 则是资源复数名。

```mermaid
sequenceDiagram
    autonumber
    participant U as 维护人员或 GitOps
    participant K as Kubernetes API Server
    participant O as Keycloak Operator
    participant N as 原生控制器与 kubelet
    participant P as Keycloak 服务器
    U->>K: PATCH /apis/k8s.keycloak.org/v2beta1/namespaces/keycloak/keycloaks/keycloak<br/>spec.instances=3
    K->>K: 根据已安装 CRD 校验版本、字段和 CEL 规则
    alt 结构不合法或准入拒绝
        K-->>U: 返回错误，不保存这次无效变更
    else 保存成功
        K-->>U: 返回已存储的 CR，尚不保证有 Pod
        K-->>O: 资源变化或初始列表触发协调
        O->>O: KeycloakController.reconcile() 读取实际状态
        O->>O: initialDesired() 与 decideUpdate() 计算目标
        O->>K: 分轮协调 Secret、Service、Ingress 与 StatefulSet 等依赖
        K-->>N: StatefulSet 的目标副本数为 3
        N->>P: 创建并调度 Pod，挂载 Secret，启动服务器
        N->>P: GET /health/ready，管理端口 9000
        P-->>N: 就绪或暂未就绪
        N->>K: 更新 Pod 状态、业务端点与 StatefulSet 状态
        K-->>O: 关联工作负载变化，重新协调
        O->>K: PATCH /apis/k8s.keycloak.org/v2beta1/namespaces/keycloak/keycloaks/keycloak/status
        U->>K: GET /apis/k8s.keycloak.org/v2beta1/namespaces/keycloak/keycloaks/keycloak
        K-->>U: 返回 spec、status 和对应 generation
    end
```

这里的第 9 步可能经过多轮协调，例如默认引导 Secret 尚未被观察到时，StatefulSet 的前置条件还未满足。
图示为一种成功路径，不保证每个事件只出现一次，也不保证图中所有动作属于一个事务。

### 2.3 每一步去哪里下断点

| 问题 | 首个断点 | 关键变量和下一步 |
| --- | --- | --- |
| 提交的 YAML 为什么没有进入控制器 | [CRDTest.testUpdateSpecValidation()](../../operator/src/test/java/org/keycloak/operator/testsuite/apiserver/CRDTest.java#L118) | 先区分 API 拒绝和监听失败，核对 API 版本、命名空间、RBAC 和 `Explicit` 的 `revision` |
| 为什么 `spec` 被自动写回 | [KeycloakController.reconcile()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L112) | 看 `modifiedSpec` 和 `patchResource`，检查 `instances` 是否缺省及是否启用了自动 OpenShift 域名 |
| 控制器想部署什么 | [KeycloakDeploymentDependentResource.initialDesired()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L123) | 检查服务器镜像、环境变量引用、挂载与 Pod 模板，不能只看 `spec` |
| 为什么还没有工作负载 | [ReconcilePrecondition.isMet()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L112) | 默认引导 Secret 是否可见，是否提供了自定义管理员引用，控制器是否已暂停 |
| 为什么已有 Pod 仍显示未就绪 | [KeycloakController.updateStatus()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L234) | 对照 `readyReplicas` 和 `spec.instances`，检查迁移注解、容器状态及修订号 |
| 为什么没有新的状态写请求 | [状态比较分支](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L191) | `status.equals(...)` 为真时无需重复回写，`noUpdate` 不代表子资源也没有变化 |

先核对 `StatefulSet/keycloak`、`Service/keycloak-service`、`Service/keycloak-discovery` 和 `Ingress/keycloak-ingress`，再查服务端日志与就绪端点。
在示例透传入口中，用户实际走站点 Router、就绪 Pod 的 8443 和数据库，而不是先访问 CRD 或管理端口 9000，业务链路见 [05 第 1 节](05-multi-cluster-v2.md#k8s-path)。

<a id="scale"></a>

## 3. 完整流程二：把 3 个副本扩成 4 个

这个场景最能说明 `spec`、`status` 和实际工作负载之间存在时间差。
假定原来三副本已就绪，有权限的伸缩客户端把 `Scale.spec.replicas` 改成 4，Kubernetes 依据[CRD 的 scale 映射](11-keycloak-crd.md#subresources)更新 `Keycloak.spec.instances`。

```mermaid
sequenceDiagram
    autonumber
    participant H as 伸缩客户端
    participant K as Kubernetes API
    participant O as KeycloakController
    participant S as StatefulSet 控制器与 kubelet
    H->>K: GET /apis/k8s.keycloak.org/v2beta1/namespaces/keycloak/keycloaks/keycloak/scale
    K-->>H: 目标 3，已观察就绪 3
    H->>K: PUT /apis/k8s.keycloak.org/v2beta1/namespaces/keycloak/keycloaks/keycloak/scale<br/>spec.replicas=4
    K->>K: 更新 Keycloak.spec.instances，代次前进
    K-->>O: 主 CR 变更
    O->>O: decideUpdate() 发现只有副本数变化
    O->>K: 更新 StatefulSet.spec.replicas=4
    K-->>S: 创建缺少的 keycloak-3
    S->>K: 新副本就绪，readyReplicas 达到 4
    K-->>O: 关联资源变化
    O->>K: 更新 status.instances、conditions 和 observedGeneration
    H->>K: 再次读取 Scale
    K-->>H: 目标 4，已观察就绪 4
```

| 观察时刻（示意） | CR `spec.instances` | StatefulSet `spec.replicas` | StatefulSet `readyReplicas` | CR `status.instances` |
| --- | ---: | ---: | ---: | ---: |
| 原来稳定 | 3 | 3 | 3 | 3 |
| `/scale` 刚写入 | 4 | 3 | 3 | 3 |
| 工作负载已更新 | 4 | 4 | 3 | 3 |
| 第四个 Pod 就绪，CR 状态尚未刷新 | 4 | 4 | 4 | 3 |
| 控制器汇总本次状态 | 4 | 4 | 4 | 4 |

这张表说明可观察到的中间状态，不保证每个状态都能被一次 `kubectl get` 捕获，实际轮询可能直接跨过几行。
[KeycloakUpdateJobDependentResource.keycloakHash()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakUpdateJobDependentResource.java#L227) 排除了 `instances`，仅扩容会跳过兼容性决策，但工作流仍需把 `replicas` 写入 StatefulSet。
若由 HPA 或其他系统负责副本数，需协调 GitOps 的字段所有权，避免下一次同步又把主 CR 的目标改回 3。

### 同一条协调链上，其他修改在哪里分叉

| 修改 | Operator 的下一步 | 要观察的结果 |
| --- | --- | --- |
| 更换同名 TLS Secret 内容 | 重读被引用对象并更新 Pod 模板的 `watched-secret-hash` | 修订变化及真实 HTTPS 证书，不能只看 CR 的 generation |
| 更新镜像且 `strategy: Auto` | 相关输入变化时启动 `keycloak-update-job`，等待检查结果再继续 | 兼容才滚动，不兼容可能先将目标工作负载缩至零，见[更新决策](10-operator-internals.md#updates) |
| 手工删除受管业务 Service | 后续资源协调可按 CR 重建 | 核对所有者、Service 端口和就绪端点，参见 [testMainServiceDurability()](../../operator/src/test/java/org/keycloak/operator/testsuite/integration/KeycloakServicesTest.java#L42) |
| 只删除一个 Pod | StatefulSet 控制器按原规格补副本 | 新 Pod 的 UID 与就绪状态，不能把原生控制器动作算作 Operator 重发安装命令 |

<a id="business"></a>

## 4. 完整流程三：创建 Realm，再配置应用客户端

假定管理员已经按[客户端 CR 前提](12-keycloak-cr.md#other-crs)启用预览特性并准备好独立管理账号。
部署方先等待 `acme` 导入成功并核对实际 Realm，再创建客户端；不同 CR 之间没有一个保证这些步骤全局串行的安装事务。

```mermaid
flowchart TD
    K[Keycloak 服务器至少一个副本就绪] --> R[提交 KeycloakRealmImport / import-acme]
    R --> RC[RealmImportController]
    RC --> F[Secret 中的 acme-realm.json]
    F --> J[Job / import-acme]
    J -->|独立导入命令，不覆盖现有 Realm| DB[(共享 Keycloak 数据库)]
    J --> Check[等待 Done 并核实 acme]
    Check --> C[提交 KeycloakOIDCClient / orders-web]
    C --> CC[OIDC 控制器与公共基类]
    CC -->|服务账号认证| M[master 令牌端点]
    M --> A[Admin API v2 写入 acme 的 orders-web]
    A --> DB
    A --> Status[客户端 CR 状态和目标摘要]
```

| 资源 | 触发的管理动作 | 成功后验证 |
| --- | --- | --- |
| `Keycloak` | 维护工作负载与配套组件 | 实际副本、入口、健康检查和业务请求 |
| `KeycloakRealmImport` | 导入 Secret → Job → `kc.sh import --override=false` | `Done=True` 且目标 Realm 存在，不能以 Job 成功证明覆盖了已有配置 |
| `KeycloakOIDCClient` | OIDC 表示与可选 `secretRef` → `PUT /admin/api/acme/clients/v2/orders-web` | 实际客户端、回调地址、权限和登录换码 |
| `KeycloakSAMLClient` | SAML 表示 → `PUT /admin/api/acme/clients/v2/orders-saml` | 实际客户端标识、签名配置及 SP 的登录验收 |

Realm 的完整源码链见 [10 第 10 节](10-operator-internals.md#realm-import)，客户端控制器的管理调用、凭据来源、删除与异常处理见 [10 第 11 节](10-operator-internals.md#client-controller)。
双站点共用业务库时，建议固定由一方管理同一组 Realm 和客户端，两个服务器 CR 的存在不要求同一个客户端由两套控制器同时写入。

<a id="delete"></a>

## 5. 暂停、删除与故障：先判断要保留什么

| 操作 | Kubernetes 侧发生什么 | Keycloak 业务数据侧发生什么 |
| --- | --- | --- |
| `operator.keycloak.org/pause=true` | 服务器控制器确认 `paused=true` 后提前返回，原生控制器仍运行 | 不会主动注销用户、摘掉流量或停止现有服务器 |
| 删除已完成的 Realm 导入 CR | 按所有权清理其导入资源 | 已导入 Realm 保留，不是逆向导入 |
| 删除受管客户端 CR | 客户端控制器按 finalizer 清理，在目标可访问且功能满足时调用删除 API | 可能真正删除应用客户端，可能影响后续登录；若服务器 CR 已不存在，业务对象可能残留 |
| 删除服务器 CR | 按所有者引用及传播策略回收相关受管资源 | 不等于删除外部数据库，两站点共用的业务数据也不会因此自动清空 |
| 删除整个 CRD | 删除该类型的 API 定义及其在各命名空间的实例 | 影响范围远大于单个租户或单站点内的一个 CR，不是正常升级手段 |

需要退役应用时，先确认是否真的要删除共享库里的业务客户端，再决定是否清理客户端 CR。
如果只是切换到另一个控制平面，不要把删除旧客户端 CR 当作无副作用的移交动作。
如果确实要彻底退役，保留可用的管理账号和目标服务器，先验证客户端清理，再下线服务器，最后按平台变更流程处理 Operator 和 CRD。

<a id="experiment"></a>

## 6. 隔离实验：只装 CRD，不运行 Operator

### 6.1 本地实测结果

本次用当前模块测试类路径启动独立的 Fabric8 `KubeAPIServer`，只连接临时 API Server，按 [BaseOperatorTest.createCRDs()](../../operator/src/test/java/org/keycloak/operator/testsuite/integration/BaseOperatorTest.java#L296) 加载构建产物，未启动 Operator、调度器、kubelet 或 Keycloak Server。
使用 [12 的四份 YAML](12-keycloak-cr.md) 逐个创建对象后，以下四个 CR 都能读写到该临时 API，不能据此推断 Realm 或客户端业务对象已经在 Keycloak 中创建。

```text
Keycloak/keycloak
KeycloakRealmImport/import-acme
KeycloakOIDCClient/orders-web
KeycloakSAMLClient/orders-saml
```

| 实验动作 | `metadata.generation` | `status.observedGeneration` | `spec.instances` | `status.instances` |
| --- | ---: | ---: | ---: | ---: |
| 提交服务器 CR | 1 | 无 | 3 | 无 |
| 测试程序通过 `/status` 人工写入模拟状态 | 1 | 1 | 3 | 2 |
| 测试程序通过 `/scale` 将目标副本改为 4 | 2 | 1 | 4 | 2 |

读取 `Scale` 时看到目标 3、观察值 2 和测试写入的 `app=keycloak` 选择器；伸缩后主 CR 的 UID 不变，工作负载数量仍为 **0 个 StatefulSet**。
这里的 2 是测试程序写入的数字，没有运行两个真实 Pod，实验验证的是子资源映射与代次变化，而不是实际扩容。
另对读回的服务器 CR 直接调用三个依赖类的 `desired()`，得到 `auth.example.com → keycloak-service:https`、业务端口 8443、管理端口 9000 和发现服务 `keycloak-discovery`，这些是内存中的期望对象，没有提交到集群。

### 6.2 如何复核关键步骤

下面是隔离实验中伸缩之前和之后的核心调用，省略了临时 API Server 创建、命名空间初始化和资源加载，不是生产运维脚本。
`k` 仅指向本地临时服务且默认 namespace 已设为 `keycloak`，不要在运行中的生产集群手工写控制器状态。

```java
var res = k.resources(Keycloak.class).withName("keycloak");
var kc = res.get();
var generation = kc.getMetadata().getGeneration();
var status = new KeycloakStatusAggregator(generation)
        .addNotReadyMessage("simulated")
        .apply(b -> b.withInstances(2).withSelector("app=keycloak"))
        .build();
kc.setStatus(status);
k.resource(kc).updateStatus();
var scale = res.scale();
scale.getSpec().setReplicas(4);
res.scale(scale);
var observed = res.get();
assert observed.getSpec().getInstances() == 4;
assert observed.getStatus().getInstances() == 2;
assert k.apps().statefulSets().list().getItems().isEmpty();
```

### 6.3 仓库测试命令与覆盖边界

以下命令在仓库根目录执行，`-Dtest` 用完整包名区分同名的 `CRDUpgradeTest`，默认测试方式详见 [operator/README.md](../../operator/README.md#L99)。

```bash
./mvnw -B -ntp -Poperator -pl :keycloak-operator -am verify \
  -Dtest='org.keycloak.operator.testsuite.apiserver.CRDTest,org.keycloak.operator.testsuite.apiserver.CRDUpgradeTest,org.keycloak.operator.testsuite.unit.*Test,KeycloakUpdateJobDependentResourceTest,KeycloakClientBaseControllerTest,org.keycloak.operator.testsuite.integration.RealmImportTest,org.keycloak.operator.testsuite.integration.KeycloakServicesTest,org.keycloak.operator.testsuite.integration.PauseTest' \
  -Dsurefire.failIfNoSpecifiedTests=false
```

| 本次 Maven 报告 | 执行情况 | 检查内容 |
| --- | --- | --- |
| `testsuite.unit` 下 9 个类 | 105 通过 | 配置映射、反序列化、CRD 结构、控制器、状态、入口、模板及网络策略 |
| `apiserver.CRDTest` 与 `apiserver.CRDUpgradeTest` | 8 通过 | API 往返、缺失字段、CEL、状态子资源、旧版读回 |
| `KeycloakUpdateJobDependentResourceTest` 与 `KeycloakClientBaseControllerTest` | 9 通过 | 更新摘要、管理连接相关辅助逻辑与错误状态 |
| `KeycloakServicesTest` 与 [PauseTest](../../operator/src/test/java/org/keycloak/operator/testsuite/integration/PauseTest.java#L21) | 4 通过、1 跳过 | 业务及发现 Service 的协调、注解、暂停和恢复，真实自定义端口场景跳过 |
| [RealmImportTest](../../operator/src/test/java/org/keycloak/operator/testsuite/integration/RealmImportTest.java#L65) | 本模式下报告 0 个用例 | 类级环境条件排除，没有执行真实的 Realm 导入 |

合计 127 个用例，126 通过、1 跳过，0 失败、0 错误；与 [10 的历史记录](10-operator-internals.md#tests) 存在重叠，不重复累计。
仓库 `local_apiserver` 集成测试使用 [ApiServerHelper](../../operator/src/test/java/org/keycloak/operator/testsuite/apiserver/ApiServerHelper.java#L52) 模拟 StatefulSet 的状态推进，这与第 6.1 节完全不运行 Operator 的隔离实验是两种不同的验证方式。
真实 Pod 调度、OpenShift Router 选路、Realm 写入、[客户端真实创建与删除](../../operator/src/test/java/org/keycloak/operator/testsuite/integration/KeycloakClientTest.java#L147)及双站点接管仍需在独立环境验收。
