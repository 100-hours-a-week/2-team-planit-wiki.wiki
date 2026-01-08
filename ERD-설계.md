ERD 설계 링크 : https://www.erdcloud.com/d/NYSvZB9ddrYWwsXyB
---
# 테이블 정의서 Database Table Definition

본 문서는 ERD에 포함된 **테이블**에 대해  
각 테이블이 **우리 서비스 흐름에서 왜 필요했는지**를 중심으로 정리한 문서입니다.

여행 생성 → 일정 결과 → 채팅 → 커뮤니티 공유 → 알림  
이라는 실제 사용자 시나리오를 기준으로 설계 의도를 설명합니다.

---

## 1. users 테이블 정의

### 테이블 설명
`users` 테이블은 서비스에 가입한 사용자의 기본 정보를 저장하는 테이블이다.  
모든 기능(여행 생성, 그룹 참여, 게시글 작성, 채팅, 알림)의 기준 주체가 되는 핵심 엔티티이다.

---

### 컬럼 목록

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| user_id | BIGINT | NOT NULL | PK | 사용자를 식별하는 기본 키 |
| nickname | VARCHAR(20) | NOT NULL |  | 사용자에게 노출되는 닉네임 |
| is_deleted | TINYINT(1) | NOT NULL |  | 탈퇴 여부 판단을 위한 상태 값 |
| preferences | JSON | NULL |  | 사용자 개인 추천/설정 정보 |
| created_at | DATETIME | NOT NULL |  | 사용자 계정 생성 시각 |
| updated_at | DATETIME | NOT NULL |  | 사용자 정보 마지막 수정 시각 |

---

### 관계 설계 이유
- 사용자는 게시글, 댓글, 그룹 멤버, 채팅 메시지 등 다수의 엔티티와 관계를 맺으므로 단일 기준 테이블로 관리한다.

---

### 제약 및 컬럼 설계 이유
- `user_id`는 모든 사용자 관련 관계의 기준이 되므로 BIGINT PK로 설정한다.
- `nickname`은 서비스 내에서 사용자를 식별하는 주요 수단이므로 NOT NULL로 설정한다.
- `is_deleted` 컬럼을 통해 실제 데이터 삭제 대신 탈퇴 상태를 구분하는 Soft Delete 방식을 사용한다.
- `preferences`는 사용자별 설정 구조가 유동적이므로 JSON 타입을 사용해 유연하게 관리한다.

---

### 기능적 역할
- 로그인 및 인증 이후 사용자 식별 기준
- 게시글/댓글/채팅/알림의 작성자 및 수신자 정보 제공
- 마이페이지 및 개인화 기능의 기준 데이터

---

### 인덱스 설계

| 인덱스명 | 컬럼 | 유형 | 설계 이유 |
|--------|------|------|----------|
| PK_users | user_id | PK | 사용자 식별을 위한 기본 키 |
| UK_users_nickname | nickname | UNIQUE | 닉네임 중복 방지 및 사용자 검색 성능 향상 |
| idx_users_created_at | created_at | INDEX | 가입 시점 기준 정렬 및 관리용 조회 |

---

## 2. groups 테이블 정의

### 테이블 설명
`groups` 테이블은 같이 가기 여행을 위한 그룹 정보를 저장하는 테이블이다.  
여행 생성, 일정 공유, 채팅의 기준 단위로 사용된다.

---

### 컬럼 목록

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | INT | NOT NULL | PK | 그룹을 식별하는 기본 키 |
| user_id | INT | NOT NULL | FK(users.user_id) | 그룹장 사용자 ID |
| invite_code | VARCHAR(20) | NOT NULL |  | 그룹 초대 코드 |

---

### 관계 설계 이유
- 그룹은 반드시 한 명의 그룹장을 기준으로 생성되므로 `user_id`를 통해 그룹장과 직접 연결한다.
- 그룹 참여 흐름에서 초대 코드 기반 입장이 핵심 기능이기 때문에 `invite_code`를 그룹 자체 속성으로 관리한다.

---

### 제약 및 컬럼 설계 이유
- `id`는 그룹의 식별 기준이 되므로 PK로 설정한다.
- `user_id`는 그룹장 권한 판단 및 여행 생성 권한 체크에 사용되므로 NOT NULL FK로 설정한다.
- `invite_code`는 그룹 참여 시 사용되는 값으로, 그룹 생성 시 반드시 존재해야 하므로 NOT NULL로 설정한다.
- 초대 코드는 문자열 비교가 빈번하므로 고정 길이가 아닌 VARCHAR 타입을 사용한다.

---

### 기능적 역할
- 같이 가기 여행의 논리적 단위 제공
- 여행 정보 입력 및 일정 결과 생성의 기준
- 그룹 채팅 및 그룹원 관리의 상위 컨텍스트

---

### 인덱스 목록

| 인덱스명 | 컬럼 | 유형 | 설계 이유 |
|--------|------|------|----------|
| PK_groups | group_id | PK | 그룹을 식별하는 기본 키 |
| idx_groups_user_id | user_id | INDEX | 그룹장 기준 그룹 조회 |
| UK_groups_invite_code | invite_code | UNIQUE | 초대 코드 기반 그룹 조회 및 중복 방지 |

---

## 3. group_members 테이블 정의

### 테이블 설명
`group_members` 테이블은 사용자와 그룹 간의 소속 관계를 저장하는 테이블이다.  
같이 가기 여행에서 그룹 참여 여부를 판단하는 기준 테이블로 사용된다.

---

### 컬럼 목록

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | BIGINT | NOT NULL | PK | 그룹원 식별자 |
| user_id | BIGINT | NOT NULL | FK(users.user_id) | 사용자 ID |
| group_id | INT | NOT NULL | FK(groups.id) | 그룹 ID |

---

### 관계 설계 이유
- 사용자와 그룹은 1:N 관계이므로 이를 해소하기 위해 중간 테이블을 둔다.
- 그룹에 속한 사용자만 여행 일정 조회, 채팅 참여가 가능하므로 명확한 소속 정보가 필요하다.
- 그룹장은 `groups.user_id`로 관리하고, 본 테이블에서는 순수한 소속 관계만 표현한다.

---

### 제약 및 컬럼 설계 이유
- `id`는 그룹원 단위를 식별하기 위한 PK로 사용한다.
- `user_id`, `group_id`는 각각 사용자와 그룹을 참조하는 FK로 설정하여 데이터 무결성을 보장한다.
- 한 사용자가 동일 그룹에 중복으로 참여하는 것을 방지하기 위해  
  `(user_id, group_id)` 조합을 논리적으로 유일한 관계로 사용한다.

---

### 기능적 역할
- 그룹 참여 여부 판단
- 그룹 기반 여행 정보 입력 권한 판단
- 채팅방 참여자 및 일정 결과 접근 제어 기준

---

### 인덱스 목록

| 인덱스명 | 컬럼 | 유형 | 설계 이유 |
|--------|------|------|----------|
| PK_group_members | id | PK | 그룹원 레코드 식별을 위한 기본 키 |
| UK_group_members_user_group | (user_id, group_id) | UNIQUE | 동일 사용자의 동일 그룹 중복 가입 방지 |
| idx_group_members_group_id | group_id | INDEX | 그룹별 참여 사용자 목록 조회 |
| idx_group_members_user_id | user_id | INDEX | 사용자가 참여 중인 그룹 목록 조회 |

---

## 4. trips 테이블 정의

### 테이블 설명
`trips` 테이블은 하나의 여행(일정 단위)을 표현하는 핵심 테이블이다.  
여행은 반드시 하나의 그룹(`groups`)에 속하며, 여행 기간, 도시, 예산, 테마, 여행 성향(페르소나) 등  
AI 일정 생성 및 추천 로직에 필요한 모든 입력 정보를 저장한다.

특히 `travel_city` 컬럼은 **추천 탭 로직**에서 활용되며,  
사용자가 가장 최근에 좋아요를 누른 게시글의 지역을 기준으로  
동일 지역의 여행/게시글을 필터링하는 데 사용된다.

---

### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약 조건 | PK / FK | 설명 |
|------|-----------|----------|--------|------|
| id | BIGINT | NOT NULL | PK | 여행을 식별하는 기본 키 |
| group_id | INT | NOT NULL | FK | 여행이 속한 그룹 ID |
| title | VARCHAR(15) | NOT NULL |  | 여행 제목 |
| arrival_date | DATE | NULL |  | 항공편 도착 날짜 |
| departure_date | DATE | NULL |  | 항공편 출발 날짜 |
| arrival_time | TIME | NULL |  | 항공편 도착 시간 |
| departure_time | TIME | NULL |  | 항공편 출발 시간 |
| travel_city | VARCHAR(50) | NULL |  | 여행 도시 (추천 로직 기준 지역) |
| members_number | INT | NULL |  | 여행 인원 수 |
| total_budget | INT | NULL |  | 여행 총 예산 |
| travel_theme | VARCHAR(10) | NULL |  | 여행 테마 |
| wanted_place | TEXT | NULL |  | 희망 방문 장소 |
| persona | VARCHAR(100) | NULL |  | 여행 성향 (페르소나) |

---

### 키 관계 (PK / FK)
- **PK**
  - `id`

- **FK**
  - `group_id` → `groups.group_id`
    - 하나의 여행은 반드시 하나의 그룹에 소속됨
    - 그룹 삭제 시 여행도 함께 관리 대상이 됨

---

### 기능적 역할
- 여행 일정 생성의 **기본 단위**
- AI 일정 생성 시 입력값 저장
- 일정 공유 게시글의 원본 데이터
- 채팅방 생성 및 일정 결과 화면의 기준 데이터
- **추천 탭에서 지역 기반 필터링의 기준 테이블**

---

### 데이터 타입 선택 근거
- `VARCHAR(15)` (title)  
  → UI 상 여행 제목 길이를 제한하여 과도한 입력 방지
- `INT` (total_budget)  
  → 예산은 정수 단위로 관리 (v3 기준 소수점 미사용)
- `VARCHAR(50)` (travel_city)  
  → 도시명은 문자열 비교 및 필터링이 빈번하여 인덱싱에 유리
- `TEXT` (wanted_place)  
  → 희망 장소는 자유 입력이며 길이 제한이 어려움

---

### 설계 근거 및 향후 확장성
- 여행과 그룹 관계를 **1:1 구조**로 설계하여  
  하나의 그룹에서 하나의 여행 생성이 가능하도록 함
- `travel_city`를 여행 테이블에 직접 포함시켜  
  게시글 → 여행 → 도시로의 조인 비용을 줄이고  
  추천 탭 조회 성능을 단순화함
- 현재는 단일 도시 기준이지만,  
  향후 다도시 여행이 필요할 경우 별도 여행-도시 매핑 테이블로 분리 가능

---

### 인덱스 목록

| 인덱스명 | 컬럼 | 유형 | 설계 이유 |
|--------|------|------|----------|
| PK_trips | id | PK | 여행을 식별하는 기본 키 |
| idx_trips_group_id | group_id | INDEX | 그룹별 여행 조회 |
| idx_trips_travel_city | travel_city | INDEX | 여행 도시 기준 조회 |
| idx_trips_travel_theme | travel_theme | INDEX | 여행 테마 기준 조회 |

---

## 5. itinerary_items 테이블 정의

### 테이블 설명
`itinerary_items` 테이블은 하나의 여행(trip) 안에서 **일자별(N일차) 일정 단위**를 관리하기 위한 테이블이다.  
여행 전체를 한 번에 관리하지 않고, **여행 → 일자 → 일정 항목** 구조로 분리함으로써  
일정 조회, 수정, 공유 시 UI/기능 단위와 데이터 구조를 일치시키는 것을 목표로 한다.

---

### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약조건 | PK/FK | 설명 |
|------|-----------|--------|------|------|
| id | BIGINT | NOT NULL | PK | 일정 항목을 식별하기 위한 기본 키 |
| travel_id | BIGINT | NOT NULL | FK → trips.id | 해당 일정이 속한 여행 |
| day_index | INT | NOT NULL |  | 여행 내 몇 번째 날(N일차)인지 나타내는 값 |
| place_item_id | BIGINT | NULL | FK (논리적) | 해당 일정에 연결된 장소 항목 |

---

### PK / FK 관계 설명
- `id`  
  - 각 일정 항목을 고유하게 식별하기 위한 단일 PK
- `travel_id`  
  - 일정은 반드시 하나의 여행에 속하므로 `trips` 테이블과 **1:N 관계**
- `place_item_id`  
  - 일정에 장소가 연결되는 경우에만 참조되도록 NULL 허용

---

### 컬럼 설계 이유

- **travel_id (NOT NULL)**  
  일정은 여행 없이 존재할 수 없으므로 필수 값으로 설정하였다.

- **day_index (NOT NULL)**  
  날짜를 실제 날짜(Date)로 저장하지 않고 **N일차 개념**으로 관리하여  
  여행 시작일 변경 시에도 일정 구조가 영향을 받지 않도록 설계하였다.

- **place_item_id (NULL 허용)**  
  일정 생성 시 장소가 아직 정해지지 않은 경우를 허용하기 위해 NULL 가능하도록 설정하였다.

---

### 기능적 역할
- 여행 일정 화면에서 **N일차별 일정 묶음 조회**
- 일정 공유 게시글에서 여행 일정 구조 그대로 활용
- 일정 수정 시 특정 일자만 부분 수정 가능
- 채팅/AI 일정 조정 기능에서 최소 단위 데이터로 사용

---

### 설계 근거 요약
- 여행(trips)과 일정(itinerary_items)을 분리하여 **정규화**
- 일정의 최소 단위를 “여행의 N일차”로 정의하여 UI 구조와 데이터 구조를 일치
- 날짜 기반이 아닌 인덱스 기반(day_index) 설계로 일정 유연성 확보
- 장소는 일정의 하위 개념이므로 직접 포함하지 않고 참조 형태로 유지

---

### 정리
`itinerary_items`는  
> “여행을 구성하는 가장 작은 일정 단위”  

를 표현하는 테이블이며,  
여행 결과 화면, 일정 공유, 채팅 기반 일정 수정 등 **핵심 기능의 기준 데이터 구조**로 사용된다.

---

### 인덱스 목록

| 인덱스명 | 컬럼 | 유형 | 설계 이유 |
|--------|------|------|----------|
| PK_itinerary_items | id | PK | 일정 항목을 식별하는 기본 키 |
| idx_itinerary_items_travel_id | travel_id | INDEX | 여행별 일정 항목 조회 |
| idx_itinerary_items_travel_day | (travel_id, day_index) | INDEX | 여행 내 일차별 일정 조회 |

---

## 6. places 테이블 정의

### 테이블 설명
`places` 테이블은 여행 일정, 장소 추천 게시글, 일정 공유 게시글 등에서 사용되는 **장소의 기본 정보**를 관리하는 테이블이다.  
장소명, 주소, 도시 정보를 기준으로 게시글 및 추천 탭에서 지역 기반 필터링을 수행하기 위해 사용된다.

특히 `city` 컬럼은 **추천 탭 로직**에서 최근 사용자가 좋아요를 남긴 게시글의 지역을 추적하고,  
해당 지역의 게시글을 기간 조건과 함께 필터링하기 위한 핵심 기준 컬럼이다.

---

### 컬럼 목록

| 컬럼명 | 데이터 타입 | NULL 허용 | PK / FK | 설명 |
|------|------------|----------|--------|------|
| place_id | BIGINT | NOT NULL | PK | 장소를 식별하는 기본 키 |
| name | VARCHAR(255) | NOT NULL |  | 장소 이름 |
| address | VARCHAR(255) | NULL |  | 장소 상세 주소 |
| city | VARCHAR(100) | NULL |  | 장소가 속한 도시 |
| google_map_url | VARCHAR(500) | NULL |  | 구글 지도 URL |

---

### PK / FK 구조
- **PK**
  - `place_id`
- **FK**
  - 없음 (장소는 독립 엔티티로 관리)

---

### 기능적 역할
- 장소 추천 게시글에서 참조되는 장소 정보 제공
- 여행 일정 내 방문 장소 정보 관리
- 게시글 좋아요 기반 추천 탭 로직에서 **지역(city) 단위 필터링 기준**으로 사용
- 외부 지도 서비스(구글 지도)와의 연결 정보 제공

---

### 설계 근거 및 확장성

#### 장소 엔티티 분리 이유
- 장소 정보는 게시글, 일정, 추천 로직 등 여러 도메인에서 공통으로 사용됨
- 중복 데이터 생성을 방지하고, 장소 단위로 일관된 정보 관리가 가능하도록 독립 테이블로 분리

#### city 컬럼을 places에 둔 이유
- 추천 탭 로직에서 "최근 좋아요한 게시글의 지역"을 기준으로 빠른 필터링 필요
- 게시글 → 장소 → 도시 구조보다, 장소 테이블에 도시 정보를 직접 두어 조회 성능 및 로직 단순화
- 도시 기준 집계 및 필터 쿼리 작성이 용이

#### VARCHAR 타입 선택 이유
- 장소명, 주소, URL은 길이 가변 문자열로 관리
- URL은 길이가 길 수 있어 `VARCHAR(500)`으로 설정

#### 향후 확장 가능성
- 위도/경도(`latitude`, `longitude`) 컬럼 추가 시 지도 기반 거리 계산 가능
- 장소 카테고리(식당, 관광지 등) 컬럼 추가 가능
- 외부 장소 API 연동 시 `external_place_id` 컬럼 확장 가능

---

### 인덱스 목록

| 인덱스명 | 컬럼 | 유형 | 설계 이유 |
|--------|------|------|----------|
| PK_places | place_id | PK | 장소를 식별하는 기본 키 |
| idx_places_name | name | INDEX | 장소 이름 기준 검색 |
| idx_places_city | city | INDEX | 도시 기준 장소 조회 |

---

## 7. posts 테이블 정의

### 테이블 개요

`posts` 테이블은 커뮤니티 게시글 정보를 저장하는 핵심 테이블이다.  
자유 게시판, 일정 공유, 장소 추천 게시글을 하나의 테이블에서 관리하며,  
`board_type` 컬럼을 통해 게시글 유형을 구분한다.

게시글은 반드시 작성자(`users`)에 소속되며,  
댓글, 좋아요, 첨부 데이터 등 다른 게시글 관련 테이블의 기준이 된다.

---

### 컬럼 정의

| 컬럼명 | 데이터 타입 | NOT NULL | PK / FK | 설명 |
|------|-----------|----------|--------|------|
| post_id | BIGINT | Y | PK | 게시글을 식별하는 기본 키 |
| user_id | BIGINT | Y | FK → users.user_id | 게시글 작성자 사용자 ID |
| board_type | ENUM('FREE', 'PLAN_SHARE', 'PLACE_RECOMMEND') | Y |  | 게시글 유형 구분 값 |
| title | VARCHAR(100) | Y |  | 게시글 제목 |
| content | TEXT | Y |  | 게시글 본문 내용 |
| author | VARCHAR(50) | Y |  | 게시글 작성자 표시용 이름 |
| created_at | DATETIME | Y |  | 게시글 생성 시각 |
| updated_at | DATETIME | Y |  | 게시글 마지막 수정 시각 |
| deleted_at | DATETIME | N |  | 게시글 소프트 삭제 시각 |

---

### PK / FK 관계

- **PK**
  - `post_id`

- **FK**
  - `user_id` → `users.user_id`
    - 게시글은 반드시 한 명의 사용자에 의해 작성됨

---

### 컬럼 타입 선택 이유

- `BIGINT (post_id, user_id)`
  - 게시글 및 사용자 데이터 증가를 고려하여 충분한 범위 확보

- `ENUM(board_type)`
  - 게시판 유형이 명확히 고정되어 있으며
  - 잘못된 문자열 입력을 방지하기 위해 ENUM 사용

- `VARCHAR(100) (title)`
  - 게시글 제목은 길이 제한이 명확하고 검색 대상이 될 수 있음

- `TEXT (content)`
  - 게시글 본문은 길이 제한이 없으므로 TEXT 타입 사용

- `DATETIME`
  - 생성 / 수정 / 삭제 시점을 명확히 기록하기 위함

- `deleted_at`
  - 물리 삭제 대신 **소프트 삭제**를 적용하여
    - 데이터 복구
    - 관리자 감사
    - 통계 분석 가능하도록 설계

---

### 기능적 역할

- 커뮤니티 게시글의 **기본 엔티티**
- 게시글 목록 조회 / 상세 조회 / 작성 / 수정 / 삭제의 기준 테이블
- 게시글 유형(`board_type`)에 따라
  - 자유 게시판
  - 일정 공유
  - 장소 추천 게시글을 하나의 구조로 관리

---

### 설계 근거 및 향후 확장성

- 게시판 유형을 테이블 분리하지 않고 `board_type`으로 관리한 이유는  
  **게시글 공통 구조가 동일**하고,
  목록 조회 / 상세 조회 / 정렬 / 검색 로직을 단순화하기 위함이다.

- `deleted_at`을 통한 소프트 삭제 구조는
  - 실수 삭제 복구
  - 신고/관리자 기능
  - 게시글 통계 집계에 유리하다.

- 현재는 게시글 유형별 추가 정보가 없지만,
  향후 필요 시
  - `plan_share_posts`
  - `place_recommend_posts`
  와 같은 **서브 테이블을 추가하는 방식으로 확장 가능**한 구조이다.

- 댓글(`comments`), 좋아요(`post_likes`) 등은
  `post_id`를 기준으로 연결되며,
  게시글 중심의 도메인 모델을 유지한다.

---

### 한 줄 요약

> `posts` 테이블은 모든 커뮤니티 게시글을 통합 관리하는 중심 테이블로,  
> 게시글 유형은 컬럼으로 구분하고, 사용자·댓글·좋아요 등 모든 게시글 기능의 기준이 된다.

---

### 인덱스 목록

| 인덱스명 | 컬럼 | 유형 | 설계 이유 |
|--------|------|------|----------|
| PK_posts | post_id | PK | 게시글을 식별하는 기본 키 |
| idx_posts_user_id | user_id | INDEX | 사용자 작성 게시글 조회 |
| idx_posts_board_type_created | (board_type, created_at) | INDEX | 게시판 유형별 최신 게시글 조회 |
| idx_posts_deleted_at | deleted_at | INDEX | 삭제되지 않은 게시글 필터링 |


---

## 8. comments 테이블 정의

### 테이블 설명
`comments` 테이블은 **게시물(posts)에 작성된 댓글 정보를 저장**하기 위한 테이블이다.  
각 댓글은 반드시 하나의 게시물과 하나의 작성자(사용자)에 종속되며,  
댓글 삭제 시 실제 데이터는 유지하고 `deleted_at`을 활용한 **소프트 삭제 방식**을 사용한다.

게시물 상세 조회 화면에서 댓글 목록을 제공하고,  
사용자 활동(작성 내역, 알림 등)의 기준 데이터로 활용된다.

---

### 컬럼 정의

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|------|------|---------|------|------|
| comment_id | BIGINT | NOT NULL | PK | 댓글을 식별하는 기본 키 |
| post_id | BIGINT | NOT NULL | FK → posts.post_id | 댓글이 속한 게시물 ID |
| author_id | BIGINT | NOT NULL | FK → users.user_id | 댓글 작성자 ID |
| content | TEXT | NOT NULL | - | 댓글 본문 내용 |
| created_at | DATETIME | NOT NULL | - | 댓글 생성 시각 |
| deleted_at | DATETIME | NULL | - | 댓글 소프트 삭제 시각 |

---

### 키 및 관계 설명
- **PK**
  - `comment_id`
- **FK**
  - `post_id` → `posts.post_id`
  - `author_id` → `users.user_id`

→ 하나의 게시물은 여러 개의 댓글을 가질 수 있으며  
→ 하나의 사용자는 여러 개의 댓글을 작성할 수 있다.

---

### 기능적 역할
- 게시물 상세 화면의 댓글 목록 제공
- 사용자 활동 이력(댓글 작성 내역) 관리
- 알림 기능(댓글 알림)에서 기준 데이터로 활용
- 소프트 삭제를 통한 데이터 무결성 유지

---

### 설계 근거 및 판단 이유

- **댓글을 별도 테이블로 분리**
  - 게시물과 1:N 관계로 명확히 분리하여 조회 및 관리 용이
- **TEXT 타입 사용**
  - 댓글 길이에 대한 제약을 최소화하고 다양한 입력 허용
- **소프트 삭제(`deleted_at`)**
  - 실제 삭제 대신 상태 기반 관리로
    - 관리자 복구 가능
    - 사용자 신고/감사 로그 유지 가능
- **작성자 ID(author_id)를 명시적 FK로 분리**
  - 게시물 작성자와 댓글 작성자가 다를 수 있는 구조를 명확히 표현

---

### 확장 고려 (설계 여지)
> v3에서는 단일 댓글 구조로 사용

- 대댓글(댓글의 댓글)이 필요해질 경우
  - `parent_comment_id` 컬럼 추가로 계층 구조 확장 가능
- 좋아요/신고 기능 추가 시
  - `comment_likes`, `comment_reports` 테이블로 분리 가능
- 댓글 수정 기능 고도화 시
  - 수정 이력 테이블 추가 가능

---

### 인덱스 목록

| 인덱스명 | 컬럼 | 유형 | 설계 이유 |
|--------|------|------|----------|
| PK_comments | comment_id | PK | 댓글을 식별하는 기본 키 |
| idx_comments_post_id_created | (post_id, created_at) | INDEX | 게시글별 댓글 최신순 조회 |
| idx_comments_author_id | author_id | INDEX | 사용자 작성 댓글 조회 |
| idx_comments_deleted_at | deleted_at | INDEX | 삭제되지 않은 댓글 필터링 |


---

## 9. likes 테이블 정의

### 테이블 설명
`likes` 테이블은 **게시물에 대한 사용자 ‘좋아요’ 반응**을 저장하는 테이블이다.  
한 사용자는 하나의 게시물에 대해 최대 1번만 좋아요를 누를 수 있으며,  
게시물 상세 조회 시 좋아요 수 집계 및 사용자의 좋아요 여부 판단에 사용된다.

---

### 컬럼 목록

| 컬럼명 | 타입 | NOT NULL | PK | FK | 설명 |
|------|------|----------|----|----|------|
| like_id | BIGINT | O | PK |  | 좋아요 레코드를 식별하는 기본 키 |
| user_id | BIGINT | O |  | FK → users.user_id | 좋아요를 누른 사용자 ID |
| post_id | BIGINT | O |  | FK → posts.post_id | 좋아요 대상 게시물 ID |
| created_at | DATETIME | O |  |  | 좋아요가 생성된 시각 |

---

### 제약 조건
- `(user_id, post_id)` 조합은 **UNIQUE**  
  → 한 사용자가 동일 게시물에 중복 좋아요를 누르는 것을 방지
- `user_id`는 `users.user_id`를 참조하는 외래 키
- `post_id`는 `posts.post_id`를 참조하는 외래 키

---

### 기능적 역할
- 게시물 좋아요 / 좋아요 취소 기능 구현
- 게시물 상세 조회 시 좋아요 수 계산
- 사용자가 특정 게시물을 좋아요 했는지 여부 판단
- 정렬 기준(좋아요 수 기준 인기 게시물 등)에 활용 가능

---

### 설계 근거
- 좋아요는 **게시물과 사용자 간 다대다 관계**이므로 별도의 중간 테이블로 분리
- 단순 카운트 컬럼(posts.like_count)을 두지 않고 이벤트성 데이터로 관리하여 데이터 정합성 유지
- 생성 시각(`created_at`)을 보관하여 “최근 인기 게시물” 등의 기준 확장 가능

---

### 데이터 타입 선택 근거
- `BIGINT`  
  → 사용자, 게시물 모두 대량 데이터 증가 가능성을 고려
- `DATETIME`  
  → 좋아요 생성 시각을 정확히 기록하여 시간 기반 분석 가능

---

### 향후 확장성
- 현재는 게시물 좋아요 전용이지만,
  추후 댓글 좋아요 등으로 확장 시 `target_type`, `target_id` 구조로 일반화 가능
- 소프트 삭제(`deleted_at`) 컬럼을 추가하여 좋아요 이력 보존 형태로 확장 가능

---

### 인덱스 설계 목록

| 인덱스명 | 컬럼 | 유형 | 설명 |
|---------|------|------|------|
| PK_likes | like_id | PK | 좋아요 레코드를 식별하는 기본 키 |
| UK_likes_user_post | (user_id, post_id) | UNIQUE | 동일 사용자의 게시물 중복 좋아요 방지 |
| IDX_likes_post | post_id | INDEX | 게시물별 좋아요 수 집계 및 조회 성능 향상 |
| IDX_likes_user | user_id | INDEX | 사용자가 누른 좋아요 목록 조회 성능 향상 |
| IDX_likes_created_at | created_at | INDEX | 좋아요 생성 시간 기준 정렬 및 최근 활동 조회 대비 |

---

## 10. auth_tokens 테이블 정의

### 테이블 설명
`auth_tokens` 테이블은 **사용자 인증을 위한 Refresh Token 정보를 관리**하는 테이블이다.  
JWT 기반 인증 구조에서 Access Token은 서버에 저장하지 않고,  
**Refresh Token만 DB에 저장하여 재발급 및 강제 만료(로그아웃) 처리를 담당**한다.

하나의 사용자는 여러 개의 Refresh Token을 가질 수 있으며  
(예: 다중 디바이스 로그인), 각 토큰은 개별적으로 만료 및 폐기될 수 있다.

---

### 컬럼 정의

| 컬럼명 | 데이터 타입 | NULL | PK/FK | 설명 |
|------|-----------|------|------|------|
| token_id | BIGINT | NOT NULL | PK | 인증 토큰을 식별하기 위한 기본 키 |
| refresh_token | VARCHAR(255) | NOT NULL |  | 재발급에 사용되는 JWT Refresh Token 값 |
| expires_at | DATETIME | NOT NULL |  | Refresh Token 만료 시각 |
| is_revoked | BOOLEAN | NOT NULL |  | 토큰 폐기 여부 (로그아웃, 강제 만료 등) |
| created_at | DATETIME | NOT NULL |  | 토큰 발급 시각 |
| user_id | BIGINT | NOT NULL | FK | 토큰을 발급받은 사용자 ID |

---

### 관계 (FK)
- `auth_tokens.user_id` → `users.user_id`
  - 한 사용자는 여러 개의 인증 토큰을 가질 수 있음 (1:N)

---

### 데이터 타입 선택 근거
- **BIGINT (token_id, user_id)**  
  → 사용자 및 토큰 데이터 증가를 고려한 PK/FK 타입 통일
- **VARCHAR(255) (refresh_token)**  
  → JWT 문자열 길이를 충분히 수용하기 위한 가변 문자열
- **DATETIME (expires_at, created_at)**  
  → 토큰 만료 및 발급 시각을 명확히 관리하기 위함
- **BOOLEAN (is_revoked)**  
  → 토큰 상태를 즉시 판단하기 위한 플래그 값

---

### 설계 근거
- Refresh Token을 별도 테이블로 분리하여 **보안 및 세션 제어 책임을 명확히 분리**
- Access Token은 서버 저장 없이 사용하여 **DB 부하 최소화**
- `is_revoked` 컬럼을 통해
  - 로그아웃
  - 비밀번호 변경
  - 관리자 강제 로그아웃  
  등의 시나리오를 안전하게 처리 가능
- 사용자-토큰 관계를 1:N으로 설계하여 **다중 디바이스 로그인 구조를 자연스럽게 지원**

---

### 향후 확장성
- 동일 구조로 Access Token 이력 관리 테이블 추가 가능
- 디바이스 정보(User-Agent, IP 등)를 컬럼으로 확장 가능
- 보안 감사 목적의 토큰 사용 이력 테이블 분리 가능

---

### auth_tokens 테이블 인덱스 설계

| 인덱스명 | 컬럼 | 유형 | 설명 |
|--------|------|------|------|
| PK_auth_tokens | token_id | PRIMARY KEY | 인증 토큰 레코드를 식별하기 위한 기본 키 |
| IDX_auth_tokens_user_id | user_id | INDEX | 특정 사용자의 인증 토큰 목록 조회 및 토큰 무효화 처리 성능 향상 |
| UQ_auth_tokens_refresh_token | refresh_token | UNIQUE | Refresh Token 중복 발급 방지 및 토큰 검증 시 단건 조회 성능 보장 |
| IDX_auth_tokens_expires_at | expires_at | INDEX | 만료된 Refresh Token 정리 및 만료 여부 판단 쿼리 최적화 |
| IDX_auth_tokens_user_revoked | user_id, is_revoked | COMPOSITE INDEX | 사용자별 로그아웃/강제 만료된 토큰 조회 성능 향상 |

---

## 11. auth_credentials 테이블 정의

### 테이블 설명
`auth_credentials` 테이블은 **사용자의 인증 정보(로그인 정보)**를 저장하는 테이블이다.  
사용자 기본 정보(`users`)와 인증 정보를 분리하여 관리함으로써,  
비밀번호 변경·인증 정책 변경 시 사용자 도메인에 영향을 최소화하도록 설계되었다.

하나의 사용자는 하나의 인증 정보만을 가지며,  
현재 v3 기준에서는 **LOCAL 로그인 방식만 지원**한다.

---

### 컬럼 정의

| 컬럼명 | 데이터 타입 | 제약 조건 | PK / FK | 설명 |
|------|-----------|----------|--------|------|
| credential_id | BIGINT | NOT NULL | PK | 인증 정보 식별자 |
| user_id | BIGINT | NOT NULL | FK | 인증 정보를 소유한 사용자 ID |
| username | VARCHAR(30) | NOT NULL, UNIQUE |  | 로그인에 사용되는 사용자 아이디 |
| password_hash | VARCHAR(255) | NOT NULL |  | 암호화된 비밀번호 해시 값 |
| provider_type | ENUM('LOCAL') | NOT NULL |  | 인증 제공자 유형 |
| created_at | DATETIME | NOT NULL |  | 인증 정보 최초 생성 시각 |
| updated_at | DATETIME | NOT NULL |  | 인증 정보 수정 시각 |

---

### 키(Key) 정의

- **PK**
  - `credential_id`

- **FK**
  - `user_id` → `users.user_id`

---

### 기능적 역할

- 사용자 로그인 시 **인증 검증의 기준 데이터**로 사용
- 비밀번호 변경, 로그인 정책 관리 등 **보안 관련 책임을 전담**
- 사용자 정보(`users`)와 인증 정보의 **역할 분리(SRP)** 구현

---

### 데이터 타입 선택 근거

- `password_hash (VARCHAR(255))`
  - bcrypt, argon2 등 해시 알고리즘 결과 문자열 길이를 충분히 수용하기 위해 255 사용
  - **보안상 평문 비밀번호 저장 금지**

- `username (VARCHAR(30))`
  - 로그인 ID 용도로 충분한 길이
  - UNIQUE 제약을 통해 중복 로그인 방지

- `provider_type (ENUM)`
  - v3 기준에서는 `LOCAL`만 사용
  - 인증 방식 구분을 위한 최소한의 도메인 표현

- `DATETIME`
  - 인증 정보 생성/수정 이력 추적 목적
  - 감사(Audit) 및 보안 로그 연계에 활용 가능

---

### 설계 근거 및 향후 확장성

- **사용자(users)와 인증(auth_credentials) 분리**
  - 인증 정책 변경, 보안 강화 시 사용자 도메인에 영향 최소화
  - 비밀번호 변경은 `auth_credentials`만 수정

- **1:1 관계 유지**
  - v3 기준에서는 사용자당 단일 인증 정보만 허용
  - 불필요한 조인 및 복잡도 제거

- **확장 여지**
  - 향후 소셜 로그인 도입 시 `provider_type` ENUM 확장 가능
  - OAuth 인증 정보 저장용 테이블 추가 시에도 구조 변경 최소화 가능

---

### auth_credentials 테이블 인덱스 설계

| 인덱스명 | 컬럼 | 유형 | 설명 |
|--------|------|------|------|
| PK_auth_credentials | credential_id | PRIMARY KEY | 인증 정보 레코드를 식별하기 위한 기본 키 |
| UQ_auth_credentials_username | username | UNIQUE | 로그인 시 사용하는 사용자 아이디의 중복 방지 및 단건 조회 성능 보장 |
| IDX_auth_credentials_user_id | user_id | INDEX | 사용자 기준 인증 정보 조회 및 회원 탈퇴/비활성화 처리 성능 향상 |
| IDX_auth_credentials_provider | provider_type | INDEX | 인증 제공자 유형(LOCAL) 기준 조회 시 성능 최적화 |

---

## 12. posted_plans 테이블 정의

### 테이블 설명
`posted_plans` 테이블은 **게시물(posts)** 과 **여행(trips)** 을 연결하는 매핑 테이블이다.  
일정 공유 게시판에서 하나의 게시글이 특정 여행 일정(trip)을 참조할 수 있도록 하기 위해 사용된다.

- 하나의 게시글은 하나의 여행 일정만을 공유한다.
- 여행 데이터는 기존 `trips` 테이블을 그대로 재사용하며,  
  게시글용으로 별도의 일정 데이터를 중복 생성하지 않는다.
- 게시글 삭제 시 해당 게시글과 연결된 일정 매핑 정보도 함께 제거된다.

---

### 컬럼 목록

| 컬럼명 | 데이터 타입 | NULL 여부 | 키 | 설명 |
|------|-----------|----------|----|----|
| posted_plan_id | BIGINT | NOT NULL | PK | 게시물용 일정 매핑 식별자 |
| post_id | BIGINT | NOT NULL | FK | 게시글 ID (`posts.post_id` 참조) |
| trip_id | BIGINT | NOT NULL | FK | 여행 ID (`trips.id` 참조) |

---

### 키(FK / PK) 관계

- **PK**
  - `posted_plan_id`

- **FK**
  - `post_id` → `posts.post_id`
  - `trip_id` → `trips.id`

---

### 기능적 역할

- 일정 공유 게시판에서 **게시글 ↔ 여행 일정**을 연결하는 핵심 테이블
- 하나의 여행 일정이 여러 게시글에서 재사용되는 구조를 방지하고,  
  **게시글 단위로 명확한 일정 참조 관계**를 유지
- 게시글 상세 조회 시:
  - `posted_plans` → `trips` → `itinerary_items` 흐름으로 일정 전체 조회 가능

---

### 데이터 타입 선택 근거

- **BIGINT (ID 계열)**
  - 게시글, 여행, 일정 등 주요 도메인 데이터의 장기적 증가를 고려해 BIGINT 사용
- **별도 생성 시각 컬럼 미사용**
  - 일정 자체의 생성 시각은 `trips`에서 관리
  - 게시글과의 연결 정보는 단순 참조 역할만 수행하므로 중복 데이터 제거

---

### 설계 근거 및 향후 확장성

- 게시글과 여행 일정을 **N:M 구조로 확장하지 않고 1:1 매핑**으로 제한하여
  - 일정 공유 기능의 책임 범위를 명확히 함
  - 일정 수정/삭제 시 영향 범위를 단순화
- 여행 일정 데이터는 `trips` 및 하위 `itinerary_items`에서 관리하므로
  - 게시글 로직과 일정 로직을 분리한 구조 유지
- 추후:
  - 게시글 하나에 여러 일정 공유가 필요해질 경우  
    → `posted_plans`를 순수 매핑 테이블(N:M)로 확장 가능
  - 일정 스냅샷이 필요해질 경우  
    → 게시글 전용 일정 테이블을 별도로 두고 현재 구조와 병행 가능

---

> `posted_plans`는  
> **“게시글에 어떤 여행 일정이 연결되어 있는가”** 만을 책임지는  
> **경계가 명확한 연결 테이블**이다.

---

### posted_plans 테이블 인덱스 설계

| 인덱스명 | 컬럼 | 유형 | 설명 |
|--------|------|------|------|
| PK_posted_plans | posted_plan_id | PRIMARY KEY | 게시물-여행 일정 매핑 레코드를 식별하기 위한 기본 키 |
| IDX_posted_plans_post_id | post_id | INDEX | 특정 게시물에 연결된 여행 일정 조회 성능 향상 |
| IDX_posted_plans_trip_id | trip_id | INDEX | 특정 여행 일정이 어떤 게시물에 공유되었는지 조회 성능 향상 |
| UQ_posted_plans_post_trip | post_id, trip_id | UNIQUE COMPOSITE | 동일 게시물에 동일 여행 일정이 중복 매핑되는 것을 방지 |

---

## 13. posted_places 테이블 정의

### 테이블 설명
`posted_places` 테이블은 **장소 추천 게시물에 포함된 장소 정보**를 저장하는 테이블이다.  
하나의 게시물(post)은 하나 이상의 장소를 가질 수 있으며, 각 장소에 대해 **게시물 기준 별점**을 기록한다.  
실제 장소 마스터 데이터(`places`)와 게시물(`posts`)을 연결하는 **중간(매핑) 테이블** 역할을 한다.

---

### 컬럼 목록

| 컬럼명 | 타입 | NOT NULL | PK/FK | 설명 |
|------|------|----------|------|------|
| posted_place_id | BIGINT | O | PK | 게시물용 장소 식별자 |
| post_id | BIGINT | O | FK | 게시물 ID |
| place_id | BIGINT | O | FK | 장소 ID |
| rating | DECIMAL(2,1) | X | - | 게시물 기준 장소 별점 (예: 4) |

---

### PK / FK 관계
- **PK**
  - `posted_place_id`
- **FK**
  - `post_id` → `posts.post_id`
  - `place_id` → `places.place_id`

---

### 기능적 역할
- 장소 추천 게시물에서 **어떤 장소가 추천되었는지**를 표현
- 동일한 장소라도 **게시물마다 다른 별점**을 가질 수 있도록 분리
- 장소 추천 게시판의 핵심 연결 테이블
- 게시물 상세 조회 시 장소 목록 + 별점 정보를 함께 제공

---

### 데이터 타입 선택 근거
- `BIGINT`
  - 게시물, 장소 모두 장기적으로 데이터 증가 가능성이 높아 BIGINT 사용
- `DECIMAL(2,1)`
  - 별점은 소수점 포함 수치이며 부동소수점 오차 방지를 위해 DECIMAL 사용
  - 최대 5.0을 고려해 (2,1)로 설정

---

### 설계 근거 및 향후 확장성
- 장소 정보(`places`)와 게시물(`posts`)을 직접 결합하지 않고 중간 테이블로 분리하여 **정규화 유지**
- 현재는 게시물 기준 단일 별점만 저장하지만,
  - 향후 **리뷰 내용**, **방문 날짜**, **태그**, **사진** 등의 컬럼 추가 가능
- 사용자별 장소 평가 기능이 필요해질 경우,
  - `posted_places`를 기준으로 별도의 리뷰 테이블을 확장 가능

---

### posted_places 테이블 인덱스 설계

| 인덱스명 | 컬럼 | 유형 | 설명 |
|--------|------|------|------|
| PK_posted_places | posted_place_id | PRIMARY KEY | 게시물-장소 매핑 레코드를 식별하기 위한 기본 키 |
| IDX_posted_places_post_id | post_id | INDEX | 특정 게시물에 연결된 장소 목록 조회 성능 향상 |
| IDX_posted_places_place_id | place_id | INDEX | 특정 장소가 어떤 게시물에 추천되었는지 역방향 조회 성능 향상 |
| UQ_posted_places_post_place | post_id, place_id | UNIQUE COMPOSITE | 동일 게시물에 동일 장소가 중복 등록되는 것을 방지 |

---

## 14. notifications 테이블 정의

### 테이블 설명
`notifications` 테이블은 사용자에게 발생한 알림 정보를 저장하는 테이블이다.  
댓글 작성, 게시글 좋아요, 키워드 알림 등 **게시물과 연관된 이벤트 발생 시 사용자에게 전달할 알림 데이터**를 관리한다.  
알림 목록 조회, 읽음 처리, 미리보기 텍스트 표시 등에 사용된다.

---

### 컬럼 목록

| 컬럼명 | 타입 | NOT NULL | PK | FK | 설명 |
|------|------|----------|----|----|------|
| notification_id | BIGINT | O | O |  | 알림을 식별하는 기본 키 |
| user_id | BIGINT | O |  | O | 알림을 받는 사용자 ID |
| post_id | BIGINT | O |  | O | 알림과 연관된 게시물 ID |
| type | ENUM('COMMENT','LIKE','KEYWORD') | O |  |  | 알림 발생 유형 |
| actor_name | VARCHAR(50) | X |  |  | 알림을 발생시킨 사용자 이름 |
| preview_text | VARCHAR(255) | O |  |  | 게시글 제목 또는 댓글 미리보기 텍스트 |
| is_read | BOOLEAN | O |  |  | 알림 읽음 여부 (기본값: false) |
| created_at | DATETIME | O |  |  | 알림 생성 시각 |

---

### PK / FK 관계

- **PK**
  - `notification_id`

- **FK**
  - `user_id` → users.user_id  
  - `post_id` → posts.post_id  

---

### 기능적 역할

- 사용자에게 발생한 알림 데이터 저장
- 알림 목록 조회 및 최신순 정렬
- 알림 읽음/안읽음 상태 관리
- 키워드 구독 알림, 댓글/좋아요 알림 통합 관리

---

### 데이터 타입 선택 근거

- `notification_id`, `user_id`, `post_id`  
  → BIGINT 사용  
  → 사용자/게시물 데이터 증가를 고려한 충분한 ID 범위 확보

- `type`  
  → ENUM 사용  
  → 알림 유형을 제한된 값으로 관리하여 데이터 정합성 유지

- `preview_text`  
  → VARCHAR(255)  
  → 게시글 제목 또는 댓글 일부 미리보기 저장에 적절한 길이

- `is_read`  
  → BOOLEAN  
  → 알림 상태를 명확하게 표현 (true/false)

- `created_at`  
  → DATETIME  
  → 알림 발생 시각 기준 정렬 및 기간 필터링을 위함

---

### 설계 근거 및 향후 확장성

- 알림은 **게시물(post) 단위 이벤트**를 기준으로 설계하여 댓글, 좋아요, 키워드 알림을 단일 테이블에서 관리한다.
- 현재는 알림 유형을 ENUM으로 제한하여 단순성과 가독성을 우선하였다.
- 알림 미리보기 텍스트를 별도 컬럼으로 저장하여  
  → 게시물/댓글 원본을 조회하지 않고도 빠른 알림 리스트 렌더링이 가능하다.
- 사용자 기준(`user_id`) 조회가 빈번하므로  
  → `(user_id, created_at)` 복합 인덱스 추가에 용이한 구조이다.

---

### notifications 테이블 인덱스 설계

| 인덱스명                        | 컬럼 구성                          | 목적 |
|---------------------------------|------------------------------------|------|
| idx_notifications_user_created  | (user_id, created_at DESC)         | 사용자별 알림 최신순 조회 |
| idx_notifications_user_read     | (user_id, is_read)                 | 사용자별 읽지 않은 알림 필터링 |
| idx_notifications_post          | (post_id)                          | 게시물 기준 알림 조회 |


---

## 15. keyword_subscriptions 테이블 정의

### 테이블 설명
`keyword_subscriptions` 테이블은  
사용자가 **특정 키워드를 등록하여 해당 키워드가 포함된 게시물이 생성될 경우 알림을 받기 위해 사용하는 테이블**이다.  

한 사용자는 여러 개의 키워드를 구독할 수 있으며,  
각 키워드는 문자열 단위로 저장된다.

본 테이블은 **키워드 알림 기능의 핵심 데이터 소스**로,  
게시물 생성 시 키워드 매칭 로직에서 활용된다.

---

### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|------|------------|----------|------|
| subscription_id | BIGINT | PK, NOT NULL | 키워드 알림 구독을 식별하는 기본 키 |
| user_id | BIGINT | FK, NOT NULL | 키워드 알림을 구독한 사용자 ID |
| keyword | VARCHAR(30) | NOT NULL | 알림을 받을 키워드 문자열 |
| created_at | DATETIME | NOT NULL | 키워드 알림 등록 시각 |

---

### PK / FK 관계

- **PK**
  - `subscription_id`

- **FK**
  - `user_id` → users.user_id  
    (사용자와 키워드 알림 구독의 관계는 1:N)

---

### 컬럼 설계 근거

- `subscription_id (BIGINT)`
  - 키워드 구독 단위의 고유 식별자
  - 향후 삭제/비활성화 시에도 안정적인 참조를 위해 surrogate key 사용

- `user_id (BIGINT)`
  - 키워드 알림은 사용자 단위 기능이므로 필수 FK
  - 사용자 삭제 시 연관 키워드 알림도 함께 관리 가능

- `keyword (VARCHAR(30))`
  - UI/기능정의서 기준 키워드 최대 길이를 고려하여 30자로 제한
  - LIKE 기반 키워드 매칭 로직에 적합한 문자열 타입

- `created_at (DATETIME)`
  - 키워드 알림 등록 시점을 기록
  - 사용자 알림 관리(등록 순 정렬, 최근 등록 키워드 표시 등)에 활용

---

### 기능적 역할

- 키워드 알림 등록 / 삭제 기능의 데이터 저장소
- 게시물 작성 시 본문 또는 제목에 포함된 키워드를 기준으로
  → 알림 대상 사용자 탐색에 사용
- `notifications` 테이블 생성의 **트리거 조건 데이터** 역할

---

### 설계 근거 및 향후 확장성

- 현재 설계에서는  
  **한 키워드 = 하나의 구독 레코드** 구조로 단순하게 유지하여  
  키워드 알림 로직을 직관적으로 구현할 수 있도록 했다.

- 향후 확장 가능성:
  - 키워드 알림 ON/OFF → `is_active` 컬럼 추가
  - 키워드 유형 분리 → `type` 컬럼 추가 (제목/본문/태그 등)
  - 키워드 정규화 → 별도 `keywords` 테이블 분리 가능

하지만 **v3 단계에서는 정규화 없이**  
기능 구현과 조회 성능을 우선한 구조를 채택한다.

---

### keyword_subscriptions 테이블 인덱스 설계

| 인덱스명 | 컬럼 | 유형 | 설명 |
|---------|------|------|------|
| PK_keyword_subscriptions | subscription_id | PRIMARY KEY | 키워드 알림 구독을 식별하기 위한 기본 키. 각 구독 레코드를 유일하게 식별한다. |
| IDX_keyword_subscriptions_user_id | user_id | INDEX | 특정 사용자가 등록한 키워드 알림 목록을 조회하기 위한 인덱스. 마이페이지, 알림 설정 화면에서 사용된다. |
| UQ_keyword_subscriptions_user_keyword | (user_id, keyword) | UNIQUE | 한 사용자가 동일한 키워드를 중복 등록하는 것을 방지하기 위한 복합 유니크 인덱스. 키워드 알림 중복 구독 방지 목적이다. |
| IDX_keyword_subscriptions_keyword | keyword | INDEX | 게시글 작성 시 키워드 알림 대상 사용자를 탐색하기 위한 인덱스. 특정 키워드를 구독한 사용자 목록 조회에 사용된다. |


---

## 16. Images 테이블 정의

### 테이블 개요
**images** 테이블은 서비스 전반에서 사용되는 모든 이미지를 통합 관리하는 기본 테이블이다.  
게시물 이미지, 유저 프로필 이미지, 채팅 이미지 등 실제 사용 주체와의 관계는 별도의 매핑 테이블에서 관리하며,  
본 테이블은 **이미지 자체의 메타데이터와 저장 정보**만을 책임진다.

---

### 테이블 정보
- **테이블명**: `images`
- **설명**: 이미지 파일의 식별자, 저장 경로, 상태, 삭제 여부를 관리하는 통합 이미지 테이블

---

### 컬럼 정의

| 컬럼명 | 타입 | NULL | PK | FK | 설명 |
|------|------|------|----|----|------|
| image_id | BIGINT | NOT NULL | PK |  | 이미지를 식별하기 위한 기본 키 |
| image_url | VARCHAR | NULL |  |  | 실제 이미지가 저장된 접근 경로(URL) |
| created_at | DATETIME | NULL |  |  | 이미지 업로드 시각 |
| status | VARCHAR(20) | NOT NULL |  |  | 이미지 상태 (예: ACTIVE, DELETED) |
| deleted_at | DATETIME | NULL |  |  | 이미지가 삭제된 시각 (소프트 삭제) |
| s3_key | VARCHAR(255) | NOT NULL |  |  | S3 객체 식별 키 (삭제/관리용) |

---

### PK / FK 설명
- **PK**
  - `image_id`
- **FK**
  - 없음  
  (실제 사용 관계는 `posted_images`, `user_images`, `chat_images` 등에서 관리)

---

### 기능적 역할
- 이미지 파일의 **단일 식별 단위**
- 이미지의 **저장 위치(URL) 및 S3 객체 키 관리**
- 이미지 상태 기반 **소프트 삭제 처리**
- 여러 도메인(게시물/유저/채팅)에서 **공통 참조 가능한 이미지 엔티티**

---

### 데이터 타입 선택 근거
- `BIGINT (image_id)`
  - 이미지 데이터는 게시물, 채팅 등과 함께 대량 생성 가능성이 있어 확장성을 고려
- `VARCHAR(255) (s3_key)`
  - AWS S3 객체 키 최대 길이를 고려한 안전한 길이
- `VARCHAR(20) (status)`
  - ENUM 대신 문자열 사용으로 상태값 관리 유연성 확보
- `DATETIME`
  - 업로드/삭제 시점 기록을 통한 감사 및 정리 작업 대응

---

### 설계 근거 및 향후 확장성
- 이미지 자체와 사용 주체를 **분리 설계**하여 중복 저장을 방지
- 게시물/유저/채팅 등 다양한 도메인에서 **재사용 가능한 구조**
- 상태값(`status`)과 삭제 시각(`deleted_at`)을 통해
  - 실제 파일 삭제 전 **논리적 삭제 처리 가능**
- 향후 이미지 버전 관리, CDN 연동, 썸네일 확장 시에도
  - 본 테이블은 **중앙 이미지 메타데이터 테이블**로 유지 가능

---

### images 테이블 인덱스 설계

| 인덱스명 | 컬럼 | 유형 | 설명 |
|---------|------|------|------|
| PK_images | image_id | PRIMARY KEY | 이미지 레코드를 식별하기 위한 기본 키. 각 이미지 엔티티를 유일하게 식별한다. |
| IDX_images_status | status | INDEX | 활성(ACTIVE) 상태의 이미지만 조회하기 위한 인덱스. 게시글/프로필 등에서 노출 가능한 이미지를 필터링할 때 사용된다. |
| IDX_images_created_at | created_at | INDEX | 이미지 업로드 시점 기준 정렬 또는 최신 이미지 조회를 위한 인덱스. 관리 화면 및 정렬 로직에서 사용된다. |
| UQ_images_s3_key | s3_key | UNIQUE | S3 객체 키의 중복 저장을 방지하기 위한 유니크 인덱스. 하나의 S3 객체가 하나의 이미지 레코드에만 매핑되도록 보장한다. |

---

## 17. posted_images 테이블 정의

### 테이블 설명
`posted_images` 테이블은 **게시물(Post)과 이미지(Image) 간의 관계를 관리하는 매핑 테이블**이다.  
하나의 게시물은 여러 이미지를 가질 수 있으며, 각 이미지의 **대표 이미지 여부**, **노출 순서** 등의 게시물 내 속성을 관리하기 위해 별도 테이블로 분리하였다.

이미지 자체의 메타데이터(URL, 업로드 시각 등)는 `images` 테이블에서 관리하며,  
`posted_images`는 **“어떤 게시물에, 어떤 이미지가, 어떤 역할로 사용되는지”**에 집중한다.

---

### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약조건 | PK/FK | 설명 |
|------|-----------|---------|------|------|
| id | BIGINT | NOT NULL | PK | 게시물-이미지 관계를 식별하는 기본 키 |
| post_id | BIGINT | NULL | FK | 이미지를 사용하는 게시물의 ID |
| image_id | BIGINT | NOT NULL | FK | 연결된 이미지 ID |
| is_main_image | BOOLEAN | NULL | - | 게시물의 대표 이미지 여부 |
| image_order | INT | NULL | - | 게시물 내 이미지 노출 순서 |

---

### PK / FK 관계
- **PK**
  - `id`

- **FK**
  - `post_id` → `posts.id`
  - `image_id` → `images.id`

---

### 기능적 역할
- 게시물에 첨부된 이미지 목록 관리
- 게시물 내 이미지 순서 제어 (썸네일, 슬라이드 등 UI 대응)
- 대표 이미지(`is_main_image`) 지정
- 게시물 수정 시 이미지 추가/삭제/재정렬 처리 지원

---

### 데이터 타입 선택 근거
- `BIGINT`
  - 게시물 및 이미지 수 증가를 고려한 충분한 ID 범위 확보
- `BOOLEAN (is_main_image)`
  - 대표 이미지 여부를 명확하게 표현
- `INT (image_order)`
  - 게시물 내 이미지 정렬을 위한 단순하고 효율적인 타입

---

### 설계 근거 및 향후 확장성
- 게시물과 이미지를 **1:N 구조로 분리**하여 중복 저장을 방지하고 데이터 정합성을 유지함
- 이미지 자체 정보(`images`)와 게시물 내 사용 정보(`posted_images`)를 분리하여 **역할 책임을 명확히 구분**
- 대표 이미지 정책이나 이미지 유형이 추가되더라도 컬럼 확장 없이 대응 가능

---

### posted_images 테이블 인덱스 설계

| 인덱스명 | 컬럼 | 유형 | 설명 |
|---------|------|------|------|
| PK_posted_images | id | PRIMARY KEY | 게시물-이미지 관계 레코드를 식별하기 위한 기본 키. |
| IDX_posted_images_post_id | post_id | INDEX | 특정 게시물에 연결된 이미지 목록을 조회하기 위한 인덱스. 게시물 상세 조회 시 사용된다. |
| IDX_posted_images_image_id | image_id | INDEX | 특정 이미지가 어떤 게시물에 사용되었는지 확인하기 위한 인덱스. 이미지 관리 및 참조 추적 용도이다. |
| UQ_posted_images_post_image | (post_id, image_id) | UNIQUE | 하나의 게시물에 동일한 이미지가 중복 연결되는 것을 방지하기 위한 복합 유니크 인덱스. |
| IDX_posted_images_post_order | (post_id, image_order) | INDEX | 게시물 내 이미지 노출 순서를 기준으로 정렬 조회하기 위한 인덱스. 이미지 갤러리 렌더링에 사용된다. |

---

## 18. user_images 테이블 정의

### 테이블 설명
`user_images` 테이블은 **사용자(User)와 이미지(Image) 간의 관계를 매핑하는 테이블**이다.  
사용자의 프로필 이미지 또는 사용자와 연결된 이미지 정보를 관리하기 위해 사용되며,  
한 사용자가 하나의 이미지를 가질 수 있는 구조를 지원한다.

본 테이블은 `users` 테이블과 `images` 테이블을 연결하는 **관계 테이블(Join Table)** 역할을 수행한다.

---

### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약조건 | PK/FK | 설명 |
|------|-----------|---------|------|------|
| id | BIGINT | NOT NULL | PK | 유저 이미지 관계를 식별하는 기본 키 |
| user_id | BIGINT | NOT NULL | FK | 이미지를 소유한 사용자 ID (`users.id` 참조) |
| image_id | BIGINT | NOT NULL | FK | 사용자와 연결된 이미지 ID (`images.id` 참조) |

---

### 키 제약 조건

- **Primary Key**
  - `id`

- **Foreign Key**
  - `user_id` → `users.id`
  - `image_id` → `images.id`

---

### 기능적 역할

- 사용자 프로필 이미지 관리
- 사용자와 이미지 간 1:1 관계 표현
- 이미지 리소스를 공통(`images`)으로 관리하면서 사용자별 연결 유지
- 사용자 이미지 변경 시, 이미지 데이터 자체를 수정하지 않고 **관계만 변경 가능**

---

### 설계 근거 및 향후 확장성

- 사용자 이미지 정보를 `users` 테이블에 직접 포함하지 않고 별도 테이블로 분리함으로써
  - 이미지 메타데이터 관리(`images`)와 사용자-이미지 관계를 명확히 분리
  - 테이블 책임 분리(SRP) 원칙을 충족

- 현재 구조에서는 **사용자당 하나의 프로필 이미지 사용**을 전제로 하지만,
  - 향후 다중 이미지(프로필 히스토리, 갤러리 등)로 확장 가능
  - 대표 이미지 여부(`is_main_image`) 컬럼 추가 등 확장 여지 존재

- `images` 테이블을 공통 리소스로 사용함으로써
  - 게시물 이미지(`posted_images`)
  - 사용자 이미지(`user_images`)
  를 일관된 방식으로 관리 가능

- 대용량 이미지 트래픽 상황에서도
  - 이미지 자체는 CDN/S3 등 외부 스토리지로 관리
  - DB에는 관계와 메타데이터만 저장하여 성능 및 확장성 확보

---

### user_images 테이블 인덱스 설계

| 인덱스명 | 인덱스 컬럼 | 유형 | 설명 |
|---------|------------|------|------|
| PK_user_images | (id) | PK | user_images 테이블의 기본 키로, 각 사용자-이미지 관계를 고유하게 식별 |
| IDX_user_images_user_id | (user_id) | INDEX | 특정 사용자의 프로필 이미지 조회 및 사용자 이미지 관리 시 빠른 조회를 위해 사용 |
| IDX_user_images_image_id | (image_id) | INDEX | 이미지 기준으로 연결된 사용자 조회 또는 이미지 삭제/정합성 처리 시 사용 |
| UQ_user_images_user_id | (user_id) | UNIQUE | 사용자당 하나의 프로필 이미지만 연결되도록 보장하기 위한 유니크 제약 |

---

## 19. chat_images 테이블 정의

### 테이블 설명
채팅 메시지에 첨부된 이미지 정보를 관리하는 테이블이다.  
채팅 메시지(`chat_messages`)와 이미지(`images`) 사이의 관계를 표현하며,  
하나의 채팅 메시지에 여러 이미지가 첨부될 수 있는 구조를 지원한다.

---

### 컬럼 목록

| 컬럼명 | 데이터 타입 | NULL 여부 | PK | FK | 설명 |
|------|-----------|----------|----|----|----|
| id | BIGINT | NOT NULL | PK |  | 채팅 이미지 식별을 위한 기본 키 |
| image_id | BIGINT | NOT NULL |  | FK | 이미지 테이블(images)의 이미지 ID |
| message_id | BIGINT | NOT NULL |  | FK | 채팅 메시지 ID |

---

### 제약 조건 (Constraints)

- **PK**
  - `id`

- **FK**
  - `image_id` → images(id)
  - `message_id` → chat_messages(id)

---

### 기능적 역할

- 채팅 메시지에 첨부된 이미지 정보를 관리
- 이미지 메타데이터는 `images` 테이블에서 공통 관리
- 채팅 메시지 본문과 이미지 리소스를 분리하여 관리함으로써
  - 메시지 텍스트/이미지 독립 처리
  - 이미지 재사용 및 확장 가능

---

### 설계 근거 및 확장성

- 채팅 메시지와 이미지를 **1:1 구조**로 분리하여 설계함으로써  
  하나의 메시지에 하나의 이미지를 첨부할 수 있도록 함
- 이미지 자체 정보(URL, 생성 시각 등)는 `images` 테이블에서 공통 관리하여  
  게시물 이미지, 유저 이미지, 채팅 이미지 간 구조 일관성 유지
- 향후 아래와 같은 확장에 유연하게 대응 가능
  - GIF / 동영상 썸네일 등 미디어 타입 확장
  - 메시지별 이미지 대표 여부 설정
- 채팅 도메인과 이미지 도메인을 분리함으로써  
  대용량 채팅 환경에서도 성능 및 관리 측면에서 유리한 구조

---

### chat_images 테이블 인덱스 설계

| 인덱스명 | 인덱스 컬럼 | 유형 | 설명 |
|---------|------------|------|------|
| PK_chat_images | (id) | PK | chat_images 테이블의 기본 키로, 채팅 이미지 레코드를 고유하게 식별 |
| IDX_chat_images_message_id | (message_id) | INDEX | 특정 채팅 메시지에 첨부된 이미지 목록을 빠르게 조회하기 위해 사용 |
| IDX_chat_images_image_id | (image_id) | INDEX | 이미지 기준으로 연결된 채팅 메시지를 조회하거나 이미지 삭제 시 참조 무결성 검증에 사용 |
| UQ_chat_images_message_image | (message_id, image_id) | UNIQUE | 하나의 채팅 메시지에 동일한 이미지가 중복 연결되는 것을 방지 |

---

## 20. batch_job_logs 테이블 정의

### 테이블 설명
`batch_job_logs` 테이블은 시스템에서 실행되는 **배치 작업의 실행 이력**을 기록하기 위한 테이블이다.  
이미지 정리, 상태 변경, 데이터 정합성 보정 등 **주기적·비동기적으로 실행되는 작업의 결과를 추적**하는 용도로 사용된다.

각 레코드는 하나의 배치 작업 실행 단위를 의미하며,  
작업명(`job_name`), 실행 시각(`executed_at`), 실행 결과 상태(`status`)를 통해  
운영 및 장애 분석 시 참고할 수 있는 로그 역할을 한다.

---

### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약조건 | PK/FK | 설명 |
|------|-----------|---------|------|------|
| batch_job_log_id | BIGINT | NOT NULL, AUTO_INCREMENT | PK | 배치 실행 로그를 식별하기 위한 기본 키 |
| job_name | VARCHAR(50) | NOT NULL | - | 실행된 배치 작업의 식별자 (예: image_cleanup_job) |
| executed_at | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP | - | 배치 작업이 실행된 시각 |
| status | VARCHAR(20) | NOT NULL | - | 배치 실행 결과 상태 (SUCCESS / PARTIAL / FAIL) |

---

### 키(Key) 구조

- **PK**
  - `batch_job_log_id`

- **FK**
  - 없음  
  → 배치 실행 로그는 **독립적인 시스템 로그 성격**을 가지므로 다른 도메인 테이블을 직접 참조하지 않는다.

---

### 기능적 역할

- 배치 작업 실행 여부 및 결과 추적
- 이미지 정리, 상태 변경, 자동 처리 로직의 실행 이력 관리
- 운영 중 장애 발생 시 원인 분석을 위한 로그 데이터 제공
- 관리자 또는 개발자가 배치 작업의 성공/실패 여부를 확인하는 기준 데이터

---

### 설계 근거 및 향후 확장성

- 배치 로그는 **비즈니스 도메인과 직접 결합되지 않는 성격**이므로 별도 테이블로 분리하였다.
- `job_name`을 문자열로 관리하여, 배치 작업 종류가 추가되더라도 테이블 구조 변경 없이 대응 가능하다.
- `status` 컬럼을 코드성 문자열(VARCHAR)로 두어,  
  현재는 `SUCCESS / PARTIAL / FAIL`만 사용하지만 추후 상태 코드가 추가되어도 확장 가능하다.
- 실행 시각(`executed_at`)을 기준으로 배치 실행 히스토리를 시간 순으로 추적할 수 있어  
  운영 로그 및 모니터링 용도로 활용하기 적합하다.

---

### batch_job_logs 테이블 인덱스 설계

| 인덱스명 | 인덱스 컬럼 | 유형 | 설명 |
|---------|------------|------|------|
| PK_batch_job_logs | (batch_job_log_id) | PK | 배치 실행 이력을 고유하게 식별하는 기본 키 |
| IDX_batch_job_logs_job_name | (job_name) | INDEX | 특정 배치 작업(job_name)의 실행 이력 목록을 빠르게 조회하기 위해 사용 |
| IDX_batch_job_logs_executed_at | (executed_at) | INDEX | 배치 실행 시간 기준 정렬 및 기간별 이력 조회 성능 향상을 위해 사용 |
| IDX_batch_job_logs_status | (status) | INDEX | SUCCESS / PARTIAL / FAIL 상태별 배치 실행 결과 필터링 조회를 위해 사용 |

---

## 21. chat_rooms 테이블

### 테이블 설명
`chat_rooms` 테이블은 여행 그룹 단위로 생성되는 **채팅방 정보를 관리**하는 테이블이다.  
하나의 여행 그룹은 하나의 채팅방을 가지며, 해당 채팅방에는 여러 명의 참여자와 다수의 채팅 메시지가 연결된다.

채팅방 자체의 메타 정보(총 메시지 수 등)를 관리하며, 실제 참여자 정보는 `chat_participants`, 메시지 내용은 `chat_messages` 테이블에서 관리한다.

---

### 컬럼 목록

| 컬럼명 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| room_id | BIGINT | PK, NOT NULL | 채팅방을 식별하기 위한 기본 키 |
| group_id | BIGINT | NOT NULL | 채팅방이 속한 여행 그룹 ID |
| total_messages_number | INT | NULL | 채팅방 내 총 메시지 개수 |

---

### PK / FK 관계

- **PK**
  - `room_id`

- **FK**
  - `group_id` → `groups.group_id`
    - 하나의 여행 그룹은 하나의 채팅방을 가짐 (1:1 관계)

---

### 기능적 역할

- 여행 그룹별 채팅방을 식별하고 관리
- 채팅 메시지의 소속 단위 제공
- 채팅방 단위의 메시지 통계(총 메시지 수) 관리
- 채팅 관련 하위 테이블(`chat_participants`, `chat_messages`)의 기준 엔티티 역할

---

### 설계 근거 및 향후 확장성

- **그룹 기반 채팅 구조**
  - `group_id`를 FK로 두어 여행 일정/그룹과 채팅 기능을 강하게 연결
  - 일정 결과 화면 → 채팅으로 자연스럽게 이어지는 UX 흐름을 지원

- **메시지 개수 컬럼 분리**
  - `total_messages_number`를 별도 컬럼으로 관리하여
    - 채팅 목록 조회 시 COUNT 쿼리 비용 최소화
    - 채팅방 정렬, 요약 정보 제공에 유리

- **역할 분리 설계**
  - 채팅방(`chat_rooms`)
  - 참여자(`chat_participants`)
  - 메시지(`chat_messages`)
  - 이미지를 포함한 메시지(`chat_images`)
  → 각 책임을 분리하여 테이블 복잡도 감소

- **확장 여지 (구조 변경 없이 가능)**
  - 채팅방 상태(활성/비활성) 컬럼 추가
  - 1:N 채팅방(그룹 외 개인 채팅)으로의 확장도 가능

---

| 인덱스명 | 컬럼 | 인덱스 유형 | 목적 |
|---------|------|------------|------|
| pk_chat_rooms | room_id | PRIMARY | 채팅방 단건 조회 및 식별 |
| idx_chat_rooms_group_id | group_id | UNIQUE | 그룹 → 채팅방 1:1 조회 보장 및 성능 최적화 |

---

## 22. chat_participants 테이블 정의

### 테이블 설명
`chat_participants` 테이블은 **채팅방(chat_rooms)에 참여하고 있는 사용자(그룹원) 목록을 관리**하기 위한 테이블이다.  
하나의 채팅방에는 여러 명의 참여자가 존재할 수 있으며,  
각 참여자는 특정 채팅방에 소속된 상태로 메시지를 송수신한다.

본 테이블은 **채팅방과 그룹원(사용자) 간의 중간 테이블 역할을 수행한다.

---

### 컬럼 목록

| 컬럼명 | 타입 | 제약조건 | PK / FK | 설명 |
|------|------|----------|--------|------|
| participants_id | BIGINT | NOT NULL | PK | 채팅방 참여자 레코드를 식별하기 위한 기본 키 |
| room_id | BIGINT | NOT NULL | FK | 참여 중인 채팅방 ID |
| id | BIGINT | NOT NULL | FK | 그룹원 식별자 (그룹원/사용자 테이블 참조) |

---

### 키 제약 조건
- **PK**
  - `participants_id`

- **FK**
  - `room_id` → `chat_rooms.room_id`
  - `id` → 'group_members.id'

---

### 기능적 역할
- 채팅방에 **누가 참여 중인지**를 명확히 관리
- 채팅 메시지 송수신 권한의 기준 데이터로 활용
- 채팅방 입장/퇴장, 참여자 목록 조회 기능의 핵심 테이블
- 채팅 메시지(chat_messages)와 사용자 간 관계를 연결하는 기준점 역할

---

### 설계 근거
- 참여자 정보를 분리함으로써
  - 채팅방 참여자 변경 시 데이터 관리가 단순해짐
  - 채팅방 자체(chat_rooms)와 메시지(chat_messages)의 책임이 명확해짐
- 참여자 단위로 채팅 권한을 제어할 수 있는 구조

---

### 데이터 타입 선택 근거
- `BIGINT`
  - 사용자 수, 채팅방 수 증가를 고려한 충분한 범위 확보

---

### 향후 확장 가능성 (현재는 미적용)
> ※ 현재 ERD에는 반영하지 않았으나, 확장 시 고려 가능

- 참여 상태 (ACTIVE / LEFT / KICKED)

---

### chat_participants 인덱스 설계

| 인덱스명 | 컬럼 | 유형 | 설계 이유 |
|--------|------|------|----------|
| PK_chat_participants | participants_id | PK | 채팅방 참여자 레코드의 유일성 보장 |
| IDX_chat_participants_room_id | room_id | INDEX | 채팅방 입장 시 참여자 목록 조회 성능 향상 |
| IDX_chat_participants_group_member | id | INDEX | 그룹 멤버 기준 참여 채팅방 조회 |
| UQ_chat_participants_room_member | room_id, id | UNIQUE | 하나의 채팅방에 동일 그룹 멤버 중복 참여 방지 |

---

## 23. chat_messages 테이블 정의

### 테이블 설명
`chat_messages` 테이블은 채팅방 내에서 주고받은 **개별 채팅 메시지 단위**를 저장하는 테이블이다.  
각 메시지는 특정 채팅방(`chat_rooms`)과 채팅방 참여자(`chat_participants`)에 소속되며,  
텍스트 메시지와 이미지 포함 여부, 전송 시각, 읽음 수 등의 정보를 관리한다.

---

### 컬럼 목록

| 컬럼명 | 타입 | NOT NULL | PK | FK | 설명 |
|------|------|----------|----|----|------|
| id | BIGINT | YES | PK |  | 채팅 메시지를 식별하기 위한 기본 키 |
| room_id | BIGINT | YES |  | FK | 메시지가 속한 채팅방 ID |
| participants_id | BIGINT | YES |  | FK | 메시지를 보낸 채팅방 참여자 ID |
| content | TEXT | YES |  |  | 채팅 메시지 본문 |
| created_at | DATETIME | YES |  |  | 메시지가 전송된 시각 |
| has_image | TINYINT(1) | YES |  |  | 이미지 포함 여부 (0: 없음, 1: 있음) |
| reads_number | INT | NO |  |  | 메시지를 읽은 사용자 수 |

---

### PK / FK 관계

- **PK**
  - `id`

- **FK**
  - `room_id` → `chat_rooms.room_id`
  - `participants_id` → `chat_participants.id`

---

### 기능적 역할

- 채팅방 내 **모든 메시지 이력 관리**
- 메시지 작성자(참여자)와 채팅방 간 관계 연결
- 텍스트 메시지 및 이미지 포함 메시지 구분
- 메시지 읽음 수 집계 기반 UI 처리 (읽음 표시 등)
- 채팅 시간 순 정렬을 위한 기준 데이터 제공

---

### 데이터 타입 선택 근거

- `BIGINT`
  - 채팅 메시지는 데이터 증가 속도가 빠르므로 충분한 범위 확보
- `TEXT`
  - 메시지 길이에 제한을 두지 않고 자유로운 텍스트 입력 허용
- `DATETIME`
  - 메시지 전송 시각 기록 및 정렬, 시간 기준 조회에 활용
- `TINYINT(1)`
  - Boolean 성격의 이미지 포함 여부 표현에 적합
- `INT`
  - 읽음 수 카운트 용도로 충분한 범위

---

### 설계 근거 및 향후 확장성

- 메시지를 `chat_participants` 기준으로 연결하여  
  **사용자 → 채팅방 → 메시지** 구조를 명확히 분리
- 이미지 자체 정보는 별도 테이블(`chat_images`, `images`)에서 관리하여  
  메시지 테이블은 **경량화**
- `has_image` 컬럼을 통해 메시지 렌더링 시 추가 조인 여부를 빠르게 판단 가능
- 읽음 처리 로직을 단순화하기 위해 `reads_number` 컬럼 사용  
  (상세 읽음 정보가 필요할 경우 별도 테이블로 확장 가능)

---

### chat_messages 인덱스 설계

| 인덱스명 | 컬럼 | 인덱스 유형 | 설계 이유 |
|--------|------|-----------|---------|
| PK_chat_messages | id | PRIMARY KEY | 채팅 메시지 고유 식별자 |
| IDX_chat_messages_room_id_created_at | room_id, created_at | BTREE | 채팅방별 메시지 시간순 조회 (가장 핵심 쿼리) |
| IDX_chat_messages_room_id | room_id | BTREE | 채팅방 단위 메시지 조회 |
| IDX_chat_messages_participants_id | participants_id | BTREE | 특정 참여자가 보낸 메시지 조회 |
| IDX_chat_messages_room_id_has_image | room_id, has_image | BTREE | 채팅방 내 이미지 포함 메시지 필터링 |

---

## 24. ai_chat_messages 테이블 정의

### 테이블 설명
`ai_chat_messages` 테이블은 채팅방 내에서 **AI 챗봇이 생성한 메시지**를 저장하는 테이블이다.  
일반 사용자 메시지(`chat_messages`)와 분리하여 관리함으로써,  
AI 응답 로그 관리, AI 응답 품질 분석, 비용 추적, 메시지 유형 구분을 명확히 할 수 있다.

이 테이블의 모든 메시지는 특정 채팅방(`chat_rooms`)에 종속되며,
AI가 생성한 텍스트 메시지의 내용과 생성 시점을 기록한다.

---

### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약 조건 | PK / FK | 설명 |
|------|------------|----------|--------|------|
| id | BIGINT | NOT NULL | PK | AI 챗봇 메시지를 식별하기 위한 기본 키 |
| room_id | BIGINT | NOT NULL | FK | 메시지가 속한 채팅방 ID |
| content | TEXT | NOT NULL |  | AI가 생성한 메시지 본문 |
| created_at | DATETIME | NOT NULL |  | AI 메시지가 생성된 시각 |

---

### 키 정보

- **PK**
  - `id`

- **FK**
  - `room_id` → `chat_rooms.room_id`

---

### 기능적 역할
- 채팅방에서 **AI 챗봇이 생성한 응답 메시지 저장**
- 사용자 메시지(`chat_messages`)와 AI 메시지를 명확히 분리
- AI 응답 히스토리 관리 및 대화 흐름 재구성
- 추후 AI 응답 품질 분석, 비용/빈도 모니터링의 기준 데이터 제공

---

### 설계 근거

- **AI 메시지와 사용자 메시지 분리**
  - 사용자 메시지와 AI 메시지는 생성 주체, 처리 로직, 활용 목적이 다르므로
    단일 테이블에 혼합하지 않고 별도 테이블로 분리함
- **TEXT 타입 사용**
  - AI 응답은 길이 예측이 어렵고, 요약·설명·자연어 응답 등 다양한 길이를 가질 수 있으므로 `TEXT` 타입을 사용
- **room_id 단일 FK 구조**
  - AI 메시지는 항상 특정 채팅방 맥락에서 생성되므로 채팅방 기준으로만 관계를 맺음

---

### 향후 확장성

- 현재는 **단일 AI 메시지 구조**지만, 향후 다음과 같은 확장이 가능함
  - AI 모델 정보 컬럼 추가 (예: model_name, model_version)
  - 프롬프트 원문 저장 컬럼 추가
  - AI 응답 타입 구분 (일정 수정, 질문 응답, 요약 등)
  - 토큰 사용량, 비용 컬럼 추가
- 사용자 메시지와 AI 메시지를 분리한 구조이기 때문에
  **AI 기능 고도화 시에도 기존 채팅 구조에 영향 없이 확장 가능**

---

### ai_chat_messages 인덱스 설계

| 인덱스명 | 컬럼 | 인덱스 타입 | 설명 |
|---------|------|-------------|------|
| PK_ai_chat_messages | id | PRIMARY KEY | AI 채팅 메시지 식별용 기본 키 |
| IDX_ai_chat_messages_room_created | room_id, created_at | BTREE | 특정 채팅방의 AI 메시지를 생성 시간 순으로 조회 |

---

## 25. itinerary_item_places 테이블 정의

### 테이블 설명
`itinerary_item_places` 테이블은 **하나의 일정(itinerary_item)에 포함되는 장소들을 관리**하는 테이블이다.  
하루 일정 안에서 여러 장소를 **순서, 이동 수단, 소요 시간, 비용, 시작 시각** 등의 메타 정보와 함께 저장한다.

즉,  
- `itinerary_items` : “n일차 일정”
- `places` : “장소 마스터”
- `itinerary_item_places` : “n일차 일정 안에 실제로 방문하는 장소 목록”

을 연결하는 **일정-장소 매핑 테이블**이다.

---

### 컬럼 목록

| 컬럼명 | 데이터 타입 | NOT NULL | 설명 |
|------|-----------|---------|------|
| id | BIGINT | Y | 일정용 장소 고유 ID (PK) |
| itinerary_item_id | BIGINT | Y | 일정 ID (`itinerary_items.id`) |
| place_id | BIGINT | Y | 장소 ID (`places.id`) |
| place_order | INT | N | 일정 내 방문 순서 |
| transport_type | VARCHAR(20) | N | 이동 수단 (도보, 대중교통, 차량 등) |
| duration_minutes | INT | N | 이동/체류 소요 시간(분 단위) |
| is_first_place | BOOLEAN | N | 첫 방문 장소 여부 |
| cost | DECIMAL(10,2) | N | 해당 장소 관련 비용 |
| start_time | TIME | N | 일정 내 시작 시각 |

---

### PK / FK 정보

- **PK**
  - `id`

- **FK**
  - `itinerary_item_id` → `itinerary_items.id`
  - `place_id` → `places.id`

---

### 기능적 역할

- 하루 일정(`itinerary_items`)에 포함된 **장소 리스트 관리**
- 장소 간 **방문 순서(place_order)** 표현
- 이동 수단, 소요 시간, 비용 등 **실제 여행 흐름 데이터 저장**
- “첫 장소 여부”를 통해 UI에서 출발 지점 강조 가능

---

### 데이터 타입 선택 근거

- `place_order (INT)`  
  → 일정 내 순번 표현에 충분하며 정렬 기준으로 사용

- `duration_minutes (INT)`  
  → 분 단위 정수값이 가장 직관적이고 계산 용이

- `cost (DECIMAL)`  
  → 금액 계산 시 **부동소수점 오차 방지**

- `start_time (TIME)`  
  → 날짜와 무관하게 하루 일정 내 시간 표현에 적합

---

### 설계 근거 및 향후 확장성

- 일정(`itinerary_items`)과 장소(`places`)를 **N:M 구조로 분리**
  - 일정 재사용, 장소 재활용 가능
- 장소 관련 세부 정보는 `places`에 유지하여 **중복 최소화**
- 현재는 단일 이동 정보 구조지만,
  - 향후 교통 상세(거리, 교통비, 경로 등) 테이블 분리 가능
- 비용/시간 컬럼이 nullable이므로
  - **자동 생성 일정 / 수동 편집 일정 모두 수용 가능**

---

### itinerary_item_places 인덱스 설계

| 인덱스명 | 컬럼 | 인덱스 타입 | 설계 이유 |
|---------|------|------------|----------|
| PK_itinerary_item_places | id | PRIMARY KEY | 일정용 장소 레코드를 유일하게 식별하기 위한 기본 키 |
| IDX_itinerary_item_places_itinerary_item_id | itinerary_item_id | INDEX | 일정 상세 조회 시 특정 itinerary_item에 포함된 장소 목록을 빠르게 조회하기 위함 |
| IDX_itinerary_item_places_itinerary_item_order | itinerary_item_id, place_order | INDEX | 일정 내 장소를 방문 순서(place_order) 기준으로 정렬 조회하기 위함 |
| IDX_itinerary_item_places_place_id | place_id | INDEX | 특정 장소가 어떤 일정들에 포함되어 있는지 조회하기 위함 |

---

## 26. post_ranking_snapshots 테이블 정의

### 테이블 설명
`post_ranking_snapshots` 테이블은 **특정 시점(일간/주간 등)에 계산된 게시물 랭킹 결과를 스냅샷 형태로 저장**하기 위한 테이블이다.  
실시간으로 변하는 좋아요/댓글/조회수를 매번 계산하지 않고, **랭킹 기준 시점의 결과를 고정 데이터로 보존**하여  
추천 탭, 랭킹 페이지, 히스토리 분석 등에 활용한다.

---

### 컬럼 목록

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|------|------|---------|------|------|
| snapshot_id | BIGINT | NOT NULL | PK | 랭킹 스냅샷 식별자 |
| post_id | BIGINT | NOT NULL | FK | 랭킹 대상 게시물 ID |
| snapshot_date | VARCHAR(30) | NOT NULL |  | 랭킹 기준 날짜 또는 범위 식별 값 (예: `2024-10-01`, `2024-W40`) |
| score | INT | NOT NULL |  | 랭킹 계산 결과 점수 |
| likes | INT | NOT NULL |  | 스냅샷 생성 시점의 좋아요 수 |
| comments | INT | NOT NULL |  | 스냅샷 생성 시점의 댓글 수 |
| views | INT | NULL |  | 스냅샷 생성 시점의 조회 수 |
| created_at | DATETIME | NULL |  | 랭킹 스냅샷 생성 시각 |

---

### 키 구조
- **PK**
  - `snapshot_id`
- **FK**
  - `post_id` → `posts.post_id`

---

### 기능적 역할
- 게시물 랭킹 결과를 **시점 기준으로 고정 저장**
- 추천 탭 / 랭킹 화면에서 **빠른 조회 성능 확보**
- 과거 랭킹 기록을 기반으로 한 **분석 및 통계 처리 가능**
- “실시간 계산”이 아닌 “사전 계산 + 조회” 구조로 서버 부하 감소

---

### 설계 근거 및 데이터 타입 선택 이유
- `snapshot_date (VARCHAR)`
  - 날짜(`YYYY-MM-DD`)뿐 아니라 주간(`YYYY-WW`), 범위 식별자 등 **유연한 표현을 허용**하기 위해 문자열 사용
- `score (INT)`
  - 좋아요/댓글/조회수 기반 가중치 계산 결과로, **정수 점수 체계**에 적합
- `likes`, `comments`, `views`
  - 스냅샷 당시의 값을 그대로 보존하여 **랭킹 재현 가능성 확보**
- `created_at`
  - 실제 랭킹 계산 배치가 실행된 시점을 명확히 기록

---

### 설계 포인트 및 향후 확장성
- 현재는 **게시물 단위 랭킹 스냅샷**이지만,
  - 향후 `ranking_type (ENUM: DAILY, WEEKLY, MONTHLY)`
  - 또는 `ranking_scope (전체, 게시판별, 지역별)` 컬럼 추가로 확장 가능
- 랭킹 계산 로직이 복잡해져도 **기존 스냅샷 구조는 변경 없이 유지 가능**
- 추천 로직, 개인화 랭킹 도입 시에도 **기준 데이터 레이어로 재사용 가능**

---

### post_ranking_snapshots 인덱스 정의

| 인덱스명 | 컬럼 | 인덱스 타입 | 설명 |
|---------|------|-------------|------|
| PK_post_ranking_snapshots | snapshot_id | PRIMARY KEY | 랭킹 스냅샷 식별용 기본 키 |
| IDX_post_ranking_snapshots_date_score | snapshot_date, score | BTREE | 특정 랭킹 기준일의 게시물 랭킹 목록 조회용 (점수 기준 정렬) |
| IDX_post_ranking_snapshots_post_date | post_id, snapshot_date | BTREE | 특정 게시물의 랭킹 이력 조회 |

---

## 27. `itinerary_item_places` 테이블 정의

### 테이블 설명

`itinerary_item_places` 테이블은

여행 일정 내에서 **“장소 방문을 하나의 이벤트”**로 표현하기 위한 테이블이다.

하나의 일정 항목(`itinerary_items`)에 대해

- 실제 방문 장소
- 일정 내 이벤트 순서
- 시작 시각
- 체류 시간
- 장소 관련 비용

등 **일정 맥락에서의 장소 이벤트 정보**를 관리한다.

> places 테이블이 장소의 정적 정보를 담당한다면,
> 
> 
> `itinerary_item_places`는 일정에 배치된 **동적 이벤트 정보**를 담당한다.
> 

---

### 컬럼 목록

| 컬럼명 | 데이터 타입 | NULL 허용 | PK / FK | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | PK | 일정용 장소 이벤트를 식별하는 기본 키 |
| itinerary_item_id | BIGINT | NOT NULL | FK (itinerary_items.id) | 해당 장소 이벤트가 속한 일정 항목 |
| place_id | BIGINT | NOT NULL | FK (places.place_id) | 실제 방문 장소 |
| event_order | INT | NOT NULL |  | 일정 내 이벤트 순서 |
| start_time | TIME | NOT NULL |  | 일정 내 해당 이벤트 시작 시각 |
| duration_time | TIME | NOT NULL |  | **해당 장소 이벤트가 일정 내에서 할당받은 체류 시간** |
| cost | DECIMAL(10,2) | NOT NULL |  | 해당 장소 방문과 관련된 비용 |

---

### PK / FK 관계 설명

- `id`
    - 일정 내 장소 이벤트를 식별하기 위한 단일 PK
- `itinerary_item_id`
    - 장소 이벤트는 반드시 하나의 일정 항목에 속하므로 **1:N 관계**
- `place_id`
    - 장소의 기본 정보는 `places` 테이블을 참조하여 재사용

---

### 컬럼 설계 이유

- **itinerary_item_id (NOT NULL)**
    
    장소 이벤트는 일정 없이 존재할 수 없으므로 필수 값으로 설정하였다.
    
- **place_id (NOT NULL)**
    
    일정용 장소 이벤트는 실제 장소를 반드시 가져야 하므로 NULL을 허용하지 않았다.
    
- **event_order (NOT NULL)**
    
    동일한 일정 항목 내에서
    
    장소 이벤트와 이동 이벤트를 **하나의 타임라인으로 정렬**하기 위해 사용한다.
    
- **duration_time**
    
    장소 자체의 속성이 아닌,
    
    **일정 내에서 해당 이벤트에 할당된 체류 시간**을 표현하기 위한 컬럼이다.
    
    따라서 `places` 테이블이 아닌 일정 이벤트 테이블에 위치시켰다.
    

---

### 기능적 역할

- 일정 상세 화면에서 **장소 이벤트 타임라인 구성**
- 장소별 체류 시간 기반 일정 현실성 검증
- 일정 수정 시 특정 장소 이벤트 단위 편집
- AI 일정 생성/조정 시 장소 이벤트 단위로 시간 재배치

---

### 설계 근거 요약

- 장소 정보와 일정 이벤트 정보를 분리하여 **정규화 유지**
- 일정 흐름을 “이벤트 단위”로 모델링하여 확장성 확보
- 장소 방문 순서 및 체류 시간 변경에 유연하게 대응 가능

---

### 인덱스 목록

| 인덱스명 | 컬럼 | 유형 | 설계 이유 |
| --- | --- | --- | --- |
| PK_itinerary_item_places | id | PK | 일정용 장소 이벤트 식별 |
| idx_item_places_item_id | itinerary_item_id | INDEX | 일정 항목별 장소 이벤트 조회 |
| idx_item_places_item_order | (itinerary_item_id, event_order) | INDEX | 일정 내 이벤트 순서 정렬 |

---

## 28. `itinerary_item_transports` 테이블 정의

### 테이블 설명

`itinerary_item_transports` 테이블은

여행 일정 내에서 **장소 간 이동을 하나의 이벤트로 표현**하기 위한 테이블이다.

도보, 대중교통, 택시 등 이동 수단과

이동 소요 시간을 일정 이벤트 단위로 관리하여,

장소 이벤트와 **동일한 레벨에서 일정 흐름을 구성**할 수 있도록 설계되었다.

---

### 컬럼 목록

| 컬럼명 | 데이터 타입 | NULL 허용 | PK / FK | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | PK | 일정용 이동 이벤트 식별자 |
| itinerary_item_id | BIGINT | NOT NULL | FK (itinerary_items.id) | 이동 이벤트가 속한 일정 항목 |
| transport | VARCHAR(20) | NOT NULL |  | 이동 수단(도보, 버스, 택시 등) |
| event_order | INT | NOT NULL |  | 일정 내 이벤트 순서 |
| start_time | TIME | NOT NULL |  | 이동 이벤트 시작 시각 |
| duration_time | TIME | NOT NULL |  | **해당 이동 이벤트가 일정 내에서 할당받은 소요 시간** |

---

### PK / FK 관계 설명

- `id`
    - 일정 내 이동 이벤트를 식별하기 위한 기본 키
- `itinerary_item_id`
    - 이동 이벤트는 일정 항목에 종속되므로 **1:N 관계**

---

### 컬럼 설계 이유

- **itinerary_item_id (NOT NULL)**
    
    이동 이벤트는 일정 없이 존재할 수 없으므로 필수 값으로 설정하였다.
    
- **transport**
    
    이동 수단은 향후 확장 가능성을 고려하여 ENUM 대신 문자열 타입으로 설계하였다.
    
- **event_order**
    
    장소 이벤트와 이동 이벤트를 하나의 타임라인으로 표현하기 위한 공통 정렬 기준이다.
    
- **duration_time**
    
    이동 자체의 속성이 아닌,
    
    **일정 내에서 해당 이동 이벤트에 할당된 시간**을 의미한다.
    

---

### 기능적 역할

- 일정 상세 화면에서 **장소 → 이동 → 장소 흐름 표현**
- 이동 시간 포함 일정 검증 및 시간 충돌 방지
- AI 일정 생성/조정 시 이동 이벤트 단위 보정
- 일정 공유 시 이동 정보 시각화

---

### 설계 근거 요약

- 장소 이벤트와 이동 이벤트를 분리하여 **책임 명확화**
- 일정 흐름을 이벤트 단위로 모델링하여 UI·AI·공유 기능에 공통 활용
- 향후 지도 API, 경로 추천 API 연동에 유리한 구조

---

### 인덱스 목록

| 인덱스명 | 컬럼 | 유형 | 설계 이유 |
| --- | --- | --- | --- |
| PK_itinerary_item_transports | id | PK | 이동 이벤트 식별 |
| idx_item_transports_item_id | itinerary_item_id | INDEX | 일정 항목별 이동 이벤트 조회 |
| idx_item_transports_item_order | (itinerary_item_id, event_order) | INDEX | 일정 내 이벤트 순서 정렬 |

## 29. `chat_message_reads` 테이블 정의

### 테이블 설명

`chat_message_reads` 테이블은

채팅방 내 **각 메시지에 대해 사용자별 읽음 상태를 관리**하기 위한 테이블이다.

하나의 메시지(`chat_messages`)에 대해 유저별 읽음 상태를 기록함으로서 메세지별 읽음처리를 지원한다.

---

### 컬럼 목록

| 컬럼명 | 데이터 타입 | NULL 허용 | PK / FK | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | PK | 메시지 읽음 레코드를 식별하는 기본 키 |
| participants_id | BIGINT | NOT NULL | FK (chat_participants.participants_id) | 메시지를 읽은 채팅방 참여자 |
| message_id | BIGINT | NOT NULL | FK (chat_messages.id) | 읽은 대상 메시지 |
| read_at | DATETIME | NOT NULL |  | 메시지를 읽은 시각 |

---

### PK / FK 관계 설명

- `id`
    - 메시지 읽음 이벤트를 식별하기 위한 단일 PK
- `participants_id`
    - 채팅방 참여자 단위로 읽음 상태를 관리하기 위해 `chat_participants` 참조
- `message_id`
    - 읽음 대상이 되는 채팅 메시지

---

### 컬럼 설계 이유

- **participants_id (NOT NULL)**
    
    단순 사용자(user)가 아니라
    
    **“어떤 채팅방의 어떤 참여자”** 기준으로 읽음 상태를 관리하기 위해
    
    `chat_participants`를 참조하도록 설계하였다.
    
- **message_id (NOT NULL)**
    
    읽음 처리는 메시지 단위로 이루어지므로 필수 값으로 설정하였다.
    
- **read_at**
    
    단순 읽음 여부(Boolean)가 아니라
    
    실제 읽은 시점을 기록하여
    
    추후 “언제 읽었는지” 표시나 분석 확장을 가능하게 한다.
    

---

### 기능적 역할

- 메시지별 **읽은 인원 수 계산 → 메시지별로 안읽음 숫자 표시**

---

### 설계 근거 요약

- 메시지와 사용자 간 **N:M 관계**를 명확히 분리하여 관리
- 읽음 상태를 독립 테이블로 분리함으로써 메시지 테이블 비대화 방지
- 사용자별 읽음 처리, 메시지별 읽음 수 집계 모두 유연하게 대응 가능