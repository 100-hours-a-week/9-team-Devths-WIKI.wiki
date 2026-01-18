# **배경 (Background)**

### 프로젝트 목표

- 사용자와 사용자 간의 대화가 지연 없이 이어질 수 있도록 WebSocket(STOMP) 기반 실시간 메시징을 제공한다.
- 채팅 서비스에서 기대하는 필수 UX(채팅방 목록, 메시지 이력 페이징, 읽음 처리, 알림 on/off, 메시지 삭제)를 제공하여 기능의 신뢰성과 사용성을 보장한다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## 공통 인증/인가

### 인증

- 모든 HTTP API는 `Authorization: Bearer {accessToken}`
- Spring Security FilterChain에서 검증
    - `JwtAuthenticationFilter#doFilterInternal()`
    - 성공 시 `SecurityContextHolder.getContext().setAuthentication(authentication)`
- 실패 시 `AuthenticationEntryPoint`에서 401

### 인가(방 접근 권한)

- **해당 방의 참여자(chat_members)에 현재 유저가 존재해야 함**
- 공통 체크 메서드:
    - `ChatAuthorizationService#validateMember(roomId, userId)`
        - 내부에서 `chatMemberRepository.existsByRoomIdAndUserId(roomId, userId)` 사용
        - false면 403 `"인가 실패: 해당 채팅방에 접근 권한이 없습니다."`

## 레이어/클래스 구성

### Controller

- `ChatRoomController`
- `ChatMessageController`

### Service

- `ChatRoomService`
- `ChatMemberService`
- `ChatMessageService`
- `ChatAuthorizationService`

### Repository

- `ChatRoomRepository`
- `ChatMemberRepository`
- `ChatMessageRepository`
- `ChatSearchHistoryRepository`

## 데이터베이스 스키마(ERD)

https://www.erdcloud.com/d/NyT4nhhqhXwbhRFQP

### 주요 테이블

`chat_rooms`

- 채팅방 메타 데이터
- `type(PRIVATE|GROUP)`, `title`, `tag`, `current_count`, `last_message_content`, `last_message_at`, `invite_code`, soft delete(`is_deleted`, `deleted_at`)

`chat_members`

- “유저가 특정 방에 참여” 관계 + 개인 설정(방이름/알림/읽음)
- Unique(room_id, user_id)
- 개인화 필드:
    - `room_name` : 유저별 채팅방 별칭
    - `last_read_msg_id` : 읽음 포인터
    - `is_alarm_on` : 방 알림 on/off
    - `joined_at` : 입장 시각(입장 이전 메시지 숨김 정책 가능)

`chat_messages`

- 방 메시지 로그(soft delete)
- `sender_id`는 NULL 가능 → SYSTEM 메시지
- `type(TEXT|IMAGE|SYSTEM...)`, `content`, `created_at`, `is_deleted`, `deleted_at`

`chat_search_history`

- 채팅방 검색 키워드 히스토리
- Unique(user_id, keyword)

## API 명세 (API Specification)

https://docs.google.com/spreadsheets/d/1AsVVNAScY2LcECVPUTbqXE58QLbRbzccSAv-vZw9pOA/edit?gid=34639737#gid=34639737

## 참여 채팅방 목록 조회

`GET /api/chatrooms?size=n&cursor=k&type={type}`

### 목적

- 로그인 사용자가 참여 중인 채팅방 목록을 커서 기반으로 조회

### 파라미터

- `type` (default PRIVATE)
- `size` (default 10)
- `cursor`
    - PRIVATE/GROUP: `DATETIME` (예: `last_message_at` 기준)
    - POPULAR: `Int`

### 상세 구현

- 인증: FilterChain에서 JWT 검증
    1. 실패 시 401
- 요청 파라미터 검증
    - `size` <= 0 → 400
    - `type` enum 파싱 실패 → 400
    - `cursor`가 DATETIME 파싱 실패 → 400
- 목록 조회 쿼리
    - 핵심은 `chat_members`로 “내가 속한 방” 필터링 후 `chat_rooms` 조인
    - 정렬: 최신 대화가 있는 방이 먼저 → `chat_rooms.last_message_at DESC, chat_rooms.id DESC`
    - 커서 페이징:
        - cursor가 있을 때: `last_message_at < cursor` 조건(동일시각 tie-breaker는 `id < lastRoomId`
- Repository 메서드
    - JPQL/QueryDSL로 구현 (조인 + 커서)
    - `limitPlusOne = size + 1`로 조회 후 `hasNext` 계산
- DTO 매핑
    - `title`:
        - `chat_rooms.title`이 “상대방 이름 표시”라고 되어 있음
        - 방 제목이 nullable 이므로, PRIVATE 방 생성 시 `chat_rooms.title`을 상대 닉네임으로 저장
    - `lastMessageContent`, `lastMessageAt`, `currentCount`, `tag`는 `chat_rooms`에서 그대로
- 응답
    - 200, cursor는 이번 페이지 마지막 원소의 lastMessageAt

## 새로운 채팅방 생성

`POST /api/chatrooms`

### 목적

- PRIVATE 또는 GROUP 채팅방 생성 + 참여자(chat_members) 생성

### 요청

- `type` (필수)
- `userIds` (필수): 초대할 유저 목록
- `title`, `tag` (선택)

### 상세 구현

- 인증 → 실패 시 401
- 요청 바디 검증
    - type enum 파싱 실패 → 400
    - `userIds` null/empty → 400
    - PRIVATE:
        - `userIds.size == 1` 강제 (아니면 400)
        - 자기 자신만 넣은 케이스 방지(400)
    - GROUP:
        - `userIds.size >= 1` 허용(생성자 포함 총 인원은 +1)
- PRIVATE의 경우 두 유저 간 방은 1개만
    - 현재 유저와 상대 유저가 둘 다 포함된 room을 찾는다:
        - `chat_rooms.type = PRIVATE`
        - `chat_rooms.is_deleted = false`
        - `chat_members`에서 room_id 그룹핑하여 user_id가 두 명 모두 포함된 room_id를 찾음
    - 이미 존재하면 기존 roomId 반환
- inviteCode 생성
    - `chat_rooms.invite_code`는 Unique
    - 생성 알고리즘: 랜덤 8~10자 영숫자
    - 충돌 시 재시도
- chat_rooms 저장
    - `ChatRoom` 생성 후 save
        - type, title, tag, invite_code, created_at
        - current_count 초기값:
            - `current_count = userIds.size + 1`로 세팅
- chat_members 저장
    - 생성자 포함 전체 참여자 userId 목록 만들기:
        - `Set<Long> allUserIds = {currentUserId} ∪ userIds`
    - 각 유저에 대해 `ChatMember(roomId, userId, joinedAt=now, isAlarmOn=true, lastReadMsgId=null, roomName=null)`
    - bulk save:
        - `chatMemberRepository.saveAll(members)`
- 응답(201)
    - roomId, type, title, inviteCode, createdAt

## 채팅방 상세 정보 조회

`GET /api/chatrooms/{roomId}`

### 목적

- 채팅방 기본 정보 + 현재 유저의 개인 설정(알림/개인 방이름) + 최근 이미지 4장

### 상세 구현

- 인증 → 실패 시 401
- PathVariable 검증
    - roomId 파싱 실패 또는 <=0 → 400
- 방 조회
    - `chatRoomRepository.findByIdAndIsDeletedFalse(roomId)`
    - 없으면 404 `"해당 채팅방을 찾을 수 없습니다."`
- 인가(참여 여부)
    - `chatMemberRepository.findByRoomIdAndUserId(roomId, currentUserId)`
    - 없으면 403
- 응답 데이터 구성
    - room 공통: id, type, title, inviteCode, createdAt
    - 개인 설정: `chat_member.is_alarm_on`, `chat_member.room_name`
- recentImages 조회
    - files(공통) 테이블에
        - `refType = CHATROOM`
        - `refId = roomId`
        - `mimeType like 'image/%'`
        - `createdAt desc limit 4`
    - 반환 DTO: attachmentId(fileId), s3Key, originalName, createdAt

## 채팅방 참여자 조회

`GET /api/chatrooms/{roomId}/members?size=n&lastId=k`

### 목적

- 참여자 목록을 `chat_members.id` 커서로 페이징

### 상세 구현

- 인증 → 401
- roomId/size/lastId 검증 → 실패 시 400
- 방 존재 확인 + 참여자인지 확인(403/404)
- 404/403의 우선순위:
    - 방이 없으면 404, 있으면 멤버십 없을 때 403
- 총 참여자 수 조회
    - `chatMemberRepository.countByRoomId(roomId)`
- 목록 조회
    - 정렬: `chat_members.id ASC`
- 유저 프로필 조인/조회
    - 응답에 nickname/profileImageUrl이 있으니 user 테이블이 필요
    - 방식 2가지:
        - join fetch로 한 번에 가져오기
        - 또는 userIds 모아서 `userRepository.findAllByIdIn(userIds)`로 배치 조회
- `isMe = (member.userId == currentUserId)`
- 응답 200
    - `nextCursor`: 마지막 원소의 memberId
    - `hasNext`: size+1 조회로 계산

## 채팅방 이름 수정(개인 설정)

`PUT /api/chatrooms/{roomId}`

### 상세 구현

- 인증 → 실패 시 401
- roomId 검증 → 유효한 값이 아닐 시 400, 존재하지 않는 방일 시 404
- 참여자인지 조회
    - `chatMemberRepository.findByRoomIdAndUserId(roomId, currentUserId)`
    - 방 없으면 404, 방은 있는데 멤버 아니면 403
- 길이 제한: `VARCHAR(10)` → 10자 초과면 400
- 업데이트
    - 변경감지:
        - `chatMember.changeRoomName(roomName)`
    - 벌크 업데이트:
        - `chatMemberRepository.updateRoomName(roomId, userId, roomName)`
1. 200 반환

## 채팅방 알림 켜기/끄기

`PATCH /api/chatrooms/{roomId}`

### 상세 구현

- 인증 → 실패 시 401
- roomId/isAlarmOn 검증 → 400/404
- 참여자 여부 확인 → 403
- 업데이트
    - `chatMember.setAlarmOn(isAlarmOn)`
    - `chatMemberRepository.save(chatMember)` 또는 dirty-check
- 200 반환

## 대화 내용 불러오기

`GET /api/chatrooms/{roomId}/messages?size=n&lastId=k`

### 목적

- 메시지 페이징 + isMe 계산 + 읽음 포인터 반환

### 상세 구현

- 인증 → 실패 시 401
- roomId/size/lastId 검증 → 400
- 방 존재 + 참여자 검증 → 403/404
- 내 `lastReadMsgId` 조회
    - `chatMember.last_read_msg_id`
- 메시지 조회(커서 페이징)
    - 메시지는 `chat_messages.id`가 커서
    - 기본 정책
        - 최신부터 과거로 로딩: `id DESC`
        - 첫 페이지: lastId 없으면 최신부터 size
        - 다음 페이지: `id < lastId` 조건
    - soft delete 제외 여부:
        - 삭제된 메시지도 내려주되 표시만 다르게 하기
        - 그러면 where에서 is_deleted를 걸지 않고 그대로 반환
- joinedAt 반영(입장 이전 메시지 숨김)
    - 메시지 조회 시:
        - `chat_messages.created_at >= chatMember.joined_at` 조건을 추가
- DTO 매핑
    - `isMe = (message.senderId == currentUserId)`
    - sender가 나면 `sender=null`로 내려줌
        - if isMe → sender=null
        - else → sender(userId,nickname,profileImageUrl)
    - s3Key 처리
        - files 테이블에 `refType=CHAT_MESSAGE`, `refId=messageId`로 저장 후 조인
- nextCursor/hasNext 계산
    - size+1로 조회 → 초과분 있으면 hasNext=true
    - nextCursor = 마지막 메시지의 id
- 200 반환 + lastReadMsgId 포함

## 채팅 읽음 정보 갱신

`PATCH /api/chatrooms/{roomId}` (body: lastReadMsgId)

### 상세 구현

- 인증 → 실패 시 401
- roomId/lastReadMsgId 검증 → 400
- 방 존재 여부 + 참여자 검증 → 403/404
- lastReadMsgId 유효성 검증
    - 해당 room의 메시지인지 확인이 필요
        - `chatMessageRepository.existsByIdAndRoomId(lastReadMsgId, roomId)`
        - false면 400
- 업데이트
    - `chatMember.updateLastReadMsgId(lastReadMsgId)`
- 200 반환

## 메시지 삭제

`DELETE /api/chatrooms/{roomId}/messages/{messageId}`

### 목적

- 메시지 soft delete (`is_deleted=true`, `deleted_at=now`)

### 상세 구현

- 인증 → 실패 시 401
- roomId/messageId 검증 → 400
- 방 존재 + 참여자 검증 → 403/404
- 메시지 조회
    - `chatMessageRepository.findByIdAndRoomId(messageId, roomId)`
    - 존재하지 않는 메시지일 시 404 반환
- 삭제 권한 검증(403)
    - 작성자만 삭제 가능
        - `message.sender_id == currentUserId` 아니면 403 `"인가 실패: 해당 메시지에 접근 권한이 없습니다."`
    - SYSTEM 메시지(sender_id null)는 삭제 불가
- soft delete 처리
    - `message.markDeleted(now)`
        - `is_deleted=true`
        - `deleted_at=now`
- 저장(변경감지)
- 204 반환

## 채팅방 나가기

`DELETE /api/chatrooms/{roomId}`

### 목적

- chat_members에서 해당 유저를 제거하고, 방 인원수(current_count) 감소
- 인원이 0이면 방 soft delete 처리

### 상세 구현

- 인증 → 실패 시 401
- roomId 검증 → 400
- 방 존재 + 참여자 검증 → 403/404
- 트랜잭션 시작
    - 인원수 업데이트는 경쟁 조건이 있으므로 트랜잭션
- 멤버 삭제
    - `chatMemberRepository.deleteByRoomIdAndUserId(roomId, userId)`
        - unique(room_id,user_id)라 1건 삭제
- current_count 감소
    - `chatRoom.decreaseCount()`
    - 감소 후 0이면:
        - `chatRoom.markDeleted(now)` (is_deleted=true, deleted_at=now)
- 204 반환

## WebSocket 연결

`ws://{domain}/ws-chat`

### 인증 처리

- STOMP CONNECT 헤더의 Authorization을 검사하는 ChannelInterceptor 사용
    - `preSend(Message<?> message, MessageChannel channel)`
    - `StompHeaderAccessor accessor = StompHeaderAccessor.wrap(message)`
    - `accessor.getFirstNativeHeader("Authorization")`
- 토큰 검증 실패 시 연결 거부:
    - 401(accessToken 만료)

## 메시지 송신

`/pub/chat/message`

### 상세 구현

- 인증/Principal 확보
    - CONNECT 시점에 인증된 Principal을 세션에 바인딩
    - 핸들러에서 `@AuthenticationPrincipal` 또는 `Principal`로 userId 추출
- 유효성 검증
    - roomId 필수
    - type 필수
    - TEXT:
        - content not blank
        - s3Key null
    - IMAGE:
        - s3Key not blank
- 인가(방 참여자 검증)
    - `chatMemberRepository.existsByRoomIdAndUserId(roomId, userId)`
    - false면 publish 거부
- 메시지 저장
    - `ChatMessage(roomId, senderId=userId, type, content, createdAt=now, isDeleted=false)`
    - `chatMessageRepository.save(message)` → messageId 확보
- 방 요약 정보 업데이트(chat_rooms)
    - `chatRoom.last_message_content = (type==IMAGE ? "사진을 보냈습니다." : content)`
    - `chatRoom.last_message_at = now`
    - 저장(변경감지)
- 첨부 이미지(s3Key) 처리
    - 공통 파일 도메인의 files에 저장
        - `refType=CHAT_MESSAGE`, `refId=messageId`, `s3Key`, `originalName`, `mimeType`, `category=IMAGE`

## 메시지 수신

- `/sub/chat/room/{roomId}`로 전송
    - WS payload에서는 `senderId`를 보내고, 클라이언트 측에서 isMe 계산