# 2단계 설계 - CI(지속적 통합) 파이프라인 구축 설계

# 기본 정보

- 개발 기간: 3개월, 2025.12.22 (월) - 2026.03.26 (목)
- 개발 인원: 총 5명 (풀스택 2, 인프라 2, AI 1)

- 서버 구성
    - 단일 AWS EC2, T4g.medium 인스턴스
        - Caddy(WS), Spring Boot(WAS), MySQL(DB), MongoDB(DB)
    - RunPod Serverless
        - AI Custom Model

<img width="2816" height="1536" alt="아키텍처 다이어그램 2-1" src="https://github.com/user-attachments/assets/b4f87ff3-077c-4829-8780-34ad8d94ddf0" />




- 가정
    - 서버 아키텍처는 1차 설계 구조에서 바뀌지 않는다.
    - 서버 아키텍처는 v3 업데이트 개발 과정에서 수정/확장된다. 따라서 현재의 CD 과정은 v2 업데이트 완료까지 적용된다.
- 기간
    - 2026.02.09 - 2026.03.08 (4주)
    - 1차 배포 후 v2 업데이트 기간부터 v2 업데이트 완료까지
---
# CI 도입 배경

- 문제 상황
    - 기존 V1 배포에서는 빠른 기능 검증을 목표로 빅뱅 배포 방식을 선정하였다. 그러나 빅뱅 배포 특성상 배포 시점에 여러 변경 사항이 한 번에 반영되기 때문에, 기능 추가와 수정이 누적될수록 통합 과정에서의 리스크가 증가할 수 있다.
    - 또한 배포 버전과 개발 버전의 관리가 어려워, 어떤 변경 사항이 어떤 시점의 배포에 포함되었는지 추적하기 힘들고 문제 발생 시 원인 파악이 지연될 수 잇다.
- 원인
    - 백엔드 개발 인원이 2명인 상황에서 각 개발자의 개별 변경은 로컬 환경에서 검증하더라도 여러 변경 사항이 통합된 상태에서 발생하는 빌드 오류나 기능 간 충돌은 배포 시점에 확인될 가능성이 있다.
    - 이 경우 문제가 발생하면, 어떤 변경에서 원인이 시작되었는지를 추적하는 데 추가적인 시간이 소요될 수 있다.
- 해결 방안
    - 이러한 상황을 사전에 예방하기 위해, 배포 시점에 한 번에 검증하는 방식이 아니라 코드 변경이 발생할 때마다 통합 가능 여부를 자동으로 확인할 수 있는 CI 도입이 필요하다고 판단하였다.
    - CI를 통해 빌드 및 기본적인 검증을 수행함으로써, 빅뱅 배포 환경에서도 통합 리스크를 사전에 분산시키고 검증 비용을 줄이고자 한다.


***

# CI 도구 선정 - Github Actions

- 도구 비교
    - 팀에서 형상 관리 도구를 github로 하기로 하여 github 연계가 가능한 도구들 위주로 비교 진행

비교 항목 | GitHub Actions | Jenkins | Travis CI | Azure Pipelines | Circle CI
-- | -- | -- | -- | -- | --
GitHub 연계 방식 | GitHub 내장 CIPR·커밋 이벤트와 기본 통합 | Webhook 및 GitHub 플러그인 설정 필요 | GitHub OAuth 연동 기반 | GitHub OAuth 연동 기반 | GitHub OAuth 연동 기반
CI 트리거 구성 | push, pull_request 등 이벤트 기반 | Job 및 트리거를 별도 설정 | 기본 push/PR 트리거 제공 | 기본 push/PR 트리거 제공 | 기본 push/PR 트리거 제공
설정 관리 방식 | YAML 기반 워크플로 파일 | Jenkinsfile(Groovy) | .travis.yml 파일 | YAML 기반 파이프라인 설정 | .circleci/config.yml 설정 파일
산출물 관리 | CI 실행 결과를 아티팩트로 저장, 보관 기간 설정 가능500MB까지 무료 | 아티팩트 보관 가능하나, 스토리지 직접 관리 필요 | 기본 아티팩트 업로드 지원 서비스 이용 시 무제한 | 아티팩트 저장 및 보관 정책 설정 가능 | 아티팩트 및 워크스페이스 저장 지원
초기 도입 부담 | 별도 인프라 없이 즉시 사용 가능 | CI 서버 및 러너 인프라 구축 필요 | SaaS 기반으로 간단 | Azure 계정 필요, 비교적 간단한 초기 도입 | SaaS 기반, 초기 설정 간단
유지보수 난이도 | 낮음(GitHub 관리형) | 높음(서버, 플러그인 관리) | 낮음 | 중간(Azure 리소스 관리 필요) | 낮음(관리형 서비스)
비용 | 월 2,000분 무료추가 $0.008 / 분저장소 : 500MB까지 무료 | 오픈 소스,인프라 비용 직접 부담 | 월 $13.75저장소 : 무료 | 월 1,800분 무료 (공개 프로젝트 무제한) | 월 6,000 크레딧 무료

- GitHub Actions
    
    GitHub에 내장된 CI 도구로, PR·커밋 이벤트와 자연스럽게 연계된다. 별도 인프라 없이 즉시 사용 가능하다. 
    
- Jenkins
    
    높은 자유도와 확장성을 제공하는 CI 서버 기반 도구로, 복잡한 파이프라인 구성에 적합하다. 다만 서버 및 플러그인 관리가 필요해 프로젝트 규모 대비 운영 부담이 크다.
    
- Travis CI
    
    GitHub와 연계되는 SaaS형 CI 도구로 설정이 단순하다. 기본적인 CI 구성에는 적합하지만, 유료 중심의 비용 구조로 인해 활용에 제약이 있다.
    
- Azure Pipelines
    
    Microsoft Azure에서 제공하는 CI/CD 도구로, GitHub와 연계하여 PR·커밋 기반 CI 구성이 가능하다. 엔터프라이즈 환경과 Azure 서비스와의 연동에는 강점이 있으나, Azure 계정 및 리소스 관리가 필요해 본 프로젝트 규모에서는 다소 과한 선택지로 판단된다.
    
- CircleCI
    
    SaaS형 CI 도구로 빠른 빌드 속도와 병렬 처리에 강점을 가진다. GitHub 연동이 간편하고 설정이 직관적이지만, 크레딧 기반 비용 모델과 별도 플랫폼 관리가 필요해 GitHub 중심 워크플로우를 유지하기에는 적합하지 않다고 판단하였다.

- **도구 선정 및 이유**
    - 팀 내에서 GitHub를 형상 관리 도구로 사용하므로, GitHub와 연계되는 CI 도구가 필요했다.
    - GitHub Actions는 별도 연동 설정 없이 PR·커밋 이벤트 기반 CI를 구성할 수 있으며, YAML 기반 설정 파일을 저장소 내에서 관리할 수 있어 CI 설정 또한 코드와 함께 관리하기 용이하다.
    - 또한 별도의 CI 인프라 구축이 필요 없어 초기 도입과 유지보수 부담이 낮고, 프로젝트 규모에 적합한 비용 구조를 가진다.
    - CI 실행 산출물 역시 일정 기간만 보관하도록 설정하면 기본 제공되는 저장 용량 500MB 내에서 관리가 가능하여, 추가 비용 없이 운영할 수 있다고 판단하였다.


***

# CI 파이프라인 설계

## 전체 파이프라인
<img width="522" height="1012" alt="제목 없는 다이어그램 drawio (3)" src="https://github.com/user-attachments/assets/ab38b7c2-eb7a-43fe-941d-034ba0716dac" />



## 브랜치 전략  및 트리거 정책

**GitHub Flow를 기본으로 하되, 통합 검증을 위한 develop 브랜치를 포함한 하이브리드 전략**을 적용

- main
    - 항상 동작 가능한 기준 브랜치
    - 직접 push 금지
    - develop에서 검증 완료된 변경 사항만 PR을 통해 병합
- develop
    - 여러 기능을 통합하여 지속적인 통합 및 검증을 수행하는 브랜치
    - 기능 간 충돌 및 통합 이슈를 사전에 확인하는 완충 구간 역할
    - 직접 push 금지
    - feature/* 브랜치의 병합 대상
- feature/*
    - 개별 기능 개발을 위한 브랜치
    - 기능 단위로 생성 및 작업 후 PR을 통해 develop에 병합
    

**브랜치 보호 전제**

- develop, main 브랜치는 직접 push 금지
- 모든 변경 사항은 Pull Request를 통해서만 병합
- main 브랜치는 병합 시점에 최신 상태를 반드시 포함하도록 up-to-date를 강제
    - 최신 기준 브랜치 기준으로 Required Checks 재통과 후 병합 가능

트리거 정책

구분 | 트리거 | 실행 단계 | 목적
-- | -- | -- | --
feature/* → develop | Pull Request 생성 및 커밋 변경 | 정적 분석 → 빌드 → 테스트 | 병합 전 기본 안정성 및 기능 단위 검증
develop | push(merge) | 정적 분석 → 빌드 → 테스트 | PR 이후 생긴 변경 사항과 통합 검증
develop → main | Pull Request 생성 및 커밋 변경 | 정적 분석 → 빌드 → 테스트 → 품질/보안 검증 →산출물 저장 | main 반영 전 최종 통합 안정성 검증


## 브랜치 전략 선정 과정

- Git flow 방식
    - main, develop, feature, release, hotfix 등 여러 브랜치를 두고 단계별로 관리, 안정성이 높음
    - 더 많은 제어와 복잡성을 가지고 있어 특정 기능이나 수정을 빠르게 배포해야 할 경우 등에서 유연성이 다소 떨어짐
- GitHub Flow 방식
    - main과 feature 브랜치 중심으로 소규모 팀과 빠른 개발에 적합,
    - 테스트와 검증 절차를 거치지 않고 바로 main 브랜치로 Merge 되므로 위험성이 있음

- **GitHub Flow 기반 + develop 브랜치를 포함한 하이브리드 브랜치 전략 선정**
    - 우리 팀 규모와 개발 기간을 고려했을 때, release, hotfix 등을 포함한 Git Flow는 운영 복잡도 대비 얻는 이점이 크지 않다고 판단하였따.
    - 반면, GitHub Flow처럼 변경 사항을 곧바로 main에 통합하는 방식은 통합된 상태를 지속적으로 검증하는 구간이 없어, 여러 기능이 동시에 개발되는 상황에서 main의 안정성을 유지하기 어렵다고 보았다.
    - 이에 따라 브랜치 구조는 GitHub Flow를 기반으로 단순하게 유지하되, 여러 기능을 모아 통합 검증을 수행하는 완충 구간으로 develop 브랜치를 두어 안정성을 확보하고자 한다.
    - main 브랜치는 “항상 동작하는 기준선(안정 버전)”으로 유지하기 위해 아래 운영 정책을 적용한다.
        - main 직접 push 금지
        - 모든 작업은 feature/* 브랜치에서 수행 후 PR로 develop에 병합
        - develop에서 검증 완료된 변경 사항만 PR로 main에 병합
        - PR 병합 전 필수 검증 절차 적용
            - CI 빌드 및 테스트 통과
            - 코드 리뷰 승인(셀프 승인 불가)
    - 이를 통해 브랜치 운영은 단순하게 유지하면서도, 통합 단계에서의 품질 검증과 기준 버전 관리를 가능하게 하는 절충안을 선택하였다.

---

## CI 파이프라인 개요

```markdown
develop PR  → 정적 분석 → 빌드 → 테스트 → 검증 결과 저장

 main   PR  → 정적 분석 → 빌드 → 테스트 → 품질/보안검사 → Discord 알람 → 검증 결과 저장
```
### **1. 브랜치 역할에 따른 검증 강도 분리**

- CI 파이프라인은 변경 사항이 병합되는 **대상 브랜치의 역할**에 따라 수행하는 검증 단계와 강도를 다르게 구성하였다.
- 모든 변경에 동일한 수준의 CI를 적용하는 방식은 실행 시간이 불필요하게 증가하고 CI 비용 대비 효율이 떨어질 수 있다고 판단하였다.


### **2. 실행 비용 및 시간 제약 고려**

- GitHub Actions는 월 **2,000분의 무료 실행 시간**을 제공한다.
- PR 생성, 커밋 수정, 병합 과정에서 CI가 반복 실행되므로 모든 브랜치에 동일한 수준의 검증을 적용할 경우 불필요한 실행 시간 소모가 발생할 수 있다.
- **브랜치별로 필요한 검증 범위를 차등 적용**하여CI 실행 비용과 시간을 효율적으로 관리하고자 하였다.


### **3. 브랜치별 CI 수행 범위**

**develop 브랜치 - 경량 CI** 수행

- 기능 개발 결과가 지속적으로 통합되는 단계
- 목적
    - 빠른 피드백 제공
    - 통합 가능성 조기 확인
- 수행 CI
    - 정적 분석 → 빌드 → 테스트 → 산출물 저장

**main 브랜치 - 강화된 CI** 수행

- 실제 기준선(안정 버전)으로 관리되는 브랜치
- 목적
    - 병합 전 코드 품질과 안정성 보장
- 수행 CI
    - 정적 분석 → 빌드 → 테스트 → 품질/보안 분석 → 산출물 저장 → 디스코드 알람

--- 

## CI 파이프라인 단계별 설정

### **1. 정적 분석 단계**

저장소 | 수행 작업 | 사용 도구 | 검증 목적
-- | -- | -- | --
Backend | 정적 분석 수행 | PMD | 코드 규칙 위반 및 정적 분석으로 탐지 가능한 오류를 실행 전 단계에서 차단
Frontend | 정적 분석 수행 | ESLint | 코드 규칙 위반 및 정적 분석으로 탐지 가능한 오류를 실행 전 단계에서 차단
AI | 정적 분석 수행 | Ruff | 코드 규칙 위반 및 정적 분석으로 탐지 가능한 오류를 실행 전 단계에서 차단

도입 이유

- 코드 실행 이전에 소스 코드 자체를 검사하여 규칙 위반 및 명백한 오류를 조기에 탐지하기 위함.
- 개발자들의 코드리뷰 부담을 낮추기 위한 자동화된 정적 분석이 필요하다고 판단.

역할

- 코드 규칙 위반, 포맷 불일치, 오류 검사
- 실행 비용이 낮은 단계에서 빠른 실패 처리하여 CI흐름을 효율적으로 관리

**기대 효과**

- 문제가 있는 변경 사항을 빠르게 차단하여 CI 전체 실행 시간을 단축
- 리뷰 과정에서 반복되는 스타일·규칙 관련 피드백 부담 해소

사용 도구 비교 

- 백엔드 정적 분석 도구(PMD)

도구 | 가능한 작업 | 탐지 범위 | 실행 시간 특성
-- | -- | -- | --
Checkstyle | 코드 스타일, 네이밍, 포맷, 구조 규칙 검사 | 스타일·규칙 위반 | 매우 빠름
PMD | 코드 스멜, 불필요한 코드, 복잡도, 잠재 버그 | 로직 품질·가독성 | 빠름
SpotBugs | NPE 가능성, 리소스 누수, 스레드 이슈 | 실행 시 오류 가능성 | 보통
SonarQube | 버그, 코드 스멜, 보안 취약점, 중복 코드 | 종합 품질 지표 | 느림
Error Prone | 컴파일 시점 논리 오류 탐지 | 컴파일 단계 오류 | 보통
ArchUnit | 아키텍처 규칙 검증 | 구조·의존성 규칙 | 보통

PMD 선정 이유 

- CI 초기 탐색 단계에서는 빠른 실행을 통해 변경 사항에 대한 문제 여부를 신속히 판단하는 것이 중요하다고 보았고, 그 중에서 단순 코드 스타일 비교보다 코드 구조나 로직 상의 문제를 사전에 탐지 할 수 있는 PMD가 적합하다고 판단하였다.

---

- 프론트 정적 분석 도구(ESLint)

도구 | 가능한 작업 | 탐지 범위 | 실행 시간 특성
-- | -- | -- | --
ESLint | 문법 오류, 잠재 버그, React Hooks 규칙 위반, TypeScript 규칙 검사 | 로직 오류 · 코드 스멜 · 규칙 위반 | 매우 빠름
Prettier | 코드 포맷 정렬, 스타일 자동 수정 | 스타일 일관성 | 매우 빠름
TypeScript (tsc) | 타입 오류, 인터페이스 불일치, null/undefined 문제 | 타입 안정성 | 보통
Stylelint | 잘못된 CSS 문법, 중복 스타일, 금지 규칙 검사 | 스타일시트 규칙 위반 | 빠름
SonarQube | 코드 스멜, 버그, 보안 취약점, 중복 코드 | 종합 품질 지표 | 느림

ESLint 선정 이유

- CI 초기 탐색 단계에서는 빠른 실행을 통해 변경 사항에 대한 문제 여부를 신속히 판단하는 것이 중요하다고 보았고, 그 중에서 단순 스타일 검사보다는 문법 오류, 로직 오류, React 규칙 위반 등 실행 이전에 탐지 가능한 문제를 확인할 수 있는 정적 분석 도구가 필요하다고 판단하여 ESLint를 선정하였다.

---

- AI 정적 분석 도구(Ruff)

도구 | 분석 방식 | 가능한 작업 | 탐지 범위 | 실행 시간 특성
-- | -- | -- | -- | --
Ruff | AST 기반 정적 분석 | 문법 오류, 코드 스멜, 불필요한 코드, 일부 포맷 검사 | 로직 오류 · 코드 스멜 · 규칙 위반 | 매우 빠름
Flake8 | 규칙 기반 정적 분석 | 문법 오류, 스타일 위반, 간단한 코드 품질 검사 | 문법·스타일 위반 | 빠름
Black | 포맷 규칙 기반 | 코드 자동 포맷팅 | 스타일 일관성 | 매우 빠름
isort | 토큰 분석 | import 정렬 및 그룹화 | import 순서·구조 | 매우 빠름
mypy | 타입 시스템 분석 | 타입 오류, 함수 시그니처 불일치 | 타입 안정성 | 보통
Pylint | AST + 규칙 기반 | 코드 스멜, 설계 문제, 스타일, 오류 탐지 | 전반적 코드 품질 | 느림

- CI 초기 탐색 단계에서는 실행 비용이 낮고 빠르게 문제 여부를 판단할 수 있는 정적 분석 도구가 필요하다고 보았다.
- Ruff는 기존 Python 정적 분석 도구 대비 매우 빠른 실행 속도를 제공하면서도 폭넓은 규칙 기반 분석이 가능하여 선정하였다.

---

### **2. 빌드 단계**

저장소 | 수행 작업 | 사용 도구 | 검증 목적
-- | -- | -- | --
Backend | 컴파일 및 패키징 | Gradle | 컴파일/의존성 오류 조기 발견
Frontend | 번들링 및 빌드 산출물 생성 | Next | 브라우저 실행 가능 상태 검증
AI | 실행 환경 구성 및 기본 실행 검증 | pip/poetry | 런타임 오류 가능성 사전 확인

도입 이유

- 코드 변경이 실제 실행 환경에서 정상적으로 동작 가능한 상태인지 사전에 검증 필요
- 컴파일 오류, 의존성 누락, 설정 오류 등은 테스트 이전 단계에서 확인하는 것이 효율적

역할

- Backend: 컴파일 및 패키징을 통해 실행 가능한 애플리케이션 단위를 준비.
- Frontend: 정적 자원 번들링을 통해 브라우저 실행 가능 여부를 확인
- AI: 의존성 설치 및 실행 환경 구성을 통해 런타임 오류 가능성을 사전에 확인

기대 효과

- 실행 불가능한 코드가 main 브랜치에 병합되는 것을 방지.

---

### **3. 테스트 단계**

저장소 | 수행 작업 | 사용 도구 | 검증 목적
-- | -- | -- | --
Backend | 테스트 수행 | JUnit | 변경으로 인한 기능 회귀 조기 탐지
Frontend | 테스트 수행 | Jest | UI/로직 회귀 조기 탐지
AI | 테스트 수행 | pytest | API/로직 기본 동작 검증

도입 이유

- 컴파일 및 빌드를 통과하더라도 코드 변경이 기능과 주요 흐름을 깨뜨릴 가능성 존재

역할 

- 핵심 비즈니스 로직 및 주요 기능 검증

기대 효과

- 배포 시점에 발견될 수 있는 오류를 PR단계에서 사전에 차단

---

### **4. 보안/품질 분석 단계**

저장소 | 수행 작업 | 사용 도구 | 검증 목적
-- | -- | -- | --
공통 | 품질 분석 및 Quality Gate 평가 | SonarCloud | 결함·취약 패턴 사전 차단

도입 이유

- 빌드 및 테스트 만으로는 코드 수준의 품질 문제나 보안 취약 패턴을 충분히 검증하기 어려움.
- 배포되는 코드에 대해서는 보다 강화된 품질 기준이 필요

역할

- 정적 분석 기반의 품질 지표 및 보안 규칙을 평가한다.
- Quality Gate 결과를 main 브랜치 병합 여부 판단에 활용.

기대 효과

- 잠재적인 결함, 유지보수 리스크, 보안 취약 패턴을 사전에 탐지

---

### **5. 검증 결과 저장 단계**

저장소 | 저장 대상 | 사용 도구 | 목적
-- | -- | -- | --
공통 | 테스트 리포트, 분석 로그, 실행 로그 | GitHub Actions Artifacts | 실패 원인 분석 및 검증 이력 추적

도입 이유 

- GitHub Actions 기본 UI는 실행 로그 중심으로 설계되어 있어, 테스트 결과 리포트나 분석 산출물을 구조적으로 확인·비교하기 어려움.
- CI 실패 원인을 명확히 추적하기 위한 별도의 결과 보관 수단이 필요

역할

- CI 실행 과정에서 생성된 테스트 결과 및 분석 로그를 저장

기대 효과

- PR 단계에서 발생한 실패 원인을 빠르게 분석 가능
- 검증 이력을 기반으로 CI 문제를 추적 가능


---

### **6. CI 결과 알림 단계 (Discord)**

저장소 | 수행 작업 | 사용 도구 | 목적
-- | -- | -- | --
공통 | CI 실행 결과 알림 전송 | Discord Webhook | CI 결과 즉시 공유 및 대응 속도 향상

**도입 이유**

- CI 성공 실패 여부를 GitHub Actions 화면에 직접 접속해야만 확인할 수 있어, 문제 발생 시 인지 시점이 늦어질 수 있다.
- 특히 main 브랜치 CI는 검증 단계가 많아 실행 시간이 길기 때문에, 결과를 수동으로 확인하는 방식은 운영 효율이 떨어진다고 판단하였다.

**역할**

- main 브랜치 CI 실행 결과를 Discord 채널로 자동 전송
- 성공/실패 여부와 함께 GitHub Actions 실행 링크를 제공하여 로그 및 아티팩트로 빠르게 접근할 수 있도록 지원

**기대 효과**

- CI 실패를 즉시 인지하여 빠른 원인 분석 및 대응 가능
- CI 결과 공유를 자동화하여 팀 커뮤니케이션 비용 절감


---

# 파이프라인 구성 명세


### **1) CI 설정 파일 구조**

각 저장소는 .github/workflows/ci.yml 파일로 CI를 정의한다.

**주요 구성 요소**

- jobs: 저장소별 CI 작업 정의
- steps: 체크아웃 → 환경 세팅 → 정적 분석/빌드/테스트 → 보안/품질 검사→ 아티팩트 업로드
- if 조건: PR 대상 브랜치가 develop인지 main인지에 따라 보안/품질 검사 단계를 분기

**핵심 트리거 설정**

- PR 대상 브랜치가 **develop 또는 main**일 때 실행
- **develop 브랜치에 merge가 발생하는 경우** push 이벤트로 실행하여 통합 상태를 재검증
- PR에 커밋이 추가/수정되면 자동 재실행

---

### **2) 성공/실패 기준**

**성공 조건**

- 워크플로 내 실행된 모든 단계가 정상 종료(Exit code 0)
- 정적 분석에서 규칙 위반이 없을 것
- 빌드가 성공할 것
- 테스트가 성공할 것
- SonarCloud Quality Gate가 통과할 것

**실패 조건**

- 정적 분석, 빌드, 테스트 중 하나라도 실패하면 워크플로는 실패 처리
- SonarCloud Quality Gate가 실패하면 병합을 차단
- 위 조건 중 하나라도 충족하지 못하면 PR은 병합할 수 없다(Branch Protection의 Required Checks로 적용)

---

### **3) 캐시 적용 정책**

- 목적
    - 의존성 다운로드 시간을 단축하여 월 2,000분 제한 내에서 CI 효율 극대화
    - 반복 실행 시 가장 많은 시간을 소모하는 의존성 다운로드 단계의 실행 시간을 최소화하는 것을 목표

- Backend (Gradle)
    - 캐시 경로: ~/.gradle/caches, ~/.gradle/wrapper
    - key: ${{ runner.os }}-gradle
    
    ```yaml
          - name: Cache Gradle
            uses: actions/cache@v4
            with:
              path: |
                ~/.gradle/caches
                ~/.gradle/wrapper
              key: ${{ runner.os }}-gradle
    ```
    
- Frontend (npm)
    - 캐시 경로: ~/.npm
    - key: ${{ runner.os }}-npm
    
    ```yaml
          - name: Cache npm
            uses: actions/cache@v4
            with:
              path: ~/.npm
              key: ${{ runner.os }}-npm
    ```
    
- AI (pip)
    - 캐시 경로: ~/.cache/pip
    - key: ${{ runner.os }}-pip
    
    ```yaml
          - name: Cache pip
            uses: actions/cache@v4
            with:
              path: ~/.cache/pip
              key: ${{ runner.os }}-pip
    ```
    

---

### **4) 아티팩트 보관 정책**
- GitHub Actions Artifacts를 사용한다.
- 실행 산출물(JAR, dist 등)은 저장하지 않는다.
- 보관 대상은 검증 이력 중심으로 제한한다.
    - 정적 분석 결과(리포트/로그)
    - 테스트 결과 리포트
- 보관 기간은 GitHub Actions Artifacts 무료 저장 용량을 고려하여 7일으로 설정한다

```yaml
      - name: Upload Reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: frontend-analysis-test-${{ github.sha }}
          path: |
            reports/eslint-report.json
            coverage/**
            test-results/**
          retention-days: 7
```

---

### **5) CI 실패 알림 정책(Discord)**

- CI 종료 시 결과를 Discord 채널로 알림을 전송한다.
- 실행 결과와 Github Actions 실행 링크를 포함하여 빠른 접근이 가능하도록 한다.

```yaml
       - name: Send Discord Notification
        if: always()
        run: |
        STATUS="${{ job.status }}"
          if [ "$STATUS" = "success" ]; then
            MSG="CI 성공!"
          else
            MSG="CI 실패! <@&${{ secrets.DISCORD_ROLE_ID }}>"
          fi

          RUN_URL="https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }}"
          curl -H "Content-Type: application/json" \
               -X POST \
               -d "{\"content\": \"${MSG}\n[로그 확인하기](${RUN_URL})\"}" \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```

---

## 레포지토리별 ci.yml

백엔드 ci.yml

```yaml
name: CI - Backend

on:
  pull_request:
    branches: [develop, main]
  push:
    branches: [develop]

jobs:
  backend-ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "21"

      - name: Cache Gradle
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          cache-disabled: true

      - name: Static Analysis 
        run: ./gradlew pmdMain pmdTest --no-daemon

      - name: Build
        run: ./gradlew build --no-daemon -x test

      - name: Test
        run: ./gradlew test --no-daemon

      - name: SonarCloud Analysis
        if: github.event.pull_request.base.ref == 'main'
        uses: SonarSource/sonarcloud-github-action@v2
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        with:
          args: >
            -Dsonar.projectKey=${{ secrets.SONAR_PROJECT_KEY }}
            -Dsonar.organization=${{ secrets.SONAR_ORGANIZATION }}

      - name: Upload Reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: backend-analysis-test-${{ github.sha }}
          path: |
            build/reports/pmd/**
            build/test-results/**
          retention-days: 7
          
       - name: Send Discord Notification
        if: always()
        run: |
          STATUS="${{ job.status }}"
          if [ "$STATUS" = "success" ]; then
            MSG="CI 성공!"
          else
            MSG="CI 실패! <@&${{ secrets.DISCORD_ROLE_ID }}>"
          fi

          RUN_URL="https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }}"
          curl -H "Content-Type: application/json" \
               -X POST \
               -d "{\"content\": \"${MSG}\n🔗 [로그 확인하기](${RUN_URL})\"}" \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```

front ci.yml

```yaml
name: CI - Frontend

on:
  pull_request:
    branches: [develop, main]
  push:
    branches: [develop]

jobs:
  frontend-ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js 20
        uses: actions/setup-node@v4
        with:
          node-version: "20"

      - name: Cache npm
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-npm

      - name: Install Dependencies
        run: npm ci

      - name: Static Analysis
        run: |
          mkdir -p reports
          npx eslint . -f json -o reports/eslint-report.json

      - name: Build 
        run: npm run build

      - name: Test 
        run: npm test -- --ci

      - name: SonarCloud Analysis 
        if: github.event.pull_request.base.ref == 'main'
        uses: SonarSource/sonarcloud-github-action@v2
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        with:
          args: >
            -Dsonar.projectKey=${{ secrets.SONAR_PROJECT_KEY }}
            -Dsonar.organization=${{ secrets.SONAR_ORGANIZATION }}

      - name: Upload Reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: frontend-analysis-test-${{ github.sha }}
          path: |
            reports/eslint-report.json
            coverage/**
            test-results/**
          retention-days: 7
          
       - name: Send Discord Notification
        if: always()
        run: |
          STATUS="${{ job.status }}"
          if [ "$STATUS" = "success" ]; then
            MSG="CI 성공!"
          else
            MSG="CI 실패! <@&${{ secrets.DISCORD_ROLE_ID }}>"
          fi

          RUN_URL="https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }}"
          curl -H "Content-Type: application/json" \
               -X POST \
               -d "{\"content\": \"${MSG}\n[로그 확인하기](${RUN_URL})\"}" \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```

ai ci.yml

```yaml
name: CI - AI

on:
  pull_request:
    branches: [develop, main]
  push:
    branches: [develop]
jobs:
  ai-ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Cache pip
        uses: actions/cache@v4
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip

      - name: Install Dependencies
        run: pip install -r requirements.txt

      - name: Static Analysis
        run: |
          mkdir -p reports
          ruff check . --output-format json > reports/ruff-report.json

      - name: Test
        run: pytest -q --junitxml=reports/pytest-report.xml

      - name: SonarCloud Analysis
        if: github.event.pull_request.base.ref == 'main'
        uses: SonarSource/sonarcloud-github-action@v2
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        with:
          args: >
            -Dsonar.projectKey=${{ secrets.SONAR_PROJECT_KEY }}
            -Dsonar.organization=${{ secrets.SONAR_ORGANIZATION }}

      - name: Upload Reports 
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: ai-analysis-test-${{ github.sha }}
          path: reports/**
          retention-days: 7
          
      - name: Send Discord Notification
        if: always()
        run: |
          STATUS="${{ job.status }}"
          if [ "$STATUS" = "success" ]; then
            MSG="CI 성공!"
          else
            MSG="CI 실패! <@&${{ secrets.DISCORD_ROLE_ID }}>"
          fi

          RUN_URL="https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }}"
          curl -H "Content-Type: application/json" \
               -X POST \
               -d "{\"content\": \"${MSG}\n[로그 확인하기](${RUN_URL})\"}" \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```

