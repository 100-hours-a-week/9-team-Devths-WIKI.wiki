# ✍️ Team Blog

팀 블로그 게시글 목록입니다. 새로운 게시글을 작성하면 **자동으로 Supabase에 동기화**되어 프론트엔드 블로그에 표시됩니다.

---

## 🤖 자동화 워크플로우

### 동작 방식

1. **Wiki 페이지 생성/수정**
   - 이 페이지(`TeamBlog`)에 마크다운 링크로 게시글을 추가하거나
   - `[TeamBlog]`로 시작하는 새 Wiki 페이지를 생성

2. **자동 감지 및 동기화**
   - GitHub Actions가 **5분마다** Wiki 변경사항을 체크
   - `TeamBlog` 페이지의 링크를 파싱하여 게시글 목록 추출
   - 각 게시글의 Front Matter와 마크다운 내용을 Supabase에 동기화

3. **프론트엔드 반영**
   - Supabase에 저장된 게시글이 자동으로 블로그에 표시됨

### 트리거 방식

- **자동 스케줄**: 5분마다 자동 실행
- **수동 실행**: [GitHub Actions](https://github.com/100-hours-a-week/9-team-Devths-WIKI/actions)에서 "Sync Wiki to Supabase" 워크플로우를 수동으로 실행 가능

### 워크플로우 구조

```
Wiki 페이지 작성
    ↓
GitHub Actions 감지 (5분마다)
    ↓
스크립트 실행 (.github/scripts/sync-wiki-to-supabase.js)
    ↓
TeamBlog 페이지에서 링크 추출
    ↓
각 게시글 페이지 파싱 (Front Matter + 마크다운)
    ↓
Supabase에 동기화 (생성/업데이트)
    ↓
프론트엔드 블로그에 자동 반영
```

---

## 📋 게시글 목록

| 제목 | 작성일 | 카테고리 |
|------|--------|----------|
| [카카오테크 부트캠프 테스트]([TeamBlog]-카카오테크-부트캠프-테스트) | 2026-01-15 | Culture |
| [FastAPI와 LangChain으로 구축하는 AI 서버 아키텍처]([TeamBlog]-FastAPI와-LangChain으로-구축하는-AI-서버-아키텍처) | - | - |
| [Spring Boot와 Kafka를 활용한 실시간 알림 시스템]([TeamBlog]-Spring-Boot와-Kafka를-활용한-실시간-알림-시스템) | - | - |

> 💡 **새 게시글 추가**: 아래 형식으로 이 목록에 링크를 추가하세요.
> ```markdown
> | [게시글 제목]([TeamBlog]-게시글-제목) | YYYY-MM-DD | 카테고리 |
> ```

---

## 📝 게시글 작성 방법

### 1. 새 게시글 페이지 생성

1. Wiki 메인 페이지에서 **"New Page"** 클릭
2. **페이지 이름**에 `[TeamBlog] 제목` 형식으로 입력
   - 예: `[TeamBlog] 카카오테크 부트캠프 테스트`
   - 예: `[TeamBlog] 2026-01-15-새-게시글`

### 2. 게시글 내용 작성

**옵션 1: Front Matter 사용 (권장)**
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

**옵션 2: Front Matter 없이 작성**
- 페이지 이름이 자동으로 제목이 됩니다
- 파일명에서 날짜 추출 시도 (예: `2026-01-15`)

### 3. 목록에 추가 (필수)

이 페이지(`TeamBlog`)의 **"게시글 목록"** 섹션에 링크를 추가하세요:
```markdown
| [게시글 제목]([TeamBlog]-게시글-제목) | YYYY-MM-DD | 카테고리 |
```

> ⚠️ **중요**: 스크립트는 이 페이지의 링크를 파싱하여 게시글을 찾습니다. 목록에 링크가 없으면 동기화되지 않습니다.

### 4. 자동 동기화

- **5분 이내** 자동으로 Supabase에 동기화됩니다
- 또는 [GitHub Actions](https://github.com/100-hours-a-week/9-team-Devths-WIKI/actions)에서 수동 실행 가능

---

## ⚠️ 중요 사항

1. **페이지 이름 규칙**: 반드시 `[TeamBlog]`로 시작해야 합니다
   - ✅ `[TeamBlog] 제목`
   - ✅ `[TeamBlog]-제목` (하이픈 사용 가능)
   - ❌ `TeamBlog 제목` (대괄호 없음)
   - ❌ `제목` (TeamBlog 없음)

2. **목록에 링크 추가 필수**: 
   - 이 페이지(`TeamBlog`)의 "게시글 목록" 섹션에 링크를 추가해야 합니다
   - 링크가 없으면 스크립트가 게시글을 찾을 수 없습니다

3. **자동 감지**: 
   - 이 페이지의 마크다운 링크를 파싱하여 게시글을 찾습니다
   - 링크 형식: `[제목]([TeamBlog]-제목)` 또는 `| [제목]([TeamBlog]-제목) |`

4. **published**: Front Matter에서 `published: false`로 설정하면 동기화되지 않습니다

5. **동기화 확인**: 
   - [GitHub Actions 로그](https://github.com/100-hours-a-week/9-team-Devths-WIKI/actions)에서 동기화 상태 확인 가능
   - 실패 시 에러 메시지를 확인하세요

---

## 🔗 관련 링크

- [GitHub Actions 워크플로우](https://github.com/100-hours-a-week/9-team-Devths-WIKI/actions/workflows/sync-wiki-to-supabase.yml)
- [프론트엔드 블로그](https://github.com/100-hours-a-week/9-team-Devths-WIKI/tree/main/4.TEAM_BLOG)
- [Supabase 대시보드](https://supabase.com/dashboard)
