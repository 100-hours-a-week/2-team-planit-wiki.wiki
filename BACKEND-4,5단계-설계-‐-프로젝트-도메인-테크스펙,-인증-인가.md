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

# 일정 생성 도메인

# 배경 (Background)

- **프로젝트 목표 (Objective):**
    
    유저가 입력한 여행 조건(도시/기간/예산/테마 등)을 기반으로 **AI가 빠르게 일정 초안을 생성**하고, 유저가 손쉽게 **재생성/수정 방향을 반복**하며 “만족 가능한 여행 일정 결과물”에 도달하도록 한다.
    
- **핵심 결과 (Key Result) (예시):**
    - **KR1:** 일정 생성 요청 → 첫 결과 수신까지 평균 소요시간 X초 이내
    - **KR2:** 일정 재생성 기능 이용 시, 유저의 최종 일정 확정률(또는 공유/저장 전환) X% 달성
    - **KR3:** 일정 생성/조회 API 에러율 X% 이하 유지
- **문제 정의 (Problem):**
    - 여행 계획은 고려 변수가 많아(기간/예산/취향/동선 등) 유저가 직접 구성하면 시간이 오래 걸리고 피로도가 높다.
    - AI 기반 생성은 “빠른 초안”에는 강하지만, 결과 품질 편차/검증/저장 과정이 없으면 서비스 신뢰도가 떨어질 수 있다.
    - 일정은 “일(day) 단위 + 이벤트 순서 + 시간/비용” 같은 구조적 제약이 있어, 응답 정규화/검증 없이 저장하면 UI/데이터 일관성이 쉽게 깨진다.
- **가설 (Hypothesis):**
    
    “여행 조건을 구조화 + AI 응답 검증/정규화 + 결과를 DB에 안정적으로 저장/조회” 흐름을 갖추면, 유저는 더 적은 노력으로 유의미한 일정 결과를 얻고 서비스 만족도가 올라갈 것이다.
    
- **관련 자료:**
    - ERD: https://www.erdcloud.com/d/NYSvZB9ddrYWwsXyB
    - API 명세: https://docs.google.com/spreadsheets/d/1piMuSnazdPRsG4V_kLcYimDGz1uQqhjpvcoxWEU_TlE/edit?gid=1878554884#gid=1878554884

---

# 목표가 아닌 것 (Non-goals) (Optional)

- **실시간 일정 공동편집(구글독스 같은 협업 편집):** v1 범위에서 제외
- **완전 자동 최적화(교통/혼잡도/실시간 영업시간까지 반영한 최적 경로):** 후속 고도화 과제
- **정교한 개인화 추천(장기 행동 데이터 기반 ML 추천):** v1에서는 “입력 파라미터 기반” 수준에 집중
- **일정 내 세부 예약/결제(티켓 구매, 예약 확정):** 도메인 분리 필요로 v1 제외

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## 1. 데이터베이스 스키마 (ERD)

- 일정생성(=AI 일정 결과 저장) 도메인에서 **여행(trips) 1건**을 기준으로 **일별 일정(itinerary_items)** 이 생성되고, 각 일별 일정은 **장소 방문 이벤트(itinerary_item_places)** 와 **이동 이벤트(itinerary_item_transports)** 로 구성됩니다.
- **주요 테이블:**
    - `trips` : 여행 기본 정보(도시/기간/예산/테마/인원/페르소나 등) + 그룹 소속
    - `itinerary_items` : 여행 내 N일차 단위의 “일별 일정” (tripId + dayIndex)
    - `itinerary_item_places` : 특정 일별 일정에 포함된 “장소 방문 이벤트” (event_order로 순서)
    - `itinerary_item_transports` : 특정 일별 일정에 포함된 “이동 이벤트” (event_order로 순서)

### 관계

- `groups (1) - (N) trips`
- `trips (1) - (N) itinerary_items`
- `itinerary_items (1) - (N) itinerary_item_places`
- `itinerary_items (1) - (N) itinerary_item_transports`
- `itinerary_item_places (N) - (1) places` *(places는 장소 도메인 테이블로 가정 / FK 존재)*

## 2. API 명세 (API Specifications)

## 일정생성

- **API 명세:**
    - `POST /trips/{tripId}/itineraries`
    - api문서 링크:
- **권한 :**
    - 로그인 사용자
    - `tripId`가 속한 그룹의 멤버(최소 “조회 권한”)
    - 일정 생성/재생성은 일반적으로 **trip 작성자(혹은 그룹 내 특정 권한)** 로 제한하는 것을 권장 *(정책 선택지 아래 참고)*
- **구현 상세 :**
    - **요청 (Request Body) 예시(권장 형태)**
        - 이미 `trips` 테이블에 여행 기본 정보가 있다면, **생성 요청은 최소 파라미터**만 받는 편이 깔끔합니다.
        
        ```json
        {
          "generationMode": "FIRST_CREATE",
          "constraints": {
            "pace": "NORMAL",
            "startTime": "09:00",
            "endTime": "21:00",
            "mustIncludePlaceIds": [101, 203],
            "avoidPlaceIds": [999],
            "mustIncludeKeywords": ["야경", "현지맛집"],
            "avoidKeywords": ["매운 음식"]
          }
        }
        
        ```
        
    - **처리 로직(권장 플로우):**
        1. `tripId` 유효성 검증 + 권한 검증(그룹 멤버십 / 생성 권한)
        2. `trips`에서 여행 기본 정보 로드(도시/기간/예산/테마/페르소나 등)
        3. 기존 일정 존재 여부 확인
            - 최초 생성이면 없어야 정상 / 이미 존재하면 `409 CONFLICT` 또는 재생성 API로 유도
        4. AI 프롬프트 입력 데이터 구성
            - trips + 제약조건(constraints) + places 후보 리스트(장소 도메인/외부 API에서 후보 확보)
        5. AI 호출(외부 네트워크 I/O)
            - 타임아웃/재시도/서킷브레이커 정책 적용 권장
            - AI 응답을 “일(day) 단위 + 이벤트 시퀀스”로 파싱 가능한 형태로 강제(스키마 기반)
        6. AI 응답 검증/정규화
            - day 수가 여행 기간과 일치하는지
            - event_order 연속성, 시간 범위(start_time/duration_time), 비용(cost) 음수 여부 등
    - **트랜잭션 관리(중요):**
        - **AI 호출은 트랜잭션 밖에서 수행**(락 점유/커넥션 점유 방지)
        - DB 저장 단계만 `@Transactional` 로 원자성 보장
            - 저장 도중 실패 시 itinerary 관련 insert 전체 롤백
        - 동시성(중복 생성) 방지:
            - `(travel_id, day_index)` 유니크 + “이미 일정 존재” 체크를 함께 사용하면 안정적
    - **선택지/트레이드오프(핵심):**
        - 생성 권한 정책
            - A) 그룹원 누구나 생성 가능: UX 단순 / 악용·중복 생성 리스크
            - B) trip 생성자(혹은 총무)만: 데이터 안정 / 권한 로직 추가
        - “장소 후보를 어디서 가져오나”
            - A) 내부 places DB 기반: 속도/일관성 / 커버리지 제한
            - B) 외부 지도 API 기반: 품질/커버리지 / 비용·쿼터·장애 리스크

---

## 일정 재생성

- **API 명세(권장):**
    - `PUT /trips/{tripId}/itineraries`
    - api문서 링크:
- **권한 :**
    - 일정생성과 동일(보통 더 엄격하게: trip 생성자/권한자만)
- **구현 상세 :**
    - **요청 (Request Body) 예시**
        
        ```json
        {
          "generationMode": "REGENERATE",
          "regenerateReason": "동선이 너무 빡빡함",
          "keep": {
            "keepDayIndexes": [1],
            "keepPlaceItemIds": [555, 556]
          },
          "constraints": {
            "pace": "SLOW",
            "avoidKeywords": ["줄 긴 맛집"]
          }
        }
        
        ```
        
    - **처리 로직(권장 플로우):**
        1. `tripId` 검증 + 권한 검증
        2. 기존 일정 로드
            - `itinerary_items` + 하위 places/transports
        3. keep 정책 반영해 “고정할 데이터”와 “재생성 대상”을 분리
        4. AI 입력 구성(기존 일정 일부 + 변경 제약조건)
        5. AI 호출 → 응답 파싱/검증
        6. **DB 반영 전략 선택**
            - (권장) “재생성 대상 day”만 delete 후 insert
            - keep 대상은 유지
        7. 응답 반환
    - **트랜잭션 관리(필수):**
        - “삭제 + 재삽입”이 함께 일어나므로 DB 반영은 반드시 원자적으로 처리
        - 특히 하위 테이블이 2개(places/transports)라서 **삭제 순서**(자식 → 부모) 또는 FK CASCADE 정책 정리 필요
    - **문서화/Best Practice 포인트:**
        - 재생성은 단순 overwrite가 아니라 “부분 유지(keep)”가 들어가 UX/데이터 일관성에 유리하다는 근거
        - 재생성 시 **기존 일정 백업(스냅샷)** 을 둘지에 대한 판단(아래 제안 참고)
    - **선택지/트레이드오프:**
        - 스냅샷(버전) 저장 여부
            - A) 저장 안 함: 구현 단순 / 재생성 실패·품질 불만 시 복구 불가
            - B) itinerary_versions 같은 히스토리 테이블 추가: 복구·비교 가능 / 테이블·용량·조회 복잡도 증가

---

## 전체일정 삭제

- **API 명세:**
    - `DELETE /trips/{tripId}`
    - api문서 링크:
- **권한 :**
    - 로그인 사용자
    - 보통 `trip` 소유자/그룹 내 권한자만 허용(공개 일정 공유 모델이면 정책 분리)
- **구현 상세 :**
    - **요청 (Request Body):** 없음
    - **처리 로직:**
        1. `tripId` 존재 확인
        2. 권한 검증(삭제 권한)
        3. 연관 데이터 삭제
            - itinerary 관련 데이터(일정/장소/이동)
            - (추가로 존재할 수 있는) 채팅방, 공유 링크, 좋아요/댓글/스크랩 등 연관 도메인 처리 정책 적용
        4. `trips` 삭제
        5. 삭제 완료 응답
- **트랜잭션 관리:**
    - 여러 테이블 삭제가 동반되면 트랜잭션 처리 권장
    - FK ON DELETE CASCADE를 쓸지 vs 애플리케이션에서 명시 삭제할지 선택 필요
        - CASCADE: 단순/안전 / 의도치 않은 대량삭제 위험
        - 명시 삭제: 통제 용이 / 코드 복잡도 증가

---

## 일정 결과물조회

- **API 명세:**
    - `GET /trips/{tripId}/itineraries/days/{day}`
    - api문서 링크:
- **권한 :**
    - **모두 조회 가능**(사용자 정책 기준)
        - 본인일 경우: 기본적으로 모든 UI 포함한 페이지 조회
        - 타인일 경우: 채팅 버튼/재생성 버튼 제외하고 조회
    - 구현 관점에서는 **“데이터 접근 권한”** 과 **“UI 권한 플래그”** 를 분리해서 내려주는 것이 깔끔
- **구현 상세 :**
    - **요청 (Request Body):** 없음
    - **처리 로직:**
        1. `tripId`, `day` 유효성 검증
        2. trip 공개 범위/권한 확인
            - 공개 일정이면 누구나
            - 비공개면 그룹원만
        3. `itinerary_items`에서 `(travel_id=tripId, day_index=day)` 조회
        4. 하위 데이터 조회
            - `itinerary_item_places` (event_order ASC)
            - `itinerary_item_transports` (event_order ASC)
        5. **응답 조립**
            - 서버에서 “타임라인 형태로 merge” 해서 내려주기
                - 이유: 현재 스키마는 장소/이동이 분리되어 있어 클라이언트 merge 로직이 복잡해짐
        6. UI 권한 플래그 계산
            - `canChat`, `canRegenerate` 등을 로그인 사용자/소유자 여부로 계산
        7. 응답 반환
- **응답 예시**

```json
{
  "message": "success",
  "data": {
    "tripId": 12,
    "dayIndex": 2,
    "timeline": [
      {
        "type": "PLACE",
        "eventOrder": 1,
        "placeId": 101,
        "startTime": "10:00",
        "durationTime": "01:30",
        "cost": 0
      },
      {
        "type": "TRANSPORT",
        "eventOrder": 2,
        "transport": "SUBWAY",
        "startTime": "11:40",
        "durationTime": "00:25"
      }
    ],
    "uiPermissions": {
      "canChat": false,
      "canRegenerate": false
    }
  }
}

```

---

---

# 이외 고려사항들 (Other Considerations) (Optional)

- **성능:**
    - AI 호출이 병목이므로 **타임아웃/재시도/서킷브레이커** 같은 외부 호출 안정성 고려
    - 조회는 자주 발생하므로 `tripId + dayIndex` 기반 인덱스와 커버링 조회 고려
- **데이터 정합성:**
    - AI 응답은 반드시 **일수(day count), event_order 연속성, 시간/비용 유효성** 검증 후 저장
    - 재생성 시 “부분 유지(keep)”가 들어가면 삭제/삽입 범위를 명확히 정의
- **보안/개인정보:**
    - 프롬프트에 유저 입력(취향/메모)이 포함될 수 있어 **저장/로그 정책**을 명확히
    - AI 응답 원문 저장 여부(로그/회고 vs 개인정보/용량) 트레이드오프 존재

---

## 함께 논의하고 싶은 내용 (Open Questions) (Optional)

- **일정 재생성 정책**
    - 재생성 시 기존 일정 버전을 저장(스냅샷)할지? (복구/비교 vs 용량/복잡도)
- **AI 품질 보정 레이어**
    - AI가 준 결과를 “룰 기반으로 2차 보정(시간 범위, 과도한 동선 등)”할지, 아니면 단순 검증만 할지?
- **공개 범위**
    - 일정 결과물 공개 조회를 어디까지 허용할지(모두 공개 vs 그룹원만 vs 링크 보유자만)

---

## 용어 정의 (Glossary) (Optional)

- **Trip(여행):** `trips`에 저장되는 여행 메타 정보(도시/기간/예산/테마 등)
- **Itinerary(일정):** `itinerary_items`를 중심으로 “일(day) 단위” 일정 구조
- **Place Event(장소 이벤트):** `itinerary_item_places`의 1행(방문지 + 시간/비용)
- **Transport Event(이동 이벤트):** `itinerary_item_transports`의 1행(이동수단 + 소요시간)
- **event_order:** 하루 일정 내 이벤트 순서를 나타내는 정수 값


# 채팅 도메인

# 배경 (Background)

- **프로젝트 목표 (Objective):**
    
    유저가 일정 결과를 보면서 “왜 이렇게 나왔는지/어떻게 바꿀지”를 자연어로 요청할 수 있도록 **AI 대화 UI**를 제공하고, 서비스 내 핵심 기능(일정 생성/재생성)과 연결되는 **컨텍스트 기반 상담 경험**을 만든다.
    
- **핵심 결과 (Key Result):**
    - **KR1:** 메시지 전송 → AI 응답 수신까지 평균 X초 이내
    - **KR2:** 채팅을 통해 일정 재생성(또는 일정 수정 방향 확정)으로 이어지는 전환율 X%
    - **KR3:** 메시지 중복 저장/순서 꼬임 이슈 0건(멱등성/정렬 정책으로 방지)
- **문제 정의 (Problem):**
    - AI 응답은 네트워크/모델 상태에 따라 실패할 수 있고, 실패 UX를 설계하지 않으면 서비스 신뢰가 떨어진다.
    - 모바일/불안정 네트워크 환경에서 메시지 “중복 전송”이 빈번하여 **멱등성 처리**가 없으면 로그가 오염된다.
    - v1은 그룹채팅이 아니지만, 나중에 확장할 가능성이 높아 **룸/참여자 모델링**을 해두는 것이 유리하다.
- **가설 (Hypothesis):**
    
    “멱등성 있는 메시지 전송 + 안정적인 메시지 조회(커서 기반) + AI 실패 시나리오 대응”을 설계하면, AI 채팅 경험이 안정되고 일정생성과 자연스럽게 연결되어 제품 핵심 가치가 강화된다.
    
- **관련 자료:**
    - ERD: https://www.erdcloud.com/d/NYSvZB9ddrYWwsXyB
    - API 명세: https://docs.google.com/spreadsheets/d/1piMuSnazdPRsG4V_kLcYimDGz1uQqhjpvcoxWEU_TlE/edit?gid=1878554884#gid=1878554884

---

# 목표가 아닌 것 (Non-goals) (Optional)

- **그룹채팅(유저↔유저):** v1 제외 (v2에서 확장)
- **실시간 WebSocket 기반 채팅(typing, read receipt 등):** v1에서는 HTTP 조회/전송으로 단순화
- **파일/이미지 전송:** v1 제외
- **AI 멀티모달(이미지 입력/분석):** v1 제외

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **1. 데이터베이스 스키마 (ERD)**

- **주요 테이블:**
    - **채팅방 (`chat_rooms`)**
        - 어떤 컨텍스트에 속한 대화방인지(그룹/여행 등) 식별
    - **채팅방 참여자 (`chat_participants`)**
        - v1에서는  유저 1명만 참여지만, **향후 그룹채팅 확장** 대비해서 유지하는 편이 설계 근거로 좋음
    - **채팅 메시지 (`chat_messages`)**
        - 실제 대화 메시지 저장
    - **AI 챗봇 메시지 (`ai_chatbot_messages`)**
        - AI 응답만 별도 테이블로 분리(`ai_chatbot_messages`)하고 `chat_messages`와 연결

### 관계

- `groups (1) - (1) chat_rooms`
- `chat_rooms (1) - (N) chat_participants`
- `chat_rooms (1) - (N) chat_messages`
- `chat_messages (1) - (0..1) ai_chatbot_messages`

---

## **2. API 명세 (API Specifications)**

### 메시지 전송

- **API 명세:**
    - `POST /groups/{groupId}/chat/messages`
    - api문서 링크:
- **권한 :**
    - 로그인 사용자
    - `groupId`의 멤버만 가능(그룹 멤버십 검증)
- **구현 상세 :**
    - **요청 (Request Body) 예시**
        
        ```json
        {
          "clientMessageId": "7c4b0f5a-4f4b-4f7a-9e0a-2d3c9c8a1c11",
          "content": "이번 여행 2일차 동선 좀 더 느리게 바꿔줘",
          "context": {
            "tripId": 12,
            "dayIndex": 2
          }
        }
        
        ```
        
        - `clientMessageId`: **중복 전송 방지(멱등성)** 용으로 강력 추천
        - `context`: v1에서 “일정생성 도메인과 연결”하려면 최소한의 컨텍스트만 받는 형태가 좋음(선택)
    - **처리 로직(권장 플로우):**
        1. `groupId` 유효성 검증 + 그룹 멤버십/권한 검증
        2. (없으면 생성) `groupId`에 해당하는 `chat_room` 조회/생성
        3. `clientMessageId`로 중복 요청 여부 확인
        4. **유저 메시지 저장** (`chat_messages`, role=`USER`)
        5. AI 입력 구성
            - 최근 N개 메시지 히스토리 + (선택) trip/day 컨텍스트(일정 데이터 일부) 로 프롬프트 구성
        6. **AI 호출(외부 I/O)**
            - 타임아웃/재시도 정책 적용 권장
            - 실패 시: “AI 응답 실패 메시지”를 저장할지(운영 추적) vs 저장 없이 에러 응답할지 정책 선택
        7. **AI 메시지 저장**
        8. 응답 반환(유저 메시지 + AI 메시지)
    - **응답 예시 (message: "success" 스타일)**
        
        ```json
        {
          "message": "success",
          "data": {
            "roomId": 3,
            "userMessage": {
              "messageId": 991,
              "role": "USER",
              "content": "이번 여행 2일차 동선 좀 더 느리게 바꿔줘",
              "createdAt": "2026-01-18T10:12:00Z"
            },
            "assistantMessage": {
              "messageId": 992,
              "role": "ASSISTANT",
              "content": "좋아. 2일차를 느슨하게 구성하려면 방문 장소 수를 줄이고 이동 시간을 넉넉히 잡는 게 좋아. 우선…",
              "createdAt": "2026-01-18T10:12:03Z"
            }
          }
        }
        
        ```
        
- **문서화/Best Practice 포인트(회고용):**
    - `clientMessageId` 기반 멱등성으로 **중복 메시지 방지** 근거
    - AI 호출(외부 I/O)과 DB 저장(원자성)을 분리해 **장애 격리**를 했다는 근거
    - “일정 컨텍스트(trip/day)를 프롬프트에 어떻게 주입하는지”를 간단히 문서로 남기면 질의응답에서 강함
- **선택지/트레이드오프(핵심):**
    - AI 실패 처리
        - A) 메시지 저장 없이 에러: 깔끔 / 대화 로그에 빈 구멍
        - B) 실패 메시지 저장: UX/로그 좋음 / 대화 품질 혼재 가능
    - 메시지 테이블 구조
        - A) `chat_messages` 통합(role로 구분): 가장 단순 / 추천
        - B) AI 메타를 별도 테이블로 분리: 운영·분석 강점 / 스키마 복잡

---

### 메시지 조회

- **API 명세:**
    - `GET /groups/{groupId}/chat/messages`
    - api문서 링크:
- **권한 :**
    - 로그인 사용자
- **쿼리 파라미터(권장)**
    - `cursor` (또는 `beforeMessageId`) : 커서 기반 페이지네이션
    - `size` : 기본 20~50
    - 예) `/groups/{groupId}/chat/messages?beforeMessageId=992&size=30`
- **구현 상세 :**
    - **요청 (Request Body):** 없음
    - **처리 로직:**
        1. `groupId` 유효성 + 멤버십 검증
        2. `groupId`에 매핑된 `chat_room` 조회(없으면 빈 리스트 반환)
        3. 커서 기반으로 `chat_messages` 조회
            - `room_id = ? AND id < beforeMessageId`
            - `ORDER BY id DESC LIMIT size`
        4. 응답 조립(정렬은 프론트 친화적으로 ASC로 재정렬해서 반환해도 좋음)
- **응답 예시**
    
    ```json
    {
      "message": "success",
      "data": {
        "roomId": 3,
        "messages": [
          { "messageId": 981, "role": "USER", "content": "도쿄 3일차 추천해줘", "createdAt": "..." },
          { "messageId": 982, "role": "ASSISTANT", "content": "좋아, 3일차는…", "createdAt": "..." }
        ],
        "page": {
          "size": 30,
          "nextBeforeMessageId": 981
        }
      }
    }
    
    ```
    

---

# 이외 고려사항들 (Other Considerations) (Optional)

- **성능:**
    - 메시지 조회는 커서 기반(`beforeMessageId`)으로 설계해 대화가 길어져도 성능 유지
    - `(room_id, id)` 인덱스 기반으로 안정적인 pagination
- **안정성(외부 I/O):**
    - AI 호출 실패 시 재시도 정책/타임아웃/응답 제한(최대 토큰 등) 필요
    - “유저 메시지는 저장됐지만 AI가 실패”할 수 있는 구조를 정상 시나리오로 정의
- **데이터 정합성/멱등성:**
    - `clientMessageId`로 중복 저장 방지(네트워크 재시도 대응)
    - 메시지 정렬 기준을 `id` 또는 `created_at`로 명확히 정의
- **보안/개인정보:**
    - 채팅 로그는 민감할 수 있으므로 보관 기간/마스킹/접근 통제 정책 필요
    - 프롬프트/응답 원문 저장 시 개인정보 처리 기준 정리

---

# 함께 논의하고 싶은 내용 (Open Questions) (Optional)

- **AI 실패 UX 정책**
    - 실패 시 “저장된 유저 메시지”를 어떻게 보여줄지
    - 실패 메시지를 ASSISTANT role로 저장할지, 단순 에러로 처리할지
- **채팅방 스코프**
    - 그룹당 1개 룸으로 고정할지, trip별로 룸을 분리할지(컨텍스트 품질 vs 관리 복잡도)
- **로그 저장 수준**
    - AI 메타데이터(모델/토큰/지연시간)까지 저장할지(운영/회고 유리 vs 테이블/용량 증가)

---

# 용어 정의 (Glossary) (Optional)

- **Chat Room(채팅방):** 특정 컨텍스트(그룹/여행)에 귀속된 대화 단위
- **Participant(참여자):** 채팅방에 참여하는 주체(현재 v1은 유저 1명 중심)
- **Message Role:**
    - `USER`: 유저 발화
    - `ASSISTANT`: AI 응답
    - `SYSTEM`: 시스템 안내/정책 메시지(선택)
- **Idempotency(멱등성):** 동일 요청이 여러 번 와도 결과(저장)가 1번만 발생하도록 보장하는 성질 (`clientMessageId` 활용)

---