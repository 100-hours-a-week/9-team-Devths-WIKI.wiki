# GitHub Wiki 편집 가이드

## 📍 수정해야 할 페이지 위치

### 1. 게시글 목록 페이지
**위치**: https://github.com/100-hours-a-week/9-team-Devths-WIKI/wiki/✍️Team-Blog

이 페이지에서:
- 게시글 목록을 관리합니다
- 새 게시글을 추가할 때 링크를 여기에 추가합니다

### 2. 각 게시글 페이지
**위치**: https://github.com/100-hours-a-week/9-team-Devths-WIKI/wiki

각 게시글은 별도의 Wiki 페이지로 생성됩니다.

## ✏️ 편집 방법

### 방법 1: GitHub 웹 인터페이스에서 직접 편집 (권장)

1. **게시글 목록 수정**
   - https://github.com/100-hours-a-week/9-team-Devths-WIKI/wiki/✍️Team-Blog 접속
   - 오른쪽 상단의 **"Edit"** 버튼 클릭
   - 목록에 새 게시글 링크 추가
   - 하단의 **"Save Page"** 클릭

2. **새 게시글 작성**
   - https://github.com/100-hours-a-week/9-team-Devths-WIKI/wiki 접속
   - 오른쪽 상단의 **"New Page"** 버튼 클릭
   - 페이지 이름 입력 (예: `2026-01-15-게시글-제목`)
   - Front Matter와 내용 작성
   - **"Save Page"** 클릭

3. **기존 게시글 수정**
   - 해당 게시글 페이지 접속
   - 오른쪽 상단의 **"Edit"** 버튼 클릭
   - 내용 수정
   - **"Save Page"** 클릭

### 방법 2: Wiki 저장소를 로컬에 클론 (고급)

만약 웹에서 편집이 안 되면:

```bash
# Wiki 저장소 클론
git clone https://github.com/100-hours-a-week/9-team-Devths-WIKI.wiki.git

# 파일 수정
cd 9-team-Devths-WIKI.wiki
# 원하는 파일 편집

# 커밋 및 푸시
git add .
git commit -m "Update blog post"
git push origin master
```

## 📝 게시글 작성 형식

### Front Matter (필수)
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

### 게시글 목록에 추가
```markdown
## 게시글 목록

- [게시글 제목 1](게시글-제목-1)
- [게시글 제목 2](게시글-제목-2)
- [새 게시글](새-게시글)
```

## ⚠️ 주의사항

1. **페이지 이름**: 공백은 하이픈(`-`)으로 대체됩니다
   - 예: `게시글 제목` → `게시글-제목`

2. **Front Matter**: 반드시 파일 맨 위에 있어야 합니다

3. **published**: `false`로 설정하면 Supabase에 동기화되지 않습니다

4. **자동 동기화**: 
   - Wiki 저장 후 5분 이내 자동 동기화
   - 또는 GitHub Actions에서 수동 실행

## 🔍 확인 방법

1. Wiki 페이지가 저장되었는지 확인
2. GitHub Actions 탭에서 워크플로우 실행 확인
3. Supabase에서 게시글 확인
