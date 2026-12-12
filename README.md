# Moment Seoul Infra (`seoul-moment/infra`)

모먼트서울(Moment Seoul)의 **OCI OKE (`linux/arm64`) + ArgoCD GitOps** 인프라 매니페스트 저장소입니다.

## 아키텍처 개요

- **클러스터:** OCI OKE (`linux/arm64`, Ampere)
- **GitOps:** ArgoCD (App-of-Apps 패턴, `sync-wave` 기반 순서 제어)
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
| `argocd.momentseoul.site` | `argocd-server` (`argocd` ns) | `80` | ArgoCD UI (`server.insecure: "true"`) |

## 디렉토리 구조

```text
.
├── argocd/
│   ├── project.yaml                # ArgoCD AppProject (moment-seoul)
│   ├── root-app.yaml               # App-of-Apps 루트 Application
│   └── apps/                       # sync-wave별 Application
│       ├── infra.yaml              # wave 0: Namespace, StorageClass(oci-bv-retain), ClusterIssuer
│       ├── mysql.yaml              # wave 1: MySQL 8
│       ├── redis.yaml              # wave 1: Redis 7
│       ├── seaweedfs.yaml          # wave 1: SeaweedFS S3
│       ├── backend.yaml            # wave 2: Spring Boot 백엔드
│       ├── frontend.yaml           # wave 2: Vue 3 PWA 프론트엔드
│       ├── ingress.yaml            # wave 3: 서비스 Ingress + TLS
│       └── argocd-ingress.yaml     # wave 3: ArgoCD UI Ingress + server.insecure 설정
├── infra/                          # Namespace, StorageClass & Let's Encrypt ClusterIssuer
├── apps/
│   ├── backend/                    # Kustomize (CD에서 newTag 자동 갱신)
│   ├── frontend/                   # Kustomize (Vue 3 PWA)
│   ├── mysql/                      # MySQL 8 StatefulSet (utf8mb4, +09:00, oci-bv-retain 50Gi)
│   ├── redis/                      # Redis 7 StatefulSet (emptyDir, 비밀번호 인증)
│   └── seaweedfs/                  # SeaweedFS all-in-one S3 StatefulSet (oci-bv-retain 50Gi)
└── ingress/                        # api / web / images Ingress 매니페스트
    └── argocd/                     # argocd.momentseoul.site Ingress & argocd-cmd-params-cm
```

## CD 연동 규약

- `seoul-moment/backend`의 `.github/workflows/cd.yml`은 `main` 머지 시 `apps/backend/kustomization.yaml`의 `ghcr.io/seoul-moment/backend` `newTag`를 커밋 SHA(7자리)로 자동 갱신합니다.
- `apps/frontend/kustomization.yaml`도 동일한 구조로 준비되어 있습니다.
