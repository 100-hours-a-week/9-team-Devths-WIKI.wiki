# 서비스 아키텍처 모듈화

> AI 서비스의 모듈화된 아키텍처 설계 문서

---

## 📚 목차

- [1. 전체 아키텍처 개요](#1-전체-아키텍처-개요)
- [2. 계층 구조](#2-계층-구조)
- [3. 모듈 상세](#3-모듈-상세)
- [4. 통신 방식](#4-통신-방식)
- [5. 데이터 흐름](#5-데이터-흐름)
- [6. 확장성 고려사항](#6-확장성-고려사항)

---

## 1. 전체 아키텍처 개요

### 시스템 구성도

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Frontend (Web)                                  │
│                          Next.js / React                                     │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Backend (Spring Boot)                              │
│   ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐          │
│   │  Auth API   │ │ Resume API  │ │ Interview   │ │ Calendar    │          │
│   │             │ │             │ │ API         │ │ API         │          │
│   └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘          │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           AI Server (FastAPI)                                │
│   ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐          │
│   │  OCR/VLM    │ │  Embedding  │ │  Analysis   │ │  Interview  │          │
│   │  Module     │ │  Module     │ │  Module     │ │  Module     │          │
│   └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘          │
│   ┌─────────────┐ ┌─────────────┐ ┌─────────────┐                          │
│   │  Chat/Agent │ │  Calendar   │ │  Masking    │                          │
│   │  Module     │ │  Module     │ │  Module     │                          │
│   └─────────────┘ └─────────────┘ └─────────────┘                          │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        ▼                           ▼                           ▼
 ┌───────────┐   ┌───────────┐   ┌───────────┐   ┌───────────┐
 │ VectorDB  │   │   Redis   │   │   LLM     │   │  Storage  │
 │(ChromaDB) │   │ (Context) │   │ (Gemini)  │   │   (S3)    │
 └───────────┘   └───────────┘   └───────────┘   └───────────┘
```

### 데이터 저장소 역할 분담

| 저장소 | 용도 | 담당 |
|--------|------|------|
| **PostgreSQL** | 사용자 정보, 채팅방 메타데이터, 면접 세션 | Backend |
| **MongoDB** | 분석 결과, 채팅 메시지 영구 저장 | Backend |
| **ChromaDB** | 임베딩 벡터 저장 (VectorDB) | AI Server |
| **Redis** | 실시간 대화 컨텍스트, LLM 응답 캐시, 비동기 Task 상태 | AI Server, Backend |
| **S3** | 원본 파일, 마스킹된 이미지 | Backend |

### 설계 원칙

| 원칙 | 설명 |
|------|------|
| **Decoupling** | Backend와 AI Server 분리로 독립적 배포 가능 |
| **Single Responsibility** | 각 모듈은 하나의 책임만 담당 |
| **Scalability** | 모듈별 독립적 스케일링 가능 |
| **Fault Isolation** | 장애 격리로 시스템 전체 영향 최소화 |

---

## 2. 계층 구조

### 2.1. 전체 시스템 계층 (요약)

| 계층 | 기술 스택 | 역할 |
|------|----------|------|
| **Presentation** | Next.js / React | 사용자 인터페이스 |
| **Application** | Spring Boot | 비즈니스 로직, API Gateway |
| **AI Service** | FastAPI (Python) | AI 모델 추론, RAG, 에이전트 |
| **Data** | MongoDB, ChromaDB, S3 | 데이터 저장소 |

### 2.2. AI Service Layer 상세

```
AI Server (FastAPI)
├── Langchain Core
│   ├── LLM 호출 래퍼
│   ├── Prompt Template 관리
│   ├── Output Parser
│   └── VectorDB 연동
│
├── Langgraph Workflows
│   ├── 면접 워크플로우
│   └── 에이전트 워크플로우
│
└── Modules (9개 API)
    ├── OCR/VLM Module
    ├── Embedding Module
    ├── Analysis Module
    ├── Interview Question Module
    ├── Interview Save Module
    ├── Interview Report Module
    ├── Chat/Agent Module
    ├── Calendar Parse Module
    └── Masking Module
```

### 2.3. LangChain / LangGraph 사용 패턴

> 💡 **LangChain** = 기본 프레임워크 (모든 API에서 사용)
> 
> 💡 **LangGraph** = 확장 라이브러리 (복잡한 워크플로우에만 사용)

| API | LangChain | LangGraph | 이유 |
|-----|:---------:|:---------:|------|
| `/ai/ocr/extract` | ✅ | ❌ | 단순 VLM 호출 |
| `/ai/file/embed` | ✅ | ❌ | 단순 임베딩 |
| `/ai/analyze` | ✅ | ❌ | RAG Chain |
| `/ai/interview/*` | ✅ | ✅ | 상태 기반 워크플로우 (질문→답변→평가 반복) |
| `/ai/chat` | ✅ | ✅ | 에이전트 (Tool Calling, 상태 관리) |
| `/ai/calendar/parse` | ✅ | ❌ | 단순 LLM 파싱 |
| `/ai/masking/draft` | ✅ | ❌ | 단순 VLM 호출 |

**LangChain 사용 기능:**
- LLM 호출 래퍼 (`ChatGoogleGenerativeAI`)
- Prompt Template 관리
- RAG Chain (`RetrievalQA`)
- Embedding (`GoogleGenerativeAIEmbeddings`)
- Memory (`RedisChatMessageHistory`)

**LangGraph 사용 기능:**
- 상태 기반 워크플로우 (`StateGraph`)
- 조건부 분기 (`add_conditional_edges`)
- 에이전트 실행 (`create_react_agent`)

---

## 3. 모듈 상세

### 3.1. AI Server 모듈 구조

```
ai_server/
├── app/
│   ├── main.py                    # FastAPI 진입점
│   ├── config/
│   │   ├── settings.py            # 환경 설정
│   │   └── llm_config.py          # LLM 설정
│   │
│   ├── modules/                   # API 모듈 (기능별 분리)
│   │   ├── ocr/
│   │   │   ├── router.py          # /ai/ocr/extract
│   │   │   └── service.py
│   │   ├── embed/
│   │   │   ├── router.py          # /ai/file/embed
│   │   │   └── service.py
│   │   ├── analyze/
│   │   │   ├── router.py          # /ai/analyze
│   │   │   └── service.py
│   │   ├── interview/
│   │   │   ├── router.py          # /ai/interview/*
│   │   │   └── service.py
│   │   ├── chat/
│   │   │   ├── router.py          # /ai/chat
│   │   │   └── service.py
│   │   ├── calendar/
│   │   │   ├── router.py          # /ai/calendar/parse
│   │   │   └── service.py
│   │   └── masking/
│   │       ├── router.py          # /ai/masking/draft
│   │       └── service.py
│   │
│   ├── chains/                    # LangChain Chains
│   │   ├── analyze_chain.py       # 분석 RAG Chain
│   │   ├── interview_chain.py     # 면접 Chain
│   │   └── chat_chain.py          # 채팅 RAG Chain
│   │
│   ├── graphs/                    # LangGraph Workflows
│   │   ├── interview_graph.py     # 면접 워크플로우
│   │   └── agent_graph.py         # 에이전트 워크플로우
│   │
│   ├── prompts/                   # 프롬프트 템플릿
│   │   ├── analyze_prompts.py
│   │   ├── interview_prompts.py
│   │   ├── calendar_prompts.py
│   │   └── masking_prompts.py
│   │
│   ├── tools/                     # 에이전트 Tool 정의
│   │   ├── calendar_tools.py
│   │   └── resume_tools.py
│   │
│   ├── schemas/                   # Pydantic 스키마
│   │   ├── requests.py            # Request 모델
│   │   └── responses.py           # Response 모델
│   │
│   └── utils/                     # 유틸리티
│       ├── ocr_utils.py
│       ├── vectordb_utils.py
│       ├── redis_utils.py         # Redis 연동
│       └── streaming_utils.py     # SSE 스트리밍
│
├── tests/
│   └── ...
│
├── requirements.txt
└── Dockerfile
```

### 3.2. 모듈별 역할

| 모듈 | Endpoint | 역할 | 의존성 |
|------|----------|------|--------|
| **OCR/VLM** | `/ai/ocr/extract` | 이미지/PDF에서 텍스트 추출 | PaddleOCR, Gemini VLM |
| **Embedding** | `/ai/file/embed` | 텍스트 임베딩 후 VectorDB 저장 | Gemini Embedding, ChromaDB |
| **Analysis** | `/ai/analyze` | 이력서/채용공고 분석 + 매칭도 | LLM, RAG Chain |
| **Interview Q** | `/ai/interview/question` | 면접 질문/꼬리질문 생성 | LLM, DB 히스토리 조회 |
| **Interview S** | `/ai/interview/save` | 면접 Q&A 개별 저장 (꼬리질문 맥락 유지) | MongoDB |
| **Interview R** | `/ai/interview/report` | 면접 평가 및 피드백 리포트 | LLM, VectorDB RAG |
| **Chat/Agent** | `/ai/chat` | RAG 대화 + 에이전트 Tool Calling | LLM, RAG, Function Calling |
| **Calendar** | `/ai/calendar/parse` | 채용공고에서 일정 정보 추출 | LLM |
| **Masking** | `/ai/masking/draft` | 이미지 개인정보 좌표 추출 | VLM |

---

## 4. 통신 방식

### 4.1. API 통신 패턴

| 처리방식 | 아이콘 | 사용 API | 구현 방식 |
|---------|-------|----------|----------|
| **동기** | ⚡ | embed, question, save, calendar | 일반 HTTP Response |
| **비동기** | 🔄 | ocr, masking | task_id 반환 → 폴링 |
| **스트리밍** | 📡 | analyze, report, chat | SSE (Server-Sent Events) |

### 4.2. 스트리밍 응답 형식 (SSE)

```
Content-Type: text/event-stream

data: {"type": "chunk", "content": "분석 결과..."}

data: {"type": "chunk", "content": "를 확인했습니다."}

data: {"type": "complete", "data": {전체 JSON 응답}}

```

### 4.3. 비동기 처리 흐름

```
┌─────────┐    ┌─────────┐    ┌─────────┐
│ Backend │───▶│   AI    │───▶│  Task   │
│         │    │ Server  │    │  Queue  │
└─────────┘    └─────────┘    └─────────┘
     │              │              │
     │◀────────────┘              │
     │   task_id 반환              │
     │                             │
     │         폴링                │
     ├────────────────────────────▶│
     │◀────────────────────────────┤
     │      processing / completed │
```

---

## 5. 데이터 흐름

### 5.1. 이력서 업로드 → 분석 흐름

```
[Frontend]  →  [Backend]  →  [AI Server]
     │             │             │
     │  파일 업로드  │             │
     ├────────────▶│             │
     │             │   S3 저장    │
     │             ├────────────▶│
     │             │             │
     │             │  OCR 요청    │
     │             ├────────────▶│
     │             │             │ (비동기)
     │             │◀────────────┤ task_id
     │             │             │
     │             │   폴링      │
     │             ├────────────▶│
     │             │◀────────────┤ 텍스트 추출 완료
     │             │             │
     │             │  임베딩 요청 │
     │             ├────────────▶│
     │             │◀────────────┤ VectorDB 저장 완료
     │             │             │
     │  완료 응답   │             │
     │◀────────────┤             │
```

### 5.2. AI Server 관련 저장 위치

| 데이터 | 저장 위치 | 설명 |
|--------|----------|------|
| **임베딩 벡터** | VectorDB (ChromaDB) | 이력서/채용공고/면접 피드백 벡터 |
| **대화 컨텍스트** | Redis | 실시간 채팅 히스토리 (TTL: 30분) |
| **LLM 응답 캐시** | Redis | 동일 요청 캐싱 (히트율 ↑ 비용 ↓) |
| **비동기 Task 상태** | Redis | OCR, Masking 처리 상태 |

> 📌 **참고:** 원본 파일, 추출 텍스트, 면접 Q&A 등은 **Backend(MongoDB/S3)에서 관리**
>
> 💡 **Redis 선정 이유:** ADR-009 참조 (성능, TTL 지원, LangChain 연동)

---

## 6. 확장성 고려사항

### 6.1. 수평적 확장

```
                    ┌─────────────┐
                    │ Load        │
                    │ Balancer    │
                    └─────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│ AI Server   │   │ AI Server   │   │ AI Server   │
│ Instance 1  │   │ Instance 2  │   │ Instance 3  │
└─────────────┘   └─────────────┘   └─────────────┘
        │                 │                 │
        └─────────────────┼─────────────────┘
                          ▼
                   ┌─────────────┐
                   │  VectorDB   │
                   │  (Shared)   │
                   └─────────────┘
```

### 6.2. 버전 관리

| 구분 | 현재 | 향후 확장 |
|------|------|----------|
| **API 버전** | `/ai/...` | `/v1/ai/...`, `/v2/ai/...` |
| **모델 버전** | Gemini 1.5 | 모델 A/B 테스트 지원 |
| **Prompt 버전** | 하드코딩 | Prompt Template DB 관리 |

### 6.3. 장애 대응

| 장애 유형 | 대응 전략 |
|----------|----------|
| LLM API 장애 | Fallback 모델 (OpenAI → Gemini) |
| VectorDB 장애 | 로컬 캐시 활용 |
| 타임아웃 | 재시도 + 지수 백오프 |
| Rate Limit | 큐잉 + 요청 제한 |

---

## 7. 모듈화 기대 효과

### 7.1. 개발/운영 측면 이점

| 측면 | 효과 | 상세 설명 |
|------|------|----------|
| **독립 배포** | 배포 리스크 감소 | 면접 모듈 변경 시 분석 모듈 재배포 불필요 |
| **독립 스케일링** | 리소스 최적화 | 트래픽 많은 `/ai/chat` 모듈만 스케일 아웃 가능 |
| **병렬 개발** | 개발 속도 향상 | 분석 팀과 면접 팀이 동시에 개발 가능 |
| **장애 격리** | 안정성 향상 | OCR 모듈 장애 시 다른 모듈 정상 동작 |
| **테스트 용이** | 품질 향상 | 각 모듈별 독립 유닛/통합 테스트 가능 |
| **코드 유지보수** | 유지보수성 향상 | 책임 분리로 코드 복잡도 감소 |

### 7.2. 모듈별 독립성 효과

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      모듈 독립성으로 인한 변경 영향 범위                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [Before: 모놀리식]                                                         │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  ┌───────┬───────┬───────┬───────┬───────┐                          │  │
│   │  │ OCR   │Analyze│Interview│ Chat │Masking│ ← 전체가 하나의 덩어리    │  │
│   │  └───────┴───────┴───────┴───────┴───────┘                          │  │
│   │                                                                     │  │
│   │  문제: Interview 수정 시 → 전체 재배포 필요                           │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   [After: 모듈화]                                                           │
│   ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐              │
│   │   OCR   │ │ Analyze │ │Interview│ │  Chat   │ │ Masking │              │
│   └─────────┘ └─────────┘ └────┬────┘ └─────────┘ └─────────┘              │
│                                │                                            │
│                                ▼                                            │
│                     Interview만 독립 배포 가능!                              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 7.3. LLM/VLM 모델 교체 시 이점

| 상황 | 모놀리식 | 모듈화 |
|------|---------|-------|
| **분석 모듈**에서 GPT-4 → Claude 교체 | 전체 서비스 영향 | 분석 모듈만 수정 |
| **OCR 모듈**에서 Gemini Vision → PaddleOCR 교체 | 전체 테스트 필요 | OCR 모듈만 테스트 |
| **면접 프롬프트** 대폭 변경 | 다른 기능 사이드 이펙트 우려 | 면접 모듈 독립 검증 |

---

## 8. 서비스 시나리오 부합 근거

### 8.1. 모듈 경계 설정 근거

우리 서비스(AI 기반 취업 준비 플랫폼)의 핵심 기능별로 모듈을 분리했습니다:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    서비스 시나리오 → 모듈 매핑                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [시나리오: 이력서 분석]                                                     │
│   ├── 사용 모듈: OCR → Embedding → Analysis                                 │
│   └── 근거: 파일 처리 → 저장 → 분석의 파이프라인 구조                          │
│                                                                             │
│   [시나리오: 모의 면접]                                                       │
│   ├── 사용 모듈: Interview (Question, Save, Report)                         │
│   └── 근거: 세션 관리 + 상태 유지가 필요한 독립 도메인                          │
│                                                                             │
│   [시나리오: 일반 대화 + 캘린더]                                               │
│   ├── 사용 모듈: Chat/Agent + Calendar Parse                                │
│   └── 근거: Tool Calling이 필요한 에이전트 도메인                              │
│                                                                             │
│   [시나리오: 게시판 마스킹]                                                    │
│   ├── 사용 모듈: Masking                                                    │
│   └── 근거: 다른 기능과 완전히 독립적인 단일 기능                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 8.2. 변경 요구사항 발생 시 영향 범위 분석

#### 시나리오 1: 면접 질문 생성 로직 변경

```
변경 내용: 면접 질문 생성 시 RAG 검색 로직 개선

[모놀리식일 경우]
├── 전체 서비스 분석 필요
├── 분석/채팅 기능까지 영향 가능성
└── 전체 회귀 테스트 필요 (테스트 시간: 2시간+)

[모듈화된 현재 구조]
├── Interview 모듈만 수정
├── Interview 모듈 유닛/통합 테스트만 실행 (테스트 시간: 10분)
└── 다른 모듈 영향 없음
```

#### 시나리오 2: 사용자 급증으로 채팅 트래픽 5배 증가

```
변경 내용: Chat 모듈 처리량 증가 필요

[모놀리식일 경우]
├── 전체 AI Server 인스턴스 5배 증가
├── 불필요한 OCR/Masking 리소스도 5배 증가
└── 인프라 비용 5배

[모듈화된 현재 구조]
├── Chat/Agent 모듈만 수평 확장 (5 인스턴스)
├── 다른 모듈은 기존 1 인스턴스 유지
└── 인프라 비용 최적화 (예상 2배 수준)
```

#### 시나리오 3: 분석 모듈에 새로운 LLM 모델 도입 (A/B 테스트)

```
변경 내용: 분석 기능에서 Gemini vs GPT-4 성능 비교

[모놀리식일 경우]
├── A/B 테스트 로직이 전체 코드에 분산
├── 다른 기능에 영향 줄 가능성
└── 롤백 시 전체 서비스 재배포

[모듈화된 현재 구조]
├── Analysis 모듈 내에서만 A/B 테스트 로직 구현
├── 독립 배포로 빠른 실험 가능
└── 롤백 시 Analysis 모듈만 재배포 (30초 이내)
```

### 8.3. 모듈화가 서비스에 적합한 이유

| 근거 | 설명 |
|------|------|
| **다양한 AI 기능** | 분석, 면접, 채팅, OCR, 마스킹 등 도메인이 명확히 구분됨 |
| **기능별 트래픽 패턴 상이** | 채팅은 실시간, 분석은 비실시간 → 스케일링 요구사항 다름 |
| **LLM/VLM 모델 교체 가능성** | 각 기능별로 다른 모델 사용 가능 (비용/성능 최적화) |
| **팀 병렬 개발** | AI 팀 내 분석 담당/면접 담당/채팅 담당 분리 가능 |
| **점진적 개선** | 한 모듈씩 최적화/테스트/배포 가능 (리스크 분산) |

### 8.4. 모듈화 적용 전후 비교 요약

| 항목 | Before (모놀리식) | After (모듈화) |
|------|------------------|---------------|
| **배포 단위** | 전체 AI Server | 모듈별 독립 배포 |
| **변경 영향 범위** | 전체 | 해당 모듈만 |
| **스케일링** | 전체 스케일 | 모듈별 독립 스케일 |
| **장애 영향** | 전체 서비스 다운 | 해당 모듈만 영향 |
| **테스트 범위** | 전체 회귀 테스트 | 해당 모듈 테스트 |
| **개발 병렬화** | 충돌 발생 가능 | 독립 개발 가능 |
| **코드 복잡도** | 높음 | 낮음 (책임 분리) |

---

## 참고 자료

- [AI Server API 명세서](API_명세.md)
- [AI API 흐름도](AI_API_흐름도.md)
- [기술 의사결정 기록 (ADR)](001.기술_의사결정_ADR.md)
- [서비스 시나리오 + skill](서비스_시나리오.md)
- [성능 최적화 보고서](성능_최적화.md)

