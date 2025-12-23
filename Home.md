# ✈️ Triplan

### 프로젝트 기간: 2025.12.22 ~ 2026.03.24

### [[서비스 바로가기](https://chatgpt.com/g/g-p-6948df7064048191b6a13edee2c39c9e/c/your-link)](your-link)

<br>

## 목차

> * [[프로젝트 소개](https://chatgpt.com/g/g-p-6948df7064048191b6a13edee2c39c9e/c/694a2272-c19c-8322-a118-65c064c99114#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%86%8C%EA%B0%9C)](#프로젝트-소개)
> * [[주요 기능](https://chatgpt.com/g/g-p-6948df7064048191b6a13edee2c39c9e/c/694a2272-c19c-8322-a118-65c064c99114#%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5)](#주요-기능)
> * [[팀원 소개](https://chatgpt.com/g/g-p-6948df7064048191b6a13edee2c39c9e/c/694a2272-c19c-8322-a118-65c064c99114#%ED%8C%80%EC%9B%90-%EC%86%8C%EA%B0%9C)](#팀원-소개)
> * [[기술 스택](https://chatgpt.com/g/g-p-6948df7064048191b6a13edee2c39c9e/c/694a2272-c19c-8322-a118-65c064c99114#%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)](#기술-스택)
> * [[개발 일정](https://chatgpt.com/g/g-p-6948df7064048191b6a13edee2c39c9e/c/694a2272-c19c-8322-a118-65c064c99114#%EA%B0%9C%EB%B0%9C-%EC%9D%BC%EC%A0%95)](#개발-일정)
> * [[아키텍처 구조](https://chatgpt.com/g/g-p-6948df7064048191b6a13edee2c39c9e/c/694a2272-c19c-8322-a118-65c064c99114#%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EA%B5%AC%EC%A1%B0)](#아키텍처-구조)
> * [[API 명세서](https://chatgpt.com/g/g-p-6948df7064048191b6a13edee2c39c9e/c/694a2272-c19c-8322-a118-65c064c99114#api-%EB%AA%85%EC%84%B8%EC%84%9C)](#api-명세서)
> * [[하위 위키 보기](https://chatgpt.com/g/g-p-6948df7064048191b6a13edee2c39c9e/c/694a2272-c19c-8322-a118-65c064c99114#%ED%95%98%EC%9C%84-%EC%9C%84%ED%82%A4-%EB%B3%B4%EA%B8%B0)](#하위-위키-보기)

<br>

## 프로젝트 소개

* **이름**: Planit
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
| 수민   | 백엔드   | 도메인 설계, API 설계, AI 연동, DB 모델링 |
| 팀원 A | 프론트엔드 | 사용자 플로우 설계, 일정 결과 UI 구현       |
| 팀원 B | 프론트엔드 | 지도 기반 동선 시각화                  |
| 팀원 C | 클라우드  | 인프라 구성, 배포 환경 설정              |
| 팀원 D | AI    | AI 일정 생성 로직, 멀티 에이전트 설계       |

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
| 01/06 ~ 01/19 | 기획 및 요구사항 정의      |
| 01/20 ~ 01/26 | IA 설계 및 API·DB 설계 |
| 01/27 ~ 02/23 | v1 개발 (일정 생성/조회)  |
| 02/24 ~ 03/09 | v2 개발 (수정/버전 관리)  |
| 03/10 ~ 03/28 | v3 개발 (개인화 및 고도화) |

<br>

## 아키텍처 구조

> Client
> → Backend (Trip / Itinerary / Version Domain)
> → AI Service
> → Database
> (※ 도식 이미지 첨부 예정)

<br>

## API 명세서

* [[Google Sheet](https://chatgpt.com/g/g-p-6948df7064048191b6a13edee2c39c9e/c/694a2272-c19c-8322-a118-65c064c99114#)](#)

<br>

## 하위 위키 보기

* [[Frontend Wiki 바로가기](https://chatgpt.com/g/g-p-6948df7064048191b6a13edee2c39c9e/c/694a2272-c19c-8322-a118-65c064c99114#)](#)
* [[Backend Wiki 바로가기](https://chatgpt.com/g/g-p-6948df7064048191b6a13edee2c39c9e/c/694a2272-c19c-8322-a118-65c064c99114#)](#)