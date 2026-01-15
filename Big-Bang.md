<details open>
  <summary><b>목차</b> (펼치기/접기)</summary>

<br>

- [Big Bang 방식 수작업 배포 설계](#big-bang-방식-수작업-배포-설계)
  - [1. 도입 배경](#1-도입-배경)
    - [1-1. 빠른 MVP 출시](#1-1-빠른-mvp-출시)
    - [1-2. 적은 이용자 수에 따른 인스턴스 절약](#1-2-적은-이용자-수에-따른-인스턴스-절약)
    - [1-2-1. 사용자 지표 계산](#1-2-1-사용자-지표-계산)
    - [1-2-2. RPS 지표 계산](#1-2-2-rps-지표-계산)
  - [2. 배포 아키텍처 다이어그램 (V1 기준)](#2-배포-아키텍처-다이어그램-v1-기준)
  - [3. 개발 관련 설계](#3-개발-관련-설계)
    - [3-1. Devths 서비스 내 웹 서버 역할](#3-1-devths-서비스-내-웹-서버-역할)
    - [3-1-2. 웹 서버 종류 비교](#3-1-2-웹-서버-종류-비교)
    - [3-1-3. 우리 서비스에 맞는 웹 서버 선택 기준](#3-1-3-우리-서비스에-맞는-웹-서버-선택-기준)
    - [3-2. 사용되는 CPU/메모리 계산(성능 추산)](#3-2-사용되는-cpu메모리-계산성능-추산)
    - [3-3. 인스턴스 상세스펙 설계](#3-3-인스턴스-상세스펙-설계)
    - [3-4. 클라우드 종류 비교](#3-4-클라우드-종류-비교)
    - [3-5. VPC 및 서브넷 설계 원칙](#3-5-vpc-및-서브넷-설계-원칙)
    - [3-6. 서브도메인 매핑 정책](#3-6-서브도메인-매핑-정책)
  - [4. 배포 프로세스 설계](#4-배포-프로세스-설계)
    - [4-1. 배포 개요](#4-1-배포-개요)
    - [4-2. 담당자 역할](#4-2-담당자-역할)
    - [4-3. 배포 절차(Step-by-Step)](#4-3-배포-절차step-by-step)
    - [4-4. 예상 소요 시간 및 다운타임](#4-4-예상-소요-시간-및-다운타임)
    - [4-5. 배포 체크리스트](#4-5-배포-체크리스트)
    - [4-6. 배포 명령어 스크립트 작성](#4-6-배포-명령어-스크립트-작성)
    - [4-7. 배포 명령어 실행 위치 고려](#4-7-배포-명령어-실행-위치-고려)
    - [4-8. 배포 스크립트 작성](#4-8-배포-스크립트-작성)
    - [4-9. 롤백 스크립트 작성](#4-9-롤백-스크립트-작성)
  - [5. 한계점 및 추후 해결방안](#5-한계점-및-추후-해결방안)
    - [5-1. 배포 한계 분석 + 해결방안](#5-1-배포-한계-분석--해결방안)
    - [5-2. 복구 및 장애 대응 한계 분석 + 해결방안](#5-2-복구-및-장애-대응-한계-분석--해결방안)

</details>

<br>


## Big Bang 방식 수작업 배포 설계

> 💡 Big Bang 배포란? 모든 컴포넌트를 한 번에 수동으로 설치 및 배포하는 전략으로, 초기 서비스 개발 및 팀 숙련도 향상에 적합한 방식이다.
> 

---

## ✨ 1. 도입 배경

**1. 빠른 MVP 출시**

- 초기 단계에서는 **기능 완성도보다 사용자 피드백 확보와 문제 검증이 우선**
- 복잡한 자동화 체계 구축보다 **서비스 구조와 요청 흐름을 빠르게 검증할 수 있는 수작업 배포 방식을 채택**

<br>

**2. 적은 이용자 수에 따른 인스턴스 절약**

- Devths 서비스는  월 평균 활성 사용자 수(MAU) 약 200명 수준
- Devths 서비스는 현재 **DAU 약 40명, 평균 최대 동시접속자 3명 수준**으로 트래픽 자체가 낮음
- 단일 인스턴스 장애 발생 시에도 **영향을 받는 사용자 수가 극히 제한적이며, 업무 중단에 대한 사회적·금전적 비용이 낮음**
- 이로 인해 고가용성(HA)을 전제로 한 이중화·오토스케일링 구조는 현재 단계에서는 과잉 설계(over-engineering)로 판단
- 하지만, 배포 당일에만 내부 수강생의 이용으로 트래픽이 갑작스럽게 늘어날 가능성 고려해야함

<br>

**2-1. 사용자 지표 계산**

| 항목 | 값 | 근거 / 설명 |
| --- | --- | --- |
| MAU | 200명 | KTB 내부 150 + 디스콰이엇 50 |
| DAU | 40명 | DAU/MAU 20% (Mixpanel, a16z) |
| 평균 체류시간 | 10분 | SimilarWeb 원티드 데이터 |
| PCU | 3명 | (1일 총 방문자 수 * 평균 방문 지속시간) / (집중 사용시간) |
- 디스콰이엇 최근 프로젝트 클릭 수 기반 도출. (링크 기준 7일간 노출 30~50, 인기글 기준 약 250건 클릭)

>- 텍스트: 1KB 미만
>- 이미지: 2MB
>- 1인당 일일 페이지 조회 수: 약 5회 (평균 체류시간 10분 기준)
>    - 1인당 일일 게시글 조회 수: 약 10회 (평균 체류시간 10분 기준)
>    - 앱 실행 및 알림 확인: 1분(2PV)
>    - 채용 공고 및 피드 스캐닝, 일부 접속: 3분(3PV)
>    - AI 요약 분석 확인: 3분 (1PV)
>    - 커뮤니티, 캘린더: 2분 (4PV)
>- 1인당 AI 챗봇 호출 수: 6회 ([근거](https://www.jobkorea.co.kr/goodjob/tip/view?News_No=18800))
>    - 탐색: 1시간 (채용 플랫폼 등에서 지원할만한 공고를 탐색)
>        - AI 호출 약 3회(공고 분석, 기술스택 매칭 등)
>    - 서류 작성: 1.5시간(타겟 기업에 알맞게 이력서 및 자소서를 수정)
>        - AI 호출 약 3회 (초안 작성, 문법 교정 및 말 다듬기, 면접 예상 질문 분석)
>    - 지원 및 관리: 약 30분
>        - AI 호출 0회
>- 트래픽으로 인한 서버 다운은 피크타임에 발생함. 따라서 피크 타임 기준 동시접속자 산정
>    - 취준생, 활동 패턴 기준 하루 평균 4시간(240분) 정도 시간에 활동이 몰리는 것으로 가정
>- PCU = (1일 총 방문자 수 * 평균 방문 지속시간) / (집중 사용시간)
>    - 1일 총 방문자 : 200
>    - 평균 방문 지속시간: 10분
>    - 피크타임 부하
>        - 트래픽의 1/3이 해당 시간에 몰린다고 가정
>        - 피크 트래픽 계수 2.0으로 적용(평균 대비 최대 부하, [근거](https://medium.com/geekculture/estimating-peak-web-traffic-for-e-commerce-websites-25b7368c2051))
>    - 분당 평균 접속자: 2000분 / 1440분(하루) = 1.39
>    - 최대 동시 접속자: 1.39 * 2.0 = 2.78…명
>    - 약 3명

<br>

**2-2. RPS 지표 계산**

| 시나리오 | RPS(HTTP 총 요청) |
| --- | --- |
| **일 평균 (DAU=40 기준)** | **0.01 ~ 0.03** |
| **정상 피크타임 (PCU≈3)** | **0.15 ~ 0.30** |
| **이벤트 최대 부하 (배포일 PCU≈100)** | **5 ~ 10** |

<br>
RPS 산정(요청 수) 가정

- 사용자 1명 기준으로 1회 방문(평균 10분) 동안 약 10PV가 발생한다고 가정했습니다.
    - 앱 실행 및 알림 확인: 1분 (2PV)
    - 채용 공고 및 피드 스캐닝, 일부 접속: 3분 (3PV)
    - AI 요약 분석 확인: 3분 (1PV)
    - 커뮤니티, 캘린더: 2분 (4PV)
- 이를 페이지 단위 요청으로 환산하면 1분당 약 1PV(= 60초당 1PV) 수준의 행동 빈도라고 판단하였습니다.

<br>

**피크 타임** RPS 가정

평균적으로 하나의 페이지 당 약 3~6회의 HTTP 요청이 발생한다고 가정하였습니다.

- 정상 피크 타임 동시 접속자 수(PCU)를 3명으로 산정할 경우,
- `(3~6) × 3 / 60 ≒ 0.15~0.30 RPS`로 계산되었습니다.
이에 따라 정상 피크 타임 기준 HTTP RPS는 0.15~0.30 수준으로 판단하였습니다.

<br>

**최대 부하** RPS 가정

배포 일에는 부트캠프 내부 이벤트로 동시 접속자 수가 100명까지 증가할 수 있다고 가정하였습니다.

- `(3~6) × 100 / 60 ≒ 5~10 RPS`로 계산되었습니다.
- 이에 따라 이벤트 최대 부하 기준 HTTP RPS는 5~10 수준으로 판단하였습니다.

---

## 📂 2. 배포 아키텍처 다이어그램 (V1 기준)

<img width="932" height="845" alt="image" src="https://github.com/user-attachments/assets/e1af6242-7f56-4432-8db6-80bad38f1c30" />

- AWS의 단일 EC2
- 하나의 서버 내에서 프론트엔드, 백엔드, AI 서버, DB 동시 운영
- Nginx를 통한 서브도메인 기반 라우팅

<br>

---

## 🌐 3. 개발 관련 설계

### 3-1. Devths 서비스 내 웹 서버 역할

- `리버스 프록시 + TLS 종료 + 장기 연결(스트리밍) 처리가 핵심`
- 단일 인스턴스를 사용하기에 트래픽을 적절하게 분산해주는 리버스 프록시 기능 필요
- **TLS termination** 설정
- 챗봇 SSE(단방향 스트리밍 데이터 처리)를 위해서 keep-alive 연결 필요
    - 우리 서비스는 외부 API 이용이 3개 존재
    - keep-alive/스트리밍 연결에서는 네트워크 지연이 연결 처리 모델이 메모리·스레드 효율에 직결
- 정적 파일서빙
    - 프런트 빌드 산출물에 대한 정적 파일 서빙 하지만, PDF/이미지는 외부 저장소 이용하여 정적 파일 서빙 역할 축소

<br>

### 3-1-2. 웹 서버 종류 비교

> 점유율 상위 3개
> Cloudflare는 리버스 프록시/CDN 서비스이고 LiteSpeed는 유료 기반의 상용 서버라, 순수 오픈소스 기반의 자가 설치형 웹 서버(Self-hosted)들 위주로 비교
<img width="343" height="409" alt="image" src="https://github.com/user-attachments/assets/1254c1d8-68f3-4449-9c88-5f17f884b890" />

| 구분 | Apache | Microsoft IIS | ✅ Nginx |
| --- | --- | --- | --- |
| 연결 처리 방식 | 다중 처리 모듈을 사용하여 연결마다 프로세스/스레드(MPM: `prefork`/`worker`/`event`).<br>모듈 조합 유연 | Windows 커널/`HTTP.sys` 기반 + 워커 프로세스,<br>애플리케이션 풀(App Pool) | 이벤트 기반(비동기), 워커 프로세스 중심.<br>`keep-alive`/리버스 프록시에 강함 |
| CPU 사용 | 설정/MPM에 따라 편차.<br>동시성이 높은 곳에서 상대적으로 불리할 수 있음 | Windows 환경 최적화.<br>.NET/Windows 통합 시 효율적이나 리눅스 대비 오버헤드 가능 | 동시성이 높은 곳에서 효율적(컨텍스트 스위칭 적음) |
| 메모리 | 모듈/MPM에 따라 증가<br>(특히 `prefork`는 메모리 부담 커질 수 있음) | App Pool/모듈 구성에 따라 증가.<br>Windows 런타임/서비스 오버헤드 존재 | 비교적 적게 사용(대량 연결에 유리) |
| 프록시 서버 | **mod_proxy(ProxyPass 등)** 로 리버스 프록시 가능 | **URL Rewrite + ARR**로 리버스 프록시 구현 | 리버스 프록시/로드밸런서/TCP·UDP 프록시까지 지원 |
| 동시 연결성 | **event MPM이면 keep-alive 연결 효율↑**<br>(단, 설정 영향 큼) | `HTTP.sys` 큐 + 워커 프로세스 모델로 스케일 가능<br>(구성 의존) | 이벤트 기반으로 **동시 연결에 강한 편** |
| 장점 | - 프로세스 기반이기 때문에 한 요청이 서버의 다른 부분에 영향을 미치지 않아, 파일을 변경하지 않는 정적 콘텐츠 제공에 안정적<br>- 동적 컨텐츠 단독 처리 가능 | - Windows/AD/.NET/인증(Integrated Auth) 등 엔터프라이즈 통합 강점, GUI 운영 편의 | - Nginx는 모든 요청을 비동기적으로 처리<br>- I/O 작업(네트워크 요청, 데이터베이스 접근 등)을 더욱 빠르게 처리 |
| 단점 | - 설정 복잡해지기 쉬움<br>- 고동시성/리버스프록시 용도에서 Nginx 대비 무거울 수 있음 | - Windows 종속(비용/운영), 리눅스 기반 스택과의 일관성 떨어짐 | - 동적 컨텐츠 단독 처리 불가능하며, 프록시 위주 기능 수행 |


<br>

### 3-1-3. 우리 서비스에 맞는 웹 서버 선택 기준

---

**1. 동시 연결 처리 방식 (Scalability)**

우리 서비스의 핵심 기능인 챗봇은 연결을 끊지 않고 계속 유지해야 합니다.

| **시나리오** |  | **RPS** | **응답 시간 가정**  | **붙잡힌 스레드 개수**  | **CPU 부하 체감** |
| --- | --- | --- | --- | --- | --- |
| **정상 피크타임** | 평균 지연 | 0.3 | 0.5초 | **0.15 (1개 미만)** | 여유로움 |
|  | **외부 API 지연 (Worst)** | 0.3 | 5.0초 | 1.5 | 안정적 |
| **이벤트 최대 부하** | 평균 지연 | 10 | 0.5초 | **5.0** | 점유율 상승 시작 |
|  | **외부 API 지연 (Worst)** | 10 | 5.0초 | **50.0** | **스레드 폭증, 병목 발생** |

⇒ 이때부터 스레드/커넥션이 쌓이며 성능에 비해서 더 빨리 인스턴스가 죽을 수 있다고 판단했습니다.

- Apache(Event MPM)조차도 결국 대기 연결을 관리하는 리스너와 실제 처리를 위한 워커 스레드가 필요하여, 접속자가 늘어날수록 시스템 리소스를 선형적으로 잠식합니다.
- **Nginx**는 단 몇 개의 워커 프로세스만으로 수천 개의 SSE 연결을 이벤트 방식으로 가볍게 처리할 수 있어, 챗봇 서비스 확장에 가장 유리합니다.

<br>

**2. 자원의 효율 (Efficiency)**

우리 서비스의 상황은 `웹 서버까지 메모리가 많아야하는 여유가 없습니다.`  또한. 외부 API 응답 지연은 또한 우리 서비스의 위협 요소가 될 가능성이 있습니다.

- **Apache**는 외부 API 응답을 기다리는 동안 스레드가 '차단(Blocking)' 상태로 머물며 메모리를 붙잡고 있습니다. Worst 시나리오(RPS 10, 지연 5초) 발생 시 스레드가 폭발하며 서버가 즉시 중단될 수 있습니다.
- **Nginx**는 비동기 호출 후 응답이 올 때까지 다른 요청을 처리하므로, **특정 API의 지연이 전체 서버의 마비로 이어지는 것을 원천 차단**합니다.

<br>

3. 운영 리스크 관리 (Sustainability)

- **IIS**는 리눅스 환경과의 호환성 및 라이선스 비용 문제로 배제하였습니다.
- **Nginx**는 이미 "업계 표준"으로 자리 잡아, SSE 설정이나 프록시 타임아웃 튜닝 등 운영 이슈에 대해 검증된 해결책(Best Practice)을 찾을 수 있습니다.

⇒ 해당 기준을 바탕으로 Nginx를 선택하였습니다. ✅

<br>

### 3-2. 사용되는 CPU/메모리 계산(성능 추산)

<details>
<summary>EC2 실측 및 리소스 설계 상세 데이터 (Idle & Peak)</summary>

### 1. EC2 실측 데이터 (Idle 상태)
*실제로 EC2에서 각 프로세스를 실행하여 측정한 결과입니다.*
<img width="1645" height="777" alt="image" src="https://github.com/user-attachments/assets/51691a6d-a0ad-4ea0-8108-c0705ab8863e" />

<img width="1640" height="320" alt="image" src="https://github.com/user-attachments/assets/dcbfc464-8e17-4660-a262-1c1d7e258585" />

| 종류 | 점유율 (%) | 실사용 메모리 |
| :--- | :---: | :--- |
| **JAVA (Spring)** | 8.0 | **640 MB** (0.64GB) |
| **MySQL** | 5.2 | **416 MB** |
| **FastAPI** | 1.8 | **144 MB** |
| **NextJS** | 0.7 | **56 MB** |
| **Nginx** | 0.1 | **8 MB** |
| **총 합** | **-** | **약 1.2 GB** |

---


### 3. 분석 결론
- **메모리:** 피크 시 최대 **10.75GB**가 필요하여 물리 RAM(8GB)을 초과할 수 있습니다. 이를 방지하기 위해 **4GB 이상의 Swap 메모리** 설정과 Java/MySQL의 메모리 상한선(Limit) 튜닝이 필수적입니다.
- **배포 전략:** 빅뱅 배포 시 순간적인 리소스 폭발이 예상되므로, 서비스 간 **순차적 기동 스크립트** 적용을 권장합니다.

</details>

<details>
<summary>분석 기준 및 공식</summary>
<div markdown="1">

1. 메모리 분석 공식(JVM 기준)
    TotalProcessMemory 
    = Heap + Metaspace + (ThreadStackSize×ThreadCount) + DirectMemory + CodeCache + OHS(Overhead)
    
2. CPU 점유 산정: 트래픽 기반 추산(요청량 기준)
    - 초당 요청 수 * 요청당 CPU 소모량
    - 총 CPU 소모 = (각 API의 RPS * 평균 처리 시간)의 총 합

</div>
</details>

<br>

### V1: 단일 인스턴스

- 목표 트래픽: MAU 200명, PCU 3명( +이벤트성 피크 100명 )
- 구성: 웹서버 + 백엔드(Spring Boot) + AI 서버(fastAPI) + DB(MySQL)

**컴포넌트 별 리소스 분석**

Spring Boot 서버 

- 특성: I/O 이 많고 객체 생성/삭제(GC 발생) 빈번, AI 응답으로 인한 긴 텍스트 다수 생성됨.
- 메모리([참고](https://www.samsungsds.com/kr/insights/1232761_4627.html))
    - Heap 메모리 (생성된 객체 + 문자열 풀)
        - 트래픽 자체는 동시접속자 3~5정도로 낮음.
        - 너무 작으면 GC자주 발생 → 성능 저하
        - 응답 텍스트 전달 위해 여유공간 필요
        - JVM 기본 최소 256MB
        - 단순 API 서버 기준 약 512MB
        - 일반적인 Spring Boot 프로젝트 기준 750MB 이상
        
        ⇒ Spring Boot 고려하여 **여유 1GB 산정** 
        
    - Metaspace ([근거](https://docs.oracle.com/en/java/javase/17/gctuning/other-considerations.html))
        - 로드 된 클래스 메타데이터, static 변수
        - JVM 기본 초기 값12~20MB
        - Spring Boot 시작시 약 5000개 이상의 클래스 로딩
        
        **⇒ 100MB 산정**
        
    - Thread(Tomcat)([근거](https://tomcat.apache.org/tomcat-8.5-doc/config/http.html))
        - 기본 200개, 개당 약 1MB(64bit JVM 기본 값)
        - 피크 사용자 최대 100명이라고 가정, FastAPI와의 통신도 고려해 200개 스레드 유지
        **⇒ 총 200MB 산정 **
        
    - Code Cache([근거](https://docs.oracle.com/en/java/javase/11/tools/java.html#GUID-3B1CE181-CD30-4178-9602-230B800D4FAE))
        - JIT 컴파일러 반환 Native 코드, 자주 실행되는 메서드 캐싱
        **⇒ 기본 ~240MB**
    
    - Direct Memory([근거](https://docs.oracle.com/javase/8/docs/api/java/nio/package-summary.html))
        - 파일 입출력, 소켓 통신 시 힙을 거치지 않고 시스템 콜 하여 OS 메모리 직접 사용(NIO)
        - 기본값 = 힙 크기와 동일
        - 파일 업로드 빈번하지 않을 것으로 예상 및 로컬에 파일 저장하지 않음
        - 따라서 작게 사용해도 문제 없을 것으로 예상
        
        **⇒ 총 128MB 산정**
        
    
    - JVM Native Memory
        - GC
        - GIT
        - JVM 내부 구조체
        - Symbol table
        - Compiler
        
        **⇒ 50~100MB 산정**
        
    
    **총 합 1792**
    
    ⇒ 메모리 사용 총 합 **약 1.8GB** 산정
    
<br>
FastAPI(AI Worker)(주요 병목 지점)

- 특성: 외부 API를 호출하고, 응답을 기다리는 I/O Bound 작업 다수. 긴 텍스트 파싱 위해 CPU 사용
- 메모리
    - Python Heap
        - 요청, 응답 JSON 객체, 응답 텍스트, 파싱 중 생성되는 임시 객체, 문자열, 리스트 등
        - JSON 기본 구조 약 20KB
        - 요청당 평균 텍스트 100글자 + 프롬프트 수백 글자로 가정([근거](https://www.linkedin.com/posts/marcusgrimm_prompts-matter-recently-google-released-activity-7326218735713726466-KbQv/))
        - 한글 기준 요청 텍스트 1KB로 가정
        - 응답 텍스트 5000자로 가정(2페이지 보고서 분량)
        - 한글 기준 응답 텍스트 10KB로 가정
        - 파싱 시 발생하는 중복 문자열: 기본 문자열의 2~3배
        - Python의 힙은 fragmentation으로 인해 여유 공간 추가 필요
        - 요청시 사용량 50KB, 응답시 사용량 60KB, 파싱 임시객체 40KB ⇒ 요청 1건 당 150KB 산정
        - 동시 처리 3개
        - 기본 필요 공간 1MB 추정
        - 단편화, GC 유지, 트래픽 피크, 예외, Python 객체 오버헤드 등 고려하여 10~50배까지 공간 확보 필요([근거](https://docs.python.org/ko/dev/c-api/memory.html))
            - 객체마다 메타데이터 오버헤드 큼
            - pymalloc arena로 인한 OS 메모리 반환 지연
            - 많은 JSON / 파싱객체 누적으로 단편화 증가
            - 보수적으로 50배 공간 확보
        
        **⇒ 힙 메모리 50MB 산정**
        
    - Python Module, Interpreter 메모리([근거](https://news.hada.io/topic?id=25516))
        - FastAPI, Uvicorn, Pydantic, httpx / aiohttp, OpenAI SDK, JSON, asyncio 등 포함
        - 실측 기준
            - 순수 파이썬: 약 20~30MB
            - FastAPI : 약 60MB
            - Pydantic: 약 20MB
            - httpx: 약 10MB
        
        **⇒ 모듈, 인터프리터 영역: 약 120MB**
        
    - Worker / Proces
        - Uvicorn: Worker = 프로세스
        - 프로세스 수 만큼 메모리 복제
        - I/O 바운드가 많은 특성 상 Worker 많이 필요 없음
        - 2 Worker 상황 가정 (동시접속 3 수준에서는 충분)

    - Thread Stack([근거](https://www.reddit.com/r/FastAPI/comments/1dhflvx/default_thread_limit_of_40_by_starlette))
        - FastAPI는 async 기반이나, 내부적으로는 threadpool 사용
        - DNS, TLS, HTTP client
        - 스레드 당 약 8MB 산정
        - 기본 Thread pool limit 40개, 본 서비스는 동시에 쓰이는 쓰레드가 적음
        - Thread 수 10개로 가정
        - Stack 8MB (리눅스 기본 스레드 크기)
        
        **⇒ 80MB 산정**
        
    - Network / Socket Buffer
        - OpehnAPI 호출, TLS, HTTP Keep-alive
        - TLS handshake buffer, TCP send/receive buffers, Python socket objects 까지 고려하여 보수적 추정 필요
        
        **⇒ 30MB 산정**
        
    - Python Native / C Extensions
        - SSL, JSON parser, regex, uvloop
        
        **⇒ 50MB 산정**
        
    
    ⇒ 1 Worker 기준 메모리 총 합 330MB 필요
    ⇒ 2 Worker 기준 메모리 총 합 **660MB** 필요
    

MySQL
- 메모리
    - Global Memory (서버 전체 공용)([근거](https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool.html))
        - 모든 커넥션이 공유하는 공간
        - InnoDB BufferPool(가장 큰 공간 차지)
        - InnoDB Log Buffer(기본 값 16MB)
        - Key Buffer: MyISAM 미사용 시 거의 0MB
        - Table Cache / Open Table Cache: 테이블 메타데이터

    - Per-Connection Memory (커넥션당)
        - 연결마다 할당되는 공간
        - 커넥션 수에 비례하여 증가

    - OS / Filesystem Cache
        - InnoDB가 직접 사용하는 곳이 아닌 공간

- ERD 설계 중으로 구체적 값 계산 불가
- MySQL 공식 레퍼런스는 시스템 메모리 전체의 50~75% 권장(단독 서버 기준)([근거](https://dev.mysql.com/doc/refman/8.0/en/memory-use.html))
- 타 서비스와 함께 사용하는 경우 낮게 설정 권고(30~50)
- 다양한 서비스가 단일 인스턴스에 올라가므로 보수적으로 30%로 산정

<br>

웹 서버(Nginx) ([근거](https://docs.nginx.com/nginx-amplify/metrics-metadata/nginx-metrics))
- Master Process
    - 설정 파일 파싱, 워커 프로세스 생성/관리, 소켓 오픈, 시그널 처리
    - 고정 크기 **약 15MB **사용
- Worker Processes
    - 기본 바이너리 메모리: 80MB
    - Per-Connection Memory: 거의 점유하지 않음
    - Worker Memory Summary: 80MB
    
    ⇒ 기본 동작시 200MB 이하, 연결 많아져도 **1GB 이하 운영 가능**
    

OS + 기타
- Linux 기본 커널 : 약 50MB
- SSH: 10MB
- systemd: 5~20MB
- page cache: OS에 의해 동적 관리

**⇒ 약 100 MB 산정**

도합

| Spring Boot + FastAPI + Web(Nginx) + OS(Ubuntu) | 2.76 GB |
| -- | -- |
| MySQL(30%) 포함 총 RAM | 약 4 GB |
| 서비스 운영 여유 포함 시 | 6~8 GB 운영 |

<br>

### 3-3. 인스턴스 상세스펙 설계

인스턴스 사양 비교 표
> 컴포넌트 별 리소스 분석 바탕으로 최소 메모리가 넘는 것 중에서 비교

|  | 2코어 8기가 | 4코어 16기가 |
| --- | --- | --- |
| 평균(0.01~0.30 RPS) | 돌아감 (튜닝 필요) | 매우 안정 |
| Peak(5~10 RPS, timeout 5s) | **불안정** (스왑 메모리 필요) | **대체로 안정** |
| 장점 | 비용 최저 | **운영 장애 내성** |
| 단점 | **GC/스왑/DB캐시 축소**로 “느리게 죽음” | 비용↑ |

> 최종 인스턴스 사양 선택 이유
> 
1. 비용 효율성 극대화: 4코어 16기가 대비 비용을 약 50% 절감하여 초기 인프라 운영 부담을 최소화함.
2. 평균 부하 최적화: 현재 평균 RPS(0.01~0.30) 기준, 2코어는 유휴 자원 없이 가장 높은 가동률을 보이는 사양임.

<br>

### 3-4. 클라우드 종류 비교

> **점유율 상위 3개 + 국내 1개**
> 

비교 기준 인스턴스 사양: 2 **vCPU / 8GB RAM**인스턴스 사양 비교 표
| **구분** | **AWS** | **Azure** | **GCP** | **NAVER Cloud** |
| --- | --- | --- | --- | --- |
| **인스턴스 타입** | `t3.large` | `B2ms` | `e2-standard-2` | Standard `s2-g3` |
| **월 예상 비용** | 약 $75.92 | 약 $60.74 | 약 $63.15 | 100,120원 |
| **신규 크레딧** | $100 / 90일 (+ 지원금) | $200 / 30일 | $300 / 90일 | 10만 / 90일 (+ 지원금) |
| **핵심 강점** | 압도적인 시장 점유율 및 커뮤니티 | MS 소프트웨어와의 통합성 | 데이터 분석 및 Kubernetes 강점 | 국내 밀착형 기술 지원 및 결제 편의성 |


> 최종 AWS 선택 이유
> 
- GCP는 신규 사용자에게 $300(43만원) 크레딧을 제공하며, 인스턴스 비용도 저렴하여 예산이 제한된 초기 팀에 적합했습니다.
- 하지만, 빠른 배포가 필요한 만큼, 팀이 익숙하고 편한 AWS로 선택했습니다.
- 부가적으로, AWS의 버스트 클래스를 쓰게 된다면 예상치못한 갑작스러운 트래픽이 몰렸을 때에도 대응이 가능하다고 판단했습니다.

**최대 유저 예상**
- 메모리: 스레드당 1MB 설정의 안정성
   - 5~6GB를 점유하고 있더라도, 남은 2GB 이상의 가용 메모리는 100명의 유저가 만드는 임시 객체(Heap)와 스레드 스택을 수용하기에 충분히 넉넉
- CPU : T3 버스트 기능: 평소 0.3 RPS 수준에서는 CPU 크레딧을 쌓아두었다가, 100명이 몰리는 피크 타임에 기본 성능 이상의 CPU 자원
- 최대 100명
<br>

### 3-5. VPC 및 서브넷 설계 원칙

- 단일 인스턴스의 성격 상, 빠르게 배포가 가능한 퍼블릭 서브넷으로 구축
- 스웨거 등 외부에서 접근해야되는 경우가 존재하기에 SSL 설정 진행

<br>

### 3-6. 서브도메인 매핑 정책

| 대상 서비스 | 서브도메인 | 포트 | 설명 |
| --- | --- | --- | --- |
| 프론트엔드 | [www.devths.com](http://www.devths.com/) | 80, 443 → 3000 | SSL 제공, 정적 파일 빌드 |
| 백엔드 API | [api.devths.com](http://api.devths.com/) | 80, 443 → 8080 | SSL 제공, REST API 요청 처리 |
| AI 서버 | [ai.devths.com](http://ai.devths.com/) | 80, 443 → 8000 | SSL 제공, AI 모델 응답 처리용 API |
| DB (MySQL) | - | 3306 | 외부 비공개, 서버 내 서비스 간 접근만 허용 |

<br>

---

## 📃 4. 배포 프로세스 설계

### 4-1. 배포 개요

- 배포 방식: **일괄 수작업 배포 (Big Bang)**
- 배포 환경: GCP Compute Engine (1대)
- 배포 대상: FE, BE, AI, DB
- 접속 방식: SSH 직접 접속

<br>

### 4-2. 담당자 역할

| 역할 | 담당자 | 설명 |
| --- | --- | --- |
| 배포 총괄 | 팀 리더 | 배포 시점 결정 및 전체 진행 관리 |
| 프론트 빌드 및 배포 | 클라우드 담당자 | 프론트 빌드 및 정적 파일 배포 |
| 백엔드 빌드 및 배포 | 클라우드 담당자 | API 서버 빌드 및 실행 |
| AI 서버 빌드 및 배포 | 클라우드 담당자, AI 담당자 | AI 서버 환경 설정 및 실행 |
| 도메인 및 인프라 점검 | 클라우드 담당자 | Nginx, 도메인, 포트 상태 확인 |
| 기능 테스트 및 완료 보고 | 각 파트별 담당자 | 배포 후 기능 검증 및 보고 |

<br>

### 4-3. 배포 절차(Step-by-Step)

| **단계** | **절차명** | **상세 작업 내용 (Action)** | **소요 시간** | **산출 근거 및 체크포인트** |
| --- | --- | --- | --- | --- |
| 1 | 사전 점검(Pre-flight) | 1. 디스크/메모리/스왑 여유 확인2. Git 상태 확인 및 Pull | 2~3분 | • Swap 체크 필수: 빌드 및 이중 실행 시 메모리 폭증 대비 |
| 2 | 빌드 진행(Build) | 1. 백엔드: ./gradlew clean build -x test2. 프론트: npm run build3. AI: pip install (필요시) | 6~10분 | • 자원 집중 구간: 서비스 중단은 없으나 서버가 느려질 수 있음• 백엔드/프론트 빌드를 순차적으로 진행하여 부하 분산 |
| 3 | 새 백엔드 실행(Boot-up) | 1. 현재 포트(Old) 확인2. 반대 포트(New)로 JAR 실행(아직 트래픽은 Old로 흐름) | 1분 | • 고립된 실행: 사용자는 아직 새 서버에 접근 불가능• 부팅 중 에러가 나도 실제 서비스엔 영향 없음 |
| 4 | 헬스 체크(Verification) | 1. curl localhost:NewPort/health2. 200 OK 응답이 올 때까지 반복 확인(실패 시 배포 중단 및 롤백) | 1~2분 | • 안전장치(Safety Catch): Spring이 완벽히 뜰 때까지 대기• DB 연결, 초기화 실패 시 여기서 걸러짐 |
| 5 | Nginx 트래픽 전환(Switching) | 1. inc 파일 내 포트 변경(8080 ↔ 8081)2. sudo nginx -s reload | 10초 | • 트래픽 스위칭 시점: Nginx가 즉시 새 포트로 라우팅 시작• reload는 연결을 끊지 않고 설정만 반영하므로 다운타임 0초 |
| 6 | 프론트/AI 반영(Reload) | 1. Next.js: pm2 reload frontend2. FastAPI: systemctl reload ai-worker | 1분 | • 백엔드가 안정화된 후 프론트/AI 재시작• 최신 코드가 이미 빌드되어 있으므로 즉시 반영됨 |
| 7 | 리소스 정리(Cleanup) | 1. 구버전(Old) 백엔드 종료2. 임시 파일 정리 | 1분 | • 메모리 확보를 위해 구버전 프로세스 kill• 배포 완료 |

<br>

### 4-4. 예상 소요 시간 및 다운타임

- 총 배포 시간: 약 12~18분
- 서비스 중단 가능성: 0초
- 서비스 응답 지연가능성: 빌드 중 CPU 사용량 증가로 발생 가능성 있음
- 배포 시간대 권장: ⏰ 새벽 2시~5시 (트래픽 최소 시간대) → 우리 서비스의 주요 타겟이 학생/구직자이므로 출퇴근·점심시간 외 시간대에 진행

<br>

### 4-5. 배포 체크리스트

| 구분 | 항목 | 확인 |
| --- | --- | --- |
| 배포 전 | 인스턴스 상태(CPU/메모리/디스크) | ☐ |
| 배포 전 | Git 최신 코드 반영 여부 | ☐ |
| 배포 중 | Nginx 점검 페이지 확인 | ☐ |
| 배포 후 | API 헬스 체크 | ☐ |
| 배포 후 | 프론트 주요 화면 동작 | ☐ |
| 배포 후 | 에러 로그 확인 | ☐ |

<br>

### 4-6. 배포 명령어 스크립트 작성

- **배포 명령어를 정리한 스크립트 묶음**으로 사용
- 배포 여부 판단, 검증, 롤백 결정은 **사람이 직접 수행**
- **배포 명령어 실행 위치는 EC2 인스턴스 내부**로 한정

<br>

### 4-7. 배포 명령어 실행 위치 고려

| 구분 | ① 로컬 컴퓨터 빌드 후 scp 전달 (검토 후 제외) | ② EC2 인스턴스 내부 빌드 및 배포 (최종 선택) |
| --- | --- | --- |
| 빌드 위치 | 개발자 개인 로컬 PC | EC2 운영 인스턴스 내부 |
| 프런트엔드 처리 | 로컬 build 후 scp 전송 | 서버에서 직접 build 또는 정적 파일 생성 |
| 백엔드 처리 | 로컬 Gradle build → JAR scp | 서버에서 Gradle build → JAR 실행 |
| AI 서버 처리 | 실행 산출물 개념 없음 → 별도 처리 필요 | venv 포함 실행 환경 그대로 구성 |
| 환경 일관성 | ❌ OS, 라이브러리, 버전에 따라 결과 달라짐 | ✅ 실제 운영 환경과 100% 동일 |
| 재현성 | ❌ 동일 커밋이어도 빌드 결과 상이 가능 | ✅ 장애 시 동일 환경에서 재현 가능 |
| 보안 관점 | ❌ 로컬 PC는 신뢰 경계 밖, 키·권한 노출 위험 | ✅ 운영 서버 내부에서만 배포 수행 |
| 감사·추적 | ❌ 누가·어디서 빌드했는지 추적 어려움 | ✅ 서버 로그 기준 배포 이력 관리 가능 |
| 운영 적합성 | ❌ 개인 프로젝트 수준에만 적합 | ✅ 운영 환경 배포 방식으로 적합 |
| 최종 판단 | 운영 배포 방식으로 부적절하여 제외 | 최종 채택 |

<br>

### 4-8. 배포 스크립트 작성

```makefile
#!/bin/bash

# ==============================================================================
# [Devths] 무중단 배포 스크립트 (Rollback 기능 포함)
# 아키텍처: Spring Boot (Blue/Green) + Next.js + FastAPI
# 수정일: 2026-01-07
# ==============================================================================

# ------------------------------------------------------------------------------
# 0. 환경 변수 설정
# ------------------------------------------------------------------------------
PROJECT_ROOT="/home/ubuntu/devths"
BACKEND_DIR="$PROJECT_ROOT/backend"
FRONTEND_DIR="$PROJECT_ROOT/frontend"
AI_DIR="$PROJECT_ROOT/ai"

NGINX_INC="/home/ubuntu/nginx/backend_url.inc"

# 백업을 저장할 임시 디렉토리
BACKUP_DIR="/home/ubuntu/deployment_backups/$(date +%Y%m%d_%H%M%S)"
mkdir -p $BACKUP_DIR

# 로그 색상 설정
TXT_GREEN='\033[0;32m'
TXT_RED='\033[0;31m'
TXT_YELLOW='\033[1;33m'
TXT_RESET='\033[0m'

function log_info() { echo -e "${TXT_GREEN}[INFO] $1${TXT_RESET}"; }
function log_warn() { echo -e "${TXT_YELLOW}[WARN] $1${TXT_RESET}"; }
function log_err()  { echo -e "${TXT_RED}[ERROR] $1${TXT_RESET}"; }

# ------------------------------------------------------------------------------
# [핵심] 롤백(Rollback) 함수 정의
# 에러 발생 시(trap) 이 함수가 호출됨
# ------------------------------------------------------------------------------
function rollback() {
  log_err "배포 중 오류가 발생했습니다! 롤백을 시작합니다..."
  
  # 1. 롤백 중 에러가 나도 멈추지 않도록 설정 변경
  set +e

  # 2. 소스코드 롤백 (Git)
  if [ -n "$PREV_COMMIT_SHA" ]; then
    log_warn "git reset --hard $PREV_COMMIT_SHA 실행 중..."
    cd $PROJECT_ROOT
    git reset --hard $PREV_COMMIT_SHA
  fi

  # 3. 백엔드 아티팩트(JAR) 복구
  if [ -f "$BACKUP_DIR/app.jar" ]; then
    log_warn "이전 app.jar 복구 중..."
    cp "$BACKUP_DIR/app.jar" "$BACKEND_DIR/build/libs/app.jar"
  fi

  # 4. 프론트엔드 빌드(.next) 복구
  if [ -d "$BACKUP_DIR/.next" ]; then
    log_warn "이전 .next 폴더 복구 중..."
    rm -rf "$FRONTEND_DIR/.next"
    cp -r "$BACKUP_DIR/.next" "$FRONTEND_DIR/.next"
  fi

  # 5. Nginx 설정 원복 (포트가 변경되었다면)
  # CURRENT_PORT는 배포 시작 전의 포트임
  if [ -n "$CURRENT_PORT" ]; then
    log_warn "Nginx 설정을 이전 포트($CURRENT_PORT)로 되돌립니다..."
    echo "set \$service_url http://127.0.0.1:$CURRENT_PORT;" > $NGINX_INC
    sudo nginx -s reload
  fi

  # 6. 새로 떴던 프로세스(NEW_PID)가 있다면 사살
  if [ -n "$NEW_PID" ]; then
    log_warn "실패한 신규 프로세스(PID: $NEW_PID) 종료 중..."
    kill -9 $NEW_PID 2>/dev/null
  fi

  # 7. 서비스 재시작 (복구된 파일 기반)
  log_warn "이전 버전으로 서비스 재시작..."
  cd $FRONTEND_DIR && pm2 reload frontend
  sudo systemctl reload ai-worker
  
  # 기존 백엔드는 종료되지 않았으므로(Blue/Green의 장점) 
  # 포트만 안 바뀌었다면 그대로 살아있음.

  log_err "롤백이 완료되었습니다. 로그를 확인해주세요."
  exit 1
}

# 스크립트 실행 중 에러(ERR) 발생 시 rollback 함수 호출
trap 'rollback' ERR
set -e

# ==============================================================================
# [Step 1] 사전 점검 및 상태 백업 (Backup)
# ==============================================================================
log_info "[Step 1] 현재 상태 백업 및 사전 점검..."

# 1. 현재 Git 커밋 해시 저장 (롤백용)
cd $PROJECT_ROOT
PREV_COMMIT_SHA=$(git rev-parse HEAD)
log_info "현재 커밋 해시 저장: $PREV_COMMIT_SHA"

# 2. 현재 실행 중인 아티팩트 백업
# (빌드 실패나 런타임 에러 시 되돌리기 위함)
log_info "현재 빌드 파일들을 백업합니다... ($BACKUP_DIR)"

# Backend Jar 백업
if [ -f "$BACKEND_DIR/build/libs/app.jar" ]; then
  cp "$BACKEND_DIR/build/libs/app.jar" "$BACKUP_DIR/app.jar"
fi

# Frontend Build 백업
if [ -d "$FRONTEND_DIR/.next" ]; then
  cp -r "$FRONTEND_DIR/.next" "$BACKUP_DIR/.next"
fi

# 3. 현재 포트 확인 (Blue/Green 판단용)
CURRENT_PORT=$(grep -oP '127.0.0.1:\K\d+' $NGINX_INC) || CURRENT_PORT="8080"
log_info "현재 활성 포트: $CURRENT_PORT"

# ==============================================================================
# [Step 2] 코드 최신화 (Git Pull)
# ==============================================================================
log_info "[Step 2] 최신 코드를 가져옵니다 (Git Pull)..."
cd $PROJECT_ROOT
git pull origin main

# ==============================================================================
# [Step 3] 백엔드 빌드 (Spring Boot)
# ==============================================================================
log_info "[Step 3] 백엔드 빌드 시작..."
cd $BACKEND_DIR
chmod +x gradlew
./gradlew clean build -x test

# ==============================================================================
# [Step 4] 프론트엔드 빌드 (Next.js)
# ==============================================================================
log_info "[Step 4] 프론트엔드 빌드 시작..."
cd $FRONTEND_DIR
npm install --production=false
npm run build

# ==============================================================================
# [Step 5] AI 서버 준비 (FastAPI)
# ==============================================================================
log_info "[Step 5] AI 서버 패키지 설치..."
cd $AI_DIR
if [ ! -d "venv" ]; then python3 -m venv venv; fi
source venv/bin/activate
pip install -r requirements.txt

# ==============================================================================
# [Step 6] 백엔드 무중단 배포 (Blue/Green)
# ==============================================================================
log_info "[Step 6] 백엔드 포트 스위칭 시작..."

# 1. 새로운 포트 결정
if [ "$CURRENT_PORT" == "8080" ]; then
  NEW_PORT=8081
else
  NEW_PORT=8080
fi
log_info "새로 띄울 포트: $NEW_PORT"

# 2. 포트 정리
TARGET_PID=$(lsof -ti :$NEW_PORT || true)
if [ -n "$TARGET_PID" ]; then kill -9 $TARGET_PID; fi

# 3. 새 서버 실행
# nohup 실행 시 set -e 때문에 종료되지 않도록 주의 필요하나, 백그라운드(&)는 영향 적음
nohup java -Xms2048m -Xmx2048m \
  -Dserver.port=$NEW_PORT \
  -Dserver.tomcat.threads.max=150 \
  -jar $BACKEND_DIR/build/libs/app.jar > /dev/null 2>&1 &

NEW_PID=$!
log_info "새 서버($NEW_PORT) 부팅 중... (PID: $NEW_PID)"

# 4. 헬스 체크
log_info "헬스 체크 진행 중..."
HEALTH_SUCCESS=false
for i in {1..12}; do
  sleep 5
  RESPONSE=$(curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:$NEW_PORT/health)
  
  if [ "$RESPONSE" == "200" ]; then
    log_info "헬스 체크 통과 (HTTP 200)"
    HEALTH_SUCCESS=true
    break
  fi
  log_warn "대기 중... ($i/12)"
done

if [ "$HEALTH_SUCCESS" = false ]; then
  log_err "새 서버 헬스 체크 실패. 롤백을 트리거합니다."
  # 여기서 false를 반환하여 trap이 걸리게 함
  false
fi

# 5. Nginx 트래픽 전환
echo "set \$service_url http://127.0.0.1:$NEW_PORT;" > $NGINX_INC
sudo nginx -s reload
log_info "Nginx 트래픽 전환 완료 ($CURRENT_PORT -> $NEW_PORT)"

# ==============================================================================
# [Step 7] 프론트/AI 재시작
# ==============================================================================
log_info "[Step 7] 프론트엔드 및 AI 서버 반영..."
cd $FRONTEND_DIR
pm2 reload frontend || pm2 start npm --name "frontend" -- start
sudo systemctl reload ai-worker

# ==============================================================================
# [Step 8] 리소스 정리
# ==============================================================================
log_info "[Step 8] 구버전 서버 정리..."
OLD_PID=$(lsof -ti :$CURRENT_PORT || true)
if [ -n "$OLD_PID" ]; then
  kill -15 $OLD_PID
  log_info "구버전 서버($CURRENT_PORT) 종료 완료."
fi

# 성공 시 백업 파일 삭제 (공간 확보)
rm -rf $BACKUP_DIR
log_info "[Success] 배포 성공! 백업 파일을 정리했습니다."
```

<br>

### 4-9. 롤백 스크립트 작성

> 배포 시, 이전 버전을 백업해두었다가, 롤백에 사용할 수 있도록 함
> 

```makefile
#!/bin/bash

# ==========================================
# 설정 변수
# ==========================================
APP_NAME="my-web-service"
BASE_DIR="/home/user/app"
RELEASES_DIR="$BASE_DIR/releases"
LINK_PATH="$BASE_DIR/current"
# ==========================================

# 1. 현재 연결된 버전 확인 (readlink)
CURRENT_VERSION=$(readlink -f "$LINK_PATH")
echo "현재 배포된 버전: $(basename "$CURRENT_VERSION")"

# 2. 이전 버전 찾기 (현재 버전을 제외한 가장 최신 버전)
# (grep -v: 현재 버전 제외, head -n 1: 그 다음 최신)
PREVIOUS_VERSION=$(ls -td "$RELEASES_DIR"/*/ | grep -v "$CURRENT_VERSION" | head -n 1)

if [ -z "$PREVIOUS_VERSION" ]; then
    echo "[Error] 돌아갈 이전 버전을 찾을 수 없습니다."
    exit 1
fi

echo "롤백 타겟 버전: $(basename "$PREVIOUS_VERSION")"

# 3. 심볼릭 링크 교체 (핵심: -nfs 옵션으로 원자적 교체)
echo "SWITCHING symlink..."
ln -nfs "$PREVIOUS_VERSION" "$LINK_PATH"

# 4. 서비스 재시작
echo "RESTARTING service..."
sudo systemctl restart $APP_NAME

echo "롤백 완료! 현재 버전은 $(basename "$PREVIOUS_VERSION") 입니다."
```

<br>

---

## 🚨 5. 한계점 및 추후 해결방안

### 5-1. 배포 한계 분석 + 해결방안

| 문제 | 설명 | 해결방안 |
| --- | --- | --- |
| 수동 배포 부담 | 반복적인 scp, ssh 수동 배포로 인한 실수 가능성 | 배포 스크립트를 정비하고, GitHub Actions 등 CI/CD 자동화로 전환 |
| 전체 서비스 중단 | 하나의 컴포넌트 장애가 전체 서비스 가용성에 직접적인 영향을 미침 | 각 서비스별로 인스턴스를 분리하여 장애 영향 범위를 최소화 |
| 확장성 부족 | 트래픽이 많이 몰리게 될 시, 계속해서 성능을 올릴 수 없음 | 단일 인스턴스에서 다중 인스턴스로 확장하여 장애에 대응 |

<br>

### 5-2. 복구 및 장애 대응 한계 분석 + 해결방안

| 항목 | 목표 | 현실적 한계 | 해결방안 |
| --- | --- | --- | --- |
| RTO (Recovery Time Objective) | 30분 이내 | Big Bang 수작업 배포 특성상, 배포 중 오류가 발생하면 수동 확인과 복구에 시간이 더 소요될 수 있음. 실제 장애 발생 시 30분 내 복구가 항상 보장되지는 않음 | 모니터링/알람 체계 구축을 통해 대응 속도 향상 |
| RPO (Recovery Point Objective) | 최근 배포 시점 기준 (수동 백업 기준) | 수동 백업 시점 이후의 데이터는 복구 불가. 특히 DB 변경이 많거나 트랜잭션이 많으면 일부 데이터 손실 가능 | 모니터링/알람 체계 구축을 통해 대응 속도 향상 |