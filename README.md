# Moment Seoul Infra (`seoul-moment/infra`)

모먼트서울(Moment Seoul)의 **OCI OKE (`linux/arm64`) + ArgoCD GitOps** 인프라 매니페스트 저장소입니다.

## 아키텍처 개요

- **클러스터:** OCI OKE (`linux/arm64`, Ampere)
- **GitOps:** ArgoCD (단일 통합 Application `moment-seoul`, 루트 `kustomization.yaml`)
- **네임스페이스:** `moment-seoul` (ArgoCD는 `argocd`)
- **스토리지:** OCI Block Volume (`storageClassName: oci-bv-retain`, `reclaimPolicy: Retain`, MySQL 50Gi / SeaweedFS 50Gi), Redis `emptyDir`
- **Ingress / TLS:** `ingress-nginx` + `cert-manager` (Let's Encrypt HTTP-01)
- **컨테이너 레지스트리:** GHCR (Public)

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
└── ingress/                        # api / web / images / grafana Ingress 매니페스트
    └── argocd/                     # ArgoCD Ingress & argocd-cmd-params-cm
```

## CD 연동 규약

### 트리거

- `seoul-moment/backend`의 `.github/workflows/cd.yml`은 **`v*` 태그 push** 또는 **수동 실행(`workflow_dispatch`)** 때만 동작합니다. `main` 머지만으로는 배포되지 않습니다.
- CD는 테스트를 다시 실행한 뒤 이미지를 빌드해 GHCR에 `<태그명>` 태그로 push하고, `apps/backend/kustomization.yaml`의 `newTag`를 **태그명 그대로**(예: `v0.1.1`) 갱신합니다.
- ArgoCD가 이 infra 레포의 변경을 감지해 클러스터에 동기화합니다.
- `apps/frontend/kustomization.yaml`도 같은 구조로 준비되어 있습니다.

### 릴리스 태그 규칙

배포 대상을 명확히 하기 위해 아래 규칙을 지킵니다.

1. **태그는 `main`에 머지된 커밋에만 찍습니다.** feature 브랜치나 머지되지 않은 커밋에는 태그를 찍지 않습니다.
2. **태그를 찍기 전에 해당 커밋의 CI가 통과했는지 확인합니다.** CD는 CI 결과를 확인하지 않고 테스트를 다시 돌리기만 하므로, CI 통과 여부는 사람이 확인해야 합니다.
3. **버전은 SemVer `vMAJOR.MINOR.PATCH` 형식을 씁니다.** (예: 버그 수정 `v0.1.2`, 기능 추가 `v0.2.0`)
4. **이미 push한 태그는 옮기거나 다시 쓰지 않습니다.** 잘못 배포했다면 수정 커밋을 `main`에 머지한 뒤 새 버전 태그를 찍습니다.
5. **수동 실행(`workflow_dispatch`)은 긴급 재배포나 롤백에만 씁니다.**

```bash
git switch main && git pull
# 최신 main 커밋의 CI 통과 여부를 확인한 뒤
git tag -a v0.1.2 -m "release: v0.1.2"
git push origin v0.1.2
```

### 롤백

`apps/backend/kustomization.yaml`의 `newTag`를 이전 릴리스 태그로 되돌리는 커밋을 이 레포에 push하면 ArgoCD가 이전 이미지로 동기화합니다.
