# 07｜Multi-Cluster V2 部署、迁移与故障处置

[专题总览](README.md) · [V2 架构与前提](05-multi-cluster-v2.md) · [事件实现](06-invalidation.md) · [验收步骤](08-verification.md)

以下以两站点各两个节点、同一公共域名、PostgreSQL 可写入口为例。
配置是基于仓库指南的示例，不是已在本环境上线的清单；生产还需按所选数据库和负载均衡方案核实故障隔离及切换行为。

## 1. 部署前先核对四个边界

| 边界 | A 站点 | B 站点 | 约束 |
| --- | --- | --- | --- |
| 公共 URL | `https://auth.example.com` | 同左 | 两站点对 `acme` 发布同一 issuer；不要让客户端分别信任两条站点 URL |
| 数据库 | `db-writer.example.com/keycloak` | 同一逻辑库、相同 schema | 高可用、同步复制、故障后仍连接正确 writer，提交延迟要求见 [05](05-multi-cluster-v2.md) |
| 集群名称 | `iam-a` | `iam-b` | 同集群一致、跨集群不同，不使用默认 `ISPN` |
| 节点标识 | `a1`、`a2` | `b1`、`b2` | 若手动设置则各节点有可区分名称，不把一个固定节点名写到所有副本 |

起步前还要检查时钟同步、同站点 TCP 7800/57800 连通性、数据库证书信任、依赖的 IdP 与目录服务可用性，以及主题和扩展版本是否一致。
按 [官方说明](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-bare-metal.adoc#L46)，Stateless 不再推荐为了会话缓存性能配置粘性会话；验证时应能主动切换节点。

## 2. 裸机或虚拟机

示例假设一个实例一台主机，负载均衡采用 TLS 透传，节点证书覆盖公共主机名，管理接口仅在可信网络可达。
数据库账号和密码通过部署环境中的 `KC_DB_USERNAME`、`KC_DB_PASSWORD` 安全注入，避免放进命令行或仓库。

```bash
# 为两站点构建同一份优化发行物；沿用本部署已有的其他构建选项
bin/kc.sh build --db=postgres --features=stateless \
  --health-enabled=true --metrics-enabled=true
```

```bash
# 以下为 A1，A2 只改节点名；B1、B2 同时改集群名和节点名
export KC_CACHE_EMBEDDED_CLUSTER_NAME=iam-a
export KC_CACHE_EMBEDDED_NODE_NAME=a1

bin/kc.sh start --optimized \
  --cache=ispn \
  --hostname=https://auth.example.com \
  --https-certificate-file=/etc/keycloak/tls/tls.crt \
  --https-certificate-key-file=/etc/keycloak/tls/tls.key \
  --db-url=jdbc:postgresql://db-writer.example.com:5432/keycloak \
  --db-tls-mode=verify-server \
  --truststore-paths=/etc/keycloak/trust/db-ca.pem \
  --db-pool-initial-size=30 --db-pool-min-size=30 --db-pool-max-size=30 \
  --shutdown-delay=10s
```

`30` 来自 [仓库示例](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-bare-metal.adoc#L72)，不是适合所有业务的固定大小。
四个节点的池上限合计是 `4 × 30 = 120`，数据库还要预留管理、监控、扩容以及切换期间重连的容量。
`10s` 仅是示例，按 [优雅关闭要求](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-bare-metal.adoc#L112)至少覆盖负载均衡器的摘流检测时间，并考虑传播和在途请求时间。
若使用代理终止 TLS 或 PROXY protocol，需要按[反向代理指南](../../docs/guides/server/reverseproxy.adoc)配置匹配的受信代理，不能照搬另一个拓扑的转发参数。

## 3. Kubernetes Operator

完整的三副本站点模板、官方八个标注及逐站点上线步骤见 [09｜官方 Multi-Cluster V2 Operator 部署蓝图详解](09-operator-blueprint.md#manifest)。

在两个 Kubernetes 集群分别部署 Operator 和 Keycloak 资源，以下只展示应合并到 `spec` 的关键字段，不是完整可直接提交的 CR。

```yaml
spec:
  instances: 2
  hostname:
    hostname: https://auth.example.com
  features:
    enabled:
      - stateless
  additionalOptions:
    - name: cache-embedded-cluster-name
      value: iam-a
    - name: metrics-enabled
      value: 'true'
    - name: db-tls-mode
      value: verify-server
  db:
    vendor: postgres
    url: jdbc:postgresql://db-writer.example.com:5432/keycloak
    usernameSecret:
      name: keycloak-db-secret
      key: username
    passwordSecret:
      name: keycloak-db-secret
      key: password
  http:
    tlsSecret: keycloak-tls-secret
```

1. 按 [数据库信任材料说明](../../docs/guides/high-availability/multi-cluster-v2/deploy-keycloak-kubernetes.adoc#L39)准备 CA 和 Secret，并补齐[官方生成示例](../../docs/guides/high-availability/examples/generated/keycloak-stateless.yaml#L76)中的 truststores、镜像、资源与探针配置。
2. 同一站点的 Pod 共享 `cache-embedded-cluster-name`，B 站点只在对应位置改成 `iam-b`，不把同组两个 Pod 当成两个独立站点。
3. 使用预优化镜像时在构建阶段启用对应特性，并设置匹配的 `startOptimized`，见 [镜像限制](../../docs/guides/high-availability/multi-cluster-v2/migrate-from-v1-to-v2.adoc#L144)。
4. 校验 Pod 就绪、集群视图、扩容后节点归属和两边 issuer；确认外部入口不会把未就绪实例纳入后端。

## 4. 两层探针不能互换

```mermaid
flowchart LR
    G[全局负载均衡] -->|GET /lb-check| L[站点入口]
    L -->|只选就绪后端| N[节点主端口]
    P[节点探针或站内 LB] -->|GET /health/ready| M[管理端口 默认 9000]
    M --> C[集群状态检查]
    M --> D[数据库连接池检查]
    M --> I[初始化与关闭状态]
```

| 端点 | 谁检查 | 源码判据 |
| --- | --- | --- |
| `GET /health/started`、`GET /health/live` | 容器启动和进程存活探针 | [健康开关](../../docs/guides/observability/health.adoc#L65)，端口打开不代表引导完成，暂时不可服务不应直接等同于进程死亡 |
| `GET /health/ready` | 节点 readiness 与站内负载均衡 | [按支持能力注册集群检查](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/services/health/KeycloakClusterReadyHealthCheckProducer.java#L42)、[读取集群健康](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/services/health/KeycloakClusterReadyHealthCheck.java#L41)、[异步数据库检查](../../quarkus/runtime/src/main/java/org/keycloak/quarkus/runtime/services/health/KeycloakReadyHealthCheck.java#L68) |
| `GET /lb-check` | 外部 LB 通过站点入口访问主服务端口 | [构建条件](../../quarkus/deployment/src/main/java/org/keycloak/quarkus/deployment/KeycloakProcessor.java#L1017)与 [LoadBalancerResource.getStatusForLoadBalancer()](../../services/src/main/java/org/keycloak/services/resources/LoadBalancerResource.java#L66)，任一已安装检查器报告 `isDown()` 则返回 `503 DOWN`，否则 `200 UP` |

**关键边界：** 这份源码中，[内置负载均衡检查工厂注册表](../../model/infinispan/src/main/resources/META-INF/services/org.keycloak.health.LoadBalancerCheckProviderFactory#L1)列的是远程缓存检查，[RemoteLoadBalancerCheckProviderFactory.isSupported()](../../model/infinispan/src/main/java/org/keycloak/connections/infinispan/remote/RemoteLoadBalancerCheckProviderFactory.java#L69) 仅对旧 `multi-site` 模式生效。
在只有 Stateless、没有其他检查扩展时，请求若已经到达 `LoadBalancerResource`，空检查集合的 `anyMatch` 为假，资源本身不会逐次查询数据库来证明站点健康。
因此外部 `/lb-check` 必须与站点入口“只转到 ready 后端、无后端就失败”的策略联测，绕过入口直接打进程无法证明这一点。
数据库检查还需启用 metrics，见 [健康检查项目表](../../docs/guides/observability/health.adoc#L130)；不要把管理端口暴露给公网。

下面的命令从受信网络执行，示例 IP 属于文档地址段，替换为实际节点或站点 VIP，并使用正确的证书信任链。
`--resolve` 保留同一 Host 与 TLS SNI，避免因直接访问内部主机名而得到不同结果。

```bash
# 节点管理接口，示例为继承 HTTPS 的配置
curl -fsS --resolve auth.example.com:9000:192.0.2.11 \
  https://auth.example.com:9000/health/ready | jq '{status,checks}'

# 两个站点分别检查，不经过随机选择站点的全局 LB
for vip in 192.0.2.10 192.0.2.20; do
  curl -fsS --resolve "auth.example.com:443:$vip" https://auth.example.com/lb-check
  curl -fsS --resolve "auth.example.com:443:$vip" \
    https://auth.example.com/realms/acme/.well-known/openid-configuration \
    | jq -e '.issuer == "https://auth.example.com/realms/acme"'
done
```

## 5. 只读观测与故障定位

以下为 PostgreSQL 示例，假设已选择正确的 Keycloak schema；在隔离环境或使用最小权限的观测账号执行。
不要直接改成员表、删除事件行或导出 `EVENT_DATA`、认证笔记与令牌。

```sql
-- last_update 是秒；时间差异常也可能来自数据库和节点时钟偏移
SELECT cluster_name, name, coord, coordinated_by,
       extract(epoch FROM now())::bigint - last_update AS age_s
FROM jgroups_ping
ORDER BY cluster_name, name;

-- created_at 是毫秒；观察等待消费的数量和最老一条的年龄
SELECT sender_cluster, target_cluster, count(*) AS pending,
       now() - to_timestamp(min(created_at) / 1000.0) AS oldest_age
FROM cluster_event
GROUP BY sender_cluster, target_cluster;
```

| 现象 | 先看什么 | 再做什么 |
| --- | --- | --- |
| 每组应有两节点，却各自单独成组 | `cluster_name`、成员新鲜度、启动占位行和 JGroups 视图 | 复查站内绑定、通告地址、7800/57800 和 mTLS，不要只检查数据库连通性 |
| B 长期读取旧值，队列为空 | A 写入时 B 是否有新鲜成员，是否误用同名，是否实际改变了正确 Realm | 查反序列化、过期丢弃和恢复清理日志，逐站点回读；空队列也可能从未投递 |
| 管理写入变慢、B 方向积压 | B 协调者、数据库连接池、轮询任务异常及批量更新速率 | 对照 [事件时间表](06-invalidation.md)，区分提交慢、轮询慢与等待超时 |
| `/lb-check` 正常但登录失败 | 分别检查节点 `/health/ready` 中的数据库和集群项、issuer 与外部身份源 | 确认站点入口只路由就绪节点，模拟最后一个后端退出 |
| 切换数据库后业务部分恢复 | 当前 writer、同步副本是否重新受保护、连接池是否已重连 | 验证跨站登录、换码、刷新、撤销、配置失效和后台任务，不以一次 200 作为恢复完成 |

指标可从[集群规模](../../docs/guides/observability/partials/jgrp_metrics.adoc#L191)和 [缓存统计](../../docs/guides/server/caching.adoc#L479)开始，同时保留数据库提交分位数、连接等待、健康切换和错误率的时间线。

## 6. V1 迁移和 V2 升级不是同一个流程

### 从 V1 切到 V2

1. 按 [迁移前提](../../docs/guides/high-availability/multi-cluster-v2/migrate-from-v1-to-v2.adoc#L74)压测数据库、准备备份、验证恢复步骤与回退镜像，确定维护窗口。
2. 通知用户：已有持久用户会话一般可保留，但进行中的认证、尚未兑换的旧授权码和旧登录失败计数可能丢失，临时锁定会解除，见 [易失状态影响](../../docs/guides/high-availability/multi-cluster-v2/migrate-from-v1-to-v2.adoc#L89)。
3. 摘除所有站点流量并停止旧节点，等待请求结束，不在同一库长期并行运行 V1 和 V2。
4. 用 `stateless` 替换 `multi-site`，移除 `cache-remote-*` 设置，为每个集群命名，调整数据库连接池和信任配置。
5. 先验证单组，再启动另一组，执行 [08 的双站点验收](08-verification.md)并逐步放量；若需回退，先评估新旧数据库兼容性和易失数据缺口。
6. 确认稳定并满足回退保留周期后，再移除外部 Infinispan、复制、专用凭据与监控；数据库故障隔离与监控仍需保留。

### 已在 V2 上升级

[版本升级指南](../../docs/guides/high-availability/multi-cluster-v2/upgrades.adoc#L15)区分补丁与大版本、次版本：兼容补丁优先一个站点一个站点滚动，尽快完成各站更新。
不支持跨站长期混用不同主版本或次版本；计划停机，先停其余站点，在一个站点升级验证，再用相同版本恢复其他站点。
数据库升级按厂商流程执行并复核同步复制和延迟，遇到故障时记录首次错误、探针摘流、可写恢复、用户恢复与冗余恢复五个时间点。
