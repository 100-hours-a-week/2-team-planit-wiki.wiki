API 설계
https://docs.google.com/spreadsheets/d/1piMuSnazdPRsG4V_kLcYimDGz1uQqhjpvcoxWEU_TlE/edit?gid=1878554884#gid=1878554884

아래는 **팀 위키에 그대로 붙여도 되는 “REST API Best Practice(스스로 정리 문서)” 템플릿**이야.
(과제 요구사항에 있는 “왜 GET/POST/PUT/PATCH를 썼는지”, “요청/응답에 뭐가 필요했는지”, “시나리오/페이징/정렬/필터링”까지 포함해서 구성했어.)

---

# REST API 설계 Best Practice (우리 프로젝트 기준)

## 1. 설계 목표

우리 서비스는 **여행 생성 → AI 일정 생성 → 채팅 → 커뮤니티 공유 → 알림** 흐름을 가진다.
따라서 API는 아래 목표를 만족하도록 설계한다.

* **리소스 중심**(명사)으로 URI를 구성한다.
* 동작은 URI가 아니라 **HTTP Method로 표현**한다.
* 클라이언트는 화면 흐름이 아니라, **도메인 리소스를 조합해서 시나리오를 구성**한다.
* 조회 성능을 위해 목록 API는 **페이징/정렬/필터링 규칙**을 제공한다.
* 에러는 일관된 구조로 응답하여 프론트에서 공통 처리 가능하게 한다.

---

## 2. URI 규칙

### 2.1 리소스는 복수형 명사

* ✅ `/trips`, `/posts`, `/groups`
* ❌ `/createTrip`, `/getPosts`

### 2.2 계층은 “상위 → 하위 리소스”

* ✅ `/trips/{tripId}/itinerary`
* ✅ `/posts/{postId}/comments`

### 2.3 ‘행위’가 불가피하면 명사형 sub-resource로 제한

* ✅ `/trips/{tripId}/itinerary/regenerate` (재생성 “요청” 리소스)
* ✅ `/notifications/read-all` (일괄 처리 리소스)

---

## 3. HTTP Method 사용 기준 (면접 답변용으로 바로 써도 됨)

### 3.1 GET (조회)

* 서버 상태를 바꾸지 않는 조회
* 예: 여행 상세 조회, 일정 결과 조회, 채팅 메시지 조회

### 3.2 POST (생성 / 처리 요청)

* 새 리소스 생성
* 또는 **“서버에서 처리해야 하는 요청”** (AI 생성/재생성 같이 비동기/계산성 작업 포함)
* 예: 여행 생성, AI 일정 생성, AI 일정 재생성 요청

### 3.3 PATCH (부분 수정)

* 기존 리소스 일부 필드만 변경
* 예: `PATCH /users/me` 닉네임/프로필만 바꾸기, `PATCH /trips/{tripId}` 여행 정보 일부 수정

### 3.4 PUT (전체 교체)

* 클라이언트가 리소스 전체 상태를 알고 있고, **전체를 통째로 교체**할 때
* 우리 프로젝트는 **부분 수정이 많아 PATCH 중심**으로 설계 (PUT은 “전체 저장/덮어쓰기”가 필요한 경우에만)

### 3.5 DELETE (삭제)

* 리소스 삭제(대부분 Soft Delete라도 API는 DELETE로 표현 가능)
* 예: 여행 삭제, 임시저장 삭제, 회원 탈퇴

---

## 4. Request 설계 원칙

### 4.1 조회 조건은 Query, 그 외는 Body

* 목록 조회(검색/정렬/페이징)는 Query

  * `GET /posts?page=0&size=20&sort=LATEST&keyword=도쿄`
* 생성/수정은 Body(JSON)

> (너희 프로젝트에서 “쿼리 말고 body로 줘야 해” 같은 요구가 있으면, **그 API는 POST/PATCH로 바꿔서 Body를 받는 설계**로 정리하면 된다.)

### 4.2 필수/선택 필드 명확히

* 문서에 “필수/선택”을 명시한다.
* 프론트 validation + 서버 validation 둘 다 전제한다.

---

## 5. Response 설계 원칙

### 5.1 공통 성공 응답

```json
{
  "message": "success_message_code",
  "data": {}
}
```

* `message`는 프론트/모바일에서 공통 처리 가능한 **고정 코드**로 사용
* `data`는 성공 결과 payload

### 5.2 공통 에러 응답

```json
{
  "message": "error_message_code",
  "error": {
    "code": "DOMAIN_ERROR_CODE",
    "details": "optional detail"
  }
}
```

* `message`: 사용자에게 보여줄 수 있는 수준의 에러 메시지 키
* `error.code`: 서버 내부적으로 분기하기 쉬운 코드 (예: `TRIP_NOT_FOUND`)
* `details`: 디버깅용 (운영에서는 숨기거나 축소 가능)

---

## 6. 상태 코드 사용 규칙

* `200 OK` : 조회/수정 성공
* `201 Created` : 생성 성공
* `204 No Content` : 삭제 성공(응답 본문 없음)
* `400 Bad Request` : 유효성 실패 / 잘못된 값
* `401 Unauthorized` : 인증 실패
* `403 Forbidden` : 권한 없음
* `404 Not Found` : 리소스 없음
* `409 Conflict` : 중복, 상태 충돌 (닉네임 중복 등)
* `500 Internal Server Error` : 서버 오류

---

## 7. 페이징 / 정렬 / 필터링 규칙

### 7.1 페이징

* `page`(0부터), `size` 사용
* 응답에 `pageInfo` 포함 권장

```json
{
  "message": "posts_retrieved",
  "data": {
    "items": [],
    "pageInfo": {
      "page": 0,
      "size": 20,
      "totalElements": 132,
      "totalPages": 7
    }
  }
}
```

### 7.2 정렬

* `sort` 값은 Enum으로 제한 (LATEST, LIKE, COMMENT 등)
* 서버는 허용된 값만 처리 (잘못된 값은 400)

### 7.3 필터링

* 지역/타입/기간 같은 조건은 Query로 통일
* 조건이 복잡해져 Query 길이가 길어지면 → POST 검색 API로 분리 가능

---

## 8. 인증/인가 규칙 (우리 프로젝트 기준)

* 로그인 성공 시 Access Token 발급
* 인증이 필요한 API는 토큰 기반으로 사용자 식별
* 권한 체크는 서버에서 수행 (클라 신뢰 X)
* “작성자만 수정/삭제 가능” 같은 정책은 403으로 통일

> (너가 말했던 것처럼 **리프레시 토큰 미사용**이면, “Access Token 만료 시 재로그인” 정책도 문서에 적어두면 설득력 좋아짐.)

---

## 9. 우리 프로젝트에서 자주 나오는 설계 의사결정 예시

### 9.1 “왜 AI 일정 생성은 POST인가?”

* 일정은 단순 CRUD가 아니라 **AI가 계산해서 결과를 생성**하는 처리 요청
* 따라서 “리소스 생성 + 서버 처리 요청” 성격 → POST가 적합

### 9.2 “왜 내 정보 수정은 PATCH인가?”

* 닉네임/프로필 같은 일부 필드만 수정
* 전체를 덮어쓰기(PUT)하면 누락 필드로 데이터가 초기화될 위험
* 부분 수정(PATCH)이 안전

### 9.3 “왜 join은 /groups/{groupId}/join 인가?”

* 그룹 참여는 “멤버십 생성”으로 볼 수 있음
* `POST /groups/{groupId}/members` 처럼 설계하면 더 REST스럽고 확장도 쉬움
  (초대코드가 필요하면 body에 `inviteCode` 포함)

---

## 10. 문서화 템플릿 (엔드포인트 작성 시)

* 기능 설명
* Method + Endpoint
* Request (path/query/body) + 필수/선택
* Response 예시 + 필드 설명
* 상태코드별 message
* 설계 근거(왜 이 method/구조인지)
