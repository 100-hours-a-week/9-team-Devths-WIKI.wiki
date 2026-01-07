## ERDCloud
👉 [ERDCloud 링크](https://www.erdcloud.com/d/NyT4nhhqhXwbhRFQP)

## 공통 사항

- 테이블명 및 컬럼명: snake_case, 영문 소문자
- 기본키(PK): `id BIGINT AUTO_INCREMENT NOT NULL`
- 외래키(FK): `[참조테이블명]_id BIGINT NOT NULL`로 작성, FK 제약 조건 명시
    - 참조 테이블명은 기본적으로 복수형이지만 외래키에서 사용할 땐 단수형으로 작성
    - 의미적으로 필요한 경우 별도의 네이밍 추가(`follower_id`, `following_id` 등)
- 상태값을 가지는 컬럼: VARCHAR로 정의
    - `ENUM` 타입 미채택 이유 → 상태값 추가/변경/삭제 시 서비스 운영 도중 스키마 변경에 대한 부담
- 날짜/시간 컬럼
    - `created_at` : `DATETIME NOT NULL`, 엔티티 생성 시각
    - `updated_at` : `DATETIME NOT NULL`, 엔티티 수정 시각(엔티티 생성 시 동시 업데이트)
    - `deleted_at` : `DATETIME NULL`, 엔티티 삭제 시각(`is_deleted=true`로 변경된 시각), 삭제 정책에 활용
    - `TIMESTAMP` 타입 미채택 이유 → 데이터 입/출력 과정에서 UTC 자동 변환으로 인해 발생하는 DB 서버 타임존 의존성 제거 및 Year 2038 Problem 방지
- 인덱스: 자주 검색하거나 `JOIN`에 사용되는 컬럼에 인덱스 추가
- M:N(다대다) 연관 관계 : 별도의 매핑 테이블을 추가
    - JPA 구현의 복잡성 고려, 복합키가 아닌 대리키 방식 사용

## 회원

### users

<img width="795" height="243" alt="erd_users" src="https://github.com/user-attachments/assets/47e5e83c-2bbf-499c-a510-2057b28a7e6c" />

`users` 테이블: 구글 OAuth2로 우리 서비스에 가입한 회원의 정보를 저장하는 테이블

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `email`: 사용자의 구글 이메일, `VARCHAR`, `NOT NULL`, `UNIQUE`
    - 중복 가입을 방지
- `nickname`: 우리 서비스에서 사용할 닉네임, `VARCHAR`, `NOT NULL`, `UNIQUE`
    - 중복 닉네임을 방지
- `profile_image_url`: 우리 서비스에서 사용할 프로필 사진, `VARCHAR`, `NULL`, `DEFAULT NULL`
    - S3에 업로드 한 URL을 저장
- `role`: 회원의 권한, `VARCHAR`, `NOT NULL`, `DEFAULT 'USER'`
    - 권한 테이블 분리 대신 컬럼을 추가해 구현 복잡도 낮춤
- `created_at`: 가입 일시, `DATETIME`, `NOT NULL`
- `updated_at`: 회원정보 수정 일시, `DATETIME`, `NOT NULL`
- `is_deleted`: 회원 탈퇴 여부, `BOOLEAN`, `NOT NULL`, `DEFAULT FALSE`
    - Soft Delete 구현을 위한 Flag
- `deleted_at`: 회원 탈퇴 일시, `DATETIME`, `NULL`, `DEFAULT 0`
    - Soft Delete 구현을 위한 Flag 및 삭제 정책에 활용

### user_stats

<img width="651" height="116" alt="erd_user_stats" src="https://github.com/user-attachments/assets/2f5f4eb0-e0f5-4a37-bce4-efc54812bf7b" />

`user_stats` 테이블: 회원의 팔로워/팔로잉 수를 저장하는 테이블 → 추후 게시글 수, 댓글 수 등으로 확장 가능

**연관 관계**

`users` : `user_stats` = 1 : 1 (식별 관계)

**컬럼**

- `follower_count`: 회원을 팔로우하고 있는 사용자의 수, `INT UNSIGNED`, `NOT NULL`, `DEFAULT 0`
    - 쓰기 작업이 비교적 빈번한 컬럼을 `users` 테이블에서 분리, 동시성 제어와 확장성을 고려
- `following_count`: 회원이 팔로우하고 있는 사용자의 수, `INT UNSIGNED`, `NOT NULL`, `DEFAULT 0`
- `updated_at`: 회원 팔로우 수의 마지막 변경 시각, `DATETIME`, `NOT NULL`
    - 추후 캐싱과 동기화 전략 수립 시 필요

### user_interests

<img width="661" height="101" alt="erd_user_interests" src="https://github.com/user-attachments/assets/921e9432-bd9c-4975-a02b-85fdfac01e5b" />

`user_interests` 테이블: 회원가입/회원정보 수정 화면에서 설정한 개인별 관심 분야를 저장하는 테이블

**연관 관계**

`users` : `user_interests` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `user_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`, `UNIQUE(user_id, interest)`
    - 복합 유니크 인덱스 → 한 유저가 동일한 관심사를 중복해서 등록하는 것을 DB 차원에서 방지
- `interest`: 개인이 설정한 관심 분야, `VARCHAR`, `NOT NULL`
    - 반정규화(Denormalization) 적용 → 별도의 마스터 테이블을 두지 않고 텍스트를 컬럼에 바로 저장하여 `JOIN` 쿼리 제거
    - 관심 분야의 경우 내용 자체가 변경되는 경우(e.g. 백엔드 → BE)가 거의 없을 것이라고 판단, 불필요한 Relation을 추가하지 않았음
    - 추후 관심 분야 기능 고도화 시 정규화를 통한 확장 가능

### follows

<img width="991" height="123" alt="erd_follows" src="https://github.com/user-attachments/assets/7cfaad51-6b3a-4e2b-ba5a-7031f6b42754" />

`follows` 테이블: 회원 간 팔로우 정보를 저장하는 테이블

**연관 관계**

`users` : `follows` = 1 : N ( `users` 간의 M : N 연관 관계를 위한 매핑 테이블)

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
    - 대리키 전략 채택
- `follower_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`, `UNIQUE(follower_id, following_id)`
    - **팔로우를 하는 사람**이라는 의미를 명확하게 하기 위해 별도의 네이밍 사용
    - 복합 유니크 인덱스 → 동일한 유저가 같은 상대를 중복해서 팔로우하는 상황을 DB 차원에서 방지
    - `Index(follower_id, created_at DESC)` → 팔로잉 목록 조회 최적화용 인덱스
- `following_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
    - **팔로우를 받는 사람**이라는 의미를 명확하게 하기 위해 별도의 네이밍 사용
    - `Index(following_id, created_at DESC)` → 팔로워 목록 조회 최적화용 인덱스
- `created_at`: 팔로우 일시, `DATETIME`, `NOT NULL`

### social_accounts

<img width="1189" height="229" alt="erd_social_accounts" src="https://github.com/user-attachments/assets/a72cb432-f05a-4ac5-bc0c-a3e622ead6f5" />

`social_accounts` 테이블: 회원의 소셜 로그인 정보를 저장하는 테이블 → 추후 소셜 로그인 방식 추가를 고려

**연관 관계**

`users` : `social_accounts` = 1 : 1 (추후 1 : N으로 확장)

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `user_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
- `provider`: 소셜 로그인 제공자, `VARCHAR`, `NOT NULL`, `DEFAULT 'GOOGLE'`, `UNIQUE(provider, provider_user_id)`
    - 복합 유니크 인덱스 → `provider_user_id`는 하나의 플랫폼 안에서만 유일하므로 데이터의 논리적 구분을 위해 ID 제공자와 ID를 묶어 식별
    - 같은 사람이라도 소셜 로그인 방식이 다르면 다른 회원으로 취급
- `provider_user_id`: 소셜 로그인 고유 식별자, `VARCHAR`, `NOT NULL`
- `created_at`: 소셜 로그인 연동 일시, `DATETIME`, `NOT NULL`
- `access_token`: 소셜 로그인 제공자 측(현재는 구글)에서 발급한 액세스 토큰, `VARCHAR`, `NOT NULL`
    - 구글 캘린더의 리마인드 알람을 위해서 백그라운드에서도 작동해야 하므로 액세스 토큰을 서버 DB에 저장
    - 리프레시 토큰으로 매번 액세스 토큰을 요청하는 과정에서 낭비되는 구글 API 사용량 절약
- `refresh_token`: 소셜 로그인 제공자 측(현재는 구글)에서 발급한 리프레쉬 토큰, `VARCHAR`, `NOT NULL`
    - 반드시 암호화해서 저장
- `expires_at`: `access_token`의 만료 시각, `DATETIME`, `NOT NULL`

### user_tokens

<img width="748" height="168" alt="erd_user_tokens" src="https://github.com/user-attachments/assets/5618916a-0583-41f5-a198-1d043a0afd1e" />

`user_tokens` 테이블: 회원이 우리 서비스에서 발급받은 리프레쉬 토큰을 저장하는 테이블

**연관 관계**

`users` : `user_tokens` = 1 : N (다중 기기 로그인)

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `user_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
- `refresh_token`: 우리 서비스에서 사용자에게 발급한 리프레쉬 토큰, `VARCHAR`, `NOT NULL`, `UNIQUE`
    - 토큰의 물리적 저장을 통한 보안 통제권 확보 → 강제 로그아웃/다중 기기 관리
    - `UNIQUE` + `updated_at` ⇒ Refresh Token Rotation 지원을 위한 컬럼
- `created_at`: 리프레쉬 토큰 발급 일시, `DATETIME`, `NOT NULL`
- `expires_at`: 리프레쉬 토큰 만료 일시, `DATETIME`, `NOT NULL`
- `updated_at`: 리프레쉬 토큰 마지막 갱신 시점, `DATETIME`, `NOT NULL`
    - RTR 실행 시점을 기록
    - 미사용 기간 및 토큰 사용 시점 추적용 컬럼

## 캘린더

### calendar_events

<img width="816" height="355" alt="erd_calendar_events" src="https://github.com/user-attachments/assets/bc9b8317-89ca-430f-aa43-1cbae647126f" />

`calendar_events` 테이블: 구글 캘린더 API와 연동, 사용자의 일정 내용을 저장하는 테이블

**연관 관계**

`users` : `calendar_events` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `user_id`: `user` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
    - `Index(user_id, start_at, end_at)` → 사용자의 기간 내 일정 조회 성능 최적화용 인덱스
- `google_event_id`: 구글 이벤트 ID, `VARCHAR`, `NULL`, `UNIQUE`
    - 구글 캘린더 API에서 넘어오는 고유 식별자
    - 동일한 구글 일정의 중복 생성을 막고, `UPSERT` 로직 처리를 위한 `UNIQUE` 제약 추가
    - 서비스 내에서 직접 생성한 일정은 구글 API로부터 성공 응답을 받기 전까지 이벤트 ID가 없으므로 `NULL` 가능
- `stage`: 전형 단계, `VARCHAR`, `NOT NULL`
- `title`: 일정 이름, `VARCHAR`, `NOT NULL`
- `company_name`: 회사명, `VARCHAR`, `NOT NULL`
- `location`: 일정 수행 장소, `VARCHAR`, `NULL`
- `start_at`: 시작일시, `DATETIME`, `NOT NULL`
- `end_at`: 종료일시, `DATETIME`, `NOT NULL`
- `is_all_day`: 종일 여부, `BOOLEAN`, `NOT NULL`, `DEFAULT FALSE`
- `description`: 일정에 관한 상세 내용 또는 메모, `VARCHAR`, `NULL`
- `updated_at`: 일정의 마지막 수정 시각, `DATETIME`, `NOT NULL`
- `is_deleted`: 일정 삭제 여부, `BOOLEAN`, `NOT NULL`, `DEFAULT FALSE`
    - Soft Delete 구현을 위한 Flag
- `deleted_at`: 일정 삭제 일시, `DATETIME`, `NULL`, `DEFAULT 0`
    - Soft Delete 구현을 위한 Flag

### event_tags

<img width="630" height="103" alt="erd_event_tags" src="https://github.com/user-attachments/assets/a2a0262b-6949-4a1b-88bb-c94edde7aee5" />

`event_tags` 테이블: 캘린더에 등록된 일정과 해당 일정의 태그를 매핑하는 테이블

**연관 관계**

`calendar_events` : `event_tags` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `event_id`: `calendar_events` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
- `name`: 태그 내용, `VARCHAR`, `NOT NULL`
    - `Index(name)` → 사용자가 원하는 태그의 일정만 필터링할 때 성능 최적화용 인덱스

### event_reminders

<img width="894" height="191" alt="erd_event_reminders" src="https://github.com/user-attachments/assets/98c676db-806e-480a-a3f3-8d61cde6e49d" />

`event_reminders` 테이블: 캘린더의 등록된 일정의 알림 정보가 저장되는 테이블

**연관 관계**

`calendar_events` : `event_reminders` = 1 : 1

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `event_id`: `calendar_events` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
- `remind_unit`: 일정 알림 시간의 단위(분, 시, 일 등), `VARCHAR`, `NOT NULL`
- `remind_value`: 일정 알림 시간의 크기(30, 1, 24 등), `INT`, `NOT NULL`
    - 단위와 값의 분리 → 구글 캘린더 API의 외부 규격과 호환성 및 UI/UX에서의 유연함 확보
- `notify_at`: 시간의 단위+값을 바탕으로 계산된 일정 알림 예정 시간, `DATETIME`, `NOT NULL`
    - 선행 계산 로직을 통해 단순 비교 조회를 가능하게 함
    - `Index(notify_at, is_sent)` → 알림 발송 워커가 실행할 쿼리 최적화용 인덱스
- `is_sent`: 일정 알림 발송 여부, `BOOLEAN`, `NOT NULL`, `DEFAULT FALSE`
- `created_at`: 일정 알림 생성 시간, `DATETIME`, `NOT NULL`

### todos

<img width="736" height="190" alt="erd_todos" src="https://github.com/user-attachments/assets/a6d6aeb9-cfbc-460c-88f5-39281b163833" />

`todos` 테이블: 사용자의 To-Do 정보가 저장되는 테이블

**연관 관계**

`users` : `todos` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `user_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
    - `Index(user_id, target_date)` → 사용자가 선택한 날짜의 할 일을 조회하는 쿼리 최적화용 인덱스
- `content`: 할 일 내용, `VARCHAR`, `NOT NULL`
- `is_completed`: 할 일 완료 여부, `BOOLEAN`, `NOT NULL`, `DEFAULT FALSE`
- `target_date`: 할 일 날짜, `DATE`, `NOT NULL`
    - 해당 기능 기획 의도가 ‘오늘 할 일’이므로 시간 정보가 없는 `DATE` 타입 선택
- `created_at`: 할 일 생성일자, `DATETIME`, `NOT NULL`
    - 2차 정렬 기준 : 할 일 생성 순서
- `updated_at`: 할 일 수정일자, `DATETIME`, `NOT NULL`

## 게시판

### posts

<img width="937" height="312" alt="erd_posts" src="https://github.com/user-attachments/assets/9c7bd97f-4db7-4219-b550-916b7a6dff4f" />

`posts` 테이블: 게시글 정보가 저장되는 테이블

**연관 관계**

`users` : `posts` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `user_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
    - `Index(user_id, is_deleted)` → 내가 작성한 글 조회 쿼리 최적화용 인덱스
- `title`: 게시글 제목, `VARCHAR`, `NOT NULL`
- `content`: 게시글 내용, `LONGTEXT`, `NOT NULL`
    - 게시글 본문(마크다운)을 저장하기 위해 `LONGTEXT` 채택
- `like_count`: 좋아요수, `INT UNSIGNED`, `NOT NULL`, `DEFAULT 0`
    - 반정규화(Denormalization) 적용 → 별도의 테이블에서 매번 `COUNT` 쿼리로 집계하지 않고 읽기 성능을 향상하기 위함
    - 좋아요수 기준 정렬 로직이 존재하기 때문에 쿼리 최적화를 위해 컬럼으로 관리
    - 게시글은 주로 리스트로 조회 → 좋아요수가 별도의 테이블에 존재한다면 게시글 수만큼 `JOIN` 쿼리가 발생해야 하므로 성능 저하 우려
    - 게시글 데이터의 수명 주기 → 게시글은 보통 작성 직후에만 좋아요수가 빠르게 변하고 그 이후에는 거의 Read-Only처럼 동작
- `comment_count`: 댓글수, `INT UNSIGNED`, `NOT NULL`, `DEFAULT 0`
    - 반정규화(Denormalization) 적용 → 별도의 테이블에서 매번 `COUNT` 쿼리로 집계하지 않고 읽기 성능을 향상하기 위함
    - 게시글은 주로 리스트로 조회 → 댓글수가 별도의 테이블에 존재한다면 게시글 수만큼 `JOIN` 쿼리가 발생해야 하므로 성능 저하 우려
    - 게시글 데이터의 수명 주기 → 게시글은 보통 작성 직후에만 댓글수가 빠르게 변하고 그 이후에는 거의 Read-Only처럼 동작
- `share_count`: 공유수, `INT UNSIGNED`, `NOT NULL`, `DEFAULT 0`
- `created_at`: 게시글 작성 시각, `DATETIME`, `NOT NULL`
- `updated_at`: 게시글 수정 시각, `DATETIME`, `NOT NULL`
- `is_deleted`: 게시글 삭제 여부, `BOOLEAN`, `NOT NULL`, `DEFAULT FALSE`
    - `Index(is_deleted, title)` → 제목 검색 쿼리 최적화용 인덱스
    - `Index(is_deleted, created_at DESC)` → 최신순 조회(기본 피드) 쿼리 최적화용 인덱스
    - `Index(is_deleted, like_count DESC)` → 인기글 조회 쿼리 최적화용 인덱스
- `deleted_at`: 게시글 수정 시각, `DATETIME`, `NULL`, `DEFAULT NULL`

### post_tags

<img width="739" height="111" alt="erd_post_tags" src="https://github.com/user-attachments/assets/69269eed-c629-4a92-9574-16a17004733d" />

`post_tags` 테이블: 게시글과 해당 게시글의 태그를 매핑하는 테이블

**연관 관계**

`posts` : `post_tags` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `post_id`: `posts` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`, `UNIQUE(post_id, tag_name)`
    - 복합 유니크 인덱스 → 한 게시글에 똑같은 태그가 중복 저장되는 것을 DB 차원에서 방지
- `tag_name`: 게시글 태그 내용, `VARCHAR`, `NOT NULL`
    - 게시글 태그의 경우 현재 서비스 스펙에서는 사용자에게 고정된 값들을 제공해줌
    - 반정규화(Denormalization) 적용 → 별도의 마스터 테이블을 두지 않고 텍스트를 컬럼에 바로 저장하여 `JOIN` 쿼리 제거
    - 추후 태그 기능 고도화 시 정규화를 통한 확장 가능
    - `Index(tag_name)` → 원하는 태그의 글만 조회하는 쿼리 최적화용 인덱스

### post_attachments

<img width="612" height="134" alt="erd_post_attachments" src="https://github.com/user-attachments/assets/2a77bf09-b9f2-4690-89d8-7268b3ecb0d4" />

`post_attachments` 테이블: 게시글에 첨부된 파일 정보가 저장되는 테이블

**연관 관계**

`posts` : `post_attachments` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `post_id`: `posts` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
    - `Index(post_id, sort_order)` → 게시글에 첨부된 파일을 순서대로 조회하기 위한 쿼리 최적화용 인덱스
- `original_name`: 사용자가 첨부한 실제 파일명, `VARCHAR`, `NOT NULL`
    - UX 관점 → 사용자가 파일을 다시 다운로드하거나, UI에 파일 이름을 띄워줄 때는 원래 파일명으로 보여야 함
- `file_url`: 실제 파일이 저장된 S3의 전체 경로, `VARCHAR`, `NOT NULL`
- `mime_type`: 첨부 파일의 형식, `VARCHAR`, `NOT NULL`
    - 프론트엔드 최적화 → 클라이언트가 파일을 다운로드하기 전 적절한 아이콘/뷰어를 띄워줄 수 있게 함
- `file_size`: 첨부 파일 크기, `BIGINT`, `NOT NULL`

### comments

<img width="1026" height="257" alt="erd_comments" src="https://github.com/user-attachments/assets/8030ec06-153a-4a0f-a4b6-334bf33f0902" />

`comments` 테이블: 게시글에 작성된 댓글 및 답글 정보가 저장되는 테이블

**연관 관계**

`posts` : `comments` = 1 : N

`users` : `comments` = 1 : N

`comments` : `comments(답글)` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `post_id`: `posts` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
    - `Index(post_id, parent_id ASC, created_at ASC)` → 게시물에 작성된 댓/답글 조회 쿼리 최적화용 인덱스
- `user_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
- `parent_id`: `comments` 테이블을 참조하는 외래키(FK), `BIGINT`, `NULL`, `DEFAULT NULL`
    - **원댓글**이라는 의미를 명확하게 하기 위해 별도의 네이밍 사용
    - 자기 자신을 참조하는 재귀적 관계
    - 해당 값이 `NULL`이면 최상위 부모 댓글(원댓글), 값이 있으면 해당 댓글에 달린 답글
- `content`: 댓글 내용, `VARCHAR`, `NOT NULL`
- `created_at`: 댓글 작성일자, `DATETIME`, `NOT NULL`
- `updated_at`: 댓글 작성일자, `DATETIME`, `NOT NULL`
- `is_deleted`: 댓글 삭제여부, `BOOLEAN`, `NOT NULL`, `DEFAULT FALSE`
- `deleted_at`: 댓글 삭제일자, `DATETIME`, `NULL`, `DEFAULT NULL`

### likes

<img width="727" height="113" alt="erd_likes" src="https://github.com/user-attachments/assets/4921b54c-5d95-45e2-a410-44a0162b1390" />

`likes` 테이블: 게시물의 좋아요 정보가 저장되는 테이블

**연관 관계**

`posts` : `likes` = 1 : N

`users` : `likes` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `post_id`: `posts` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`, `UNIQUE(post_id, user_id)`
    - 복합 유니크 인덱스 → 동일한 사용자가 동일한 게시물에 중복으로 좋아요를 누르는 현상 방지
- `user_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`

## 챗봇

### ai_chat_rooms

<img width="1230" height="272" alt="erd_ai_chat_rooms" src="https://github.com/user-attachments/assets/854652fe-0302-4ca2-b040-5b0b0cc9ecf2" />

`ai_chat_rooms` 테이블: AI 챗봇과의 채팅방 정보가 저장되는 테이블

**연관 관계**

`users` : `ai_chat_rooms` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `user_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
    - `Index(user_id, is_deleted, updated_at DESC)` → 사용자의 삭제되지 않은 채팅방을 최신순으로 조회하는 쿼리를 최적화하는 용도의 인덱스
- `room_uuid`: AI 서버 및 벡터 DB와 공유할 고유 키, `VARCHAR`, `NOT NULL`, `UNIQUE`
    - 임베딩 벡터의 메타데이터에 해당 키가 들어감
- `title`: AI 요약으로 들어가는 채팅방 제목, `VARCHAR`, `NULL`, `DEFAULT NULL`
- `created_at`: AI 채팅방 생성일, `DATETIME`, `NOT NULL`
- `updated_at`: 마지막 채팅일자, `DATETIME`, `NOT NULL`
- `is_deleted`: AI 채팅방 삭제여부, `BOOLEAN`, `NOT NULL`, `DEFAULT FALSE`
- `deleted_at`: AI 채팅방 삭제일자, `DATETIME`, `NULL`, `DEFAULT NULL`

### ai_chat_messages

<img width="1018" height="206" alt="erd_ai_chat_messages" src="https://github.com/user-attachments/assets/8cbc9867-1820-4100-88ec-410991c78c13" />

`ai_chat_messages` 테이블: 사용자가 챗봇과 나눈 메시지들이 저장되는 테이블

**연관 관계**

`ai_chat_rooms` : `ai_chat_messages` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `room_id`: `ai_chat_rooms` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
    - `Index(room_id, id ASC)` → 특정 방의 대화 흐름(순서) 복원을 최적화하는 인덱스
    - `created_at`이 아닌 `id`를 인덱스로 사용한 이유 → 유니크한 값이 보장되어 정렬 불일치 문제 방지
- `role`: 채팅 메시지를 보낸 주체, `VARCHAR`, `NOT NULL`
- `content`: 채팅 내용, `LONGTEXT`, `NOT NULL`
    - 매우 길어질 수 있는 AI 챗봇 답변의 특성을 고려하여 `LONGTEXT` 채택
- `created_at`: 챗봇 메시지 생성일자, `DATETIME`, `NOT NULL`
- `type`: 메시지의 종류, `VARCHAR`, `NOT NULL`
- `metadata`: 챗봇 응답의 메타 데이터, `JSON`, `NULL`, `DEFAULT NULL`

### ai_chat_attachments

<img width="859" height="308" alt="erd_ai_chat_attachments" src="https://github.com/user-attachments/assets/916ca7ff-fc6f-47fa-bbd5-3bcdcc9a5627" />

`ai_chat_attachments` 테이블: AI 채팅에 사용자가 첨부한 파일들의 정보가 저장되는 테이블

**연관 관계**

`ai_chat_messages` : `ai_chat_attachments` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `room_id`: `ai_chat_rooms` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
    - `Index(room_id)` → 채팅방별 첨부파일 조회 성능 최적화용 인덱스
- `message_id`: `ai_chat_messages` 테이블을 참조하는 외래키(FK), `BIGINT`, `NULL`, `DEFAULT NULL`
    - `Index(message_id)` → 메시지별 첨부파일 조회 성능 최적화용 인덱스
- `original_name`: 사용자가 업로드한 원본 파일명, `VARCHAR`, `NULL`, `DEFAULT NULL`
- `file_url`: 파일이 저장된 S3 경로, `VARCHAR`, `NULL`, `DEFAULT NULL`
- `type`: 파일의 확장자, `VARCHAR`, `NULL`, `DEFAULT NULL`
- `category`: 첨부 파일의 카테고리(이력서, 포트폴리오, 채팅 첨부 등등), `VARCHAR`, `NOT NULL`
- `raw_text`: 입력 텍스트, `LONGTEXT`, `NULL`, `DEFAULT NULL`
- `file_size`: 파일의 용량(Byte 단위), `BIGINT`, `NOT NULL`
- `created_at`: 파일 첨부 시각, `DATETIME`, `NOT NULL`
- `is_deleted`: 첨부파일 삭제 여부, `BOOLEAN`, `NOT NULL`, `DEFAULT FALSE`
- `deleted_at`: 첨부파일 삭제 일자, `DATETIME`, `NULL`, `DEFAULT NULL`

### ai_chat_interview

<img width="716" height="207" alt="erd_ai_chat_interview" src="https://github.com/user-attachments/assets/4bed1fd2-c7f8-42cd-9041-5d196bd66385" />

`ai_chat_interview` 테이블: AI의 모의 면접 세션에 관한 정보가 저장되는 테이블

**연관 관계**

`ai_chat_rooms` : `ai_chat_interview` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `room_id`: `ai_chat_rooms` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
    - `Index(room_id)` → 채팅방별 면접 진행 여부 조회 성능 최적화용 인덱스
- `interview_type`: 면접 종류(인성/기술), `VARCHAR`, `NOT NULL`
- `current_question_count`: 현재까지 진행된 질문 수, `INT`, `NOT NULL`, `DEFAULT 0`
- `status`: 면접 진행 상태(진행 중, 완료), `VARCHAR`, `NOT NULL`, `DEFAULT 'IN_PROGRESS'`
- `total_feedback`: 종합 피드백, `LONGTEXT`, `NULL`, `DEFAULT NULL`
- `score`: 점수, `INT`, `NULL`, `DEFAULT NULL`
- `created_at`: 면접 시행 일자, `DATETIME`, `NOT NULL`
- `updated_at`: 면접 진행 상태 변경 일자, `DATETIME`, `NULL`, `DEFAULT NULL`

## 알림

### notifications

<img width="1175" height="340" alt="erd_notifications" src="https://github.com/user-attachments/assets/634b895a-8178-4ead-b521-0145fb6e12f5" />

`notifications` 테이블: 서비스에서 제공되는 알림 정보가 저장되는 테이블

**연관 관계**

`users`(recipient) : `notifications` = 1 : N

`users`(sender) : `notifications` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `recipient_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
    - **알림을 받는 사람**이라는 의미를 명확하게 하기 위해 별도의 네이밍 사용
    - `Index(recipient_id, created_at DESC)` → 알림 센터 목록 조회용 인덱스
    - `Index(recipient_id, is_read)` → 알림 읽음 처리 최적화용 인덱스
- `sender_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NULL`
    - **알림을 보낸 사람**이라는 의미를 명확하게 하기 위해 별도의 네이밍 사용
    - 시스템 알림인 경우 `NULL`
- `category`: 알림 종류 필터링을 위한 카테고리, `VARCHAR`, `NOT NULL`
- `type`: 렌더링 로직 분기용 알림 타입, `VARCHAR`, `NOT NULL`
- `content`: 알림 내용, `VARCHAR`, `NOT NULL`
- `target_path`: 알림 클릭 시 이동할 경로, `VARCHAR`, `NOT NULL`
- `resource_id`: 알림의 원천이 되는 참조 데이터 ID, `BIGINT`, `NOT NULL`
- `is_read`: 알림 읽음 여부, `BOOLEAN`, `NOT NULL`, `DEFAULT FALSE`
- `created_at`: 알림 생성일자, `DATETIME`, `NOT NULL`
- `is_deleted`: 알림 삭제 여부, `BOOLEAN`, `NOT NULL`, `DEFAULT FALSE`
- `deleted_at`: 알림 삭제일자, `DATETIME`, `NULL`, `DEFAULT NULL`

### fcm_tokens

<img width="936" height="264" alt="erd_fcm_tokens" src="https://github.com/user-attachments/assets/4ba348de-77ec-4e3e-8859-2959406b8a87" />

`fcm_tokens` 테이블: 실시간 푸시 알림을 위한 사용자의 기기 정보가 저장되는 테이블

**연관 관계**

`users` : `fcm_tokens` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `user_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
    - `Index(user_id)` → 사용자 검색 최적화용 인덱스
- `token`: 푸시 알림 발송을 위한 FCM 단말기 토큰, `VARCHAR`, `NOT NULL`, `UNIQUE`
- `device_type`: 플랫폼별 payload 분기를 위한 기기 타입, `VARCHAR`, `NOT NULL`
- `device_id`: 특정 기기 식별을 위한 고유값(UUID), `VARCHAR`, `NOT NULL`
- `is_active`: 알림 활성 여부, `BOOLEAN`, `NOT NULL`, `DEFAULT TRUE`
- `last_used_at`: 마지막 푸시 알림 발송 성공 시점, `DATETIME`, `NULL`
    - 오랫동안 사용되지 않은 토큰을 정리하기 위한 컬럼
    - `Index(last_used_at)` → 오래된 토큰 지우기 쿼리 최적화용 인덱스
- `created_at`: 기기 등록 시각(FCM 토큰 등록 시각), `DATETIME`, `NOT NULL`
- `updated_at`: FCM 토큰이 마지막으로 변경된 시각, `DATETIME`, `NOT NULL`

## 실시간 채팅

### chat_rooms

<img width="1090" height="307" alt="erd_chat_rooms" src="https://github.com/user-attachments/assets/ef0116e7-3211-4f62-8c2a-b93563b54ec4" />

`chat_rooms` 테이블: 현재 생성되어 있는 개인/그룹 채팅방의 정보가 저장되는 테이블

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `type`: 채팅방 타입 구분용, `VARCHAR`, `NOT NULL`
    - `Index(type, current_count DESC)` → 인기 탭 채팅방 조회 쿼리 최적화용 인덱스
- `title`: 채팅방 제목, `VARCHAR`, `NULL`
- `cover_image_url`: 채팅방 커버 이미지, `VARCHAR`, `NULL`
- `tag`: 채팅방 태그, `VARCHAR`, `NULL`
    - `Index(tag)` → 채팅방 태그 검색 최적화용 인덱스
- `current_count`: 현재 채팅방 인원, `INT UNSIGNED`, `NOT NULL`, `DEFAULT 1`
- `last_message_content`: 마지막으로 수신한 메시지, `TEXT`, `NULL`
- `last_message_at`: 마지막으로 메시지를 수신한 시각, `DATETIME`, `NULL`
    - `Index(last_message_at DESC)` → 사용자가 참여 중인 개인, 그룹 채팅방 조회 쿼리 최적화용 인덱스
- `invite_code`: 초대 코드, `VARCHAR`, `NOT NULL`, `UNIQUE`
- `created_at`: 방 생성일, `DATETIME`, `NOT NULL`
- `is_deleted`: 방 삭제 여부, `BOOLEAN`, `NOT NULL`, `DEFAULT FALSE`
- `deleted_at`: 방 삭제 시각, `DATETIME`, `NULL`, `DEFAULT NULL`

### chat_members

<img width="862" height="196" alt="erd_chat_members" src="https://github.com/user-attachments/assets/7853b6e7-a470-41e5-bcd3-95f8bbcdc88e" />

`chat_members` 테이블: 채팅방에 대한 사용자별 참여 정보가 저장되는 테이블

**연관 관계**

`chat_rooms` : `chat_members` = 1 : N

`users` : `chat_members` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `room_id`: `chat_rooms` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`, `UNIQUE(room_id, user_id)`
    - 복합 유니크 인덱스 → 해당 방의 참여자 조회 최적화용 인덱스 및 중복 참여 방지
- `user_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
    - `Index(user_id, room_id)` → 사용자가 참여한 채팅방 목록 조회 쿼리 최적화용 인덱스
- `room_name`: 개인화된 방 제목, `VARCHAR`, `NULL`
- `last_read_msg_id`: 마지막으로 읽은 메시지의 ID, `BIGINT`, `NULL`
- `is_alarm_on`: 알림 설정, `BOOLEAN`, `NOT NULL`, `DEFAULT TRUE`
- `joined_at`: 채팅방 입장일, `DATETIME`, `NOT NULL`

### chat_messages

<img width="747" height="215" alt="erd_chat_messages" src="https://github.com/user-attachments/assets/0c12d904-017f-4f28-bb63-3f1e4c553040" />

`chat_messages` 테이블: 채팅방에서 주고받은 메시지 정보가 저장되는 테이블

**연관 관계**

`chat_rooms` : `chat_messages` = 1 : N

`users`(sender) : `chat_messages` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `room_id`: `chat_rooms` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
    - `Index(room_id, id DESC)` → 가장 최근 메시지 불러오기 최적화용 인덱스
    - `created_at` 대신 `id`로 정렬 → 메시지 생성 순서 보장 가능 + 유니크
- `sender_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NULL`
    - **메시지를 보낸 사람**이라는 의미를 명확하게 하기 위해 별도의 네이밍 사용
    - 시스템 메시지인 경우 `NULL`
- `type`: 메시지 유형, `VARCHAR`, `NOT NULL`
- `content`: 메시지 내용, `TEXT`, `NOT NULL`
- `created_at`: 메시지 전송 시각, `DATETIME`, `NOT NULL`
- `is_deleted`: 메시지 삭제 여부, `BOOLEAN`, `NOT NULL`, `DEFAULT FALSE`
- `deleted_at`: 메시지 삭제 시각, `DATETIME`, `NULL`, `DEFAULT NULL`

### chat_attachments

<img width="691" height="218" alt="erd_chat_attachments" src="https://github.com/user-attachments/assets/1480e274-799c-45dd-a5cf-2006aa459482" />

**연관 관계**

`chat_messages` : `chat_attachments` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `message_id`: `chat_messages` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`
    - `Index(message_id)` → 메시지별 첨부파일 조회 성능 최적화용 인덱스
- `original_name`: 사용자가 업로드한 원본 파일명, `VARCHAR`, `NOT NULL`
- `file_url`: 파일이 저장된 S3 경로, `VARCHAR`, `NOT NULL`
- `type`: 파일의 유형, `VARCHAR`, `NOT NULL`
- `file_size`: 파일의 용량(Byte 단위), `BIGINT`, `NOT NULL`
- `created_at`: 파일 첨부 시각, `DATETIME`, `NOT NULL`
- `is_deleted`: 첨부파일 삭제 여부, `BOOLEAN`, `NOT NULL`, `DEFAULT FALSE`
- `deleted_at`: 첨부파일 삭제 일자, `DATETIME`, `NULL`, `DEFAULT NULL`

### chat_search_history

<img width="859" height="123" alt="erd_chat_search_history" src="https://github.com/user-attachments/assets/a216b36b-9693-40ba-bbbe-9f32aa17859c" />

`chat_search_history` 테이블: 사용자의 채팅방 검색 기록을 저장하는 테이블

**연관 관계**

`users` : `chat_search_history` = 1 : N

**컬럼**

- `id`: 식별자 및 기본키(PK), `BIGINT`, `NOT NULL`, `AUTO_INCREMENT`
- `user_id`: `users` 테이블을 참조하는 외래키(FK), `BIGINT`, `NOT NULL`, `UNIQUE(user_id, keyword)`
    - 복합 유니크 인덱스 → 중복 저장 방지(Upsert)
    - `Index(user_id, created_at DESC)` → 사용자 최근 검색어 조회 최적화용 인덱스
- `keyword`: 검색 키워드, `VARCHAR`, `NOT NULL`
- `created_at`: 검색 시점, `DATETIME`, `NOT NULL`