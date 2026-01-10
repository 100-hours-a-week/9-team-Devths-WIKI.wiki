# AI Server API 명세서

> 각 항목을 클릭하면 상세 내용을 확인할 수 있습니다.

---

## API 목록 요약

| # | Endpoint | Method | 설명 | 처리방식 |
|---|----------|--------|------|----------|
| 1 | `/ai/ocr/extract` | POST | OCR 텍스트 추출 + 임베딩 저장 |  비동기 |
| 2 | `/ai/file/embed` | POST | 텍스트 직접 입력 시 임베딩 저장 |  동기 |
| 3 | `/ai/analyze` | POST | 분석 + 매칭도 |  스트리밍 |
| 4 | `/ai/interview/question` | POST | 면접 질문/꼬리질문 생성 |  동기 |
| 5 | `/ai/interview/save` | POST | 면접 Q&A 개별 저장 |  동기 |
| 6 | `/ai/interview/report` | POST | 면접 평가 및 피드백 |  스트리밍 |
| 7 | `/ai/chat` | POST | 대화 처리 (RAG + 에이전트) |  스트리밍 |
| 8 | `/ai/calendar/parse` | POST | 일정 정보 파싱 |  동기 |
| 9 | `/ai/masking/draft` | POST | 게시판 첨부파일 1차 마스킹 |  비동기 |

---

## 1. OCR 텍스트 추출 + 임베딩

> **사용처:**
> - **채팅방:** 대화 시작 시 이력서/포트폴리오/채용공고 파일(PDF, 이미지) 업로드 → 텍스트 추출 + VectorDB 임베딩 저장
> - **게시판:** 게시글 작성 시 첨부파일로 이력서/포트폴리오 업로드 → 텍스트 추출 + VectorDB 임베딩 저장

<details>
<summary><b>1.1 API | Endpoint</b></summary>

| 항목 | 내용 |
|------|------|
| **Endpoint** | `POST /ai/ocr/extract` |
| **용도** | 이미지나 PDF에서 텍스트를 추출하고 내부에서 임베딩까지 처리 |
| **처리방식** | **비동기** (파일 크기에 따라 시간 소요) |

</details>

<details>
<summary><b>1.2 시퀀스 다이어그램</b></summary>

```mermaid
sequenceDiagram
    participant BE as Backend
    participant AI as AI Server
    participant VDB as VectorDB

    BE->>AI: POST /ai/ocr/extract
    AI-->>BE: { task_id, status: "processing" }
    
    Note over AI: OCR/VLM 처리
    AI->>AI: 텍스트 청킹
    AI->>AI: Gemini Embedding 생성
    AI->>VDB: 벡터 저장
    
    loop Polling
        BE->>AI: GET /ai/task/{task_id}
        AI-->>BE: { status, result }
    end
```

</details>

<details>
<summary><b>1.3 Request</b></summary>

```json
{
  "file_url": "https://s3.../resume.pdf",
  "file_type": "pdf",
  "type": "resume",
  "user_id": "user_456",
  "document_id": "resume_123"
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `file_url` | string | ✅ | S3 파일 URL |
| `file_type` | string | ✅ | `pdf`, `image` |
| `type` | string | ✅ | `resume`, `portfolio`, `job_posting` |
| `user_id` | string | ✅ | 사용자 ID |
| `document_id` | string | ✅ | 문서 ID |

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
    ],
    "vector_id": "vec_abc123",
    "collection": "resumes"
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
| `result.pages` | array | 페이지별 텍스트 |
| `result.vector_id` | string | VectorDB 저장 ID |
| `result.collection` | string | VectorDB 컬렉션명 |

</details>

<details>
<summary><b>1.6 에러 코드 (예외처리)</b></summary>

| 에러 코드 | HTTP | 설명 |
|----------|------|------|
| `INVALID_REQUEST` | 400 | 잘못된 요청 파라미터 |
| `FILE_NOT_FOUND` | 404 | 파일을 찾을 수 없음 |
| `OCR_ERROR` | 500 | OCR 처리 실패 |
| `VECTORDB_ERROR` | 500 | VectorDB 저장 실패 |

</details>

---

## 2. 임베딩 저장

> **사용처:** 대화 시작 시 이력서/포트폴리오/채용공고를 **텍스트로 직접 입력**할 때 VectorDB에 임베딩 저장 

<details>
<summary><b>2.1 API | Endpoint</b></summary>

| 항목 | 내용 |
|------|------|
| **Endpoint** | `POST /ai/file/embed` |
| **용도** | 텍스트를 직접 입력한 경우 VectorDB에 임베딩하여 저장 |
| **처리방식** | **동기** (텍스트만 처리하므로 빠름) |

</details>

<details>
<summary><b>2.2 시퀀스 다이어그램</b></summary>

```mermaid
sequenceDiagram
    participant BE as Backend
    participant AI as AI Server
    participant VDB as VectorDB

    BE->>AI: POST /ai/file/embed
    AI->>AI: Gemini Embedding 생성
    AI->>VDB: 벡터 저장
    VDB-->>AI: 저장 완료
    AI-->>BE: { success, vector_id }
```

</details>

<details>
<summary><b>2.3 Request</b></summary>

```json
{
  "type": "resume",
  "id": "resume_123",
  "user_id": "user_456",
  "text": "마스킹된 이력서 텍스트..."
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `type` | string | ✅ | `resume`, `portfolio`, `job_posting` |
| `id` | string | ✅ | 문서 ID |
| `user_id` | string | ✅ | 사용자 ID |
| `text` | string | ✅ | 임베딩할 텍스트 |

</details>

<details>
<summary><b>2.4 Response (200)</b></summary>

```json
{
  "success": true,
  "type": "resume",
  "id": "resume_123",
  "vector_id": "vec_abc123",
  "collection": "resumes"
}
```

</details>

<details>
<summary><b>2.5 필드 설명</b></summary>

| 필드 | 타입 | 설명 |
|------|------|------|
| `success` | boolean | 처리 성공 여부 |
| `type` | string | 문서 타입 |
| `id` | string | 문서 ID |
| `vector_id` | string | VectorDB 저장 ID |
| `collection` | string | VectorDB 컬렉션명 |

</details>

<details>
<summary><b>2.6 에러 코드 (예외처리)</b></summary>

| 에러 코드 | HTTP | 설명 |
|----------|------|------|
| `INVALID_REQUEST` | 400 | 잘못된 요청 파라미터 |
| `EMBEDDING_ERROR` | 500 | 임베딩 생성 실패 |
| `VECTORDB_ERROR` | 500 | VectorDB 저장 실패 |

</details>

---

## 3. 분석 및 매칭도

> **사용처:** 이력서와 채용공고를 입력한 후 **"분석하기" 버튼 클릭** 시 강점/약점 분석 + 매칭 점수 산출

<details>
<summary><b>3.1 API | Endpoint</b></summary>

| 항목 | 내용 |
|------|------|
| **Endpoint** | `POST /ai/analyze` |
| **용도** | 이력서/채용공고 분석 + 매칭도까지 한번에 처리 |
| **처리방식** | **스트리밍 (SSE)** |

</details>

<details>
<summary><b>3.2 시퀀스 다이어그램</b></summary>

```mermaid
sequenceDiagram
    participant BE as Backend
    participant AI as AI Server
    participant LLM as LLM

    BE->>AI: POST /ai/analyze
    AI->>LLM: 분석 요청
    
    loop SSE Streaming
        LLM-->>AI: 청크 응답
        AI-->>BE: data: {"type": "chunk", "content": "..."}
    end
    
    AI-->>BE: data: {"type": "complete", "data": {...}}
```

</details>

<details>
<summary><b>3.3 Request</b></summary>

```json
{
  "resume_id": "resume_123",
  "posting_id": "posting_789",
  "resume_text": "이력서 텍스트...",
  "posting_text": "채용공고 텍스트..."
}
```

</details>

<details>
<summary><b>3.4 Response (200)</b></summary>

```json
{
  "success": true,
  "resume_analysis": {
    "strengths": ["프론트엔드 개발 경험 3년"],
    "weaknesses": ["클라우드 경험 부족"],
    "suggestions": ["AWS 자격증 취득 추천"]
  },
  "posting_analysis": {
    "company": "카카오",
    "position": "프론트엔드 개발자",
    "required_skills": ["React", "TypeScript"]
  },
  "matching": {
    "score": 85,
    "grade": "A",
    "matched_skills": ["React", "TypeScript"],
    "missing_skills": ["GraphQL"]
  }
}
```

</details>

<details>
<summary><b>3.5 필드 설명</b></summary>

| 필드 | 타입 | 설명 |
|------|------|------|
| `resume_analysis.strengths` | array | 강점 목록 |
| `resume_analysis.weaknesses` | array | 약점 목록 |
| `matching.score` | number | 매칭 점수 (0-100) |
| `matching.grade` | string | 등급 (A/B/C/D/F) |

</details>

<details>
<summary><b>3.6 에러 코드 (예외처리)</b></summary>

| 에러 코드 | HTTP | 설명 |
|----------|------|------|
| `INVALID_REQUEST` | 400 | 잘못된 요청 |
| `LLM_ERROR` | 500 | LLM 호출 실패 |

</details>

---

## 4. 모의 면접 - 질문 생성

> **사용처:** 면접 모드에서 **인성/기술 면접 선택 후 첫 질문 생성** 및 사용자 답변 후 **꼬리질문 생성**

<details>
<summary><b>4.1 API | Endpoint</b></summary>

| 항목 | 내용 |
|------|------|
| **Endpoint** | `POST /ai/interview/question` |
| **용도** | 첫 질문 또는 꼬리질문 생성 |
| **처리방식** | **동기** |

</details>

<details>
<summary><b>4.2 시퀀스 다이어그램</b></summary>

```mermaid
sequenceDiagram
    participant BE as Backend
    participant AI as AI Server
    participant VDB as VectorDB
    participant DB as MongoDB

    BE->>AI: POST /ai/interview/question
    AI->>VDB: 이력서/포트폴리오 RAG 검색
    AI->>VDB: 이전 피드백 검색
    AI->>DB: 세션 히스토리 조회
    AI->>AI: LLM 질문 생성
    AI-->>BE: { question, question_id }
```

</details>

<details>
<summary><b>4.3 Request</b></summary>

```json
{
  "room_id": "room_001",
  "session_id": "session_abc123",
  "interview_type": "technical",
  "resume_text": "이력서 텍스트...",
  "posting_text": "채용공고 텍스트..."
}
```

</details>

<details>
<summary><b>4.4 Response (200)</b></summary>

```json
{
  "success": true,
  "question_id": "q_001",
  "question": "결제 시스템 연동 시 가장 어려웠던 부분은?",
  "is_followup": true,
  "question_number": 3
}
```

</details>

<details>
<summary><b>4.5 필드 설명</b></summary>

| 필드 | 타입 | 설명 |
|------|------|------|
| `question_id` | string | 질문 ID |
| `question` | string | 생성된 질문 |
| `is_followup` | boolean | 꼬리질문 여부 |
| `question_number` | number | 현재 질문 번호 |

</details>

<details>
<summary><b>4.6 에러 코드 (예외처리)</b></summary>

| 에러 코드 | HTTP | 설명 |
|----------|------|------|
| `SESSION_NOT_FOUND` | 404 | 세션 없음 |
| `MAX_QUESTIONS_REACHED` | 400 | 최대 질문 수 초과 |
| `LLM_ERROR` | 500 | LLM 호출 실패 |

</details>

---

## 5. 모의 면접 - Q&A 저장

> **사용처:** 면접 진행 중 **사용자 답변 입력 후 Q&A 쌍을 DB에 저장** (꼬리질문 맥락 유지용)

<details>
<summary><b>5.1 API | Endpoint</b></summary>

| 항목 | 내용 |
|------|------|
| **Endpoint** | `POST /ai/interview/save` |
| **용도** | 사용자 답변 후 Q&A 쌍을 DB에 저장 (꼬리질문 맥락 유지용) |
| **처리방식** | **동기** (단순 저장이므로 빠름) |

</details>

<details>
<summary><b>5.2 시퀀스 다이어그램</b></summary>

```mermaid
sequenceDiagram
    participant BE as Backend
    participant AI as AI Server
    participant DB as MongoDB

    BE->>AI: POST /ai/interview/save
    AI->>DB: Q&A 저장
    DB-->>AI: 저장 완료
    AI-->>BE: { success, qa_id, saved_count }
```

</details>

<details>
<summary><b>5.3 Request</b></summary>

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

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `room_id` | string | ✅ | 채팅방 ID |
| `session_id` | string | ✅ | 면접 세션 ID |
| `question_id` | string | ✅ | 질문 ID |
| `question` | string | ✅ | 질문 내용 |
| `answer` | string | ✅ | 사용자 답변 |
| `is_followup` | boolean | ✅ | 꼬리질문 여부 |
| `question_number` | number | ✅ | 질문 순서 |

</details>

<details>
<summary><b>5.4 Response (200)</b></summary>

```json
{
  "success": true,
  "qa_id": "qa_001",
  "session_id": "session_abc123",
  "saved_count": 1,
  "max_questions": 5
}
```

</details>

<details>
<summary><b>5.5 필드 설명</b></summary>

| 필드 | 타입 | 설명 |
|------|------|------|
| `success` | boolean | 저장 성공 여부 |
| `qa_id` | string | 저장된 Q&A ID |
| `session_id` | string | 면접 세션 ID |
| `saved_count` | number | 현재까지 저장된 Q&A 수 |
| `max_questions` | number | 최대 질문 수 |

</details>

<details>
<summary><b>5.6 에러 코드 (예외처리)</b></summary>

| 에러 코드 | HTTP | 설명 |
|----------|------|------|
| `SESSION_NOT_FOUND` | 404 | 세션 없음 |
| `INVALID_REQUEST` | 400 | 잘못된 요청 |
| `DB_ERROR` | 500 | DB 저장 실패 |

</details>

---

## 6. 모의 면접 - 평가 및 피드백

> **사용처:** 면접 종료 시 (5개 질문 완료 또는 직접 종료) **전체 Q&A 기반 평가 리포트 생성**

<details>
<summary><b>6.1 API | Endpoint</b></summary>

| 항목 | 내용 |
|------|------|
| **Endpoint** | `POST /ai/interview/report` |
| **용도** | 면접 종료 시 DB에 저장된 Q&A 기반으로 평가 및 피드백 제공 |
| **처리방식** | **스트리밍 (SSE)** |

</details>

<details>
<summary><b>6.2 시퀀스 다이어그램</b></summary>

```mermaid
sequenceDiagram
    participant BE as Backend
    participant AI as AI Server
    participant DB as MongoDB
    participant VDB as VectorDB
    participant LLM as LLM

    BE->>AI: POST /ai/interview/report
    AI->>DB: session_id로 Q&A 조회
    AI->>VDB: 유사 면접 결과 검색
    AI->>LLM: 리포트 생성 요청
    
    loop SSE Streaming
        LLM-->>AI: 청크 응답
        AI-->>BE: data: {"type": "chunk", "content": "..."}
    end
    
    AI->>VDB: 면접 결과 임베딩 저장
    AI-->>BE: data: {"type": "complete", "data": {...}}
```

</details>

<details>
<summary><b>6.3 Request</b></summary>

```json
{
  "room_id": "room_001",
  "session_id": "session_abc123",
  "interview_type": "technical",
  "resume_text": "이력서 텍스트...",
  "posting_text": "채용공고 텍스트...",
  "ended_by": "auto"
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `room_id` | string | ✅ | 채팅방 ID |
| `session_id` | string | ✅ | 면접 세션 ID |
| `interview_type` | string | ✅ | `personality`, `technical` |
| `resume_text` | string | ✅ | 이력서 텍스트 |
| `posting_text` | string | ❌ | 채용공고 텍스트 |
| `ended_by` | string | ✅ | `auto` (5개 완료) / `manual` (직접 종료) |

</details>

<details>
<summary><b>6.4 Response (200)</b></summary>

```json
{
  "success": true,
  "room_id": "room_001",
  "session_id": "session_abc123",
  "evaluations": [
    {
      "qa_id": "qa_001",
      "question": "React의 Virtual DOM이 뭔가요?",
      "answer": "실제 DOM과 비교해서...",
      "score": 80,
      "good_points": ["Virtual DOM의 기본 개념을 잘 이해하고 있음"],
      "improvements": ["Reconciliation 알고리즘 설명 추가하면 좋음"]
    }
  ],
  "report": {
    "total_score": 78,
    "grade": "B+",
    "strength_patterns": ["기술 개념에 대한 이해도가 높음"],
    "weakness_patterns": ["심화 개념 설명이 부족함"],
    "learning_guide": ["React 심화 개념 학습 권장"]
  }
}
```

</details>

<details>
<summary><b>6.5 필드 설명</b></summary>

| 필드 | 타입 | 설명 |
|------|------|------|
| `evaluations` | array | 개별 Q&A 평가 목록 |
| `evaluations[].score` | number | 개별 점수 (0-100) |
| `evaluations[].good_points` | array | 잘한 점 |
| `evaluations[].improvements` | array | 개선점 |
| `report.total_score` | number | 총점 |
| `report.grade` | string | 등급 (A+~F) |
| `report.strength_patterns` | array | 강점 패턴 |
| `report.weakness_patterns` | array | 약점 패턴 |
| `report.learning_guide` | array | 학습 가이드 |

</details>

<details>
<summary><b>6.6 에러 코드 (예외처리)</b></summary>

| 에러 코드 | HTTP | 설명 |
|----------|------|------|
| `SESSION_NOT_FOUND` | 404 | 세션 없음 |
| `NO_QA_DATA` | 400 | 저장된 Q&A 없음 |
| `LLM_ERROR` | 500 | LLM 호출 실패 |
| `VECTORDB_ERROR` | 500 | VectorDB 저장 실패 |

</details>

---

## 7. 대화 처리 (RAG + 에이전트)

> **사용처:** 일반 대화, 취업 관련 질문, **캘린더 CRUD ("일정 추가해줘")** 등 챗봇의 모든 대화 처리

<details>
<summary><b>7.1 API | Endpoint</b></summary>

| 항목 | 내용 |
|------|------|
| **Endpoint** | `POST /ai/chat` |
| **용도** | 일반 대화 + RAG 기반 문서 검색 + 에이전트 Tool 실행 |
| **처리방식** | **스트리밍 (SSE)** |

</details>

<details>
<summary><b>7.2 시퀀스 다이어그램</b></summary>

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
<summary><b>7.3 Request</b></summary>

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
<summary><b>7.4 Response (200)</b></summary>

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
<summary><b>7.5 필드 설명</b></summary>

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
<summary><b>7.6 에러 코드 (예외처리)</b></summary>

| 에러 코드 | HTTP | 설명 |
|----------|------|------|
| `INVALID_REQUEST` | 400 | 잘못된 요청 |
| `ROOM_NOT_FOUND` | 404 | 채팅방 없음 |
| `LLM_ERROR` | 500 | LLM 호출 실패 |
| `VECTORDB_ERROR` | 500 | RAG 검색 실패 |

</details>

---

## 8. 캘린더 일정 파싱

> **사용처:** 캘린더 화면에서 **일정 추가 모달**에 채용공고 파일/텍스트 입력 시 회사명, 전형 일정 자동 추출

<details>
<summary><b>8.1 API | Endpoint</b></summary>

| 항목 | 내용 |
|------|------|
| **Endpoint** | `POST /ai/calendar/parse` |
| **용도** | 캘린더 모달에서 파일/텍스트를 분석하여 일정 정보 추출 |
| **처리방식** | **동기** (간단한 파싱 작업) |

</details>

<details>
<summary><b>8.2 시퀀스 다이어그램</b></summary>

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
<summary><b>8.3 Request</b></summary>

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
<summary><b>8.4 Response (200)</b></summary>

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
<summary><b>8.5 필드 설명</b></summary>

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
<summary><b>8.6 에러 코드 (예외처리)</b></summary>

| 에러 코드 | HTTP | 설명 |
|----------|------|------|
| `INVALID_REQUEST` | 400 | file_url과 text 모두 없음 |
| `PARSE_ERROR` | 500 | 일정 정보 파싱 실패 |
| `OCR_ERROR` | 500 | OCR 처리 실패 |

</details>

---

## 9. 게시판 첨부파일 마스킹

> **사용처:** 게시판에서 **게시글 작성 시 첨부파일 업로드** 시 이름, 전화번호, 이메일 등 개인정보 자동 마스킹

<details>
<summary><b>9.1 API | Endpoint</b></summary>

| 항목 | 내용 |
|------|------|
| **Endpoint** | `POST /ai/masking/draft` |
| **용도** | 게시글 작성 시 첨부파일에서 개인정보 자동 감지 및 1차 마스킹 |
| **처리방식** | **비동기** (VLM 처리 시간 소요) |

</details>

<details>
<summary><b>9.2 시퀀스 다이어그램</b></summary>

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

</details>

<details>
<summary><b>9.3 Request</b></summary>

```json
{
  "file_url": "https://s3.../document.png",
  "file_type": "image"
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `file_url` | string | ✅ | S3 파일 URL |
| `file_type` | string | ✅ | `image`, `pdf` |

</details>

<details>
<summary><b>9.4 Response (200)</b></summary>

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
      { "type": "name", "coordinates": [100, 50, 200, 80], "confidence": 0.95 },
      { "type": "phone", "coordinates": [100, 100, 250, 130], "confidence": 0.92 },
      { "type": "email", "coordinates": [100, 150, 300, 180], "confidence": 0.98 }
    ]
  }
}
```

</details>

<details>
<summary><b>9.5 필드 설명</b></summary>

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
<summary><b>9.6 에러 코드 (예외처리)</b></summary>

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

## 비동기 처리 폴링 엔드포인트

<details>
<summary><b>GET /ai/task/{task_id}</b></summary>

| 항목 | 내용 |
|------|------|
| **Endpoint** | `GET /ai/task/{task_id}` |
| **용도** | 비동기 처리 작업의 상태 조회 및 결과 확인 |
| **처리방식** | **동기** - 즉시 응답 |

**Path Parameters:**
- `task_id` (string, required): 작업 ID

**Response (처리 중):**
```json
{
  "task_id": "task_abc123",
  "status": "processing",
  "progress": 65,
  "message": "OCR 처리 중..."
}
```

**Response (완료):**
```json
{
  "task_id": "task_abc123",
  "status": "completed",
  "result": { ... }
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

| 데이터 | 누가 저장? | 어디에? |
|--------|----------|---------|
| 파일 임베딩 | **AI** | VectorDB |
| 분석 결과 JSON | **Backend** (AI 응답 받아서) | MongoDB |
| 채팅 메시지 | **Backend** (AI 응답 받아서) | MongoDB |
| 면접 Q&A | **AI** (매 답변마다 개별 저장) | MongoDB |
| 면접 결과 임베딩 | **AI** (리포트 생성 후) | VectorDB |
| 게시판 마스킹 파일 | **Backend** (AI 응답 받아서) | S3 |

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
[면접 모드 시작] → session_id 생성
          ↓
"현재 면접 모드입니다" 메시지 출력
          ↓
[인성/기술 선택]
          ↓
POST /ai/interview/question (첫 질문)
          ↓
[사용자 답변] → POST /ai/interview/save (Q&A 저장)
          ↓
POST /ai/interview/question (꼬리질문)
          ↓
... 반복 (최대 5개) ...
          ↓
[면접 종료]
          ↓
POST /ai/interview/report (리포트 생성)
          ↓
[일반 대화 모드로 복귀]
```

</details>
