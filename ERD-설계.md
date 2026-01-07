ERD 설계 링크 : https://www.erdcloud.com/d/NYSvZB9ddrYWwsXyB
---
# 테이블 정의서 Database Table Definition

본 문서는 ERD에 포함된 **테이블**에 대해  
각 테이블이 **우리 서비스 흐름에서 왜 필요했는지**를 중심으로 정리한 문서입니다.

여행 생성 → 일정 결과 → 채팅 → 커뮤니티 공유 → 알림  
이라는 실제 사용자 시나리오를 기준으로 설계 의도를 설명합니다.

---

## users

### 테이블 설명
서비스를 사용하는 사용자 정보를 저장한다.

### 컬럼 정의

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | BIGINT | NOT NULL | PK | 사용자 ID |
| email | VARCHAR(255) | NOT NULL, UNIQUE |  | 로그인 이메일 |
| password | VARCHAR(255) | NOT NULL |  | 암호화 비밀번호 |
| nickname | VARCHAR(20) | NOT NULL, UNIQUE |  | 닉네임 |
| status | VARCHAR(20) | NOT NULL |  | 활성 상태 |
| created_at | DATETIME | NOT NULL |  | 생성 시각 |

### 설계 이유
- 모든 기능의 기준 주체가 되는 엔티티이므로 단일 users 테이블로 관리한다.
- 이메일과 닉네임은 사용자 식별에 직접 사용되므로 UNIQUE 제약을 둔다.

---

## groups

### 테이블 설명
같이 가기 여행을 구성하는 그룹 정보를 저장한다.

### 컬럼 정의

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | BIGINT | NOT NULL | PK | 그룹 ID |
| leader_id | BIGINT | NOT NULL | FK(users.id) | 그룹장 |
| name | VARCHAR(50) | NOT NULL |  | 그룹명 |
| created_at | DATETIME | NOT NULL |  | 생성 시각 |

### 설계 이유
- 여행은 개인이 아닌 그룹 단위로 관리되므로 별도 그룹 테이블이 필요하다.
- 그룹장 권한 판단을 위해 leader_id를 명시적으로 관리한다.

---

## group_members

### 테이블 설명
사용자와 그룹의 소속 관계를 저장한다.

### 컬럼 정의

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | BIGINT | NOT NULL | PK | 멤버 ID |
| group_id | BIGINT | NOT NULL | FK(groups.id) | 그룹 |
| user_id | BIGINT | NOT NULL | FK(users.id) | 사용자 |
| role | VARCHAR(20) | NOT NULL |  | 역할 |
| status | VARCHAR(20) | NOT NULL |  | 참여 상태 |

### 설계 이유
- 그룹 내 역할과 참여 상태를 관리해야 하므로 단순 FK가 아닌 중간 테이블을 둔다.
- 동일 그룹 중복 참여를 방지하기 위해 (group_id, user_id)에 UNIQUE 제약을 둔다.

---

## trips

### 테이블 설명
여행 정보 입력 결과로 생성되는 여행 단위 데이터이다.

### 컬럼 정의

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | BIGINT | NOT NULL | PK | 여행 ID |
| group_id | BIGINT | NOT NULL | FK(groups.id) | 그룹 |
| start_date | DATE | NOT NULL |  | 시작일 |
| end_date | DATE | NOT NULL |  | 종료일 |
| concept | VARCHAR(50) |  |  | 여행 컨셉 |
| created_at | DATETIME | NOT NULL |  | 생성 시각 |

### 설계 이유
- 일정, 채팅, 일정 공유의 기준이 되는 핵심 컨텍스트이므로 분리한다.
- 여행은 항상 그룹에 속하므로 group_id FK를 사용한다.

---

## itinerary_items

### 테이블 설명
여행 일정 결과를 구성하는 개별 일정 단위이다.

### 컬럼 정의

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | BIGINT | NOT NULL | PK | 일정 ID |
| trip_id | BIGINT | NOT NULL | FK(trips.id) | 여행 |
| day | INT | NOT NULL |  | 여행 일차 |
| time | TIME |  |  | 시간 |
| place | VARCHAR(100) |  |  | 장소 |
| memo | TEXT |  |  | 메모 |

### 설계 이유
- 일정 수정/정렬이 잦아 최소 단위로 분리하여 관리한다.

---

## posts

### 테이블 설명
커뮤니티 게시글의 공통 정보를 저장한다.

### 컬럼 정의

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | BIGINT | NOT NULL | PK | 게시글 ID |
| author_id | BIGINT | NOT NULL | FK(users.id) | 작성자 |
| board_type | VARCHAR(20) | NOT NULL |  | 게시판 타입 |
| title | VARCHAR(100) | NOT NULL |  | 제목 |
| content | TEXT | NOT NULL |  | 내용 |
| created_at | DATETIME | NOT NULL |  | 작성 시각 |

### 설계 이유
- 게시판 유형은 다르지만 UI/동작 흐름이 동일하므로 단일 테이블로 관리한다.

---

## comments

### 테이블 설명
게시글에 작성된 댓글 정보를 저장한다.

### 컬럼 정의

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | BIGINT | NOT NULL | PK | 댓글 ID |
| post_id | BIGINT | NOT NULL | FK(posts.id) | 게시글 |
| author_id | BIGINT | NOT NULL | FK(users.id) | 작성자 |
| content | TEXT | NOT NULL |  | 댓글 |
| created_at | DATETIME | NOT NULL |  | 작성 시각 |

### 설계 이유
- 댓글은 게시글에 종속되므로 post_id FK로 관계를 명확히 한다.

---

## post_likes

### 테이블 설명
게시글 좋아요 정보를 저장한다.

### 컬럼 정의

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | BIGINT | NOT NULL | PK | 좋아요 ID |
| post_id | BIGINT | NOT NULL | FK(posts.id) | 게시글 |
| user_id | BIGINT | NOT NULL | FK(users.id) | 사용자 |

### 설계 이유
- 동일 사용자의 중복 좋아요를 방지하기 위해 복합 UNIQUE 제약을 둔다.

---

## images

### 테이블 설명
게시글에 첨부된 이미지 정보를 저장한다.

### 컬럼 정의

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | BIGINT | NOT NULL | PK | 이미지 ID |
| post_id | BIGINT | NOT NULL | FK(posts.id) | 게시글 |
| image_url | VARCHAR(255) | NOT NULL |  | 이미지 경로 |

---

## notifications

### 테이블 설명
서비스 내 이벤트 알림 정보를 저장한다.

### 컬럼 정의

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | BIGINT | NOT NULL | PK | 알림 ID |
| user_id | BIGINT | NOT NULL | FK(users.id) | 수신자 |
| type | VARCHAR(30) | NOT NULL |  | 알림 타입 |
| ref_id | BIGINT |  |  | 원본 ID |
| message | VARCHAR(255) | NOT NULL |  | 메시지 |
| is_read | BOOLEAN | NOT NULL |  | 읽음 여부 |
| created_at | DATETIME | NOT NULL |  | 생성 시각 |

### 설계 이유
- 다양한 이벤트를 단일 알림 테이블로 관리해 조회 흐름을 단순화한다.

---

## keyword_subscriptions

### 테이블 설명
사용자가 등록한 키워드 알림 정보를 저장한다.

### 컬럼 정의

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | BIGINT | NOT NULL | PK | 키워드 ID |
| user_id | BIGINT | NOT NULL | FK(users.id) | 사용자 |
| keyword | VARCHAR(50) | NOT NULL |  | 키워드 |

### 설계 이유
- 동일 키워드 중복 등록을 방지하기 위해 (user_id, keyword)에 UNIQUE 제약을 둔다.

---

## chat_rooms

### 테이블 설명
채팅방 정보를 저장한다.

### 컬럼 정의

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | BIGINT | NOT NULL | PK | 채팅방 ID |
| trip_id | BIGINT | NOT NULL | FK(trips.id) | 여행 |

---

## chat_room_members

### 테이블 설명
채팅방 참여자를 관리한다.

### 컬럼 정의

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | BIGINT | NOT NULL | PK | 참여 ID |
| room_id | BIGINT | NOT NULL | FK(chat_rooms.id) | 채팅방 |
| group_member_id | BIGINT | NOT NULL | FK(group_members.id) | 멤버 |

---

## chat_messages

### 테이블 설명
채팅 메시지 정보를 저장한다.

### 컬럼 정의

| 컬럼명 | 타입 | 제약조건 | PK/FK | 설명 |
|---|---|---|---|---|
| id | BIGINT | NOT NULL | PK | 메시지 ID |
| room_id | BIGINT | NOT NULL | FK(chat_rooms.id) | 채팅방 |
| sender_id | BIGINT | NOT NULL | FK(users.id) | 발신자 |
| content | TEXT | NOT NULL |  | 메시지 |
| created_at | DATETIME | NOT NULL |  | 전송 시각 |

### 설계 이유
- 메시지는 대량 생성되므로 채팅방과 분리해 관리한다.
