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
│   └── application.yaml            # 단일 ArgoCD Application (moment-seoul)
├── infra/                          # Namespace, StorageClass & Let's Encrypt ClusterIssuer (DNS-01)
├── platform/
│   └── ingress-nginx/values.yaml   # ingress-nginx Helm values (ArgoCD 미관리, helm upgrade로 적용)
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

## Cloudflare 구성

모든 도메인은 Cloudflare 프록시(주황 구름)를 거쳐 OCI LB로 들어옵니다.

```text
User ─HTTPS─▶ Cloudflare (WAF/DDoS) ─HTTPS─▶ OCI LB (Cloudflare IP만 허용) ─▶ ingress-nginx
```

| 구성 요소 | 설정 | 위치 |
| --- | --- | --- |
| SSL/TLS 모드 | **Full (strict)** | Cloudflare 대시보드 |
| 원본 인증서 | Let's Encrypt **DNS-01** (Cloudflare API 토큰) | `infra/cluster-issuer.yaml` |
| LB 접근 제한 | `loadBalancerSourceRanges` = Cloudflare IPv4 대역 | `platform/ingress-nginx/values.yaml` |
| 실제 사용자 IP | `CF-Connecting-IP` 헤더 (LB 서브넷 · Cloudflare 대역만 신뢰), `externalTrafficPolicy: Local` | `platform/ingress-nginx/values.yaml` |
| 관리 UI 보호 | Cloudflare Access (ArgoCD · Grafana · SeaweedFS Filer UI) | Cloudflare Zero Trust |

### 적용 순서

순서를 지키지 않으면 인증서 발급이나 접속이 끊길 수 있습니다.

1. **DNS 이전:** 서비스 도메인(과 같은 LB를 쓰는 raillo 도메인)을 Cloudflare에 추가하고 네임서버를 변경합니다. 이 단계에서는 레코드를 **DNS only(회색 구름)** 로 둡니다.
2. **API 토큰 Secret 생성:** 권한 `Zone:DNS:Edit`, `Zone:Zone:Read` (대상 존: 서비스 도메인, raillo 도메인)
   ```bash
   kubectl create secret generic cloudflare-api-token -n cert-manager --from-literal=api-token=<TOKEN>
   ```
3. **ClusterIssuer DNS-01 전환:** 이 레포 변경을 `main`에 머지하면 ArgoCD가 동기화합니다. `raillo-issuer`는 이 레포 밖 리소스이므로 같은 방식(`dnsZones`에 raillo 도메인 지정)으로 직접 수정합니다.
4. **갱신 확인:** 인증서 하나를 강제 갱신해 DNS-01이 동작하는지 확인합니다.
   ```bash
   cmctl renew -n moment-seoul web-momentseoul-tls
   kubectl get certificate -A
   ```
5. **프록시 활성화:** Cloudflare에서 레코드를 **Proxied(주황 구름)** 로 바꾸고 SSL 모드를 **Full (strict)** 로 설정합니다.
6. **ingress-nginx 업그레이드:** LB를 Cloudflare 대역으로 제한하고 real IP를 설정합니다.
   ```bash
   helm upgrade ingress-nginx ingress-nginx/ingress-nginx -n ingress-nginx \
     --version 4.15.1 -f platform/ingress-nginx/values.yaml
   ```
   적용 후 OCI 콘솔에서 LB 서브넷 Security List에 Cloudflare 대역 규칙이 추가됐는지 확인하고, **`0.0.0.0/0` → 80/443 규칙은 삭제**합니다(규칙은 합집합이라 남아 있으면 전부 열립니다). LB IP로 직접 접속하면 타임아웃되어야 정상입니다.
7. **Cloudflare Access:** ArgoCD, Grafana, SeaweedFS Filer UI 도메인에 Access 애플리케이션을 만들어 팀원만 접근하도록 합니다.

> Cloudflare IP 대역이 바뀌면 `platform/ingress-nginx/values.yaml`의 두 목록(`proxy-real-ip-cidr`, `loadBalancerSourceRanges`)을 함께 갱신합니다. 출처: <https://www.cloudflare.com/ips/>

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
