# Devths AI/ML Engineering Wiki

### ~~**[Serving URL:](#)**~~ (개발 후 추가 예정)

**AI Repository:** [GitHub Link](https://github.com/100-hours-a-week/9-team-Devths-AI)

---

## 📚 목차

### 프로젝트 개요
> - [[AI] 00. 서비스 시나리오]([AI]-00_서비스_시나리오)
> - [[AI] 01. 버전별 로드맵]([AI]-01_버전별_로드맵)

### 시스템 설계
> - [[AI] 02. 시퀀스 다이어그램]([AI]-02_시퀀스_다이어그램)
> - [[AI] 03. 아키텍처 설계]([AI]-03_아키텍처_설계)
> - [[AI] 09. VectorDB 설계]([AI]-09_VectorDB_설계)

### 설계 과제 (단계 1~8)
> - [[AI] 04. 모델 API 설계]([AI]-04_모델_API_설계) - 단계 1
> - [[AI] 05. 추론 성능 최적화]([AI]-05_추론_성능_최적화) - 단계 2
> - [[AI] 03. 아키텍처 설계]([AI]-03_아키텍처_설계) - 단계 3 (모듈화 포함)
> - [[AI] 06. 멀티스텝 파이프라인]([AI]-06_멀티스텝_파이프라인) - 단계 4
> - [[AI] 07. RAG 컨텍스트 보강]([AI]-07_RAG_컨텍스트_보강) - 단계 5
> - [[AI] 08. 외부 도구 통합]([AI]-08_외부_도구_통합) - 단계 6
> - [[AI] 10. 인프라 확장성 모니터링]([AI]-10_인프라_확장성_모니터링) - 단계 7
> - [[AI] 11. 테스트 전략]([AI]-11_테스트_전략) - 품질 보증
> - [[AI] 12. Pydantic 스키마]([AI]-12_Pydantic_스키마) - Request/Response 검증
> - [[AI] 99. 최종 통합 회고]([AI]-99_최종_통합_회고) - 단계 8

### 기술 의사결정 (ADR)
> - [[AI] 00. ADR 001-005]([AI]-00_ADR_-001‐005) - SSE, JSON, ChromaDB, Polling, 면접 저장
> - [[AI] 01. ADR 006-010]([AI]-01_ADR_-006‐010) - 인프라, K8s, OCR+임베딩, Redis, OCR 서비스
> - [[AI] 02. ADR 011-015]([AI]-02_ADR_-011‐015) - 서버리스, 캘린더 차별화, Wiki 운영

---

## 🚀 주요 AI 기능

| 기능 | 설명 | 사용 기술 |
|------|------|----------|
| **이력서 분석** | 강점/약점 분석 + 개선점 제안 | LLM + RAG |
| **채용공고 매칭** | 이력서-채용공고 적합도 분석 | Embedding + LLM |
| **모의 면접** | AI 면접관 (꼬리질문 + 평가) | LangGraph |
| **캘린더 에이전트** | 자연어로 일정 CRUD | Tool Calling |
| **개인정보 마스킹** | 첨부파일 개인정보 자동 마스킹 | VLM |

---

## 🛠 기술 스택

| 구분 | 기술 |
|------|------|
| **Framework** | FastAPI (Python 3.10) |
| **LLM** | Google Gemini 1.5 Flash/Pro |
| **Workflow** | LangChain + LangGraph |
| **VectorDB** | ChromaDB |
| **Cache** | Redis |
| **OCR** | PaddleOCR / Gemini Vision |

---

## 📋 ADR 요약

| # | 제목 | 결정 |
|---|------|------|
| 001 | LLM 스트리밍 통신 | SSE 선택 |
| 002 | 분석 결과 저장 | JSON (하이브리드) |
| 003 | VectorDB 선택 | ChromaDB |
| 004 | 비동기 처리 방식 | Polling |
| 005 | 면접 Q&A 저장 | 매 문답 개별 저장 |
| 006 | 인프라 진화 전략 | EC2 → Docker → K8s |
| 007 | K8s 도입 시기 | V3 |
| 008 | OCR + 임베딩 | AI Server 내부 통합 |
| 009 | 채팅 컨텍스트 | Redis + LangChain Memory |
| 010 | OCR 서비스 | Gemini Vision (V1) |
| 011 | 서버리스 API | V3에서 Lambda 검토 |
| 012 | 캘린더 차별화 | V2: 준비 가이드 |
| 013 | Wiki 운영 | GitHub Wiki + 블로그 |

---

## 📞 팀 정보

- **팀명:** Devths (9팀)
- **프로젝트:** 카카오테크 부트캠프 3기
