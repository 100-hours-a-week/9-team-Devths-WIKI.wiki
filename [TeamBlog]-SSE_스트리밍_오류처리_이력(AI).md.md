# SSE 스트리밍 오류 처리 이력 (AI)

9-team-Devths-AI 저장소에서 채팅 SSE 스트리밍·리포트 모드·504/422 대응을 위해 진행한 커밋을 **시간 흐름순**으로 정리한 문서입니다.

---

## 1. API 스키마·Swagger 보강

### 1.1 ChatRequest Swagger 예시 및 면접 리포트 예시 추가

| 항목 | 내용 |
|------|------|
| **커밋** | [108cbc79](https://github.com/100-hours-a-week/9-team-Devths-AI/commit/108cbc79c225bf17422194f53e50a0675bd961d5) |
| **메시지** | ChatRequest Swagger 예시에 model 필드 추가 및 면접 리포트 예시 추가 |

**처리 내용**
- Swagger(OpenAPI) 문서에서 `ChatRequest` 예시에 `model` 필드를 추가해 클라이언트가 어떤 값을 보내야 하는지 명확히 함.
- 면접 리포트 모드 사용 예시를 문서에 추가해, 리포트 모드 호출 시 요청 형식을 안내.

**목적**
- API 스키마 불일치로 인한 422 Validation Error를 예방하기 위한 문서·예시 정리.

---

## 2. 리포트 모드 및 채팅 API 스키마 리팩터

### 2.1 리포트 모드 추가 및 채팅 API 스키마 정리

| 항목 | 내용 |
|------|------|
| **커밋** | [3c92d4bb](https://github.com/100-hours-a-week/9-team-Devths-AI/commit/3c92d4bbaa2e26ce295befc72b8886584bb84553) |
| **메시지** | Add report mode and refactor chat API schema |

**처리 내용**
- 면접 **리포트 모드** 기능 추가: 스트리밍 채팅과 구분된 리포트 생성 플로우 구현.
- 채팅 API 스키마 리팩터: 리포트 모드에 맞는 요청/응답 구조 정리 및 스키마 통일.

**목적**
- 면접 종료 후 한 번에 리포트를 받는 use case 지원 및 스키마 일관성 확보.

---

## 3. 422 검증 오류 대응

### 3.1 로깅 개선 및 422 검증 오류 처리 추가

| 항목 | 내용 |
|------|------|
| **커밋** | [fc88d09b](https://github.com/100-hours-a-week/9-team-Devths-AI/commit/fc88d09b2f59704e71990ebea7bb38b7640039e5) |
| **메시지** | 로깅 개선 및 422 검증 오류 처리 추가 |

**처리 내용**
- 422 Unprocessable Entity(요청 바디 검증 실패) 발생 시 로그를 보강해 원인 파악이 쉽도록 함.
- 422 상황에 대한 서버 측 처리(예: 예외 핸들링·에러 메시지 정리) 추가.

**목적**
- 리포트 모드·일반 채팅 요청 시 `model` 등 필드 누락/형식 오류로 422가 나는 문제를 진단·대응.

---

### 3.2 면접 리포트 모드 422 검증 오류 처리

| 항목 | 내용 |
|------|------|
| **커밋** | [b38257a1](https://github.com/100-hours-a-week/9-team-Devths-AI/commit/b38257a1df672540787510c277bd27e0b38c5aed) |
| **메시지** | Handle 422 validation error for interview report mode |

**처리 내용**
- **면접 리포트 모드** 전용 422 처리 로직 추가.
- 리포트 모드 요청에서 필수 필드 누락·타입 불일치 시 적절한 에러 응답과 메시지 반환.
- 클라이언트가 수정할 수 있도록 어떤 필드에서 검증에 실패했는지 명시.

**목적**
- 리포트 모드 호출 시 422가 나는 경우를 줄이고, 나더라도 원인을 빠르게 파악할 수 있도록 함.

---

## 4. 504 타임아웃 방지 (로깅·SSE Heartbeat)

### 4.1 로깅 개선 및 SSE Heartbeat로 504 방지

| 항목 | 내용 |
|------|------|
| **커밋** | [4a06f0e2](https://github.com/100-hours-a-week/9-team-Devths-AI/commit/4a06f0e2c497a94ba4cd49819e7e367ca0a8460d) |
| **메시지** | Improve logging and add SSE heartbeat for 504 timeout prevention |

**처리 내용**
- **SSE heartbeat** 도입: 스트리밍 중 오래 걸리는 LLM 응답 구간에서도 주기적으로 빈 데이터(또는 heartbeat 전용 이벤트)를 보내 연결이 유지되도록 함.
- 로깅 개선: 스트리밍 구간·에러 구간에서 로그를 추가해 504 발생 직전 상황을 추적 가능하게 함.

**목적**
- 프록시·로드밸런서·클라이언트에서 **일정 시간 데이터가 없으면 연결을 끊어 504 Gateway Timeout**이 나는 문제를 완화.

---

## 5. SSE 포맷 표준화 및 ChromaDB None 필터

### 5.1 SSE 포맷 통일 및 ChromaDB None 필터링

| 항목 | 내용 |
|------|------|
| **커밋** | [08916a45](https://github.com/100-hours-a-week/9-team-Devths-AI/commit/08916a45e1051be841c50eef101d648afd81d14e) |
| **메시지** | Standardize SSE format and add ChromaDB None filtering |

**처리 내용**
- **SSE 포맷 표준화**: `event`, `data`, 주석 라인 등 SSE 스펙에 맞게 형식을 통일해 다양한 클라이언트·프록시에서 안정적으로 파싱되도록 함.
- **ChromaDB None 필터링**: RAG/벡터 검색 시 `metadata` 등에 `None`이 들어가 ChromaDB 쿼리 오류가 나는 경우를 방지하기 위해, 쿼리 전에 `None` 값을 제거하거나 필터 조건에서 제외하는 처리 추가.

**목적**
- SSE 파싱 오류 및 ChromaDB 예외로 인한 스트리밍 중단을 줄이기 위함.

---

## 6. 채팅 엔드포인트 SSE 헤더 추가

### 6.1 채팅 엔드포인트에 SSE 헤더 추가

| 항목 | 내용 |
|------|------|
| **커밋** | [9b712c3b](https://github.com/100-hours-a-week/9-team-Devths-AI/commit/9b712c3bb6b52203cb5383008b312d4789a0dfc0) |
| **메시지** | Add SSE headers to chat endpoint |

**처리 내용**
- 채팅 스트리밍 응답에 **SSE용 HTTP 헤더** 명시적 설정:
  - `Content-Type: text/event-stream`
  - `Cache-Control: no-cache`
  - `Connection: keep-alive`
  - 필요 시 `X-Accel-Buffering: no` (Nginx 버퍼링 비활성화) 등.
- 클라이언트와 중간 프록시가 응답을 SSE 스트림으로 올바르게 인식하도록 함.

**목적**
- 브라우저·프록시가 응답을 일반 JSON으로 취급하거나 버퍼링해 스트리밍이 깨지는 현상을 방지.

---

## 7. 머지 커밋 (PR 반영)

### 7.1 PR #38 머지 — SSE 포맷 및 ChromaDB None 필터

| 항목 | 내용 |
|------|------|
| **커밋** | [1b0268fd](https://github.com/100-hours-a-week/9-team-Devths-AI/commit/1b0268fd42403a46587acb337765df92db78c159) |
| **메시지** | Merge PR #38 (Fix: sse 포맷 & chromadb none filter) |

**처리 내용**
- 위 5번 항목(SSE 포맷 표준화 + ChromaDB None 필터링)을 포함한 PR #38을 `develop`(또는 해당 기본 브랜치)에 반영.

---

### 7.2 PR #39 머지 — SSE 헤더 추가

| 항목 | 내용 |
|------|------|
| **커밋** | [5bc83a8e](https://github.com/100-hours-a-week/9-team-Devths-AI/commit/5bc83a8e8b4668ccc2d90e0dad1d750ca7279330) |
| **메시지** | Merge PR #39 (feat: Add SSE headers to chat endpoint) |

**처리 내용**
- 위 6번 항목(채팅 엔드포인트 SSE 헤더 추가)을 포함한 PR #39를 기본 브랜치에 반영.  
- 변경 파일: `app/api/routes/ai.py` (+9, -1).

---

## 요약: 오류 유형별 대응

| 오류/현상 | 대응 커밋 | 조치 요약 |
|-----------|-----------|-----------|
| **422 Validation Error** | 108cbc79, 3c92d4bb, fc88d09b, b38257a1 | Swagger 예시·스키마 정리, 리포트 모드 스키마, 422 로깅·전용 처리 |
| **504 Timeout** | 4a06f0e2 | 로깅 개선, SSE heartbeat로 유휴 구간에도 데이터 전송 |
| **SSE 파싱/연결 문제** | 08916a45, 9b712c3b, 1b0268fd, 5bc83a8e | SSE 포맷 표준화, SSE 헤더 명시, ChromaDB None 필터 |
