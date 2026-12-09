# ArgoCD v3.6.3 (helm chart argo-cd-10.20.2, bootstrap layer)

Installed manually via Helm -- NOT ArgoCD-managed (chicken-and-egg).
Upgraded from chart 9.5.20 (v3.4.3) on 2026-12-01.
Day-2 upgrades:
  helm upgrade argocd argo/argo-cd --version 10.20.2 -n argocd -f values.yaml
  (always explicit -f, never --reuse-values)

## Rebuild sequence (after kubeadm + bootstrap/flannel; Gitea & Harbor must be up)
1. helm install argocd argo/argo-cd --version 10.20.2 -n argocd --create-namespace -f values.yaml
2. Manual secret (see ../../infra/secrets/README.md): gitea repo creds (argocd repo add,
   --grpc-web). Must cover every Gitea repo ArgoCD reads: gitops-lab and rollout-app-chart.
   (harbor-creds / harbor-ca are no longer needed: ArgoCD Image Updater was removed,
   image tags are now written back to Git by Jenkins via jenkins-shared-lib)
3. kubectl apply -f ../../root-app.yaml   # App-of-Apps seed; everything else syncs from Git

## Checking for new versions
  helm repo update argo
  helm search repo argo/argo-cd --versions | head -n 11            # newest first, 10 rows + header
  helm search repo argo/argo-cd --versions | tail -n +2 | head -n 10   # without header
  helm search repo argo/argo-cd --versions -o json | jq -r '.[:10][] | "\(.version)\t\(.app_version)"'
  helm search repo argo/argo-cd --versions --devel | head -n 11    # include pre-release (rc/beta)

## Upgrade checklist
1. Read the chart README "Upgrading" section and upstream upgrade notes per minor version:
     helm show readme argo/argo-cd --version <new> | less
2. Diff default values and rendered manifests (old vs new) with the local values.yaml:
     diff <(helm show values argo/argo-cd --version <old>) <(helm show values argo/argo-cd --version <new>)
     helm template argocd argo/argo-cd --version <old> -n argocd -f values.yaml > /tmp/argocd-old.yaml
     helm template argocd argo/argo-cd --version <new> -n argocd -f values.yaml > /tmp/argocd-new.yaml
     diff /tmp/argocd-old.yaml /tmp/argocd-new.yaml
3. Pre-pull images on all nodes (not Harbor-mirrored):
     grep 'image:' /tmp/argocd-new.yaml | sort -u      # then: crictl pull <image>
4. Dry-run, then upgrade:
     helm upgrade argocd argo/argo-cd --version <new> -n argocd -f values.yaml --dry-run=server
     helm upgrade argocd argo/argo-cd --version <new> -n argocd -f values.yaml --wait --timeout 10m
5. Verify (--wait prints no progress; watch pods in a second terminal):
     kubectl -n argocd get pods -w
     argocd version --grpc-web
     kubectl -n argocd get applications | grep -v Synced
6. Rollback if needed:
     helm history argocd -n argocd
     helm rollback argocd <revision> -n argocd --wait

## Notes
- Chart tgz vendored: node egress to github/quay is unreliable
- Images pull from quay.io/ghcr.io/ecr-public (not Harbor-mirrored) -- rebuild needs egress
- v3.4.3 -> v3.6.3 (chart 9.5.20 -> 10.20.2): local values.yaml needed no changes
