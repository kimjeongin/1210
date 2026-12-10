# ☸️ Certified Kubernetes Administrator (CKA) 학습 정리 노트

> **강의 기준:** Mumshad Mannambeth - *Certified Kubernetes Administrator (CKA) with Practice Tests*
>
> **정리 범위:** Section 8 (Storage), Section 9 (Networking), Section 14 (Troubleshooting)

## 📑 목차

1. [Section 8: Storage (스토리지)](#1-section-8-storage-스토리지)
2. [Section 9: Networking (네트워킹)](#2-section-9-networking-네트워킹)
3. [Section 14: Troubleshooting (트러블슈팅)](#3-section-14-troubleshooting-트러블슈팅)
4. [실전 명령어 치트시트 (Quick Reference)](#4-실전-명령어-치트시트-quick-reference)

## 1. Section 8: Storage (스토리지)

컨테이너의 일시적인(Ephemeral) 파일 시스템 한계를 극복하고, 파드(Pod) 재시작 및 재스케줄링 이후에도 데이터를 영구적으로 보존하기 위한 리소스 구조를 다룹니다.

### 1.1 핵심 개념 요약

* **Volume:** 파드 생명주기와 함께하는 기본 스토리지 단위 (`emptyDir`, `hostPath` 등). 컨테이너가 재시작되어도 파드가 유지되는 한 데이터 보존.
* **PersistentVolume (PV):** 클러스터 관리자가 프로비저닝하거나 스토리지 클래스를 통해 동적 생성된 클러스터 수준의 스토리지 리소스.
* **PersistentVolumeClaim (PVC):** 사용자가 스토리지를 요청하는 명세서(용량, AccessMode 지정). 조건에 맞는 PV와 `1:1`로 바인딩(Bound)됨.
* **StorageClass (SC):** 스토리지의 등급/유형을 정의하며, PVC 생성 시 PV를 자동으로 생성해 주는 동적 프로비저닝(Dynamic Provisioning)의 핵심.

### 1.2 Access Modes 및 Reclaim Policy

| 구분 | 옵션 | 설명 |
| :--- | :--- | :--- |
| **Access Modes** | `ReadWriteOnce` (RWO) | 단일 노드에서 읽기/쓰기 마운트 가능 |
| | `ReadOnlyMany` (ROX) | 다수 노드에서 읽기 전용 마운트 가능 |
| | `ReadWriteMany` (RWX) | 다수 노드에서 읽기/쓰기 동시 마운트 가능 |
| **Reclaim Policy** | `Retain` | PVC 삭제 후에도 PV와 데이터 유지 (수동 정리 필요) |
| | `Delete` | PVC 삭제 시 PV 및 연결된 외부 스토리지 볼륨 함께 삭제 |

### 1.3 실전 구성 예시 (PVC & Pod 마운트)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: web-app
spec:
  containers:
    - name: nginx
      image: nginx
      volumeMounts:
        - mountPath: "/usr/share/nginx/html"
          name: app-storage
  volumes:
    - name: app-storage
      persistentVolumeClaim:
        claimName: app-pvc
```

## 2. Section 9: Networking (네트워킹)

CKA 시험에서 출제 비중이 가장 높고 트러블슈팅 문제가 빈번하게 출제되는 핵심 영역입니다.

### 2.1 클러스터 네트워킹 모델 및 CNI

* **쿠버네티스 네트워크 기본 원칙:**
  1. 모든 파드는 NAT 없이 고유한 IP를 통해 서로 통신할 수 있어야 함.
  2. 모든 노드는 NAT 없이 모든 파드와 통신할 수 있어야 함.
* **CNI (Container Network Interface):** Calico, Flannel, Weave Net 등의 플러그인이 파드 간 오버레이 네트워크 및 IP 할당을 담당.
  * *트러블슈팅 포인트:* CNI 설정 파일 경로는 `/etc/cni/net.d/`, 바이너리 경로는 `/opt/cni/bin/`.

### 2.2 Service 및 Ingress

* **Service 타입 비교:**
  * `ClusterIP`: 클러스터 내부 통신용 기본 서비스 타입.
  * `NodePort`: 모든 워커 노드의 특정 포트(`30000-32767`)를 개방해 외부 트래픽을 서비스로 전달.
  * `LoadBalancer`: 클라우드 환경에서 외부 로드밸런서를 프로비저닝하여 트래픽 분산.
* **Ingress:** L7(HTTP/HTTPS) 레벨의 라우팅을 제공하며, 단일 진입점(Ingress Controller)을 통해 호스트명(`host`)이나 경로(`path`) 기반으로 여러 서비스에 트래픽을 분기.
  * *주의사항:* `pathType` (`Prefix`, `Exact`, `ImplementationSpecific`) 명시 필수.

### 2.3 CoreDNS & 서비스 디스커버리

* 파드는 클러스터 내 다른 서비스를 호출할 때 IP 대신 DNS 이름을 사용함.
* **FQDN 형식:** `<service-name>.<namespace>.svc.cluster.local`
* 동일 네임스페이스 내에서는 `<service-name>`만으로 질의 가능.
* CoreDNS 파드는 `kube-system` 네임스페이스에서 동작하며, 설정은 `coredns` ConfigMap에서 관리.

### 2.4 NetworkPolicy (네트워크 정책)

* 파드 간 인바운드(`Ingress`) 및 아웃바운드(`Egress`) 트래픽을 제어하는 방화벽 역할.
* **기본 동작:** 정책이 하나도 없으면 모든 트래픽 허용(Allow All). 특정 파드를 `podSelector`로 지정하는 순간, 명시적으로 허용된 트래픽 외에는 모두 차단됨.
* **주의 포인트:** `from` 배열 내부에서 `-` (하이픈) 유무에 따라 **OR 조건**과 **AND 조건**이 갈림.

```yaml
# OR 조건 (해당 네임스페이스이거나 OR 해당 파드 라벨인 경우)
from:
  - namespaceSelector:
      matchLabels:
        env: prod
  - podSelector:
      matchLabels:
        role: frontend

# AND 조건 (해당 네임스페이스이면서 AND 해당 파드 라벨인 경우)
from:
  - namespaceSelector:
      matchLabels:
        env: prod
    podSelector:
      matchLabels:
        role: frontend
```

## 3. Section 14: Troubleshooting (트러블슈팅)

CKA 시험 전체 배점의 **30%**를 차지하는 가장 중요한 영역으로, 애플리케이션 장애, 컨트롤 플레인 장애, 워커 노드 장애, 네트워크 장애를 체계적으로 진단하고 복구하는 과정을 다룹니다.

### 3.1 애플리케이션 장애 (Application Failure)

* **진단 순서:** `Web/Frontend` -> `Service` -> `Pod/Deployment` -> `DB/Backend` 계층 순으로 연결 상태 점검.
* **주요 원인 및 확인 포인트:**
  * **Service와 Pod 라벨 불일치:** `kubectl get ep <service-name>`으로 `ENDPOINTS`가 `<none>`인지 확인 후, Service의 `selector`와 Pod의 `labels` 대조.
  * **포트 불일치:** Service의 `targetPort`와 컨테이너의 `containerPort` 일치 여부 확인.
  * **Pod 상태 이상 (`CrashLoopBackOff`, `ImagePullBackOff`):**
    * `kubectl describe pod <pod-name>`의 `Events` 섹션 확인.
    * `kubectl logs <pod-name> --previous`로 크래시 직전 컨테이너 로그 확인.

### 3.2 컨트롤 플레인 장애 (Control Plane Failure)

* **핵심 컴포넌트 점검:** `kube-apiserver`, `kube-scheduler`, `kube-controller-manager`, `etcd`가 `kube-system` 네임스페이스에서 정상 동작 중인지 확인.
* **Static Pod 매니페스트 점검 (`/etc/kubernetes/manifests/`):**
  * `kube-apiserver`가 죽어 `kubectl` 명령이 먹통일 때는 노드에 SSH 접속 후 컨테이너 런타임(`crictl ps -a`, `crictl logs <container-id>`)으로 직접 로그 확인.
  * 매니페스트 YAML 내 명령어 플래그 오타(예: `--etcd-cafile` 경로 오류, `--service-cluster-ip-range` 불일치 등) 수정 시 `kubelet`이 자동으로 파드를 재기동함.

### 3.3 워커 노드 장애 (Worker Node Failure)

노드 상태가 `NotReady`일 때 해당 워커 노드에 SSH로 접속하여 아래 순서대로 점검합니다.

1. **시스템 리소스 확인:** `top`, `df -h`, `free -m`으로 디스크 풀(DiskPressure) 및 메모리 부족 확인.
2. **Kubelet 서비스 상태 점검:**
   ```bash
   systemctl status kubelet
   journalctl -u kubelet -n 50 --no-pager
   ```
   * 중지되어 있다면 `systemctl start kubelet` 및 `systemctl enable kubelet` 실행.
   * 인증서 경로 오류나 Config 파일(`/var/lib/kubelet/config.yaml`, `/etc/kubernetes/kubelet.conf`) 내 잘못된 API 서버 주소/포트 수정.
3. **컨테이너 런타임(`containerd`) 상태 점검:**
   ```bash
   systemctl status containerd
   ```

### 3.4 네트워크 장애 (Network Failure)

* **CNI 플러그인 미설치/오류:** `kube-system` 네임스페이스 내 CNI 파드(Calico, Flannel 등)가 정상 기동 중인지 확인. 미설치 시 파드가 `ContainerCreating` 상태에 머무르며 IP를 할당받지 못함.
* **kube-proxy 장애:** `kube-proxy` DaemonSet 파드가 모든 노드에서 정상 실행 중인지, ConfigMap의 설정 경로가 올바른지 확인.
* **CoreDNS 장애:** 파드 내부에서 서비스 이름 도메인 질의 실패 시 `kube-system`의 `coredns` 파드 상태 및 `coredns` ConfigMap 설정 확인.

### 3.5 트러블슈팅 실전 체크리스트

* [ ] 서비스 접속이 안 될 때 `kubectl get endpoints <svc-name>`을 가장 먼저 확인했는가?
* [ ] `kubectl` 명령어가 응답하지 않을 때 `/etc/kubernetes/manifests/`의 Static Pod YAML 오타와 `crictl logs`를 확인했는가?
* [ ] 워커 노드 `NotReady` 시 `systemctl status kubelet`과 `journalctl -u kubelet` 로그를 확인했는가?
* [ ] 설정 파일(`/etc/kubernetes/...` 또는 `/var/lib/kubelet/...`) 수정 후 데몬 재시작(`systemctl daemon-reload && systemctl restart kubelet`)을 수행했는가?

## 4. 실전 명령어 치트시트 (Quick Reference)

```bash
# 1. 빠른 YAML 템플릿 생성
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
kubectl create deployment web --image=nginx --replicas=3 --dry-run=client -o yaml > deploy.yaml
kubectl expose pod nginx --port=80 --target-port=80 --type=NodePort --dry-run=client -o yaml > svc.yaml

# 2. 트러블슈팅 핵심 진단 명령어
kubectl get endpoints <service-name>                # 서비스-파드 매핑 여부 즉시 확인
kubectl logs <pod-name> -c <container-name> --previous  # 재시작된 컨테이너 이전 로그 확인
crictl ps -a && crictl logs <container-id>          # API 서버 다운 시 컨트롤 플레인 컨테이너 로그 확인
journalctl -u kubelet -n 100 --no-pager             # 워커 노드 kubelet 상세 에러 로그 확인

# 3. PV 용량 순 정렬 출력 (JSONPath 활용)
kubectl get pv --sort-by=.spec.capacity.storage

# 4. 파드 내부에서 DNS 및 서비스 연결 테스트
kubectl run tmp-shell --rm -i --tty --image nicolaka/netshoot -- /bin/bash
```
