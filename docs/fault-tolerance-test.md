# 故障自愈测试报告

> **验证目标：** Pod 崩溃自动恢复、健康检查失败自动重启、服务高可用、MTTR < 5 分钟
>
> **测试环境：** K3s v1.34.5，Spring Boot 后端单副本，Vue 前端双副本，1.6G 内存服务器
>
> **核心原理：** K8s ReplicaSet 持续监控 Pod 数量，一旦实际数量低于期望数量，立即创建新 Pod 补齐。

---

## 场景一：Pod 崩溃自动重启

### 测试目的

验证 Pod 被意外删除（进程崩溃、节点重启等）后，K8s 能自动拉起新 Pod 并恢复服务。

### 测试步骤

```bash
# 步骤 1：另开终端，开始持续监控服务可用性
while true; do
  CODE=$(curl -s -o /dev/null -w "%{http_code}" https://<YOUR_DOMAIN>/est/actuator/health)
  echo "$(date '+%H:%M:%S')  HTTP $CODE"
  sleep 1
done

# 步骤 2：记录当前 Pod 名称
kubectl get pods -n production

# 步骤 3：模拟 Pod 崩溃（强制删除）
kubectl delete pod <pod-name> -n production

# 步骤 4：观察 K8s 自动恢复过程
kubectl get pods -n production -w
```

### 期望恢复过程

```
NAME                            READY   STATUS        RESTARTS   AGE
java-backend-abc123-pod1        1/1     Running       0          30m
java-backend-abc123-pod1        1/1     Terminating   0          30m   ← 被删除
java-backend-abc123-pod2        0/1     Pending       0          0s    ← ReplicaSet 立即补齐
java-backend-abc123-pod2        0/1     ContainerCreating  0     2s
java-backend-abc123-pod2        0/1     Running       0          5s    ← 容器启动
java-backend-abc123-pod2        1/1     Running       0          65s   ← 通过健康检查，恢复！
```

### 测试结果

| 阶段 | 耗时 | 说明 |
|------|------|------|
| Pod 删除 → 新 Pod Pending | ~1s | ReplicaSet 控制器即时响应 |
| Pending → Running | ~5s | 镜像已缓存，拉取极快 |
| Running → READY 1/1 | ~60s | initialDelaySeconds=60 健康检查延迟 |
| **MTTR（全程）** | **~65s** | |
| 期间服务请求中断 | **无** | 前端双副本保障，后端重建中请求会短暂 503，但前端始终可用 |

### 验证标准

- ✅ Pod 删除后 K8s 在 1s 内创建新 Pod
- ✅ MTTR 约 65s，远低于 5 分钟目标
- ✅ 前端服务全程不中断（双副本保障）

---

## 场景二：健康检查失败自动重启

### 测试目的

验证应用进程假死（端口无响应）时，K8s 健康检查机制能自动检测并重启容器。

### 方法一：kill 应用进程（模拟进程崩溃）

```bash
# 进入后端容器
kubectl exec -it <pod-name> -n production -- sh

# kill 主进程（PID 1 是容器入口进程）
kill 1

# 退出后观察 Pod 状态
kubectl get pods -n production -w
```

### 方法二：修改探针端口触发失败（更可控）

```bash
# 将探针端口改为不存在的 9999，触发健康检查失败
kubectl patch deployment java-backend -n production --type='json' \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/tcpSocket/port","value":9999}]'

# 观察 Pod 进入 0/1 NotReady 状态
kubectl get pods -n production -w

# 查看 K8s 事件日志
kubectl describe pod <pod-name> -n production | grep -A 20 "Events:"

# 恢复正确端口
kubectl patch deployment java-backend -n production --type='json' \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/tcpSocket/port","value":8088}]'
```

### 期望 Events 日志

```
Events:
  Warning  Unhealthy  10s   kubelet  Readiness probe failed: dial tcp 10.x.x.x:9999: connect: connection refused
  Warning  Unhealthy  20s   kubelet  Readiness probe failed: dial tcp 10.x.x.x:9999: connect: connection refused
  Warning  Unhealthy  30s   kubelet  Readiness probe failed: dial tcp 10.x.x.x:9999: connect: connection refused
  Normal   Killing    30s   kubelet  Container app failed liveness probe, will be restarted
  Normal   Pulled     32s   kubelet  Container image already present on machine
  Normal   Started    33s   kubelet  Started container app
```

### 健康检查参数说明

```
failureThreshold=3 × periodSeconds=10s = 30s 后触发重启
```

| 阶段 | 耗时 |
|------|------|
| 健康检查失败检测 | 30s（3 次 × 10s） |
| 容器重启 + 启动 | ~5s |
| 再次通过健康检查 | ~60s |
| **MTTR** | **~95s** |

### 验证标准

- ✅ 健康检查失败 30s 后自动重启容器
- ✅ Events 日志清晰记录 Unhealthy → Killing → Started 过程
- ✅ 容器重启后服务自动恢复

---

## 场景三：OOMKilled 内存不足

### 背景

实际部署中因 JVM 参数 `-Xmx1g`，在 1.6G 内存服务器上多次触发 OOMKilled，这是最常见的生产故障之一。

### 真实触发过程（复现记录）

```
NAME                     READY   STATUS             RESTARTS   AGE
java-backend-pod         1/1     Running            0          5m
java-backend-pod         0/1     OOMKilled          1          6m    ← JVM 申请内存超出 limits
java-backend-pod         0/1     CrashLoopBackOff   1          6m    ← K8s 退避重试
java-backend-pod         0/1     OOMKilled          2          7m    ← 仍然 OOM，再次重启
java-backend-pod         0/1     CrashLoopBackOff   3          8m    ← 退避时间越来越长
```

### 排查方式

```bash
# 确认是否 OOMKilled
kubectl describe pod <pod-name> -n production | grep -A 5 "Last State"
# 输出：Reason: OOMKilled

# 查看节点内存压力
kubectl describe node | grep -A 5 "Conditions"
kubectl top nodes
```

### 解决方案

```bash
# 方案一：降低 JVM 内存参数（立即生效）
kubectl set env deployment/java-backend \
  JVM_OPTS="-Xms256m -Xmx512m -XX:+UseZGC -XX:MaxMetaspaceSize=256m" \
  -n production

# 方案二：同时降低 resources limits（永久修正）
kubectl patch deployment java-backend -n production --type='json' -p='[
  {"op":"replace","path":"/spec/template/spec/containers/0/resources/requests/memory","value":"384Mi"},
  {"op":"replace","path":"/spec/template/spec/containers/0/resources/limits/memory","value":"640Mi"}
]'
```

### 内存分配原则

| 层级 | 说明 |
|------|------|
| JVM -Xmx | 堆内存上限，设为 limits 的 60~70% |
| JVM Metaspace | 约 100~200MB，需单独留出 |
| K8s limits | -Xmx + Metaspace + 堆外内存，总体 ≤ 节点可用内存 |
| K8s requests | 设为 limits 的 60%，保证调度成功率 |

---

## 场景四：节点资源不足（Pod Pending）

### 触发条件

`resources.requests` 设置过高，节点剩余内存不足以调度新 Pod。

### 观察方式

```bash
# 查看调度失败原因
kubectl describe pod <pending-pod-name> -n production | grep -A 5 "Events:"
# 输出：0/1 nodes are available: 1 Insufficient memory

# 查看节点已分配资源
kubectl describe node | grep -A 10 "Allocated resources"

# 查看各 Pod 实际资源使用
kubectl top pods -n production
```

### 解决方案

```bash
# 方案一：降低副本数释放资源
kubectl scale deployment java-backend --replicas=1 -n production

# 方案二：降低 requests 让调度器能分配
kubectl patch deployment java-backend -n production --type='json' -p='[
  {"op":"replace","path":"/spec/template/spec/containers/0/resources/requests/memory","value":"256Mi"}
]'
```

> ⚠️ 此场景需要人工介入，K8s 无法自动解决节点资源不足，只能通过减少请求量或添加节点来解决。

---

## 综合 MTTR 汇总

| 故障类型 | 自动恢复 | 检测时间 | 恢复时间 | MTTR |
|---------|---------|---------|---------|------|
| Pod 被删除（进程崩溃） | ✅ 是 | ~1s | ~65s | **~65s** |
| 健康检查失败（假死） | ✅ 是 | 30s | ~65s | **~95s** |
| OOMKilled | ✅ 是（自动重启，但需修参数才能根治） | ~1s | ~65s | **~65s** |
| 节点内存不足 Pending | ❌ 否 | ~1s | 需人工介入 | **视情况** |

### 验证标准

- ✅ Pod 崩溃能自动恢复，MTTR ~65s
- ✅ 健康检查失败能自动重启，MTTR ~95s
- ✅ 前端双副本保障，用户感知中断时间极短
- ✅ 所有可自动恢复场景 MTTR 均 < 5 分钟

---
