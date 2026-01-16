<h1><strong>배경 (Background)</strong></h1>
<h3>프로젝트 목표</h3>
<ul>
<li>사용자별 인증/인가를 제공하여 Devths 서비스 접근과 캘린더/챗봇/게시판/실시간 채팅 기능을 지원한다.
<ul>
<li>회원가입 플로우를 단축하고 사용자 경험을 향상시키기 위해 소셜 로그인을 지원한다.</li>
</ul>
</li>
<li>유연하고 확장 가능한 회원 시스템을 구축한다.</li>
</ul>
<h3>문제 정의</h3>
<ul>
<li>Devths에서는 구글 캘린더와의 연동을 지원하므로 OAuth2 기반 구글 소셜 로그인이 가능해야 한다.
<ul>
<li>구글에서 발급한 Access Token/Refresh Token과 우리 서비스의 Access Token/Refresh Token에 대한 관리가 동시에 이루어져야 한다.</li>
</ul>
</li>
<li>자체 로그인이 없으므로 회원가입 과정에서 사용자 식별, 닉네임 중복 처리 등의 사용자 관리를 고려한 설계가 필요하다.</li>
</ul>
<h1><strong>목표가 아닌 것 (Non-goals)</strong></h1>
<ul>
<li>본 문서에서는 <code>role</code>(역할)이 <code>USER</code>인 사용자에 대해서만 기술한다. 관리자에 대한 상세 설계를 포함하지 않는다.</li>
<li>본 문서에 기술된 로그인 방식은 Google 소셜 로그인만을 대상으로 하며, 다른 소셜 로그인 제공자에 대한 설계는 포함되지 않는다.</li>
</ul>
<h1><strong>설계 및 기술 자료 (Architecture and Technical Documentation)</strong></h1>
<h2>데이터베이스 스키마(ERD)</h2>
<p><a href="https://www.erdcloud.com/d/NyT4nhhqhXwbhRFQP">https://www.erdcloud.com/d/NyT4nhhqhXwbhRFQP</a></p>
<h3>주요 테이블</h3>
<ul>
<li><code>users</code> : 유저의 기본 정보(유저 ID, 이메일, 닉네임, 권한, 가입일자, 수정일자, 탈퇴 여부, 탈퇴일자)</li>
<li><code>social_accounts</code> : 유저의 소셜 로그인 정보(소셜 로그인 제공자, OAuth2 로그인 식별키, 구글 AT, 구글 RT, AT 만료 시각)</li>
<li><code>user_tokens</code> : 유저의 우리 서비스 RT 정보(Devths의 RT, RT 생성일자, 만료일자, 마지막 토큰 갱신 시각)</li>
<li><code>user_interests</code> : 회원별 관심 분야</li>
<li><code>follows</code> : 회원별 팔로우 정보(팔로우를 하는 사람의 ID, 팔로우를 받는 사람의 ID)</li>
<li><code>user_stats</code> : 회원의 팔로워 수(팔로워 수, 팔로잉 수)
<ul>
<li>해당 테이블은 추후 회원의 활동 기록 집계(작성 글 수, 작성 댓글 수 등)를 위한 용도로 확장 가능</li>
</ul>
</li>
</ul>
<h2>유저 도메인 공통 에러 코드 정의</h2>

메시지 | 상태 코드 | 설명
-- | -- | --
INVALID_REQUEST | 400 | 유효하지 않은 파라미터 입력
INVALID_AUTH_CODE | 401 | 유효하지 않은 구글 authCode
INVALID_TEMP_TOKEN | 401 | 유효하지 않은 임시 토큰(tempToken)
INVALID_REFRESH_TOKEN | 401 | 유효하지 않은 리프레시 토큰
EXPIRED_REFRESH_TOKEN | 401 | 만료된 리프레시 토큰
UNAUTHORIZED | 401 | 로그인하지 않은 사용자가 인증이 필요한 엔드포인트에 접근
ACCESS_DENIED | 403 | 권한이 없는 엔드포인트로 접근
USER_NOT_FOUND | 404 | 존재하지 않거나 탈퇴 처리된 회원에게 접근
EMAIL_CONFLICT | 409 | 중복된 이메일로 가입 시도
NICKNAME_CONFLICT | 409 | 중복된 닉네임으로 가입 시도
INTERNAL_SERVER_ERROR | 500 | 서버 내부 오류


<h2>API 명세 (API Specification)</h2>
<h3>구글 소셜 로그인</h3>
<ul>
<li>API 명세
<ul>
<li><code>POST /api/auth/google</code></li>
</ul>
</li>
<li>권한
<ul>
<li>모든 사용자</li>
</ul>
</li>
<li>구현 상세
<ul>
<li>
<p>요청 헤더 : 없음</p>
</li>
<li>
<p>요청 본문</p>
<pre><code class="language-json">{
    &quot;authCode&quot;: &quot;4/0AfgeXv...&quot;
}
</code></pre>
</li>
<li>
<p>처리 로직</p>
<ol>
<li>사용자가 구글 이메일로 로그인 진행</li>
<li>성공적으로 로그인 시, 임시로 발급한 <code>authCode</code>를 요청 본문에 담아 보냄</li>
<li>서버에서는 전달받은 <code>authCode</code>를 기반으로 사용자의 구글 이메일을 획득</li>
<li>가입 여부 확인 - 해당 이메일이 <code>users</code> 테이블에 있는지 체크
<ol>
<li>
<p>테이블에 있다면 로그인 성공 응답을 반환, 응답 헤더 및 Set-Cookie로 AT/RT 발급</p>
</li>
<li>
<p>응답 헤더 및 본문(status 200)</p>
<ul>
<li><code>Authorization: Bearer {accessToken}</code></li>
<li><code>Set-Cookie: refreshToken={refreshToken}; HttpOnly; Secure; SameSite=Lax; Path=/api/auth</code></li>
<li><code>Access-Control-Expose-Headers: Authorization</code></li>
<li><code>Access-Control-Allow-Credentials: true</code></li>
</ul>
<pre><code class="language-json">{
    &quot;message&quot;: &quot;로그인에 성공하였습니다.&quot;,
    &quot;data&quot;: {
        &quot;isRegistered&quot;: true,
        &quot;nickname&quot;: &quot;yun&quot;,
        &quot;profileImage&quot;: {&quot;id&quot;: 12, &quot;https://...&quot;},
        &quot;stats&quot;: { &quot;followerCount&quot;: 0, &quot;followingCount&quot;: 0},
        &quot;interests&quot;: [&quot;백엔드&quot;, &quot;AI&quot;]
    },
    &quot;timestamp&quot;: &quot;2026-01-12T13:20:10.123&quot;
}
</code></pre>
</li>
<li>
<p>테이블에 없다면 신규 유저로 판단, 회원가입을 위한 임시 토큰 <code>tempToken</code> 발급(status 200)</p>
<pre><code class="language-json">{
    &quot;message&quot;: &quot;신규 유저입니다. 회원가입이 필요합니다.&quot;,
    &quot;data&quot;: {
        &quot;isRegistered&quot;: false,
        &quot;email&quot;: &quot;user@gmail.com&quot;,
        &quot;tempToken&quot;: &quot;temporary-uuid-string&quot;
    },
    &quot;timestamp&quot;: &quot;2026-01-12T13:20:10.123&quot;
}
</code></pre>
</li>
</ol>
</li>
</ol>
</li>
<li>
<p>실패 응답</p>
<ul>
<li>400(요청 파라미터 오류) - <code>INVALID_REQUEST</code></li>
<li>401(인증 실패) - <code>INVALID_AUTH_CODE</code></li>
<li>500(서버 내부 오류) - <code>INTERNAL_SERVER_ERROR</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>토큰 재발급</h3>
<ul>
<li>API 명세
<ul>
<li><code>POST /api/auth/tokens</code></li>
</ul>
</li>
<li>권한
<ul>
<li>모든 사용자</li>
<li>단, 쿠키에 유효한 Refresh Token이 있어야 함</li>
</ul>
</li>
<li>구현 상세
<ul>
<li>
<p>요청 헤더</p>
<ul>
<li><code>Cookie: refreshToken={refreshToken}</code></li>
</ul>
</li>
<li>
<p>요청 본문 : 없음</p>
</li>
<li>
<p>처리 로직</p>
<ol>
<li>
<p>Cookie에서 <code>refreshToken</code> 추출</p>
</li>
<li>
<p>RT 유효성 검증(서명/만료/폐기 여부)</p>
</li>
<li>
<p>서버 저장소(예: DB/Redis)에서 RT 존재 확인 및 소유자 식별</p>
</li>
<li>
<p><strong>Refresh Token Rotation</strong></p>
<ul>
<li>기존 RT 폐기(삭제 또는 revoked 처리)</li>
<li>새로운 RT 발급 및 저장</li>
</ul>
</li>
<li>
<p>새로운 AT 발급</p>
</li>
<li>
<p>응답 헤더를 통해 AT 반환 + 새 RT를 Set-Cookie로 내려줌(status 200)</p>
<ol>
<li>응답 헤더 및 본문</li>
</ol>
<ul>
<li><code>Authorization: Bearer {newAccessToken}</code></li>
<li><code>Set-Cookie: refreshToken={newRefreshToken}; HttpOnly; Secure; SameSite=Lax; Path=/api/auth</code></li>
<li><code>Access-Control-Expose-Headers: Authorization</code></li>
<li><code>Access-Control-Allow-Credentials: true</code></li>
</ul>
<pre><code class="language-json">{
    &quot;message&quot;: &quot;토큰이 성공적으로 재발급되었습니다.&quot;,
    &quot;data&quot;: null,
    &quot;timestamp&quot;: &quot;2026-01-12T13:20:10.123&quot;
}
</code></pre>
</li>
</ol>
</li>
<li>
<p>실패 응답</p>
<ul>
<li>400(요청 파라미터 오류) - <code>INVALID_REQUEST</code></li>
<li>401(인증 실패) - <code>EXPIRED_REFRESH_TOKEN</code> 또는 <code>INVALID_REFRESH_TOKEN</code></li>
<li>403(권한 검증 실패) - <code>ACCESS_DENIED</code></li>
<li>500(서버 내부 오류) - <code>INTERNAL_SERVER_ERROR</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>로그아웃</h3>
<ul>
<li>API 명세
<ul>
<li><code>POST /api/auth/logout</code></li>
</ul>
</li>
<li>권한
<ul>
<li>로그인 사용자</li>
</ul>
</li>
<li>구현 상세
<ul>
<li>요청 헤더
<ul>
<li><code>Authorization: Bearer {accessToken}</code></li>
<li><code>Cookie: refreshToken={RT}</code></li>
</ul>
</li>
<li>요청 본문 : 없음</li>
<li>처리 로직
<ol>
<li>AT 검증 후 사용자 식별</li>
<li>Cookie에서 RT 추출</li>
<li>서버 저장소에서 RT 삭제/만료(폐기) 처리</li>
<li>클라이언트 쿠키 삭제를 위한 Set-Cookie 만료 설정
<ol>
<li><code>Set-Cookie: refreshToken=; Max-Age=0; HttpOnly; Secure; SameSite=Lax; Path=/api/auth</code></li>
</ol>
</li>
<li>204 응답</li>
</ol>
</li>
<li>실패 응답
<ul>
<li>400(요청 파라미터 오류) - <code>INVALID_REQUEST</code></li>
<li>401(인증 실패) - <code>UNAUTHORIZED</code></li>
<li>403(권한 검증 실패) - <code>ACCESS_DENIED</code></li>
<li>500(서버 내부 오류) - <code>INTERNAL_SERVER_ERROR</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>회원가입</h3>
<ul>
<li>API 명세
<ul>
<li><code>POST /api/users</code></li>
</ul>
</li>
<li>권한
<ul>
<li>모든 사용자</li>
<li>단, <code>tempToken</code> 필수</li>
</ul>
</li>
<li>구현 상세
<ul>
<li>
<p>요청 헤더 : 없음</p>
</li>
<li>
<p>요청 본문</p>
<pre><code class="language-json">{
    &quot;email&quot;: &quot;user@gmail.com&quot;,
    &quot;nickname&quot;: &quot;yun&quot;,
    &quot;interests&quot;: [&quot;백엔드&quot;, &quot;AI&quot;],
    &quot;tempToken&quot;: &quot;google-oauth-temp-token-xyz&quot; // 구글 인증 후 받은 임시 토큰
}
</code></pre>
<p>필수</p>
<ul>
<li>email: String</li>
<li>nickname: String</li>
<li>interests: String[]</li>
<li>tempToken: String</li>
</ul>
</li>
<li>
<p>처리 로직</p>
<ol>
<li>
<p>필수 필드 유효성 검증</p>
<ul>
<li>email 형식, nickname 정책</li>
</ul>
</li>
<li>
<p><code>tempToken</code> 검증</p>
<ul>
<li>토큰 유효/만료 여부</li>
<li>토큰의 Google 사용자 식별 정보와 <code>email</code> 일치 여부 확인</li>
</ul>
</li>
<li>
<p>이메일 중복 / 닉네임 중복 확인</p>
</li>
<li>
<p>User 생성</p>
</li>
<li>
<p>가입 직후 로그인 처리: AT/RT 발급</p>
<ul>
<li>AT는 응답 헤더에, RT는 Set-Cookie로 내려줌</li>
</ul>
</li>
<li>
<p>응답 헤더 및 본문(status 201)</p>
<ul>
<li><code>Authorization: Bearer {accessToken}</code></li>
<li><code>Set-Cookie: refreshToken={refreshToken}; HttpOnly; Secure; SameSite=Lax; Path=/api/auth</code></li>
<li><code>Access-Control-Expose-Headers: Authorization</code></li>
<li><code>Access-Control-Allow-Credentials: true</code></li>
</ul>
<pre><code class="language-json">{
    &quot;message&quot;: &quot;회원가입에 성공하였습니다.&quot;,
    &quot;data&quot;: {
        &quot;isRegistered&quot;: true,
        &quot;nickname&quot;: &quot;yun&quot;,
        &quot;profileImage&quot;: {&quot;id&quot;: 12, &quot;https://...&quot;},
        &quot;stats&quot;: { &quot;followerCount&quot;: 0, &quot;followingCount&quot;: 0},
        &quot;interests&quot;: [&quot;백엔드&quot;, &quot;AI&quot;]
    },
    &quot;timestamp&quot;: &quot;2026-01-12T13:20:10.123&quot;
}
</code></pre>
</li>
</ol>
</li>
<li>
<p>실패 응답</p>
<ul>
<li>400(요청 파라미터 오류) - <code>INVALID_REQUEST</code></li>
<li>401(인증 실패) - <code>INVALID_TEMP_TOKEN</code></li>
<li>409(중복된 이메일 또는 닉네임) - <code>EMAIL_CONFLICT</code> 또는 <code>NICKNAME_CONFLICT</code></li>
<li>500(서버 내부 오류) - <code>INTERNAL_SERVER_ERROR</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>내 정보 조회</h3>
<ul>
<li>API 명세
<ul>
<li><code>GET /api/users/me</code></li>
</ul>
</li>
<li>권한
<ul>
<li>로그인 사용자</li>
</ul>
</li>
<li>구현 상세
<ul>
<li>
<p>요청 헤더</p>
<ul>
<li><code>Authorization: Bearer {accessToken}</code></li>
</ul>
</li>
<li>
<p>요청 본문 : 없음</p>
</li>
<li>
<p>처리 로직</p>
<ol>
<li>
<p>AT 검증 및 사용자 식별</p>
</li>
<li>
<p><code>userId</code>로 회원 조회</p>
</li>
<li>
<p>내 프로필 정보 응답 반환(status 200)</p>
<pre><code class="language-json">{
    &quot;message&quot;: &quot;내 정보 조회에 성공하였습니다.&quot;,
    &quot;data&quot;: {
        &quot;nickname&quot;: &quot;yun&quot;,
        &quot;profileImage&quot;: {&quot;id&quot;: 12, &quot;https://...&quot;},
        &quot;stats&quot;: { &quot;followerCount&quot;: 0, &quot;followingCount&quot;: 0},
        &quot;interests&quot;: [&quot;백엔드&quot;, &quot;AI&quot;]
    },
    &quot;timestamp&quot;: &quot;2026-01-12T13:20:10.123&quot;
}
</code></pre>
</li>
</ol>
</li>
<li>
<p>실패 응답</p>
<ul>
<li>400(요청 파라미터 오류) - <code>INVALID_REQUEST</code></li>
<li>401(인증 실패) - <code>UNAUTHORIZED</code></li>
<li>500(서버 내부 오류) - <code>INTERNAL_SERVER_ERROR</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>내 정보 수정</h3>
<ul>
<li>API 명세
<ul>
<li><code>PUT /api/users/me</code></li>
</ul>
</li>
<li>권한
<ul>
<li>로그인 사용자</li>
</ul>
</li>
<li>구현 상세
<ul>
<li>
<p>요청 헤더</p>
<ul>
<li><code>Authorization: Bearer {accessToken}</code></li>
</ul>
</li>
<li>
<p>요청 본문</p>
<pre><code class="language-json">{
  &quot;nickname&quot;: &quot;새로운닉네임&quot;,
  &quot;interests&quot;: [&quot;프론트엔드&quot;, &quot;React&quot;]
}
</code></pre>
<p>필수</p>
<ul>
<li>nickname: String</li>
</ul>
<p>선택</p>
<ul>
<li>interests: String[]</li>
</ul>
</li>
<li>
<p>처리 로직</p>
<ol>
<li>
<p>AT 검증 및 사용자 식별</p>
</li>
<li>
<p>nickname validation 및 중복 체크</p>
</li>
<li>
<p>사용자 리소스 “전체 교체” 개념으로 업데이트(요청값 그대로 반영)</p>
</li>
<li>
<p>수정된 정보와 함께 응답 반환(status 200)</p>
<pre><code class="language-json">{
    &quot;message&quot;: &quot;내 정보가 성공적으로 수정되었습니다.&quot;,
    &quot;data&quot;: {
        &quot;nickname&quot;: &quot;새로운닉네임&quot;,
        &quot;interests&quot;: [&quot;프론트엔드&quot;, &quot;React&quot;],
        &quot;updatedAt&quot;: &quot;2026-01-12T15:10:00.000&quot;
    },
    &quot;timestamp&quot;: &quot;2026-01-12T15:10:00.000&quot;
}
</code></pre>
</li>
</ol>
</li>
<li>
<p>실패 응답</p>
<ul>
<li>400(요청 파라미터 오류) - <code>INVALID_REQUEST</code></li>
<li>401(인증 실패) - <code>UNAUTHORIZED</code></li>
<li>500(서버 내부 오류) - <code>INTERNAL_SERVER_ERROR</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>내가 쓴 글 목록 조회</h3>
<ul>
<li>API 명세
<ul>
<li><code>GET /api/users/me/posts?size=n&amp;lastId=k</code></li>
<li>Query
<ul>
<li><code>size: int (default=5)</code></li>
<li><code>lastId: Long (default=null)</code></li>
</ul>
</li>
</ul>
</li>
<li>권한
<ul>
<li>로그인 사용자</li>
</ul>
</li>
<li>구현 상세
<ul>
<li>
<p>요청 헤더</p>
<ul>
<li><code>Authorization: Bearer {accessToken}</code></li>
</ul>
</li>
<li>
<p>요청 본문 : 없음</p>
</li>
<li>
<p>처리 로직</p>
<ol>
<li>
<p>AT 검증 및 사용자 식별</p>
</li>
<li>
<p><code>userId</code>로 게시글 조회</p>
</li>
<li>
<p><code>lastId</code> 기준 커서 페이지네이션 적용</p>
</li>
<li>
<p><code>size</code>만큼 반환, nextCursor(lastId) 계산(status 200)</p>
<pre><code class="language-json">{
    &quot;message&quot;: &quot;내가 작성한 게시글 목록을 성공적으로 조회하였습니다.&quot;,
    &quot;data&quot;: {
        &quot;posts&quot;: [
            {
                &quot;id&quot;: 105,
                &quot;title&quot;: &quot;Spring Boot 비동기 처리 질문&quot;,
                &quot;content&quot;: &quot;CompletableFuture를 사용하여...&quot;,
                &quot;likeCount&quot;: 10,
                &quot;commentCount&quot;: 3,
                &quot;shareCount&quot;: 0,
                &quot;createdAt&quot;: &quot;2026-01-12T14:00:00&quot;
            },
            // ... 최대 5개
        ],
        &quot;hasNext&quot;: true, // 다음 페이지 존재 여부
        &quot;lastId&quot;: 101    // 다음 요청 시 쿼리 파라미터로 보낼 ID
    },
    &quot;timestamp&quot;: &quot;2026-01-12T15:40:00.000&quot;
}
</code></pre>
</li>
</ol>
</li>
<li>
<p>실패 응답</p>
<ul>
<li>400(요청 파라미터 오류) - <code>INVALID_REQUEST</code></li>
<li>401(인증 실패) - <code>UNAUTHORIZED</code></li>
<li>500(서버 내부 오류) - <code>INTERNAL_SERVER_ERROR</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>내가 쓴 댓글 목록 조회</h3>
<ul>
<li>API 명세
<ul>
<li><code>GET /api/users/me/comments?size=n&amp;lastId=k</code></li>
<li>Query
<ul>
<li><code>size: int (default=5)</code></li>
<li><code>lastId: Long (default=null)</code></li>
</ul>
</li>
</ul>
</li>
<li>권한
<ul>
<li>로그인 사용자</li>
</ul>
</li>
<li>구현 상세
<ul>
<li>
<p>요청 헤더</p>
<ul>
<li><code>Authorization: Bearer {accessToken}</code></li>
</ul>
</li>
<li>
<p>요청 본문 : 없음</p>
</li>
<li>
<p>처리 로직</p>
<ol>
<li>
<p>AT 검증 및 사용자 식별</p>
</li>
<li>
<p><code>userId</code>로 댓글 조회</p>
</li>
<li>
<p><code>lastId</code> 기준 커서 페이지네이션 적용</p>
</li>
<li>
<p><code>size</code>만큼 반환, nextCursor(lastId) 계산(status 200)</p>
<pre><code class="language-json">{
    &quot;message&quot;: &quot;내가 작성한 댓글 목록을 성공적으로 조회하였습니다.&quot;,
    &quot;data&quot;: {
        &quot;comments&quot;: [
            {
                &quot;id&quot;: 502,
                &quot;postId&quot;: 105, // 해당 댓글이 달린 게시글 ID
                &quot;postTitle&quot;: &quot;Spring Boot 비동기 처리 질문&quot;,
                &quot;content&quot;: &quot;이 부분은 @Async 어노테이션을 확인해보세요.&quot;, // 댓글 내용
                &quot;createdAt&quot;: &quot;2026-01-12T14:30:00&quot;
            },
            // ... 최대 5개
        ],
        &quot;hasNext&quot;: false,
        &quot;lastId&quot;: 498
    },
    &quot;timestamp&quot;: &quot;2026-01-12T15:42:00.000&quot;
}
</code></pre>
</li>
</ol>
</li>
<li>
<p>실패 응답</p>
<ul>
<li>400(요청 파라미터 오류) - <code>INVALID_REQUEST</code></li>
<li>401(인증 실패) - <code>UNAUTHORIZED</code></li>
<li>500(서버 내부 오류) - <code>INTERNAL_SERVER_ERROR</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>내 팔로워 목록 조회</h3>
<ul>
<li>API 명세
<ul>
<li><code>GET /api/users/me/followers?size=n&amp;lastId=k</code></li>
<li>Query
<ul>
<li><code>size: int (default=10)</code></li>
<li><code>lastId: Long (default=null)</code></li>
</ul>
</li>
</ul>
</li>
<li>권한
<ul>
<li>로그인 사용자</li>
</ul>
</li>
<li>구현 상세
<ul>
<li>
<p>요청 헤더</p>
<ul>
<li><code>Authorization: Bearer {accessToken}</code></li>
</ul>
</li>
<li>
<p>요청 본문 : 없음</p>
</li>
<li>
<p>처리 로직</p>
<ol>
<li>
<p>AT 검증 및 사용자 식별</p>
</li>
<li>
<p>follower 관계 테이블 조회(나를 팔로우하는 사용자들)</p>
</li>
<li>
<p>커서 페이징 적용 후 반환(status 200)</p>
<pre><code class="language-json">{
    &quot;message&quot;: &quot;내 팔로워 목록을 성공적으로 조회하였습니다.&quot;,
    &quot;data&quot;: {
        &quot;followers&quot;: [
            {
                &quot;userId&quot;: 102,
                &quot;nickname&quot;: &quot;김철수&quot;,
                &quot;profileImage&quot;: &quot;&lt;https://s3&gt;...&quot;,
                &quot;isFollowing&quot;: true
            },
            // ... 최대 12명
        ],
        &quot;hasNext&quot;: true,
        &quot;lastId&quot;: 88 // follow 테이블의 ID
    },
    &quot;timestamp&quot;: &quot;2026-01-12T15:50:00.000&quot;
}
</code></pre>
</li>
</ol>
</li>
<li>
<p>실패 응답</p>
<ul>
<li>400(요청 파라미터 오류) - <code>INVALID_REQUEST</code></li>
<li>401(인증 실패) - <code>UNAUTHORIZED</code></li>
<li>500(서버 내부 오류) - <code>INTERNAL_SERVER_ERROR</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>내 팔로잉 목록 조회</h3>
<ul>
<li>API 명세
<ul>
<li><code>GET /api/users/me/followings?size=n&amp;lastId=k&amp;nickname={name}</code></li>
<li>Query
<ul>
<li><code>size: int (default=10)</code></li>
<li><code>lastId: Long (default=null)</code></li>
<li><code>nickname: String (default=null)</code></li>
</ul>
</li>
</ul>
</li>
<li>권한
<ul>
<li>로그인 사용자</li>
</ul>
</li>
<li>구현 상세
<ul>
<li>요청 헤더
<ul>
<li><code>Authorization: Bearer {accessToken}</code></li>
</ul>
</li>
<li>요청 본문 : 없음</li>
<li>처리 로직
<ol>
<li>
<p>AT 검증 및 사용자 식별</p>
</li>
<li>
<p>following 관계 테이블 조회(내가 팔로우하는 사용자들)</p>
</li>
<li>
<p>커서 페이징 적용 후 반환(status 200)</p>
<pre><code class="language-json">{
    &quot;message&quot;: &quot;내 팔로잉 목록을 성공적으로 조회하였습니다.&quot;,
    &quot;data&quot;: {
        &quot;followings&quot;: [
            {
                &quot;userId&quot;: 205,
                &quot;nickname&quot;: &quot;yun&quot;,
                &quot;profileImage&quot;: &quot;&lt;https://s3&gt;...&quot;,
                &quot;isFollowing&quot;: true
            },
            // ... 최대 10명
        ],
        &quot;hasNext&quot;: false,
        &quot;lastId&quot;: 142
    },
    &quot;timestamp&quot;: &quot;2026-01-12T15:52:00.000&quot;
}
</code></pre>
<ol>
<li>nickname 파라미터가 존재하면 검색 결과를 반환</li>
</ol>
</li>
</ol>
</li>
<li>실패 응답
<ul>
<li>400(요청 파라미터 오류) - <code>INVALID_REQUEST</code></li>
<li>401(인증 실패) - <code>UNAUTHORIZED</code></li>
<li>500(서버 내부 오류) - <code>INTERNAL_SERVER_ERROR</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>다른 회원의 프로필 조회</h3>
<ul>
<li>API 명세
<ul>
<li><code>GET /api/users/{userId}</code></li>
<li>Path Variable
<ul>
<li><code>userId: Long</code></li>
</ul>
</li>
</ul>
</li>
<li>권한
<ul>
<li>로그인 사용자</li>
</ul>
</li>
<li>구현 상세
<ul>
<li>
<p>요청 헤더</p>
<ul>
<li><code>Authorization: Bearer {accessToken}</code></li>
</ul>
</li>
<li>
<p>요청 본문 : 없음</p>
</li>
<li>
<p>처리 로직</p>
<ol>
<li>
<p>AT 검증</p>
</li>
<li>
<p>path variable <code>userId</code>로 회원 조회</p>
</li>
<li>
<p>응답 반환(status 200)</p>
<pre><code class="language-json">{
    &quot;message&quot;: &quot;회원의 프로필을 성공적으로 조회하였습니다.&quot;,
    &quot;data&quot;: {
        &quot;user&quot;: { &quot;id&quot;: 47, &quot;nickname&quot;: &quot;yun&quot;},
        &quot;profileImage&quot;: {&quot;id&quot;: 12, &quot;https://...&quot;},
        &quot;interests&quot;: [&quot;백엔드&quot;, &quot;AI&quot;],
        &quot;isFollowing&quot;: false
    },
    &quot;timestamp&quot;: &quot;2026-01-12T15:52:00.000&quot;
}
</code></pre>
</li>
</ol>
</li>
<li>
<p>실패 응답</p>
<ul>
<li>400(요청 파라미터 오류) - <code>INVALID_REQUEST</code></li>
<li>401(인증 실패) - <code>UNAUTHORIZED</code></li>
<li>404(존재하지 않는 리소스) - <code>USER_NOT_FOUND</code></li>
<li>500(서버 내부 오류) - <code>INTERNAL_SERVER_ERROR</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>회원 팔로우</h3>
<ul>
<li>API 명세
<ul>
<li><code>POST /api/users/{userId}/followers</code></li>
<li>Path Variable
<ul>
<li><code>userId: Long</code></li>
</ul>
</li>
</ul>
</li>
<li>권한
<ul>
<li>로그인 사용자</li>
</ul>
</li>
<li>구현 상세
<ul>
<li>
<p>요청 헤더</p>
<ul>
<li><code>Authorization: Bearer {accessToken}</code></li>
</ul>
</li>
<li>
<p>요청 본문 : 없음</p>
</li>
<li>
<p>처리 로직</p>
<ol>
<li>
<p>AT 검증 및 내 userId 식별</p>
</li>
<li>
<p>대상 userId 존재 확인</p>
</li>
<li>
<p>자기 자신 팔로우 방지</p>
</li>
<li>
<p>팔로우 관계 생성(follows 테이블 row 추가)</p>
<ol>
<li><code>follower_id = me.id</code> , <code>following_id = userId</code></li>
</ol>
</li>
<li>
<p>응답 반환(status 200)</p>
<pre><code class="language-json">{
    &quot;message&quot;: &quot;해당 유저를 팔로우하였습니다.&quot;,
    &quot;data&quot;: {
        &quot;targetUserId&quot;: 102,
        &quot;followingCount&quot;: 84
    },
    &quot;timestamp&quot;: &quot;2026-01-12T16:00:00.000&quot;
}
</code></pre>
</li>
</ol>
</li>
<li>
<p>실패 응답</p>
<ul>
<li>400(요청 파라미터 오류) - <code>INVALID_REQUEST</code></li>
<li>401(인증 실패) - <code>UNAUTHORIZED</code></li>
<li>404(존재하지 않는 리소스) - <code>USER_NOT_FOUND</code></li>
<li>500(서버 내부 오류) - <code>INTERNAL_SERVER_ERROR</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>회원 언팔로우</h3>
<ul>
<li>API 명세
<ul>
<li><code>DELETE /api/users/{userId}/followers</code></li>
</ul>
</li>
<li>권한
<ul>
<li>로그인 사용자</li>
</ul>
</li>
<li>구현 상세
<ul>
<li>요청 헤더
<ul>
<li><code>Authorization: Bearer {accessToken}</code></li>
</ul>
</li>
<li>요청 본문 : 없음</li>
<li>처리 로직
<ol>
<li>AT 검증 및 내 userId 식별</li>
<li>follower 관계 존재 확인</li>
<li>관계 삭제</li>
<li>204 응답 반환</li>
</ol>
</li>
<li>실패 응답
<ul>
<li>400(요청 파라미터 오류) - <code>INVALID_REQUEST</code></li>
<li>401(인증 실패) - <code>UNAUTHORIZED</code></li>
<li>404(존재하지 않는 리소스) - <code>USER_NOT_FOUND</code></li>
<li>500(서버 내부 오류) - <code>INTERNAL_SERVER_ERROR</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>회원 탈퇴</h3>
<ul>
<li>API 명세
<ul>
<li><code>DELETE /api/users</code></li>
</ul>
</li>
<li>권한
<ul>
<li>로그인 사용자</li>
</ul>
</li>
<li>구현 상세
<ul>
<li>요청 헤더
<ul>
<li><code>Authorization: Bearer {accessToken}</code></li>
</ul>
</li>
<li>요청 본문 : 없음</li>
<li>처리 로직
<ol>
<li>AT 검증 및 사용자 식별</li>
<li>탈퇴 처리
<ol>
<li>Soft Delete 처리</li>
</ol>
</li>
<li>관련 토큰/세션 정리(RefreshToken 폐기)</li>
<li>204 응답 반환</li>
</ol>
</li>
<li>실패 응답
<ul>
<li>400(요청 파라미터 오류) - <code>INVALID_REQUEST</code></li>
<li>401(인증 실패) - <code>UNAUTHORIZED</code></li>
<li>500(서버 내부 오류) - <code>INTERNAL_SERVER_ERROR</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<!-- notionvc: f125da91-84a5-4ba1-a302-54fcefe3f85e -->