# AI 서비스 API 흐름도

서비스 시나리오 기반 시퀀스 다이어그램
**AI Server API 7개 기준으로 재구성**

---

## 📚 목차

- [1. 대화창 생성](#1-대화창-생성)
- [2. 이력서/포트폴리오 입력 + 마스킹](#2-이력서포트폴리오-입력--마스킹)
- [3. 채용공고 입력](#3-채용공고-입력)
- [4. 분석 + 매칭도](#4-분석--매칭도)
- [5. 모의면접](#5-모의면접)
- [6. 일반 대화 + 에이전트](#6-일반-대화--에이전트)
- [7. 캘린더 일정 파싱 (모달)](#7-캘린더-일정-파싱-모달)
- [📋 API Endpoint 요약](#-api-endpoint-요약)

---

## 1. 대화창 생성

**Backend Endpoint:** `POST /api/chat/rooms`

> ⚡ AI Server 호출 없음 (Backend만 처리)

```mermaid
sequenceDiagram
    participant User
    participant Web
    participant Backend

    User->>Web: 1. 챗봇 버튼 클릭
    Web->>Backend: 2. 대화창 생성 요청
    Backend->>Backend: 3. 대화창 생성 (PostgreSQL)
    Backend-->>Web: 4. room_id 반환
    Web-->>User: 5. 대화창 출력
```

---

## 2. 이력서/포트폴리오 입력 + 마스킹

**사용 AI API:**
- `POST /ai/ocr/extract` - OCR 텍스트 추출 (비동기)
- `POST /ai/resume/process` - 마스킹 처리 (비동기)
- `POST /ai/file/embed` - 임베딩 저장 (동기)

```mermaid
sequenceDiagram
    participant User
    participant Web
    participant Backend
    participant AIServer
    participant VectorDB

    User->>Web: 1. 이력서/포트폴리오 파일 첨부
    Web->>Backend: 2. 업로드 요청
    Backend->>Backend: 3. S3에 파일 저장
    
    Backend->>AIServer: 4. POST /ai/resume/process
    Note over AIServer: 비동기 처리<br/>task_id 즉시 반환
    AIServer-->>Backend: 5. task_id 반환
    
    loop 폴링
        Backend->>AIServer: GET /ai/task/{task_id}
        AIServer-->>Backend: status: processing / completed
    end
    
    AIServer-->>Backend: 6. 마스킹 결과 반환
    Backend-->>Web: 7. 마스킹 미리보기
    Web-->>User: 8. 마스킹 결과 확인

    User->>Web: 9. 확인 버튼 클릭
    Backend->>AIServer: 10. POST /ai/file/embed
    Note over AIServer: type: "resume" 또는 "portfolio"
    AIServer->>VectorDB: 11. 임베딩 저장
    VectorDB-->>AIServer: 12. 저장 완료
    AIServer-->>Backend: 13. 완료
    Backend-->>Web: 14. 저장 완료 응답
    Web-->>User: 15. 완료 메시지
```

---

## 3. 채용공고 입력

**사용 AI API:**
- `POST /ai/ocr/extract` - OCR 텍스트 추출 (비동기, 파일인 경우)
- `POST /ai/file/embed` - 임베딩 저장 (동기)

```mermaid
sequenceDiagram
    participant User
    participant Web
    participant Backend
    participant AIServer
    participant VectorDB

    User->>Web: 1. 채용공고 입력 (파일/이미지/텍스트)
    Web->>Backend: 2. 채용공고 업로드 요청
    
    alt 파일/이미지인 경우
        Backend->>AIServer: 3. POST /ai/ocr/extract
        AIServer-->>Backend: 4. 추출된 텍스트 반환
    end
    
    Backend->>AIServer: 5. POST /ai/file/embed
    Note over AIServer: type: "job_posting"
    AIServer->>VectorDB: 6. 임베딩 저장 (job_postings collection)
    VectorDB-->>AIServer: 7. 저장 완료
    AIServer-->>Backend: 8. 완료
    Backend-->>Web: 9. 저장 완료 응답
    Web-->>User: 10. 완료 메시지
```

---

## 4. 분석 + 매칭도

**사용 AI API:**
- `POST /ai/analyze` - 분석 + 매칭도 통합 (스트리밍)

> 💡 기존 `/ai/analyze` + `/ai/matching` 통합

```mermaid
sequenceDiagram
    participant User
    participant Web
    participant Backend
    participant AIServer
    participant VectorDB
    participant LLM

    User->>Web: 1. 분석 요청
    Web->>Backend: 2. 분석 요청 (resume_id, posting_id)
    
    Backend->>AIServer: 3. POST /ai/analyze (스트리밍)
    AIServer->>VectorDB: 4. 유사 이력서/피드백 검색 (RAG)
    VectorDB-->>AIServer: 5. 검색 결과 반환
    
    AIServer->>LLM: 6. 분석 + 매칭도 프롬프트
    Note over LLM: 이력서 분석 (강점/약점)<br/>채용공고 파싱<br/>매칭도 분석 (점수/등급/스킬)
    LLM-->>AIServer: 7. 분석 + 매칭 결과 (스트리밍)
    
    AIServer-->>Backend: 8. 결과 반환 (SSE)
    Backend->>Backend: 9. MongoDB에 결과 저장
    Backend-->>Web: 10. 분석 결과 응답 (스트리밍)
    Web-->>User: 11. 실시간 결과 출력
```

**Response 구조:**
```json
{
  "resume_analysis": { "strengths": [...], "weaknesses": [...] },
  "posting_analysis": { "company": "...", "required_skills": [...] },
  "matching": { "score": 85, "grade": "A", "matched_skills": [...] }
}
```

---

## 5. 모의면접

**사용 AI API:**
- `POST /ai/interview` - 질문 생성 + 답변 평가 + 리포트 통합 (스트리밍)

> 💡 기존 `/ai/interview/generate` + `/evaluate` + `/report` 통합
> 2단계 호출: (1) 질문 생성 (2) 평가 + 리포트

```mermaid
sequenceDiagram
    participant User
    participant Web
    participant Backend
    participant AIServer
    participant VectorDB
    participant LLM

    Note over User,LLM: [1단계: 질문 생성]
    
    User->>Web: 1. 면접 시작 (유형/난이도/질문수)
    Web->>Backend: 2. 면접 시작 요청
    
    Backend->>AIServer: 3. POST /ai/interview (answers 없이)
    AIServer->>VectorDB: 4. 이전 면접 Q&A 검색
    VectorDB-->>AIServer: 5. 과거 약점 영역 반환
    AIServer->>LLM: 6. 질문 생성 프롬프트
    LLM-->>AIServer: 7. 질문 목록
    AIServer-->>Backend: 8. 질문 반환
    Backend-->>Web: 9. 질문 목록 응답
    Web-->>User: 10. 첫 질문 출력

    Note over User,LLM: [사용자 답변 입력 - N회 반복]
    
    User->>Web: 11. 답변 입력
    Web->>Backend: 12. 답변 저장 (Backend에서 관리)
    
    Note over User,LLM: [2단계: 평가 + 리포트]
    
    User->>Web: 13. 면접 종료 요청
    Web->>Backend: 14. 평가 요청
    
    Backend->>AIServer: 15. POST /ai/interview (answers 포함)
    AIServer->>LLM: 16. 답변 평가 + 리포트 프롬프트
    LLM-->>AIServer: 17. 평가 + 리포트 결과
    AIServer-->>Backend: 18. 결과 반환 (스트리밍)
    Backend->>Backend: 19. MongoDB에 결과 저장
    Backend-->>Web: 20. 리포트 응답
    Web-->>User: 21. 리포트 출력
```

---

## 6. 일반 대화 + 에이전트

**사용 AI API:**
- `POST /ai/chat` - RAG 대화 + 에이전트 Tool Calling (스트리밍)

> 📌 캘린더 Tool 실행은 **Backend가 처리** (AI는 결정만)

```mermaid
sequenceDiagram
    participant User
    participant Web
    participant Backend
    participant AIServer
    participant VectorDB
    participant LLM
    participant GoogleCalendar

    User->>Web: 1. "이번 주 일정 알려줘"
    Web->>Backend: 2. 메시지 전송
    
    Backend->>AIServer: 3. POST /ai/chat
    AIServer->>VectorDB: 4. 관련 컨텍스트 검색 (RAG)
    VectorDB-->>AIServer: 5. 검색 결과
    AIServer->>LLM: 6. 프롬프트 + Tool 정의
    LLM-->>AIServer: 7. Tool 호출 결정
    
    AIServer-->>Backend: 8. tool_used 응답
    Note over Backend: { "tool": "get_schedule",<br/>"params": { "start_date": "..." } }
    
    Backend->>GoogleCalendar: 9. 캘린더 API 호출
    GoogleCalendar-->>Backend: 10. 일정 데이터
    
    Backend->>AIServer: 11. POST /ai/chat (tool_result 포함)
    AIServer->>LLM: 12. Tool 결과로 응답 생성
    LLM-->>AIServer: 13. "이번 주 일정이에요!"
    AIServer-->>Backend: 14. 응답 반환
    Backend-->>Web: 15. 응답 (스트리밍)
    Web-->>User: 16. 응답 출력
```

### 에이전트 Tool 목록

| Tool | 설명 | 실행 주체 |
|------|-----|----------|
| `get_schedule` | 일정 조회 | Backend → Google Calendar |
| `add_schedule` | 일정 추가 | Backend → Google Calendar + MongoDB |
| `update_schedule` | 일정 수정 | Backend → Google Calendar |
| `delete_schedule` | 일정 삭제 | Backend → Google Calendar |

> ⚠️ AI는 Tool 호출을 **결정**만 하고, **실행은 Backend**가 함

---

## 7. 캘린더 일정 파싱 (모달)

**사용 AI API:**
- `POST /ai/calendar/parse` - 일정 정보 추출 (동기)

> 📌 챗봇이 아닌 **캘린더 모달**에서 파일 분석 시 사용

```mermaid
sequenceDiagram
    participant User
    participant Web
    participant Backend
    participant AIServer
    participant LLM
    participant GoogleCalendar

    User->>Web: 1. 캘린더 → 일정 추가 클릭
    User->>Web: 2. 채용공고 파일/텍스트 첨부
    Web->>Backend: 3. 일정 파싱 요청
    
    Backend->>AIServer: 4. POST /ai/calendar/parse
    
    alt 파일인 경우
        AIServer->>AIServer: 5. OCR 처리
    end
    
    AIServer->>LLM: 6. 일정 추출 프롬프트
    LLM-->>AIServer: 7. 추출된 일정 JSON
    AIServer-->>Backend: 8. 일정 정보 반환
    Backend-->>Web: 9. 일정 미리보기
    Web-->>User: 10. 폼에 자동 채워넣기

    User->>Web: 11. 확인/수정 후 저장
    Web->>Backend: 12. 일정 등록 요청
    Backend->>GoogleCalendar: 13. 이벤트 생성
    GoogleCalendar-->>Backend: 14. event_id 반환
    Backend->>Backend: 15. MongoDB에 메타데이터 저장
    Backend-->>Web: 16. 등록 완료
    Web-->>User: 17. 완료 메시지
```

---

## 📋 API Endpoint 요약

### AI Server API (FastAPI) - 총 7개

| # | Endpoint | Method | 설명 | 처리방식 |
|---|----------|--------|------|----------|
| 1 | `/ai/ocr/extract` | POST | OCR/VLM 텍스트 추출 | 🔄 비동기 |
| 2 | `/ai/resume/process` | POST | 이력서/포트폴리오 OCR + 마스킹 | 🔄 비동기 |
| 3 | `/ai/file/embed` | POST | 파일 임베딩 저장 (type: resume/portfolio/job_posting) | ⚡ 동기 |
| 4 | `/ai/analyze` | POST | 분석 + 매칭도 (통합) | 📡 스트리밍 |
| 5 | `/ai/interview` | POST | 면접 질문/평가/리포트 (통합, 2단계) | 📡 스트리밍 |
| 6 | `/ai/chat` | POST | 대화 처리 (RAG + 에이전트) | 📡 스트리밍 |
| 7 | `/ai/calendar/parse` | POST | 캘린더 일정 파싱 (모달용) | ⚡ 동기 |

### Backend API (Spring Boot)

| Endpoint | Method | 설명 | 호출하는 AI API |
|----------|--------|------|----------------|
| `/api/chat/rooms` | POST | 대화창 생성 | 없음 |
| `/api/resume/upload` | POST | 이력서 업로드 | 1, 2, 3 |
| `/api/job-posting/upload` | POST | 채용공고 업로드 | 1, 3 |
| `/api/analyze` | POST | 분석 요청 | 4 |
| `/api/interview` | POST | 면접 요청 | 5 |
| `/api/chat/message` | POST | 대화/에이전트 | 6 |
| `/api/calendar/parse` | POST | 일정 파싱 | 7 |
| `/api/calendar/register` | POST | 일정 등록 | 없음 (Google Calendar 직접) |

### API 통합 내역

> 📌 기존 11개 → 7개로 통합

| 기존 API | 통합된 API |
|----------|-----------|
| `/ai/resume/embed` + `/ai/job-posting/embed` | `/ai/file/embed` (type으로 구분) |
| `/ai/analyze` + `/ai/matching` | `/ai/analyze` |
| `/ai/interview/generate` + `/evaluate` + `/report` | `/ai/interview` |
| `/ai/calendar/extract` | `/ai/calendar/parse` |
