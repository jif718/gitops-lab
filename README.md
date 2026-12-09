# gitops-lab

自建 3 节点 Kubernetes homelab 的 GitOps 控制仓库,使用 ArgoCD 的 **App-of-Apps** 模式进行端到端管理。本仓库是平台组件、应用交付以及 secrets 的唯一事实来源(single source of truth)。**日常 day-2 运维中不使用 `kubectl apply`。**

> **事实来源:** 自建 Gitea(`linux03.local:3000`)。`gitops-lab`、`rollout-app-chart`、`jenkins-shared-lib` 三个仓库在 GitHub 上的副本仅作为 **push mirror**,用于作品集/备份——ArgoCD 与 Jenkins 都从 Gitea 拉取,而非 GitHub。

---

## 架构概览

| 层级 | 选型 |
|---|---|
| Cluster | kubeadm v1.36.0,containerd,Flannel CNI(vxlan,pod CIDR `10.244.0.0/16`) |
| Nodes | 3 × arm64 Rocky Linux 10.1(1 control-plane + 2 workers,运行于 Parallels/M4) |
| GitOps | ArgoCD(App-of-Apps + ApplicationSet) |
| 应用 Chart | 通用 `rollout-app-chart`(Gitea,按 tag 固定),所有业务应用共用;每应用仅提供 `config.yaml` + `values.yaml` |
| CI | Jenkins(JCasC controller + 动态 Kaniko/Python/Maven agents),Gitea webhooks,Shared Library `jenkins-shared-lib` |
| Registry | Harbor(self-signed,`linux02.local:443`),容器镜像 |
| Artifact repo | Nexus,Maven artifact 由 Jenkins `maven` agent 构建后发布(凭据 `nexus-deployer`) |
| Service mesh | Istio(sidecar 模式,官方 Helm repo,镜像镜像至 Harbor),Argo Rollouts(渐进式交付) |
| Ingress | 双入口:Istio ingress gateway 负责全部业务应用流量,NGF 负责平台工具 |
| Observability | kube-prometheus-stack;EFK(Fluent Bit → Elasticsearch → Kibana,ECK) |
| Messaging | Strimzi 运维的 Kafka(KRaft 模式,3 节点 combined pool) |
| Storage | Longhorn(默认 2-replica + 供应用级复制型 workload 使用的 single-replica class) |
| Secrets | Sealed Secrets——每个手动创建的 secret 都以加密形式存于本仓库 |

### GitOps 交付流程

```mermaid
flowchart TD
    push["Git push"] --> ci["Jenkins CI"]
    ci -->|Java 应用| maven["Maven build"]
    maven -->|publish artifact| nexus["Nexus"]
    maven --> build["Kaniko build"]
    ci -->|其他应用| build
    build --> harbor["Harbor"]
    harbor --> writeback["Jenkins git write-back 到<br/>apps/&lt;app&gt;/values.yaml"]
    writeback --> sync["ArgoCD ApplicationSet sync<br/>(rollout-app-chart)"]
    sync --> cluster["cluster"]
    cluster --> rollout["Argo Rollout + Istio VS/DR<br/>(istioCanary=true: canary weight split)"]
```

Java 应用先经 Maven 构建并发布到 Nexus,再由 Kaniko 构建镜像推送到 Harbor。镜像 tag 由 Jenkins 在构建成功后通过 Shared Library 回写到 Git,ArgoCD 只负责从 Git 同步。集群内不再运行 ArgoCD Image Updater。

### Ingress 模型(双入口)

- **Istio ingress gateway**——VIP `10.211.55.201`,用于**所有业务应用**。外部流量必须经由它进入,VirtualService weights 才会生效。TLS 通过 `istio-ingress` namespace 中的 `local-tls` 提供(`credentialName` 要求 secret 位于同一 namespace)。
- **NGF main-gateway**——VIP `10.211.55.200`,用于平台工具(Grafana, Kibana, Jenkins, ArgoCD, Prometheus, Longhorn)。TLS 在 gateway 处终止。

---

## 仓库结构

```
.
├── root-app.yaml              # ArgoCD root Application(App-of-Apps 入口)
├── bootstrap/                 # ArgoCD 之前的层,集群诞生时应用一次
│   ├── kubeadm-config.yaml
│   ├── flannel/               #   原始上游 manifest + kustomize overlay
│   ├── metrics-server/        #   同样的模式(upstream/ + kustomization.yaml)
│   └── argocd/                #   vendored Helm chart(.tgz)+ values.yaml
├── infra/                     #   平台层 —— 每个目录一个 ArgoCD Application
│   ├── metallb/               #   <name>-app.yaml + <name>-values.yaml(Helm apps)
│   ├── nginx-gateway-fabric/
│   ├── istio/                 #   istio-base / istiod / ingressgateway apps
│   │   └── manifests/         #     shared-gateway.yaml
│   │                          #     chart 源:https://blob.istio.io/istio-release/charts
│   │                          #     镜像:Harbor linux02.local/devops
│   ├── networking/manifests/  #   Gateway API routes/,MetalLB IP pool
│   ├── monitoring/            #   kube-prometheus-stack
│   ├── logging/               #   eck-operator / elastic-stack / fluent-bit /
│   │   └── manifests/         #     es-exporter apps;elasticsearch.yaml、kibana.yaml
│   ├── kafka/                 #   strimzi-operator app + kafka app
│   │   └── manifests/         #     Kafka CR、metrics/dashboards CMs、PodMonitor
│   ├── longhorn/manifests/    #   额外的 StorageClass、VolumeSnapshotClass
│   ├── jenkins/               #   Helm app + JCasC values
│   ├── argo-rollouts/  redis/  snapshot-controller/
│   ├── sealed-secrets/        #   Sealed Secrets controller(Helm app)
│   └── secrets/               #   SealedSecret manifests,按 namespace 分组
│       └── manifests/<ns>/<name>.yaml
└── apps/                      #   业务应用,经由 ApplicationSet
    ├── apps-appset.yaml       #   Git file generator:apps/*/config.yaml
    └── <app>/
        ├── config.yaml        #   generator 消费的每应用参数(name / istioCanary / destination.namespace)
        └── values.yaml        #   传给 rollout-app-chart 的 values(image.repository / image.tag / host ...)
```

### 关联仓库(均位于 Gitea,并镜像到 GitHub)

| 仓库 | 作用 |
|---|---|
| `admin/gitops-lab` | 本仓库,期望状态的唯一事实来源 |
| `admin/rollout-app-chart` | 通用应用 Helm chart(Rollout + Service + Istio VS/DR),所有业务应用共用;在 `apps/apps-appset.yaml` 中**按 tag 固定**(不使用 `main`) |
| `admin/jenkins-shared-lib` | Jenkins Shared Library,提供流水线 stage 函数(目前:`updateGitopsTag`) |

原先每个应用各自一个 Helm chart 仓库的做法已废弃,相关仓库已删除。

### 各部分如何串联

- **`root-app.yaml`** 是唯一手动 apply 的 Application。它发现 `infra/` 下的 Application manifests(`*-app.yaml`)以及 `apps/apps-appset.yaml`;原始载荷(`manifests/`、values 文件)由各自的子 Application 拥有,绝不由 root 二次管理。
- **`infra/<component>/<component>-app.yaml`**——每个平台组件一个 Application。基于 Helm 的组件使用 ArgoCD multi-source:chart 来自上游 Helm repo + values 经由 `$values` ref 来自本仓库。
- **`apps/apps-appset.yaml`**——带 Git file generator 的 ApplicationSet;每个 `apps/<app>/config.yaml` 生成一个 Application。所有应用使用同一个 `rollout-app-chart`(同一 tag),values 来自 `apps/<app>/values.yaml`。新增应用 = 新增两个文件。

---

## 应用交付

### config.yaml 与金丝雀开关

```yaml
# apps/<app>/config.yaml
name: <app>
istioCanary: false        # true = 金丝雀发布;false = 普通滚动更新
destination:
  namespace: default
```

`istioCanary` 是唯一的金丝雀开关,由 ApplicationSet 注入 chart 的 `canary.enabled`(`helm.parameters` 优先级高于 `valueFiles`,`values.yaml` 无法覆盖它)。

| `istioCanary` | chart 渲染 | ArgoCD |
|---|---|---|
| `true` | Argo Rollout(带 canary steps)+ Istio VS/DR + root/stable/canary 三个 Service | `ignoreDifferences` 忽略 Rollouts 改写的 VS weights 与 DR subset labels |
| `false` | 不带 steps 的 Argo Rollout(等效滚动更新),静态 VS,无 DR 与 stable/canary Service | 无需 `ignoreDifferences` |

切换开关时 ApplicationSet 使用 `PruneLast=true`:先创建/更新,最后才删除不再需要的 DR 与 stable/canary Service。

> `istioCanary` 必须是布尔值 `true` / `false`。拼写错误(例如 `flase`)会被 Go template 当作非空字符串即真值,从而误走 canary 分支。

### Jenkins 回写镜像 tag(Shared Library)

构建并推送镜像后,Jenkinsfile 调用 Shared Library 函数,把新 tag 回写到 `apps/<app>/values.yaml`:

```groovy
@Library('jenkins-shared-lib@<tag>') _   // implicit: false,必须显式引用;可钉到具体 tag

updateGitopsTag(app: 'flask-demo-1', tag: env.TAG)
// 可选参数:repo(默认 Gitea 上的 gitops-lab)、branch(默认 main)、credentialsId(默认 gitea-token)
```

`updateGitopsTag` 的行为:

1. 通过 `GIT_ASKPASS` 注入凭据(密码不出现在 URL 或日志中),浅克隆 `gitops-lab`;
2. 要求 `apps/<app>/values.yaml` 中**恰好有一行** `  tag: ...`(两空格缩进),否则报错退出;
3. 替换 tag;若无变化则直接成功退出;
4. 以 `jenkins-bot` 身份提交,commit message 为 `ci(<app>): image tag -> <tag> [skip ci]`;
5. push 被拒绝(non-fast-forward)时重新 clone 并重试,最多 3 次。

要求运行在默认容器带有 `git` 与 `sed` 的 agent 上(`python-agent` 镜像的 jnlp 容器)。后续新增的 stage 函数同样放在 `jenkins-shared-lib` 中。

---

## GitOps 下的 Secrets

所有手动创建的 secrets(registry creds, TLS certs, ArgoCD repo credentials, 应用密码)都以加密的 **SealedSecret** manifest 形式存于 `infra/secrets/manifests/`,由集群内的 controller 解密。sealing key 是唯一保存在 Git 之外的 secret(离线备份)——恢复它是灾难恢复中唯一的手动步骤。

Operator 生成的 secrets(ECK, Strimzi, Istio CAs, webhook certs)有意排除:它们是由各自 controller 拥有的派生状态,对其 sealing 会造成 ownership 冲突。参见 `infra/secrets/README.md`。

---

## 运维

### 首次 bootstrap

```bash
# 1. kubeadm init/join,然后应用 bootstrap/(Flannel、metrics-server、ArgoCD)
# 2. 恢复 Sealed Secrets master key(唯一的手动 secret)
# 3. 把 root 交给 ArgoCD —— 它会从 Git 协调其余一切
kubectl apply -f root-app.yaml
argocd app sync root --grpc-web
```

### 新增一个应用

```bash
mkdir -p apps/<app>
# 1. config.yaml:name / istioCanary / destination.namespace
# 2. values.yaml:image.repository、image.tag(仅一行 `  tag: "..."`)、host 等
#    ApplicationSet generator 会自动识别,无需新建 chart 仓库
# 3. Jenkinsfile 在构建后调用 updateGitopsTag(app: '<app>', tag: env.TAG)
git add apps/<app> && git commit -m "add <app>" && git push
```

### 切换金丝雀 / 滚动更新

```bash
# 编辑 apps/<app>/config.yaml 中的 istioCanary(true / false)
git commit -am "<app>: istioCanary -> <true|false>" && git push
argocd app sync <app> --grpc-web
```

### 升级通用 chart

```bash
# 在 rollout-app-chart 仓库打新 tag,然后修改 apps/apps-appset.yaml 的 targetRevision
# 所有业务应用会同时切换到新版本,先对一个应用验证 diff 再提交
git commit -am "bump rollout-app-chart to <tag>" && git push
```

### 变更一个平台组件

绝不对 ArgoCD 管理的资源执行 `kubectl apply`——编辑 Git,然后 sync。

```bash
# 编辑 infra/<component>/*-values.yaml 或 infra/<component>/manifests/...
git commit -am "update <component>" && git push
argocd app sync <component> --grpc-web
```

### 新增一个 secret

```bash
kubectl -n <ns> create secret generic <name> --from-literal=k=v \
  --dry-run=client -o yaml | kubeseal --format yaml \
  > infra/secrets/manifests/<ns>/<name>.yaml
git add infra/secrets && git commit -m "add secret <ns>/<name>" && git push
```

### 验证集群状态

```bash
kubectl -n argocd get applications
kubectl -n argocd get applications | grep -v Synced   # 理想情况下只剩表头
kubectl get sealedsecrets -A                          # 全部 Synced=True
```

---

## 约定与护栏

- **GitOps 纪律:** 所有变更都经由 Git commit。对管理中的资源直接 `kubectl apply` 会被 sync 还原。
- **root 和拥有 CRD 的 Application 上 `prune: false`**——防止级联删除子 Application / CRD 实例。Strimzi CRDs 额外要求 `ServerSideApply=true`(256KB annotation 上限)。
- **应用 chart 只在一处升级:** `rollout-app-chart` 在 ApplicationSet 中按 tag 固定,绝不指向 `main`;`config.yaml` 不指定 chart 版本。
- **镜像 tag 只由 CI 回写:** `apps/<app>/values.yaml` 的 `image.tag` 由 `updateGitopsTag` 维护(commit 带 `[skip ci]` 防止循环触发),不要手工修改;该文件中必须恰好保留一行 `  tag:`。
- **Istio 流量切分:** DestinationRule `host` 指向 root service(而非 stable);外部流量必须经由 Istio ingress gateway 进入才能遵循 VirtualService weights(NGF 不是 mesh member);在 VS 的 `gateways` 中保留 `mesh`,让东西向调用也遵循 weights。
- **Controller 只协调它 watch 的对象:** 删除下游 Secret 不会触发 Sealed Secrets controller(它 watch `SealedSecret`);编辑 ECK 拥有的 StatefulSet 会被立即还原(它 watch CR 之下的一切)。始终操作 controller 视为期望状态的那个资源。
- **每次 chart 变更都以 diff 形式交付:** 每次 commit 前先做 `helm template` 前后对比加 server-side dry-run。
- **ArgoCD CLI** 始终使用 `--grpc-web`。



Author: YIFAN JIA (Jif)
