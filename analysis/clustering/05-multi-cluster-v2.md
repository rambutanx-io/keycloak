# 05｜Multi-Cluster V2：两个站点如何共同提供一个身份服务

[专题总览](README.md) · [Stateless 实现](01-stateless.md) · [失效时序](06-invalidation.md) · [部署与迁移](07-deployment.md) · [官方架构说明](../../docs/guides/high-availability/multi-cluster-v2/concepts.adoc)

**Multi-Cluster V2 是多个独立 Keycloak 集群共享一套同步复制的高可用数据库，对外提供同一个身份发行者。**
两个站点都可接收应用请求，不代表每个站点有自己独立、可异步合并的可写数据库。
它适合单地域多可用区或等效低延迟环境，目标是容忍集群故障，不是离线自治、异步异地多写或零停机保证。

**阅读路线：** [K8s 与 LB 拓扑](#k8s-path) → [登录与换码逐跳时序](#login-path) → [探测和故障切换](#failover-path) → [双站点部署清单](#operator-blueprint) → [逐跳验收](#verify-path)。

<a id="k8s-path"></a>

## 1. 官方 V2 蓝图：外部 LB 选站点，站点入口选就绪 Pod

如果需要在一个 Kubernetes 集群整体不可用时继续提供登录服务，可以采用官方 [Multi-Cluster V2 Operator 部署蓝图](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-kubernetes.adoc#L19)。
本例在同一地域的两个可用区各部署一个独立 OpenShift 集群，使用 Keycloak Operator、TLS 透传入口和共享的高可用 PostgreSQL，两个站点平时都承接流量。
同一个 Kubernetes 集群里划两个命名空间不能提供相同的控制平面隔离，若只需容忍单个 Pod 故障，可先评估[单集群架构](../../docs/guides/high-availability/introduction.adoc#L22)。

| 哪部分来自官方 | 具体内容 | 本文如何使用 |
| --- | --- | --- |
| [V2 基础设施要求](../../docs/guides/high-availability/multi-cluster-v2/introduction.adoc#L31) | 独立集群、同步复制数据库、低延迟、时钟同步和主动探测的外部 LB | 先用第 5 节判断环境是否适合，再部署 |
| [官方定期测试的组合](../../docs/guides/high-availability/multi-cluster-v2/introduction.adoc#L65) | 同一 AWS Region 内两个单可用区 ROSA 集群、Aurora PostgreSQL 和 AWS Global Accelerator | 是已测试的参考环境，不是必须购买的产品，也不是本文已经搭建的环境 |
| [官方 K8s 示例](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-kubernetes.adoc#L28) | 各集群安装 Operator，示例采用 TLS passthrough，统一公共主机名并为每个 Keycloak 集群单独命名 | 选用 OpenShift 默认 Router，给出可核对的资源名、端口和 CR |
| [官方负载均衡建议](../../docs/guides/high-availability/partials/building-blocks/sticky-sessions.adoc#L4) | 关闭会话粘性以改善分布，给出了 OpenShift HAProxy 注解 | 本例按连接分配，不要求同一用户绑定到同一个 Pod |

### 1.1 一条新连接如何到达 Keycloak

假设 `auth.example.com` 是唯一公共身份域名，站点 A、B 的独立入口地址分别为 `192.0.2.10`、`192.0.2.20`，均为示例地址。
每站点使用官方 CR 示例中的三个副本，下文用 A1、A2、A3 简写站点 A 的 `keycloak-0`、`keycloak-1`、`keycloak-2`，B 站点同理。
图中实线表示业务或数据库流量，虚线表示名称解析或就绪后端信息，不是额外的 HTTP 跳转。

```mermaid
flowchart TB
    C[浏览器或应用后端] -.->|解析 auth.example.com| DNS[DNS 返回全局入口地址]
    C -->|新建 TCP 443，TLS SNI 为 auth.example.com| G[跨站点外部 LB]
    subgraph A[可用区 A · OpenShift A · iam-a]
        IA[站点 A 入口 192.0.2.10:443] --> RA[OpenShift Router A]
        SA[keycloak-service 的 https 端口与就绪端点] -.->|提供后端集合| RA
        RA -->|透传到一个 Pod 的 8443| PA[A1、A2、A3]
    end
    subgraph B[可用区 B · OpenShift B · iam-b]
        IB[站点 B 入口 192.0.2.20:443] --> RB[OpenShift Router B]
        SB[keycloak-service 的 https 端口与就绪端点] -.->|提供后端集合| RB
        RB -->|透传到一个 Pod 的 8443| PB[B1、B2、B3]
    end
    G -->|本次选 A| IA
    G -->|其他连接可选 B| IB
    PA -->|独立 JDBC 连接 5432| W[共享数据库 writer 入口]
    PB -->|独立 JDBC 连接 5432| W
    W --> DB[(当前可写实例)]
    DB -->|数据库层同步复制| HA[(高可用副本或存储)]
```

| 跳数 | 这一步实际发生什么 | 如何确认落点 |
| --- | --- | --- |
| ① DNS | 浏览器或后端把公共域名解析到全局入口，后续 TLS 仍用公共域名 | DNS 不是转发代理，不会为每个 HTTP 请求重新选择 Pod |
| ② 全局入口 | 本例的四层 LB 从可用站点中为新连接选择一个后端，例如 A 的 `192.0.2.10:443` | 看外层连接日志、站点健康与连接数，不按 `/auth` 或 `/token` 选站点 |
| ③ 站点入口 | 站点 VIP 可由云 LB 或平台入口提供，流量到本集群的 Ingress Controller，OpenShift 中由 Router 处理 | 透传时按可见的 TLS SNI 匹配 `auth.example.com` 对应的 Route，不解密表单 |
| ④ 选后端 | Ingress 规则指向 `keycloak-service` 的命名端口 `https`，Router 依据就绪端点选中例如 A2 | 查 Service 端口映射、EndpointSlice 的 `ready`、Pod IP 和 Router 实际选中的后端 |
| ⑤ 终止 TLS | A2 在 `8443` 上完成 TLS 握手并处理 HTTP，响应经原连接反向返回 | 证书覆盖公共域名；`302 Location` 由浏览器再发请求，不是 Pod 直接把连接转交给下一个站点 |
| ⑥ 访问数据 | A2 按需从本地缓存读取或经连接池访问共享 writer；站内集群通信另走 Pod 网络 | JDBC 不穿过身份域名的 LB，数据库同步复制也不是第二次 HTTP 请求 |

**Service 是后端选择的逻辑入口，不一定是数据包必经的一跳。**
例如控制器可以直接连接 `PodIP:8443`，也可以将流量交给 `ClusterIP:8443` 再由集群网络转发，具体取决于入口控制器和网络实现。
[EndpointSlice](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/) 描述后端地址及条件，本身既不是代理进程，也不会接收用户的 TLS 连接。
外层选站点与内层选 Pod 是两个决策，不意味着必须再为每一个 Service 分配公网 LB。

### 1.2 Operator 创建哪些对象，哪些对象不转发流量

以下名称对应 `metadata.name: keycloak`、未覆盖 Service 名称和端口的新部署。
[KeycloakController](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakController.java#L72) 根据 CR 协调资源，Operator 不在每次登录的网络路径上。

| 对象 | 本例的职责 | 仓库实现 |
| --- | --- | --- |
| `Ingress/keycloak-ingress` | 取公共 URL 的 host，TLS 配置存在时指向 Service 的 `https` 端口并为 OpenShift 设置透传注解 | [KeycloakIngressDependentResource.desired()](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakIngressDependentResource.java#L98) |
| `Service/keycloak-service` | 按实例标签选择 Pod；本例 `https:8443 → 8443`，还定义内部 `management:9000`，Ingress 不引用管理端口 | [Service 端口映射](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakServiceDependentResource.java#L50)、[HttpSpec.serviceHttpsPort()](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/spec/HttpSpec.java#L140) |
| `StatefulSet/keycloak` | 按 `spec.instances` 创建副本并挂载证书、数据库信任材料和配置，Pod 名用于节点标识 | [副本和模板](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L289)、[节点名注入](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L591) |
| `Service/keycloak-discovery` | Headless Service，`clusterIP: None`，允许发布未就绪地址，关联 StatefulSet；不能当登录入口 | [发现 Service](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDiscoveryServiceDependentResource.java#L41)、[StatefulSet 关联](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L149) |
| EndpointSlice 与 Router | Kubernetes 维护 Service 后端的就绪信息，站点入口据此更新可选目标；OpenShift 负责把 Ingress 规则落实为路由 | [K8s 就绪端点说明](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-kubernetes.adoc#L82)、[Operator 入口说明](../../docs/guides/operator/basic-deployment.adoc#L206) |

`StatefulSet` 是 Kubernetes 的工作负载类型，`stateless` 是 Keycloak 的状态存储特性，两者不矛盾。
`keycloak-discovery` 存在也不代表默认发现改成了 DNS；默认 `jdbc-ping` 仍使用 `JGROUPS_PING`，详见 [03](03-jgroups.md)。

### 1.3 网络边界与 TLS

| 发起方 → 接收方 | 协议与默认端口 | 本例要放行的内容 |
| --- | --- | --- |
| 浏览器、受信后端 → 外部 LB → 站点入口 | TCP 443，透传 TLS | 公共身份请求和返回，管理访问需另行限制 |
| 站点 Router → 就绪 Keycloak Pod | TCP 8443 | 主接口的 TLS 字节流，包括经该入口发起的 `/lb-check` |
| kubelet → 本节点 Pod | HTTPS 9000 | `/health/started`、`/health/live`、`/health/ready`，不走全局入口 |
| 授权监控组件 → 管理接口 | HTTPS 9000 | 启用指标时访问 `/metrics`，不得暴露为公共业务入口 |
| 同组 Keycloak Pod ↔ Pod | TCP 7800、57800 | JGroups 数据传输与故障检测，A、B 两组之间无需为此互通 |
| 各站点 Pod → PostgreSQL writer | 本例 TCP 5432，JDBC TLS | 身份数据、认证与用户会话、一次性数据、成员记录和跨站事件 |

[默认网络策略的 JGroups 规则](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakNetworkPolicyDependentResource.java#L136)限定了同实例的 Pod，但 [HTTPS 与管理接口的来源列表](../../operator/src/main/java/org/keycloak/operator/crds/v2beta1/deployment/spec/NetworkPolicySpec.java#L42) 为空时并不按来源收紧访问。
按实际 CNI、Router、探针和监控来源配置网络策略，另行保证 DNS、数据库及所需外部身份源的出站访问。

透传模式下不要启用 `proxy.headers`；默认 OpenShift 入口也不能保证 Keycloak 看见真实客户端 IP，见 [Operator TLS 说明](../../docs/guides/operator/basic-deployment.adoc#L230)。
如果需要按 URL 屏蔽 `/admin/`、限制 `/realms/master/` 或执行 HTTP 层策略，仅改 `hostname-admin` 或给四层 LB 配路径规则都不够。
可按[官方反向代理建议](../../docs/guides/server/reverseproxy.adoc#L317)评估受信的七层入口与 [TLS re-encrypt](../../docs/guides/operator/basic-deployment.adoc#L338)，由代理覆盖转发头并限制绕过代理的访问；这时前后端是两段 TLS 连接，不再是上图的透传模式。

## 2. V2 与单集群、V1 的具体区别

| 维度 | 常规单集群 | 旧 Multi-Cluster V1 | Multi-Cluster V2 |
| --- | --- | --- | --- |
| 部署边界 | 一个嵌入式集群，节点间网络需透明可达 | 多站点，依赖外部 Infinispan 及其站间复制 | 两个或更多独立的嵌入式集群，共享同步数据库 |
| 关键配置 | 生产默认 `ispn` | 旧 `multi-site` 与 `cache-remote-*` | `stateless`、`ispn`、每个集群唯一名称 |
| 登录中间态及一次性数据 | 嵌入式分布式缓存 | 外部 Infinispan | JPA 数据库记录 |
| 登录失败 | 当前常规模式为数据库 | 外部 Infinispan | 数据库 |
| 持久化登录会话 | 数据库并默认缓存 | 已有持久会话留在数据库 | 数据库，不依赖四个会话缓存 |
| 配置失效 | 本组 `work` 广播 | 外部缓存相关通知链 | 本组广播 + 站间数据库事件 + 目标组广播 |
| 成本和维护 | 监控集群、缓存与数据库 | 还要监控远程缓存复制、故障隔离和恢复 | 取消外部数据网格运维，增加数据库连接、写入和轮询负载 |

依据：[V2 引言](../../docs/guides/high-availability/multi-cluster-v2/introduction.adoc#L14)、[存储与缓存](../../docs/guides/high-availability/multi-cluster-v2/concepts.adoc#L23)、[迁移组件清单](../../docs/guides/high-availability/multi-cluster-v2/migrate-from-v1-to-v2.adoc#L15) 与 [会话缓存说明](../../docs/guides/server/caching.adoc#L102)。
V2 不是把旧 `multi-site` 加上 `stateless`；迁移需要切换功能与连接配置，见 [07](07-deployment.md)。

## 3. 三种请求，跨站点走三条不同路径

| 用户动作 | 站点 A 的结果 | 站点 B 如何继续 | 容易误判之处 |
| --- | --- | --- | --- |
| 登录页在 A，密码表单落 B | 提交根会话和标签页进度，浏览器持有相应 Cookie | `LoginActionsService.authenticateForm()` 恢复会话并继续认证 | 不会把 A 的 Java 请求对象转给 B，旧 URL、过期动作和错误 Cookie 仍会失败 |
| A 发授权码，后端请求落 B | A 持久化单次数据，授权响应经浏览器回到应用 | B 在另一条连接上处理换码，读取同一持久会话并消费单次数据 | 已消费授权码不能因站点切换而再用；网络超时也不保证服务端没有提交 |
| A 更新客户端或 Realm，B 已经缓存旧值 | A 更新数据库并发出本地和跨站失效通知 | B 的协调者取消息，经 B 的 `work` 使缓存失效，下一次访问重新读库 | 数据库同步提交与所有节点立即停止使用旧值不是一回事 |

<a id="login-path"></a>

### 3.1 一次登录的三段流量：浏览器认证、应用回调、后端换码

假设订单系统 `https://orders.example.com` 是机密客户端 `orders-web`，在 `acme` Realm 登记了 `https://orders.example.com/callback`。
本例假定浏览器和订单后端都能访问同一公共入口，未启用动态后通道地址，也不需要额外的同意或必需动作。
为了展示跨站接续，下图假设登录页由 A2 返回，提交表单时新连接选到 B1，后端换码时又选到 A3。
图中 `入口 A/B` 分别表示第 1 节的站点 VIP 和 Router，箭头上的 HTTP 内容是通信两端所见，透传 LB 并不读取这些字段。

```mermaid
sequenceDiagram
    autonumber
    participant U as 浏览器
    participant W as orders-web 后端
    participant G as 全局 LB
    participant A as 入口 A
    participant B as 入口 B
    participant K as 本次命中的 Keycloak Pod
    participant D as 共享 writer
    U->>W: GET https://orders.example.com/orders/42
    W-->>U: 302 到 auth.example.com，保存 state、nonce、PKCE verifier
    U->>G: GET /realms/acme/protocol/openid-connect/auth<br/>client_id=orders-web，response_type=code<br/>scope=openid，code_challenge
    G->>A: TCP 443 选 A
    A->>K: A2:8443 → AuthorizationEndpoint.buildGet()
    K->>D: 保存 ROOT_AUTH_SESSION 和 AUTH_SESSION
    K-->>U: 经入口 A 和全局 LB 原路返回 200、Cookie 和表单 action
    U->>G: POST /realms/acme/login-actions/authenticate<br/>浏览器跟随 action，携带 Cookie、tab_id 等上下文
    G->>B: 新连接可选 B
    B->>K: B1:8443 → LoginActionsService.authenticateForm()
    K->>D: 恢复认证进度<br/>成功后保存会话和授权码数据
    K-->>U: 经入口 B 和全局 LB 返回 302，Location 指向订单应用
    U->>W: GET https://orders.example.com/callback?code=…&state=…
    W->>G: POST /realms/acme/protocol/openid-connect/token<br/>grant_type=authorization_code、code<br/>code_verifier 与客户端认证
    G->>A: 后端独立连接选 A
    A->>K: A3:8443 → TokenEndpoint.processGrantRequest()
    K->>D: AuthorizationCodeGrantType.process()<br/>读取会话并消费单次数据
    K-->>W: 经入口 A 和全局 LB 返回 200 令牌集
    W-->>U: 核验身份后设置应用 Cookie，302 返回原订单
```

| 步骤 | 谁持有状态，为什么可以继续 | 源码断点 |
| --- | --- | --- |
| 1–2 | 订单应用保存原目标和授权事务，若应用自身也是多副本，回调实例必须能取得这笔事务 | [应用侧的职责与协议条款](../application-flows/03-web-code.md#specs) |
| 3–7 | A2 创建或复用认证上下文，登录表单及 Cookie 经浏览器交接，未把密码交给订单后端 | [AuthorizationEndpoint.buildGet()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java#L122)、[新根持久化](../../model/jpa/src/main/java/org/keycloak/authentication/jpa/JpaAuthenticationSessionProvider.java#L188) |
| 8–12 | B1 使用同一域名下的 Cookie、表单参数和已提交数据恢复进度，无需 RPC 回 A2 取 HTTP 会话 | [LoginActionsService.authenticateForm()](../../services/src/main/java/org/keycloak/services/resources/LoginActionsService.java#L407)、[读取根会话](../../model/jpa/src/main/java/org/keycloak/authentication/jpa/JpaAuthenticationSessionProvider.java#L116)、[OAuth2CodeParser.persistCode()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2CodeParser.java#L49) |
| 13 | 浏览器转到订单域名，走订单应用自己的 DNS 和入口，不是 Keycloak 向应用后端发送授权码的服务器回调 | [浏览器与应用的交接](../application-flows/03-web-code.md) |
| 14–19 | 后端校验 `state` 后自行换码，A3 可从同一库读取会话并消费一次性记录，订单后端核验 ID Token 后建立自己的会话 | [TokenEndpoint.processGrantRequest()](../../services/src/main/java/org/keycloak/protocol/oidc/endpoints/TokenEndpoint.java#L129)、[OAuth2CodeParser.parseCode()](../../services/src/main/java/org/keycloak/protocol/oidc/utils/OAuth2CodeParser.java#L68)、[JpaSingleUseObjectProvider.remove()](../../model/jpa/src/main/java/org/keycloak/singleobject/jpa/JpaSingleUseObjectProvider.java#L73) |

**关闭粘性只是允许下一条连接重新选路，并不会让每个 HTTP 请求轮换站点。**
如果浏览器复用原 TLS 连接，HTTP keep-alive 或 HTTP/2 的多个请求可能始终落在 A2；应用后端也可能复用已有连接池。
跨站登录能否继续，取决于先前数据是否提交、Cookie 和表单上下文是否正确、授权事务是否仍有效，而不是网络连接能否迁移。

### 3.2 登录之后，哪些流量还经过身份入口

| 操作 | 实际流量路径 | 不会自动发生的事 |
| --- | --- | --- |
| 发现与公钥 | 应用或 API → 全局 LB → 任一健康站点 → `GET /realms/acme/.well-known/openid-configuration`，按 `jwks_uri` 取公钥 | 不因站点变化而切换 issuer，也不必每次业务请求都重新发现 |
| 读取订单 | 订单后端 → 订单 API；API 使用已缓存的可信公钥本地验证符合要求的 JWT | 不必绕行 Keycloak；若选择[在线内省](../application-flows/36-api-access.md)，才有 API → 身份入口的额外请求 |
| 刷新 | 订单后端 → 全局 LB → 任一健康站点 → `POST /realms/acme/protocol/openid-connect/token`，`grant_type=refresh_token` | 不依赖原来的授权码或浏览器表单，仍需有效刷新资格和会话 |
| 后通道注销 | Keycloak Pod → 应用登记的 Back-Channel Logout URL | 方向与换码相反，身份入口能收请求不代表 Pod 能访问下游应用 |
| 修改 Realm | 受限管理入口 → A1 → 数据库和 A 组 `work`；B 组协调者轮询 `CLUSTER_EVENT` 后写入 B 组 `work` | A1 不经外部 LB 向 B 的每个 Pod 发管理请求，配置失效也不是数据库复制本身 |

前两类登录状态的详细实现见 [01](01-stateless.md)，管理更新的两次广播见 [06](06-invalidation.md)。
验证配置失效应先在 B 预热同一对象再读，不能只查主库，也不能靠一个仍在有效期内的自包含 JWT 判断缓存是否失效。

## 4. 三类“主”角色必须区分

| 角色 | 选择依据 | 负责什么 | 不负责什么 |
| --- | --- | --- | --- |
| 数据库 writer | 数据库引擎与 HA 方案 | 接受写入、落实提交与故障切换 | 不决定 Keycloak 的 JGroups 成员 |
| 站内 coordinator | 本集群 JGroups 视图和 Infinispan 管理器 | 站内成员维护、协调者限定的事件轮询和证书调度 | 不必是另一个站点的协调者，也不等于数据库 writer |
| Keycloak primary cluster | 当前数据库中满足新鲜度条件的 `min(cluster_name)` | 对采用同步集群任务入口的调用做跨集群筛选 | 不选 HTTP 主站，不阻止其他站点处理登录请求 |

```mermaid
sequenceDiagram
    autonumber
    participant A as A1 的周期任务
    participant B as B1 的周期任务
    participant D as JGROUPS_PING
    participant W as iam-a 的 work
    A->>D: isUsingJdbcPing() 检查本节点，再查 getPrimaryClusterName()
    D-->>A: 示例结果 iam-a
    A->>W: InfinispanClusterProvider.tryLock() 按任务键 putIfAbsent
    W-->>A: 获得本组互斥资格后执行，结束时释放
    B->>D: 相同的资格与主集群查询
    D-->>B: iam-a 仍有新鲜记录
    B->>B: DatabaseAwareClusterProvider.executeIfNotExecuted() 返回 notExecuted
```

以 [集群感知定时任务](../../model/storage-private/src/main/java/org/keycloak/services/scheduled/ClusterAwareScheduledTaskRunner.java#L53)和 [用户联邦同步任务](../../model/storage-private/src/main/java/org/keycloak/storage/UserStorageSyncTask.java#L40)为例，关键不是哪个站点先收到 HTTP 请求。
[DatabaseAwareClusterProvider.executeIfNotExecuted()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProvider.java#L74) 在支持主集群判断时跳过非主集群，再由 [InfinispanClusterProvider.tryLock()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/InfinispanClusterProvider.java#L150) 做组内互斥。
[JpaClusterEventStoreProvider.isUsingJdbcPing()](../../model/jpa/src/main/java/org/keycloak/cluster/jpa/JpaClusterEventStoreProvider.java#L148) 要求能查到本集群、本节点的新鲜记录；[JpaClusterEventStoreProvider.getPrimaryClusterName()](../../model/jpa/src/main/java/org/keycloak/cluster/jpa/JpaClusterEventStoreProvider.java#L51) 根据数据库排序规则选出最小集群名，不是按请求量或数据库所在可用区选主。

若 A 全部下线，旧记录消失或超过截止时间后，下一次符合条件的任务可在 B 取得资格；A 恢复后结果也可能再次改变。
不能把这个过程当成数据库级全局锁：查询无本节点记录时会跳过主集群筛选，[DatabaseAwareClusterProvider.executeIfNotExecutedAsync()](../../model/infinispan/src/main/java/org/keycloak/cluster/infinispan/DatabaseAwareClusterProvider.java#L92) 也直接委托异步路径。
事件轮询恰恰需要**每个**目标集群处理，不受“只在主集群运行”的同一约束。
对账、供应和外部副作用任务仍需幂等设计与故障切换测试。

## 5. 容量、延迟与一致性

| 项目 | 官方约束或建议 | 为什么要测 |
| --- | --- | --- |
| 数据库 | 高可用，同步复制，所有站点都能访问一致的可写数据 | 异步副本在故障后可能缺少刚改的密码、会话或授权状态 |
| 延迟 | 数据库提交建议低于 5 ms，要求低于 10 ms；站间网络 RTT 还要单独测量 | 一次登录可能有多次往返和提交，不能只测 ICMP 平均延迟 |
| 时钟 | 全节点 NTP 或等效服务，官方警告跨集群偏差大于 10 秒可能漏送消息 | 成员筛选与事件清理都使用时间戳 |
| 流量 | 外部负载均衡必须主动探测，剩余站点按故障时负载规划 | 平均各承担一半不代表单站能承担全部峰值 |
| 数据库资源 | 从 V1 迁移，官方提示 CPU 和写 IOPS 可能约为原来的两倍 | 是容量规划起点而非实测承诺，实际取决于登录、刷新和管理写入比例 |

参考 [基础设施要求](../../docs/guides/high-availability/multi-cluster-v2/introduction.adoc#L31)、[站间网络要求](../../docs/guides/high-availability/partials/network-latency.adoc#L6) 和 [迁移前提](../../docs/guides/high-availability/multi-cluster-v2/migrate-from-v1-to-v2.adoc#L74)。
官方列出的 [双 OpenShift 与 Aurora PostgreSQL 示例](../../docs/guides/high-availability/multi-cluster-v2/introduction.adoc#L65)及[测试负载](../../docs/guides/high-availability/partials/tested-load.adoc#L8)是参考环境，不是这次验证的吞吐结果，也不是产品上限。

### 同步复制为何仍可能出现重新登录

数据库集群的同步复制策略与应用是否为一笔事务请求持久提交是两个层次。
在支持的数据库和事务类型上，Keycloak 可对临时数据使用延迟或异步提交；数据库崩溃时，短时间内的会话变化仍可能丢失。
Realm、用户和凭据等持久数据使用持久提交，不能把所有表都归为临时数据，也不能对所有故障承诺零数据丢失。
如业务要求排除这项优化，可评估 `--spi-connections-jpa--quarkus--async-commit=false` 并重新压测，见 [事务说明](../../docs/documentation/upgrading/topics/changes/changes-26_8_0.adoc#L398) 和 [条件更新测试](../../tests/base/src/test/java/org/keycloak/tests/db/AsyncCommitHqlTest.java#L76)。

<a id="failover-path"></a>

## 6. 两层健康检查如何改变流量路径

### 6.1 谁在探测谁

业务请求与两层健康检查使用不同连接，不能用一个 `200 OK` 证明整条路径都已正常。

```mermaid
flowchart TB
    subgraph PodCheck[站内：每个 Pod 单独判断]
        K[kubelet] -->|HTTPS 9000 GET /health/ready| P[Pod A2 管理接口]
        P -->|结果| K
        K -.->|更新 Pod Ready 条件| API[Kubernetes API]
        API -.->|EndpointSlice 控制器更新 ready| E[keycloak-service 的候选端点]
        E -.->|更新路由后端| R[站点 A Router]
    end
    subgraph SiteCheck[站外：每个站点单独判断]
        H[站点健康检查器] -->|HTTPS 443 GET /lb-check| V[站点 A 独立 VIP]
        H -.->|更新 A 的健康状态| G[全局 LB 的可选站点]
    end
    V --> R
    R -->|透传到一个就绪后端 8443| A[Pod A1 或 A3 主接口]
    A -->|原路返回 200 UP| H
    G -->|A 不可用时的新连接| B[站点 B 入口]
```

| 检查 | 本例中的请求 | 结果怎样影响流量 |
| --- | --- | --- |
| 启动 | kubelet → `https://PodIP:9000/health/started` | 启动探针成功后才进入正常存活与就绪检查，避免初始化较慢时反复重启 |
| 存活 | kubelet → `https://PodIP:9000/health/live` | 连续失败达到阈值可触发容器重启，不用于选择站点 |
| 就绪 | kubelet → `https://PodIP:9000/health/ready` | 未就绪后端不再参与普通 Service 的新流量分配；EndpointSlice 中可能仍有该地址但 `ready=false` |
| 站点 | 外部 LB 或关联的健康检查器 → 各站点独立地址 `:443`，以 `auth.example.com` 为 SNI 和 Host 发 `GET /lb-check` | 从真实站点入口取得 `200` 才算本次检查成功，按阈值摘除或恢复站点，不能把两项检查都指回全局域名的解析结果 |

[Operator 的探针构造逻辑](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L363)在没有覆盖时，启动探针为每秒一次、失败阈值 600，就绪和存活探针均为每 10 秒一次、失败阈值 3。
本例已配置服务端证书，未覆盖管理协议、端口或相对路径，故探针默认走 [HTTPS 与管理端口](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L664)。
就绪检查中的[数据库连接池项需要启用 metrics](../../docs/guides/observability/health.adoc#L127)，[集群检查](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/services/health/KeycloakClusterReadyHealthCheckProducer.java#L42)也取决于实际发现栈是否支持。

**为什么不能用某个 Pod 的 `/lb-check` 代替整站入口探测？**
`/lb-check` 由 [KeycloakProcessor 的构建条件](../../quarkus/deployment/src/main/java/org/keycloak/quarkus/deployment/KeycloakProcessor.java#L1017)控制，[LoadBalancerResource.getStatusForLoadBalancer()](../../services/src/main/java/org/keycloak/services/resources/LoadBalancerResource.java#L66) 只要发现有检查器报告故障就返回 `503 DOWN`，否则返回 `200 UP`。
本仓库[内置检查工厂](../../model/infinispan/src/main/resources/META-INF/services/org.keycloak.health.LoadBalancerCheckProviderFactory#L1)仅在[旧 multi-site 模式](../../model/infinispan/src/main/java/org/keycloak/connections/infinispan/remote/RemoteLoadBalancerCheckProviderFactory.java#L69)启用，在仅启用 Stateless 且无额外扩展时，该资源本身不逐次验证 writer，也不统计本站所有 Pod。
所以要验证的是“站点入口能否把请求送给至少一个就绪后端”，而不是“某个进程还能否应答”。
若平台改用直连 Pod 的 LB，就必须单独证明其后端选择机制尊重 Pod 就绪状态。

### 6.2 从单个 Pod 故障到 A 站点整体退出

```mermaid
sequenceDiagram
    autonumber
    participant U as 浏览器或应用
    participant G as 外部 LB 与站点检查器
    participant R as 入口 A
    participant K as Kubernetes A
    participant B as 入口 B 与就绪 Pod
    participant D as 共享 writer
    K->>K: A2 就绪检查失败达到阈值
    K-->>R: 更新就绪端点，仅剩 A1、A3
    G->>R: GET /lb-check 到 A 的独立入口
    R-->>G: 由 A1 或 A3 返回 200，A 继续接流量
    K-->>R: A 全部 Pod 不就绪，后端集合为空
    G->>R: GET /lb-check 再次检查站点 A
    R--xG: 无可用后端，连接失败、超时或非 200
    G->>G: 连续失败达到外部阈值，停止给 A 分配新连接
    U->>G: 重新连接 auth.example.com:443
    G->>B: 选 B，转给 B 的就绪 Pod
    B->>D: 读取已提交的认证进度或会话
    B-->>U: 经外部 LB 返回结果，必要时重新开始授权
    K-->>R: A 恢复，重新公布就绪端点
    G->>R: 再次定向 GET /lb-check
    R-->>G: 200，连续成功达标后重新加入 A
```

- **单 Pod 故障**：外部 LB 无须把整个 A 摘掉，A 的 Router 应停止把新连接转给故障 Pod；故障前已建立的连接不会自动搬到其他 Pod。
- **整站故障**：若连入口都不可达，外部检查会直接失败，不需要等待 Kubernetes 成功更新端点。
- **探测时序**：例如外层设每 5 秒一次、连续失败 3 次摘流，这是本文的演练参数，不是 Operator 的默认值。
- **恢复时间**：后端全部逐步失去就绪资格时，还应累计应用发现故障、kubelet 判定、端点传播、外层检查与客户端重连时间，不能把 `5 × 3` 秒当作整个系统的 RTO。
- **在途写请求**：B 能读已提交状态不代表能重放旧请求，尤其是 `/token` 换码可能已消费授权码但响应丢失，禁止在 LB 上盲目重发非幂等 POST。
- **两站都不健康**：没有健康候选时不能承诺继续登录，需按所选产品核对是否仍会转发到不健康目标，并配置告警和维护策略。

计划下线时先摘流再等待存量连接排空，给 [Keycloak 的预关闭延迟与关闭超时](../../docs/guides/server/reverseproxy.adoc#L618) 留足时间，同时检查 Pod 的 `terminationGracePeriodSeconds` 是否覆盖两段时间和额外开销。

### 6.3 故障影响范围

| 故障 | 可预期行为 | 仍需外部系统或运维做什么 |
| --- | --- | --- |
| A1 进程退出 | A2 或 B 可继续读取已提交的状态，在途请求可能失败 | 探测、摘除和补充容量 |
| A 整站失效 | 外层负载均衡将流量导向 B | 保证 B 能访问可写数据库、同一域名证书、同一套扩展及身份源 |
| A 的节点彼此不可达但还能查库 | 发生同名分区，按 [JGroups 健康判断](03-jgroups.md) 标记失去资格的分区 | 就绪探针必须真正参与选路，合并后验证缓存重读 |
| 数据库 writer 失效 | 可能停止写入、连接超时；有新 writer 后才能恢复正常登录 | 数据库层完成晋升与旧 writer 隔离，确认同步保护重新成立 |
| 同步复制链路中断 | 部分写入可能阻塞或失败，行为由数据库配置决定 | 按数据库厂商方案处理降级，不应擅自启用两个独立 writer |
| B 错过失效通知 | 旧的 Realm 或授权配置可能暂存 | 结合积压、恢复清缓存信号与定向读取验收，不能只看 HTTP 200 |

[官方故障与恢复预期](../../docs/guides/high-availability/multi-cluster-v2/concepts.adoc#L79)的前提是此前系统健康，恢复时间通常取决于数据库和负载均衡器，可能由秒到分钟。
对高延迟跨洲、网络长期断开仍要双侧写入的场景，应重新评估架构，而不是仅放大超时。

<a id="operator-blueprint"></a>

## 7. 部署参考：两个 OpenShift 集群各一套 Keycloak Operator

如需按官方发布页逐项部署，请读独立专题 [09｜官方 Multi-Cluster V2 Operator 部署蓝图详解](09-operator-blueprint.md)，其中保留了官方示例的自定义镜像、`Auto` 更新策略及八个配置标注。
本节用 Operator 默认镜像说明流量路径和外层 LB 配置。

以下按官方 [V2 Kubernetes 部署步骤](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-kubernetes.adoc#L30)和 [Keycloak CR 示例](../../docs/guides/high-availability/examples/generated/keycloak-stateless.yaml#L76)整理一份双站点模板。
选择 OpenShift 是为了明确给出 TLS 透传和负载均衡注解的实现；其他 Kubernetes 发行版需换成对应控制器的配置，不应原样复制 `openshift-default` 或 HAProxy 注解。
这份 CR 仅声明 Keycloak，不会创建外部 LB、DNS、数据库集群或跨站同步复制。

### 7.1 先准备两个独立入口和共享数据层

| 设置 | 站点 A | 站点 B |
| --- | --- | --- |
| Kubernetes context（示例） | `ocp-a` | `ocp-b` |
| 命名空间、CR 名称 | `keycloak`、`keycloak` | 相同名称，不同控制平面 |
| Keycloak 集群名 | `iam-a` | `iam-b` |
| 站点入口（示例） | `192.0.2.10:443` | `192.0.2.20:443` |
| 对外 hostname 与证书 SAN | `https://auth.example.com`，SAN 覆盖 `auth.example.com` | 相同公共 URL 和 SAN，可用不同证书 |
| 数据库 | `db-writer.example.com:5432/keycloak` | 同一可写入口与 schema，不是本地只读副本 |
| Keycloak 服务器 | 3 个 Pod，统一版本 | 3 个 Pod，统一版本 |

1. 在两个集群按[官方推荐的 OLM 方式](../../docs/guides/operator/installation.adoc#L20)安装匹配版本的 Operator，确认都监听 `keycloak` 命名空间且提供 `k8s.keycloak.org/v2beta1` CRD。
2. 准备同步复制数据库与受信的 writer 名称，核对所有 Pod 均可验证其证书并读写同一库，在启用业务流量前验证数据库故障切换。
3. 各站点预置 `keycloak-db-secret`（键 `username`、`password`）、`keycloak-tls-secret`（键 `tls.crt`、`tls.key`）和 `keycloak-db-rootcert`（ConfigMap 键 `db-ca.pem`），不要把生产口令或私钥写入 CR。
4. 确认站点入口能以同一 SNI 独立到达两边的 Router，站内 Pod 网络允许 JGroups 互通；统一的公共 DNS 记录稍后指向全局 LB，不直接指向某个站点。

### 7.2 同一份 CR 渲染两次

保存为 `keycloak-v2.yaml.in`，替换示例域名和数据库地址，`${KC_CLUSTER}` 由下方部署命令分别渲染。
示例沿用 Operator 默认服务器镜像并显式关闭优化启动，以便构建期特性生效；自定义优化镜像须[构建时启用 Stateless](../../docs/guides/high-availability/multi-cluster-v2/migrate-from-v1-to-v2.adoc#L144)、健康检查和指标，再设置 `startOptimized: true`。

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: keycloak
  namespace: keycloak
spec:
  instances: 3
  startOptimized: false
  hostname:
    hostname: https://auth.example.com
  http:
    tlsSecret: keycloak-tls-secret
  ingress:
    enabled: true
    className: openshift-default
    annotations:
      haproxy.router.openshift.io/balance: roundrobin
      haproxy.router.openshift.io/disable_cookies: 'true'
  features:
    enabled:
      - stateless
  additionalOptions:
    - name: cache-embedded-cluster-name
      value: "${KC_CLUSTER}"
    - name: metrics-enabled
      value: 'true'
    - name: db-tls-mode
      value: verify-server
  db:
    vendor: postgres
    url: jdbc:postgresql://db-writer.example.com:5432/keycloak
    poolInitialSize: 30
    poolMinSize: 30
    poolMaxSize: 30
    usernameSecret:
      name: keycloak-db-secret
      key: username
    passwordSecret:
      name: keycloak-db-secret
      key: password
  truststores:
    db:
      configMap:
        name: keycloak-db-rootcert
  resources:
    requests:
      cpu: '2'
      memory: 1250M
    limits:
      cpu: '6'
      memory: 2250M
```

- `http.tlsSecret` 配置 Pod 使用的证书，不给 `ingress.tlsSecret` 赋值，按 [OpenShift 透传条件](../../docs/guides/operator/basic-deployment.adoc#L256)由 Pod 终止 TLS；启用 HTTP/2 的透传 Route 还要注意该指南中的通配符证书限制。
- `spec.instances: 3`、连接池和资源值是示例起点，不是最低要求；与 [07 的两副本示意](07-deployment.md)不同，这里六个 Pod 的连接池上限合计为 `6 × 30 = 180`，还要预留运维与扩容空间。
- 默认[拓扑分散约束](../../operator/src/main/java/org/keycloak/operator/controllers/KeycloakDeploymentDependentResource.java#L439)使用 `ScheduleAnyway`，应实际检查 Pod 是否分散到不同工作节点，不能仅从副本数推断可用性。
- Operator 的[发行配置默认值](../../operator/src/main/java/org/keycloak/operator/Constants.java#L60)包含 `health-enabled=true` 和 `cache=ispn`；`stateless` 是另一个独立开关，不能替换为 `cache=local`。

以下命令使用 Bash、`envsubst` 和 `kubectl`，先在两个目标集群做服务端预检，再逐站点部署并等待就绪。
首次初始化共享数据库时先完成 A 的启动，再部署 B，避免把多个站点同时初始化作为启动前提。

```bash
set -euo pipefail
for site in a b; do
  KC_CLUSTER="iam-$site" envsubst '${KC_CLUSTER}' \
    < keycloak-v2.yaml.in > "keycloak-$site.yaml"
  kubectl --context "ocp-$site" -n keycloak apply --dry-run=server -f "keycloak-$site.yaml"
done

for site in a b; do
  kc=(kubectl --context "ocp-$site" -n keycloak)
  "${kc[@]}" apply -f "keycloak-$site.yaml"
  "${kc[@]}" wait --timeout=10m --for=condition=Ready keycloaks.k8s.keycloak.org/keycloak
  "${kc[@]}" wait --timeout=10m --for=condition=RollingUpdate=False keycloaks.k8s.keycloak.org/keycloak
  "${kc[@]}" rollout status statefulset/keycloak --timeout=10m
done
```

就绪条件参考[官方验证片段](../../docs/guides/high-availability/partials/building-blocks/verifying-deployment.adoc#L8)，超时和分批顺序是本文的部署示例。
不要直接把整个生成文件应用到生产环境：它还包含基准测试专用资源、示例凭据与调试端口，官方指南只引用其中带标签的部分。

### 7.3 配置外部 LB 的监听、选路与探测

| 项目 | 本例配置 | 需要验证的实际行为 |
| --- | --- | --- |
| 公共入口 | DNS `auth.example.com` → 全局 LB，监听 TCP 443 | 客户端始终验证同一主机名，不能在登录中途跳到站点私有域名 |
| 站点后端 | A=`192.0.2.10:443`、B=`192.0.2.20:443`，TLS 透传 | 两个地址分别指向本地 Router 的可达入口，不把 `ClusterIP` 或 `keycloak-discovery` 当跨站地址 |
| 分流 | 健康时双活，可先设等权，不按来源 IP 固定站点 | 等权不保证每分钟请求数各占一半，连接复用与平台路由策略会影响比例 |
| 主动探测 | 分别连接 A、B，HTTPS `GET /lb-check`，SNI 与 Host 为 `auth.example.com`，校验证书并只接受 `200` | 探测器另建 TLS 连接，不能只测 TCP 握手、Router 自身存活或公共域名 |
| 摘流与回切 | 示例：每 5 秒探测，连续失败 3 次摘流、连续成功 2 次后小流量恢复 | 这些是演练值而非官方固定参数，需与端点传播、连接排空、单站容量一起验证 |

### 7.4 用 HAProxy 实现外层 LB 的示例

下面是**本文按 V2 站点探测要求编写的适配示例**，不是官方指定的 LB 产品或可直接套用的 AWS 配置。
它与站内 OpenShift Router 是两层独立的代理，生产中外层也要有冗余实例和高可用入口，不能让单个 HAProxy 进程成为新的故障点。
[仓库 HAProxy 示例](../../docs/guides/server/haproxy-passthrough.adoc#L42)直连 Keycloak 节点，探测 `9000/health/ready`；这里的后端是两个站点 VIP，故探测改为主端口的 `/lb-check`，也不向 Router 擅自添加 PROXY protocol 头。

```haproxy
defaults
    mode tcp
    timeout connect 3s
    timeout client 60s
    timeout server 60s
    timeout check 3s

frontend keycloak_public
    bind :443
    default_backend keycloak_sites

backend keycloak_sites
    balance roundrobin
    option httpchk
    http-check send meth GET uri /lb-check ver HTTP/1.1 hdr Host auth.example.com
    http-check expect status 200
    default-server inter 5s fall 3 rise 2 check-ssl check-sni auth.example.com verify required verifyhost auth.example.com ca-file /etc/haproxy/identity-ca.pem
    server site_a 192.0.2.10:443 check
    server site_b 192.0.2.20:443 check
```

- **业务连接**：`bind` 和 `server` 行都不启用 `ssl`，外层只转发客户端原有的 TLS 流，避免终止 TLS 或给已经加密的流量再套一层 TLS。
- **探测连接**：`check-ssl` 只对健康检查启用 TLS，`check-sni` 让站内 Router 匹配身份域名，`Host` 用于 HTTP 请求，`verifyhost` 与 `ca-file` 校验目标证书及信任链。
- **信任材料**：`identity-ca.pem` 是签发两站点身份服务证书的可信 CA 集合，不是 Keycloak 访问数据库用的 `db-ca.pem`。
- **生效前**：替换示例地址、域名及 CA 路径，执行 `haproxy -c -f /etc/haproxy/haproxy.cfg`，再分别验证两个真实后端；`rise 2` 只表示两次成功后重新加入，若要渐进放量还需单独控制权重。

### 7.5 AWS 适配时要确认探测的实际发起方

在官方测试组合里使用 Global Accelerator 时，若其端点是 NLB 或 ALB，按 [AWS 健康检查规则](https://docs.aws.amazon.com/global-accelerator/latest/dg/about-endpoint-groups-health-check-options.html)应在 Elastic Load Balancing 层配置目标组健康检查，不能只改 Accelerator 端点组的路径参数。
若实际探测器不能为 SNI 路由指定所需名称，或目标组只检查 Router 进程，需另设能定向检查该站点 Keycloak 的探测路径并使结果参与选路；不要假设默认健康信号已经覆盖 `/lb-check`。
仓库另有[旧版 AWS NLB 直连示例](../../docs/guides/high-availability/multi-cluster/deploy-aws-accelerator-loadbalancer.adoc#L296)，其中关闭默认 Ingress，不能把它与本文经过 Router 的蓝图串成同一条路径。

<a id="verify-path"></a>

## 8. 按实际流量路径验收

### 8.1 站点内部：核对 Service、端点与 Pod

```bash
for site in a b; do
  kc=(kubectl --context "ocp-$site" -n keycloak)
  "${kc[@]}" get ingress/keycloak-ingress service/keycloak-service service/keycloak-discovery
  "${kc[@]}" get routes.route.openshift.io
  "${kc[@]}" get pods -l app.kubernetes.io/instance=keycloak -o wide
  "${kc[@]}" get endpointslices.discovery.k8s.io \
    -l kubernetes.io/service-name=keycloak-service -o json \
    | jq -r '.items[].endpoints[] | [.targetRef.name, .addresses[0], .conditions.ready] | @tsv'
done
```

在本例的稳定状态下，每个站点应有三个就绪后端，将地址与 Pod IP 对照，确认没有把 `keycloak-discovery` 的未就绪地址当成业务后端。
若入口与证书有问题，先看 `Ingress` 的 host、Route 的 `passthrough` 和后端 `https` 端口，再核对 Pod 证书与就绪探针。

### 8.2 从站点入口到全局入口

在能够直连两个站点 VIP 和全局入口的受信网络上执行，`acme` Realm 应已创建，客户端已信任站点证书链。
前两次检查用 `--resolve` 固定站点但保留 Host、SNI 与 TLS 证书校验，第三次不覆盖 DNS，走真实全局入口。

```bash
set -euo pipefail
host=auth.example.com
for target in 192.0.2.10 192.0.2.20 global; do
  opts=(-sS --max-time 10 --noproxy "$host")
  if [[ "$target" != global ]]; then opts+=(--resolve "$host:443:$target"); fi
  echo "Checking $target"
  status=$(curl "${opts[@]}" -o /dev/null -w '%{http_code}' "https://$host/lb-check")
  test "$status" = 200
  curl -f "${opts[@]}" "https://$host/realms/acme/.well-known/openid-configuration" \
    | jq -e --arg issuer "https://$host/realms/acme" \
      '.issuer == $issuer and .authorization_endpoint == ($issuer + "/protocol/openid-connect/auth") and .token_endpoint == ($issuer + "/protocol/openid-connect/token")'
done
```

一次全局 `200` 只能证明某条路径可用，不能证明两站都收到流量。
应结合外部 LB 后端健康记录、两个站点的 Router 连接计数与 Pod 端请求指标，按时间窗口对照；透传层看不到 HTTP 路径，不要记录授权码、Cookie 或令牌来做关联。

### 8.3 最后验证业务连续性

| 隔离环境中的操作 | 应看到的证据 |
| --- | --- |
| 建立多条新连接，再分别定向访问 A、B | 公共 issuer 和回调一致，外部 LB 记录两站均有成功连接，两个站点能各自独立服务 |
| 让 A2 不再就绪，保留 A1、A3 | EndpointSlice 对应条件变化，后续新连接不再送 A2，A 的 `/lb-check` 仍可成功 |
| 在 A 打开登录页后让 A 整站退出选路，再继续登录 | 新连接选 B，已提交且仍有效的进度可以恢复，应用后端可通过同一公共端点换码 |
| 在 B 预热 Realm，A 更新配置 | B 未直接读取事件表的普通 Pod 也读到新值，单独核对[事件积压与回放](06-invalidation.md) |
| 恢复 A 并逐步放量 | 探测达标、issuer 未变化、配置与会话可回读，B 能独立承载故障期间的峰值 |

Operator 层可对照 [Ingress 注解与 TLS](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/IngressLogicTest.java#L165)、[hostname 提取](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/IngressLogicTest.java#L243)、[Pod 默认探针与拓扑](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/PodTemplateTest.java#L517)和[网络策略](../../operator/src/test/java/org/keycloak/operator/testsuite/unit/NetworkPolicyLogicTest.java#L97)的测试。
这些测试不覆盖实际云 LB、跨站请求与数据库故障，完整演练见 [08｜验证计划](08-verification.md)，迁移和故障排查见 [07｜部署与运维](07-deployment.md)。

### 8.4 本次验证到哪一层

| 验证范围 | 方法与结果 | 未验证的部分 |
| --- | --- | --- |
| Operator | `./mvnw -Poperator -pl :keycloak-operator -am verify -Dtest=IngressLogicTest,PodTemplateTest,NetworkPolicyLogicTest -Dsurefire.failIfNoSpecifiedTests=false`，共 64 个用例，63 通过、1 跳过 | 同名的集成测试类也被选中，[testPodTemplateIsMerged()](../../operator/src/test/java/org/keycloak/operator/testsuite/integration/PodTemplateTest.java#L68) 因环境前提未满足跳过 |
| CR 模板 | 分别渲染 `iam-a` 和 `iam-b`，两份 `spec` 均通过本次构建生成的 `v2beta1` OpenAPI 结构校验，差异只有集群名 | 离线校验不会检查真实集群的准入策略、Secret、证书链和路由可达性，仍需运行第 7 节的服务端预检 |
| 外层 LB | HAProxy 3.2.31 配置检查通过，本地两个 HTTPS 模拟后端分别核对 SNI、Host 和 `/lb-check`，保持示例中的 `inter 5s fall 3 rise 2` | 只替换本地监听与后端地址、端口和 CA 路径，未连接实际 OpenShift Router、Keycloak 或数据库 |

在 LB 实验中，每次观察均新建六条 TLS 连接，正常时命中顺序为 `ABABAB`。
让 A 仅对 `/lb-check` 返回 `503`，其余请求仍可成功，连续三次检查失败后新连接为 `BBBBBB`；A 连续两次恢复 `200` 后为 `BABABA`。
这验证了示例按站点健康状态摘流和恢复，而不是依靠业务连接报错后重试，不能据此推算真实站点切换时长。
