# ☁️ Devths Cloud & Infra Wiki

### ~~[서비스 바로가기](여기에_서비스_URL_삽입)~~ 개발 후 추가 예정
[Infrastructure Repository](https://github.com/100-hours-a-week/9-team-Devths-Infra)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [시스템 설계 (System Design)](#시스템-설계-system-design)
>   - [1단계: Big Bang 수작업 배포](#1단계-big-bang-수작업-배포-설계)
>   - [2단계: CI 파이프라인 구축](#2단계-ci-파이프라인-구축-설계)
>   - [3단계: CD 파이프라인 구축](#3단계-cd-파이프라인-구축-설계)
> - [인프라 아키텍처 및 변천사](#인프라-아키텍처-및-변천사)
> - [기술 스택 및 선정 이유](#기술-스택-및-선정-이유)
> - [보안 및 네트워크 전략](#보안-및-네트워크-전략)
> - [모니터링 및 로깅](#모니터링-및-로깅)
> - [트러블 슈팅](#트러블-슈팅)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| 25/12/22 ~ 26/1/4 | 인프라 요구사항 분석 및 기술 스택 선정 |
| 26/1/5 ~ 1/18 | 설계 (수동 배포, CI/CD 파이프라인 설계) | 
| 1/19 ~ 2/1 | 인프라 구축 (VPC, EC2, RDS) 및 자동화 적용 | 
| 2/2 ~ 2/8 | 모니터링 연동 및 1차 배포 안정화 | 

<br />

## 컨벤션 룰

### 1. 인프라 리소스 네이밍 규칙
> 예시 <br>
> **형식:** `[환경]-[프로젝트]-[리소스]-[역할]`

| 리소스 | 네이밍 패턴 | 예시 |
| -- | -- | -- |
| VPC | `[env]-vpc` | `prod-vpc`, `dev-vpc` |
| EC2 | `[env]-[role]-server` | `prod-api-server`, `dev-bastion` |
| RDS | `[env]-[db-engine]-db` | `prod-mysql-db` |
| S3 | `[project]-[env]-[usage]` | `devths-prod-images` |

### 2. Git 브랜치 전략 (Infra Repo)
> **기본 전략:** Git-flow 또는 Trunk-based (팀 협의 필요)

| 브랜치 | 설명 |
|------|-----|
| `main` | 현재 운영 환경(Prod)에 적용된 상태 |
| `dev` | 개발 환경(Dev) 테스트 중인 상태 |
| `feat/*` | 새로운 인프라 모듈 개발 (예: `feat/redis-cluster`) |

### 3. 커밋 메시지 컨벤션
> **형식:** `type: 제목 (#이슈번호)`

| 타입 | 설명 |
| -- | -- |
| `feat` | 새로운 리소스/모듈 추가 |
| `fix` | 설정 오류 수정 |
| `mod` | 리소스 스펙 변경 (Instance Type 변경 등) |
| `docs` | 문서 수정 (Wiki, README) |
| `chore` | 기타 설정 변경 |

<br />

## 시스템 설계 (System Design)
> 각 설계 단계의 상세 내용은 링크된 서브 페이지에서 확인할 수 있습니다.

### 1단계: Big Bang 수작업 배포 설계
> **Why:** 초기 인프라 구조를 단순화하여 빠르게 개발 환경을 세팅하고, 수작업 배포의 Pain Point를 명확히 식별합니다. <br>
> * [👉 **[상세] Big Bang 배포 아키텍처 및 절차 보러가기**](#)

* **배포 방식:** 개발자 PC → SFTP 파일 업로드 → EC2 접속 후 스크립트 실행
* **핵심 문제:** 배포 시 서비스 다운타임 발생, 휴먼 에러 위험 존재

### 2단계: CI 파이프라인 구축 설계
> **Why:** 협업 인원 증가로 인한 코드 충돌을 방지하고, 테스트 자동화를 통해 신뢰성 있는 빌드 산출물을 확보합니다. <br>
> * [👉 **[상세] CI 파이프라인 명세서 보러가기**](#)

* **도구:** GitHub Actions
* **주요 작업:** Code Checkout → Build (Gradle/NPM) → Test → Docker Image Build

### 3단계: CD 파이프라인 구축 설계
> **Why:** 잦은 배포 요구사항에 대응하고, 무중단 배포를 통해 사용자 경험을 저해하지 않으면서 최신 기능을 제공합니다. <br>
> * [👉 **[상세] CD 파이프라인 및 배포 전략 보러가기**](#)

* **배포 전략:** Rolling Update 또는 Blue/Green
* **기대 효과:** 버튼 클릭 한 번으로 배포 완료, 문제 발생 시 즉시 롤백

<br />

## 인프라 아키텍처 및 변천사

### 1. 현재 아키텍처 (Current Architecture)
> **[Version 1.0]** 현재 운영 중인 최종 아키텍처 구성도입니다.

![Architecture Diagram](https://placehold.co/600x400?text=Insert+Architecture+Diagram)

* **Network:** VPC 내 Public/Private Subnet 분리
* **Compute:** Bastion Host를 통한 보안 접근 제어
* **Database:** Private Subnet에 RDS 배치

### 2. 아키텍처 변천사 (History)
* **[Step 1] Big Bang:** 단일 EC2 (All-in-One), Public IP 직접 접근
* **[Step 2] CI 도입:** Docker Container 기반 환경 구성
* **[Step 3] CD 도입:** Load Balancer(ALB) 도입 및 Auto Scaling Group 구성

<br />

## 기술 스택 및 선정 이유
> **Context:** 우리 서비스의 트래픽 특성과 운영 비용 효율성을 고려한 선정입니다.

| 분류 | 기술 스택 | 선정 이유 (Why) | 대안 비교 (Trade-off) |
| :--- | :--- | :--- | :--- |
| **Compute** | AWS EC2 | 트래픽 예측이 어렵고 세밀한 OS 설정 필요 | **vs Lambda:** Cold Start 문제로 배제 |
| **Database** | MySQL 8.0 | 명확한 관계형 데이터 구조 및 트랜잭션 필요 | **vs MongoDB:** 데이터 정합성 보장 우선 |
| **CI/CD** | GitHub Actions | 별도 서버 구축 없이 Repo와 통합 용이 | **vs Jenkins:** 관리 포인트 증가로 배제 |
| **Storage** | AWS S3 | 이미지 파일의 높은 내구성 및 저렴한 비용 | **vs EBS:** 다중 서버 공유 불가 |

<br />

## 보안 및 네트워크 전략
> **Security Checklist**
> * [ ] 모든 DB는 Private Subnet에 격리되었는가?
> * [ ] Security Group은 최소 권한(Least Privilege) 원칙을 따르는가?

| 리소스 | Inbound Rule | Outbound Rule | 접근 허용 대상 |
| :--- | :--- | :--- | :--- |
| **Web Server** | 80(HTTP), 443(HTTPS) | All Traffic | Any (0.0.0.0/0) |
| **Database** | 3306(MySQL) | None | Web Server SG Only |
| **Bastion** | 22(SSH) | All Traffic | 관리자 IP Only |

<br />

## 모니터링 및 로깅
* **Metrics:** AWS CloudWatch (CPU, Memory, Disk I/O)
* **Logging:** Application Log는 CloudWatch Logs Agent로 수집
* **Alerting:** CPU 80% 이상 5분 지속 시 Discord/Slack 알림 발송

<br />

## 트러블 슈팅
> 인프라/배포 관련 장애 발생 및 해결 기록

| 날짜 | 장애 내용 (Issue) | 원인 (Root Cause) | 해결 방법 (Solution) |
| :--- | :--- | :--- | :--- |
| 202X.MM.DD | 배포 후 502 Bad Gateway | Nginx 설정 파일 문법 오류 | 롤백 후 설정 수정 재배포 |
| 202X.MM.DD | DB 연결 초과 에러 | 커넥션 풀 설정 미흡 | max_connection 값 상향 조정 |