
## 목차

1. [SSE 선택 이유](#1-sse-선택-이유)
2. [SSE Troubleshooting — 협업 간 이슈](#2-sse-troubleshooting--협업-간-이슈)
3. [SSE Keepalive 504 해결](#3-sse-keepalive-504-해결)

---
## 1. SSE 선택 이유

### 1.1 요구사항

LLM 기반 채팅 서비스에서 사용자에게 **토큰 단위 실시간 스트리밍**을 제공해야 했습니다.

**스트리밍이 필요한 API:**

| API | 용도 | 특성 |
|-----|------|------|
| `/ai/chat` (NORMAL) | 일반 채팅 (RAG 기반) | 스트리밍 응답 |
| `/ai/chat` (INTERVIEW) | 면접 채팅 (질문 생성 + 꼬리질문) | 스트리밍 + 논스트리밍 혼합 |
| `/ai/interview/report` | 면접 평가 리포트 | 스트리밍 응답 |

### 1.2 SSE vs WebSocket 비교

| 항목 | SSE (Server-Sent Events) | WebSocket |
|------|--------------------------|-----------|
| **통신 방향** | 단방향 (서버 → 클라이언트) | 양방향 |
| **프로토콜** | HTTP/1.1, HTTP/2 | ws:// (독자 프로토콜) |
| **구현 복잡도** | ⭐ 낮음 | ⭐⭐⭐ 높음 |
| **인프라 호환성** | ⭐⭐⭐ (기존 HTTP 그대로) | ⚠️ 로드밸런서/프록시 설정 필요 |
| **자동 재연결** | 브라우저 기본 지원 (`EventSource`) | 직접 구현 필요 |
| **HTTP/2 멀티플렉싱** | ✅ 지원 | ❌ |

### 1.3 결정: SSE 채택

**핵심 근거:**

**1) LLM 응답의 통신 특성**

```
사용자 메시지 (POST) → [서버: LLM 호출] → 토큰 단위 스트리밍 응답 (SSE)
```

- LLM 응답은 항상 **서버 → 클라이언트 단방향**
- 사용자 메시지는 일반 **HTTP POST**로 전송 → 양방향 통신 불필요
- WebSocket의 양방향 기능은 오버엔지니어링

**2) LLM 업계 표준**

| 서비스 | 스트리밍 방식 |
|--------|-------------|
| OpenAI | SSE |
| Anthropic Claude | SSE |
| Google Gemini | SSE |
| Cohere | SSE |

> 대부분의 LLM API가 SSE를 사용 → 검증된 방식, 참고 자료 풍부

**3) 구현 단순성**

```python
# FastAPI SSE 구현 — 10줄 이내
from fastapi.responses import StreamingResponse

@app.post("/ai/chat")
async def chat(request: ChatRequest):
    async def generate():
        async for chunk in llm.stream(request.message):
            yield f"data: {json.dumps({'chunk': chunk})}\n\n"
        yield f"data: [DONE]\n\n"

    return StreamingResponse(generate(), media_type="text/event-stream")
```

WebSocket이었다면 연결 관리, 핸드셰이크, 재연결 로직, 상태 관리 등 추가 코드가 필요했을 것.

### 1.4 실제 구현 — SSE 헤더 설정

```python
# app/api/routes/v2/chat.py
return StreamingResponse(
    generate_chat_stream(request, session_store),
    media_type="text/event-stream",
    headers={
        "Cache-Control": "no-cache",       # 프록시 캐싱 방지
        "Connection": "keep-alive",        # 연결 유지
        "X-Accel-Buffering": "no",         # Nginx 버퍼링 비활성화
    },
)
```

**헤더별 역할:**

| 헤더 | 역할 |
|------|------|
| `Cache-Control: no-cache` | CDN/프록시가 SSE 스트림을 캐싱하지 않도록 방지 |
| `Connection: keep-alive` | HTTP 연결을 유지하여 스트리밍 지속 |
| `X-Accel-Buffering: no` | **Nginx가 응답을 버퍼링하지 않고 즉시 클라이언트에 전달** |

> `X-Accel-Buffering: no`가 없으면 Nginx가 응답을 모아서 한 번에 전달하려 하므로, 토큰 단위 스트리밍이 동작하지 않습니다.

---

## 2. SSE Troubleshooting — 협업 간 이슈

### 2.1 문제 상황: 메인 백엔드 SSE 프록시 이슈

AI 서비스는 독립 서버로 운영되며, 클라이언트는 **메인 백엔드(Spring)**를 통해 AI 서비스와 통신합니다.

```
Client (React) → Main Backend (Spring) → [Nginx] → AI Service (FastAPI)
                      ↑
                SSE 프록시 역할
```

**발생한 문제들:**

| # | 이슈 | 원인 | 영향 |
|---|------|------|------|
| 1 | 스트리밍이 한 번에 도착 | 메인 백엔드가 AI 응답을 **버퍼링** 후 한 번에 전달 | 토큰 단위 스트리밍 불가 |
| 2 | SSE 이벤트 파싱 실패 | AI 서비스의 SSE 포맷(`data: {...}\n\n`)과 메인 백엔드의 기대 포맷 불일치 | 프론트엔드에서 데이터 못 받음 |
| 3 | 연결 끊김 감지 불가 | 클라이언트 → 메인 백엔드 연결은 끊겼는데 메인 백엔드 → AI 연결은 유지 | 불필요한 LLM 호출 지속 |

### 2.2 해결 과정

**이슈 1: 버퍼링 문제**

메인 백엔드(Spring)에서 AI 서비스의 SSE 스트림을 **WebClient**로 받아 그대로 클라이언트에 전달하도록 수정.

```
[수정 전]
Main Backend: RestTemplate.getForObject() → 전체 응답 대기 → 한번에 전달 ❌

[수정 후]
Main Backend: WebClient.get().retrieve().bodyToFlux() → 청크 단위 즉시 전달 ✅
```

**이슈 2: SSE 포맷 통일**

AI 서비스에서 **표준 SSE 포맷**을 엄격하게 준수하도록 정리.

```
표준 SSE 포맷:
data: {"chunk": "안녕"}\n\n      ← 데이터 이벤트
data: {"type": "done"}\n\n       ← 종료 이벤트
: keepalive\n\n                   ← 코멘트 (클라이언트 무시)
data: [DONE]\n\n                  ← 스트림 종료 시그널
```

**이슈 3: 연결 끊김 대응**

`X-Accel-Buffering: no` 헤더 추가로 Nginx 버퍼링을 비활성화하고, 메인 백엔드에서 클라이언트 연결 끊김 시 AI 요청도 취소하도록 처리.

### 2.3 협업 교훈

> **SSE 프록시 구현 시, 중간 계층(메인 백엔드)이 스트림을 버퍼링하는지 반드시 확인해야 한다.**

SSE는 AI 서비스 단독으로는 정상 동작했으나, 메인 백엔드를 경유하면서 **버퍼링, 포맷 불일치, 연결 관리** 3가지 이슈가 동시 발생.
이는 AI 팀 단독으로는 재현/디버깅이 어려웠고, 메인 백엔드 팀과의 협업을 통해 해결했습니다.

---

## 3. SSE Keepalive 504 해결 

### 3.1 문제 상황

Celery + Gunicorn 도입 후, **면접 모드에서만** 504 Timeout이 발생했습니다.

**증상:**
- 일반 채팅 (`NORMAL` 모드): 정상 동작 (8초 내 응답)
- 면접 채팅 (`INTERVIEW` 모드 PHASE 1): 응답 없음 → **504 Gateway Timeout**

### 3.2 원인 분석

면접 PHASE 1은 5개 질문 세트를 **JSON으로 한 번에 생성**합니다.
LLM이 복잡한 JSON을 완성하는 데 **60~120초**가 소요되는데, 이 동안 **SSE 이벤트를 전혀 전송하지 않았습니다.**

```
Client → Main Backend → [Nginx] → Gunicorn → AI (FastAPI)
                           ↑
                proxy_read_timeout 60s (기본값)
                           ↑
          60초 동안 데이터 없음 → 504 반환 ❌
```

| 모드 | LLM 호출 방식 | 첫 SSE 이벤트 | 결과 |
|------|-------------|-------------|------|
| NORMAL | 스트리밍 (`async for chunk`) | ~즉시 | ✅ 정상 |
| **INTERVIEW PHASE 1** | **논스트리밍** (`await non_stream()`) | **60~120초 후** | ❌ 504 |

**Gunicorn 도입 전에 정상이었던 이유:**
- 기존 단독 Uvicorn 환경에서는 Nginx 프록시 계층이 없었음
- Gunicorn 도입과 함께 **Nginx 리버스 프록시 계층이 추가**되면서 idle timeout 발생


### 3.3 해결: SSE Keepalive 패턴

LLM 대기 전에 "생성 중" 이벤트를 즉시 전송하고, **25초 간격으로 SSE keepalive comment를 전송**하여 Nginx idle timer를 리셋합니다.

```python
# app/api/routes/v2/chat.py — INTERVIEW PHASE 1

# 1) 즉시 "생성 중" 이벤트 → Nginx idle timer 리셋
thinking_event = json.dumps(
    {"type": "thinking", "chunk": "⏳ 면접 질문을 생성하고 있습니다..."},
    ensure_ascii=False,
)
yield f"data: {thinking_event}\n\n"

# 2) LLM 논스트리밍 호출을 asyncio.create_task로 분리
llm_task = asyncio.create_task(
    rag.llm.generate_response_non_stream(
        user_message=init_prompt,
        system_prompt=system_prompt,
        max_tokens=settings.llm_max_tokens_interview,
    )
)

# 3) 25초마다 keepalive 전송 (Nginx idle timer 리셋)
try:
    while not llm_task.done():
        try:
            await asyncio.wait_for(asyncio.shield(llm_task), timeout=25)
            break
        except asyncio.TimeoutError:
            yield ": keepalive\n\n"  # SSE comment → 클라이언트에서 자동 무시
    full_response = llm_task.result()
finally:
    if not llm_task.done():
        llm_task.cancel()
```


### 3.4 핵심 패턴 해설

**`asyncio.shield(llm_task)`**
- 25초 timeout이 발생해도 **원본 태스크가 취소되지 않음**
- `shield` 없이 `wait_for`만 사용하면 timeout 시 태스크 자체가 cancel됨

**`": keepalive\n\n"`**
- SSE 표준 comment (`:`로 시작하는 라인)
- 클라이언트(`EventSource`)에서 **자동 무시**되지만, Nginx는 **데이터 수신으로 인식** → idle timer 리셋

**25초 간격 선택 근거:**
- Nginx `proxy_read_timeout` 기본값 60초의 절반 이하 → 안전 마진
- AWS ALB idle timeout 기본값 60초 고려
- LLM 응답 대기 중 2~4회 전송 예상 (60~120초 ÷ 25초)

### 3.5 SSE 이벤트 흐름 — 수정 전 vs 후

```
[수정 전 — 504 발생]

t=0s   : POST /ai/chat (INTERVIEW PHASE 1)
         ... (LLM 60~120초 대기, SSE 이벤트 없음)
t=60s  : Nginx → 504 Gateway Timeout ❌


[수정 후 — 정상 동작]

t=0s   : data: {"type": "thinking", "chunk": "⏳ 면접 질문을 생성하고 있습니다..."}  ← 즉시
t=25s  : : keepalive     ← SSE comment, Nginx idle timer 리셋
t=50s  : : keepalive     ← SSE comment, Nginx idle timer 리셋
t=70s  : data: {"chunk": "[Q1] 프로젝트에서 맡으신 역할은?"}  ← LLM 완료, 질문 스트리밍
         ...
         data: {"type": "session_state", "session": {...}}
         data: [DONE]
```

### 3.6 면접 스트림 시작 Keepalive

PHASE 1뿐 아니라 **면접 모드 진입 시점**에서도 즉시 keepalive를 전송합니다.

```python
# chat.py — 면접 모드 시작 시
elif mode == ChatMode.INTERVIEW:
    # SSE 스트림 즉시 오픈: Redis/RAG 등 첫 await 전에 keepalive를 전송해
    # 프록시(Nginx) 및 메인 백엔드의 첫 청크 대기 타임아웃을 방지
    yield ": keepalive\n\n"
```

**이유:**
- 면접 모드 진입 시 Redis 세션 조회, VectorDB 검색 등 **첫 await 전에 시간이 소요**
- 즉시 keepalive를 보내 SSE 연결이 살아있음을 알림
- 꼬리질문 생성 시에도 동일 패턴 적용:

```python
# 꼬리질문 생성 전 keepalive
yield ": keepalive\n\n"  # LLM 호출 전 프록시 타임아웃 방지
```

---


## 4. 아키텍처 종합

### 4.1 SSE 스트리밍 전체 흐름

```
[SSE 스트리밍 아키텍처]

Client (React)
  │ POST /ai/chat (message, mode, context)
  ▼
Main Backend (Spring WebClient)
  │ SSE 프록시 (bodyToFlux → 청크 단위 즉시 전달)
  ▼
Nginx
  │ proxy_read_timeout 60s
  │ X-Accel-Buffering: no (버퍼링 비활성화)
  ▼
Gunicorn (4 Uvicorn Workers)
  │
  ▼
FastAPI StreamingResponse
  │ media_type="text/event-stream"
  │
  ├─ NORMAL 모드: async for chunk in llm.stream() → 즉시 yield
  │
  ├─ INTERVIEW PHASE 1:
  │    yield "thinking" 이벤트 (즉시)
  │    asyncio.create_task(non_stream) + 25초 keepalive
  │    LLM 완료 → yield 질문 데이터
  │
  └─ INTERVIEW PHASE 2+:
       yield keepalive (즉시)
       async for chunk in llm.stream() → 즉시 yield
```

### 4.2 SSE 이벤트 타입 정리

| 이벤트 | 포맷 | 용도 | 클라이언트 처리 |
|--------|------|------|---------------|
| **chunk** | `data: {"chunk": "텍스트"}\n\n` | LLM 응답 토큰 | 화면에 표시 |
| **thinking** | `data: {"type": "thinking", "chunk": "⏳..."}\n\n` | 생성 중 알림 | 로딩 인디케이터 |
| **session_state** | `data: {"type": "session_state", ...}\n\n` | 면접 세션 상태 | 상태 업데이트 |
| **keepalive** | `: keepalive\n\n` | 프록시 timeout 방지 | **자동 무시** |
| **done** | `data: [DONE]\n\n` | 스트림 종료 | 연결 닫기 |

### 4.3 배운 점

1. **SSE는 LLM 스트리밍의 업계 표준** — 단방향 스트리밍에는 WebSocket보다 SSE가 구현/운영 모두 단순합니다. "양방향이니까 WebSocket"이라는 접근은 오버엔지니어링입니다.

2. **프록시 계층이 추가되면 idle timeout을 반드시 점검** — Gunicorn 도입이 Nginx 프록시 계층을 만들었고, 예상 못한 504를 발생시켰습니다. `asyncio.shield` + keepalive 패턴으로 코드 레벨에서 해결하여 인프라 설정 변경 없이 대응했습니다.

3. **SSE 프록시 구현 시 버퍼링 확인 필수** — 중간 계층(메인 백엔드)이 스트림을 버퍼링하면 토큰 단위 스트리밍이 무의미합니다. `X-Accel-Buffering: no` 헤더와 WebClient Flux 전달이 핵심이었습니다.