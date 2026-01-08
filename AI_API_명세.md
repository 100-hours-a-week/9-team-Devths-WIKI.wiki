# AI Server API 명세서

AI Server(FastAPI)에서 제공하는 API 명세
Backend(Spring Boot)가 이 API들을 호출함

---

## 📚 목차

- [API 목록 요약](#api-목록-요약)
- [1. OCR/VLM 텍스트 추출](#1-ocrvlm-텍스트-추출)
- [2. 임베딩 저장](#2-임베딩-저장)
- [3. 분석 및 매칭도](#3-분석-및-매칭도)
- [4. 모의 면접](#4-모의-면접)
  - [4.1 질문/꼬리질문 생성](#41-질문꼬리질문-생성)
  - [4.2 면접 평가 및 피드백](#42-면접-평가-및-피드백)
- [5. 대화 처리 (RAG + 에이전트)](#5-대화-처리-rag--에이전트)
- [6. 캘린더 일정 파싱](#6-캘린더-일정-파싱)
- [7. 게시판 첨부파일 마스킹](#7-게시판-첨부파일-마스킹)
- [공통 사항](#공통-사항)
  - [인증/인가](#인증인가)
  - [에러 처리](#에러-처리)
  - [타임아웃 설정](#타임아웃-설정)
  - [Rate Limiting](#rate-limiting)
  - [API 버전 관리](#api-버전-관리)
- [⚠️ 헷갈리기 쉬운 포인트](#️-헷갈리기-쉬운-포인트)

---

## API 목록 요약

| # | Endpoint | Method | 설명 | 처리방식 |
|---|----------|--------|------|----------|
| 1 | `/ai/ocr/extract` | POST | OCR 텍스트 추출 + 임베딩 저장 (내부 처리) | 🔄 비동기 |
| 2 | `/ai/file/embed` | POST | 텍스트 직접 입력 시 임베딩 저장 | ⚡ 동기 |
| 3 | `/ai/analyze` | POST | 분석 + 매칭도 | 📡 스트리밍 |
| 4 | `/ai/interview/question` | POST | 면접 질문/꼬리질문 생성 | ⚡ 동기 |
| 5 | `/ai/interview/save` | POST | 면접 Q&A 개별 저장 | ⚡ 동기 |
| 6 | `/ai/interview/report` | POST | 면접 평가 및 피드백 | 📡 스트리밍 |
| 7 | `/ai/chat` | POST | 대화 처리 (RAG + 에이전트) | 📡 스트리밍 |
| 8 | `/ai/calendar/parse` | POST | 일정 정보 파싱 | ⚡ 동기 |
| 9 | `/ai/masking/draft` | POST | 게시판 첨부파일 1차 마스킹 | 🔄 비동기 |

**총 9개 API**

> 📌 **OCR 변경:** `/ai/ocr/extract`가 내부에서 임베딩까지 처리 (Backend 재호출 불필요)
> 
> 📌 **마스킹 수정**: 사용자가 프론트엔드에서 직접 수정 후 백엔드에서 최종 이미지 생성 (AI 불필요)
> 
> 📌 **모의 면접 변경점**: 꼬리 질문 맥락 파악을 위해 매 문답마다 개별 저장 (`/ai/interview/save`)

### 처리방식 설명

| 방식 | 아이콘 | 설명 | 사용 시점 |
|------|-------|------|----------|
| **동기** | ⚡ | 요청 → 응답 대기 → 완료 | 빠른 처리 (1-2초 이내) |
| **비동기** | 🔄 | 요청 → task_id 반환 → 폴링/콜백 | 오래 걸리는 처리 (파일 처리 등) |
| **스트리밍** | 📡 | SSE로 실시간 응답 전송 | 대화형 UX (타이핑 효과) |

---

## 1. OCR 텍스트 추출 + 임베딩

**Endpoint:** `POST /ai/ocr/extract`

**용도:** 이미지나 PDF에서 텍스트를 추출하고 **내부에서 임베딩까지 처리**

**처리방식:** 🔄 **비동기** (파일 크기에 따라 시간 소요)

> 💡 **변경:** AI Server가 OCR 후 내부에서 직접 임베딩까지 처리 (Backend 재호출 불필요)

**Request:**
```json
{
  "file_url": "https://s3.../resume.pdf",
  "file_type": "pdf",           // "pdf", "image"
  "type": "resume",             // "resume", "portfolio", "job_posting"
  "user_id": "user_456",
  "document_id": "resume_123"   // resume_id, portfolio_id, posting_id
}
```

**Response (즉시):**
```json
{
  "task_id": "task_abc123",
  "status": "processing"
}
```

**Polling Response (완료 시):** `GET /ai/task/{task_id}`
```json
{
  "task_id": "task_abc123",
  "status": "completed",
  "result": {
    "success": true,
    "extracted_text": "추출된 텍스트 전체...",
    "pages": [
      { "page": 1, "text": "1페이지 텍스트..." },
      { "page": 2, "text": "2페이지 텍스트..." }
    ],
    "vector_id": "vec_abc123",
    "collection": "resumes"
  }
}
```

**내부 처리 흐름:**
```
1. OCR/VLM으로 텍스트 추출
2. 텍스트 청킹 (500 tokens, 50 overlap)
3. Gemini Embedding 생성
4. VectorDB에 저장 (type에 따른 컨렉션)
5. Backend에 결과 반환
```

---

### 비동기 처리 폴링 엔드포인트

**Endpoint:** `GET /ai/task/{task_id}`

**용도:** 비동기 처리 작업의 상태 조회 및 결과 확인

**처리방식:** ⚡ **동기** - 즉시 응답

**Path Parameters:**
- `task_id` (string, required): 작업 ID

**Response (처리 중):**
```json
{
  "task_id": "task_abc123",
  "status": "processing",
  "progress": 65,  // 0-100 (optional)
  "message": "OCR 처리 중..."  // (optional)
}
```

**Response (완료):**
```json
{
  "task_id": "task_abc123",
  "status": "completed",
  "result": {
    "success": true,
    "extracted_text": "추출된 텍스트 전체...",
    "pages": [
      { "page": 1, "text": "1페이지 텍스트..." },
      { "page": 2, "text": "2페이지 텍스트..." }
    ]
  }
}
```

**Response (실패):**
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

**Status 값:**
- `processing`: 처리 중
- `completed`: 완료
- `failed`: 실패

**폴링 권장 사항:**
- 초기 폴링 간격: 1초
- 최대 대기 시간: 300초 (5분)
- 지수 백오프: 실패 시 간격을 점진적으로 증가 (1초 → 2초 → 4초 → 8초)

---

## 2. 임베딩 저장 (텍스트 직접 입력용)

**Endpoint:** `POST /ai/file/embed`

**용도:** **텍스트를 직접 입력**한 경우 VectorDB에 임베딩하여 저장

**처리방식:** ⚡ **동기** (텍스트만 처리하므로 빠름)

> 📌 **사용 시점:** 파일이 아닌 텍스트를 직접 입력한 경우에만 사용
> 
> 💡 **파일 업로드 시:** `/ai/ocr/extract`가 내부에서 임베딩까지 처리하므로 이 API 호출 불필요
> 
> 📌 **역할 분담:**
> - **Backend**: 어떤 타입인지 알고 있음 → `type` 파라미터를 결정해서 AI에게 전달
> - **AI Server**: `type`에 따라 다른 VectorDB 컬렉션에 저장

**Request:**
```json
{
  "type": "resume",           // "resume", "portfolio", "job_posting"
  "id": "resume_123",         // resume_id, portfolio_id, posting_id
  "user_id": "user_456",
  "text": "마스킹된 이력서 텍스트..."
}
```

**type별 VectorDB 컬렉션:**

| type | VectorDB 컬렉션 | 용도 |
|------|----------------|------|
| `resume` | `resumes` | 이력서 임베딩 |
| `portfolio` | `resumes` | 포트폴리오 임베딩 (이력서와 같은 컬렉션) |
| `job_posting` | `job_postings` | 채용공고 임베딩 |

> 💡 이력서와 포트폴리오는 같은 컬렉션에 저장 (함께 RAG 검색 대상이 됨)

**Response:**
```json
{
  "success": true,
  "type": "resume",
  "id": "resume_123",
  "vector_id": "vec_abc123",
  "collection": "resumes"
}
```

---

## 3. 분석 및 매칭도

**Endpoint:** `POST /ai/analyze`

**용도:** 이력서/채용공고 분석 + 매칭도까지 한번에 처리

**처리방식:** 📡 **스트리밍 (SSE)** - LLM 응답을 실시간 전송

> 💡 **통합:** 기존 `/ai/analyze` + `/ai/matching` → 한 번의 호출로 분석 + 매칭 결과 반환

> 📌 **스트리밍 응답 형식 (SSE):**
> 
> 모든 스트리밍 API는 Server-Sent Events (SSE) 형식으로 응답합니다.
> 
> **Content-Type:** `text/event-stream`
> 
> **응답 형식:**
> ```
> data: {"type": "chunk", "content": "이력서 분석 결과..."}
> 
> data: {"type": "chunk", "content": "를 확인했습니다."}
> 
> data: {"type": "complete", "data": {전체 JSON 응답}}
> 
> ```
> 
> **이벤트 타입:**
> - `chunk`: 스트리밍 중인 텍스트 청크
> - `complete`: 전체 응답 완료 (최종 JSON 포함)
> - `error`: 에러 발생
> 
> **예시 (JavaScript):**
> ```javascript
> const eventSource = new EventSource('/ai/analyze');
> eventSource.onmessage = (event) => {
>   const data = JSON.parse(event.data);
>   if (data.type === 'chunk') {
>     // 실시간 텍스트 표시
>     displayChunk(data.content);
>   } else if (data.type === 'complete') {
>     // 최종 결과 처리
>     processComplete(data.data);
>     eventSource.close();
>   }
> };
> ```

**Request:**
```json
{
  "resume_id": "resume_123",
  "posting_id": "posting_789",
  "resume_text": "이력서 텍스트...",
  "posting_text": "채용공고 텍스트..."
}
```

**Response:**
```json
{
  "success": true,
  
  "resume_analysis": {
    "strengths": ["프론트엔드 개발 경험 3년", "React, TypeScript 숙련도 높음"],
    "weaknesses": ["클라우드 경험 부족"],
    "suggestions": ["AWS 자격증 취득 추천"]
  },
  
  "posting_analysis": {
    "company": "카카오",
    "position": "프론트엔드 개발자",
    "required_skills": ["React", "TypeScript", "Next.js"],
    "preferred_skills": ["GraphQL", "AWS"],
    "deadline": "2026-01-15"
  },
  
  "matching": {
    "score": 85,
    "grade": "A",
    "matched_skills": ["React", "TypeScript"],
    "missing_skills": ["GraphQL", "Next.js"],
    "bonus_skills": ["협업 프로젝트 경험 다수"],
    "strength_summary": "기술 스택 일치율 85%, 요구 경험 일치율 90%",
    "weakness_summary": "추가 학습 권장: GraphQL, Next.js",
    "recommendations": [
      "포트폴리오에 프로젝트 성과 수치화 필요",
      "자기소개서에 협업 경험 강조",
      "기술 면접 대비 알고리즘 복습 권장"
    ]
  }
}
```

---

## 4. 모의 면접

> 💡 **핵심 흐름:**
> - **일반 대화 모드**에서 **면접 모드로 전환** (별도 화면 아님)
> - 면접 모드 시작 시 **"현재 면접 모드입니다"** 메시지 출력
> - **인성/기술 선택 버튼** + **면접 종료하기 버튼** 표시
> - 꼬리 질문 포함 **최대 5개 질문** → 5개 채우면 자동 종료
> - 면접 종료 시 **"면접 모드가 종료되었습니다"** 메시지 출력 후 리포트 생성
> - 리포트 출력 후 **일반 대화 모드로 복귀**
>
> 📌 **꼬리 질문 맥락 파악:** 매 문답 개별 DB 저장 → 꼬리질문 생성 시 DB에서 히스토리 조회
>
> 📌 **VectorDB RAG 활용:**
> - 질문 생성 시 이력서/포트폴리오 임베딩 검색 → 관련 컨텍스트 제공
> - 이전 면접 피드백 검색 → 약점 기반 질문 생성
> - 리포트 생성 시 유사 면접 결과 검색 → 참조 데이터로 활용
> - 리포트 생성 후 면접 결과 임베딩 저장 → 다음 면접에 활용

### 4.1 질문/꼬리질문 생성

**Endpoint:** `POST /ai/interview/question`

**용도:** 첫 질문 또는 꼬리질문 생성 (DB에서 히스토리 조회 + VectorDB RAG 검색)

**처리방식:** ⚡ **동기** - 질문 1개만 생성하므로 빠름

**내부 처리:**
1. VectorDB에서 이력서/포트폴리오 임베딩 검색 (RAG)
2. VectorDB에서 이전 면접 피드백 검색 → 약점 패턴 파악
3. DB에서 세션 히스토리 조회 (꼬리질문인 경우)
4. LLM에 컨텍스트 + 히스토리 전달 → 질문 생성

**Request (첫 질문):**
```json
{
  "room_id": "room_001",
  "session_id": "session_abc123",  // 면접 세션 ID (신규 생성됨)
  "interview_type": "technical",  // "personality", "technical"
  "resume_text": "이력서 텍스트...",
  "posting_text": "채용공고 텍스트..."
}
```

**Request (꼬리질문):**
```json
{
  "room_id": "room_001",
  "session_id": "session_abc123",  // 기존 면접 세션 ID
  "interview_type": "technical",
  "resume_text": "이력서 텍스트...",
  "posting_text": "채용공고 텍스트..."
  // history는 DB에서 session_id로 조회
}
```

**Response:**
```json
{
  "success": true,
  "question_id": "q_001",  // 생성된 질문 ID
  "question": "결제 시스템 연동 시 가장 어려웠던 부분은 무엇이었나요?",
  "is_followup": true,
  "question_number": 3
}
```

### 4.2 Q&A 개별 저장

**Endpoint:** `POST /ai/interview/save`

**용도:** 사용자 답변 후 Q&A 쌍을 DB에 저장 (꼬리질문 맥락 유지용)

**처리방식:** ⚡ **동기** - 단순 저장이므로 빠름

> 📌 **호출 시점:** 사용자가 답변 입력 후 "다음" 또는 "제출" 버튼 클릭 시

**Request:**
```json
{
  "room_id": "room_001",
  "session_id": "session_abc123",
  "question_id": "q_001",
  "question": "React의 Virtual DOM이 뭔가요?",
  "answer": "실제 DOM과 비교해서 변경된 부분만 업데이트하는 거예요",
  "is_followup": false,
  "question_number": 1
}
```

**Response:**
```json
{
  "success": true,
  "qa_id": "qa_001",
  "session_id": "session_abc123",
  "saved_count": 1,  // 현재까지 저장된 Q&A 수
  "max_questions": 5
}
```

### 4.3 면접 평가 및 피드백

**Endpoint:** `POST /ai/interview/report`

**용도:** 면접 종료 시 **DB에 저장된 Q&A 기반**으로 평가 및 피드백 제공

**처리방식:** 📡 **스트리밍 (SSE)** - 리포트 내용을 실시간 전송

**내부 처리:**
1. DB에서 session_id로 전체 Q&A 조회
2. VectorDB에서 유사 면접 결과/피드백 검색 → 참조 데이터로 활용
3. LLM에 Q&A + 참조 데이터 전달 → 리포트 생성
4. 리포트 생성 후 면접 결과를 VectorDB에 임베딩 저장 (다음 면접에 활용)

> 📌 **변경점:** `qa_list` 직접 전달 대신 `session_id`로 DB에서 조회

**Request:**
```json
{
  "room_id": "room_001",
  "session_id": "session_abc123",
  "interview_type": "technical",
  "resume_text": "이력서 텍스트...",
  "posting_text": "채용공고 텍스트...",
  "ended_by": "auto"  // "auto" (5개 완료) 또는 "manual" (직접 종료)
}
```

**Response:**
```json
{
  "success": true,
  "room_id": "room_001",
  "session_id": "session_abc123",
  
  "evaluations": [
    {
      "qa_id": "qa_001",
      "question": "React의 Virtual DOM이 뭐는가요?",
      "answer": "실제 DOM과 비교해서...",
      "score": 80,
      "good_points": ["Virtual DOM의 기본 개념을 잘 이해하고 있음"],
      "improvements": ["Reconciliation 알고리즘 설명 추가하면 좋음"]
    },
    {
      "qa_id": "qa_002",
      "question": "diffing 알고리즘은 어떻게 동작하나요?",
      "answer": "이전 트리와 새 트리를 비교해서...",
      "score": 75,
      "good_points": ["기본 동작 원리 이해"],
      "improvements": ["시간 복잡도 설명 추가"]
    }
    // ... 나머지 답변들
  ],
  
  "report": {
    "total_score": 78,
    "grade": "B+",
    "strength_patterns": [
      "기술 개념에 대한 이해도가 높음",
      "구체적인 경험을 예시로 잘 활용함"
    ],
    "weakness_patterns": [
      "심화 개념 설명이 부족함",
      "답변이 다소 짧음"
    ],
    "learning_guide": [
      "React 심화 개념 학습 (Fiber, Concurrent Mode)",
      "STAR 기법으로 답변 구조화 연습"
    ]
  }
}
```

### DB 스키마 (참고)

**interview_sessions 테이블:**
```sql
- session_id (PK)
- room_id
- interview_type (personality/technical)
- status (in_progress/completed)
- created_at
- ended_at
- ended_by (auto/manual)
```

**interview_qa 테이블:**
```sql
- qa_id (PK)
- session_id (FK)
- question_id
- question
- answer
- is_followup
- question_number
- created_at
```


---


## 5. 대화 처리 (RAG + 에이전트)

**Endpoint:** `POST /ai/chat`

**용도:** 일반 대화 + RAG 기반 문서 검색 + 에이전트 Tool 실행

**처리방식:** 📡 **스트리밍 (SSE)** - 타이핑 효과로 실시간 응답 전송

> 📌 **스트리밍 응답 형식:** 위의 "4. 분석 및 매칭도" 섹션 참고

### 에이전트 Tool 목록

> 📌 **버전별 로드맵:**

| Tool | 설명 | v2 | v3 |
|------|-----|:--:|:--:|
| `get_schedule` | 캘린더 일정 조회 | ✅ | ✅ |
| `add_schedule` | 캘린더 일정 추가 | ✅ | ✅ |
| `update_schedule` | 캘린더 일정 수정 | ✅ | ✅ |
| `delete_schedule` | 캘린더 일정 삭제 | ✅ | ✅ |
| `get_resume` | 이력서/포트폴리오 조회 | ✅ (RAG) | ✅ |
| `update_resume` | 이력서 직접 수정 | ❌ | ✅ |
| `get_job_posting` | 채용공고 조회 | ✅ (RAG) | ✅ |

**v2 (현재 목표):**
- 캘린더: Tool Calling으로 직접 CRUD
- 이력서/채용공고: RAG로 검색 후 **조언만** 제공
- "이력서 이렇게 고치면 좋겠어" → 텍스트 피드백

**v3 (최종 목표):**
- 이력서 직접 수정: `update_resume` Tool 추가
- "내 이력서 그렇게 고쳐줘" → AI가 실제로 수정

### 일반 대화 요청

**Request:**
```json
{
  "room_id": "room_001",
  "user_id": "user_456",
  "message": "이번 주 일정 알려줘",
  "history": [
    { "role": "user", "content": "안녕" },
    { "role": "assistant", "content": "안녕하세요! 취업 준비 도움이 필요하신가요?" }
  ]
}
```

### Response (일반 대화 / RAG)

```json
{
  "success": true,
  "response": "이력서 작성 팁을 알려드릴게요...",
  "tool_used": null
}
```

### Response (에이전트 - Tool 실행 필요)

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

> ⚠️ `tool_used`가 있으면 Backend가 Tool 실행 후 결과를 다시 AI에 전달해야 함

### Tool 결과 전달 Request

```json
{
  "room_id": "room_001",
  "user_id": "user_456",
  "tool_result": {
    "tool": "get_schedule",
    "success": true,
    "data": [
      { "title": "카카오 1차 면접", "date": "2026-01-08", "time": "14:00" }
    ]
  }
}
```

### Tool 결과 후 Response

```json
{
  "success": true,
  "response": "이번 주 일정이에요!\n- 1/8 (수) 14:00 카카오 1차 면접",
  "tool_used": null
}
```

### Tool 상세 스펙

#### 캘린더 데이터 저장 구조

| 저장 위치 | 데이터 | 용도 |
|----------|-------|------|
| **Google Calendar** | title, date, time, description | 기본 일정 (알림, 동기화) |
| **우리 DB (MongoDB)** | company, position, stage, hashtags, posting_id | 커스텀 메타데이터 |

> 📌 Backend가 두 곳에 모두 저장하고, `google_event_id`로 매핑

#### 캘린더 Tools (v2)

| Tool | params | 반환값 |
|------|--------|-------|
| `get_schedule` | `start_date`, `end_date`, `company` (optional) | 일정 목록 |
| `add_schedule` | 아래 참고 | 생성된 event_id |
| `update_schedule` | `event_id`, + 수정할 필드들 | 수정 결과 |
| `delete_schedule` | `event_id` | 삭제 결과 |

##### `add_schedule` params 상세

```json
{
  "tool": "add_schedule",
  "params": {
    // Google Calendar 저장
    "title": "카카오 1차 면접",
    "date": "2026-01-25",
    "time": "14:00",
    "description": "판교 오피스 3층",
    
    // 우리 DB 저장 (커스텀)
    "company": "카카오",
    "position": "백엔드 개발자",
    "stage": "1차 면접",           // 서류마감, 코딩테스트, 1차면접, 2차면접, 최종발표
    "hashtags": ["#카카오", "#백엔드", "#신입"],
    "posting_id": "posting_789"   // 연결된 채용공고 ID (optional)
  }
}
```

##### `get_schedule` 반환값 예시

```json
{
  "schedules": [
    {
      "event_id": "evt_abc123",
      "google_event_id": "google_xyz",
      "title": "카카오 1차 면접",
      "date": "2026-01-25",
      "time": "14:00",
      "company": "카카오",
      "position": "백엔드 개발자",
      "stage": "1차 면접",
      "hashtags": ["#카카오", "#백엔드"],
      "d_day": -18
    }
  ]
}
```

#### 이력서 Tools (v3 예정)

| Tool | params | 반환값 |
|------|--------|-------|
| `get_resume` | `resume_id`, `section` (optional) | 이력서 내용 |
| `update_resume` | `resume_id`, `section`, `content` | 수정 결과 |

---

## 6. 캘린더 일정 파싱

**Endpoint:** `POST /ai/calendar/parse`

**용도:** 캘린더 모달에서 파일/텍스트를 분석하여 일정 정보 추출 (폼 자동 채우기용)

**처리방식:** ⚡ **동기** - 간단한 파싱 작업

> 📌 **캘린더 관련 두 가지 시나리오:**
>
> | 시나리오 | 사용 API | 설명 |
> |---------|---------|------|
> | **1. 챗봇에서 일정 추가** | `/ai/chat` | 에이전트 Tool Calling으로 직접 추가 |
> | **2. 모달에서 파일 분석** | `/ai/calendar/parse` | 일정 정보 추출만 (추가는 Backend가 처리) |

### 시나리오 1: 챗봇에서 일정 추가 (Tool Calling)

> 이 시나리오는 **`/ai/chat` API**에서 처리됩니다. (6번 참고)

```
사용자: "00월 00일 00시 00분에 카카오 면접 일정 추가해줘"
      ↓
AI → Tool 반환: { "tool": "add_schedule", "params": { "date": "...", "title": "..." } }
      ↓
Backend → Google Calendar에 일정 추가
      ↓
Backend → AI에게 결과 전달
      ↓
AI: "카카오 면접 일정을 추가했어요!"
```

### 시나리오 2: 모달에서 파일 분석 (이 API)

```
사용자 → 캘린더 화면 → 일정 추가 버튼 클릭
      ↓
모달 열림 → 채용공고 파일/텍스트 첨부
      ↓
POST /ai/calendar/parse → 일정 정보 추출
      ↓
Frontend가 모달 폼에 자동 채워넣음
      ↓
사용자 확인/수정 → 저장 → Backend가 Google Calendar에 추가
```

**Request:**
```json
{
  "file_url": "https://s3.../job_posting.png",  // optional
  "text": "채용공고 텍스트..."                    // optional (file_url 없으면 필수)
}
```

**Response:**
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

> 💡 Frontend는 이 응답으로 일정 추가 폼을 자동으로 채워줍니다.
> 사용자가 확인/수정 후 저장하면 Backend가 Google Calendar API를 호출합니다.

---

## 7. 게시판 첨부파일 마스킹

> 📌 게시글 작성 시 첨부파일(이미지/PDF) 업로드에서 개인정보 자동 마스킹

### 7.1 1차 마스킹 (draft)

**Endpoint:** `POST /ai/masking/draft`

**용도:** 게시글 작성 시 첨부파일에서 개인정보를 자동으로 감지하고 1차 마스킹 처리

**처리방식:** 🔄 **비동기** (VLM 처리 시간 소요)

**Request:**
```json
{
  "file_url": "https://s3.../document.png",
  "file_type": "image"  // "image", "pdf"
}
```

**Response (즉시):**
```json
{
  "task_id": "task_masking_001",
  "status": "processing"
}
```

**Polling Response (완료 시):** `GET /ai/task/{task_id}`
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
      },
      { 
        "type": "face", 
        "coordinates": [400, 50, 500, 180],
        "confidence": 0.89
      }
    ]
  }
}
```

**Polling Response (실패 시):**
```json
{
  "task_id": "task_masking_001",
  "status": "failed",
  "error": {
    "code": "MASKING_ERROR",
    "message": "마스킹에 실패하였습니다. 다시 한 번 시도해주세요."
  }
}
```

### 사용자 수정 시 처리

> 📌 **사용자 수정은 AI 불필요!** 프론트엔드 + 백엔드에서 처리

사용자가 AI 1차 마스킹 결과를 확인 후 수정을 원하면:

1. **프론트엔드**: 캔버스 기반 편집 UI에서 마스킹 영역 추가/제거
2. **백엔드**: 수정된 좌표 정보로 최종 마스킹 이미지 생성 (좌표 기반 블러 처리)

**Backend API:** `POST /api/board/masking/apply`

```json
// Request
{
  "original_url": "https://s3.../document.png",
  "masking_regions": [
    { "type": "name", "coordinates": [100, 50, 200, 80] },
    { "type": "phone", "coordinates": [100, 100, 250, 130] },
    { "type": "custom", "coordinates": [300, 200, 400, 250] }  // 사용자가 추가한 영역
  ]
}

// Response
{
  "success": true,
  "masked_url": "https://s3.../document_final_masked.png"
}
```

### 게시판 마스킹 흐름 요약

```
[첨부파일 선택]
      ↓
POST /ai/masking/draft (AI - 비동기)
      ↓
마스킹 대기 모달 ("AI가 개인정보를 마스킹하는 중입니다")
      ↓
폴링으로 상태 확인 (GET /ai/task/{task_id})
      ↓
┌─ 성공 ─────────────────────────────┐
│ 대기 모달 닫힘                       │
│ 첨부 파일 카드에 마스킹된 썸네일 표시   │
│ 편집(연필) 버튼으로 수정 가능          │
└───────────────────────────────────┘
      ↓
[사용자 직접 수정 (선택적)] ← 프론트엔드 캔버스 UI
      ↓
POST /api/board/masking/apply (Backend - 동기)
      ↓
[게시글 등록]
```

> 💡 **AI는 1차 마스킹만 담당**, 수정/최종 적용은 프론트/백엔드가 처리

---


## ⚠️ 헷갈리기 쉬운 포인트

### 1. AI가 저장하고 Backend가 저장하는 것

| 데이터 | 누가 저장? | 어디에? |
|--------|----------|---------|
| 파일 임베딩 | **AI** (2번 API) | VectorDB |
| 분석 결과 JSON | **Backend** (AI 응답 받아서) | MongoDB |
| 채팅 메시지 | **Backend** (AI 응답 받아서) | MongoDB |
| 면접 Q&A | **AI** (매 답변마다 개별 저장) | MongoDB |
| 면접 결과 임베딩 | **AI** (리포트 생성 후) | VectorDB |
| 게시판 마스킹 파일 | **Backend** (AI 응답 받아서) | S3 |

### 2. 5번 채팅 API의 에이전트 흐름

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

### 3. AI가 Backend API 호출하는 경우

**없습니다!**

모든 외부 시스템(Google Calendar 등)은 Backend가 호출합니다.
AI는 "어떤 Tool을 실행할지" 결정만 하고, 실제 실행은 Backend가 합니다.

### 4. 4번 면접 API 흐름 (일반 대화 → 면접 모드 전환)

```
[일반 대화 중]
          ↓
[면접 모드 시작] → session_id 생성
          ↓
"현재 면접 모드입니다" 메시지 출력
          ↓
[인성 면접] [기술 면접] [면접 종료하기] 버튼 표시
          ↓
[인성/기술 선택]
          ↓
POST /ai/interview/question (첫 질문, AI 내부 처리)
  └─ VectorDB: 이력서/포트폴리오 RAG 검색 (AI가 직접)
  └─ VectorDB: 이전 면접 피드백 검색 (약점 기반)
  └─ LLM: 질문 생성
          ↓
[사용자 답변] → POST /ai/interview/save (Q&A DB 저장, AI가 직접)
          ↓
POST /ai/interview/question (꼬리질문, AI 내부 처리)
  └─ DB: 세션 히스토리 조회 (AI가 직접)
  └─ VectorDB: 관련 컨텍스트 RAG 검색 (AI가 직접)
  └─ LLM: 꼬리질문 생성
          ↓
... 반복 (최대 5개) ...
          ↓
[면접 종료] (5개 완료 또는 면접 종료하기 버튼)
          ↓
"면접 모드가 종료되었습니다" 메시지 출력
          ↓
POST /ai/interview/report (AI 내부 처리)
  └─ DB: 전체 Q&A 조회
  └─ VectorDB: 유사 면접 결과 검색 (참조)
  └─ LLM: 리포트 생성
  └─ VectorDB: 면접 결과 임베딩 저장 (AI가 직접)
          ↓
[리포트 출력] → [일반 대화 모드로 복귀]
```

### 5. API 흐름 요약

```
[이력서/포트폴리오 업로드 시]
1. OCR 추출 → 2. 임베딩 저장

[분석 요청 시]
3. 분석 + 매칭도 (한번에)

[면접 시작 시]
4. 질문 생성 ↔ (사용자 답변, 꼬리질문 반복) → 5. 면접 종료 시 리포트

[채팅 시]
6. RAG 대화 (필요시 캘린더 Tool 실행)

[캘린더 등록 시]
7. 일정 추출 → 캘린더 등록

[게시판 첨부파일 시]
8. 1차 마스킹 → (사용자 편집) → 9. 최종 마스킹 → 게시글 등록
```


---

## 공통 사항

### 인증/인가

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

---

### 에러 처리

**공통 에러 응답 형식:**

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "에러 메시지",
    "details": {}  // optional, 추가 정보
  }
}
```

**HTTP 상태 코드:**
- `200 OK`: 성공
- `400 Bad Request`: 잘못된 요청 (파라미터 오류 등)
- `401 Unauthorized`: 인증 실패
- `404 Not Found`: 리소스 없음
- `429 Too Many Requests`: Rate Limit 초과
- `500 Internal Server Error`: 서버 내부 오류
- `503 Service Unavailable`: 서비스 일시 중단

**에러 코드 목록:**

| 에러 코드 | HTTP 상태 | 설명 |
|----------|----------|------|
| `INVALID_REQUEST` | 400 | 잘못된 요청 파라미터 |
| `UNAUTHORIZED` | 401 | 인증 실패 |
| `FILE_NOT_FOUND` | 404 | 파일을 찾을 수 없음 |
| `TASK_NOT_FOUND` | 404 | 작업을 찾을 수 없음 |
| `RATE_LIMIT_EXCEEDED` | 429 | 요청 한도 초과 |
| `OCR_ERROR` | 500 | OCR 처리 실패 |
| `LLM_ERROR` | 500 | LLM 호출 실패 |
| `VECTORDB_ERROR` | 500 | VectorDB 오류 |
| `INTERNAL_ERROR` | 500 | 서버 내부 오류 |

**에러 응답 예시:**

```json
{
  "success": false,
  "error": {
    "code": "INVALID_REQUEST",
    "message": "file_url 또는 text 중 하나는 필수입니다.",
    "details": {
      "field": "request.body",
      "expected": "file_url or text"
    }
  }
}
```

**스트리밍 에러 응답:**

```
data: {"type": "error", "error": {"code": "LLM_ERROR", "message": "LLM 호출 실패"}}

```

---

### 타임아웃 설정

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

---

### Rate Limiting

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

---

### API 버전 관리

**현재 버전:** `v1`

**버전 지정:**
- URL 경로: `/v1/ai/...` (향후 확장 시)
- 현재는 버전 없이 `/ai/...` 사용

**호환성:**
- Breaking change 발생 시 버전 업그레이드
- 기존 버전은 최소 6개월간 유지
