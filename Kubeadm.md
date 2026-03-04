# Devths Kubernetes(Kubeadm) 오케스트레이션 설계

## 1. 도입 배경 및 가설: 왜 Kubernetes(Kubeadm)인가

Devths 서비스는 개인 포트폴리오 기반 채용 플랫폼으로 커뮤니티, 채팅, AI 챗봇, 캘린더 기능을 포함한 다수의 서비스로 구성됨.

초기에는 Docker 기반 서비스와 AWS Auto Scaling Group을 활용하여 인스턴스 단위 확장을 수행하는 구조(V2)로 운영함.

그러나 실시간 채팅과 AI 추론이 결합된 서비스 특성상 트래픽 스파이크 대응, 배포 안정성, 리소스 효율성 측면에서 인프라 구조적 한계가 발생함.

이를 해결하기 위해 **컨테이너 단위 오케스트레이션 시스템인 Kubernetes를 도입하고, kubeadm 기반 클러스터를 직접 구축하여 서비스 확장성과 운영 안정성을 확보하는 것을 목표로 함.**
<br>

### 1.1 ASG 기반 분리형 인스턴스(V2) 환경의 한계

기존 인프라는 다음과 같은 구조로 운영됨.

- Frontend (Next.js)
- Backend API (Spring Boot)
- Chat Server (WebSocket)
- AI API (FastAPI / vLLM)

각 서비스는 독립적인 EC2 Auto Scaling Group으로 운영되어 트래픽 증가 시 인스턴스 단위 확장을 수행함.

하지만 이 구조는 다음과 같은 한계를 가지게 됨.

**VM 단위 확장의 구조적 지연**

Auto Scaling Group을 통한 확장은 EC2 인스턴스 생성 → OS 부팅 → 애플리케이션 실행까지 최소 3~5분이 소요됨.

실시간 트래픽 스파이크 상황에서는 즉각적인 확장이 불가능하여 서비스 지연이나 장애로 이어질 가능성이 높음.

**비효율적인 자원 확장**

AI 서비스는 평시 메모리 사용량이 80% 이상을 차지하는 메모리 집약적 워크로드임.

컨테이너 하나를 추가해야 하는 상황에서도 전체 EC2 인스턴스를 생성해야 하므로 비용과 자원 효율이 크게 저하됨.

**배포 시 연결 단절 문제**

기존 방식에서는 인스턴스 교체나 컨테이너 재시작 과정에서 기존 연결이 종료됨.

특히 WebSocket 기반 채팅이나 AI 스트리밍 응답의 경우 배포 시 사용자 연결이 끊어지는 문제가 발생함.

이러한 문제는 서비스 성장 이후 운영 안정성에 직접적인 영향을 주기 때문에, **컨테이너 단위 자동 복구와 초단위 확장이 가능한 오케스트레이션 시스템이 필요함.**
<br>

### 1.2 Kubernetes 도입 가설 및 기대 효과

Devths 인프라는 다음과 같은 가설을 기반으로 Kubernetes 도입을 설계함.

**가설 1. 컨테이너 단위 초단위 스케일링**

VM 확장이 아닌 **Pod 단위 확장(HPA)** 을 적용함.

이미 확보된 워커 노드 자원을 활용하여 초단위로 파드를 복제함으로써 트래픽 스파이크를 즉각적으로 방어할 수 있음.

**가설 2. 메모리 집약적 워크로드의 안정적 복구**

AI 서비스에 Resource Request와 Limit을 설정하여 메모리 사용량을 통제함.

OOM 발생 시 전체 인스턴스가 다운되는 것이 아니라 **해당 파드만 재시작(Self-Healing)** 되도록 설계함.

이를 통해 장애 복구 시간을 크게 단축할 수 있음.

**가설 3. 무중단 배포 구현**

Readiness Probe를 활용하여 새 버전 파드가 완전히 준비된 후 트래픽을 전환함.

이를 통해 배포 과정에서 WebSocket 연결 단절이나 스트리밍 중단을 방지함.

결과적으로 Kubernetes 도입을 통해 다음과 같은 효과를 기대함.

- 초단위 확장 가능한 서비스 구조 확보
- 장애 발생 시 자동 복구(Self-Healing)
- 무중단 롤링 배포
- 리소스 단위 확장으로 비용 효율 향상
<br>

### 1.3 오케스트레이션 도구 비교 및 kubeadm 채택 이유

Kubernetes 도입 과정에서 ECS, EKS, kubeadm 기반 Kubernetes를 비교 검토함.

**ECS 대비 Kubernetes 선택**

ECS는 AWS에 종속되는 구조로 멀티 클라우드나 온프레미스 확장성이 제한됨.

반면 Kubernetes는 글로벌 오픈소스 표준으로 다양한 인프라 환경에서 동일한 운영 모델을 유지할 수 있음.

**EKS 대비 kubeadm 선택**

EKS는 관리형 Kubernetes 서비스로 운영 부담이 적다는 장점이 있음.

하지만 Control Plane 내부 동작이 블랙박스 형태로 제공되어 네트워크 정책이나 클러스터 구성의 세밀한 제어가 어려움.

Devths 서비스는 다음과 같은 이유로 kubeadm 기반 클러스터를 선택함.

- 네트워크 정책(L3/L4) 세밀 제어 필요
- CNI 및 클러스터 네트워크 커스터마이징 필요
- 인프라 운영 구조를 직접 제어하여 기술 이해도 확보

따라서 **운영 복잡성을 감수하더라도 인프라 주도권 확보를 위해 kubeadm 기반 Kubernetes 클러스터를 구축하는 전략을 채택함.**

---
<br>

# 2. 오케스트레이션 도입 전략

## 2.1 서비스 워크로드 분류

Devths 서비스 워크로드는 Stateless와 Stateful로 구분하여 운영 전략을 다르게 가져감.

Stateless 서비스는 확장성과 자동 복구를 최우선으로 두고 Kubernetes 내부에서 운영함.

Stateful 서비스는 데이터 안정성과 백업·복구 체계를 고려하여 외부 관리형 서비스로 운영함.

### Stateless 서비스

다음 서비스는 Stateless 워크로드로 정의함.

- Web Server (Next.js)
- Backend API (Spring Boot)
- Chat Server (WebSocket)
- AI API (FastAPI)

Chat Server는 WebSocket 연결 상태를 가지지만 메시지 저장은 Redis에 의존하므로 서버 내부에 영속 상태를 두지 않는 구조로 설계함.

AI API 역시 요청 처리와 모델 호출만 담당하는 Stateless 구조로 구성함.

### Stateful 서비스

다음 서비스는 Stateful 워크로드로 정의함.

- Database (RDS)
- Cache (Redis / ElastiCache)
- Vector DB

이 서비스들은 데이터 안정성과 백업 체계가 핵심이므로 Kubernetes 외부에서 관리형 서비스로 운영함.

---
<br>

## 2.2 Kubernetes 클러스터 내부 배치 전략

Kubernetes 클러스터 내부에는 **빠른 확장과 자동 복구가 필요한 Stateless 서비스만 배치함.**

각 서비스는 Deployment 단위로 분리하고 독립적인 HPA 정책을 적용함.

- Web Server (Next.js)
- Backend API (Spring Boot)
- Chat Server (WebSocket)
- AI API (FastAPI)

이 구조는 서비스 간 리소스 충돌을 방지하고 장애 발생 시 영향 범위를 최소화함.

---
<br>

## 2.3 클러스터 외부 관리형 서비스 전략

데이터 계층은 Kubernetes 클러스터 외부 관리형 서비스를 사용하여 운영 안정성을 확보함.

클러스터 내부 장애와 무관하게 데이터 계층이 유지되도록 설계하여 서비스 전체 장애 가능성을 줄임.

**Database**

RDS MySQL을 단일 소스로 운영함.

트랜잭션 정합성과 백업·복구 체계를 안정적으로 유지하기 위함임.

**Cache**

ElastiCache Redis를 사용하여 채팅 메시지 브로커, 세션 저장, 큐 처리를 담당하도록 설계함.

**Vector DB**

초기에는 관리형 Vector DB 서비스를 사용하여 운영 복잡도를 낮춤.

서비스 성장 이후 비용 최적화 필요 시 StatefulSet 기반 내부 운영으로 이전 가능하도록 설계함.

---
<br>

# 3. Kubernetes 클러스터 아키텍처 설계

## 3.1 전체 시스템 아키텍처

Devths 전체 아키텍처는 다음과 같은 3계층 구조로 설계함.

- 외부 트래픽 계층
- Kubernetes 애플리케이션 계층
- 외부 데이터 계층

Kubernetes 내부에서는 Ingress Controller를 단일 진입점으로 사용하여 트래픽 라우팅을 수행함.

```mermaid
flowchart LR
  U --> ALB[AWS NLB]

  ALB --> NP[NodePort]
  NP --> ING[Nginx Ingress]

  subgraph Kubernetes
    ING --> WEB[Next.js]
    ING --> API[Spring Boot]
    ING --> CHAT[Chat Server]
    ING --> AIAPI[FastAPI]
  end

  API --> RDS[(RDS)]
  API --> REDIS[(Redis)]
  CHAT --> REDIS
  AIAPI --> VDB[(Vector DB)]
```

---
<br>

## 3.2 Kubernetes 클러스터 토폴로지

프로덕션 환경 기준 클러스터는 다음 구조로 설계함.

- Control Plane 1대
- Worker Node 3대

Worker Node를 분산 배치하여 노드 장애 발생 시 서비스가 자동으로 재배치되도록 설계함.

---
<br>

## 3.3 노드 역할 정의

### Control Plane

Control Plane은 클러스터 상태 관리, 스케줄링, 컨트롤러 동작을 담당함.

애플리케이션 워크로드는 Control Plane에 배치하지 않는 것을 원칙으로 함.

### Worker Node

Worker Node는 Web, API, Chat, AI API 같은 일반 워크로드를 실행함.

Ingress Controller 역시 Worker Node에서 실행하도록 구성함.

---
<br>

# 4. 리소스 설계 및 확장 전략

## 4.1 서비스별 Pod Resource 설계

| 서비스 | Replicas | CPU Req | Mem Req | CPU Limit | Mem Limit |
| --- | --- | --- | --- | --- | --- |
| Web | 0 | 0m | 0Mi | 0m | 0Mi |
| Backend | 0 | 0m | 0Gi | 0m | 0Gi |
| Chat | 0 | 0m | 0Gi | 0m | 0Gi |
| AI API | 0 | 0m | 0Gi | 0m | 0Gi |

실제 운영 시 부하 테스트 결과를 기반으로 값을 조정함.

---
<br>

## 4.2 HPA 기반 확장 전략

서비스 특성에 따라 확장 기준을 다르게 설정함.

- Web → CPU 사용량 기준 확장
- Backend → CPU + RPS 기준 확장
- Chat → 메모리 및 WebSocket 연결 수 기준 확장
- AI API → CPU 및 요청 큐 길이 기준 확장

스케일 업은 빠르게, 스케일 다운은 느리게 설정하여 확장 플랩핑을 방지함.

---
<br>

## 4.3 Node Autoscaling 전략

Cluster Autoscaler를 활용하여 노드 확장을 자동화함.

- General Worker 최소 3대 / 최대 10대
- GPU Worker 최소 1대 / 최대 3대

Pending Pod 발생 시 자동으로 노드를 확장하도록 구성함.

---
<br>

# 5. Kubernetes 네트워크 설계

### 5.1 CNI 선택

CNI는 **Cilium 기반 네트워크**를 선택함.
| **구분** | **주요 기술** | **정책 제어**  | **관측 능력**  | **장점** | **단점** |
| --- | --- | --- | --- | --- | --- |
| **Flannel** | VXLAN (L3 Overlay) | - | 로그 의존 | 설치와 운영이 가장 단순함 | 보안 정책이 거의 없고 확장 시 성능 저하 |
| **Calico** | BGP / **IPIP (오버레이 네트워크)** | L3-L4 정책 | 로그 의존 | 가장 검증된 정책 성숙도와 이식성 | BGP 설정 시 운영 복잡도 증가 가능성 |
| **Cilium (선택)** | **eBPF** | L3-L7 정책 지원 | **Hubble** UI | eBPF 기반 고성능 및 세밀한 보안 | 커널 버전 요구사항 및 높은 학습 곡선 |

선정 이유는 다음과 같음.
- eBPF 기반 고성능 네트워크
- L7 수준 Network Policy 지원
- Hubble 기반 네트워크 트래픽 가시화 가능

이 구조는 서비스 장애 발생 시 네트워크 흐름 분석을 빠르게 수행할 수 있도록 지원함.

---
<br>

### 5.2 Ingress Controller 설계

Ingress Controller는 Nginx Ingress Controller를 기본 선택으로 함.

선정 이유는 WebSocket 지원과 설정 유연성이 높고, Ingress 리소스로 라우팅과 인증 정책을 표준화하기 용이하기 때문임.

외부 로드밸런서와의 연결은 NodePort 방식으로 단순화하여 kubeadm 환경에서도 예측 가능한 동작을 확보함.

WebSocket은 idle timeout과 keepalive 정책이 서비스 품질에 직접 영향을 주므로, Ingress 레벨에서 타임아웃 정책을 표준값으로 고정하는 운영이 필요함.

<br>

### 5.3 API Gateway와 Ingress 비교

Ingress는 Kubernetes 내부로 유입되는 L7 라우팅과 기본적인 인증·레이트리밋을 담당하는 역할로 정의함.

API Gateway는 인증, 과금, 개발자 포털, 외부 공개 API 관리 같은 확장 기능을 제공하는 별도 계층으로 정의함.

Devths의 초기 단계에서는 트래픽 진입점 표준화와 운영 단순성이 우선이므로 Ingress 중심으로 설계함.

외부 파트너 연동과 공개 API가 커지면 API Gateway 도입을 확장 전략으로 두고, 내부 라우팅 표준은 Ingress로 유지하는 방향을 채택함.