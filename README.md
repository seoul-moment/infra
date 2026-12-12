# Moment Seoul Infra (`seoul-moment/infra`)

모먼트서울(Moment Seoul)의 **OCI OKE (`linux/arm64`) + ArgoCD GitOps** 인프라 매니페스트 저장소입니다.

## 아키텍처 개요

- **클러스터:** OCI OKE (`linux/arm64`, Ampere)
- **GitOps:** ArgoCD (단일 통합 Application `moment-seoul`, 루트 `kustomization.yaml`)
- **네임스페이스:** `moment-seoul` (ArgoCD는 `argocd`)
- **스토리지:** OCI Block Volume (`storageClassName: oci-bv-retain`, `reclaimPolicy: Retain`, MySQL 50Gi / SeaweedFS 50Gi), Redis `emptyDir`
- **Ingress / TLS:** `ingress-nginx` + `cert-manager` (Let's Encrypt HTTP-01)
- **컨테이너 레지스트리:** GHCR Public (`ghcr.io/seoul-moment/*`)

### 도메인 라우팅

| 도메인 | 대상 서비스 | 포트 | 비고 |
| --- | --- | --- | --- |
| `momentseoul.site` | `frontend` | `80` | Vue 3 PWA |
| `api.momentseoul.site` | `backend` | `8080` | Spring Boot 4 / Java 25 |
| `images.momentseoul.site` | `seaweedfs` | `8333` | SeaweedFS S3 (`moment-seoul-images` 공개 읽기) |
| `files.momentseoul.site` | `seaweedfs` | `8888` | SeaweedFS Filer 웹 UI (Basic Auth 보호) |
| `grafana.momentseoul.site` | `grafana` | `3000` | Prometheus + Grafana 통합 모니터링 대시보드 |
| `argocd.momentseoul.site` | `argocd-server` (`argocd` ns) | `80` | ArgoCD UI (`server.insecure: "true"`) |

## 디렉토리 구조

```text
.
├── kustomization.yaml              # 전체 리소스 통합 Kustomization
├── argocd/
│   ├── project.yaml                # ArgoCD AppProject (moment-seoul)
│   └── application.yaml            # 단일 ArgoCD Application (moment-seoul)
├── infra/                          # Namespace, StorageClass & Let's Encrypt ClusterIssuer
├── apps/
│   ├── backend/                    # Kustomize (CD에서 newTag 자동 갱신)
│   ├── frontend/                   # Kustomize (Vue 3 PWA)
│   ├── mysql/                      # MySQL 8 StatefulSet (utf8mb4, +09:00, oci-bv-retain 50Gi)
│   ├── redis/                      # Redis 7 StatefulSet (emptyDir, 비밀번호 인증)
│   └── seaweedfs/                  # SeaweedFS all-in-one S3 StatefulSet (oci-bv-retain 50Gi)
├── monitoring/                     # Prometheus, Grafana, node-exporter, kube-state-metrics
└── ingress/                        # api / web / images / files / grafana Ingress 매니페스트
    └── argocd/                     # argocd.momentseoul.site Ingress & argocd-cmd-params-cm
```

## CD 연동 규약

- `seoul-moment/backend`의 `.github/workflows/cd.yml`은 `main` 머지 시 `apps/backend/kustomization.yaml`의 `ghcr.io/seoul-moment/backend` `newTag`를 커밋 SHA(7자리)로 자동 갱신합니다.
- `apps/frontend/kustomization.yaml`도 동일한 구조로 준비되어 있습니다.
