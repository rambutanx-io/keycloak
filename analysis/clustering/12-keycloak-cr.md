# 12｜Keycloak CR 源码：一份 YAML 如何变成 Java 对象和运行配置

[专题总览](README.md) · [11｜CRD 的生成与校验](11-keycloak-crd.md) · [10｜Operator 控制器](10-operator-internals.md) · [13｜三者完整工作流程](13-operator-lifecycle.md)

**CR（Custom Resource，自定义资源）是 Kubernetes API 中的一个具体对象，YAML 只是它的一种书写方式。**
同一份 `Keycloak` CR 可以管理三个 Pod；它既不是一个 Pod，也不是 Keycloak 数据库中的 Realm。
本文先用一份 CR 跟踪 `spec.instances`、`spec.http.tlsSecret` 和 `spec.db`，再对比 Realm 导入、OIDC 客户端及 SAML 客户端三种 CR。

<a id="server-cr"></a>

## 1. 服务器 CR：先读完整输入

沿用 [09 的 OpenShift 站点 A](09-operator-blueprint.md#manifest)，但省略资源预算、日志与额外监控选项，使用 Operator 配套的默认服务器镜像。
以下 `keycloak.yaml` 是供源码跟读的示例，不包含凭据本身，不应直接作为生产清单。
运行前需安装兼容的 CRD 与 Operator，准备 `keycloak` 命名空间、数据库、两个 Secret、CA ConfigMap 和 `openshift-default` 入口类。

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: keycloak
  namespace: keycloak
spec:
  instances: 3
  hostname:
    hostname: https://auth.example.com
  http:
    tlsSecret: keycloak-tls-secret
  ingress:
    enabled: true
    className: openshift-default
  db:
    vendor: postgres
    url: jdbc:postgresql://db-writer.example.com:5432/keycloak
    usernameSecret:
      name: keycloak-db-secret
      key: username
    passwordSecret:
      name: keycloak-db-secret
      key: password
  features:
    enabled: [stateless]
  additionalOptions:
    - name: cache-embedded-cluster-name
      value: iam-a
    - name: metrics-enabled
      value: 'true'
    - name: db-tls-mode
      value: verify-server
  truststores:
    db:
      configMap:
        name: keycloak-db-rootcert
  update:
    strategy: Auto
```

`metadata.namespace` 和 `metadata.name` 碰巧都叫 `keycloak`，前者是 Kubernetes 命名空间，后者是该命名空间里的服务器 CR 名。
`iam-a` 是站内嵌入式缓存集群名，`auth.example.com` 是公开身份域名，`acme` 则是后面要导入的 Realm，这几个名字不需要相等。
在 B 站点可复用相同命名空间和资源名，但应切换 Kubernetes context、使用 `iam-b` 并保持相同的公共 URL 和可写数据库。

## 2. YAML 绑定到哪些 Java 类型

[Keycloak.java](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/Keycloak.java#L40) 是一个几乎没有方法体的类，关键在继承和泛型参数：

```java
public class Keycloak extends CustomResource<KeycloakSpec, KeycloakStatus> implements Namespaced {
}
```

Fabric8 的 `CustomResource` 提供元数据和 `getSpec()`、`getStatus()` 等入口，两个泛型分别确定服务器配置和状态对象。
`@Buildable` 参与生成构造对象的 Builder；它不负责启动 Pod，也不代表每个 CR 都必须通过 Java 构造。

```mermaid
flowchart TB
    Y[keycloak.yaml] -->|提交| API[Kubernetes API 中的 Keycloak CR]
    API -->|SDK 读取并反序列化| K[Keycloak 对象]
    K --> M[metadata: name / namespace / uid]
    K --> S[KeycloakSpec]
    K --> T[KeycloakStatus]
    S --> D[DatabaseSpec 与 SecretKeySelector]
    S --> H[HttpSpec 与 IngressSpec]
    S --> F[FeatureSpec 与 ValueOrSecret 列表]
    D --> C[服务器环境变量与卷]
    H --> C
    H --> I[Service 与 Ingress]
    F --> C
    T --> R[instances / selector / conditions]
```

| YAML 路径 | Java 读取表达式，以 `kc` 为根 | 结果与后续用途 |
| --- | --- | --- |
| `metadata.name` | `kc.getMetadata().getName()` | `keycloak`，默认生成 `keycloak-service` 等资源名 |
| `spec.instances` | `kc.getSpec().getInstances()` | `Integer(3)`，进入 StatefulSet 的 `spec.replicas` |
| `spec.http.tlsSecret` | `kc.getSpec().getHttpSpec().getTlsSecret()` | `keycloak-tls-secret`，影响证书挂载、业务端口和入口后端 |
| `spec.ingress.className` | `kc.getSpec().getIngressSpec().getIngressClassName()` | `openshift-default`，不是写成 `spec.ingress.ingressClassName` |
| `spec.db.usernameSecret.key` | `kc.getSpec().getDatabaseSpec().getUsernameSecret().getKey()` | `username`，是 Secret 内部键名，不是账号字符串 |
| `spec.features.enabled` | `kc.getSpec().getFeatureSpec().getEnabledFeatures()` | 列表 `[stateless]`，由配置映射器生成 `KC_FEATURES` |
| `spec.additionalOptions[0].value` | `kc.getSpec().getAdditionalOptions().get(0).getValue()` | 本例为 `iam-a`，实际查找选项应按 `name` 而不是依赖顺序 |
| `status.instances` | `kc.getStatus().getInstances()` | 控制器最近观察到的就绪副本数，尚未写回时 `status` 或字段可为空 |

示例假设所读取的子对象已存在，控制器代码必须处理字段缺失或首次创建时 `status == null` 的情况。
`@JsonProperty("db")` 把 Java 的 `databaseSpec` 映射成外部的 `db`，同理还有 [features.enabled](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/spec/FeatureSpec.java#L34) 和 [ingress.className](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/spec/IngressSpec.java#L35)。
排查字段名时先看生成的 CRD 和 `@JsonProperty`，不要按 Java 私有字段名猜 YAML。

<a id="spec-fields"></a>

## 3. `KeycloakSpec` 的 31 个一级属性

下面按用途重新分组，覆盖本次生成的 `v2beta1` 服务器 CRD 的 `spec.properties`，不表示每项都必填或都应开启。

| 一级字段 | 源码位置 | 作用与容易混淆的边界 |
| --- | --- | --- |
| `instances`、`image`、`startOptimized`、`imagePullSecrets` | [KeycloakSpec 第 56～67 行](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L56) | 目标副本、服务器镜像、启动模式和镜像拉取凭据，不是 Operator 自身的镜像与副本 |
| `additionalOptions`、`env` | [第 69～75 行](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L69) | 前者写 Keycloak 选项名，后者写环境变量名，二者均可引用 Secret |
| `http`、`ingress`、`hostname`、`proxy`、`httpManagement` | [HTTP 与入口](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L77)、[代理与管理](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L118) | 区分 Pod 监听、Service 暴露、公开 URL、转发头信任和内部探针 |
| `features`、`transaction`、`db`、`truststores`、`cache` | [第 91～112 行](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L91) | 功能开关、事务配置、数据库、信任材料及缓存配置，注意 `transaction` 为单数 |
| `resources`、`scheduling`、`networkPolicy`、`automountServiceAccountToken` | [资源要求](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L114)、[调度](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L126)、[令牌挂载](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L170) | 服务器容器资源、Pod 放置、入站来源与 Pod 的 ServiceAccount 令牌挂载策略 |
| `readinessProbe`、`livenessProbe`、`startupProbe` | [第 154～164 行](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L154) | Kubernetes 节点探测参数，不是站点 LB 的 `/lb-check` 阈值 |
| `telemetry`、`tracing`、`serviceMonitor` | [遥测与追踪](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L142)、[监控](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L166) | 前两项是服务器遥测配置，最后一项控制可选的 Kubernetes 监控对象 |
| `import`、`bootstrapAdmin`、`admin` | [导入与引导](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L130)、[管理连接](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L174) | `import` 调整导入 Job，Realm 内容另写 CR；引导账号与 Operator 调用管理接口的配置不是一回事 |
| `update`、`unsupported` | [更新策略](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L150)、[非支持配置](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakSpec.java#L81) | 前者控制更新决策，后者包含不受支持的 Pod 模板覆盖，不应作为常规配置入口 |

### 3.1 从 `spec.db` 到容器环境变量

[DatabaseSpec](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/spec/DatabaseSpec.java#L29) 使用字符串表示 JDBC URL、`Integer` 表示端口和池大小、`SecretKeySelector` 表示账号密码引用。
当完整 `url` 已指定时，不能再以为 `host`、`port` 或 `database` 能覆盖 URL 中的对应部分。

```text
spec.db.url → DatabaseSpec.getUrl() → KC_DB_URL
spec.db.vendor → DatabaseSpec.getVendor() → KC_DB
spec.db.usernameSecret → KC_DB_USERNAME.valueFrom.secretKeyRef
spec.db.passwordSecret → KC_DB_PASSWORD.valueFrom.secretKeyRef
```

[configureDatabase()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDistConfigurator.java#L179) 注册选项读取规则，[configureDistOptions()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDistConfigurator.java#L341) 遍历映射器生成变量，再由 [addEnvVars()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L459) 合入服务器容器模板。
引用名称和键能通过结构校验，不证明 Secret 已存在、键值可用或数据库允许连接。

### 3.2 同一个 `tlsSecret` 为什么影响多个对象

| 读配置的类 | 本例实际用途 |
| --- | --- |
| [CRDUtils.isTlsConfigured()](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/CRDUtils.java#L51) | 检查 `spec.http.tlsSecret` 是否为非空名称，不验证证书链和过期时间 |
| [KeycloakDeploymentDependentResource.configureTLS()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L260) | 把 Secret 作为卷挂入 `/mnt/certificates`，并将引用纳入变化检查 |
| [KeycloakServiceDependentResource](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakServiceDependentResource.java#L50) | 声明 `https` 命名端口和 `management` 端口，本例为 8443 与 9000 |
| [KeycloakIngressDependentResource.desired()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakIngressDependentResource.java#L98) | 取 host `auth.example.com`，选择后端 `keycloak-service:https` 并为 OpenShift 设置透传注解 |
| [KeycloakNetworkPolicyDependentResource](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakNetworkPolicyDependentResource.java#L101) | 按实际容器监听端口生成入站规则，需单独收紧可信来源 |

若配置 `spec.http.serviceHttpsPort: 443` 而 `httpsPort: 8443`，Service 对内端口成为 443，但 Pod 仍监听 8443，见 [HttpSpec](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/spec/HttpSpec.java#L47)。
`spec.ingress.tlsSecret` 用于 Ingress TLS 配置，`spec.admin.tlsSecret` 用于 Operator 作为管理客户端连接时的 mTLS，两者都不能代替 Pod 的 `spec.http.tlsSecret`。

### 3.3 附加选项的边界

[ValueOrSecret](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/ValueOrSecret.java#L29) 的 `value` 是字符串，`secret` 是 Secret 键选择器，因此布尔语义的 `metrics-enabled` 在这里写成 `'true'`，而 `ingress.enabled` 才用 YAML 布尔值。
对单个选项应只提供一种值来源，不要依赖同时给出 `value` 与 `secret` 的实现细节，也不要放入重复 `name`。
[附加选项转换](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L541) 将非默认选项同时写成 `KC_...` 和记录原始选项名的 `KCKEY_...`，例如 `KC_CACHE_EMBEDDED_CLUSTER_NAME=iam-a`。
使用优化镜像时还要核对构建期开关，环境变量已出现在 Pod 模板中并不证明镜像包含目标能力。

<a id="other-crs"></a>

## 4. 与服务器 CR 并列的另外三类 CR

它们通过 `spec.keycloakCRName` 指向同一命名空间中的服务器 CR，不是往 `Keycloak.spec` 塞入三个嵌套对象，也不等于自动建立了 Kubernetes 所有者引用。

### 4.1 `KeycloakRealmImport`：一次性创建 `acme`

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: KeycloakRealmImport
metadata:
  name: import-acme
  namespace: keycloak
spec:
  keycloakCRName: keycloak
  realm:
    realm: acme
    enabled: true
```

[KeycloakRealmImportSpec](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/realmimport/KeycloakRealmImportSpec.java#L35) 中，`realm` 是整个 `RealmRepresentation`，而 [getRealmName()](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/realmimport/KeycloakRealmImport.java#L58) 返回其内部的 `realm` 字符串。
本例 `import-acme` 是 Kubernetes 对象和导入 Job 的名称，`acme` 才是登录地址 `/realms/acme` 中的 Realm 名。
导入入口支持 `placeholders` 引用同命名空间 Secret，避免在 Realm JSON 中硬编码凭据，见[官方占位符示例](../../docs/guides/operator/realm-import.adoc#L100)。
已经存在的 Realm 不会因重新提交导入 CR 自动更新，删除导入 CR 也不等于删除 Realm。

### 4.2 `KeycloakOIDCClient` 与 `KeycloakSAMLClient`：声明两个应用

**这两类资源仍属预览能力，前面的服务器示例只开了 `stateless`，不足以让客户端控制器成功写入。**
按[官方前置条件](../../docs/guides/operator/managing-clients.adoc#L25)在服务器 CR 的 `features.enabled` 中保留原有特性并加入 `client-admin-api:v2`，优化镜像也需在构建时启用对应功能。
还需准备 `master` 中获授权的管理服务账号，以及同一命名空间的 `Secret/keycloak-admin`，键为 `client-id` 和 `client-secret`；它不同于 `keycloak-initial-admin`。
以下仅示意资源结构，不能替代生产应用的安全策略、完整回调与凭据配置。

```yaml
apiVersion: k8s.keycloak.org/v2alpha1
kind: KeycloakOIDCClient
metadata:
  name: orders-web
  namespace: keycloak
spec:
  keycloakCRName: keycloak
  realm: acme
  client:
    loginFlows: [STANDARD]
    redirectUris: ["https://orders.example.com/callback"]
```

```yaml
apiVersion: k8s.keycloak.org/v2alpha1
kind: KeycloakSAMLClient
metadata:
  name: orders-saml
  namespace: keycloak
spec:
  keycloakCRName: keycloak
  realm: acme
  client:
    nameIdFormat: persistent
    signDocuments: true
    signAssertions: true
    forcePostBinding: true
```

[KeycloakClientSpec](../../operator/src/main/java/org/keycloak/operator/crds/v2alpha1/client/KeycloakClientSpec.java#L28) 的 `realm` 是字符串，`client` 才是具体协议的客户端表示。
`metadata.name` 会成为 Keycloak 的 `clientId`，不是由用户额外指定 `spec.client.uuid` 或 `spec.client.clientId`。
`keycloakCRName` 和 `realm` 创建后不可改，迁移应用归属要单独规划新资源和旧客户端清理，不能直接在原 CR 上换 Realm。

| 资源类型 | `status` 读取入口 | 值的意义 |
| --- | --- | --- |
| `Keycloak` | [KeycloakStatus](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/KeycloakStatus.java#L32) | `instances`、`selector`、`observedGeneration` 和四类条件用于评估部署进度 |
| `KeycloakRealmImport` | [KeycloakRealmImportStatusCondition](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/realmimport/KeycloakRealmImportStatusCondition.java#L22) | `Started`、`Done`、`HasErrors` 描述导入 Job 进度，而不是服务器健康度 |
| OIDC / SAML 客户端 | [KeycloakClientStatus](../../operator/src/main/java/org/keycloak/operator/crds/v2alpha1/client/KeycloakClientStatus.java#L29) | `uuid`、`hash`、`observedGeneration` 和 `conditions` 描述管理调用的状态，不能作为持续读取服务器实际客户端的证据 |

## 5. 如何核对同一个对象的期望和状态

下列命令只查询服务器 CR 与 StatefulSet，不读取数据库密码、管理凭据或完整环境变量。

```bash
set -euo pipefail
kc=(kubectl --context ocp-a -n keycloak)
"${kc[@]}" get keycloaks.k8s.keycloak.org/keycloak -o json | jq '{
  name:.metadata.name, uid:.metadata.uid, generation:.metadata.generation,
  observed:.status.observedGeneration, desired:.spec.instances, ready:.status.instances,
  conditions:[.status.conditions[]? | {type,status,observedGeneration}]}'
"${kc[@]}" get statefulset/keycloak -o json | jq '{
  owner:[.metadata.ownerReferences[]? | {kind,name,uid}],
  desired:.spec.replicas, ready:.status.readyReplicas,
  current:.status.currentRevision, target:.status.updateRevision}'
```

对照时先比对 CR 的 UID 与 StatefulSet 所有者 UID，再比代次和副本数；同名删除后重建的资源不是原对象。
`spec.instances=3` 与 `status.instances=2` 可以同时成立，此时可能仍有两个后端可服务，不能仅凭 CR 未完全就绪就判断整站故障。

## 6. 结合测试继续跟读

- [CRSerializationTest.testDeserialization()](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/CRSerializationTest.java#L70) 从 YAML 验证 Java 对象，各配置项的边界可继续跟进 `featureSpecification()` 和 `testUpdateStrategy()`。
- [KeycloakDistConfiguratorTest.db()](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/KeycloakDistConfiguratorTest.java#L96) 检查字段到环境变量的映射，和单纯反序列化不是同一层验证。
- [CRDTest.roundTrip()](../../operator/src/test/java/org/keycloak/operator/testsuite/apiserver/CRDTest.java#L134) 比较客户端解析和 API Server 创建后返回的 `spec`，不保证数据库、Ingress 或管理 API 可用。
- [13 的隔离实验](13-operator-lifecycle.md#experiment)把本页四份 YAML 送入本机临时 API Server，展示没有 Operator 时能完成什么、不会发生什么。
