# Devths AI/ML Engineering Wiki

### ~~**[Serving URL:](#)**~~ (개발 후 추가 예정)

**AI Repository:** [GitHub Link](https://github.com/100-hours-a-week/9-team-Devths-AI)

---

## 📚 목차

### 프로젝트 개요
> - [서비스 시나리오](04_서비스_시나리오)
> - [버전별 로드맵](09_버전별_로드맵)

### 시스템 설계
> - [시퀀스 다이어그램](06_시퀀스_다이어그램)
> - [아키텍처 설계](07_아키텍처_설계)
> - [VectorDB 설계](09_VectorDB_설계)

### 설계 과제 (단계 1~8)
> - [01. 모델 API 설계](01-모델-API-설계)
> - [02. 추론 성능 최적화](02-추론-성능-최적화)
> - [03. 아키텍처 모듈화](03-아키텍처-모듈화)
> - [04. 멀티스텝 파이프라인](04-멀티스텝-파이프라인)
> - [05. RAG 컨텍스트 보강](05-RAG-컨텍스트-보강)
> - [06. 외부 도구 통합](06-외부-도구-통합)
> - [07. 인프라 확장성 모니터링](07-인프라-확장성-모니터링)
> - [08. 최종 통합 회고](08-최종-통합-회고)

### 기술 의사결정
> - [ADR 001-005](ADR/13_ADR_001-005) | [ADR 006-010](ADR/13_ADR_006-010) | [ADR 011-015](ADR/13_ADR_011-015)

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

## 🧪 테스트 전략

| 도구 | 용도 |
|------|------|
| **pytest** | 유닛/통합 테스트 |
| **pytest-asyncio** | 비동기 테스트 |
| **pytest-cov** | 커버리지 측정 |

```bash
# 전체 테스트
pytest

# 커버리지 포함
pytest --cov=app --cov-report=html
```

---

## 📞 팀 정보

- **팀명:** Devths (9팀)
- **프로젝트:** 카카오테크 부트캠프 클라우드 4기
