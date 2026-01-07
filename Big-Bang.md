## Big Bang 방식 수작업 배포 설계

> 💡 Big Bang 배포란? 모든 컴포넌트를 한 번에 수동으로 설치 및 배포하는 전략으로, 초기 서비스 개발 및 팀 숙련도 향상에 적합한 방식이다.

---

## ✨ 1. 도입 배경

**1. 빠른 MVP 출시**
- 초기 단계에서는 **기능 완성도보다 사용자 피드백 확보와 문제 검증이 우선**
- 복잡한 자동화 체계 구축보다 **서비스 구조와 요청 흐름을 빠르게 검증할 수 있는 수작업 배포 방식을 채택**
<br>

**2. 적은 이용자 수에 따른 인스턴스 절약**
- 월 평균 활성 사용자 수(MAU) 약 200명 수준 (KTB 내부 약 150 + 디스콰이엇 유입 약 50)
    - 디스콰이엇 최근 프로젝트 클릭 수 기반 도출. (링크 기준 7일간 노출 30~50, 인기글 기준 약 250건 클릭)
- 일 평균 활성 사용자 수(DAU) 약 40명 수준 (SaaS 기준 DAU/MAU 비율 Median 13%, Community 기준 Median 20%, 따라서 20%로 설정 [근거] Mixpanel 2021 Product Benchmarks Report)
- 최대 동시접속자 피크타임 부하 : 3명
- KTB 내부 배포에 따른 이벤트 성 동시접속자 수 : 약 100명
- 일일 배포 빈도 1회 이하
- 단일 인스턴스 장애 시 영향 범위가 제한적

<br>

---

## 📂 2. 배포 아키텍처 다이어그램 (V1 기준)
<img width="983" height="873" alt="image" src="https://github.com/user-attachments/assets/83568062-f5e2-4523-b7fe-a89293683239" />

- GCP의 Compute Engine 인스턴스 하나
- 하나의 서버 내에서 프론트엔드, 백엔드, AI 서버, DB 동시 운영
- Nginx를 통한 서브도메인 기반 라우팅

<br>

---

## 📃 3. 배포 프로세스 설계

### 3-1. 배포 개요

- 배포 방식: **일괄 수작업 배포 (Big Bang)**
- 배포 환경: GCP Compute Engine (1대)
- 배포 대상: 프론트엔드, 백엔드 API, AI  DB
- 접속 방식: SSH 직접 접속
<br>

### 3-2. 담당자 역할

| 역할 | 담당자 | 설명 |
| --- | --- | --- |
| 배포 총괄 | 팀 리더 | 배포 시점 결정 및 전체 진행 관리 |
| 프론트 빌드 및 배포 | 클라우드 담당자 | 프론트 빌드 및 정적 파일 배포 |
| 백엔드 빌드 및 배포 | 클라우드 담당자 | API 서버 빌드 및 실행 |
| AI 서버 빌드 및 배포 | 클라우드 담당자, AI 담당자 | AI 서버 환경 설정 및 실행 |
| 도메인 및 인프라 점검 | 클라우드 담당자 | Nginx, 도메인, 포트 상태 확인 |
| 기능 테스트 및 완료 보고 | 각 파트별 담당자 | 배포 후 기능 검증 및 보고 |
<br>

### 3-3. 배포 절차(Step-by-Step)

| 단계 | 절차 | 설명 |
| --- | --- | --- |
| 1 | 사전 점검 | CPU/메모리/디스크 상태 및 MySQL 실행 여부 확인 |
| 2 | 서비스 중단 | Nginx 중지 → 잘못된 트래픽 차단 |
| 3 | 백엔드 배포 | Gradle 빌드 → 기존 JAR 프로세스 종료 |
| 4 | AI 서버 배포 | venv 활성화 → 패키지 설치 및 서버 재기동 |
| 5 | 프론트 배포 | npm build → 정적 파일 교체 |
| 6 | 서비스 재기동 | Nginx 재시작 |
| 7 | 헬스 체크 | API /health, 메인 페이지 접근 확인 |
<br>

### 3-4. 예상 소요 시간 및 다운타임

- 총 배포 시간: 약 20~30분 (병렬 진행 시 15분 내외)
- 서비스 중단 가능성: 각 서버/파일 교체 구간에 2~3분 이내의 다운타임 발생 가능
- 배포 시간대 권장:
⏰ 새벽 2시~5시 (트래픽 최소 시간대)
→ 우리 서비스의 주요 타겟이 학생/구직자이므로 출퇴근·점심시간 외 시간대에 진행
<br>

### 3-5. 배포 체크리스트

| 구분 | 항목 | 확인 |
| --- | --- | --- |
| 배포 전 | 인스턴스 상태(CPU/메모리/디스크) | ☐ |
| 배포 전 | Git 최신 코드 반영 여부 | ☐ |
| 배포 중 | Nginx 중지 확인 | ☐ |
| 배포 후 | API 헬스 체크 | ☐ |
| 배포 후 | 프론트 주요 화면 동작 | ☐ |
| 배포 후 | 에러 로그 확인 | ☐ |

<br>

### 3-6. 배포 명령어 스크립트 작성

- **배포 명령어를 정리한 스크립트 묶음**으로 사용
- 배포 여부 판단, 검증, 롤백 결정은 **사람이 직접 수행**
- **배포 명령어 실행 위치는 EC2 인스턴스 내부**로 한정

<br>

### 3-7. 배포 명령어 실행 위치 고려

구분 | ① 로컬 컴퓨터 빌드 후 scp 전달 (검토 후 제외) | ② EC2 인스턴스 내부 빌드 및 배포 (최종 선택)
-- | -- | --
빌드 위치 | 개발자 개인 로컬 PC | EC2 운영 인스턴스 내부
프런트엔드 처리 | 로컬 build 후 scp 전송 | 서버에서 직접 build 또는 정적 파일 생성
백엔드 처리 | 로컬 Gradle build → JAR scp | 서버에서 Gradle build → JAR 실행
AI 서버 처리 | 실행 산출물 개념 없음 → 별도 처리 필요 | venv 포함 실행 환경 그대로 구성
환경 일관성 | ❌ OS, 라이브러리, 버전에 따라 결과 달라짐 | ✅ 실제 운영 환경과 100% 동일
재현성 | ❌ 동일 커밋이어도 빌드 결과 상이 가능 | ✅ 장애 시 동일 환경에서 재현 가능
보안 관점 | ❌ 로컬 PC는 신뢰 경계 밖, 키·권한 노출 위험 | ✅ 운영 서버 내부에서만 배포 수행
감사·추적 | ❌ 누가·어디서 빌드했는지 추적 어려움 | ✅ 서버 로그 기준 배포 이력 관리 가능
운영 적합성 | ❌ 개인 프로젝트 수준에만 적합 | ✅ 운영 환경 배포 방식으로 적합
최종 판단 | 운영 배포 방식으로 부적절하여 제외 | 최종 채택

<br>

### 3.8 배포 스크립트 작성 - 슈도 코드

```
# =========================================
# Big Bang 수작업 배포 - 수도 코드
# =========================================

function pre_check():
    print("=== 사전 점검 ===")
    check_CPU_usage()
    check_memory_usage()
    check_disk_space()
    check_mysql_running()
    print("사전 점검 완료\n")

function stop_services():
    print("=== 서비스 중단 ===")
    nginx.stop()            # Nginx 중지
    backend.stop()          # 기존 백엔드 종료
    ai_server.stop()        # 기존 AI 서버 종료
    print("서비스 중단 완료\n")

function deploy_backend():
    print("=== 백엔드 배포 ===")
    git.pull_latest()       # 최신 코드 반영
    gradle.build()          # Gradle 빌드
    backend.start()         # JAR 실행
    print("백엔드 배포 완료\n")

function deploy_ai_server():
    print("=== AI 서버 배포 ===")
    activate_virtualenv()   # venv 활성화
    pip.install_requirements()  # 패키지 설치
    ai_server.start()       # AI 서버 실행
    print("AI 서버 배포 완료\n")

function deploy_frontend():
    print("=== 프론트엔드 배포 ===")
    npm.install_dependencies()  # node_modules 설치
    npm.build()                 # 빌드
    copy_build_to_server()      # 정적 파일 배포
    print("프론트엔드 배포 완료\n")

function restart_services():
    print("=== 서비스 재기동 ===")
    nginx.start()               # Nginx 재시작
    print("서비스 재기동 완료\n")

function health_check():
    print("=== 헬스 체크 ===")
    if check_url("/health") and check_frontend_pages():
        print("배포 성공 ✅")
    else:
        print("배포 실패 ❌")
        rollback_prompt()

# ============================
# 전체 배포 실행 순서
# ============================

function main():
    pre_check()
    stop_services()
    deploy_backend()
    deploy_ai_server()
    deploy_frontend()
    restart_services()
    health_check()

main()

```

### 3.9 롤백 스크립트 작성 - 슈도 코드

```
# =========================================
# Big Bang 수작업 배포 - 롤백 수도 코드
# =========================================

function rollback_backend():
    print("백엔드 롤백")
    backend.stop()
    backend.restore_previous_jar()
    backend.start()
    print("백엔드 롤백 완료\n")

function rollback_ai_server():
    print("AI 서버 롤백")
    ai_server.stop()
    ai_server.restore_previous_env()
    ai_server.start()
    print("AI 서버 롤백 완료\n")

function rollback_frontend():
    print("프론트엔드 롤백")
    restore_previous_build_files()
    print("프론트엔드 롤백 완료\n")

# ============================
# 전체 배포 실행 순서
# ============================
function main_rollback():
    rollback_backend()
    rollback_ai_server()
    rollback_frontend()
    restart_services()
    health_check()

main_rollback()

```

<br>

---

## 🚨 4. 한계점 및 추후 해결방안

### 4-1. 한계 분석 + 해결방안

| 문제 | 설명 | 해결방안 |
| --- | --- | --- |
| 수동 배포 부담 | 반복적인 scp, ssh 수동 배포로 인한 실수 가능성 | 배포 스크립트를 정비하고, GitHub Actions 등 CI/CD 자동화로 전환 |
| 전체 서비스 중단 | 하나의 컴포넌트 장애가 전체 서비스 가용성에 직접적인 영향을 미침 | 각 서비스별로 인스턴스를 분리하여 장애 영향 범위를 최소화 |
| 확장성 부족 | 트래픽이 많이 몰리게 될 시, 계속해서 성능을 올릴 수 없음 | 단일 인스턴스에서 다중 인스턴스로 확장하여 장애에 대응 |
| 복구 및 장애 대응 한계 | Big Bang 수작업 배포 특성상, 장애 발생 시 무중단 복구가 어렵고 RTO/RPO 목표 달성이 항상 보장되지 않음 | 모니터링/알람 체계 구축을 통해 대응 속도 향상 |

<br>

---

## 🌐 5. 개발 관련 설계

### 5-1. 개발 환경 세팅
#### GCP 선택 이유
- **비용 절감**: GCP는 신규 사용자에게 $300(43만원) 크레딧을 제공하여, 예산이 제한된 초기 팀에 적합. 
  - AWS의 초기 $100 크레딧보다 자원이 좋다고 판단

#### VPC 및 서브넷 설계 원칙
- 단일 인스턴스의 성격 상, 빠르게 배포가 가능한 퍼블릭 서브넷으로 구축

<br>

### 5-2. 개발 환경 세팅
#### Nginx 도입 배경 및 구성 방식
- Nginx Reverse Proxy 사용
- 모든 외부 트래픽 HTTPS 제공
- 스웨거 등 외부에서 접근해야되는 경우가 존재하기에 SSL 설정 진행
<br>

### 5-3. 서브도메인 매핑 정책

| 대상 서비스 | 서브도메인 | 포트 | 설명 |
| --- | --- | --- | --- |
| 프론트엔드 | www.devths.com | 80, 443 → 3000 | SSL 제공, 정적 파일 빌드 |
| 백엔드 API | api.devths.com | 80, 443 → 8080 | SSL 제공, REST API 요청 처리 |
| AI 서버 | ai.devths.com | 80, 443 → 8000 | SSL 제공, AI 모델 응답 처리용 API |
| DB (MySQL) | - | 3306 | 외부 비공개, 서버 내 서비스 간 접근만 허용 |

<br>

### 5-4. 복구 및 장애 대응
항목 | 목표 | 현실적 한계
-- | -- | --
RTO (Recovery Time Objective) | 30분 이내 | Big Bang 수작업 배포 특성상, 배포 중 오류가 발생하면 수동 확인과 복구에 시간이 더 소요될 수 있음. 실제 장애 발생 시 30분 내 복구가 항상 보장되지는 않음
RPO (Recovery Point Objective) | 최근 배포 시점 기준 (수동 백업 기준) | 수동 백업 시점 이후의 데이터는 복구 불가. 특히 DB 변경이 많거나 트랜잭션이 많으면 일부 데이터 손실 가능
