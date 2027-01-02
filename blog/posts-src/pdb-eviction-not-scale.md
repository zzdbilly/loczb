---
title: "PDB 只拦驱逐，不拦缩容"
description: "PodDisruptionBudget 只约束经由 Eviction API 的驱逐；kubectl scale、kubectl delete pod、滚动更新都绕开它。用一把「走不走 Eviction API」的尺子量完九个常见动作，再谈怎么防缩容。"
date: 2027-01-02 16:42:26
category: DevOps
tags: ["Kubernetes", "PodDisruptionBudget", "集群运维"]
read_time: 13
slug: pdb-eviction-not-scale
---

## 先造一把尺子：这个动作走不走 Eviction API

这篇写给两类人：给无状态服务配过 `PodDisruptionBudget`（下面简称 PDB）的人，和在值班时被 `kubectl drain` 卡住过的人。读之前你需要知道 Pod、Deployment、ReplicaSet 的基本关系，最好手边有一个能跑 `kubectl` 的集群；没有也不影响理解，文中的命令和输出都是示例，机制部分以官方文档原文为准。PDB 自 Kubernetes v1.21 起是稳定特性。

### 尺子只有一格刻度

判断一个动作会不会被 PDB 拦住，不需要先想「它算不算中断」，要问的只有一个问题：**这个动作有没有向 `pods/<name>/eviction` 子资源 POST 一个 `Eviction` 对象？**

官方 API-initiated Eviction 页对这套机制的定义是：通过 Eviction API 往 `pods/<name>/eviction` 子资源 POST 一个 `Eviction` 对象，从而触发 Pod 的优雅终止。文档还给了一句很好用的类比：

> Using the API to evict a Pod is like performing a policy-controlled `DELETE` operation on the Pod.

关键词是 policy-controlled。PDB 的检查就挂在这层策略上；一旦请求走的不是 `Eviction` 子资源，这层策略根本不会被执行。

### 官方原文把范围说死了

configure-pdb 任务的 Note 只有一句，主语和谓语都很明确：

> A PodDisruptionBudget only applies to API-initiated eviction, where it can allow or deny the eviction of a Pod based on how many Pods are healthy.

Disruptions 概念页的 Caution 则从反面点名了绕过的动作：

> Not all voluntary disruptions are constrained by Pod Disruption Budgets. For example, deleting deployments or pods bypasses Pod Disruption Budgets.

两句话加起来就是这把尺子的全部依据：PDB 管的是「谁在通过 Eviction API 请求中断」，不管「谁在改工作负载的副本数」。

### 一次驱逐请求长什么样

Eviction 对象本身很小，只有 `apiVersion`、`kind` 和 `metadata`：

```json
{
  "apiVersion": "policy/v1",
  "kind": "Eviction",
  "metadata": {
    "name": "web-7d9c8b6f5-abcde",
    "namespace": "prod"
  }
}
```

用 curl 直接调 API server 时，就是对子资源发 POST，地址里的 `pods/<name>/eviction` 就是尺子的刻度：

```bash
# 示例：直接向 Eviction 子资源提交驱逐请求
curl -sS -o /dev/null -w '%{http_code}\n' \
  -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $TOKEN" \
  -d @eviction.json \
  "https://api.example.com:6443/api/v1/namespaces/prod/pods/web-7d9c8b6f5-abcde/eviction"
```

返回 `200` 说明放行，`429` 说明预算不允许，`500` 说明配置有错——这三个码后面单独展开。

### 尺子量的是预算，不是意图

PDB 用 `.spec.selector` 选中一组 Pod，用 `.spec.minAvailable` 或 `.spec.maxUnavailable` 二选一描述能同时少几个。`maxUnavailable` 只能用于「同一控制器管理的 Pod」，因为「应有副本数」取自管理这些 Pod 的工作负载的 `.spec.replicas`，控制面通过 Pod 的 `.metadata.ownerReferences` 找到这个负载。

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
  namespace: prod
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: web
```

官方举的例子是：一个 `.spec.replicas: 5` 的 Deployment，如果 PDB 允许同时缺 4 个，Eviction API 就一次只放一个。注意「应有副本数」这个前提：它取自 `spec.replicas`，不是取自你心里的预期。副本数被改小之后，预算基数会跟着变小。

## 九个常见动作，逐个上尺子

下面每个动作只回答三件事：走不走 Eviction API、PDB 拦不拦、被拦时会看到什么。集群里的命令都是示例写法，节点名、命名空间、镜像名都是占位。

### 动作一：kubectl drain —— 走 Eviction API，拦

`kubectl drain` 的官方说明是「evicts the pods if the API server supports ... eviction. Otherwise, it will use normal DELETE to delete the pods」。支持 eviction 时，它对节点上每个 Pod 提交驱逐请求；请求可能被暂时拒绝，工具会周期性重试所有失败的请求，直到节点上的 Pod 全部终止，或者到达可配置的超时。

```bash
kubectl drain node-1 --ignore-daemonsets --delete-emptydir-data --timeout=120s
# 示例输出（节选）：
# error: unable to drain node "node-1" due to error: cannot evict pod as it would violate
# the pod disruption budget: node-1, continuing command...
# There are pending nodes to be drained: node-1
```

`--timeout` 在参考页里的默认值是 0，表示无限等待，所以「卡住」的默认形态不是报错退出，而是一直等下去。另外那句 synopsis 值得记住：如果 API server 不支持 eviction，drain 会退回普通 DELETE——在很老的集群上，drain 本身就不受 PDB 约束。

### 动作二：为缩容而 drain 节点 —— 走 Eviction API，拦

官方 Disruptions 页把「Draining a node from a cluster to scale the cluster down」列在集群管理员的自愿中断里，并在 PDB 一节给出要求：集群管理方和托管商应当使用尊重 PDB 的工具，调用 Eviction API，而不是直接删除 Pod 或 Deployment。

所以节点缩容会不会被 PDB 拦，取决于缩容器发出去的是驱逐还是删除。文档给的是行为要求，不是实现保证：cluster autoscaler、Karpenter 或云厂商的节点池缩容，各自是否走 Eviction API，要拿审计日志去量（最后一节给了查法），别默认它一定守规矩。

### 动作三：kubectl delete pod —— 直接 DELETE，不拦

```bash
kubectl delete pod web-7d9c8b6f5-abcde -n prod
```

这是一次普通的 DELETE 请求。文档点名「directly deleting a pod」是应用方自愿中断的一种，同时在 Caution 里明确它绕过 PDB。返回成功之后 Pod 进入 Terminating，副本控制器随后补一个新 Pod；整个过程没有任何代码去读 PDB。

### 动作四：kubectl scale 缩到 0 —— 改副本数，不拦

```bash
kubectl scale deployment web --replicas=0 -n prod
```

或者直接 patch：

```bash
kubectl patch deployment web -n prod \
  -p '{"spec":{"replicas":0}}'
```

这条路径改的是 Deployment 的 `.spec.replicas`。ReplicaSet 控制器发现「应有 0 个、实际 N 个」，就按自己的删除循环把多余的 Pod 删掉。它和 Eviction API 没有任何交集：没有 `Eviction` 对象，没有准入检查，也没有对 PDB 状态的读取。

更值得注意的是，同一个 `spec.replicas` 正是 PDB 计算「应有副本数」的来源。副本被缩到 0 之后，预算基数也归零；就算你事后对残留的 Pod 走 Eviction API，也不再是原来那个「至少留几个」的算术。

### 动作五：kubectl delete deployment —— 删控制器，不拦

```bash
kubectl delete deployment web -n prod
```

Disruptions 页把「deleting the deployment or other controller that manages the pod」列为应用方自愿中断的第一条，Caution 里的「deleting deployments」也说的是它。Deployment 被删后，它名下的 ReplicaSet 和 Pod 由垃圾回收按 ownerReferences 级联清理，这条清理链同样不经过 Eviction API。

### 动作六：rollout restart 与改 Pod 模板 —— 不拦，但会计入预算

```bash
kubectl rollout restart deployment/web -n prod
kubectl rollout status deployment/web -n prod
```

滚动更新属于典型的重建式发布。官方原文把这两件事分开说：

> Pods which are deleted or unavailable due to a rolling upgrade to an application do count against the disruption budget, but workload resources (such as Deployment and StatefulSet) are not limited by PDBs when doing rolling upgrades.

翻译成尺子的语言：滚动更新本身**不经过** Eviction API 的预算检查，不会因为 PDB 而被拒绝；但它删掉或变得不可用的 Pod **会计入** budget。由此有一个容易被忽略的连锁反应——滚动更新正在消耗预算的时候，同一组 Pod 上的一次 drain 可能因为 `disruptionsAllowed` 已经是 0 而被拒。发布窗口和节点维护窗口叠在一起，卡的就是后者。

### 动作七：kubectl drain --disable-eviction —— 退回 DELETE，不拦

`kubectl drain` 参考页对这个 flag 的说明是：

> Force drain to use delete, even if eviction is supported. This will bypass checking PodDisruptionBudgets, use with caution.

```bash
# 示例：这个写法会把 drain 从「驱逐」降级成「删除」
kubectl drain node-1 --disable-eviction --ignore-daemonsets --force
```

这是一个布尔 flag，也可以写成 `--disable-eviction=true`。它存在的意义正是给「明知 PDB 会卡住、就是要强拆」留一个开关——同时也说明 PDB 的约束力完全取决于调用方愿不愿意走 Eviction API。

### 动作八：HPA 缩容 —— 改副本数，不走

HPA 调整的是目标工作负载的副本数：负载降下来，它把 `spec.replicas` 往下调，多出来的 Pod 由工作负载控制器删除。这条链路和动作四相同——改的是期望状态，不是对某个 Pod 提交驱逐请求。

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
  namespace: prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

`minReplicas` 限住的是 HPA 自己不会缩到 2 以下；它拦不住 `kubectl scale --replicas=0`，也拦不住 `delete deployment`。

### 动作九：节点故障与 node-pressure eviction —— 非自愿，拦不住但会计数

硬件故障、宿主机消失、内核 panic、节点因网络分区从集群里掉出去、节点资源不足触发 kubelet 驱逐，这些在文档里属于非自愿中断。原文对它们和 PDB 的关系是一句话：

> Involuntary disruptions cannot be prevented by PDBs; however they do count against the budget.

节点压力驱逐由 kubelet 执行，不是 Eviction API 的调用方；它在 Pod 上留下的线索是 `DisruptionTarget` 条件，`reason` 会是 `TerminationByKubelet`（节点压力驱逐、优雅关机或系统关键 Pod 抢占）。这类中断会让 `currentHealthy` 下降，从而吃掉后面的驱逐预算。

### 九把尺子的读数合成一张表

| 动作 | 经过 Eviction API | PDB 是否拦截 | 备注 |
|:-----|:----------------:|:------------:|:-----|
| `kubectl drain` | 是 | 拦 | 被拒返回 429，drain 周期重试 |
| 缩容触发的节点 drain | 看实现 | 走 Eviction 则拦 | 官方要求用尊重 PDB 的工具 |
| `kubectl delete pod` | 否 | 不拦 | 普通 DELETE |
| `kubectl scale --replicas=0` | 否 | 不拦 | 改 `spec.replicas`，控制器删 Pod |
| `kubectl delete deployment` | 否 | 不拦 | 级联回收 |
| 滚动更新 / `rollout restart` | 否 | 不拦 | 被删 Pod 计入 budget |
| `drain --disable-eviction` | 否 | 不拦 | 显式绕过开关 |
| HPA 缩容 | 否 | 不拦 | 同样改副本数 |
| 节点故障 / 压力驱逐 | 否 | 拦不住 | 计入 budget |

## 尺子背后：为什么删 Pod 不经过 PDB

### Eviction 是挂上策略的 DELETE

API-initiated Eviction 页写得很直接：用 API 驱逐 Pod 类似执行一次「policy-controlled DELETE」。策略控制体现在 API server 对 eviction 子资源请求做的准入检查上——它先算预算，决定 `200`、`429` 还是 `500`；放行后，后续流程才和 DELETE 一样：写 deletionTimestamp、kubelet 优雅终止、从 EndpointSlice 摘除、宽限期到期后强制终止、最后删掉 Pod 资源。

正常的 DELETE 请求不经过 eviction 子资源，也就不经过这段预算计算。PDB 在这里不是 admission webhook，它只是让 API server 在处理 eviction 时读取的一份状态。

### 控制器收敛期望状态时不会读 PDB

ReplicaSet 的职责是把实际副本数收敛到 `spec.replicas`。`kubectl scale` 把期望值改成 0 之后，控制器认为目标已经变了，它做的事就是删 Pod，没有理由去咨询一份描述「自愿中断能容忍多少」的对象。PDB 约束的动作类型是中断，不是伸缩。

### PDB 是两个角色之间的接口

Disruptions 页把 PDB 放在「Separating Cluster Owner and Application Owner Roles」一节里讲：集群管理方和应用方互相不了解对方细节，PDB 提供两者之间的接口——应用方声明能容忍同时少几个，集群管理方的工具在动手时遵守这个声明。

这套安排成立的前提是工具真的调用 Eviction API。文档对集群管理方用的措辞是「should use tools which respect PodDisruptionBudgets」，是一种约定；写成 YAML 的 PDB 不会给 `scale`、`delete` 增加任何一道路障。

## 被拒的时候，API server 回什么

### 200：放行

返回 `200 OK` 表示驱逐被允许，API server 会像处理 DELETE 一样删除 Pod。如果目标 Pod 不属于任何带 PDB 的工作负载，API server 总是返回 `200`：

> If the Pod you want to evict isn't part of a workload that has a PodDisruptionBudget, the API server always returns `200 OK` and allows the eviction.

### 429：预算不允许，或者被限流

`429 Too Many Requests` 的第一含义是「按当前 PDB 配置，此刻不允许驱逐」，可以稍后重试。文档同时提醒：API 限流也会返回 `429`。所以看到 429 先分清是预算不够还是请求太密，再看 `kubectl get pdb` 的 `disruptionsAllowed`。

### 500：多半是配置错误

`500 Internal Server Error` 表示驱逐不允许，原因不是预算，而是配置有错。文档举的例子是多个 PDB 指向同一个 Pod；configure-pdb 的 Caution 同样说明，一个 Pod 匹配多个 PDB 时 eviction API 会拒绝驱逐。

```bash
# 示例：把返回码和响应体一起打出来，便于区分 429 与 500
curl -sS -w '\nHTTP %{http_code}\n' \
  -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $TOKEN" \
  -d @eviction.json \
  "https://api.example.com:6443/api/v1/namespaces/prod/pods/web-7d9c8b6f5-abcde/eviction"
```

## 卡住之前，先看 PDB 的四个状态数

### desiredHealthy 与 currentHealthy

`status.currentHealthy` 数的是被选中的 Pod 里 `Ready` 条件为 `True` 的数量；`status.desiredHealthy` 是根据 `minAvailable` / `maxUnavailable` 和应有副本数算出的下限。健康判定的定义在 configure-pdb 的「Healthiness of a Pod」一节：`.status.conditions` 里 `type="Ready"` 且 `status="True"`。

### observedGeneration 与 expectedPods

`status.expectedPods` 是控制器看到的应有 Pod 总数，`status.observedGeneration` 是它已经处理到的 spec 代数。刚改过 PDB 或刚缩容完，`observedGeneration` 可能落后于 `metadata.generation`，这时读数还是上一轮的。

### disruptionsAllowed 为 0 的常见情形

- `currentHealthy` 还没到 `desiredHealthy`：新 Pod 还在启动、探针还没过。
- 配置本身就要求零驱逐：`maxUnavailable: 0`，或 `minAvailable: 100%` 或等于副本数。
- 滚动更新刚刚删过 Pod，预算被计入消耗。
- PDB 的选择器没选中任何 Pod，`expectedPods` 与实际不符。

### maxUnavailable=0：drain 永远完不成

原文说得很不客气：把 `maxUnavailable` 设为 `0`/`0%`，或把 `minAvailable` 设为 `100%`/副本数，就是在要求零自愿驱逐；此时无法成功 drain 运行着这些 Pod 的节点，「drain never completes」，而且这是 PDB 语义允许的结果。

文档也给了它的正当用法：单实例有状态应用可以把 `maxUnavailable: 0` 当成「动它之前先找应用方」的信号，等运维确认可以停机时，应用方删掉 PDB 表示准备好了，之后再重建。

```bash
# 示例：读状态四个数与代数
kubectl get pdb web-pdb -n prod -o yaml
# status:
#   currentHealthy: 3
#   desiredHealthy: 2
#   disruptionsAllowed: 1
#   expectedPods: 3
#   observedGeneration: 1
```

## 不健康的 Pod 该怎么处理

### 默认 IfHealthyBudget：CrashLoopBackOff 会拖住 drain

不写 `unhealthyPodEvictionPolicy` 时默认是 `IfHealthyBudget`：处于 Running 但还没健康的 Pod，只有在 `currentHealthy >= desiredHealthy` 时才可被驱逐。文档点名了后果——带 PDB 的应用如果卡在 `CrashLoopBackOff`，或者一直不上报 `Ready`，drain 会被它挡住。这也解释了为什么「明明还有健康副本，drain 就是不动」。

### AlwaysAllow：不健康 Pod 不看预算

`AlwaysAllow` 把 Running 但未健康的 Pod 直接视为已中断，不受预算条件限制。官方在 PDB 一节建议给 PDB 设 `AlwaysAllow`，以便节点 drain 时能驱逐行为异常的 Pod。

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
  namespace: prod
spec:
  maxUnavailable: 1
  unhealthyPodEvictionPolicy: AlwaysAllow
  selector:
    matchLabels:
      app: web
```

### Pending / Succeeded / Failed 总是可驱逐

文档的 Note 写的是：处于 `Pending`、`Succeeded` 或 `Failed` 阶段的 Pod 始终会被考虑驱逐。所以「Pending 卡住导致 drain 不走」不是 PDB 造成的，得从调度或资源配额上找原因。

## 真想拦住缩容，得换有强制力的位置

### RBAC：把 scale 和 delete 从角色里拿掉

最直接的一道门是权限。下面这个 Role 只读 Pod 和 Deployment，既没有 `pods` 的 `delete`，也没有 `deployments/scale` 的 `update`/`patch`：

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: app-operator-readonly
  namespace: prod
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch"]
```

用 `kubectl auth can-i` 可以验证：

```bash
kubectl auth can-i update deployments/scale -n prod
kubectl auth can-i delete pods -n prod
```

RBAC 是白名单，它挡不住绑定到 `cluster-admin` 的账号。这条门拦的是「有常驻操作权限的人和工具」，对拿了管理员凭据的人无效。

### 准入策略：在写入前守住 replicas 下限

要拦住「把 replicas 改小」这个写入动作本身，得用准入控制。原生方案是 `ValidatingAdmissionPolicy`，规则用 CEL 写：

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: deployment-min-replicas
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: ["apps"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["deployments", "deployments/scale"]
  validations:
    - expression: "!has(object.spec.replicas) || object.spec.replicas >= 2"
      message: "关键服务的 replicas 不能低于 2"
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: deployment-min-replicas-binding
spec:
  policyName: deployment-min-replicas
  validationActions: ["Deny"]
```

规则里把 `deployments` 和 `deployments/scale` 都列进去：`kubectl scale` 改的是 Deployment 的 `spec.replicas`，HPA 这类走 scale 子资源的写入也不该漏掉，两种请求的对象里都有 `spec.replicas`。落地前先查存量：低于 2 的 Deployment 连 `kubectl apply` 都会被拒，通常要按命名空间或标签加豁免。Kyverno、OPA Gatekeeper 也能做同一件事，区别在策略语言和部署形态，机制都是把写入拦在 apiserver 之前。

### HPA 的 minReplicas 只约束 HPA 自己

`minReplicas` 是扩缩容算法里的下限，它保证自动缩容不会低于这个数。手动 `kubectl scale` 绕过它，删除 Deployment 更不用说。把它当成防御措施会漏掉最常见的那条路。

### 把 PDB 的定位说清

PDB 是一份写给「走 Eviction API 的集群管理工具」的约定，不是安全边界。它能做的是：在工具守规矩的前提下，保住应用方声明的健康下限；它不能做的是：限制一个有权改副本数的人。把防缩容的期望放在 PDB 上，等于把门禁装在一条没人必须经过的路上。

## PDB 管不到的边界

### 不保证可用性

configure-pdb 的 Note 把边界写得很清楚：预算并不能真正保证指定数量或比例的 Pod 一直在线，例如承载 Pod 的节点恰好在这个集合已经处于最小规模时故障，可用数就会跌破预算；预算只能防自愿驱逐，防不了所有不可用原因。

### 没有 scale 子资源的负载只能用整数 minAvailable

对自定义控制器、Operator 或裸 Pod，PDB 有两项限制：只能用 `.spec.minAvailable`，不能用 `.spec.maxUnavailable`；只能用整数，不能用百分比。原因是 Kubernetes 找不到受支持的所有者资源，推不出副本总数「total number of pods」。

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: batch-pdb
  namespace: prod
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: batch-worker
```

### 重叠 PDB 会让驱逐直接被拒

两个 PDB 的选择器同时选中一个 Pod，eviction API 会拒绝该 Pod 的驱逐。文档允许的唯一例外是迁移期间短暂重叠：在其中一个 PDB 不再选中这些 Pod 之前，它们无法通过 eviction API 被驱逐。所以改 PDB 选择器时，重叠窗口会表现成「drain 突然卡住」。

### 百分比取整的两个不同方向

`minAvailable` 为百分比时向上取整：7 个副本、`minAvailable: 50%`，要求 4 个可用。`maxUnavailable` 为百分比时，允许中断的数量也向上取整，文档明确说这样实际中断可能超过你写的百分比。这两个取整方向一紧一松，写百分比之前值得按自己的副本数算一遍。

### 文档里的另一条路：EvictionRequest

官方文档在 Disruptions 和 API-initiated Eviction 两页都有新章节：EvictionRequest API，特性状态是 v1.38 起 alpha、默认关闭，需要开启 `EvictionRequestAPI` 特性门。它把自愿中断变成一个可协调的过程——请求方创建 EvictionRequest，应用的控制器作为响应方决定怎么退出；如果没有响应方终止 Pod，默认响应方再用 API-initiated eviction 处理，而这一步仍然遵守 PDB。它解决的是「单副本应用怎么先起替代再停旧 Pod」这类 PDB 表达不了的需求，不是用来替代 PDB 的。

## 怎么确认自己量对了

### 用审计日志区分 eviction 与 delete

审计日志里，驱逐请求的对象资源是 `pods`，子资源是 `eviction`；直接删除只有 `pods`、没有子资源。这条区别就是尺子在日志里的读数：

```bash
# 示例：从审计日志里挑出 Pod 相关请求，看子资源列
jq -r 'select(.objectRef.resource == "pods")
  | [.verb, (.objectRef.subresource // "-"), .objectRef.namespace, .objectRef.name]
  | @tsv' audit.log
# 期望看到两类行：
# create   eviction   prod   web-7d9c8b6f5-abcde
# delete   -          prod   web-7d9c8b6f5-abcde
```

### 用 kubectl auth can-i 验证权限边界

改完 RBAC 之后，用 `--as` 模拟目标身份逐条验证，而不是只看 YAML：

```bash
kubectl auth can-i update deployments/scale -n prod --as system:serviceaccount:prod:deploy-bot
kubectl auth can-i patch deployments -n prod --as system:serviceaccount:prod:deploy-bot
```

### 用 drain 的 --dry-run 预演请求形态

`kubectl drain` 的 `--dry-run` 支持 `client` 和 `server`：前者只打印将发送的对象，后者提交服务端请求但不持久化。预演能帮你看清请求发往哪里，但它不能代替读 `kubectl get pdb -o yaml` 里的 `disruptionsAllowed`，也不能代替对真实 drain 的 429 观察。

```bash
kubectl drain node-1 --dry-run=client --ignore-daemonsets
```

## 把尺子挂回墙上

回到开头的问题：`kubectl scale deployment --replicas=0` 会不会被 PDB 拦住？答案是不会，因为它改的是副本数，压根没往 `pods/<name>/eviction` 发过请求。PDB 的生效范围只有一条路——经由 Eviction API 的自愿驱逐，而它生效的前提是调用方愿意走那条路。

要防缩容，把力气放在有强制力的位置上：RBAC 收回 `scale` 与 `delete`，准入策略守 `replicas` 下限，HPA 的 `minReplicas` 只当算法参数。PDB 留给它擅长的事——让节点维护、集群缩容这些走 Eviction API 的操作，在不打穿健康下限的前提下有序进行。
