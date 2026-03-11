# Spring Boot + Vue K8s 部署实践

> ⚠️ **隐私说明**：本仓库所有配置文件已脱敏处理，敏感值（IP、密钥、证书、密码等）均替换为 `<YOUR_XXX>` 占位符。
> 部署前请参考 `env.example` 填入真实值。

> 将传统 Java Spring Boot + Vue 前端应用完整迁移到 K3s（轻量级 Kubernetes）的实战记录。
> 涵盖容器化构建、私有镜像仓库、弹性伸缩、滚动更新、故障自愈的完整流程，以及实际踩坑的全部记录。

---

## 架构总览

```
外部 HTTPS 请求（域名：<YOUR_DOMAIN>）
          │
          ▼
  ┌───────────────────────────────┐
  │  旧云服务器 <YOUR_CLOUD_SERVER_IP>     │
  │  Nginx 反向代理                │  ← DNS 指向此处
  └───────────┬───────────────────┘
              │ 内网转发
              ▼
  ┌───────────────────────────────┐
  │  新内网服务器 <YOUR_INTERNAL_SERVER_IP>     │
  │  K3s 集群                     │
  │                               │
  │  Traefik Ingress（443）        │
  │       │                       │
  │       ▼                       │
  │  frontend-service（:80）       │
  │       │                       │
  │  Nginx 容器                   │  Vue 静态资源 + 反向代理
  │       │ /est/ proxy_pass      │
  │       ▼                       │
  │  java-backend-service（:8088） │
  │       │                       │
  │  Spring Boot 容器             │  端口 8088，context-path /est
  │       │                       │
  │       ├── MySQL <YOUR_MYSQL_HOST>  │
  │       ├── MQTT（SSL 8883）    │
  │       └── 微信支付证书 Secret  │
  └───────────────────────────────┘
```

---

## 技术栈

| 组件 | 版本 / 说明 |
|------|------------|
| K3s | v1.34.5+k3s1，内置 Traefik、local-path、metrics-server |
| Java | 21，基础镜像 eclipse-temurin:21-jre-alpine |
| Spring Boot | 3.4.12，端口 **8088**，context-path **/est** |
| Vue | 3.x，Nginx 1.25-alpine 托管静态文件 |
| 镜像仓库 | 阿里云 ACR 个人版（cn-hangzhou） |
| 持久化存储 | K3s 内置 local-path，20Gi PVC |
| 弹性伸缩 | HPA + PodDisruptionBudget |

---

## 目录结构

```
.
├── README.md                         # 项目总览（本文件）
├── .gitignore                        # 禁止提交的敏感文件清单
├── env.example                       # 环境变量模板（复制后填入真实值）
├── docker/
│   ├── Dockerfile.backend            # 后端镜像
│   ├── Dockerfile.frontend           # 前端镜像
│   └── nginx.conf                    # 前端 Nginx 参考配置
├── k8s/
│   ├── namespace.yaml                # 命名空间 production
│   ├── configmap.yaml                # application-prod.yml 配置（已脱敏）
│   ├── secret.yaml                   # JASYPT_PASSWORD 占位符（含创建命令）
│   ├── pvc.yaml                      # 图片存储 20Gi
│   ├── deployment-backend.yaml       # 后端 Deployment
│   ├── deployment-frontend.yaml      # 前端 Deployment + nginx-config ConfigMap
│   ├── service.yaml                  # ClusterIP Service
│   ├── ingress.yaml                  # Traefik Ingress + TLS
│   └── hpa.yaml                      # HPA 弹性伸缩 + PodDisruptionBudget
└── docs/
    ├── rolling-update-test.md        # 滚动更新与回滚测试
    └── fault-tolerance-test.md       # 故障自愈测试报告
```

---

## 快速开始

### 前置条件

- Ubuntu 20.04+ 服务器，**推荐内存 ≥ 4G**（1.6G 服务器后端只能单副本）
- 已安装 Docker
- 阿里云 ACR 个人版账号

---

### 第一步：安装 K3s

```bash
# 国内镜像安装（官方地址 GitHub 在国内极易超时）
curl -sfL https://rancher-mirror.rancher.cn/k3s/k3s-install.sh | INSTALL_K3S_MIRROR=cn sh -

# 验证（等所有 Pod 变为 Running，约需 1~2 分钟）
kubectl get nodes
kubectl get pods -A
```

---

### 第二步：配置镜像加速

> ⚠️ K3s 有独立的容器运行时（containerd），必须单独配置，与 Docker 的 `daemon.json` 互不影响。

```bash
# K3s 镜像加速
mkdir -p /etc/rancher/k3s
cat > /etc/rancher/k3s/registries.yaml << 'EOF'
mirrors:
  docker.io:
    endpoint:
      - "https://docker.m.daocloud.io"
      - "https://dockerhub.icu"
  registry-1.docker.io:
    endpoint:
      - "https://docker.m.daocloud.io"
EOF

systemctl restart k3s

# Docker 镜像加速（构建镜像时用）
cat > /etc/docker/daemon.json << 'EOF'
{
  "registry-mirrors": ["https://docker.m.daocloud.io", "https://dockerhub.icu"]
}
EOF
systemctl daemon-reload && systemctl restart docker
```

---

### 第三步：构建并推送镜像

```bash
ACR="<YOUR_ACR_REGISTRY>/<YOUR_ACR_NAMESPACE>"

# ⚠️ 必须用完整域名登录，用 registry.cn-hangzhou.aliyuncs.com 会报 403
docker login --username=<YOUR_ACR_USERNAME> \
  <YOUR_ACR_REGISTRY>

# 构建后端
# ⚠️ -f 指向 docker 子目录，末尾 .. 表示构建上下文是上级目录（jar 包在上级）
cd /path/to/k8s-app/docker
docker build -t $ACR/java-backend:v1.0.0 -f Dockerfile.backend ..
docker push $ACR/java-backend:v1.0.0

# 构建前端
# ⚠️ 必须在项目根目录执行（同时需要 dist/ 目录和 docker/Dockerfile.frontend）
cd /path/to/k8s-app
docker build -t $ACR/frontend:v1.0.0 -f docker/Dockerfile.frontend .
docker push $ACR/frontend:v1.0.0
```

---

### 第四步：创建前置 Secret（命令创建，不写进 yaml）

> ⚠️ 证书类 Secret 内容含换行符，写进 yaml 极易缩进错误，统一用命令创建。

```bash
# ACR 镜像拉取凭证（缺少此步会导致所有 Pod ImagePullBackOff）
kubectl create secret docker-registry acr-secret \
  --docker-server=<YOUR_ACR_REGISTRY> \
  --docker-username=<YOUR_ACR_USERNAME> \
  --docker-password=YOUR_ACR_PASSWORD \
  -n production

# TLS 证书（Let's Encrypt）
kubectl create secret tls tls-secret \
  --cert=/etc/letsencrypt/live/<YOUR_DOMAIN>/fullchain.pem \
  --key=/etc/letsencrypt/live/<YOUR_DOMAIN>/privkey.pem \
  -n production

# 微信支付证书（--from-file 直接读取文件，避免格式问题）
kubectl create secret generic wechat-cert \
  --from-file=apiclient_key.pem=/opt/server/cert/apiclient_key.pem \
  --from-file=apiclient_cert.pem=/opt/server/cert/apiclient_cert.pem \
  --from-file=pub_key.pem=/opt/server/cert/pub_key.pem \
  -n production
```

---

### 第五步：部署所有资源

```bash
cd /path/to/k8s-app/k8s

# 按依赖顺序逐个 apply（顺序不能乱）
kubectl apply -f namespace.yaml
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
kubectl apply -f pvc.yaml
kubectl apply -f deployment-backend.yaml
kubectl apply -f deployment-frontend.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
kubectl apply -f hpa.yaml

# 观察启动（后端含 JVM 启动 + 健康检查延迟，约需 2~3 分钟）
kubectl get pods -n production -w
```

---

### 第六步：验证部署

```bash
# 查看所有资源状态
kubectl get pods,svc,ingress,hpa -n production

# 验证后端可达（从 Pod 内部访问）
kubectl exec -it $(kubectl get pod -l app=java-backend -n production -o name | head -1) \
  -n production -- wget -qO- http://localhost:8088/est/actuator/health

# 验证域名访问
curl -I https://<YOUR_DOMAIN>
```

---

## 日常更新流程

### 更新后端

```bash
ACR="<YOUR_ACR_REGISTRY>/<YOUR_ACR_NAMESPACE>"

# 1. 放入新 jar 包
cp /root/新版本.jar /path/to/k8s-app/app.jar

# 2. 构建并推送新镜像
cd /path/to/k8s-app/docker
docker build -t $ACR/java-backend:v1.0.1 -f Dockerfile.backend ..
docker push $ACR/java-backend:v1.0.1

# 3. 滚动更新（零停机）
kubectl set image deployment/java-backend app=$ACR/java-backend:v1.0.1 -n production

# 4. 等待更新完成
kubectl rollout status deployment/java-backend -n production

# 5. 记录发布日志（便于回滚追踪）
kubectl annotate deployment java-backend \
  kubernetes.io/change-cause="升级到 v1.0.1：修复 xxx 问题" \
  -n production --overwrite
```

### 更新前端

```bash
# 1. 解压新的 dist 包
cd /path/to/k8s-app && rm -rf dist/ && unzip /root/dist.zip -d .

# 2. 构建推送
docker build -t $ACR/frontend:v1.0.1 -f docker/Dockerfile.frontend .
docker push $ACR/frontend:v1.0.1

# 3. 滚动更新
kubectl set image deployment/frontend nginx=$ACR/frontend:v1.0.1 -n production
kubectl rollout status deployment/frontend -n production
```

### 紧急回滚

```bash
# 回滚到上一个版本
kubectl rollout undo deployment/java-backend -n production
kubectl rollout undo deployment/frontend -n production

# 查看历史版本列表
kubectl rollout history deployment/java-backend -n production

# 回滚到指定版本
kubectl rollout undo deployment/java-backend --to-revision=2 -n production
```

---

## 常用排查命令

```bash
# 查看 Pod 整体状态
kubectl get pods -n production

# 实时跟踪后端日志
kubectl logs -l app=java-backend -n production -f --tail=100

# 查看 Pod 启动失败详情（Events 段最重要）
kubectl describe pod <pod-name> -n production

# 进入容器内部排查
kubectl exec -it <pod-name> -n production -- sh

# 查看节点资源分配
kubectl describe node | grep -A 10 "Allocated resources"

# 查看 HPA 实时状态
kubectl get hpa -n production -w

# 查看所有发布历史
kubectl rollout history deployment/java-backend -n production
```

---

## 踩坑记录

> 以下是实际部署中遭遇的所有问题，每条都有根因分析和解决方案，yaml 文件中也有对应注释。

| 问题现象 | 根本原因 | 解决方案 |
|---------|---------|---------|
| K3s 安装命令卡住不动 | GitHub raw 地址国内超时 | 改用 `rancher-mirror.rancher.cn` 国内镜像源 |
| Pod 卡在 ContainerCreating | K3s 拉不到 `pause` 基础镜像，flannel 网络无法初始化 | 配置 `/etc/rancher/k3s/registries.yaml` 镜像加速，重启 k3s |
| ACR `docker login` 返回 403 | 使用了短域名 `registry.cn-hangzhou.aliyuncs.com` | 必须用完整域名 `crpi-xxx.personal.cr.aliyuncs.com` |
| ACR `docker push` 返回 denied | 命名空间拼写错误（`java-app-jayu` vs `java-app-jiayu`） | 仔细核对命名空间拼写，注意 i/j 顺序 |
| Pod `ImagePullBackOff` | deployment 缺少 `imagePullSecrets` | 所有 deployment 加 `imagePullSecrets: [{name: acr-secret}]` |
| Pod `OOMKilled` 反复重启 | JVM -Xmx1g，1.6G 服务器内存不足 | 改为 `-Xms512m -Xmx512m`，或升级服务器至 ≥ 4G |
| Pod `Pending`（内存不足） | `resources.requests` 设置过高，节点无法调度 | 降低 requests 或减少副本数 |
| 健康检查返回 404 | 探针路径未加 context-path `/est` | 路径改为 `/est/actuator/health/readiness` |
| 健康检查返回 401 | Spring Security 拦截了 actuator 端点 | 改用 TCP 探针，或 SecurityConfig 放行 `/est/actuator/health/**` |
| 后端 `CrashLoopBackOff` | 多 Pod 使用相同 MQTT client ID 互相踢掉连接 | 后端保持单副本，或应用层将 `POD_IP` 拼入 client ID |
| 前端登录 502 Bad Gateway | `service.yaml` 的 targetPort 写成了 19002，后端实际跑 8088 | targetPort 改为 **8088** |
| API 请求到 Nginx 仍 502 | Nginx `proxy_pass` 缺少 `/est/` context-path 路径 | 加 `location /est/` 规则，转发到 `http://java-backend-service:8088/est/` |
| `secret.yaml apply` 解析报错 | 证书内容粘贴进 yaml 后缩进格式错误 | 改用 `kubectl create secret --from-file` 直接读取证书文件 |
| 应用启动报 `Could not bind properties` | yaml 编辑时截断了 ENC() 加密字符串 | 确保 ENC() 内容完整，从原始 `application-prod.yml` 完整复制 |

---

## 关键参数速查

| 项目 | 值 |
|------|-----|
| 工作目录 | `/path/to/k8s-app/` |
| ACR 仓库地址 | `<YOUR_ACR_REGISTRY>` |
| ACR 命名空间 | `java-app-jiayu` |
| 后端端口 | `8088` |
| 后端 context-path | `/est` |
| 域名 | `<YOUR_DOMAIN>` |
| K8s 命名空间 | `production` |
| 新服务器内网 IP | `<YOUR_INTERNAL_SERVER_IP>` |
| 旧云服务器 IP | `<YOUR_CLOUD_SERVER_IP>` |
| 推荐服务器内存 | ≥ 4G |

---

## 相关文档

- [滚动更新与回滚测试](docs/rolling-update-test.md)
- [故障自愈测试报告](docs/fault-tolerance-test.md)
