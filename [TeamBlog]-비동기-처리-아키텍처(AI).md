
## 목차

1. [비동기 처리 도입 배경](#1-비동기-처리-도입-배경)
2. [성능 개선 및 동시성 확보](#2-성능-개선-및-동시성-확보)
3. [Celery Fallback 전략](#3-celery-fallback-전략)
4. [Polling Troubleshooting](#4-polling-troubleshooting)

---

## 1. 비동기 처리 도입 배경

### 1.1 문제 상황

이력서/채용공고 파일을 업로드하면 **OCR 텍스트 추출 → LLM 분석 → VectorDB 임베딩**까지 한 번에 처리해야 합니다.
이 파이프라인은 **최소 20초~최대 2분**이 소요되는 CPU-bound 작업입니다.

초기에는 FastAPI의 `asyncio.create_task()`로 백그라운드 처리했으나, 근본적인 한계가 있었습니다.

```
[기존 아키텍처]

Client → POST /text-extract → Uvicorn (단일 Worker)
                                  │
                                  ├─ asyncio.create_task(OCR 처리)  ← 같은 이벤트 루프
                                  │     ↓
                                  │  CPU-bound 30초~2분 소요
                                  │  이벤트 루프 블로킹! ❌
                                  │
                                  └─ GET /task/{id} → 폴링 요청도 블로킹 → 504 Timeout ❌
```

### 1.2 핵심 문제 분석

| 문제 | 원인 | 영향 |
|------|------|------|
| **504 Gateway Timeout** | OCR/LLM 작업이 이벤트 루프를 블로킹 | API 응답 21~30초, Nginx timeout 초과 |
| **폴링 응답 지연** | 같은 Worker에서 OCR과 폴링이 경쟁 | 상태 확인 요청도 대기 |
| **동시 처리 불가** | 단일 이벤트 루프에서 CPU-bound 실행 | 2번째 요청부터 전부 블로킹 |

```python
# 문제의 코드 (기존)
asyncio.create_task(process_text_extract(task_storage))
# → 동일한 이벤트 루프에서 실행되어 다른 요청 처리 불가
```

### 1.3 비동기 통신 방식 선택 — 폴링 vs 콜백 vs WebSocket

비동기 처리된 작업의 결과를 클라이언트에게 전달하는 방식을 결정해야 했습니다.

| 항목 | 폴링 (Short Polling) | 콜백 (Webhook) | WebSocket |
|------|---------------------|---------------|-----------|
| **구현 복잡도** | ⭐ 낮음 | ⭐⭐ 중간 | ⭐⭐⭐ 높음 |
| **실시간성** | 폴링 간격만큼 지연 | 즉시 | 즉시 |
| **인프라 요구** | 없음 | 콜백 엔드포인트 필요 | WebSocket 서버 필요 |
| **신뢰성** | ⭐⭐⭐ Stateless | ⚠️ 콜백 실패 처리 복잡 | ⚠️ 연결 관리 복잡 |

**결정: Short Polling 채택**

- OCR/분석은 단발성 작업 → WebSocket의 양방향 통신 불필요
- 메인 백엔드 팀에서 콜백 엔드포인트를 별도로 구현해야 하는 부담 → 콜백 불채택
- 지수 백오프(1초→2초→4초→8초)로 불필요한 요청 최소화
- Stateless 특성으로 네트워크 끊김 시 자연스러운 재시도 가능

---
## 2. 성능 개선 및 동시성 확보
### 2.1 해결 전략: Celery + Redis 도입


CPU-bound 작업을 FastAPI 프로세스에서 **완전히 분리**하는 것이 핵심이었습니다.

**기술 선택지 비교:**

| 선택지 | 장점 | 단점 | 결정 |
|--------|------|------|------|
| Docker Replicas 증설 | 설정 간단 | 메모리 N배 증가, 내부 블로킹 미해결 | ❌ |
| Thread Pool Executor | asyncio 연동 쉬움 | GIL 제약, CPU-bound에 비효율 | ❌ |
| **Celery + Redis** | 이벤트 루프 완전 분리, 독립 스케일링 | 코드 리팩토링 필요 | ✅ 채택 |

**Celery를 선택한 핵심 근거:**
1. CPU-bound 작업이 **별도 프로세스**에서 실행 → 이벤트 루프 완전 비차단
2. 작업 큐 기반으로 **독립적 Worker 스케일링** 가능
3. 태스크별 큐 분리로 우선순위 관리 가능
4. 재시도 로직, Dead Letter Queue 등 **프로덕션 기능 내장**

### 2.2 개선된 아키텍처

```
[개선된 아키텍처]

Client
  │
  ▼
Gunicorn (4 Uvicorn Workers) : 동시 요청 처리
  │
  ├─ POST /text-extract
  │     ↓
  │  task.delay(task_id, data) → Redis Queue (DB 1) 전송
  │     ↓
  │  즉시 202 Accepted 반환 ✅ (블로킹 없음)
  │
  ├─ GET /task/{id} → Redis (DB 2)에서 상태 조회
  │     ↓
  │  즉시 응답 ✅ (100ms 이내)
  │
  [Celery Worker] (별도 컨테이너)
  │
  └─ process_text_extract_task 실행
       ↓
    OCR + LLM 처리 (30초~2분) ← FastAPI와 완전 분리
       ↓
    Redis에 결과 저장
```

### 2.3 Redis DB 분리 전략 

단일 Redis 인스턴스(ElastiCache)를 논리적으로 3개 DB로 분리하여 관심사를 명확히 구분했습니다.

```
Redis (AWS ElastiCache)
├── DB 0: 세션 저장소 (RedisSessionStore — 면접 세션)
├── DB 1: Celery 브로커 (메시지 큐 — 태스크 전달)
└── DB 2: Celery 결과 저장 (태스크 결과 + 상태)
```

**분리 이유:**
- DB 0의 세션 TTL(1시간)과 DB 2의 태스크 결과 TTL(24시간)이 다름
- `FLUSHDB`로 특정 DB만 초기화 가능 (장애 격리)
- 모니터링 시 DB별 키 수로 병목 구간 식별 가능

### 2.4 Celery 태스크 구현

```python
# app/tasks/text_extract_tasks.py
@celery_app.task(bind=True, name="app.tasks.text_extract_tasks.process_text_extract_task")
def process_text_extract_task(
    self,
    task_id: str,
    user_id: str,
    resume_data: dict,
    job_posting_data: dict,
    model: str = "gemini",
):
    """텍스트 추출 + 임베딩 저장 Celery 태스크.
    
    별도 Worker 프로세스에서 실행 → FastAPI 이벤트 루프 비차단.
    """
    try:
        result = asyncio.run(
            _process_text_extract_async(
                task_id=task_id,
                user_id=user_id,
                resume_data=resume_data,
                job_posting_data=job_posting_data,
                model=model,
            )
        )
        return result
    except Exception as e:
        # 실패 시 자동 재시도 (최대 2회, 60초 간격)
        raise self.retry(exc=e, countdown=60, max_retries=2) from e
```

**설계 포인트:**
- `bind=True`로 `self` 참조 → `.retry()` 메서드로 자동 재시도
- `asyncio.run()`으로 Worker 프로세스 내 별도 이벤트 루프 생성
- `countdown=60, max_retries=2`로 일시적 장애(LLM API 429 등) 대응

### 2.5 API 엔드포인트 변경

```python
# app/api/routes/v2/text_extract.py

# 개선 전 (문제)
asyncio.create_task(process_text_extract(task_storage))
return {"task_id": task_id, "status": "processing"}  # 즉시 반환이지만 루프 블로킹

# 개선 후 (해결)
process_text_extract_task.delay(
    task_id=task_key,
    user_id=request.user_id,
    resume_data=request.resume.model_dump(),
    job_posting_data=request.job_posting.model_dump(),
    model=model,
)
return AsyncTaskResponse(task_id=task_id, status=TaskStatus.PROCESSING)  # 진짜 즉시 반환
```

**`.delay()` 호출 시점에서 발생하는 일:**
1. 태스크 메시지가 JSON으로 직렬화
2. Redis DB 1(Broker)에 메시지 전송
3. 즉시 `AsyncResult` 객체 반환 (블로킹 없음, ~수ms)
4. Celery Worker가 Redis에서 메시지를 consume하여 별도 프로세스에서 실행

### 2.6 태스크 큐 분리 — 멀티 Worker 아키텍처

```python
# app/tasks/celery_app.py
celery_app.conf.update(
    task_routes={
        "app.tasks.text_extract_tasks.*": {"queue": "text_extract"},
        "app.tasks.masking_tasks.*":      {"queue": "masking"},
        "app.tasks.evaluation_tasks.*":   {"queue": "evaluation"},
        "app.tasks.trend_tasks.*":        {"queue": "trend_crawl"},
        "app.tasks.sagemaker_sync_tasks.*": {"queue": "sagemaker_sync"},
    },
)
```

**큐 분리 설계 이유:**
- `text_extract` 큐: OCR+LLM (CPU-bound, 고우선순위)
- `trend_crawl` 큐: 주간 크롤링 (I/O-bound, 저우선순위)
- `sagemaker_sync` 큐: ML 데이터 동기화 (배치, 저우선순위)
- 큐별 전담 Worker를 할당하여 OCR 작업이 크롤링에 밀리지 않도록 격리

### 2.7 Docker Compose + Gunicorn 전환

빅뱅 배포에서 Docker Compose 기반으로 전환하면서, Gunicorn 4 Workers를 도입하여 동시 요청 처리 능력을 확보했습니다.

```yaml
# docker-compose.cicd.yml
services:
  ai-service:
    image: ai-endpoint:latest
    command: poetry run gunicorn app.main:app -w 4 -k uvicorn.workers.UvicornWorker
    #                                     ↑ Worker 4개 → 동시 4개 요청 처리
    ports:
      - "8000:8000"

  celery_worker_extract:
    image: ai-endpoint:latest
    command: poetry run celery -A app.tasks.celery_app worker -Q text_extract,masking,evaluation
    #                                                         ↑ 3개 큐 담당

  celery_worker_trend:
    image: ai-endpoint:latest
    command: poetry run celery -A app.tasks.celery_app worker -Q trend_crawl,sagemaker_sync
    #                                                         ↑ 배치 작업 전담

  celery_beat:
    image: ai-endpoint:latest
    command: poetry run celery -A app.tasks.celery_app beat
    #       ↑ 주간 스케줄러 (크롤링 + SageMaker 동기화)
```

**Gunicorn 4 Workers 선택 근거:**
- EC2 vCPU 2개 × 2 = 4 Workers (경험적 공식: `2 × CPU + 1`, 메모리 제약 고려)
- 단일 Uvicorn 대비 **동시 4배 요청 처리**, Worker 충돌 시 자동 재생성

### 2.8 성능 개선 결과

| 지표 | 개선 전 | 개선 후 | 개선율 |
|------|---------|---------|--------|
| **API 응답 시간** | 21~30초 (블로킹) | < 5초 (즉시 응답) | **76% 단축** |
| **504 타임아웃** | 빈번 발생 | 0건 | **100% 해결** |
| **동시 요청 처리** | 1개 (블로킹) | Gunicorn 4 + Celery Workers | **대폭 향상** |
| **폴링 응답** | OCR과 경쟁 → 지연 | Redis 조회 ~100ms | **즉시 응답** |

> **중요: "실제 OCR 처리 속도가 빨라진 것이 아니라, 사용자 체감 응답이 빨라진 것"**
>
> OCR+LLM 처리는 여전히 20~90초 소요됩니다. 개선 포인트는 **사용자가 기다리지 않아도 되게** 만든 것입니다.
> 즉시 202 응답 → 폴링으로 진행 상태 확인 → 완료 시 결과 수신.

---
## 3. Celery Fallback 전략


### 3.1 문제 정의

Celery는 Redis 브로커에 의존합니다. **Redis(ElastiCache)에 연결할 수 없으면 서비스 전체가 중단**됩니다.

프로덕션 환경에서 Redis 장애는 일시적(네트워크 지연, ElastiCache 패치)일 수 있으므로,
Redis 불가 시에도 **서비스가 계속 동작**해야 합니다.

### 3.2 해결: Graceful Degradation 패턴

Redis 연결 상태를 30초 TTL로 캐싱하여 매 요청마다 ping하지 않고, 실패 시 `asyncio.create_task()`로 자동 전환합니다.

```python
# app/tasks/celery_utils.py
_CACHE_TTL = 30  # 30초마다 Redis 연결 상태 확인

def is_celery_available() -> bool:
    """Celery 브로커(Redis) 연결 상태 확인.
    
    Redis ping 테스트로 확인하며, 결과를 30초간 캐싱합니다.
    """
    global _last_check_time, _last_check_result
    
    current_time = time.time()
    if current_time - _last_check_time < _CACHE_TTL:
        return _last_check_result  # 캐시된 결과 반환
    
    try:
        r = redis.from_url(broker_url, socket_connect_timeout=2, socket_timeout=2)
        r.ping()
        _last_check_result = True
    except Exception:
        _last_check_result = False  # Redis 불가 → Celery 비활성화
    
    _last_check_time = current_time
    return _last_check_result
```

```python
# app/api/routes/v2/text_extract.py — Fallback 적용
if is_celery_available():
    # 정상 경로: Celery Worker에서 실행
    process_text_extract_task.delay(task_id=task_key, ...)
    logger.info("[TextExtract] Celery 태스크 등록 완료")
else:
    # Fallback: asyncio.create_task로 실행
    asyncio.create_task(_process_text_extract_async(task_id=task_key, ...))
    logger.warning("[TextExtract] Celery 불가 → asyncio fallback")
```

### 3.3 Redis 세션 저장소 3-Tier Fallback

Celery 뿐 아니라 **면접 세션 저장소(RedisSessionStore)**에도 3단계 Fallback을 구현했습니다.

```
세션 조회 요청
  │
  ├─ 1단계: Redis 조회 ✅ (정상 시)
  │
  ├─ 2단계: Redis 실패 → in-memory dict 조회 (빠른 접근)
  │
  └─ 3단계: in-memory 없음 → 파일 fallback 조회 (서버 재시작 대비)
```

```python
# app/infrastructure/session/redis.py
async def get(self, key: str):
    try:
        data = await self._redis.get(full_key)  # 1단계: Redis
        if data:
            return json.loads(data)
    except Exception:
        pass
    
    if key in self._fallback:  # 2단계: in-memory
        return self._fallback[key]
    
    return self._file_fallback.get(key)  # 3단계: 파일

async def set(self, key: str, value: dict, ttl: int = None):
    self._fallback[key] = value  # 항상 in-memory에도 저장
    self._save_file_fallback(key, value)  # 항상 파일에도 저장
    try:
        await self._redis.set(full_key, json.dumps(value), ex=ttl)  # Redis 저장 시도
    except Exception:
        logger.warning("Redis 저장 실패 → in-memory + 파일 fallback 작동 중")
```

**설계 원칙:**
- **쓰기**: 항상 3곳 모두에 저장 (Redis + in-memory + 파일)
- **읽기**: Redis → in-memory → 파일 순서로 시도
- **결과**: Redis 장애 시에도 면접 세션이 유실되지 않음

### 3.4 Fallback 동작 매트릭스

| 상황 | Celery | 세션 저장소 | 서비스 상태 |
|------|--------|-----------|-----------|
| Redis 정상 | Celery Worker 실행 | Redis 저장 | ✅ 정상 |
| Redis 일시 장애 | asyncio fallback | in-memory fallback | ⚠️ 성능 저하 (동작) |
| Redis 장기 장애 | asyncio fallback | 파일 fallback | ⚠️ 성능 저하 (동작) |
| 서버 재시작 후 Redis 복구 전 | asyncio fallback | 파일에서 세션 복원 | ⚠️ 세션 유지됨 |

> **핵심**: Redis가 죽어도 서비스는 죽지 않는다.

---
## 4. Polling Troubleshooting

### 4.1 태스크 상태 저장소 전환 — in-memory → Redis

**문제:**

초기에는 태스크 상태를 FastAPI 프로세스 내 **Python dict(in-memory)**에 저장했습니다.

```python
# 기존 (문제)
task_storage = {}  # FastAPI 프로세스 메모리

@app.post("/text-extract")
async def text_extract(request):
    task_id = str(uuid.uuid4())
    task_storage[task_id] = {"status": "processing"}
    asyncio.create_task(process_ocr(task_id, task_storage))
    return {"task_id": task_id}

@app.get("/task/{task_id}")
async def get_status(task_id: str):
    return task_storage.get(task_id, {"status": "not_found"})
```

| 문제 | 원인 | 영향 |
|------|------|------|
| **Gunicorn 다중 Worker 간 상태 불공유** | Worker마다 별도 메모리 공간 | Worker A에서 등록한 태스크를 Worker B가 조회 불가 |
| **서버 재시작 시 태스크 상태 유실** | 메모리에만 저장 | 처리 중인 태스크의 결과를 받을 수 없음 |
| **Celery Worker와 상태 동기화 불가** | Celery는 별도 프로세스 | Celery Worker가 완료해도 FastAPI 메모리에 반영 안 됨 |

```
[문제 상황: Gunicorn 4 Workers + in-memory]

Worker A: task_storage = {"task_1": "processing"}  ← POST 요청 수신
Worker B: task_storage = {}                        ← GET 폴링 → "not_found" ❌
Worker C: task_storage = {}
Worker D: task_storage = {}
```

**해결: Redis 기반 태스크 저장소**

Celery 도입과 함께 태스크 상태 저장소를 **Redis(DB 2)**로 전환하여, 모든 Worker와 Celery Worker가 동일한 상태를 공유합니다.

```python
# 개선 후: Redis 기반 공유 저장소
@app.post("/text-extract")
async def text_extract(request, task_storage=Depends(get_legacy_task_storage)):
    task_id = request.task_id
    task_storage.save(task_key, {        # Redis에 저장
        "status": TaskStatus.PROCESSING,
        "created_at": datetime.now().isoformat(),
    })
    process_text_extract_task.delay(...)  # Celery Worker가 완료 후 Redis 업데이트
    return AsyncTaskResponse(task_id=task_id, status=TaskStatus.PROCESSING)
```

```
[해결: Redis 공유 저장소]

Worker A: POST → Redis에 저장 ✅
Worker B: GET  → Redis에서 조회 ✅ (같은 태스크 상태 공유)
Celery Worker: 완료 → Redis 업데이트 ✅
```

### 4.2 폴링 응답 블로킹 — OCR과 경쟁

**문제:**

Celery 도입 **이전**, `asyncio.create_task()`로 OCR을 처리하던 시절에는 폴링 요청(`GET /task/{id}`)도 같은 이벤트 루프에서 경쟁했습니다.

```
[이벤트 루프 경쟁 상황]

이벤트 루프 (Uvicorn 단일 Worker):
  t=0s   : POST /text-extract → asyncio.create_task(OCR 시작)
  t=1s   : GET /task/{id} → 대기... (OCR이 이벤트 루프 점유 중)
  t=5s   : GET /task/{id} → 대기...
  t=21s  : OCR 완료 → 이벤트 루프 해방
  t=21s  : GET /task/{id} → 응답 반환 (21초 지연 ❌)
```

클라이언트는 1초 간격으로 폴링을 보내지만, 이벤트 루프가 OCR에 점유되어 **폴링 응답이 21초 뒤에야** 반환되었습니다.

**해결:**

Celery 도입으로 OCR이 **별도 프로세스**에서 실행되면서, FastAPI 이벤트 루프는 폴링 요청만 처리합니다.

```
[Celery 도입 후]

FastAPI 이벤트 루프:
  t=0s   : POST /text-extract → task.delay() (Redis에 전달, ~5ms)
  t=1s   : GET /task/{id} → Redis 조회 → "processing" (즉시 응답 ✅)
  t=3s   : GET /task/{id} → Redis 조회 → "processing" (즉시 응답 ✅)
  t=25s  : GET /task/{id} → Redis 조회 → "completed" + 결과 (즉시 응답 ✅)

Celery Worker (별도 프로세스):
  t=0s~25s: OCR + LLM 처리 → 완료 시 Redis 업데이트
```

### 4.3 폴링 지수 백오프 전략

불필요한 폴링 요청을 최소화하기 위해 **지수 백오프(Exponential Backoff)**를 적용했습니다.

```
폴링 간격 변화:
  1초 → 2초 → 4초 → 8초 (최대)

  t=0s  : POST /text-extract → 202 Accepted
  t=1s  : GET /task/{id} → "processing"     (간격: 1초)
  t=3s  : GET /task/{id} → "processing"     (간격: 2초)
  t=7s  : GET /task/{id} → "processing"     (간격: 4초)
  t=15s : GET /task/{id} → "processing"     (간격: 8초)
  t=23s : GET /task/{id} → "completed" ✅   (간격: 8초)
```

**총 폴링 요청 수 비교:**
- 고정 1초 간격: ~23회
- 지수 백오프: ~5회 (**78% 감소**)

### 4.4 전체 Troubleshooting 타임라인

| 순서 | 문제 | 원인 | 해결 
|------|------|------|------|
| 1 | OCR 응답 21초 → 504 | `asyncio.create_task()` 이벤트 루프 블로킹 | Celery + Redis 도입 | 
| 2 | 폴링 응답 블로킹 | OCR과 같은 이벤트 루프에서 경쟁 | Celery로 OCR 분리 → 폴링 즉시 응답 |
| 3 | 다중 Worker 간 상태 불공유 | in-memory dict 사용 | Redis 기반 태스크 저장소 전환 | 
| 4 | Redis 장애 시 서비스 중단 | Celery 브로커 의존 | Celery Fallback + 3-Tier 세션 |

---

## 5. 아키텍처 종합

### 5.1 최종 아키텍처 다이어그램

```
                          ┌──────────────────────────────────────┐
                          │  Docker Compose 클러스터               │
                          │                                      │
  [Client]                │  ┌──────────────────────────────┐    │
     │                    │  │ ai-service                    │    │
     │ POST /text-extract │  │ Gunicorn (4 Uvicorn Workers)  │    │
     │ ──────────────────►│  │   └─ task.delay() → Redis ─────┐  │
     │ ◄── 202 Accepted   │  └──────────────────────────────┘ │  │
     │                    │                                    │  │
     │ GET /task/{id}     │  ┌──────────────────────────────┐ │  │
     │ ──────────────────►│  │ Redis (ElastiCache)           │ │  │
     │ ◄── {status: ...}  │  │  DB 0: 세션 저장소             │◄┘  │
     │                    │  │  DB 1: Celery 브로커            │    │
     │                    │  │  DB 2: Celery 결과              │    │
     │                    │  └──────────────────────────────┘    │
     │                    │       ▲ consume                      │
     │                    │  ┌────┴─────────────────────────┐    │
     │                    │  │ celery_worker_extract         │    │
     │                    │  │  -Q text_extract,masking,eval │    │
     │                    │  │  └─ OCR+LLM (별도 프로세스)    │    │
     │                    │  └──────────────────────────────┘    │
     │                    │  ┌──────────────────────────────┐    │
     │                    │  │ celery_worker_trend           │    │
     │                    │  │  -Q trend_crawl,sagemaker     │    │
     │                    │  └──────────────────────────────┘    │
     │                    │  ┌──────────────────────────────┐    │
     │                    │  │ celery_beat (스케줄러)          │    │
     │                    │  │  크롤링/SageMaker 매주 실행     │    │
     │                    │  └──────────────────────────────┘    │
     │                    └──────────────────────────────────────┘
```

### 5.2 기술 스택 요약

| 영역 | 기술 | 역할 |
|------|------|------|
| **API 서버** | FastAPI + Gunicorn + Uvicorn Workers | HTTP 요청 처리, 동시성 확보 |
| **비동기 처리** | Celery | CPU-bound 작업 분리 (OCR/LLM/크롤링) |
| **메시지 브로커** | Redis (AWS ElastiCache) | 태스크 큐 + 결과 저장 + 세션 관리 |
| **컨테이너** | Docker Compose | 서비스 오케스트레이션 |
| **Fallback** | asyncio.create_task + in-memory + 파일 | Graceful Degradation |

### 5.3 배운 점

1. **`asyncio.create_task()`는 I/O-bound에만 적합** — CPU-bound 작업은 별도 프로세스(Celery Worker)로 분리해야 이벤트 루프 블로킹을 완전히 해소할 수 있습니다.

2. **속도 개선이 아닌 응답 구조 개선** — OCR 처리 자체는 여전히 20~90초 걸립니다. "빨라졌다"가 아니라 "사용자가 기다리지 않아도 되게 만들었다"가 정확한 표현입니다.

3. **다중 Worker 환경에서는 in-memory 상태 공유가 불가능** — Gunicorn Worker마다 별도 메모리 공간이므로, 태스크 상태는 반드시 Redis 같은 외부 저장소에 저장해야 합니다.

4. **Fallback은 설계 시점에 포함해야 한다** — 장애가 나고 나서 급하게 만든 Fallback은 테스트 부족으로 오히려 버그를 만듭니다. Celery 도입 시점에 `is_celery_available()` 체크와 asyncio fallback을 함께 구현했습니다.

---