# AI Server API 명세서

> **프로젝트:** Devths AI 취업 도우미  
> **작성일:** 2026-01-13  
> **API 버전:** v1.0

---

## 📋 업데이트 기록

| 날짜 | 버전 | 변경 내용 | 작성자 |
|------|------|----------|--------|
| 2026-01-13 | v1.0 | 초기 API 설계 완료 | AI 팀 |
| 2026-01-10 | v0.9 | 5개 API로 통합 (9개 → 5개) | AI 팀 |
| 2026-01-08 | v0.8 | 스트리밍 API 추가 | AI 팀 |

---

## 📚 Table of Contents

### API 엔드포인트 목록
- [1. 텍스트 추출 + 임베딩 저장](#1-텍스트-추출--임베딩-저장) - `POST /ai/text/extract`
- [2. 모든 LLM 응답 (대화/분석/면접)](#2-모든-llm-응답-대화분석면접) - `POST /ai/chat`
- [3. 캘린더 일정 파싱](#3-캘린더-일정-파싱) - `POST /ai/calendar/parse`
- [4. 게시판 첨부파일 마스킹](#4-게시판-첨부파일-마스킹) - `POST /ai/masking/draft`

### 공통 사항
- [공통 에러 응답 형식](#공통-에러-응답-형식)
- [비동기 처리 폴링 엔드포인트](#비동기-처리-폴링-엔드포인트) - `GET /ai/task/{task_id}`
- [공통 사항](#공통-사항) (인증, 타임아웃, Rate Limiting)
- [헷갈리기 쉬운 포인트](#헷갈리기-쉬운-포인트)

---

## API 목록 요약

| # | Endpoint | Method | 설명 | 처리방식 |
|---|----------|--------|------|----------|
| 1 | `/ai/text/extract` | POST | 텍스트 추출 + 임베딩 저장 (파일/텍스트 모두 지원) | 🔄 비동기 |
| 2 | `/ai/chat` | POST | 모든 LLM 응답 (대화/분석/면접 질문/리포트) | 📡 스트리밍 |
| 3 | `/ai/calendar/parse` | POST | 일정 정보 파싱 | ⚡ 동기 |
| 4 | `/ai/masking/draft` | POST | 게시판 첨부파일 1차 마스킹 | 🔄 비동기 |

---

## 1. 텍스트 추출 + 임베딩 저장

> **사용처:**
> - **채팅방:** 대화 시작 시 이력서/포트폴리오/채용공고 업로드 (파일 또는 텍스트)
> - **게시판:** 게시글 작성 시 첨부파일 또는 텍스트로 이력서/포트폴리오 업로드
> 
> **처리 내용:**
> - 파일(PDF/이미지) → OCR/VLM으로 텍스트 추출
> - 텍스트 직접 입력 → 그대로 사용
> - **VectorDB 임베딩 저장 (AI 서버 내부 처리)**
> - **백엔드에는 추출된 텍스트만 반환**

<details>
<summary><b>1.1 API | Endpoint</b></summary>

| 항목 | 내용 |
|------|------|
| **Endpoint** | `POST /ai/text/extract` |
| **용도** | 파일 또는 텍스트에서 내용을 추출하고 VectorDB에 임베딩 저장 |
| **처리방식** | **비동기** (파일 처리 시간 소요 가능) |

</details>

<details>
<summary><b>1.2 시퀀스 다이어그램</b></summary>

```mermaid
sequenceDiagram
    participant BE as Backend
    participant AI as AI Server
    participant VDB as VectorDB

    BE->>AI: POST /ai/text/extract (+ callback_url)
    AI-->>BE: { task_id, status: "processing" }
    
    alt 파일 입력
        Note over AI: OCR/VLM 처리
        AI->>AI: 텍스트 추출
    else 텍스트 입력
        Note over AI: 텍스트 그대로 사용
    end
    
    AI->>AI: 텍스트 청킹
    AI->>AI: Gemini Embedding 생성
    AI->>VDB: 벡터 저장 (내부 처리)
    
    Note over AI: 처리 완료!
    AI->>BE: POST {callback_url} (완료 알림)
    BE-->>AI: 200 OK
```

</details>

<details>
<summary><b>1.3 Request</b></summary>

**파일 입력:**
```json
{
  "type": "resume",
  "user_id": "user_456",
  "document_id": "resume_123",
  "file_url": "https://s3.../resume.pdf",
  "file_type": "pdf",
  "callback_url": "https://backend.example.com/api/ai/callback/text-extract"
}
```

**텍스트 입력:**
```json
{
  "type": "resume",
  "user_id": "user_456",
  "document_id": "resume_123",
  "text": "이름: 홍길동\n경력: 3년\n기술스택: React, TypeScript...",
  "callback_url": "https://backend.example.com/api/ai/callback/text-extract"
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `type` | string | ✅ | `resume`, `portfolio`, `job_posting` |
| `user_id` | string | ✅ | 사용자 ID |
| `document_id` | string | ✅ | 문서 ID |
| `file_url` | string | ⚠️ | S3 파일 URL (file_url 또는 text 중 하나 필수) |
| `file_type` | string | ⚠️ | `pdf`, `image` (file_url 사용 시 필수) |
| `text` | string | ⚠️ | 직접 입력한 텍스트 (text 또는 file_url 중 하나 필수) |
| `callback_url` | string | ✅ | 처리 완료 시 결과를 전송할 Backend URL |

</details>

<details>
<summary><b>1.4 Response (200)</b></summary>

**즉시 응답:**
```json
{
  "task_id": "task_abc123",
  "status": "processing"
}
```

**Polling 완료 시:**
```json
{
  "task_id": "task_abc123",
  "status": "completed",
  "result": {
    "success": true,
    "extracted_text": "추출된 텍스트 전체...",
    "pages": [
      { "page": 1, "text": "1페이지 텍스트..." }
    ]
  }
}
```

**텍스트 입력 시:**
```json
{
  "task_id": "task_abc123",
  "status": "completed",
  "result": {
    "success": true,
    "extracted_text": "이름: 홍길동\n경력: 3년...",
    "pages": null
  }
}
```

</details>

<details>
<summary><b>1.5 필드 설명</b></summary>

| 필드 | 타입 | 설명 |
|------|------|------|
| `task_id` | string | 비동기 작업 ID |
| `status` | string | `processing`, `completed`, `failed` |
| `result.success` | boolean | 처리 성공 여부 |
| `result.extracted_text` | string | 추출된 전체 텍스트 |
| `result.pages` | array | 페이지별 텍스트 (파일 입력 시만 제공) |

**💡 VectorDB 관련 정보는 반환하지 않음:**
- VectorDB 저장은 AI 서버 내부에서 자동 처리
- 백엔드는 VectorDB를 직접 접근하지 않음
- 백엔드는 추출된 텍스트만 받아서 MongoDB에 저장

</details>

<details>
<summary><b>1.6 에러 코드 (예외처리)</b></summary>

| 에러 코드 | HTTP | 설명 |
|----------|------|------|
| `INVALID_REQUEST` | 400 | file_url과 text 모두 없음 |
| `FILE_NOT_FOUND` | 404 | 파일을 찾을 수 없음 |
| `OCR_ERROR` | 500 | OCR 처리 실패 |
| `EMBEDDING_ERROR` | 500 | 임베딩 생성 실패 |
| `VECTORDB_ERROR` | 500 | VectorDB 저장 실패 (내부 처리) |

</details>

---

## 2. 모든 LLM 응답 (대화/분석/면접)

> **사용처:** 
> - **일반 대화**: 취업 관련 질문, RAG 기반 문서 검색
> - **이력서/채용공고 분석**: "분석하기" 버튼 클릭 시
> - **면접 질문 생성**: 면접 모드에서 첫 질문 및 꼬리질문
> - **면접 리포트 생성**: 면접 종료 시 평가 및 피드백
> - **캘린더 CRUD**: "일정 추가해줘" 등 에이전트 Tool 실행

<details>
<summary><b>2.1 API | Endpoint</b></summary>

| 항목 | 내용 |
|------|------|
| **Endpoint** | `POST /ai/chat` |
| **용도** | 모든 LLM 기반 응답 생성 (대화, 분석, 면접, 리포트) + RAG + 에이전트 Tool |
| **처리방식** | **스트리밍 (SSE)** |

</details>

<details>
<summary><b>2.2 시퀀스 다이어그램</b></summary>

```mermaid
sequenceDiagram
    participant BE as Backend
    participant AI as AI Server
    participant VDB as VectorDB
    participant LLM as LLM

    BE->>AI: POST /ai/chat
    AI->>VDB: RAG 검색 (이력서/채용공고)
    AI->>LLM: 대화 처리
    
    alt Tool 필요
        AI-->>BE: { tool_used: "get_schedule", params: {...} }
        BE->>BE: Tool 실행 (Google Calendar 등)
        BE->>AI: POST /ai/chat (tool_result)
        AI->>LLM: 결과 기반 응답 생성
    end
    
    loop SSE Streaming
        LLM-->>AI: 청크 응답
        AI-->>BE: data: {"type": "chunk", "content": "..."}
    end
```

</details>

<details>
<summary><b>2.3 Request</b></summary>

**일반 대화:**
```json
{
  "room_id": "room_001",
  "user_id": "user_456",
  "message": "이번 주 일정 알려줘",
  "history": [
    { "role": "user", "content": "안녕" },
    { "role": "assistant", "content": "안녕하세요!" }
  ]
}
```

**Tool 결과 전달:**
```json
{
  "room_id": "room_001",
  "user_id": "user_456",
  "tool_result": {
    "tool": "get_schedule",
    "success": true,
    "data": [{ "title": "카카오 면접", "date": "2026-01-08" }]
  }
}
```

</details>

<details>
<summary><b>2.4 Response (200)</b></summary>

**일반 응답:**
```json
{
  "success": true,
  "response": "이력서 작성 팁을 알려드릴게요...",
  "tool_used": null
}
```

**Tool 실행 필요:**
```json
{
  "success": true,
  "response": null,
  "tool_used": {
    "tool": "get_schedule",
    "params": {
      "start_date": "2026-01-06",
      "end_date": "2026-01-12"
    }
  }
}
```

</details>

<details>
<summary><b>2.5 필드 설명</b></summary>

| 필드 | 타입 | 설명 |
|------|------|------|
| `response` | string | AI 응답 (tool_used 시 null) |
| `tool_used` | object | 실행할 Tool 정보 |
| `tool_used.tool` | string | Tool 이름 |
| `tool_used.params` | object | Tool 파라미터 |

**사용 가능한 Tool:**

| Tool | 설명 |
|------|------|
| `get_schedule` | 캘린더 일정 조회 |
| `add_schedule` | 캘린더 일정 추가 |
| `update_schedule` | 캘린더 일정 수정 |
| `delete_schedule` | 캘린더 일정 삭제 |

</details>

<details>
<summary><b>2.6 에러 코드 (예외처리)</b></summary>

| 에러 코드 | HTTP | 설명 |
|----------|------|------|
| `INVALID_REQUEST` | 400 | 잘못된 요청 |
| `ROOM_NOT_FOUND` | 404 | 채팅방 없음 |
| `LLM_ERROR` | 500 | LLM 호출 실패 |
| `VECTORDB_ERROR` | 500 | RAG 검색 실패 |

</details>

---

## 3. 캘린더 일정 파싱

> **사용처:** 캘린더 화면에서 **일정 추가 모달**에 채용공고 파일/텍스트 입력 시 회사명, 전형 일정 자동 추출

<details>
<summary><b>3.1 API | Endpoint</b></summary>

| 항목 | 내용 |
|------|------|
| **Endpoint** | `POST /ai/calendar/parse` |
| **용도** | 캘린더 모달에서 파일/텍스트를 분석하여 일정 정보 추출 |
| **처리방식** | **동기** (간단한 파싱 작업) |

</details>

<details>
<summary><b>3.2 시퀀스 다이어그램</b></summary>

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant BE as Backend
    participant AI as AI Server

    FE->>BE: 일정 추가 모달에서 파일 첨부
    BE->>AI: POST /ai/calendar/parse
    AI->>AI: OCR/텍스트 분석
    AI->>AI: 일정 정보 추출
    AI-->>BE: { company, schedules }
    BE-->>FE: 모달 폼 자동 채우기
```

</details>

<details>
<summary><b>3.3 Request</b></summary>

```json
{
  "file_url": "https://s3.../job_posting.png",
  "text": "채용공고 텍스트..."
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `file_url` | string | ❌ | 파일 URL (text와 둘 중 하나 필수) |
| `text` | string | ❌ | 텍스트 (file_url 없으면 필수) |

</details>

<details>
<summary><b>3.4 Response (200)</b></summary>

```json
{
  "success": true,
  "company": "카카오",
  "position": "백엔드 개발자",
  "schedules": [
    { "stage": "서류 마감", "date": "2026-01-15", "time": null },
    { "stage": "코딩테스트", "date": "2026-01-20", "time": "14:00" },
    { "stage": "1차 면접", "date": "2026-01-25", "time": null }
  ],
  "hashtags": ["#카카오", "#백엔드", "#신입"]
}
```

</details>

<details>
<summary><b>3.5 필드 설명</b></summary>

| 필드 | 타입 | 설명 |
|------|------|------|
| `company` | string | 회사명 |
| `position` | string | 포지션 |
| `schedules` | array | 일정 목록 |
| `schedules[].stage` | string | 단계 (서류마감, 코테, 면접 등) |
| `schedules[].date` | string | 날짜 (YYYY-MM-DD) |
| `schedules[].time` | string | 시간 (HH:MM, nullable) |
| `hashtags` | array | 자동 생성된 해시태그 |

</details>

<details>
<summary><b>3.6 에러 코드 (예외처리)</b></summary>

| 에러 코드 | HTTP | 설명 |
|----------|------|------|
| `INVALID_REQUEST` | 400 | file_url과 text 모두 없음 |
| `PARSE_ERROR` | 500 | 일정 정보 파싱 실패 |
| `OCR_ERROR` | 500 | OCR 처리 실패 |

</details>

---

## 4. 게시판 첨부파일 마스킹

> **사용처:** 게시판에서 **게시글 작성 시 첨부파일 업로드** 시 이름, 전화번호, 이메일 등 개인정보 자동 마스킹

<details>
<summary><b>4.1 API | Endpoint</b></summary>

| 항목 | 내용 |
|------|------|
| **Endpoint** | `POST /ai/masking/draft` |
| **용도** | 게시글 작성 시 첨부파일에서 개인정보 자동 감지 및 1차 마스킹 |
| **처리방식** | **비동기** (VLM 처리 시간 소요) |

</details>

<details>
<summary><b>4.2 시퀀스 다이어그램</b></summary>

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant BE as Backend
    participant AI as AI Server
    participant S3 as S3

    FE->>BE: 첨부파일 업로드
    BE->>AI: POST /ai/masking/draft (+ callback_url)
    AI-->>BE: { task_id, status: "processing" }
    
    Note over AI: VLM으로 개인정보 감지
    AI->>AI: 마스킹 처리
    AI->>S3: 마스킹된 이미지 저장
    
    Note over AI: 처리 완료!
    AI->>BE: POST {callback_url} (완료 알림)
    BE-->>AI: 200 OK
    
    BE-->>FE: 마스킹된 썸네일 표시
```

</details>

<details>
<summary><b>4.3 Request</b></summary>

```json
{
  "file_url": "https://s3.../document.png",
  "file_type": "image",
  "callback_url": "https://backend.example.com/api/ai/callback/masking"
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `file_url` | string | ✅ | S3 파일 URL |
| `file_type` | string | ✅ | `image`, `pdf` |
| `callback_url` | string | ✅ | 처리 완료 시 결과를 전송할 Backend URL |

</details>

<details>
<summary><b>4.4 Response (200)</b></summary>

**즉시 응답:**
```json
{
  "task_id": "task_masking_001",
  "status": "processing"
}
```

**Callback 요청 (AI → Backend):**

AI 서버가 처리 완료 시 `callback_url`로 POST 요청:

```json
{
  "task_id": "task_masking_001",
  "status": "completed",
  "result": {
    "success": true,
    "original_url": "https://s3.../document.png",
    "masked_url": "https://s3.../document_masked.png",
    "thumbnail_url": "https://s3.../document_masked_thumb.png",
    "detected_pii": [
      { "type": "name", "coordinates": [100, 50, 200, 80], "confidence": 0.95 },
      { "type": "phone", "coordinates": [100, 100, 250, 130], "confidence": 0.92 },
      { "type": "email", "coordinates": [100, 150, 300, 180], "confidence": 0.98 }
    ]
  }
}
```

</details>

<details>
<summary><b>4.5 필드 설명</b></summary>

| 필드 | 타입 | 설명 |
|------|------|------|
| `task_id` | string | 비동기 작업 ID |
| `status` | string | `processing`, `completed`, `failed` |
| `result.original_url` | string | 원본 파일 URL |
| `result.masked_url` | string | 마스킹된 파일 URL |
| `result.thumbnail_url` | string | 썸네일 URL |
| `result.detected_pii` | array | 감지된 개인정보 목록 |
| `detected_pii[].type` | string | `name`, `phone`, `email`, `face` |
| `detected_pii[].coordinates` | array | 좌표 [x1, y1, x2, y2] |
| `detected_pii[].confidence` | number | 신뢰도 (0-1) |

</details>

<details>
<summary><b>4.6 에러 코드 (예외처리)</b></summary>

| 에러 코드 | HTTP | 설명 |
|----------|------|------|
| `INVALID_REQUEST` | 400 | 잘못된 요청 |
| `FILE_NOT_FOUND` | 404 | 파일 없음 |
| `MASKING_ERROR` | 500 | 마스킹 처리 실패 |
| `S3_ERROR` | 500 | S3 저장 실패 |

</details>

---

## 공통 에러 응답 형식

<details>
<summary><b>에러 응답 형식</b></summary>

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "에러 메시지",
    "details": {}
  }
}
```

| HTTP 상태 | 설명 |
|----------|------|
| `400` | 잘못된 요청 |
| `401` | 인증 실패 |
| `404` | 리소스 없음 |
| `429` | Rate Limit 초과 |
| `500` | 서버 내부 오류 |

</details>

---

## 비동기 처리 Callback 방식

<details>
<summary><b>Callback 처리 방식</b></summary>

### 개요

비동기 API (`/ai/text/extract`, `/ai/masking/draft`)는 **Callback 방식**으로 처리됩니다.

### 처리 흐름

```
1. Backend → AI: POST /ai/text/extract (+ callback_url)
2. AI → Backend: { task_id, status: "processing" } (즉시 응답)
3. AI 서버: 백그라운드에서 비동기 처리
4. AI → Backend: POST {callback_url} (처리 완료 시)
5. Backend: 결과 수신 및 DB 저장
```

### Callback Request (AI → Backend)

AI 서버가 처리 완료 시 `callback_url`로 POST 요청:

**성공 시:**
```json
{
  "task_id": "task_abc123",
  "status": "completed",
  "result": {
    "success": true,
    "extracted_text": "추출된 텍스트...",
    "pages": [
      { "page": 1, "text": "1페이지 텍스트..." }
    ]
  }
}
```

**실패 시:**
```json
{
  "task_id": "task_abc123",
  "status": "failed",
  "error": {
    "code": "OCR_ERROR",
    "message": "파일 형식을 인식할 수 없습니다."
  }
}
```

### Backend Callback Endpoint 구현 예시

```python
# Backend (Spring Boot)
@PostMapping("/api/ai/callback/text-extract")
public ResponseEntity<Void> handleTextExtractCallback(@RequestBody CallbackRequest request) {
    // 1. task_id로 작업 조회
    Task task = taskRepository.findByTaskId(request.getTaskId());
    
    // 2. 결과 저장
    if ("completed".equals(request.getStatus())) {
        task.setStatus(TaskStatus.COMPLETED);
        task.setResult(request.getResult());
    } else {
        task.setStatus(TaskStatus.FAILED);
        task.setError(request.getError());
    }
    
    taskRepository.save(task);
    
    // 3. 200 OK 응답
    return ResponseEntity.ok().build();
}
```

### 장점

| 항목 | Polling | Callback |
|------|---------|----------|
| **리소스 효율** | ❌ 낭비 (반복 요청) | ✅ 효율적 (1회 요청) |
| **실시간성** | 🟡 폴링 간격만큼 지연 | ✅ 즉시 알림 |
| **구현 복잡도** | ✅ 간단 | 🟡 중간 (Callback 엔드포인트 필요) |
| **네트워크 비용** | ❌ 높음 | ✅ 낮음 |

</details>

---

## 공통 사항

<details>
<summary><b>인증/인가</b></summary>

**Backend → AI Server 인증:**
- **방식:** API Key 기반 인증
- **Header:** `X-API-Key: {api_key}`
- **설정:** 환경 변수 또는 설정 파일에서 관리

**예시:**
```http
POST /ai/analyze HTTP/1.1
Host: ai-server.example.com
Content-Type: application/json
X-API-Key: your-api-key-here
```

</details>

<details>
<summary><b>타임아웃 설정</b></summary>

**동기 API:**
- 타임아웃: 30초
- 재시도: 없음

**비동기 API:**
- 초기 요청 타임아웃: 5초
- 폴링 타임아웃: 2초
- 최대 대기 시간: 300초 (5분)

**스트리밍 API:**
- 연결 타임아웃: 300초 (5분)
- 청크 간 최대 대기 시간: 30초
- 연결 끊김 시 자동 재연결 권장

</details>

<details>
<summary><b>Rate Limiting</b></summary>

**기본 제한:**
- 동기 API: 100 requests/min
- 비동기 API: 50 requests/min
- 스트리밍 API: 20 connections/min

**헤더 응답:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640995200
```

**Rate Limit 초과 시:**
- HTTP 429 응답
- `Retry-After` 헤더 포함 (초 단위)

</details>

---

## 헷갈리기 쉬운 포인트

<details>
<summary><b>1. AI가 저장하고 Backend가 저장하는 것</b></summary>

| 데이터 | 누가 저장? | 어디에? | 비고 |
|--------|----------|---------|------|
| 텍스트 임베딩 | **AI** (내부 처리) | VectorDB | 백엔드는 VectorDB 접근 안 함 |
| 추출된 텍스트 | **Backend** (AI 응답 받아서) | MongoDB | API 1번 응답으로 받음 |
| 분석 결과 JSON | **Backend** (AI 응답 받아서) | MongoDB | API 2번 응답으로 받음 |
| 채팅 메시지 | **Backend** (AI 응답 받아서) | MongoDB | API 2번 응답으로 받음 |
| 면접 Q&A | **Backend** (AI 응답 받아서) | MongoDB | API 2번 응답으로 받음 |
| 면접 결과 임베딩 | **AI** (내부 처리) | VectorDB | 리포트 생성 후 자동 저장 |
| 게시판 마스킹 파일 | **Backend** (AI 응답 받아서) | S3 | API 4번 응답으로 받음 |

**💡 핵심:**
- **VectorDB는 AI 서버만 접근** (백엔드는 접근 불가)
- **백엔드는 추출된 텍스트만 받아서 MongoDB에 저장**
- **임베딩 저장은 AI 서버 내부에서 자동 처리**

</details>

<details>
<summary><b>2. 채팅 API의 에이전트 흐름</b></summary>

```
Backend → AI: POST /ai/chat (메시지)
           ↓
AI: tool_used 응답 (get_schedule)
           ↓
Backend: Google Calendar 조회
           ↓
Backend → AI: POST /ai/chat (tool_result)
           ↓
AI: 최종 응답 ("이번 주 일정이에요!")
           ↓
Backend → User
```

</details>

<details>
<summary><b>3. AI가 Backend API 호출하는 경우</b></summary>

**없습니다!**

모든 외부 시스템(Google Calendar 등)은 Backend가 호출합니다.
AI는 "어떤 Tool을 실행할지" 결정만 하고, 실제 실행은 Backend가 합니다.

</details>

<details>
<summary><b>4. 면접 API 흐름</b></summary>

```
[일반 대화 중]
          ↓
[면접 모드 시작] → Backend가 session_id 생성
          ↓
"현재 면접 모드입니다" 메시지 출력
          ↓
[인성/기술 선택]
          ↓
POST /ai/chat (context: "면접 질문 생성")
          ↓
[사용자 답변] → Backend가 Q&A를 DB에 저장
          ↓
POST /ai/chat (context: "꼬리질문 생성")
          ↓
... 반복 (최대 5개) ...
          ↓
[면접 종료]
          ↓
POST /ai/chat (context: "면접 리포트 생성")
          ↓
Backend가 스트리밍 응답을 평문으로 저장
          ↓
[일반 대화 모드로 복귀]
```

**핵심 포인트:**
- 모든 LLM 응답(질문, 리포트, 분석)은 `/ai/chat` 하나로 통합
- Backend가 `context` 파라미터로 모드 구분 (일반 대화 / 분석 / 면접 질문 / 면접 리포트)
- 모든 대화 내용은 Backend가 저장

</details>
