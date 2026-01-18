<h1>사용자 인증 도메인</h1>
<hr>
<h2><strong>배경</strong></h2>
<p>본 프로젝트는 로그인 기반 서비스로,</p>
<p>여행 일정 생성·조회·수정·삭제 등 모든 주요 기능이 <strong>인증된 사용자</strong>를 기준으로 동작한다.</p>
<p>따라서 v1에서는</p>
<p><strong>자체 회원가입 및 로그인, 사용자 식별</strong>을 위한 인증 도메인을 우선 구현한다.</p>
<hr>
<h2><strong>목표가 아닌 것</strong></h2>
<ul>
<li>소셜 로그인(OAuth)</li>
<li>Refresh Token 및 토큰 재발급 로직</li>
<li>다중 디바이스 로그인 관리</li>
<li>관리자/권한(Role) 다중화</li>
</ul>
<blockquote>
<p>위 항목들은 이후 확장 범위로 제외한다.</p>
</blockquote>
<hr>
<h2><strong>설계 및 기술 자료</strong></h2>
<h3>인증 방식</h3>
<ul>
<li>
<p><strong>JWT 기반 Stateless 인증</strong></p>
</li>
<li>
<p>Access Token 단일 사용 (v1)</p>
</li>
<li>
<p>토큰 전달 방식</p>
<pre><code>Authorization: Bearer {accessToken}
</code></pre>
</li>
</ul>
<hr>
<h3>주요 엔티티 (ERD 기준)</h3>
<h3>users</h3>

필드 | 설명
-- | --
user_id (PK) | 사용자 식별자
login_id | 로그인 아이디 (UNIQUE)
password | BCrypt 암호화 비밀번호
nickname | 서비스 노출 닉네임
is_deleted | 탈퇴 여부 (Soft Delete)
created_at | 생성 시각
updated_at | 수정 시각


<hr>
<h3>주요 API</h3>
<h3>회원가입</h3>
<p><strong>POST /users/signup</strong></p>
<p><strong>로직 흐름</strong></p>
<ol>
<li>필수 값(loginId, password, nickname) 검증</li>
<li>loginId / nickname 중복 체크</li>
<li>BCrypt로 비밀번호 암호화</li>
<li>사용자 저장</li>
<li>userId 반환</li>
</ol>
<hr>
<h3>로그인</h3>
<p><strong>POST /auth/login</strong></p>
<p><strong>로직 흐름</strong></p>
<ol>
<li>loginId 존재 여부 확인</li>
<li>BCrypt 비밀번호 검증</li>
<li>JWT Access Token 발급</li>
<li>userId + accessToken 반환</li>
</ol>
<hr>
<h3> 인증 처리 구조</h3>
<ul>
<li>Spring Security Filter에서 JWT 검증</li>
<li>토큰 유효 시 Security Context에 사용자 정보 저장</li>
<li>Controller 단에서는 인증 여부만 신뢰</li>
</ul>
<hr>
<h2><strong>사용 기술 (Optional)</strong></h2>
<ul>
<li>Spring Security</li>
<li>JWT</li>
<li>BCrypt Password Encoder</li>
<li>MySQL (users 테이블)</li>
</ul>
<hr>
<h2><strong>이외 고려사항들 (Other Considerations)</strong></h2>
<ul>
<li>Stateless 구조로 서버 확장성 확보</li>
<li>인증 실패 사유(401/403)를 명확히 분리</li>
<li>비밀번호 및 민감 정보는 응답에서 절대 반환하지 않음</li>
</ul>
<hr>
<h2><strong>용어 정의 (Glossary)</strong></h2>
<ul>
<li><strong>Access Token</strong>: 사용자 인증을 증명하는 JWT</li>
<li><strong>Stateless 인증</strong>: 서버에 세션 상태를 저장하지 않는 인증 방식</li>
</ul>
<!-- notionvc: 7ac323e1-75b9-441e-b3fa-afbf9e93434f -->

<h1>여행 일정 도메인</h1>
<hr>
<h1><strong>배경</strong></h1>
<p>여행 일정 도메인은</p>
<p>사용자가 직접 입력한 여행 정보를 기반으로</p>
<p><strong>여행 생성, 일정 조회, 일정 수정, 삭제</strong>까지의 핵심 기능을 담당한다.</p>
<p>v1에서는</p>
<p>AI 기반 자동 일정 생성은 제외하고,</p>
<p><strong>사용자 입력 기반 일정 관리의 안정적인 구현</strong>을 목표로 한다.</p>
<hr>
<h1><strong>목표가 아닌 것</strong></h1>
<ul>
<li>AI 기반 일정 자동 생성 및 재생성</li>
<li>이동 거리·시간 최적화</li>
<li>실시간 공동 편집</li>
<li>일정 공유 및 외부 공개 링크</li>
<li>추천 알고리즘 기반 장소 제안</li>
</ul>
<blockquote>
<p>위 기능들은 v2 이후 확장 범위로 제외한다.</p>
</blockquote>
<hr>
<h1><strong>설계 및 기술 자료</strong></h1>
<h2>도메인 책임</h2>
<ul>
<li>여행 기본 정보 관리</li>
<li>여행 일자(Day) 단위 일정 관리</li>
<li>장소 및 이동 정보의 시간순 관리</li>
<li>인증된 사용자 기반 접근 제어</li>
</ul>
<hr>
<h2>주요 엔티티 (ERD 기준)</h2>
<h3>trips</h3>

컬럼 | 설명
-- | --
id (PK) | 여행 식별자
group_id | 여행이 속한 그룹
title | 여행 제목
arrival_date | 여행 시작일
departure_date | 여행 종료일
arrival_time | 도착 시각
departure_time | 출발 시각
travel_city | 여행지
members_number | 여행 인원
total_budget | 총 예산
travel_theme | 여행 테마
wanted_place | 희망 장소
persona | 여행 성향
is_deleted | 삭제 여부 (Soft Delete)


<hr>
<h2>주요 API 및 로직 흐름 (v1)</h2>
<h3>여행 생성</h3>
<p><strong>POST /trips</strong></p>
<p><strong>로직 흐름</strong></p>
<ol>
<li>JWT 인증 사용자 확인</li>
<li>그룹 소속 여부 검증</li>
<li>여행 기본 정보 저장</li>
<li>tripId 반환</li>
</ol>
<hr>
<h3>여행 상세 조회</h3>
<p><strong>GET /trips/{tripId}</strong></p>
<p><strong>로직 흐름</strong></p>
<ol>
<li>여행 접근 권한 확인</li>
<li>여행 기본 정보 조회</li>
<li>응답 반환</li>
</ol>
<hr>
<h3>특정 Day 일정 조회</h3>
<p><strong>GET /trips/{tripId}/itineraries/days/{day}</strong></p>
<p><strong>로직 흐름</strong></p>
<ol>
<li>여행 접근 권한 확인</li>
<li>day_index 기준 itinerary_items 조회</li>
<li>장소 / 이동 이벤트 병합</li>
<li>시간순 정렬 후 반환</li>
</ol>
<hr>
<h3>지도 마커 조회</h3>
<p><strong>GET /trips/{tripId}/itineraries/map</strong></p>
<p><strong>로직 흐름</strong></p>
<ol>
<li>여행 접근 권한 확인</li>
<li>일정에 포함된 장소 조회</li>
<li>위도/경도 기반 마커 정보 반환</li>
</ol>
<hr>
<h3>일정 수정 (사용자 수동)</h3>
<p><strong>PATCH /trips/{tripId}/itineraries</strong></p>
<p><strong>로직 흐름</strong></p>
<ol>
<li>여행 접근 권한 확인</li>
<li>기존 일정 데이터 삭제</li>
<li>요청 payload 기준 일정 재삽입</li>
<li>수정 완료 응답</li>
</ol>
<blockquote>
<p>v1에서는 부분 수정이 아닌 Day 단위 덮어쓰기 방식을 사용한다.</p>
</blockquote>
<hr>
<h3>여행 삭제</h3>
<p><strong>DELETE /trips/{tripId}</strong></p>
<p><strong>로직 흐름</strong></p>
<ol>
<li>여행 접근 권한 확인</li>
<li>여행 및 하위 일정 Soft Delete</li>
<li>204 No Content 반환</li>
</ol>
<hr>
<h2>트랜잭션 설계</h2>
<ul>
<li>여행 생성 / 일정 수정은 <strong>단일 트랜잭션</strong></li>
<li>일정 수정 중 오류 발생 시 전체 롤백</li>
<li>일정 수정은 “삭제 후 재삽입” 방식으로 단순화 (v1)</li>
</ul>
<hr>
<h2><strong>사용 기술 (Optional)</strong></h2>
<ul>
<li>Spring Boot</li>
<li>Spring Data JPA</li>
<li>MySQL</li>
<li>JWT (인증 연계)</li>
<li>Google Maps API (지도 조회)</li>
</ul>
<hr>
<h1><strong>이외 고려사항들</strong></h1>
<ul>
<li>
<p>일정 정렬 기준</p>
<p><code>day_index → start_time → event_order</code></p>
</li>
<li>
<p>비용 합산 로직은 v1에서 서버 계산 제외</p>
</li>
<li>
<p>일정 데이터 구조는 확장을 고려해 설계</p>
</li>
</ul>
<hr>
<h1><strong>함께 논의하고 싶은 내용</strong></h1>
<ul>
<li>일정 수정 시 부분 PATCH 지원 여부</li>
<li>일정 수정 동시성 제어 방식(Optimistic Lock 도입 여부)</li>
<li>일정 삭제 시 Soft Delete 범위 정의</li>
</ul>
<hr>
<h1><strong>용어 정의</strong></h1>
<ul>
<li><strong>Trip</strong>: 하나의 여행 단위</li>
<li><strong>Itinerary</strong>: 여행 내 일자별 일정 묶음</li>
<li><strong>Day Index</strong>: 여행 시작일 기준 N일차</li>
<li><strong>Event Order</strong>: 동일 Day 내 장소/이동 순서</li>
</ul>
<!-- notionvc: a68928b9-a3d5-430e-8389-51965cdb3a06 -->