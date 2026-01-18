# 인증/인가 설계

---

# **배경**

본 프로젝트의 모든 핵심 기능은 **인증된 사용자**를 기준으로 동작한다.

따라서 인증/인가 도메인은 시스템 전반의 **접근 제어 기준점**이 된다.

v1부터 v3까지는

- 구현 복잡도를 낮추고
- 인증 흐름을 단순화하며
- Stateless 서버 구조를 유지하기 위해

**JWT Access Token 단일 인증 방식**을 사용한다.

Refresh Token은 **v3까지 사용하지 않는다**.

---

# **목표가 아닌 것**

- 소셜 로그인(OAuth)
- Refresh Token / Token Rotate / Token 재발급
- 다중 디바이스 로그인 관리
- 관리자(Admin) 및 ACL 기반 권한 모델
- SSO, 2FA, 고급 인증 정책

> v1~v3은 “Access Token 기반 인증 + 리소스 접근 제어”에 집중한다.
>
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


<!-- notionvc: b92818ac-b5cd-460b-bd29-cf6b3024c642 -->
## 사용자 식별 방식

### 선택 방식

- **JWT Access Token**
- Stateless 구조 (서버 세션 미사용)

### 토큰 전달 방식

```
Authorization: Bearer {accessToken}
```

---

### JWT Payload 설계 (v1~v3 고정)

```json
{
  "userId": 1,
  "iat": 1710000000,
  "exp": 1710001800
}
```

### 설계 근거

- 토큰 크기 최소화
- 토큰에 권한 정보 포함하지 않음
    - 권한은 DB 기반 리소스 검증으로 처리
- Role 단일(USER) 구조와 일치
<h2>토큰 정책</h2>
<h3>Access Token 정책 (v1~v3)</h3>

항목 | 정책
-- | --
토큰 타입 | JWT
만료 시간 | 30분
서명 알고리즘 | HS256
Secret Key | 서버 환경 변수
저장 위치(클라이언트) | 메모리 / 스토리지
재발급 | ❌ (만료 시 재로그인)


<hr>
<h3>토큰 검증 세부 로직</h3>
<ol>
<li>Authorization 헤더 존재 여부 확인</li>
<li>Bearer 형식 검증</li>
<li>JWT 서명 검증</li>
<li>만료 시간(exp) 검증</li>
<li>userId Claim 추출</li>
</ol>
<pre><code>실패 시 즉시 401 Unauthorized 반환
</code></pre>
<!-- notionvc: 24400051-d9ec-488e-94ac-a2965c42fb66 -->
### Refresh Token 미사용 정책 (v1~v3)

### 명시적 제외 이유

- 토큰 저장/회전/무효화 로직 불필요
- 서버 상태 관리 비용 제거
- 인증 흐름 단순화로 유지보수성 향상
- 초기~중기 서비스 트래픽 규모에서 충분한 보안 수준 확보

### UX 영향

- Access Token 만료 시 재로그인 필요
- v1~v3 범위에서는 허용 가능한 UX 비용으로 판단

> Refresh Token은 이후 검토 대상
>
<h2>인가 정책</h2>
<h2>Role 설계 (v1~v3)</h2>

Role | 설명
-- | --
USER | 일반 사용자


<ul>
<li>Role은 인증 성공 시 자동 부여</li>
<li>Role 기반 분기보다 <strong>리소스 접근 검증 중심 설계</strong></li>
</ul>
<!-- notionvc: 40de421b-b012-4ce4-a542-f0e641835fef -->
<h2>Permission 설계 원칙</h2>
<h3>1) 인증 기반 접근 제어</h3>

API | 인증
-- | --
회원가입 | X
로그인 | X
여행/일정 API | O


<hr>
<!-- notionvc: d3877fca-6a78-43fc-818c-c5e37495655f -->
<h3>2) 리소스 접근 권한 검증</h3>
<hr>
<ul>
<li>여행(trip), 일정(itinerary)은 <strong>소유/소속 기반 인가</strong></li>
</ul>
<pre><code class="language-java">validateTripAccess(userId, tripId)
</code></pre>
<h3>검증 기준</h3>
<ul>
<li>사용자가 해당 trip의 생성자이거나</li>
<li>사용자가 해당 trip이 속한 group의 멤버</li>
</ul>
<hr>
<h3>상태 코드 정책</h3>

상황 | 상태 코드
-- | --
토큰 없음/위조/만료 | 401
인증은 성공, 권한 없음 | 403
리소스 없음 | 404


<!-- notionvc: 6e96e4b1-b25d-4dbd-abf6-0b49f02a9e09 -->
## 인가 처리 위치 상세

### Filter 계층

- 인증만 처리
- 권한 판단 ❌

### Service 계층

- 리소스 접근 검증
- 도메인 규칙 반영

```java
public void validateTripAccess(Long userId, Long tripId) {
    // trip 존재 여부
    // 사용자 소유/소속 여부
}
```
<h2>API별 인증/인가 적용</h2>

API | Method | 인증 | 인가
-- | -- | -- | --
/users/signup | POST | X | X
/auth/login | POST | X | X
/trips | POST | O | USER
/trips/{id} | GET | O | 소유/소속
/trips/{id} | DELETE | O | 소유/소속
/itineraries | GET | O | 소유/소속


<!-- notionvc: f2eb93e5-00e0-4d59-a68d-8d4fbea41f1b -->
## 보안 설계 (Security)

### 비밀번호 암호화

- BCrypt 단방향 해시
- 평문 저장/로그 출력 금지

---

### HTTPS

- 인증/인가 API는 HTTPS 환경 전제
- 토큰 탈취 위험 최소화

---

### CSRF

- Stateless JWT 구조
- 서버 세션 미사용 → CSRF 공격 대상 아님
- v1~v3 CSRF 보호 비활성화

---

### 로그 보안 정책

- Authorization 헤더 로그 출력 금지
- password, token 마스킹 처리
---
## 인증/인가 시퀀스 (구현 기준)

### 로그인

1. Client → `/auth/login`
2. ID/PW 검증
3. Access Token 발급
4. Client 저장

### 보호 API 호출

1. Client → Authorization 헤더 포함 요청
2. JwtAuthenticationFilter 검증
3. SecurityContext 설정
4. Service 인가 검증
5. 정상 처리 / 403 반환

---

## **사용 기술**

- Spring Boot 3.x
- Spring Security
- JWT (jjwt)
- BCrypt Password Encoder
- MySQL

# **이외 고려사항들**

- Access Token 단일 구조로 서버 무상태성 유지
- 토큰 만료 시간은 운영 중 조정 가능
- Refresh Token 도입 시 전체 인증 아키텍처 재설계 필요

---

# **용어 정의**

- **Authentication**: 사용자 식별
- **Authorization**: 리소스 접근 제어
- **JWT**: JSON Web Token
- **Stateless**: 서버 세션 미저장 구조

---
<h1>사용자 인증 도메인 (Authentication Domain)</h1>
<hr>
<h1><strong>배경 (Background)</strong></h1>
<p>본 프로젝트는 로그인 기반 서비스로,</p>
<p>여행 생성·조회·수정·삭제 등 모든 핵심 기능이 <strong>인증된 사용자</strong>를 기준으로 동작한다.</p>
<p>따라서 사용자 인증 도메인은</p>
<p>서비스 전반의 <strong>접근 제어 기준점(Single Source of Truth)</strong> 역할을 하며,</p>
<p>v1에서는 <strong>자체 회원가입 + 로그인 + 사용자 식별</strong> 기능을 안정적으로 제공하는 것을 목표로 한다.</p>
<hr>
<h1><strong>설계 및 기술 자료 (Architecture and Technical Documentation)</strong></h1>
<h2>도메인 책임 (Domain Responsibility)</h2>
<p>사용자 인증 도메인은 다음 책임을 가진다.</p>
<ul>
<li>사용자 계정 생성 및 관리</li>
<li>로그인 자격 증명 검증</li>
<li>인증 토큰(JWT) 발급</li>
<li>요청 사용자 식별 정보 제공</li>
<li>인증 실패/성공에 대한 명확한 응답</li>
</ul>
<blockquote>
<p>권한 판단(인가)은 인증 도메인이 아닌 **각 비즈니스 도메인(Service)**에서 수행한다.</p>
</blockquote>
<hr>
<h2>데이터 모델 (ERD 기준)</h2>
<h3>users 테이블</h3>

컬럼 | 타입 | 설명
-- | -- | --
id | BIGINT (PK) | 사용자 식별자
login_id | VARCHAR | 로그인 아이디 (UNIQUE)
password | VARCHAR | BCrypt 암호화 비밀번호
nickname | VARCHAR | 사용자 닉네임
is_deleted | BOOLEAN | 탈퇴 여부 (Soft Delete)
created_at | DATETIME | 생성 시각
updated_at | DATETIME | 수정 시각


<hr>
<h2>트랜잭션 설계</h2>
<ul>
<li>회원가입은 단일 트랜잭션</li>
<li>사용자 저장 실패 시 전체 롤백</li>
<li>로그인은 조회 + 검증만 수행 (트랜잭션 불필요)</li>
</ul>
<hr>
<h2>확장 고려 사항 (설계에 포함)</h2>
<ul>
<li>users 테이블 확장으로 OAuth 연동 가능</li>
</ul>
<!-- notionvc: c16bac02-2a74-4e71-8f46-f5f8e133f03f -->
---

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