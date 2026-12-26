# 11｜Keycloak CRD 源码：Java 类型如何变成 Kubernetes API

[专题总览](README.md) · [12｜CR 对象与字段](12-keycloak-cr.md) · [10｜Operator 控制器](10-operator-internals.md) · [13｜三者完整工作流程](13-operator-lifecycle.md)

**CRD（CustomResourceDefinition，自定义资源定义）负责向 Kubernetes 注册一种资源类型，以及它允许的字段、版本、校验规则和子资源。**
它让 API Server 知道 `kind: Keycloak` 是什么，但不会启动 Keycloak、连接 PostgreSQL 或创建 Pod。
本文从一个可以实测的问题开始：省略 `spec.instances` 后，为什么 API Server 返回空值，而安装 Operator 后最终通常看到 `1`？

<a id="resources"></a>

## 1. 先分清三个版本号和四种资源

| 看到的值 | 所在位置 | 表示什么 |
| --- | --- | --- |
| `apiextensions.k8s.io/v1` | CRD 文件自身的 `apiVersion` | Kubernetes 用于描述自定义资源定义的 API 版本，生成文件名的 `-v1.yml` 对应这一层 |
| `k8s.keycloak.org/v2beta1` | 服务器 CR 的 `apiVersion` | 使用 Keycloak API 组中的某个版本提交具体实例，不是 Keycloak Server 版本 |
| `999.0.0-SNAPSHOT` | [仓库版本](../../pom.xml#L28) | 当前源码工作树的构建版本，不是生产镜像建议，也不能用来替代 CR 上的 API 版本 |

在本基线执行构建后，`operator/target/kubernetes/` 中有以下四份 `*.k8s.keycloak.org-v1.yml`。
CRD 对象属于整个 Kubernetes 集群，下面四类 CR 实例的 `spec.scope` 则均为 `Namespaced`，即创建实例时有命名空间边界。

| Kind 与源码 | CRD 名称 | `served=true` 的版本 | `storage=true` 的版本 | 子资源 |
| --- | --- | --- | --- | --- |
| [Keycloak](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/Keycloak.java#L32) | `keycloaks.k8s.keycloak.org` | `v2beta1`、已弃用的 `v2alpha1` | `v2beta1` | `status`、`scale` |
| [KeycloakRealmImport](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/realmimport/KeycloakRealmImport.java#L40) | `keycloakrealmimports.k8s.keycloak.org` | `v2beta1`、已弃用的 `v2alpha1` | `v2beta1` | `status` |
| [KeycloakOIDCClient](../../operator/src/main/java/org/keycloak/operator/crds/v2alpha1/client/KeycloakOIDCClient.java#L35) | `keycloakoidcclients.k8s.keycloak.org` | `v2alpha1` | `v2alpha1` | `status` |
| [KeycloakSAMLClient](../../operator/src/main/java/org/keycloak/operator/crds/v2alpha1/client/KeycloakSAMLClient.java#L35) | `keycloaksamlclients.k8s.keycloak.org` | `v2alpha1` | `v2alpha1` | `status` |

`served` 决定客户端能否使用该版本访问资源，`storage` 指示新写入对象使用的存储版本，`deprecated` 表示该访问版本已不推荐使用。
同一个 `v2alpha1` 在前两类资源上是兼容入口，在后两类上却是当前唯一的服务版本，不能对整个 API 组做一次全局字符串替换。
客户端管理本身还依赖 [Client Admin API v2 预览特性](../../common/src/main/java/org/keycloak/common/Profile.java#L74)，不能因为 CRD 已安装就认定该功能已经生效。

<a id="build"></a>

## 2. 源码到清单：生成发生在构建阶段

```mermaid
flowchart TB
    J[Java CustomResource 类型与 Spec / Status] --> A[Fabric8 注解与 Jackson 字段模型]
    J --> B[Sundrio 生成 Java Builder]
    A --> G[Quarkus Operator SDK 集成 Fabric8 CRDGenerator]
    G --> V[MultiVersionCRDPostProcessor.process]
    V --> Y[四份 CRD YAML]
    Y --> K[Kustomize 资源列表]
    Y --> P[OLM 或 Helm 相关发布产物]
    K --> I[按部署方式安装 CRD]
    P --> I
    I --> API[Kubernetes API Server 注册资源类型]
    API --> CR[接受具体 CR]
```

| 追踪点 | 本仓库入口 | 为什么要看这里 |
| --- | --- | --- |
| 激活模块 | [根 POM 的 operator profile](../../pom.xml#L1809) | 使用 `-Poperator` 把模块加入构建，不需要构建全部 Keycloak 发行包 |
| 构建依赖 | [operator/pom.xml](../../operator/pom.xml#L43) | Sundrio 的 Builder、Fabric8 生成器与注解、Quarkus Operator SDK 分工不同 |
| Java 辅助类 | [编译器注解处理](../../operator/pom.xml#L354) | `@Buildable` 对应 `target/generated-sources/annotations/` 下的 `KeycloakBuilder` 等辅助类，不是服务器启动时解析 YAML 的脚本 |
| 资源生成 | [Quarkus build](../../operator/pom.xml#L247)、[后处理器注册](../../operator/src/main/resources/application.properties#L40) | 构建日志中 `io.fabric8.crdv2.generator.CRDGenerator` 按 Java 类型生成 schema，Keycloak 再处理兼容版本 |
| 打包资源 | [list-crds](../../operator/pom.xml#L262)、[Kustomization 模板](../../operator/src/main/kubernetes/kustomization.yml#L6) | `package` 枚举 `*k8s.keycloak.org-v1.yml`，将清单名填入 `${crds}`，与 Operator 的 `kubernetes.yml` 组合 |
| 测试 | [Surefire 绑定 verify](../../operator/pom.xml#L368) | 先生成文件，再让测试读取产物，单独执行 `test` 不能替代这里的 `verify` |

`operator/src/main/kubernetes/kubernetes.yml` 只是[参与合成的源清单](../../operator/src/main/kubernetes/kubernetes.yml#L2)，不是包含 CRD、RBAC、Operator Deployment 的完整交付包。
不要直接修改 `operator/target/` 下的临时 YAML 修复 schema，下次构建会重新生成，修复点应回到 Java 声明、生成配置或后处理器。

### 2.1 从仓库根目录查看实际产物

```bash
set -euo pipefail
./mvnw -B -ntp -Poperator -pl :keycloak-operator -am package -DskipTests
ls operator/target/kubernetes/*k8s.keycloak.org-v1.yml
rg -n 'storage:|served:|deprecated:|subresources:|ReplicasPath:|labelSelectorPath:|rule:' \
  operator/target/kubernetes/keycloaks.k8s.keycloak.org-v1.yml
```

下面使用 Ruby 标准库读自己的构建产物，按版本打印是否可访问、是否存储、是否弃用、`spec` 一级字段数与子资源，避免只读 `versions[0]`。

```bash
ruby -ryaml -e '
ARGV.sort.each do |path|
  doc = YAML.safe_load(File.read(path))
  spec = doc.fetch("spec")
  spec.fetch("versions").each do |v|
    fields = v.dig("schema", "openAPIV3Schema", "properties", "spec", "properties")
    puts [spec.dig("names", "kind"), v["name"], v["served"], v["storage"],
          v.fetch("deprecated", false), fields.size, v.fetch("subresources", {}).keys.join(",")].join(" ")
  end
end' operator/target/kubernetes/*k8s.keycloak.org-v1.yml
```

本次得到 4 种资源、6 个版本条目，服务器、Realm 导入、OIDC 客户端、SAML 客户端的一级字段数分别为 31、5、3、3。
字段数只统计 `spec.properties` 的直接子项，不包含嵌套字段，也不是必填字段数。

<a id="annotations"></a>

## 3. 为什么 Kind 是 `Keycloak`，URL 却写 `keycloaks`

[Keycloak.java](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/Keycloak.java#L32) 上的注解从 [Constants](../../operator/src/main/java/org/keycloak/operator/Constants.java#L30) 取值，以下对应的是实际生成结果。

| Java 声明 | CRD 中的结果 | 影响 |
| --- | --- | --- |
| `@Group(Constants.CRDS_GROUP)` | `spec.group: k8s.keycloak.org` | 请求属于 `/apis/k8s.keycloak.org/`，不是核心资源的 `/api/v1/` |
| `@Version(value = Constants.CRDS_VERSION, storage = true)` | `versions[].name: v2beta1`、`storage: true` | 当前服务器 CR 使用的存储版本 |
| Java 类名 `Keycloak`、`@Plural`、`@ShortNames` | `kind: Keycloak`、`plural: keycloaks`、`shortNames: [kc]` | YAML 选择 Kind，REST 路径使用复数，命令行还能用 `kubectl get kc` |
| `implements Namespaced` | `spec.scope: Namespaced` | 实例路径含 `namespaces/{namespace}`，CRD 定义本身不含命名空间 |
| `CustomResource<KeycloakSpec, KeycloakStatus>` | `spec`、`status` 对象和 `status` 子资源 | 声明期望配置与观察状态的数据类型，状态写入有独立 API 路径 |

下面摘录本次 `Keycloak` CRD 的关键层次，省略了庞大的字段 schema 和旧版条目，不是一份可以直接安装的 CRD。

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: keycloaks.k8s.keycloak.org
spec:
  group: k8s.keycloak.org
  scope: Namespaced
  names:
    kind: Keycloak
    plural: keycloaks
    singular: keycloak
    shortNames: [kc]
  versions:
    - name: v2beta1
      served: true
      storage: true
      subresources:
        status: {}
        scale:
          specReplicasPath: .spec.instances
          statusReplicasPath: .status.instances
          labelSelectorPath: .status.selector
```

### 3.1 版本是如何补出来的

[MultiVersionCRDPostProcessor.process()](../../operator/src/main/java/org/keycloak/operator/MultiVersionCRDPostProcessor.java#L10) 取首个版本，如果其名称不是 `v2alpha1`，就在当前实现中复制它，改名为 `v2alpha1`，标为弃用、关闭存储并设置迁移警告。
因此 `Keycloak` 和 `KeycloakRealmImport` 都多出一个旧版条目，而以 `v2alpha1` 为首版本的客户端 CRD 不会多出 `v2beta1`。
此处复制当前 schema，不是字段迁移脚本，也没有在本次生成清单里配置负责复杂字段变换的转换 Webhook。

[CRDUpgradeTest.testKeycloak()](../../operator/src/test/java/org/keycloak/operator/testsuite/apiserver/CRDUpgradeTest.java#L43) 先安装旧定义并创建 `v2alpha1` 对象，更新 CRD 后用 `v2beta1` 读取，并检查原来的 `proxy.headers=xforwarded`。
测试说明该用例可以读回，并不证明所有历史字段都兼容或所有存量数据都已经换成新版本存储。
升级前后应分别核对 `spec.versions` 和 `status.storedVersions`，移除旧版本前参考 [Kubernetes 版本迁移说明](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definition-versioning/)。

<a id="validation"></a>

## 4. 什么由 API Server 校验，什么要等 Operator 或服务器判断

### 4.1 默认值的三个来源

| 例子 | 代码 | 实际行为 |
| --- | --- | --- |
| `spec.instances` | [KeycloakSpec](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L56) 上有 `@SpecReplicas` 和文字说明 | schema 是整数但没有 `default: 1`；[API Server 测试](../../operator/src/test/java/org/keycloak/operator/testsuite/apiserver/CRDTest.java#L110)确认省略时仍为空，后续由[控制器](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L136)补成 1 |
| `spec.update.strategy` | [UpdateSpec](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/spec/UpdateSpec.java#L45) 同时定义 `@Default` 和 Java 回退值 | 当 `update` 对象存在而 `strategy` 省略时 schema 可补 `RecreateOnImageChange`；整个 `update` 缺失时由 [getUpdateStrategy()](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/spec/UpdateSpec.java#L87)兜底 |
| `spec.http.httpsPort` | [HttpSpec](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/spec/HttpSpec.java#L47) 的字段初始化与静态访问方法 | Java 生成 Service 时可得到 8443，不代表用户提交或 API Server 保存的 YAML 一定有这一行 |

`@JsonPropertyDescription` 是对人和工具的说明，`@Default` 才能参与生成对应 schema 默认值；嵌套字段的默认值也不会凭空创建一个缺失的父对象。

### 4.2 必填项、枚举与跨字段规则

| 输入 | 校验来源 | 预期结果 |
| --- | --- | --- |
| 在 `KeycloakRealmImport` 的 `spec` 里漏掉 `realm` | [KeycloakRealmImportSpec](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/realmimport/KeycloakRealmImportSpec.java#L35) 中的 `@Required` | 当前 schema 要求 `spec` 对象内有 `keycloakCRName` 和 `realm` |
| 客户端 CR 缺少 `spec.client` 或尝试修改既有 `spec.realm` | [KeycloakClientSpec](../../operator/src/main/java/org/keycloak/operator/crds/v2alpha1/client/KeycloakClientSpec.java#L30) | 必填项检查或 `self == oldSelf` 转换规则拒绝请求，`keycloakCRName` 也不可原地修改 |
| `update.strategy: Explicit` 但没有 `revision` | [UpdateSpec 的校验注解](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/spec/UpdateSpec.java#L38) | 生成 `x-kubernetes-validations` 中的 CEL 规则 `self.strategy != 'Explicit'` 或 `has(self.revision)`，二者至少满足一个 |
| `additionalOptions` 引用不存在的数据库 Secret | [ValueOrSecret](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/ValueOrSecret.java#L29) 只描述引用结构 | 结构正确不保证目标对象存在，后续可能在控制器解析、挂载或服务器启动时失败 |

`@Required` 约束的是它所在的那层对象，本次产物中两个客户端 CR 的顶层 `required` 包含 `spec`，不能把某个嵌套字段的必填规则机械地推成所有 CR 顶层也有相同规则。

### 4.3 为什么不直接把所有 Java 字段暴露成 CRD

- [Realm 导入的 @SchemaSwap](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/realmimport/KeycloakRealmImport.java#L48) 对 `subGroups`、`subComponents` 等递归结构设置展开深度，并对部分动态结构调整 schema；这不是在说明所有 Keycloak 业务对象都只能嵌套十层。
- [OIDC 客户端表示](../../operator/src/main/java/org/keycloak/operator/crds/v2alpha1/client/KeycloakOIDCClientRepresentation.java#L15) 在 `auth` 里增加 `secretRef`，并通过 `@JsonIgnore` 排除供服务端使用的部分字段。
- [SAML 客户端表示](../../operator/src/main/java/org/keycloak/operator/crds/v2alpha1/client/KeycloakSAMLClientRepresentation.java#L12) 同样不让 `uuid`、`protocol`、`clientId` 成为普通声明字段；[CRDStructureTest](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/CRDStructureTest.java#L23)专门检查两个客户端的 `spec` 不含 `uuid`，检查范围不包括 `status`。

<a id="subresources"></a>

## 5. `status` 和 `scale` 为什么有独立 API 路径

以命名空间和 CR 名都为 `keycloak` 为例，下面是 Kubernetes API，不是 Keycloak 自身的 `/admin` 路径。

| 方法与路径 | 读写对象 | 负责方 |
| --- | --- | --- |
| `GET /apis/apiextensions.k8s.io/v1/customresourcedefinitions/keycloaks.k8s.keycloak.org` | 资源类型定义 | 集群管理员查看版本、范围与 schema |
| `POST /apis/k8s.keycloak.org/v2beta1/namespaces/keycloak/keycloaks` | 创建一份 `Keycloak` 实例 | 部署方，使用 Server-Side Apply 时则可对命名对象发 `PATCH` |
| `PATCH /apis/k8s.keycloak.org/v2beta1/namespaces/keycloak/keycloaks/keycloak/status` | 更新该 CR 的状态 | 控制器按需回写，不是修改服务器配置 |
| `GET /apis/k8s.keycloak.org/v2beta1/namespaces/keycloak/keycloaks/keycloak/scale` | 返回标准 `Scale` 视图 | 伸缩客户端读取目标数、观察数与选择器 |
| `PUT /apis/k8s.keycloak.org/v2beta1/namespaces/keycloak/keycloaks/keycloak/scale` | 经标准伸缩接口改写 `.spec.instances` | 伸缩客户端提交目标，不会立即创建 Pod |

`@SpecReplicas` 指向 `.spec.instances`，而 [KeycloakStatus 的两个注解](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakStatus.java#L34)分别把选择器和副本数映射到 `.status.selector`、`.status.instances`。
本基线[用 readyReplicas 填充状态副本数](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L245)，因此 `Scale.status.replicas` 是这里最近观察到的就绪数，不是完整的容器进程列表。
启用 `scale` 子资源不等于安装 HPA 或设置自动扩容策略，伸缩权限和字段归属还要由集群管理员配置。

## 6. 在集群只读核对与本地验证

```bash
set -euo pipefail
kubectl --context ocp-a api-resources --api-group=k8s.keycloak.org
kubectl --context ocp-a get crd keycloaks.k8s.keycloak.org -o json | jq '{
  scope:.spec.scope, stored:.status.storedVersions,
  versions:[.spec.versions[] | {name,served,storage,deprecated,subresources}]}'
kubectl --context ocp-a explain keycloaks.spec.update --api-version=k8s.keycloak.org/v2beta1
```

若线上结果与仓库不一致，应先依据目标集群已安装的版本定位差异，而不是先改服务器镜像或删除 CRD。
[官方安装指南](../../docs/guides/operator/installation.adoc#L304)明确提醒，删除 CRD 会连带删除该类型实例，不能将其当作普通升级步骤。

本次实际运行 [CRDTest](../../operator/src/test/java/org/keycloak/operator/testsuite/apiserver/CRDTest.java#L45) 的 7 个用例、[CRDUpgradeTest](../../operator/src/test/java/org/keycloak/operator/testsuite/apiserver/CRDUpgradeTest.java#L43) 的 1 个用例及 [CRDStructureTest](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/CRDStructureTest.java#L20) 的 2 个用例，均通过。
具体命令和没有 Operator 时的 `/status`、`/scale` 实验见 [13｜验证记录](13-operator-lifecycle.md#experiment)。
