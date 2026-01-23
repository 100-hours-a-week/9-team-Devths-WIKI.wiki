# [AI] 04_모델_API_설계

# AI Server 내부 API 명세서

> **프로젝트:** Devths AI 취업 도우미
> **작성일:** 2026-01-13
> **API 버전:** v1.0
> **마지막 업데이트:** 2026-01-23

---

## 개요

이 문서는 **Backend(Spring Boot) → AI Server(FastAPI)** 간의 내부 통신 API를 정의합니다.

```
[Frontend] → [Backend] → [AI Server] → [VectorDB/LLM]
                ↑
          이 구간의 API
```

---

## Table of Contents

### API 엔드포인트 목록

| # | 기능 | Method | Endpoint | 처리방식 |
|---|------|--------|----------|----------|
| 1 | [텍스트 추출 + 임베딩](#1-텍스트-추출--임베딩) | POST | `/ai/text/extract` | 비동기 |
| 2 | [채팅 (대화/분석/면접)](#2-채팅-대화분석면접) | POST | `/ai/chat` | 스트리밍 (SSE) |
| 3 | [캘린더 일정 파싱](#3-캘린더-일정-파싱) | POST | `/ai/calendar/parse` | 동기 |
| 4 | [게시판 첨부파일 마스킹](#4-게시판-첨부파일-마스킹) | POST | `/ai/masking/draft` | 비동기 |
| 5 | [비동기 작업 상태 조회](#5-비동기-작업-상태-조회) | GET | `/ai/task/{task_id}` | 동기 |

---

## 공통 사항

### 인증

```http
X-API-Key: your-api-key-here
```

### Base URL

```
http://ai-server:8000
```

---

## 1. 텍스트 추출 + 임베딩

### 개요

파일(PDF/이미지) 또는 텍스트에서 텍스트를 추출하고 VectorDB에 임베딩을 저장합니다.

### Endpoint

```
POST /ai/text/extract
```

### 처리 방식

**비동기** - task_id 반환 → 폴링 필요

### Request Headers

| Header | 값 | 필수 |
|--------|-----|:----:|
| X-API-Key | your-api-key-here | ✅ |
| Content-Type | application/json | ✅ |

### Request Body

**파일 입력:**

```json
{
    "type": "resume",
    "user_id": "user_456",
    "document_id": "resume_123",
    "file_url": "https://s3.../resume.pdf",
    "file_type": "pdf",
    "model": "gemini"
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
| type | string | ✅ | `resume`, `portfolio`, `job_posting` |
| user_id | string | ✅ | 사용자 ID |
| document_id | string | ✅ | 문서 고유 ID |
| file_url | string | ⚠️ | S3 파일 URL 또는 Base64 데이터 URL |
| file_type | string | ⚠️ | `pdf`, `image` (file_url 사용 시) |
| text | string | ⚠️ | 직접 입력 텍스트 (최소 10자, 최대 100,000자) |
| model | string | ❌ | `gemini` (기본값), `vllm` |

> ⚠️ `file_url` + `file_type` 또는 `text` 중 하나는 필수 (동시 사용 불가)

### Response (202 Accepted)

```json
{
    "task_id": "task_abc123def456",
    "status": "processing"
}
```

### Polling 완료 시 (GET /ai/task/{task_id})

```json
{
    "task_id": "task_abc123def456",
    "status": "completed",
    "result": {
        "success": true,
        "extracted_text": "추출된 전체 텍스트...",
        "pages": [
            { "page": 1, "text": "1페이지 텍스트..." },
            { "page": 2, "text": "2페이지 텍스트..." }
        ]
    }
}
```

### Response Fields

| 필드 | 타입 | 설명 |
|------|------|------|
| task_id | string | 작업 ID |
| status | string | `processing`, `completed`, `failed` |
| result.success | boolean | 성공 여부 |
| result.extracted_text | string | 추출된 전체 텍스트 |
| result.pages | array \| null | 페이지별 텍스트 (파일 입력 시) |

### 내부 처리 흐름

1. 파일 입력 시: OCR/VLM으로 텍스트 추출
2. 텍스트 입력 시: 그대로 사용
3. 텍스트 청킹 (500 tokens, 50 overlap)
4. Gemini Embedding 생성
5. VectorDB에 저장 (type에 따른 컬렉션)
6. Backend에 extracted_text만 반환

> VectorDB 정보는 반환하지 않음 - AI 서버 내부에서 자동 처리

---

## 2. 채팅 (대화/분석/면접)

### 개요

모든 LLM 응답을 통합 처리합니다. `context.mode`로 기능을 구분합니다.

### Endpoint

```
POST /ai/chat
```

### 처리 방식

**스트리밍 (SSE)** - Server-Sent Events로 실시간 응답

### Request Headers

| Header | 값 | 필수 |
|--------|-----|:----:|
| X-API-Key | your-api-key-here | ✅ |
| Content-Type | application/json | ✅ |

### Request Body

**일반 대화:**

```json
{
    "room_id": "room_001",
    "user_id": "user_456",
    "message": "이력서 작성 팁 알려줘",
    "model": "gemini",
    "context": {
        "mode": "general"
    },
    "history": [
        { "role": "user", "content": "안녕" },
        { "role": "assistant", "content": "안녕하세요!" }
    ]
}
```

**이력서/채용공고 분석:**

```json
{
    "room_id": "room_001",
    "user_id": "user_456",
    "message": "이력서와 채용공고를 분석해주세요",
    "model": "gemini",
    "context": {
        "mode": "analysis",
        "resume_id": "resume_123",
        "posting_id": "posting_456"
    },
    "history": []
}
```

**면접 질문 생성:**

```json
{
    "room_id": "room_001",
    "user_id": "user_456",
    "message": "기술 면접 질문 생성해줘",
    "model": "gemini",
    "context": {
        "mode": "interview_question",
        "interview_type": "technical",
        "session_id": "interview_001",
        "question_count": 0
    },
    "history": []
}
```

**면접 리포트 생성:**

```json
{
    "room_id": "room_001",
    "user_id": "user_456",
    "message": "면접 평가 리포트 생성해줘",
    "model": "gemini",
    "context": {
        "mode": "interview_report",
        "session_id": "interview_001"
    },
    "history": [
        { "role": "assistant", "content": "React의 Virtual DOM이 무엇인가요?" },
        { "role": "user", "content": "실제 DOM과 비교해서 변경된 부분만 업데이트하는 거예요" }
    ]
}
```

### Request Fields

| 필드 | 타입 | 필수 | 설명 |
|------|------|:----:|------|
| room_id | string | ✅ | 채팅방 ID |
| user_id | string | ✅ | 사용자 ID |
| message | string | ⚠️ | 사용자 메시지 |
| model | string | ❌ | `gemini` (기본값), `vllm` |
| context | object | ❌ | 채팅 컨텍스트 |
| context.mode | string | ❌ | `general`, `analysis`, `interview_question`, `interview_report` |
| context.resume_id | string | ⚠️ | 이력서 ID (분석 모드 시) |
| context.posting_id | string | ⚠️ | 채용공고 ID (분석 모드 시) |
| context.interview_type | string | ⚠️ | `technical`, `personality` (면접 모드 시) |
| context.session_id | string | ⚠️ | 면접 세션 ID (면접 모드 시) |
| context.question_count | number | ❌ | 현재까지 생성된 질문 수 |
| history | array | ❌ | 대화 히스토리 (최대 20개) |

### ChatMode 설명

| Mode | 설명 | 사용 시점 |
|------|------|----------|
| `general` | 일반 대화 (기본값) | 취업 관련 질문, RAG 검색 |
| `analysis` | 이력서/채용공고 분석 | "분석하기" 버튼 클릭 시 |
| `interview_question` | 면접 질문 생성 | 면접 모드 시작 시, 꼬리질문 생성 시 |
| `interview_report` | 면접 리포트 생성 | 면접 종료 시 평가 및 피드백 |

### SSE Response 형식

```
data: {"type": "chunk", "content": "이력서 작성 "}

data: {"type": "chunk", "content": "팁을 알려"}

data: {"type": "chunk", "content": "드릴게요..."}

data: {"type": "complete", "data": {"success": true, "mode": "general", "response": "이력서 작성 팁을 알려드릴게요...", "tool_used": null}}
```

### Response (complete) - 일반 대화

```json
{
    "success": true,
    "mode": "general",
    "response": "이력서 작성 팁을 알려드릴게요...",
    "tool_used": {
        "tool": "RAG",
        "description": "VectorDB 검색 후 LLM 응답 생성"
    }
}
```

### Response (complete) - 분석 모드

```json
{
    "success": true,
    "mode": "analysis",
    "analysis": {
        "resume_analysis": {
            "strengths": ["React 숙련도", "프로젝트 경험"],
            "weaknesses": ["백엔드 경험 부족"],
            "suggestions": ["Spring 학습 권장"]
        },
        "posting_analysis": {
            "company": "카카오",
            "position": "백엔드 개발자",
            "required_skills": ["Java", "Spring", "MySQL"],
            "preferred_skills": ["Docker", "Kubernetes"]
        },
        "matching": {
            "score": 75,
            "grade": "B",
            "matched_skills": ["협업", "문제해결"],
            "missing_skills": ["Java", "Spring"]
        }
    }
}
```

### Response (complete) - 면접 질문

```json
{
    "success": true,
    "mode": "interview_question",
    "response": "React와 Vue의 차이점에 대해 설명해주세요.",
    "interview_type": "technical"
}
```

### Response (complete) - 면접 리포트

```json
{
    "success": true,
    "mode": "interview_report",
    "report": {
        "evaluations": [
            {
                "question": "React의 Virtual DOM이 무엇인가요?",
                "answer": "실제 DOM과 비교해서 변경된 부분만 업데이트하는 거예요",
                "good_points": ["Virtual DOM의 기본 개념을 잘 이해하고 있음"],
                "improvements": ["Reconciliation 알고리즘 설명 추가하면 좋음"]
            }
        ],
        "strength_patterns": ["기술 개념에 대한 이해도가 높음"],
        "weakness_patterns": ["심화 개념 설명이 부족함"],
        "learning_guide": ["React 심화 개념 학습 (Fiber, Concurrent Mode)"]
    }
}
```

---

## 3. 캘린더 일정 파싱

### 개요

채용공고 파일/텍스트를 분석하여 일정 정보를 추출합니다.

### Endpoint

```
POST /ai/calendar/parse
```

### 처리 방식

**동기** - 즉시 응답 반환 (Gemini Flash API 사용)

### Request Body

```json
{
    "file_url": "https://s3.../job_posting.png",
    "text": null
}
```

또는

```json
{
    "file_url": null,
    "text": "카카오 백엔드 개발자 채용\n서류마감: 2026-01-15\n코딩테스트: 2026-01-20..."
}
```

### Request Fields

| 필드 | 타입 | 필수 | 설명 |
|------|------|:----:|------|
| file_url | string | ⚠️ | 채용공고 파일 URL |
| text | string | ⚠️ | 채용공고 텍스트 |

> ⚠️ `file_url` 또는 `text` 중 하나는 필수

### Response (200 OK)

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

### Response Fields

| 필드 | 타입 | 설명 |
|------|------|------|
| success | boolean | 성공 여부 |
| company | string | 회사명 |
| position | string | 포지션 |
| schedules | array | 전형 일정 목록 |
| schedules[].stage | string | 전형 단계 |
| schedules[].date | string | 날짜 (YYYY-MM-DD) |
| schedules[].time | string \| null | 시간 (HH:MM) |
| hashtags | array | 추출된 해시태그 |

---

## 4. 게시판 첨부파일 마스킹

### 개요

게시판 첨부파일에서 개인정보(이름, 전화번호, 이메일, 얼굴)를 감지하고 마스킹합니다.

### Endpoint

```
POST /ai/masking/draft
```

### 처리 방식

**비동기** - task_id 반환 → 폴링 필요

### Request Body

```json
{
    "file_url": "https://s3.../document.png",
    "file_type": "image"
}
```

### Request Fields

| 필드 | 타입 | 필수 | 설명 |
|------|------|:----:|------|
| file_url | string | ✅ | 원본 파일 URL |
| file_type | string | ✅ | `image`, `pdf` |

### Response (202 Accepted)

```json
{
    "task_id": "task_masking_001",
    "status": "processing"
}
```

### Polling 완료 시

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
            { "type": "email", "coordinates": [100, 150, 300, 180], "confidence": 0.98 },
            { "type": "face", "coordinates": [400, 50, 500, 150], "confidence": 0.99 }
        ]
    }
}
```

### PII Type

| Type | 설명 |
|------|------|
| name | 이름 |
| phone | 전화번호 |
| email | 이메일 |
| face | 얼굴 |

---

## 5. 비동기 작업 상태 조회

### 개요

비동기 처리 작업의 상태를 조회하고 결과를 확인합니다.

### Endpoint

```
GET /ai/task/{task_id}
```

### Path Parameters

| 필드 | 타입 | 필수 | 설명 |
|------|------|:----:|------|
| task_id | string | ✅ | 작업 ID |

### Response - 처리 중

```json
{
    "task_id": "task_abc123",
    "status": "processing",
    "progress": 65,
    "message": "OCR 처리 중..."
}
```

### Response - 완료

```json
{
    "task_id": "task_abc123",
    "status": "completed",
    "result": { ... }
}
```

### Response - 실패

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

| Status | 설명 |
|--------|------|
| processing | 처리 중 |
| completed | 완료 |
| failed | 실패 |

### 폴링 권장 사항

- **초기 폴링 간격**: 1초
- **최대 대기 시간**: 300초 (5분)
- **지수 백오프**: 실패 시 간격을 점진적으로 증가 (1초 → 2초 → 4초 → 8초)

---

## 공통 에러 응답

### HTTP Status Codes

| Status | 설명 |
|--------|------|
| 400 | Bad Request - 잘못된 요청 파라미터 |
| 401 | Unauthorized - API Key 인증 실패 |
| 404 | Not Found - 리소스를 찾을 수 없음 |
| 429 | Too Many Requests - Rate Limit 초과 |
| 500 | Internal Server Error - 서버 내부 오류 |

### Error Response

```json
{
    "detail": {
        "code": "INVALID_REQUEST",
        "message": "file_url 또는 text 중 하나는 필수입니다."
    }
}
```

### Error Codes

| Code | 설명 |
|------|------|
| INVALID_REQUEST | 잘못된 요청 |
| FILE_NOT_FOUND | 파일을 찾을 수 없음 |
| OCR_ERROR | OCR 처리 실패 |
| EMBEDDING_ERROR | 임베딩 생성 실패 |
| VECTORDB_ERROR | VectorDB 저장/검색 실패 |
| LLM_ERROR | LLM 처리 실패 |
| PARSE_ERROR | 파싱 실패 |
| MASKING_ERROR | 마스킹 처리 실패 |
| TASK_NOT_FOUND | 작업을 찾을 수 없음 |
| PROCESSING_ERROR | 처리 중 오류 발생 |

---

## Rate Limiting

| API 유형 | 제한 |
|----------|------|
| 동기 API | 100 requests/min |
| 비동기 API | 50 requests/min |
| 스트리밍 API | 20 connections/min |

### 헤더 응답

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640995200
```

---

## 백엔드 ↔ AI 서버 매핑 가이드

백엔드 외부 API와 AI 서버 내부 API의 매핑:

| 백엔드 외부 API | AI 서버 내부 API | 설명 |
|----------------|------------------|------|
| `POST /api/ai-chatrooms/{roomId}/messages` | `POST /ai/chat` (mode: general) | 일반 채팅 |
| `POST /api/ai/chatrooms/{roomId}/analysis` | `POST /ai/text/extract` → `POST /ai/chat` (mode: analysis) | 분석 요청 |
| `POST /api/ai/chatrooms/{roomId}/interview` | `POST /ai/chat` (mode: interview_question) | 면접 시작 |
| `POST /api/ai/chatrooms/{roomId}/evaluation` | `POST /ai/chat` (mode: interview_report) | 면접 평가 |
| `POST /api/ai/events/extraction` | `POST /ai/calendar/parse` | 일정 추출 |

---

**문서 작성:** 2026-01-13
**작성자:** AI Team
**버전:** v1.1
**마지막 업데이트:** 2026-01-23
