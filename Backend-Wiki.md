# ✈️ Planit Backend Wiki

### [[서비스 바로가기]()](여기에_서비스_URL_삽입)

### [[Backend Repository](https://github.com/100-hours-a-week/2-team-serviceName-be)]
<br />

## 목차

> * [[개발 일정]()](#개발-일정)
> * [[컨벤션 룰]()](#컨벤션-룰)
> * [[트러블 슈팅]()](#트러블-슈팅)
> * [[ERD](https://www.erdcloud.com/d/NYSvZB9ddrYWwsXyB)](#ERD)
> * [[API](https://docs.google.com/spreadsheets/d/1piMuSnazdPRsG4V_kLcYimDGz1uQqhjpvcoxWEU_TlE/edit?gid=1878554884#gid=1878554884)](#API)
> * [[배포 환경 및 CI/CD 파이프라인]()](#배포-환경-및-CI/CD-파이프라인)
> * [[코드 품질 관리 도구]()](#코드-품질-관리-도구)

<br />

## 개발 일정

| 기간            | 주요 작업                |
| ------------- | -------------------- |
| 12/22 ~ 01/04 | 서비스 기획, 기술 검토     |
| 01/05 ~ 01/18 | 설계   |
| 01/19 ~ 02/01 | MVP 개발  |
| 02/02 ~ 02/08 | 1차 배포 및 출시 |
| 02/09 ~ 03/01 | v2 업데이트 개발   |
| 03/02 ~ 03/08 | 2차 업데이트          |
| 03/09 ~ 03/22 | v3 업데이트 개발          |
| 03/23 ~ 03/26 | 문서 총 정리   |

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드

#### EditorConfig 설정

| 설정 항목                    | 값     | 설명             |
| ------------------------ | ----- | -------------- |
| charset                  | utf-8 | 파일 인코딩 통일      |
| end_of_line              | lf    | OS 간 줄바꿈 차이 방지 |
| indent_style             | space | 탭 대신 공백 사용     |
| insert_final_newline     | true  | 파일 끝 개행 유지     |
| trim_trailing_whitespace | true  | 불필요한 공백 제거     |
| max_line_length          | 120   | 가독성 확보         |

---

### 2. CheckStyle 설정

| 항목         | 규칙                        |
| ---------- | ------------------------- |
| 클래스명       | PascalCase                |
| 변수명 및 메서드명 | camelCase                 |
| 상수명        | UPPER_SNAKE_CASE          |
| 패키지명       | 소문자 + dot 구분              |
| 탭 사용       | 금지                        |
| 줄 바꿈       | 중괄호는 같은 줄                 |
| 최대 라인 길이   | 120자                      |
| 제어문 블록 {}  | 생략 금지                     |
| 연산자 배치     | 연산자 앞뒤 공백 필수              |
| import 순서  | java → javax → org → 프로젝트 |
| 주석 스타일     | Javadoc 사용 권장             |

---

### 3. 커밋 메시지 컨벤션

**커밋 메시지는 `type: message` 형식을 따릅니다.**

| 타입       | 설명           |
| -------- | ------------ |
| build    | 빌드 설정 변경     |
| chore    | 설정 파일 수정     |
| content  | 데이터/문서 내용 수정 |
| docs     | 문서 작성 및 수정   |
| feat     | 기능 추가        |
| fix      | 버그 수정        |
| refactor | 리팩토링         |
| style    | 코드 스타일 수정    |
| test     | 테스트 코드       |
| deploy   | 배포 관련        |

#### 커밋 메시지 형식

```text
type: 제목 (#이슈번호)

본문 (선택 사항)
```

예시

```text
feat: 일정 버전 관리 도메인 추가 (#12)

일정 수정 이력을 관리하기 위한 ItineraryVersion 엔티티 추가
```

---

### 4. 추가 규칙

* PR 제목은 커밋 메시지 규칙을 따른다.
* 하나의 PR은 하나의 목적만 가진다.
* 모든 PR은 코드 리뷰 후 병합한다.

<br />

## 트러블 슈팅

* [[AI 응답 포맷 불일치로 인한 파싱 오류 해결]()](링크)
* [[일정 수정 시 기존 데이터 덮어쓰기 문제 해결]()](링크)
* [[N+1 문제 발생 및 Fetch Join 적용]()](링크)

<br />

## ERD

### 핵심 엔티티

* User
* Trip
* ItineraryVersion
* Day
* Place
* DecisionLog

> ERD 이미지 또는 링크 삽입
https://www.erdcloud.com/d/NYSvZB9ddrYWwsXyB

**설계 포인트**

* AI 결과를 덮어쓰지 않고 **버전 단위로 저장**
* 일정 수정 이력을 DecisionLog로 분리하여 개인화에 활용

<br />

## API
https://docs.google.com/spreadsheets/d/1piMuSnazdPRsG4V_kLcYimDGz1uQqhjpvcoxWEU_TlE/edit?gid=1878554884#gid=1878554884

1. **API 인증 흐름**

   * JWT 기반 인증
   * Access Token 기반 요청

2. **API 응답 규격**

```json
{
  "success": true,
  "data": {},
  "error": null
}
```

3. **에러 메시지 목록**

* 400: Invalid Request
* 401: Unauthorized
* 404: Resource Not Found
* 500: Internal Server Error

<br />

## 배포 환경 및 CI/CD 파이프라인

### 배포 환경

* AWS EC2
* AWS RDS (MySQL)
* Docker 기반 컨테이너 운영

### CI/CD 파이프라인

1. GitHub PR 생성
2. GitHub Actions 실행
3. 테스트 및 빌드
4. Docker 이미지 생성
5. EC2 자동 배포

<br />

## 코드 품질 관리 도구

| 도구                 | 역할          | 목적           |
| ------------------ | ----------- | ------------ |
| .editorconfig      | 코드 스타일 통일   | 협업 시 충돌 최소화  |
| Checkstyle         | 코드 규칙 검사    | 일관된 코드 품질 유지 |
| JaCoCo             | 테스트 커버리지 측정 | 테스트 신뢰도 확보   |
| Java Test Fixtures | 테스트 데이터 관리  | 반복 테스트 효율화   |
| SonarQube          | 정적 분석       | 잠재적 버그 사전 제거 |