# ✍️ Team Blog

팀 블로그 게시글 목록입니다. `[TeamBlog]`로 시작하는 페이지를 만들면 **자동으로 Supabase에 동기화**되어 프론트엔드 블로그에 표시됩니다.

---

## 🚀 빠른 시작

1. **Wiki에서 새 페이지 생성**: 페이지 이름을 `[TeamBlog] 제목` 형식으로 작성
2. **게시글 작성**: Front Matter(선택) + 마크다운 내용
3. **자동 동기화**: 1분 이내 자동으로 Supabase에 업로드 (또는 [GitHub Actions](https://github.com/100-hours-a-week/9-team-Devths-WIKI/actions)에서 수동 실행)

---

## 📋 게시글 목록

| 제목 | 작성일 | 카테고리 |
|------|--------|----------|
| [카카오테크 부트캠프 테스트]([TeamBlog]-카카오테크-부트캠프-테스트) | 2026-01-15 | Culture |
| [FastAPI와 LangChain으로 구축하는 AI 서버 아키텍처]([TeamBlog]-FastAPI와-LangChain으로-구축하는-AI-서버-아키텍처) | - | - |
| [Spring Boot와 Kafka를 활용한 실시간 알림 시스템]([TeamBlog]-Spring-Boot와-Kafka를-활용한-실시간-알림-시스템) | - | - |

> 💡 **참고**: 이 목록은 수동으로 관리됩니다. `[TeamBlog]`로 시작하는 파일은 자동으로 감지되므로 목록에 링크를 추가하지 않아도 동기화됩니다.

---

## 📝 게시글 작성 방법

### 1. 페이지 생성

Wiki에서 **"New Page"** 클릭 → 페이지 이름: `[TeamBlog] 제목`

**예시:**
- `[TeamBlog] 카카오테크 부트캠프 테스트`
- `[TeamBlog] 2026-01-15-새-게시글`

### 2. 게시글 내용 작성

**Front Matter 사용 (권장):**
```markdown
---
title: "게시글 제목"
description: "게시글 설명"
date: "2026-01-15"
author_name: "작성자 이름"
author_role: "역할"
category: "Culture"
tags: ["태그1", "태그2"]
read_time: 5
published: true
---

## 게시글 내용

여기에 마크다운으로 작성...
```

**Front Matter 없이 작성:**
- 페이지 이름이 자동으로 제목이 됩니다
- 파일명에서 날짜 추출 시도

### 3. 자동 동기화

- **1분 이내** 자동으로 Supabase에 동기화
- 또는 [GitHub Actions](https://github.com/100-hours-a-week/9-team-Devths-WIKI/actions)에서 "Sync Wiki to Supabase" 워크플로우 수동 실행

---

## ⚠️ 중요 사항

1. **페이지 이름 규칙**: 반드시 `[TeamBlog]`로 시작
   - ✅ `[TeamBlog] 제목`
   - ✅ `[TeamBlog]-제목`
   - ❌ `TeamBlog 제목` (대괄호 없음)

2. **자동 감지**: `[TeamBlog]`로 시작하는 파일은 자동으로 찾아서 동기화됩니다

3. **published**: Front Matter에서 `published: false`로 설정하면 동기화되지 않습니다

4. **동기화 확인**: [GitHub Actions 로그](https://github.com/100-hours-a-week/9-team-Devths-WIKI/actions)에서 확인 가능

---

## 🔗 관련 링크

- [GitHub Actions](https://github.com/100-hours-a-week/9-team-Devths-WIKI/actions)
- [프론트엔드 블로그](https://github.com/100-hours-a-week/9-team-Devths-WIKI/tree/main/4.TEAM_BLOG)
