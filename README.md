# ☸️ Certified Kubernetes Administrator (CKA) 학습 정리 노트

> **강의 기준:** Mumshad Mannambeth - *Certified Kubernetes Administrator (CKA) with Practice Tests*  
> **정리 범위:** Section 8 (Storage), Section 9 (Networking), Section 14 (Mock Exams)

---

## 📑 목차
1. [Section 8: Storage (스토리지)](#1-section-8-storage-스토리지)
2. [Section 9: Networking (네트워킹)](#2-section-9-networking-네트워킹)
3. [Section 14: Mock Exams (모의고사 및 실전 팁)](#3-section-14-mock-exams-모의고사-및-실전-팁)
4. [실전 명령어 치트시트 (Quick Reference)](#4-실전-명령어-치트시트-quick-reference)

---

## 1. Section 8: Storage (스토리지)

컨테이너의 일시적인(Ephemeral) 파일 시스템 한계를 극복하고, 파드(Pod) 재시작 및 재스케줄링 이후에도 데이터를 영구적으로 보존하기 위한 리소스 구조를 다룹니다.

### 1.1 핵심 개념 요약
* **Volume:** 파드 생명주기와 함께하는 기본 스토리지 단위 (`emptyDir`, `hostPath` 등). 컨테이너가 재시작되어도 파드가 유지되는 한 데이터 보존.
* **PersistentVolume (PV):** 클러스터 관리자가 프로비저닝하거나 스토리지 클래스를 통해 동적 생성된 클러스터 수준의 스토리지 리소스.
* **PersistentVolumeClaim (PVC):** 사용자가 스토리지를 요청하는 명세서(용량, AccessMode 지정). 조건에 맞는 PV와 `1:1`로 바인딩(Bound)됨.
* **StorageClass (SC):** 스토리지의 등급/유형을 정의하며, PVC 생성 시 PV를 자동으로 생성해 주는 **동적 프로비저닝(Dynamic Provisioning)**의 핵심.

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

---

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

---

## 3. Section 14: Mock Exams (모의고사 및 실전 팁)

실제 CKA 시험(120분)과 유사한 시나리오를 제한 시간 내에 해결하는 종합 훈련 섹션입니다.

### 3.1 모의고사 핵심 출제 패턴
1. **클러스터 트러블슈팅:**
   * Control Plane 컴포넌트(`kube-apiserver`, `kube-scheduler`, `kube-controller-manager`) Static Pod 매니페스트(`/etc/kubernetes/manifests/`) 오타 및 인증서 경로 오류 수정.
   * Worker Node `NotReady` 상태 해결 (`systemctl status kubelet`, `journalctl -u kubelet` 로그 확인).
2. **백업 및 복구 (`etcd`):**
   * `ETCDCTL_API=3` 환경변수를 사용해 스냅샷 생성(`snapshot save`) 및 복원(`snapshot restore`).
   * 복원 시 `--data-dir`을 새로운 디렉터리로 지정한 뒤 `/etc/kubernetes/manifests/etcd.yaml`의 `hostPath` 볼륨 경로 수정 필수.
3. **리소스 생성 및 JSONPath 활용:**
   * 명령형 커맨드(`kubectl run`, `kubectl create`, `kubectl expose`)와 `--dry-run=client -o yaml` 조합으로 YAML 작성 시간 단축.

### 3.2 시험 직전 체크리스트
- [ ] 문제 시작 전 반드시 지정된 클러스터 컨텍스트(`kubectl config use-context <context-name>`)로 전환했는가?
- [ ] `kubectl explain <resource>.spec` 명령어로 공식 문서 검색 없이 필드 구조를 빠르게 확인할 수 있는가?
- [ ] `NetworkPolicy`나 `Ingress` 작성 시 네임스페이스(`-n`)를 정확히 지정했는가?
- [ ] 리소스 생성 후 `kubectl get pods` / `kubectl describe`로 정상 기동(`Running`) 및 엔드포인트(`Endpoints`) 연결을 검증했는가?

---

## 4. 실전 명령어 치트시트 (Quick Reference)

```bash
# 1. 빠른 YAML 템플릿 생성
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
kubectl create deployment web --image=nginx --replicas=3 --dry-run=client -o yaml > deploy.yaml
kubectl expose pod nginx --port=80 --target-port=80 --type=NodePort --dry-run=client -o yaml > svc.yaml

# 2. Ingress 생성 명령어
kubectl create ingress simple-ing --rule="example.com/app=app-svc:80" --dry-run=client -o yaml > ing.yaml

# 3. PV 용량 순 정렬 출력 (JSONPath 활용)
kubectl get pv --sort-by=.spec.capacity.storage

# 4. 파드 내부에서 DNS 및 서비스 연결 테스트
kubectl run tmp-shell --rm -i --tty --image nicolaka/netshoot -- /bin/bash
```
