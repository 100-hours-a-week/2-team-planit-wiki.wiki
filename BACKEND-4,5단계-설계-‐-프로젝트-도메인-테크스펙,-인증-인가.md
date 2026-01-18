<h1>인증/인가 설계</h1>
<hr>
<h1><strong>배경</strong></h1>
<p>본 프로젝트의 모든 핵심 기능은 <strong>인증된 사용자</strong>를 기준으로 동작한다.</p>
<p>따라서 인증/인가 도메인은 시스템 전반의 <strong>접근 제어 기준점</strong>이 된다.</p>
<p>v1부터 v3까지는</p>
<ul>
<li>구현 복잡도를 낮추고</li>
<li>인증 흐름을 단순화하며</li>
<li>Stateless 서버 구조를 유지하기 위해</li>
</ul>
<p><strong>JWT Access Token 단일 인증 방식</strong>을 사용한다.</p>
<p>Refresh Token은 <strong>v3까지 사용하지 않는다</strong>.</p>
<hr>
<h1><strong>목표가 아닌 것</strong></h1>
<ul>
<li>소셜 로그인(OAuth)</li>
<li>Refresh Token / Token Rotate / Token 재발급</li>
<li>다중 디바이스 로그인 관리</li>
<li>관리자(Admin) 및 ACL 기반 권한 모델</li>
<li>SSO, 2FA, 고급 인증 정책</li>
</ul>
<blockquote>
<p>v1~v3은 “Access Token 기반 인증 + 리소스 접근 제어”에 집중한다.</p>
</blockquote>
<hr>
<h1><strong>설계 및 기술 자료</strong></h1>
<h2>인증/인가 아키텍처 개요</h2>
<h3>전체 흐름 구조</h3>
<pre><code>Client
 └─ Authorization: Bearer {JWT}
        ↓
Spring Security Filter Chain
 ├─ JwtAuthenticationFilter
 │    ├─ Authorization Header 파싱
 │    ├─ JWT 서명 검증
 │    ├─ 만료(exp) 검증
 │    └─ SecurityContext 인증 객체 저장
 ↓
Controller
 ↓
Service
 ├─ 비즈니스 로직
 └─ 리소스 접근 권한 검증
</code></pre>
<h3>책임 분리 원칙</h3>

계층 | 책임
-- | --
Filter | 인증(Authentication)
Controller | 요청 라우팅
Service | 인가(Authorization) + 비즈니스 로직


<hr>
<h2>7️⃣ 보안 설계 (Security)</h2>
<h3>비밀번호 암호화</h3>
<ul>
<li>BCrypt 단방향 해시</li>
<li>평문 저장/로그 출력 금지</li>
</ul>
<hr>
<h3>HTTPS</h3>
<ul>
<li>인증/인가 API는 HTTPS 환경 전제</li>
<li>토큰 탈취 위험 최소화</li>
</ul>
<hr>
<h3>CSRF</h3>
<ul>
<li>Stateless JWT 구조</li>
<li>서버 세션 미사용 → CSRF 공격 대상 아님</li>
<li>v1~v3 CSRF 보호 비활성화</li>
</ul>
<hr>
<h3>로그 보안 정책</h3>
<ul>
<li>Authorization 헤더 로그 출력 금지</li>
<li>password, token 마스킹 처리</li>
</ul>
<hr>
<h2>인증/인가 시퀀스 (구현 기준)</h2>
<h3>로그인</h3>
<ol>
<li>Client → <code>/auth/login</code></li>
<li>ID/PW 검증</li>
<li>Access Token 발급</li>
<li>Client 저장</li>
</ol>
<h3>보호 API 호출</h3>
<ol>
<li>Client → Authorization 헤더 포함 요청</li>
<li>JwtAuthenticationFilter 검증</li>
<li>SecurityContext 설정</li>
<li>Service 인가 검증</li>
<li>정상 처리 / 403 반환</li>
</ol>
<hr>
<h2><strong>사용 기술</strong></h2>
<ul>
<li>Spring Boot 3.x</li>
<li>Spring Security</li>
<li>JWT (jjwt)</li>
<li>BCrypt Password Encoder</li>
<li>MySQL</li>
</ul>
<hr>
<h1><strong>이외 고려사항들</strong></h1>
<ul>
<li>Access Token 단일 구조로 서버 무상태성 유지</li>
<li>토큰 만료 시간은 운영 중 조정 가능</li>
<li>Refresh Token 도입 시 전체 인증 아키텍처 재설계 필요</li>
</ul>
<hr>
<h1><strong>용어 정의</strong></h1>
<ul>
<li><strong>Authentication</strong>: 사용자 식별</li>
<li><strong>Authorization</strong>: 리소스 접근 제어</li>
<li><strong>JWT</strong>: JSON Web Token</li>
<li><strong>Stateless</strong>: 서버 세션 미저장 구조</li>
</ul>
<!-- notionvc: d22ea2d1-7213-437b-81a0-45ff4672b53e -->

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