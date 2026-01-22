- 설계 문서
[2단계 설계 : CI(지속적 통합) 파이프라인 구축 설계](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/Cloud-2%EB%8B%A8%EA%B3%84-%EC%84%A4%EA%B3%84-%E2%80%90-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84)

# 1. 구현 방식

## 🔻 공통 사항

### 알림 시스템 자동화

- 실시간 피드백 루프: 빌드 및 배포의 성공/실패 여부를 채널에 즉시 공유하여 장애 대응 시간을 단축하고, 실패 시 로그 확인 링크를 함께 전송하여 디버깅 효율을 높임.
- 디스코드 Webhook 활용: Slack 등 타 플랫폼 대비 완전 무료이며, 별도의 복잡한 API 권한 설정 없이 웹훅 URL 생성만으로 즉시 구현 가능한 높은 생산성을 고려함.

## 🔻 CI

### 아티팩트 보관 정책

- 별도의 아티팩토리(JFrog, Nexus 등)를 운영하지 않는 환경을 고려하여 GitHub Actions의 기본 저장 공간을 사용함.
    - `retention-days`를 7일로 설정해 불필요한 스토리지 비용을 방지하고 최신 빌드본 위주로 관리함.
- 성공한 빌드 결과물(JAR)은 배포 단계에서 그대로 재사용하도록 업로드함.

### 의존성 캐싱

- Gradle 라이브러리 등 매번 다운로드받는 의존성을 GitHub 캐시에 저장하여 전체 빌드 시간을 30% 이상 단축함.

### CI/CD 파일 분리

- 관심사 분리를 통해 전체 파이프라인의 가독성을 높이고 유지보수 효율을 극대화함.
- 실행 조건(Trigger)과 보안 권한을 단계별로 독립적으로 제어하여 시스템 운영의 안정성을 확보함.

## 🔻 CD

### 빌드 파일 재사용

- CD 단계에서 소스를 다시 빌드하지 않고 CI에서 검증 완료된 아티팩트를 다운로드하여 배포함. 빌드 환경 파편화를 방지하고 배포 속도를 높이는 핵심 전략임.

### 동적 보안 정책(IP Whitelisting)

- 고정되지 않은 GitHub Actions Runner의 IP를 배포 시점에만 AWS 보안 그룹(Security Group)에 일시적으로 추가하고, 작업 완료 후 즉시 제거함.
- 이를 통해 EC2의 SSH 및 서비스 포트를 상시 개방하지 않는 제로 트러스트 보안을 실현함.

### 무중단 배포 및 상태 확인(Health Check)

- 배포 직후 Spring Boot의 `/api/health` 에 헬스 체크 쿼리를 전송함. 정상 응답(200 OK)이 확인될 때까지 배포 완료를 보류하여 서비스 가용성을 보장함.

# 2. 구현 상세

[[Frontend - CICD](https://github.com/100-hours-a-week/2-team-planit-fe/tree/980e566c999a442a5057bbde35fd302b19a13782/.github/workflows)](https://github.com/100-hours-a-week/2-team-planit-fe/tree/980e566c999a442a5057bbde35fd302b19a13782/.github/workflows)

[[Backend - CICD](https://github.com/100-hours-a-week/2-team-planit-be/tree/64f5f6ba59f54d7b6f6acb3188e5be1870910b05/.github/workflows)](https://github.com/100-hours-a-week/2-team-planit-be/tree/64f5f6ba59f54d7b6f6acb3188e5be1870910b05/.github/workflows)

[[AI - CICD](https://github.com/100-hours-a-week/2-team-planit-ai/tree/45dae0b5a7b1d9b703ea3d6fa9140785bafbadea/.github/workflows)](https://github.com/100-hours-a-week/2-team-planit-ai/tree/45dae0b5a7b1d9b703ea3d6fa9140785bafbadea/.github/workflows)