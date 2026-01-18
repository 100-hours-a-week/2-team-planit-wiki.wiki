<h1>인증/인가 설계</h1>
<hr>
<h1><strong>배경</strong></h1>
<p>본 프로젝트의 핵심 기능(여행 생성/조회/수정/삭제, 일정 조회/수정 등)은 모두 <strong>인증된 사용자</strong>를 기준으로 동작한다.</p>
<p>따라서 v1에서는 서버 확장성과 구현 단순성을 동시에 확보하기 위해 <strong>JWT 기반 Stateless 인증/인가</strong>를 적용한다.</p>
<hr>
<h1><strong>목표가 아닌 것</strong></h1>
<ul>
<li>소셜 로그인(OAuth)</li>
<li>Refresh Token 및 토큰 재발급(rotate) 정책</li>
<li>다중 디바이스 로그인/세션 관리</li>
<li>관리자(Admin) 역할 및 세분화된 권한(ACL) 모델</li>
<li>SSO, 2FA, 리스크 기반 인증 등 고급 인증 체계</li>
</ul>
<blockquote>
<p>v1은 “기본 로그인 + API 접근 제어”에 집중하고, 위 기능은 v2 이후로 확장한다.</p>
</blockquote>
<hr>
<h1><strong>설계 및 기술 자료</strong></h1>
<h2>1) 사용자 식별 방식</h2>
<h3>선택 방식</h3>
<ul>
<li><strong>JWT Access Token 기반 인증</strong></li>
<li><strong>Stateless</strong>: 서버는 세션 상태를 저장하지 않음</li>
<li>모든 보호 API는 Authorization 헤더로 토큰 전달</li>
</ul>
<h3>토큰 전달 방식</h3>
<pre><code>Authorization: Bearer {accessToken}

</code></pre>
<h3>선택 근거</h3>
<ul>
<li>세션 스토리지 없이도 사용자 식별이 가능하여 <strong>수평 확장에 유리</strong></li>
<li>모바일/웹 클라이언트에서 공통 방식으로 적용 가능</li>
<li>Spring Security Filter에서 인증을 일괄 처리하여 <strong>Controller/Service 로직 단순화</strong></li>
</ul>
<hr>
<h2>2) 토큰 정책</h2>
<h3>Access Token</h3>

항목 | 정책(v1)
-- | --
포맷 | JWT
만료 시간 | 30분 (운영/테스트 환경에서 조정 가능)
서명 알고리즘 | HS256 (서버 Secret Key)
포함 클레임 | userId(필수), iat, exp
저장 위치(클라) | 메모리/스토리지(클라이언트 정책)
재발급 | v1에서는 만료 시 재로그인


<ul>
<li>v1에서는 단일 Role만 운영한다.</li>
<li>“관리자/운영자” 권한 모델은 v2 이후로 분리한다.</li>
</ul>
<hr>
<h2>권한(Permission) 원칙 (v1)</h2>
<h3>1) 인증 기반 접근 제어</h3>
<ul>
<li>보호 API는 기본적으로 <strong>인증된 사용자만 접근 가능</strong></li>
<li>예외(공개 API)
<ul>
<li>회원가입</li>
<li>로그인</li>
</ul>
</li>
</ul>
<h3>2) 리소스 소유자/소속 기반 인가</h3>
<ul>
<li><strong>여행(trip) 및 일정(itinerary) 관련 API</strong>
<ul>
<li>요청 사용자가 해당 trip에 접근 가능한지 확인</li>
<li>기준(예시):
<ul>
<li>사용자가 해당 trip의 생성자이거나</li>
<li>사용자가 해당 trip이 속한 group의 멤버</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>3) 상태 코드 정책</h3>
<ul>
<li><strong>401 Unauthorized</strong>: 인증 실패(토큰 없음/만료/위조)</li>
<li><strong>403 Forbidden</strong>: 인증은 되었지만 권한 없음(그룹 미가입/소유자 아님 등)</li>
<li><strong>404 Not Found</strong>: 리소스 자체가 없음(tripId 없음 등)</li>
</ul>
<hr>
<h2>인가 처리 위치</h2>
<h3>Filter (Spring Security)</h3>
<ul>
<li>JWT 검증 성공 시 <code>SecurityContext</code>에 인증 객체 설정</li>
<li>인증 실패는 컨트롤러 진입 전 401로 처리</li>
</ul>
<h3>Service Layer</h3>
<ul>
<li>리소스 접근 권한 검증(예: trip 접근 가능 여부, 삭제 가능 여부)</li>
<li>비즈니스 정책이므로 Service에서 명확히 관리</li>
</ul>
<hr>
<h2>4) 보안 설계 (Security)</h2>
<h3>비밀번호 암호화</h3>
<ul>
<li><strong>BCrypt</strong> 사용 (단방향 해시)</li>
<li>저장 시 평문 비밀번호 저장 금지</li>
<li>로그인 시 BCrypt match로 검증</li>
</ul>
<h3>HTTPS</h3>
<ul>
<li>인증/인가 관련 API는 <strong>HTTPS 환경 전제</strong></li>
<li>토큰 탈취 위험 감소</li>
</ul>
<h3>CSRF</h3>
<ul>
<li>JWT 기반 Stateless 구조로 서버 세션을 사용하지 않으므로
<ul>
<li>기본적으로 CSRF 방어 대상이 되는 세션 인증 구조가 아님</li>
</ul>
</li>
<li>v1 정책
<ul>
<li>CSRF 보호는 비활성화(Stateless API 서버 기준)</li>
</ul>
</li>
</ul>
<h3>민감 정보 로그 정책</h3>
<ul>
<li>Authorization 헤더 / password는 로그에 남기지 않음</li>
<li>예외 발생 시에도 민감 값 마스킹 처리</li>
</ul>
<hr>
<h2>인증/인가 흐름 요약 (v1)</h2>
<ol>
<li>사용자가 <code>/auth/login</code>으로 로그인 요청</li>
<li>서버가 자격 증명 검증 후 accessToken 발급</li>
<li>클라이언트는 이후 요청마다 <code>Authorization: Bearer {token}</code> 포함</li>
<li>Security Filter가 토큰 검증 후 userId를 SecurityContext에 세팅</li>
<li>Service에서 리소스 접근 권한(소속/소유) 검증 후 처리</li>
</ol>
<hr>
<h2><strong>사용 기술 (Optional)</strong></h2>
<ul>
<li>Spring Boot 3.x</li>
<li>Spring Security</li>
<li>JWT 라이브러리 (예: jjwt 등)</li>
<li>BCrypt Password Encoder</li>
<li>MySQL (users 및 권한 검증용 관계 데이터)</li>
</ul>
<hr>
<h1><strong>이외 고려사항들 (Other Considerations) (Optional)</strong></h1>
<ul>
<li>*토큰 만료 시간(30분)**은 보안/UX 트레이드오프이며 운영 중 조정 가능</li>
<li>Refresh Token을 생략하므로 만료 시 재로그인이 필요 (UX 영향 명시)</li>
<li>권한 검증 로직은 Service에서 공통 메서드로 추출하여 중복 방지</li>
<li>(확장) Refresh Token 도입 시
<ul>
<li>탈취 대응(rotate/blacklist)</li>
<li>Cookie 기반 보안 정책(SameSite/HttpOnly/Secure)</li>
<li>CSRF 방어 재검토 필요</li>
</ul>
</li>
</ul>
<hr>
<h1><strong>함께 논의하고 싶은 내용</strong></h1>
<ul>
<li>로그아웃 기능을 v2에서 토큰 무효화(blacklist)로 처리할지 여부</li>
</ul>
<hr>
<h1><strong>용어 정의</strong></h1>
<ul>
<li><strong>Authentication(인증)</strong>: 사용자가 누구인지 확인하는 과정(로그인/토큰 검증)</li>
<li><strong>Authorization(인가)</strong>: 인증된 사용자가 특정 리소스에 접근 가능한지 판단하는 과정</li>
<li><strong>Access Token</strong>: 사용자 인증을 증명하는 JWT</li>
<li><strong>Stateless</strong>: 서버가 세션 상태를 저장하지 않는 구조</li>
<li><strong>401 Unauthorized</strong>: 인증 실패</li>
<li><strong>403 Forbidden</strong>: 권한 부족(인가 실패)</li>
</ul>
<!-- notionvc: 7a62172d-bd6d-4c89-aa89-1fabed8bb7d6 -->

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