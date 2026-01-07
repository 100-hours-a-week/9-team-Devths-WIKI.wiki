# 기술 의사결정 기록 (ADR)

> Architecture Decision Records - 프로젝트에서 기술 선택의 근거를 기록하는 문서

---

## 📚 목차

- [ADR-001: LLM 스트리밍 통신 방식 (SSE vs WebSocket)](#adr-001-llm-스트리밍-통신-방식-sse-vs-websocket)
- [ADR-002: 분석 결과 저장 형식 (JSON vs Text)](#adr-002-분석-결과-저장-형식-json-vs-text)

---

## ADR-001: LLM 스트리밍 통신 방식 (SSE vs WebSocket)

### 📋 메타데이터

| 항목 | 내용 |
|------|------|
| **상태** | ✅ 채택됨 (Accepted) |
| **작성일** | 2026-01-07 |
| **결정자** | 개발팀 |
| **관련 기능** | AI 채팅, 분석 결과 스트리밍, 면접 리포트 |

---

### 🎯 컨텍스트 (Context)

LLM(Large Language Model) 기반 채팅 기능을 구현할 때, 사용자에게 실시간으로 응답을 스트리밍해야 합니다.
이를 위해 **SSE(Server-Sent Events)**와 **WebSocket** 두 가지 방식 중 하나를 선택해야 합니다.

**스트리밍이 필요한 API:**
- `/ai/chat` - 대화 처리 (RAG + 에이전트)
- `/ai/analyze` - 분석 + 매칭도
- `/ai/interview/report` - 면접 평가 및 피드백

---

### 🔍 선택지 분석 (Options)

#### Option 1: SSE (Server-Sent Events)

```
[클라이언트] ──HTTP 요청──> [서버]
[클라이언트] <──SSE 스트림── [서버]
            (text/event-stream)
```

**장점:**
- ✅ HTTP/1.1 기반으로 기존 인프라 완벽 호환
- ✅ 구현이 간단 (FastAPI `StreamingResponse`)
- ✅ 로드밸런서, 프록시, CDN 설정 변경 불필요
- ✅ 브라우저 `EventSource` API로 자동 재연결 지원
- ✅ HTTP/2에서 멀티플렉싱 지원
- ✅ OpenAI, Anthropic, Google 등 LLM 업계 표준

**단점:**
- ⚠️ 단방향 통신만 가능 (서버 → 클라이언트)
- ⚠️ 바이너리 데이터 전송에 비효율적
- ⚠️ IE에서 지원 안 됨 (현재는 관계없음)

#### Option 2: WebSocket

```
[클라이언트] ──WebSocket 핸드셰이크──> [서버]
[클라이언트] <────양방향 통신────> [서버]
               (ws:// 또는 wss://)
```

**장점:**
- ✅ 양방향 실시간 통신 가능
- ✅ 바이너리 데이터 효율적 전송
- ✅ 하나의 연결로 여러 기능 처리 가능
- ✅ 낮은 레이턴시

**단점:**
- ⚠️ 별도 프로토콜 (ws://)로 인프라 설정 필요
- ⚠️ 로드밸런서/프록시 설정 변경 필요할 수 있음
- ⚠️ 연결 끊김 시 재연결 로직 직접 구현 필요
- ⚠️ HTTP/2 미지원 (HTTP/1.1만)
- ⚠️ 상태 관리 복잡도 증가

---

### 📊 상세 비교표

| 항목 | SSE | WebSocket |
|------|-----|-----------|
| **통신 방향** | 단방향 (서버 → 클라이언트) | 양방향 |
| **프로토콜** | HTTP/1.1, HTTP/2 | 독자 프로토콜 (ws://) |
| **연결 방식** | 표준 HTTP 요청 | 업그레이드 핸드셰이크 |
| **Content-Type** | `text/event-stream` | N/A (바이너리 프레임) |
| **구현 복잡도** | ⭐ 낮음 | ⭐⭐⭐ 높음 |
| **인프라 호환성** | ⭐⭐⭐ 높음 | ⭐⭐ 설정 필요 |
| **자동 재연결** | 브라우저 기본 지원 | 직접 구현 |
| **HTTP/2 지원** | ✅ 멀티플렉싱 | ❌ |
| **모바일 친화성** | ⭐⭐⭐ 높음 | ⭐⭐ 배터리 이슈 가능 |

---

### ✅ 결정 (Decision)

**SSE(Server-Sent Events)를 선택합니다.**

---

### 📝 근거 (Rationale)

#### 1. LLM 응답 특성과 일치

```
사용자 요청 → [서버에서 LLM 호출] → 토큰 단위 스트리밍 응답
```

- LLM 응답은 **서버 → 클라이언트 단방향**
- 사용자 메시지는 **일반 HTTP POST**로 전송 가능
- 양방향 통신의 필요성 없음

#### 2. 업계 표준 준수

| LLM 서비스 | 스트리밍 방식 |
|------------|--------------|
| OpenAI | SSE |
| Anthropic Claude | SSE |
| Google Gemini | SSE |
| Cohere | SSE |
| Mistral | SSE |

> 대부분의 LLM API가 SSE를 사용 → 참고 자료 풍부, 검증된 방식

#### 3. 구현 및 운영 단순화

**FastAPI 서버 코드:**
```python
from fastapi.responses import StreamingResponse

@app.post("/ai/chat")
async def chat(request: ChatRequest):
    async def generate():
        async for chunk in llm.stream(request.message):
            yield f"data: {json.dumps({'content': chunk})}\n\n"
        yield f"data: {json.dumps({'type': 'done'})}\n\n"
    
    return StreamingResponse(generate(), media_type="text/event-stream")
```

**Frontend 코드:**
```javascript
const eventSource = new EventSource('/ai/chat');
eventSource.onmessage = (event) => {
    const data = JSON.parse(event.data);
    if (data.type === 'done') {
        eventSource.close();
    } else {
        displayChunk(data.content);
    }
};
```

#### 4. 인프라 친화성

- 기존 HTTP 인프라 그대로 사용
- Nginx, AWS ALB 등 별도 설정 불필요
- CORS 설정도 일반 HTTP와 동일

---

### ⚠️ 트레이드오프 (Trade-offs)

#### 감수하는 제약사항

| 제약사항 | 대응 방안 |
|---------|----------|
| 클라이언트 → 서버 실시간 통신 불가 | 일반 HTTP POST로 충분 |
| 바이너리 데이터 비효율 | LLM 응답은 텍스트, 해당 없음 |
| 연결당 하나의 스트림 | 동시 스트림 필요 시 별도 연결 |

#### 향후 WebSocket 도입 검토 시점

- 실시간 협업 기능 추가 시 (여러 사용자 동시 편집)
- 실시간 알림 시스템 고도화 시
- 타이핑 중 인디케이터 기능 추가 시

---

### 🔗 참고 자료

- [OpenAI Streaming API 문서](https://platform.openai.com/docs/api-reference/streaming)
- [MDN - Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
- [FastAPI StreamingResponse 문서](https://fastapi.tiangolo.com/advanced/custom-response/#streamingresponse)

---

### 📅 이력

| 날짜 | 변경 내용 |
|------|----------|
| 2026-01-07 | 초기 결정 및 문서 작성 |

---

## ADR-002: 분석 결과 저장 형식 (JSON vs Text)

### 📋 메타데이터

| 항목 | 내용 |
|------|------|
| **상태** | ✅ 채택됨 (Accepted) |
| **작성일** | 2026-01-07 |
| **결정자** | 개발팀 |
| **관련 기능** | `/ai/analyze` (채용공고/이력서 분석 + 매칭도), `/ai/interview/report` (면접 평가 및 피드백) |

---

### 🎯 컨텍스트 (Context)

LLM이 생성한 분석 결과(이력서 분석, 채용공고 분석, 매칭도 등)를 DB에 저장할 때,
**JSON 구조화 형식**으로 저장할지 **원본 텍스트**로 저장할지 결정해야 합니다.

**저장이 필요한 분석 결과:**

| API | 설명 | 저장 데이터 |
|-----|------|----------|
| `/ai/analyze` | 채용공고/이력서(포트폴리오) 분석 + 매칭도 | 강점, 약점, 개선제안, 점수, 등급, 스킬 비교 |
| `/ai/interview/report` | 면접 평가 및 피드백 | 질문별 점수, 피드백, 종합 리포트 |

---

### 🔍 선택지 분석 (Options)

#### Option 1: JSON 구조화 저장

```json
{
  "resume_analysis": {
    "strengths": ["프론트엔드 개발 경험 3년", "React 숙련"],
    "weaknesses": ["클라우드 경험 부족"],
    "suggestions": ["AWS 자격증 취득 추천"]
  },
  "matching": {
    "score": 85,
    "grade": "A",
    "matched_skills": ["React", "TypeScript"]
  }
}
```

**장점:**
- ✅ 필드별 직접 접근 가능 (`result.matching.score`)
- ✅ Frontend에서 파싱 없이 바로 사용
- ✅ 특정 필드 검색/필터링 가능 (점수 80 이상인 분석 결과)
- ✅ 일관된 데이터 구조 보장
- ✅ API 응답 그대로 저장 가능
- ✅ 통계/대시보드 구현 용이

**단점:**
- ⚠️ 스키마 변경 시 마이그레이션 필요
- ⚠️ LLM 응답이 스키마와 다를 경우 파싱 에러
- ⚠️ RAG 검색에는 텍스트가 더 적합할 수 있음

#### Option 2: 원본 텍스트 저장

```json
{
  "analysis_text": "이력서 분석 결과입니다.\n\n강점:\n- 프론트엔드 개발 경험 3년...\n\n약점:\n- 클라우드 경험이 부족합니다..."
}
```

**장점:**
- ✅ 스키마 변경에 자유로움
- ✅ LLM 원본 응답 그대로 보존
- ✅ RAG 검색에 바로 사용 가능
- ✅ 자연어 형태로 사용자에게 표시 용이

**단점:**
- ⚠️ 특정 필드 추출 시 파싱 필요
- ⚠️ Frontend에서 구조화된 UI 렌더링 어려움
- ⚠️ 검색/필터링 어려움
- ⚠️ 일관성 보장 어려움

#### Option 3: 하이브리드 (JSON + 원본 텍스트)

```json
{
  "structured_data": {
    "score": 85,
    "grade": "A",
    "strengths": [...],
    "matched_skills": [...]
  },
  "raw_text": "이력서 분석 결과입니다...전체 텍스트...",
  "summary": "매칭도 85%, A등급입니다."
}
```

**장점:**
- ✅ 구조화된 데이터로 UI 렌더링
- ✅ 원본 텍스트로 RAG 검색
- ✅ 필요에 따라 유연하게 사용

**단점:**
- ⚠️ 저장 용량 증가
- ⚠️ 두 데이터 간 동기화 필요

---

### 📊 상세 비교표

| 항목 | JSON | Text | 하이브리드 |
|------|------|------|----------|
| **필드별 접근** | ✅ 쉬움 | ❌ 파싱 필요 | ✅ 쉬움 |
| **Frontend 렌더링** | ✅ 바로 사용 | ⚠️ 가공 필요 | ✅ 바로 사용 |
| **검색/필터링** | ✅ 가능 | ❌ 어려움 | ✅ 가능 |
| **RAG 검색** | ⚠️ 변환 필요 | ✅ 바로 사용 | ✅ 가능 |
| **스키마 유연성** | ❌ 낮음 | ✅ 높음 | ⚠️ 중간 |
| **저장 용량** | ⭐ 작음 | ⭐ 작음 | ⭐⭐ 큼 |
| **구현 복잡도** | ⭐ 낮음 | ⭐ 낮음 | ⭐⭐ 중간 |

---

### ✅ 결정 (Decision)

**JSON 구조화 저장을 기본으로 하되, 필요 시 원본 텍스트도 함께 저장합니다. (하이브리드)**

---

### 📝 근거 (Rationale)

#### 1. 주요 사용 케이스가 구조화된 데이터 필요

```
[Frontend UI 요구사항]
├── 매칭도 점수 차트 표시 → score 필드 필요
├── 등급별 뱃지 표시 → grade 필드 필요
├── 스킬 태그 나열 → skills 배열 필요
├── 강점/약점 카드 표시 → strengths/weaknesses 배열 필요
└── 면접 질문별 점수 표시 → evaluations 배열 필요
```

> 대부분의 UI가 **구조화된 데이터를 직접 접근**해야 함

#### 2. API 응답과 DB 저장 형식 일치

**`/ai/analyze` 응답 예시 (채용공고/이력서 분석 + 매칭도):**
```json
{
  "success": true,
  "resume_analysis": {
    "strengths": ["..."],
    "weaknesses": ["..."]
  },
  "matching": {
    "score": 85,
    "grade": "A"
  }
}
```

> API 응답을 **그대로 DB에 저장** → 일관성 유지, 변환 로직 불필요

#### 3. 검색/통계 기능 지원

```sql
-- MongoDB 쿼리 예시
db.analysis_results.find({ "matching.score": { $gte: 80 } })
db.analysis_results.find({ "matching.grade": "A" })
```

> JSON 필드 검색으로 **"매칭도 80점 이상인 분석 결과"** 쿼리 가능

#### 4. Text만 저장해도 되는 경우

```
[Text 저장이 적합한 경우]
├── 단순 채팅 로그 저장 (대화 이력)
├── LLM 원본 응답 디버깅/로깅
├── RAG 검색용 데이터 (별도 VectorDB)
└── 자유 형식 메모/피드백
```

> 분석 결과는 **구조화된 활용**이 목적이므로 JSON이 적합

---

### 🗂️ 저장 구조 설계

#### MongoDB Collection: `analysis_results`

```json
{
  "_id": "ObjectId",
  "user_id": "user_123",
  "resume_id": "resume_456",
  "posting_id": "posting_789",
  "created_at": "2026-01-07T12:00:00Z",
  
  // 구조화된 분석 결과 (JSON)
  "resume_analysis": {
    "strengths": ["프론트엔드 개발 경험 3년", "React, TypeScript 숙련"],
    "weaknesses": ["클라우드 경험 부족"],
    "suggestions": ["AWS 자격증 취득 추천"]
  },
  "posting_analysis": {
    "company": "카카오",
    "position": "프론트엔드 개발자",
    "required_skills": ["React", "TypeScript"],
    "preferred_skills": ["GraphQL", "AWS"]
  },
  "matching": {
    "score": 85,
    "grade": "A",
    "matched_skills": ["React", "TypeScript"],
    "missing_skills": ["GraphQL"]
  },
  
  // 원본 텍스트 (RAG 검색용, 선택적)
  "raw_response": "전체 LLM 응답 텍스트..."
}
```

---

### ⚠️ 트레이드오프 (Trade-offs)

#### 감수하는 제약사항

| 제약사항 | 대응 방안 |
|---------|----------|
| 스키마 변경 시 마이그레이션 | MongoDB 유연한 스키마 활용, 버전 필드 추가 |
| LLM 응답 파싱 실패 가능성 | Output Parser로 스키마 강제, 실패 시 재시도 |
| 저장 용량 증가 (하이브리드) | raw_response는 선택적 저장 |

#### LLM 응답 스키마 강제 방법

```python
# LangChain Output Parser 사용
from langchain.output_parsers import PydanticOutputParser
from pydantic import BaseModel

class AnalysisResult(BaseModel):
    strengths: list[str]
    weaknesses: list[str]
    suggestions: list[str]
    score: int
    grade: str

parser = PydanticOutputParser(pydantic_object=AnalysisResult)
prompt = prompt_template.format(format_instructions=parser.get_format_instructions())
```

---

### 🔗 참고 자료

- [MongoDB 문서 모델 설계](https://www.mongodb.com/docs/manual/core/data-model-design/)
- [LangChain Output Parsers](https://python.langchain.com/docs/modules/model_io/output_parsers/)
- [Pydantic JSON Schema](https://docs.pydantic.dev/latest/concepts/json_schema/)

---

### 📅 이력

| 날짜 | 변경 내용 |
|------|----------|
| 2026-01-07 | 초기 결정 및 문서 작성 |

---
