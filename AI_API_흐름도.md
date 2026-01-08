# AI 서비스 API 흐름도

서비스 시나리오 기반 시퀀스 다이어그램
**AI Server API 7개 기준으로 재구성**

---

## 📚 목차

- [1. 대화창 생성](#1-대화창-생성)
- [2. 이력서/포트폴리오 입력](#2-이력서포트폴리오-입력)
- [3. 채용공고 입력](#3-채용공고-입력)
- [4. 분석 + 매칭도](#4-분석--매칭도)
- [5. 모의면접](#5-모의면접)
- [6. 일반 대화 + 에이전트](#6-일반-대화--에이전트)
- [7. 캘린더 일정 파싱 (모달)](#7-캘린더-일정-파싱-모달)
- [8. 게시판 첨부파일 마스킹](#8-게시판-첨부파일-마스킹)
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

## 2. 이력서/포트폴리오 입력

**사용 AI API:**
- `POST /ai/ocr/extract` - OCR 텍스트 추출 + 임베딩 저장 (비동기, 내부에서 임베딩까지 처리)

> 💡 **변경:** AI Server가 OCR 후 내부에서 직접 임베딩까지 처리 (Backend 재호출 불필요)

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
    
    alt 파일/이미지인 경우
        Backend->>AIServer: 4. POST /ai/ocr/extract
        Note over AIServer: type: "resume" 또는 "portfolio"<br/>user_id, document_id 포함
        Note over AIServer: 비동기 처리<br/>task_id 즉시 반환
        AIServer-->>Backend: 5. task_id 반환
        
        rect rgb(240, 248, 255)
            Note over AIServer,VectorDB: [AI Server 내부 처리]
            AIServer->>AIServer: 6. OCR 텍스트 추출
            AIServer->>AIServer: 7. 텍스트 청킹
            AIServer->>VectorDB: 8. 임베딩 생성 + 저장
            VectorDB-->>AIServer: 9. 저장 완료
        end
        
        loop 폴링
            Backend->>AIServer: GET /ai/task/{task_id}
            AIServer-->>Backend: status: processing / completed
        end
        
        AIServer-->>Backend: 10. 완료 (extracted_text + vector_id)
    end
    
    Backend->>Backend: 11. PostgreSQL에 메타데이터 저장
    Backend-->>Web: 12. 저장 완료 응답
    Web-->>User: 13. 완료 메시지
```


---

## 3. 채용공고 입력

**사용 AI API:**
- `POST /ai/ocr/extract` - OCR 텍스트 추출 + 임베딩 저장 (비동기, 내부에서 임베딩까지 처리)

> 💡 **변경:** AI Server가 OCR 후 내부에서 직접 임베딩까지 처리 (Backend 재호출 불필요)

```mermaid
sequenceDiagram
    participant User
    participant Web
    participant Backend
    participant AIServer
    participant VectorDB

    User->>Web: 1. 채용공고 입력 (파일/이미지/텍스트)
    Web->>Backend: 2. 채용공고 업로드 요청
    Backend->>Backend: 3. S3에 파일 저장 (파일인 경우)
    
    alt 파일/이미지인 경우
        Backend->>AIServer: 4. POST /ai/ocr/extract
        Note over AIServer: type: "job_posting"<br/>user_id, posting_id 포함
        Note over AIServer: 비동기 처리<br/>task_id 즉시 반환
        AIServer-->>Backend: 5. task_id 반환
        
        rect rgb(240, 248, 255)
            Note over AIServer,VectorDB: [AI Server 내부 처리]
            AIServer->>AIServer: 6. OCR 텍스트 추출
            AIServer->>AIServer: 7. 텍스트 청킹
            AIServer->>VectorDB: 8. 임베딩 생성 + 저장 (job_postings)
            VectorDB-->>AIServer: 9. 저장 완료
        end
        
        loop 폴링
            Backend->>AIServer: GET /ai/task/{task_id}
            AIServer-->>Backend: status: processing / completed
        end
        
        AIServer-->>Backend: 10. 완료 (extracted_text + vector_id)
    else 텍스트 직접 입력인 경우
        Backend->>AIServer: 4. POST /ai/file/embed
        Note over AIServer: type: "job_posting"
        AIServer->>VectorDB: 5. 임베딩 저장
        VectorDB-->>AIServer: 6. 저장 완료
        AIServer-->>Backend: 7. 완료 (vector_id)
    end
    
    Backend->>Backend: 11. PostgreSQL에 메타데이터 저장
    Backend-->>Web: 12. 저장 완료 응답
    Web-->>User: 13. 완료 메시지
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
- `POST /ai/interview/question` - 질문/꼬리질문 생성 (동기, DB에서 히스토리 조회)
- `POST /ai/interview/save` - Q&A 개별 저장 (동기, 꼬리질문 맥락 유지)
- `POST /ai/interview/report` - 면접 평가 및 피드백 (스트리밍)

> 💡 **핵심 흐름:**
> - **일반 대화 모드** → **면접 모드 전환** (별도 화면 아님)
> - 면접 모드 시작 시 "현재 면접 모드입니다" 메시지 출력
> - **인성/기술 선택 버튼** + **면접 종료하기 버튼** 표시
> - 꼬리 질문 포함 **최대 5개 질문** → 5개 채우면 자동 종료

```mermaid
sequenceDiagram
    participant User
    participant Web
    participant Backend
    participant AIServer
    participant VectorDB
    participant LLM
    participant DB

    Note over User,DB: [일반 대화 중]
    
    User->>Web: 1. 면접 모드 시작 요청
    Web->>Backend: 2. 면접 세션 생성 요청
    Backend->>DB: 3. session_id 생성 및 저장
    Backend-->>Web: 4. session_id 반환
    Web-->>User: 5. "현재 면접 모드입니다" 메시지 출력
    Web->>Web: 6. 인성/기술 선택 버튼 + 면접 종료하기 버튼 표시

    Note over User,DB: [면접 유형 선택 및 첫 질문]
    
    User->>Web: 7. 인성/기술 면접 버튼 클릭
    Web->>Backend: 8. 첫 질문 요청 (session_id, interview_type)
    Backend->>AIServer: 9. POST /ai/interview/question
    AIServer->>VectorDB: 10. 이력서/포트폴리오 검색 (RAG)
    VectorDB-->>AIServer: 11. 관련 컨텍스트 반환
    AIServer->>VectorDB: 12. 이전 면접 피드백 검색
    VectorDB-->>AIServer: 13. 약점 패턴 반환
    AIServer->>LLM: 14. 질문 생성 프롬프트 (컨텍스트 포함)
    LLM-->>AIServer: 15. 질문 반환
    AIServer-->>Backend: 16. 질문 응답 (question_id 포함)
    Backend-->>Web: 17. 질문 전달
    Web-->>User: 18. 첫 질문 출력

    Note over User,DB: [Q&A 반복 (꼬리질문 포함 최대 5개)]
    
    loop 질문 수 < 5
        User->>Web: 19. 답변 입력
        
        Web->>Backend: 20. Q&A 저장 요청
        Backend->>AIServer: 21. POST /ai/interview/save
        AIServer->>DB: 22. Q&A DB 저장
        DB-->>AIServer: 23. 저장 완료 (qa_id)
        AIServer-->>Backend: 24. 저장 응답
        Backend-->>Web: 25. 저장 확인
        
        alt 질문 수 < 5
            Web->>Backend: 26. 꼬리질문 요청 (session_id)
            Backend->>AIServer: 27. POST /ai/interview/question
            AIServer->>DB: 28. 히스토리 조회
            DB-->>AIServer: 29. 이전 Q&A 반환
            AIServer->>VectorDB: 30. 관련 컨텍스트 검색 (RAG)
            VectorDB-->>AIServer: 31. 검색 결과 반환
            AIServer->>LLM: 32. 꼬리질문 생성 (히스토리 + 컨텍스트)
            LLM-->>AIServer: 33. 꼬리질문 반환
            AIServer-->>Backend: 34. 질문 응답
            Backend-->>Web: 35. 꼬리질문 전달
            Web-->>User: 36. 꼬리질문 출력
        end
    end

    Note over User,DB: [면접 종료 + 리포트]
    
    alt 5개 완료
        Web->>Web: 37a. 자동 종료
    else 면접 종료하기 버튼 클릭
        User->>Web: 37b. 면접 종료하기 버튼 클릭
    end
    
    Web-->>User: 38. "면접 모드가 종료되었습니다" 메시지 출력
    
    Web->>Backend: 39. 리포트 요청 (session_id)
    Backend->>AIServer: 40. POST /ai/interview/report
    AIServer->>DB: 41. session_id로 Q&A 조회
    DB-->>AIServer: 42. 전체 Q&A 반환
    AIServer->>VectorDB: 43. 유사 면접 결과/피드백 검색
    VectorDB-->>AIServer: 44. 참조 데이터 반환
    AIServer->>LLM: 45. 리포트 생성 프롬프트 (참조 포함)
    LLM-->>AIServer: 46. 리포트 결과 (스트리밍)
    AIServer-->>Backend: 47. 리포트 반환
    Backend->>DB: 48. 세션 상태 업데이트 (completed)
    AIServer->>VectorDB: 49. 면접 결과 임베딩 저장
    Backend-->>Web: 50. 리포트 응답 (스트리밍)
    Web-->>User: 51. 리포트 출력
    Web->>Web: 52. 일반 대화 모드로 복귀
```

### 흐름 요약

```
[일반 대화 중]
      ↓
[면접 모드 시작] → session_id 생성
      ↓
"현재 면접 모드입니다" 메시지 출력
      ↓
┌──────────────────────────┐
│ [인성 면접] [기술 면접] │  ← 선택 버튼
│      [면접 종료하기]      │  ← 종료 버튼
└──────────────────────────┘
      ↓
[인성/기술 선택] → 첫 질문 생성
      ↓
[답변 입력] → Q&A 저장 → 꼬리질문 생성
      ↓
... 반복 (최대 5개) ...
      ↓
┌─ 5개 완료 ────┐  ┌─ 면접 종료하기 버튼 ─┐
│  자동 종료     │  │     직접 종료       │
└──────┬───────┘  └────────┬─────────┘
       └────────┬────────┘
                ↓
"면접 모드가 종료되었습니다" 메시지 출력
                ↓
[리포트 생성 및 출력]
                ↓
[일반 대화 모드로 복귀]
```

### 요청/응답 예시

**질문 생성 요청:**
```json
{
  "session_id": "session_abc123",
  "interview_type": "technical",
  "resume_text": "이력서...",
  "posting_text": "채용공고..."
}
```

**Q&A 저장 요청:**
```json
{
  "session_id": "session_abc123",
  "question_id": "q_001",
  "question": "React의 Virtual DOM이 뭘가요?",
  "answer": "실제 DOM과 비교해서...",
  "is_followup": false,
  "question_number": 1
}
```

**리포트 생성 요청 (면접 종료 시):**
```json
{
  "session_id": "session_abc123",
  "interview_type": "technical",
  "resume_text": "이력서...",
  "posting_text": "채용공고...",
  "ended_by": "auto"  // "auto": 5개 완료, "manual": 직접 종료
}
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

## 8. 게시판 첨부파일 마스킹

**사용 AI API:**
- `POST /ai/masking/draft` - 1차 개인정보 마스킹 (비동기)

> 📌 게시글 작성 시 첨부파일 업로드에서 개인정보 자동 마스킹
> 💡 **사용자 수정은 AI 불필요** - 프론트엔드 편집 후 백엔드에서 처리

```mermaid
sequenceDiagram
    participant User
    participant Web
    participant Backend
    participant AIServer
    participant LLM

    Note over User,LLM: [1단계: 첨부파일 업로드 + AI 마스킹 대기]
    
    User->>Web: 1. 게시글 작성 중 파일 첨부 (이미지/PDF)
    Web->>Web: 2. 마스킹 대기 모달 표시
    Note over Web: "잠시만 기다려주세요"<br/>로딩 스피너
    Web->>Backend: 3. 마스킹 요청
    
    Backend->>AIServer: 4. POST /ai/masking/draft
    Note over AIServer: 비동기 처리<br/>task_id 즉시 반환
    AIServer-->>Backend: 5. task_id 반환
    
    loop 폴링
        Backend->>AIServer: GET /ai/task/{task_id}
        AIServer-->>Backend: status: processing / completed
    end
    
    AIServer->>LLM: 6. VLM으로 개인정보 좌표 추출
    LLM-->>AIServer: 7. 마스킹 영역 좌표 반환
    AIServer-->>Backend: 8. 1차 마스킹 결과 반환
    
    alt 성공
        Backend-->>Web: 9a. 마스킹된 썸네일 + 좌표 정보 반환
        Web->>Web: 10a. 대기 모달 자동 닫힘
        Web-->>User: 11a. 첨부 파일 카드에 썸네일 표시
    else 실패
        Backend-->>Web: 9b. 에러 반환
        Web->>Web: 10b. 대기 모달 자동 닫힘
        Web-->>User: 11b. 에러 토스트 표시
    end

    Note over User,Backend: [2단계: 사용자 직접 편집 (선택적) - AI 불필요]
    
    User->>Web: 12. 편집(연필) 버튼 클릭
    Web-->>User: 13. 캔버스 편집 모달 열기
    User->>Web: 14. 마스킹 영역 직접 추가/제거
    User->>Web: 15. 확인 버튼 클릭
    
    Web->>Backend: 16. 수정된 마스킹 영역 좌표 전송
    Note over Backend: 좌표 기반 블러 처리<br/>AI 호출 없음!
    Backend->>Backend: 17. 최종 마스킹 이미지 생성
    Backend-->>Web: 18. 업데이트 완료
    Web-->>User: 19. 첨부 파일 카드 업데이트

    Note over User,Backend: [3단계: 게시글 등록]
    
    User->>Web: 20. 게시글 등록 버튼 클릭
    Web->>Backend: 21. 게시글 + 마스킹된 파일 등록 요청
    Backend->>Backend: 22. S3에 마스킹된 파일 저장
    Backend->>Backend: 23. DB에 게시글 저장
    Backend-->>Web: 24. 등록 완료
    Web-->>User: 25. 완료 메시지
```


---

## 📋 API Endpoint 요약

### AI Server API (FastAPI) - 총 9개

| # | Endpoint | Method | 설명 | 처리방식 |
|---|----------|--------|------|----------|
| 1 | `/ai/ocr/extract` | POST | OCR 텍스트 추출 + 임베딩 저장 (내부 처리) | 🔄 비동기 |
| 2 | `/ai/file/embed` | POST | 텍스트 직접 입력 시 임베딩 저장 (type: resume/portfolio/job_posting) | ⚡ 동기 |
| 3 | `/ai/analyze` | POST | 분석 + 매칭도 (통합) | 📡 스트리밍 |
| 4 | `/ai/interview/question` | POST | 면접 질문/꼬리질문 생성 (DB 히스토리 기반) | ⚡ 동기 |
| 5 | `/ai/interview/save` | POST | 면접 Q&A 개별 저장 (꼬리질문 맥락 유지) | ⚡ 동기 |
| 6 | `/ai/interview/report` | POST | 면접 평가 및 피드백 | 📡 스트리밍 |
| 7 | `/ai/chat` | POST | 대화 처리 (RAG + 에이전트) | 📡 스트리밍 |
| 8 | `/ai/calendar/parse` | POST | 캘린더 일정 파싱 (모달용) | ⚡ 동기 |
| 9 | `/ai/masking/draft` | POST | 게시판 첨부파일 1차 마스킹 | 🔄 비동기 |

> 📌 **OCR 변경:** `/ai/ocr/extract`가 내부에서 임베딩까지 처리 (Backend 재호출 불필요)
> 
> 📌 **마스킹 수정**: 사용자가 프론트엔드에서 직접 수정 후 백엔드에서 처리 (AI 불필요)
> 
> 📌 **모의 면접 변경점**: 꼬리 질문 맥락 파악을 위해 매 문답마다 개별 저장 (`/ai/interview/save`)

### Backend API (Spring Boot)

| Endpoint | Method | 설명 | 호출하는 AI API |
|----------|--------|------|----------------|
| `/api/chat/rooms` | POST | 대화창 생성 | 없음 |
| `/api/resume/upload` | POST | 이력서 업로드 (파일) | 1 (내부에서 임베딩) |
| `/api/resume/upload` | POST | 이력서 업로드 (텍스트) | 2 |
| `/api/job-posting/upload` | POST | 채용공고 업로드 (파일) | 1 (내부에서 임베딩) |
| `/api/job-posting/upload` | POST | 채용공고 업로드 (텍스트) | 2 |
| `/api/analyze` | POST | 분석 요청 | 3 |
| `/api/interview/session` | POST | 면접 세션 생성 | 없음 |
| `/api/interview/question` | POST | 면접 질문/꼬리질문 요청 | 4 |
| `/api/interview/save` | POST | 면접 Q&A 저장 | 5 |
| `/api/interview/report` | POST | 면접 평가 및 피드백 요청 | 6 |
| `/api/chat/message` | POST | 대화/에이전트 | 7 |
| `/api/calendar/parse` | POST | 일정 파싱 | 8 |
| `/api/calendar/register` | POST | 일정 등록 | 없음 (Google Calendar 직접) |
| `/api/board/upload` | POST | 게시판 첨부파일 1차 마스킹 | 9 |
| `/api/board/masking/apply` | POST | 마스킹 수정 적용 | 없음 (Backend 직접 처리) |
| `/api/board/post` | POST | 게시글 등록 | 없음 |

### API 통합 내역

> 📌 기존 API 통합 + 마스킹 단순화 + 면접 개별 저장 추가 + **OCR 내부 임베딩**

| 기존 API | 변경된 API |
|----------|-----------|
| `/ai/ocr/extract` → `/ai/file/embed` (2단계) | `/ai/ocr/extract` (1단계, 내부에서 임베딩) |
| `/ai/resume/embed` + `/ai/job-posting/embed` | `/ai/file/embed` (type으로 구분, 텍스트 입력용) |
| `/ai/analyze` + `/ai/matching` | `/ai/analyze` |
| `/ai/interview/generate` + `/evaluate` + `/report` | `/ai/interview/question` + `/ai/interview/save` + `/ai/interview/report` |
| `/ai/calendar/extract` | `/ai/calendar/parse` |
| `/ai/resume/process` (마스킹) | `/ai/masking/draft` (1차만, 수정은 Backend) |

