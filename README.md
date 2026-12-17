# Moment Seoul Infra (`seoul-moment/infra`)

모먼트서울(Moment Seoul)의 **OCI OKE (`linux/arm64`) + ArgoCD GitOps** 인프라 매니페스트 저장소입니다.

## 아키텍처 개요

![Moment Seoul Infrastructure Architecture](docs/architecture.png)

- **클러스터:** OCI OKE (`linux/arm64`, Ampere)
- **GitOps:** ArgoCD (단일 통합 Application `moment-seoul`, 루트 `kustomization.yaml`)
- **네임스페이스:** `moment-seoul` (ArgoCD는 `argocd`)
- **스토리지:** OCI Block Volume (`storageClassName: oci-bv-retain`, `reclaimPolicy: Retain`, MySQL 50Gi / SeaweedFS 50Gi), Redis `emptyDir`
- **Edge:** Cloudflare 프록시 (DDoS · WAF · 원본 IP 은닉, SSL 모드 Full (strict))
- **Ingress / TLS:** `ingress-nginx` + `cert-manager` (Let's Encrypt DNS-01 via Cloudflare)
- **컨테이너 레지스트리:** GHCR (Public)

## 디렉토리 구조

```text
.
├── kustomization.yaml              # 전체 리소스 통합 Kustomization
├── argocd/
│   ├── project.yaml                # ArgoCD AppProject (moment-seoul)
│   ├── application.yaml            # 단일 ArgoCD Application (moment-seoul)
│   ├── arc-controller-app.yaml     # ARC 컨트롤러 (gha-runner-scale-set-controller, arc-systems)
│   └── arc-runner-set-app.yaml     # ARC Runner Scale Set (autopilot-runners)
├── infra/                          # Namespace, StorageClass & Let's Encrypt ClusterIssuer (DNS-01)
├── platform/
│   ├── ingress-nginx/values.yaml   # ingress-nginx Helm values (ArgoCD 미관리, helm upgrade로 적용)
│   └── autopilot-runners/          # Runner 네임스페이스, PVC, Egress NetworkPolicy
├── apps/
│   ├── backend/                    # Kustomize (CD에서 newTag 자동 갱신)
│   ├── frontend/                   # Kustomize (Vue 3 PWA)
│   ├── mysql/                      # MySQL 8 StatefulSet (utf8mb4, +09:00, oci-bv-retain 50Gi)
│   ├── redis/                      # Redis 7 StatefulSet (emptyDir, 비밀번호 인증)
│   └── seaweedfs/                  # SeaweedFS all-in-one S3 StatefulSet (oci-bv-retain 50Gi)
├── monitoring/                     # Prometheus, Grafana, node-exporter, kube-state-metrics
└── ingress/                        # api / web / images / files / grafana Ingress 매니페스트
    └── argocd/                     # ArgoCD Ingress, argocd-cmd-params-cm, argocd-notifications-cm
```
