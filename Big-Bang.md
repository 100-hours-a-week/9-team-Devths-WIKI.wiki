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

- 월 평균 활성 사용자 수(MAU) 약 200명 수준 (KTB 내부 약 150 + 디스콰이엇 유입 약 50)
    - 디스콰이엇 최근 프로젝트 클릭 수 기반 도출. (링크 기준 7일간 노출 30~50, 인기글 기준 약 250건 클릭)
- 일 평균 활성 사용자 수(DAU) 약 40명 수준 (SaaS 기준 DAU/MAU 비율 Median 13%, Community 기준 Median 20%, 따라서 20%로 설정, [근거] Mixpanel 2021 Product Benchmarks Report)
- 최대 동시접속자 피크타임 부하: 3명
- KTB 내부 배포에 따른 이벤트성 동시접속자 수: 약 100명
- 일일 배포 빈도 1회 이하
- 단일 인스턴스 장애 시 영향 범위가 제한적
<br>

**2-1.사용자 지표 근거**
- 유저 활성화 지표(DAU / MAU ): 20% (근거: Mixpanel & Andrew Chen (a16z) 벤치마크)
- 평균 체류시간: 약 5~10분 (근거: SimilarWeb Wanted 기준 데이터 참조)
- 데이터 용량(근거: [HTML 아카이브 통계](https://httparchive.org/reports/page-weight?start=2020_01_01&end=latest&view=list) )
<img width="1400" height="225" alt="image" src="https://github.com/user-attachments/assets/c5596da6-f6ee-4445-a1db-a2c6875c357f" />

>- 텍스트: 1KB 미만
>- 이미지: 2MB
>- 1인당 일일 페이지 조회 수: 약 5회 (평균 체류시간 10분 기준)
>    - 앱 실행 및 알림 확인: 1분(2PV)
>    - AI 요약 분석 확인: 3분 (1PV)
>    - 캘린더: 2분 (2PV)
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
- 배포 대상: 프론트엔드, 백엔드 API, AI, DB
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

단계 | 절차명 | 상세 작업 내용 (Action) | 소요 시간 | 산출 근거 및 체크포인트
-- | -- | -- | -- | --
1 | 사전 점검(Pre-flight) | 1. 디스크/메모리/스왑 여유 확인<br>2. Git 상태 확인 및 Pull | 2~3분 | • Swap 체크 필수: 빌드 및 이중 실행 시 메모리 폭증 대비
2 | 빌드 진행(Build) | 1. 백엔드: ./gradlew clean build -x test<br>2. 프론트: npm run build<br>3. AI: pip install (필요시) | 6~10분 | • 자원 집중 구간: 서비스 중단은 없으나 서버가 느려질 수 있음<br>• 백엔드/프론트 빌드를 순차적으로 진행하여 부하 분산
3 | 새 백엔드 실행(Boot-up) | 1. 현재 포트(Old) 확인<br>2. 반대 포트(New)로 JAR 실행(아직 트래픽은 Old로 흐름) | 1분 | • 고립된 실행: 사용자는 아직 새 서버에 접근 불가능<br>• 부팅 중 에러가 나도 실제 서비스엔 영향 없음
4 | 헬스 체크(Verification) | 1. curl localhost:NewPort/health<br>2. 200 OK 응답이 올 때까지 반복 확인(실패 시 배포 중단 및 롤백) | 1~2분 | • 안전장치(Safety Catch): Spring이 완벽히 뜰 때까지 대기<br>• DB 연결, 초기화 실패 시 여기서 걸러짐
5 | Nginx 트래픽 전환(Switching) | 1. inc 파일 내 포트 변경(8080 ↔ 8081)<br>2. sudo nginx -s reload | 10초 | • 트래픽 스위칭 시점: Nginx가 즉시 새 포트로 라우팅 시작<br>• reload는 연결을 끊지 않고 설정만 반영하므로 다운타임 0초
6 | 프론트/AI 반영(Reload) | 1. Next.js: pm2 reload frontend<br>2. FastAPI: systemctl reload ai-worker | 1분 | • 백엔드가 안정화된 후 프론트/AI 재시작<br>• 최신 코드가 이미 빌드되어 있으므로 즉시 반영됨
7 | 리소스 정리(Cleanup) | 1. 구버전(Old) 백엔드 종료<br>2. 임시 파일 정리 | 1분 | • 메모리 확보를 위해 구버전 프로세스 kill<br>• 배포 완료




<br>

### 3-4. 예상 소요 시간 및 다운타임

- 총 배포 시간: 약 12~18분
- 서비스 중단 가능성: 0초
- 서비스 응답 지연가능성: 빌드 중 CPU 사용량 증가로 발생 가능성 있음
- 배포 시간대 권장:
⏰ 새벽 2시~5시 (트래픽 최소 시간대)
→ 우리 서비스의 주요 타겟이 학생/구직자이므로 출퇴근·점심시간 외 시간대에 진행
<br>

### 3-5. 배포 체크리스트

| 구분 | 항목 | 확인 |
| --- | --- | --- |
| 배포 전 | 인스턴스 상태(CPU/메모리/디스크) | ☐ |
| 배포 전 | Git 최신 코드 반영 여부 | ☐ |
| 배포 중 | Nginx 점검 페이지 확인 | ☐ |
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

### 3-8 사전 준비사항
1. Nginx 포트 설정파일 생성
```bash
# 최초 1회 실행
mkdir -p /home/ubuntu/nginx
echo "set \$service_url http://127.0.0.1:8080;" > /home/ubuntu/nginx/backend_url.inc
```

### 3-9 배포 스크립트 작성
```bash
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


### 3-10 롤백 스크립트 작성
> 배포 시, 이전 버전을 백업해두었다가, 롤백에 사용할 수 있도록 함

```bash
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

### CLoud Provider 선정: GCP
- 크레딧 시스템의 유연성
    - AWS의 Burst 기능보다, GCP의 Dynamic-resource-management가 더욱 안정적 -> 단일 인스턴스인 빅뱅배포에 적합하다 판단.
- 운영 안정성
    - Live Migration 기술: GCP 는 호스트 머신 유지보수 시 실행중 인스턴스를 종료하지 않고 타 호스트로 이동시키는 기술을 사용. 서버 이중화가 되지 않은 초기 배포 인프라 환경에서 가용성을 보장. AWS의 경우 서버 재부팅
- **비용 절감**: GCP는 신규 사용자에게 $300(43만원) 크레딧을 제공하여, 예산이 제한된 초기 팀에 적합.
    - AWS의 초기 $100 크레딧보다 자원이 좋다고 판단

### 인스턴스 선정 : e2-medium
- 인스턴스  스펙
    - vCPU: 2 vCPU
    - Memory: 4 GB
    - Region: asia-northeast3 (Seoul)
- 선정 근거
    - spring Boot 기준 대략 :
        - 스레드 1개당 Stack 512KB~1MB
        - 톰캣 기본 maxThreads 200
    - FastAPI(Uvicorn)도 :
        - async라 해도 외부 API는 결국 await 대기
    - 메모리 8GB는 :
        - JVM + DB + OS 캐시 고려 시 **여유 없음**
    - 16GB는:
        - GC 안정성
        - OS Page Cache
        - MySQL Buffer Pool 확보 가능

    - 우리서비스는 외부 API (3개) 사용이 많다.
        - 네트워크 왕복 지연
        - 예측 불가한 응답 시간
        - 간헐적인 타임아웃
    - 이 동안 서버 스레드/이벤트 루프는 **대기 상태지만 스레드를 점유**
    - QPS가 낮아도 **`동시 대기 요청 수는 순간적으로 늘어날 수 있음`**

QPS는 낮지만, 외부 API 대기로 인한 동시 대기 요청 수가 순간적으로 증가할 수 있다

### VPC 및 서브넷 설계 원칙
- 단일 인스턴스의 성격 상, 빠르게 배포가 가능한 퍼블릭 서브넷으로 구축

<br>

### 5-2. 개발 환경 세팅

### Nginx 도입 배경 및 구성 방식
**도입 배경**
- 비동기 처리 덕에 아파치보다 많은 유저 관리 가능
    - 확장성 고려
    - 비동기 이벤트 루프 방식으로 하나의 프로세스로 다중 요청 유지 가능
    - 아파치의 경우 스레드 기반, 요청마다 개별 스레드가 생겨 자원에 많은 부하 발생. 동시 접속자 증가 시 메모리 폭증으로 단일 인스턴스 환경에서 Spring Boot, MySQL과 메모리 경쟁 가능성
- 리버스 프록시 최적화
- 타 웹서버 대비 강력한 캐싱기능

<br>

**구성방식**
- Nginx Reverse Proxy 사용
- 모든 외부 트래픽 HTTPS 제공
- 스웨거 등 외부에서 접근해야되는 경우가 존재하기에 SSL 설정 진행
- 정적 리소스 캐싱 후 제공으로 성능 개선

<br>

### 5-3. 서브도메인 매핑 정책

| 대상 서비스 | 서브도메인 | 포트 | 설명 |
| --- | --- | --- | --- |
| 프론트엔드 | [www.devths.com](http://www.devths.com/) | 80, 443 → 3000 | SSL 제공, 정적 파일 빌드 |
| 백엔드 API | [api.devths.com](http://api.devths.com/) | 80, 443 → 8080 | SSL 제공, REST API 요청 처리 |
| AI 서버 | [ai.devths.com](http://ai.devths.com/) | 80, 443 → 8000 | SSL 제공, AI 모델 응답 처리용 API |
| DB (MySQL) | - | 3306 | 외부 비공개, 서버 내 서비스 간 접근만 허용 |

<br>

### 5-4. 복구 및 장애 대응

| 항목 | 목표 | 현실적 한계 |
| --- | --- | --- |
| RTO (Recovery Time Objective) | 30분 이내 | Big Bang 수작업 배포 특성상, 배포 중 오류가 발생하면 수동 확인과 복구에 시간이 더 소요될 수 있음. 실제 장애 발생 시 30분 내 복구가 항상 보장되지는 않음 |
| RPO (Recovery Point Objective) | 최근 배포 시점 기준 (수동 백업 기준) | 수동 백업 시점 이후의 데이터는 복구 불가. 특히 DB 변경이 많거나 트랜잭션이 많으면 일부 데이터 손실 가능 |