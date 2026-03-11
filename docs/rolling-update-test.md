# 滚动更新与回滚测试

> **验证目标：** 零停机滚动更新、新版本平滑上线、异常版本快速回滚
>
> **测试环境：** K3s v1.34.5，Spring Boot 后端单副本，Vue 前端双副本，域名 <YOUR_DOMAIN>

---

## 一、工作原理

K8s 滚动更新的核心是 `maxUnavailable` 和 `maxSurge` 两个参数：

```
初始状态：  [旧Pod-1 ✅]
                │
                │ 触发更新
                ▼
创建新 Pod：  [旧Pod-1 ✅]  [新Pod-1 🔄 启动中]      ← maxSurge=1，允许多1个
                │
                │ 新 Pod 通过健康检查
                ▼
终止旧 Pod：  [旧Pod-1 🔴 终止]  [新Pod-1 ✅]         ← maxUnavailable=0，始终有实例
                │
                │ 更新完成
                ▼
最终状态：  [新Pod-1 ✅]
```

本项目 deployment 配置：

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0   # 更新期间保持所有副本可用（零停机关键）
    maxSurge: 1         # 最多额外创建 1 个新 Pod
```

---

## 二、更新前检查

```bash
# 确认当前运行的镜像版本
kubectl get deployment java-backend -n production \
  -o jsonpath='{.spec.template.spec.containers[0].image}'

# 确认 Pod 都是 Running 状态
kubectl get pods -n production

# 确认滚动更新策略已配置
kubectl get deployment java-backend -n production -o yaml | grep -A 5 "strategy:"

# 查看当前发布历史（更新前建议记录）
kubectl rollout history deployment/java-backend -n production
```

---

## 三、执行滚动更新

### 准备新版本镜像

```bash
ACR="<YOUR_ACR_REGISTRY>/<YOUR_ACR_NAMESPACE>"

# 构建后端新版本
cd /path/to/k8s-app/docker
docker build -t $ACR/java-backend:v1.0.1 -f Dockerfile.backend ..
docker push $ACR/java-backend:v1.0.1

# 构建前端新版本
cd /path/to/k8s-app
docker build -t $ACR/frontend:v1.0.1 -f docker/Dockerfile.frontend .
docker push $ACR/frontend:v1.0.1
```

### 方法一：kubectl set image（推荐，快捷）

```bash
# 更新后端
kubectl set image deployment/java-backend \
  app=$ACR/java-backend:v1.0.1 \
  -n production

# 更新前端
kubectl set image deployment/frontend \
  nginx=$ACR/frontend:v1.0.1 \
  -n production
```

### 方法二：修改 yaml 后 apply（适合 GitOps 流程）

```bash
# 编辑 yaml 中的镜像版本号
vim /path/to/k8s-app/k8s/deployment-backend.yaml

# 应用更新
kubectl apply -f /path/to/k8s-app/k8s/deployment-backend.yaml
```

### 记录发布原因（便于后续 rollout history 追踪）

```bash
kubectl annotate deployment java-backend \
  kubernetes.io/change-cause="v1.0.1：修复支付回调 bug" \
  -n production --overwrite
```

---

## 四、观察更新过程

### 终端一：实时观察 Pod 状态变化

```bash
kubectl get pods -n production -w
```

期望输出（单副本后端，maxUnavailable=0，maxSurge=1）：

```
NAME                              READY   STATUS        RESTARTS   AGE
java-backend-abc123-aaa           1/1     Running       0          20m   ← 旧 Pod
frontend-def456-bbb               1/1     Running       0          20m
frontend-def456-ccc               1/1     Running       0          20m

java-backend-xyz789-new           0/1     Pending       0          2s    ← 新 Pod 被调度
java-backend-xyz789-new           0/1     ContainerCreating  0     3s    ← 镜像拉取
java-backend-xyz789-new           0/1     Running       0          8s    ← 容器启动
java-backend-xyz789-new           1/1     Running       0          68s   ← 通过健康检查，就绪！
java-backend-abc123-aaa           1/1     Terminating   0          20m   ← 旧 Pod 优雅退出
java-backend-abc123-aaa           0/1     Terminating   0          20m
java-backend-abc123-aaa           <none>  <none>        <none>     <none> ← 旧 Pod 销毁完成
```

### 终端二：等待更新完成

```bash
kubectl rollout status deployment/java-backend -n production
# 输出：Waiting for deployment "java-backend" rollout to finish: 0 of 1 updated replicas are available...
# 输出：deployment "java-backend" successfully rolled out   ← 成功！
```

### 终端三：持续请求验证零停机

```bash
while true; do
  CODE=$(curl -s -o /dev/null -w "%{http_code}" https://<YOUR_DOMAIN>/est/actuator/health)
  echo "$(date '+%H:%M:%S')  HTTP $CODE"
  sleep 1
done
```

期望：全程输出 `HTTP 200`，无任何 `5xx`。

---

## 五、验证新版本

```bash
# 确认所有 Pod 都在使用新镜像
kubectl get pods -n production \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[0].image}{"\n"}{end}'

# 查看发布历史（应显示 2 条记录）
kubectl rollout history deployment/java-backend -n production
```

期望输出：

```
REVISION  CHANGE-CAUSE
1         初始部署 v1.0.0
2         v1.0.1：修复支付回调 bug
```

---

## 六、回滚操作

### 回滚到上一个版本（最常用）

```bash
kubectl rollout undo deployment/java-backend -n production

# 等待回滚完成
kubectl rollout status deployment/java-backend -n production
```

### 回滚到指定历史版本

```bash
# 查看历史，找到目标 REVISION 编号
kubectl rollout history deployment/java-backend -n production

# 查看某个版本的详细信息（镜像、配置等）
kubectl rollout history deployment/java-backend -n production --revision=1

# 回滚到指定版本
kubectl rollout undo deployment/java-backend --to-revision=1 -n production
```

### 验证回滚成功

```bash
# 确认镜像已回到旧版本
kubectl get deployment java-backend -n production \
  -o jsonpath='{.spec.template.spec.containers[0].image}'

# 再次持续请求确认服务正常
curl -s https://<YOUR_DOMAIN>/est/actuator/health
```

---

## 七、测试结果

| 测试项 | 预期结果 | 实测结果 | 备注 |
|--------|---------|---------|------|
| 更新期间服务持续可用 | 全程 HTTP 200 | ✅ 通过 | maxUnavailable=0 保证 |
| 新 Pod 就绪时间 | < 3 分钟 | ✅ 约 68s | JVM 启动 + 60s 健康检查延迟 |
| 旧 Pod 优雅退出 | 无请求中断 | ✅ 通过 | preStop sleep 15s + gracePeriod 30s |
| 回滚完成时间 | < 2 分钟 | ✅ 约 68s | 镜像已缓存在节点，拉取快 |
| 历史版本可查询 | revision 列表正常 | ✅ 通过 | |
| 发布原因可追踪 | change-cause 显示 | ✅ 通过 | annotate 命令写入 |

### 验证标准

- ✅ 滚动更新零停机，全程无 5xx
- ✅ 新 Pod 通过健康检查后旧 Pod 才退出
- ✅ 回滚功能正常，可回到任意历史版本
- ✅ 历史版本列表清晰，发布原因可追踪

---

## 八、注意事项

**后端 MQTT 单副本限制**

当前后端 `replicas: 1` 是因为多副本时 MQTT 使用固定 client ID 互相踢掉连接，导致 CrashLoop。待应用层修复后可改为 2 副本，届时滚动更新的零停机保障更强（始终有 1 个旧实例在服务）。

**新 Pod 就绪时间说明**

后端 `readinessProbe.initialDelaySeconds: 60` 导致新 Pod 启动后至少等 60s 才做第一次健康检查。这是因为 JVM 冷启动约需 20~30s，60s 留有余量，避免探针提前失败。如果 JVM 启动更快，可适当降低此值。

**回滚历史版本限制**

`revisionHistoryLimit: 5` 只保留最近 5 个版本。如果需要回滚到 5 个版本之前，只能通过手动指定旧镜像 tag 的方式操作：

```bash
kubectl set image deployment/java-backend app=$ACR/java-backend:v1.0.0 -n production
```
