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
<h2><strong>배경</strong></h2>
<p>여행 일정 도메인은</p>
<p>사용자가 직접 입력한 여행 정보를 기반으로</p>
<p><strong>여행 생성 → 일정 조회 → 일정 수정 → 삭제</strong>까지의 기본 흐름을 담당한다.</p>
<p>v1에서는 일정의 “정확한 저장과 조회”를 우선 목표로 한다.</p>
<hr>
<h2><strong>목표가 아닌 것</strong></h2>
<ul>
<li>AI 기반 일정 자동 생성</li>
<li>일정 최적화(거리/시간 계산)</li>
<li>실시간 협업 일정 편집</li>
<li>일정 공유 및 외부 공개</li>
</ul>
<hr>
<h2><strong>설계 및 기술 자료</strong></h2>
<h3>주요 엔티티 (ERD 기준)</h3>
<h3>trips</h3>

필드 | 설명
-- | --
id (PK) | 여행 ID
group_id | 여행이 속한 그룹
title | 여행 제목
arrival_date / departure_date | 여행 기간
arrival_time / departure_time | 항공편 시각
travel_city | 여행지
members_number | 인원 수
total_budget | 총 예산
travel_theme | 여행 테마
wanted_place | 희망 장소
persona | 여행 성향


<hr>
<h3>itinerary_item_places / transports</h3>
<ul>
<li>장소 방문 / 이동 정보를 동일한 일정 흐름으로 관리</li>
<li>시간순 정렬을 기준으로 화면에 표시</li>
</ul>
<hr>
<h3>주요 API (v1)</h3>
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
<li>JWT 인증</li>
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
<li>day_index 기준 일정 조회</li>
<li>장소 / 이동 정보 시간순 정렬</li>
<li>일정 리스트 반환</li>
</ol>
<hr>
<h3>지도 마커 조회</h3>
<p><strong>GET /trips/{tripId}/itineraries/map</strong></p>
<p><strong>로직 흐름</strong></p>
<ol>
<li>여행 접근 권한 확인</li>
<li>일정에 포함된 장소 조회</li>
<li>지도 마커 정보 반환</li>
</ol>
<hr>
<h3>일정 수정 (사용자 수동)</h3>
<p><strong>PATCH /trips/{tripId}/itineraries</strong></p>
<p><strong>로직 흐름</strong></p>
<ol>
<li>여행 접근 권한 확인</li>
<li>기존 일정 삭제</li>
<li>요청 payload 기준 일정 재삽입</li>
<li>수정 완료 응답</li>
</ol>
<hr>
<h3>여행 삭제</h3>
<p><strong>DELETE /trips/{tripId}</strong></p>
<p><strong>로직 흐름</strong></p>
<ol>
<li>여행 접근 권한 확인</li>
<li>여행 및 하위 일정 삭제</li>
<li>204 No Content 반환</li>
</ol>
<hr>
<h3>트랜잭션 설계</h3>
<ul>
<li>여행 생성 / 일정 수정은 <strong>단일 트랜잭션</strong></li>
<li>일정 수정 중 오류 발생 시 전체 롤백</li>
<li>v1에서는 삭제 후 재삽입 방식으로 단순화</li>
</ul>
<hr>
<h2><strong>사용 기술</strong></h2>
<ul>
<li>Spring Boot</li>
<li>JPA / Hibernate</li>
<li>MySQL</li>
<li>Google Maps API (조회용)</li>
</ul>
<hr>
<h2><strong>이외 고려사항들</strong></h2>
<ul>
<li>
<p>일정 정렬 기준:</p>
<p><code>day_index → start_time → event_order</code></p>
</li>
<li>
<p>비용 합산은 v1에서 서버 계산 제외</p>
</li>
<li>
<p>일정 데이터 구조는 확장 가능하게 설계</p>
</li>
</ul>
<hr>
<h2><strong>함께 논의하고 싶은 내용</strong></h2>
<ul>
<li>일정 수정 시 부분 수정(PATCH) vs 전체 덮어쓰기 정책</li>
</ul>
<hr>
<h2><strong>용어 정의 (Glossary)</strong></h2>
<ul>
<li><strong>Trip</strong>: 하나의 여행 단위</li>
<li><strong>Itinerary</strong>: 여행 내 일자별 일정 묶음</li>
<li><strong>Day Index</strong>: 여행 시작일 기준 N일차</li>
</ul>
<!-- notionvc: a39e9e1d-d175-4716-accc-746031d9425a -->