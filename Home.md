# ✈️ Triplan

### 프로젝트 기간: 2025.12.22 ~ 2026.03.24

### [서비스 바로가기](your-link)

[[figjam 링크](https://www.figma.com/board/ULOxQOtJAWVXUz3VhNapPU/2-team-figjam?node-id=0-1&t=QMCZPE4X3bkrRMRp-1)]
[[figma 링크](https://www.figma.com/design/1fulu9Sv5KZlG9a1KY7CUP/2-team-figma?node-id=7223-21707&t=gt0rXoGP2KkihMF3-1)]

<br>

## 목차

> * [프로젝트 소개](#프로젝트-소개)
> * [주요 기능](#주요-기능)
> * [팀원 소개](#팀원-소개)
> * [기술 스택](#기술-스택)
> * [개발 일정](#개발-일정)
> * [아키텍처 구조](#아키텍처-구조)
> * [API 명세서](#api-명세서)
> * [하위 위키 보기](#하위-위키-보기)

<br>

## 프로젝트 소개

* **이름**: Triplan
* **목표**:
  여행을 준비할 때 발생하는 **일정 결정 피로**를 줄이기 위해,
  최소한의 입력만으로 **AI가 Day 단위 여행 일정을 대신 결정해주는 여행 일정 생성 서비스**

<br>

## 주요 기능

### 1️⃣ 여행 일정 생성

* 여행 도시, 기간, 동행 유형 등 최소 정보 입력
* AI 기반 Day 단위 여행 일정 자동 생성

### 2️⃣ 일정 결과 확인

* Day별 장소 리스트 카드 제공
* 지도 기반 동선 시각화로 일정 타당성 확인

### 3️⃣ 일정 수정 (의도 기반)

* “이날 느슨하게”, “이동 줄이기” 등 선택형 수정
* 수정 시 일정 부분 재생성

### 4️⃣ 일정 버전 관리

* 일정 수정 이력 저장
* 이전 일정과 비교 및 되돌리기

<br>

## 팀원 소개

| 이름   | 역할    | 주요 업무                         |
| ---- | ----- | ----------------------------- |
| amy   | 백엔드   | 도메인 설계, API 설계, AI 연동, DB 모델링 |
| paul   | 백엔드   | 도메인 설계, API 설계, AI 연동, DB 모델링 |
| amy | 프론트엔드 | 사용자 플로우 설계, 일정 결과 UI 구현, 지도 기반 동선 시각화       |
| paul | 프론트엔드 | 사용자 플로우 설계, 일정 결과 UI 구현, 지도 기반 동선 시각화       |
| ari | 클라우드  | 인프라 구성, 배포 환경 설정              |
| jason | 클라우드  | 인프라 구성, 배포 환경 설정              |
| deus | AI    | AI 일정 생성 로직, 멀티 에이전트 설계       |

<br>

## 기술 스택

| 분류       | 기술                                   |
| -------- | ------------------------------------ |
| Frontend | React, TypeScript                    |
| Backend  | Spring Boot, JPA, MySQL              |
| AI       | OpenAI API, Prompt Engineering       |
| DevOps   | AWS EC2, RDS, Docker, GitHub Actions |
| 협업       | GitHub, Notion, Figma                |

<br>

## 개발 일정

| 기간            | 주요 작업             |
| ------------- | ----------------- |
| 12/22 ~ 01/4 | 서비스 기획, 기술 검토      |
| 01/05 ~ 01/18 | 설계 |
| 01/19 ~ 02/01 | MVP 개발  |
| 02/02 ~ 02/08 | 1차 배포 및 출시  |
| 02/09 ~ 03/01 | v2 업데이트 개발 |
| 03/02 ~ 03/08 | 2차 업데이트 |
| 03/09 ~ 03/22 | v3 업데이트 개발 |
| 03/23 ~ 03/26 | 문서 총 정리 |

<br>

## 아키텍처 구조

> Client
> → Backend (Trip / Itinerary / Version Domain)
> → AI Service
> → Database
> (※ 도식 이미지 첨부 예정)

<br>

## API 명세서

* [[Google Sheet](https://docs.google.com/spreadsheets/d/1piMuSnazdPRsG4V_kLcYimDGz1uQqhjpvcoxWEU_TlE/edit?gid=1878554884#gid=1878554884)](#)

<br>

## 하위 위키 보기

* [[Backend Wiki 바로가기](https://github.com/100-hours-a-week/2-team-serviceName-be/wiki/BE-%EB%A0%88%ED%8F%AC-%EC%9C%84%ED%82%A4)](#)
* [[frontend Wiki 바로가기](https://github.com/100-hours-a-week/2-team-serviceName-fe/wiki/FE-%EB%A0%88%ED%8F%AC-%EC%9C%84%ED%82%A4)](#)