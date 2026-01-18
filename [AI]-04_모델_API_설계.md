# [AI] 04_모델_API_설계

# AI Server API 명세서

> **프로젝트:** Devths AI 취업 도우미  
> **작성일:** 2026-01-13  
> **API 버전:** v1.0

---

##  Table of Contents

### API 엔드포인트 목록

1. [텍스트 추출 + 임베딩 저장](#1-텍스트-추출--임베딩-저장) - `POST /ai/text/extract`
2. [모든 LLM 응답 (대화/분석/면접)](#2-모든-llm-응답-대화분석면접) - `POST /ai/chat`
3. [캘린더 일정 파싱](#3-캘린더-일정-파싱) - `POST /ai/calendar/parse`
4. [게시판 첨부파일 마스킹](#4-게시판-첨부파일-마스킹) - `POST /ai/masking/draft`

### 공통 사항

- [공통 에러 응답 형식](#공통-에러-응답-형식)
- [비동기 처리 폴링 엔드포인트](#비동기-처리-폴링-엔드포인트)
- [인증 및 Rate Limiting](#공통-사항)
- [헷갈리기 쉬운 포인트](#헷갈리기-쉬운-포인트)

---

## API 목록 요약

| # | Endpoint | Method | 설명 | 처리방식 |
|---|----------|--------|------|----------|
| 1 | `/ai/text/extract` | POST | 텍스트 추출 + 임베딩 저장 | 🔄 비동기 |
| 2 | `/ai/chat` | POST | 모든 LLM 응답 (대화/분석/면접) | 📡 스트리밍 |
| 3 | `/ai/calendar/parse` | POST | 캘린더 일정 파싱 | ⚡ 동기 |
| 4 | `/ai/masking/draft` | POST | 게시판 첨부파일 마스킹 | 🔄 비동기 |
| 5 | `/ai/task/{task_id}` | GET | 비동기 작업 상태 조회 | ⚡ 동기 |

---

## 1. 텍스트 추출 + 임베딩 저장

### 사용처

- **채팅방**: 대화 시작 시 이력서/포트폴리오/채용공고 업로드 (파일 또는 텍스트)
- **게시판**: 게시글 작성 시 첨부파일 또는 텍스트로 이력서/포트폴리오 업로드

### 처리 내용

1. 파일(PDF/이미지) → OCR/VLM으로 텍스트 추출
2. 텍스트 직접 입력 → 그대로 사용
3. VectorDB 임베딩 저장 (AI 서버 내부 처리)
4. 백엔드에는 추출된 텍스트만 반환

### Endpoint

```
POST /ai/text/extract
```

### Sequence Diagram

```mermaid
sequenceDiagram
    participant BE as Backend
    participant AI as AI Server
    participant VDB as VectorDB
    
    BE->>AI: POST /ai/text/extract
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
    
    loop Polling
        BE->>AI: GET /ai/task/{task_id}
        AI-->>BE: { status, extracted_text }
    end
```

### Request

**파일 입력:**

```json
{
  "type": "resume",
  "user_id": "user_456",
  "document_id": "resume_123",
  "file_url": "https://s3.../resume.pdf",
  "file_type": "pdf"
}
```

**텍스트 입력:**

```json
{
  "type": "resume",
  "user_id": "user_456",
  "document_id": "resume_123",
  "text": "이름: 홍길동\n경력: 3년\n기술스택: React, TypeScript..."
}
```

### Request Fields

| 필드 | 타입 | 필수 | 설명 |
|------|------|:----:|------|
| `type` | string | ✅ | `resume`, `portfolio`, `job_posting` |
| `user_id` | string | ✅ | 사용자 ID |
| `document_id` | string | ✅ | 문서 고유 ID |
| `file_url` | string | ⚠️ | S3 파일 URL (파일 입력 시 필수) |
| `file_type` | string | ⚠️ | `pdf`, `image` (파일 입력 시 필수) |
| `text` | string | ⚠️ | 직접 입력 텍스트 (텍스트 입력 시 필수) |

> ⚠️ `file_url` + `file_type` 또는 `text` 중 하나는 필수

### Response (202 Accepted)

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
      {
        "page": 1,
        "text": "1페이지 텍스트..."
      }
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

### Response Fields

| 필드 | 타입 | 설명 |
|------|------|------|
| `task_id` | string | 작업 ID |
| `status` | string | `processing`, `completed`, `failed` |
| `result.success` | boolean | 성공 여부 |
| `result.extracted_text` | string | 추출된 전체 텍스트 |
| `result.pages` | array | 페이지별 텍스트 (파일 입력 시) |

### 💡 VectorDB 관련 정보는 반환하지 않음

- VectorDB 저장은 AI 서버 내부에서 자동 처리
- 백엔드는 VectorDB를 직접 접근하지 않음
- 백엔드는 추출된 텍스트만 받아서 MongoDB에 저장

### Error Codes

- `INVALID_REQUEST`: 잘못된 요청
- `FILE_NOT_FOUND`: 파일을 찾을 수 없음
- `OCR_ERROR`: OCR 처리 실패
- `EMBEDDING_ERROR`: 임베딩 생성 실패
- `VECTORDB_ERROR`: VectorDB 저장 실패

---

## 2. 모든 LLM 응답 (대화/분석/면접)

### 사용처

- **일반 대화**: 취업 관련 질문, RAG 기반 문서 검색
- **이력서/채용공고 분석**: "분석하기" 버튼 클릭 시
- **면접 질문 생성**: 면접 모드에서 첫 질문 및 꼬리질문
- **면접 리포트 생성**: 면접 종료 시 평가 및 피드백
- **캘린더 CRUD**: "일정 추가해줘" 등 에이전트 Tool 실행

### Endpoint

```
POST /ai/chat
```

### Sequence Diagram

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

### Request

**일반 대화:**

```json
{
  "room_id": "room_001",
  "user_id": "user_456",
  "message": "이번 주 일정 알려줘",
  "history": [
    {
      "role": "user",
      "content": "안녕"
    },
    {
      "role": "assistant",
      "content": "안녕하세요!"
    }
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
    "data": [{
      "title": "카카오 면접",
      "date": "2026-01-08"
    }]
  }
}
```

### Response (200 OK - SSE Streaming)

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

### Response Fields

| 필드 | 타입 | 설명 |
|------|------|------|
| `response` | string | LLM 응답 텍스트 |
| `tool_used` | object | Tool 실행 필요 시 정보 |
| `tool_used.tool` | string | Tool 이름 |
| `tool_used.params` | object | Tool 실행 파라미터 |

### 사용 가능한 Tool

- `get_schedule`: 일정 조회
- `add_schedule`: 일정 추가
- `update_schedule`: 일정 수정
- `delete_schedule`: 일정 삭제

### Error Codes

- `INVALID_REQUEST`: 잘못된 요청
- `ROOM_NOT_FOUND`: 채팅방을 찾을 수 없음
- `LLM_ERROR`: LLM 처리 실패
- `VECTORDB_ERROR`: VectorDB 검색 실패

---

## 3. 캘린더 일정 파싱

### 사용처

캘린더 화면에서 일정 추가 모달에 채용공고 파일/텍스트 입력 시 회사명, 전형 일정 자동 추출

### Endpoint

```
POST /ai/calendar/parse
```

### Sequence Diagram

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

### Request

```json
{
  "file_url": "https://s3.../job_posting.png",
  "text": "채용공고 텍스트..."
}
```

### Request Fields

| 필드 | 타입 | 필수 | 설명 |
|------|------|:----:|------|
| `file_url` | string | ⚠️ | 채용공고 파일 URL |
| `text` | string | ⚠️ | 채용공고 텍스트 |

> ⚠️ `file_url` 또는 `text` 중 하나는 필수

### Response (200 OK)

```json
{
  "success": true,
  "company": "카카오",
  "position": "백엔드 개발자",
  "schedules": [
    {
      "stage": "서류 마감",
      "date": "2026-01-15",
      "time": null
    },
    {
      "stage": "코딩테스트",
      "date": "2026-01-20",
      "time": "14:00"
    },
    {
      "stage": "1차 면접",
      "date": "2026-01-25",
      "time": null
    }
  ],
  "hashtags": ["#카카오", "#백엔드", "#신입"]
}
```

### Response Fields

| 필드 | 타입 | 설명 |
|------|------|------|
| `company` | string | 회사명 |
| `position` | string | 포지션 |
| `schedules` | array | 전형 일정 목록 |
| `schedules[].stage` | string | 전형 단계 |
| `schedules[].date` | string | 날짜 (YYYY-MM-DD) |
| `schedules[].time` | string | 시간 (HH:MM) 또는 null |
| `hashtags` | array | 추출된 해시태그 |

### Error Codes

- `INVALID_REQUEST`: 잘못된 요청
- `PARSE_ERROR`: 파싱 실패
- `OCR_ERROR`: OCR 처리 실패

---

## 4. 게시판 첨부파일 마스킹

### 사용처

게시판에서 게시글 작성 시 첨부파일 업로드 시 이름, 전화번호, 이메일 등 개인정보 자동 마스킹

### Endpoint

```
POST /ai/masking/draft
```

### Sequence Diagram

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant BE as Backend
    participant AI as AI Server
    participant S3 as S3
    
    FE->>BE: 첨부파일 업로드
    BE->>AI: POST /ai/masking/draft
    AI-->>BE: { task_id, status: "processing" }
    
    Note over AI: VLM으로 개인정보 감지
    AI->>AI: 마스킹 처리
    AI->>S3: 마스킹된 이미지 저장
    
    loop Polling
        BE->>AI: GET /ai/task/{task_id}
        AI-->>BE: { status, result }
    end
    
    BE-->>FE: 마스킹된 썸네일 표시
```

### Request

```json
{
  "file_url": "https://s3.../document.png",
  "file_type": "image"
}
```

### Request Fields

| 필드 | 타입 | 필수 | 설명 |
|------|------|:----:|------|
| `file_url` | string | ✅ | 원본 파일 URL |
| `file_type` | string | ✅ | `image`, `pdf` |

### Response (202 Accepted)

**즉시 응답:**

```json
{
  "task_id": "task_masking_001",
  "status": "processing"
}
```

**Polling 완료 시:**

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
      {
        "type": "name",
        "coordinates": [100, 50, 200, 80],
        "confidence": 0.95
      },
      {
        "type": "phone",
        "coordinates": [100, 100, 250, 130],
        "confidence": 0.92
      },
      {
        "type": "email",
        "coordinates": [100, 150, 300, 180],
        "confidence": 0.98
      }
    ]
  }
}
```

### Response Fields

| 필드 | 타입 | 설명 |
|------|------|------|
| `task_id` | string | 작업 ID |
| `status` | string | `processing`, `completed`, `failed` |
| `result.original_url` | string | 원본 파일 URL |
| `result.masked_url` | string | 마스킹된 파일 URL |
| `result.thumbnail_url` | string | 썸네일 URL |
| `result.detected_pii` | array | 감지된 개인정보 목록 |
| `detected_pii[].type` | string | `name`, `phone`, `email`, `face` |
| `detected_pii[].coordinates` | array | [x, y, width, height] |
| `detected_pii[].confidence` | number | 신뢰도 (0-1) |

### Error Codes

- `INVALID_REQUEST`: 잘못된 요청
- `FILE_NOT_FOUND`: 파일을 찾을 수 없음
- `MASKING_ERROR`: 마스킹 처리 실패
- `S3_ERROR`: S3 업로드 실패

---

## 공통 에러 응답 형식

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

### HTTP Status Codes

- `400`: Bad Request (잘못된 요청)
- `401`: Unauthorized (인증 실패)
- `404`: Not Found (리소스 없음)
- `429`: Too Many Requests (Rate Limit 초과)
- `500`: Internal Server Error (서버 오류)

---

## 비동기 처리 폴링 엔드포인트

```
GET /ai/task/{task_id}
```

### Path Parameters

- `task_id` (string, required): 작업 ID

### Response (처리 중)

```json
{
  "task_id": "task_abc123",
  "status": "processing",
  "progress": 65,
  "message": "OCR 처리 중..."
}
```

### Response (완료)

```json
{
  "task_id": "task_abc123",
  "status": "completed",
  "result": { ... }
}
```

### Response (실패)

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

### Status 값

- `processing`: 처리 중
- `completed`: 완료
- `failed`: 실패

### 폴링 권장 사항

- **초기 폴링 간격**: 1초
- **최대 대기 시간**: 300초 (5분)
- **지수 백오프**: 실패 시 간격을 점진적으로 증가 (1초 → 2초 → 4초 → 8초)

---

## 공통 사항

### Backend → AI Server 인증

- **방식**: API Key 기반 인증
- **Header**: `X-API-Key: {api_key}`
- **설정**: 환경 변수 또는 설정 파일에서 관리

**예시:**

```http
POST /ai/analyze HTTP/1.1
Host: ai-server.example.com
Content-Type: application/json
X-API-Key: your-api-key-here
```

### Timeout 설정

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

### Rate Limiting

**기본 제한:**
- 동기 API: 100 requests/min
- 비동기 API: 50 requests/min
- 스트리밍 API: 20 connections/min

**헤더 응답:**

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640995200
```

**Rate Limit 초과 시:**
- HTTP 429 응답
- `Retry-After` 헤더 포함 (초 단위)

---

## 헷갈리기 쉬운 포인트

### 1. VectorDB는 AI 서버만 접근

💡 **핵심:**
- VectorDB는 AI 서버만 접근 (백엔드는 접근 불가)
- 백엔드는 추출된 텍스트만 받아서 MongoDB에 저장
- 임베딩 저장은 AI 서버 내부에서 자동 처리

### 2. Tool Calling 흐름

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

### 3. AI가 직접 외부 시스템을 호출하나요?

**없습니다!**

모든 외부 시스템(Google Calendar 등)은 Backend가 호출합니다. AI는 "어떤 Tool을 실행할지" 결정만 하고, 실제 실행은 Backend가 합니다.

### 4. 면접 모드 전체 흐름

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

---

**문서 작성:** 2026-01-13  
**작성자:** AI Team  
**버전:** v1.0  
**마지막 업데이트:** 2026-01-18
