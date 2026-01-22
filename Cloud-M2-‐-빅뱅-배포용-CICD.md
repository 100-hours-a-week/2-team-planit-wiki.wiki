- 설계 문서
[2단계 설계 : CI(지속적 통합) 파이프라인 구축 설계](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/Cloud-2%EB%8B%A8%EA%B3%84-%EC%84%A4%EA%B3%84-%E2%80%90-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84)

# 1. CI

## 🔻 구현 방식

### 아티팩트 보관 정책

- 별도의 아티팩토리(JFrog, Nexus 등)를 운영하지 않는 환경을 고려하여 GitHub Actions의 기본 저장 공간을 사용함. `retention-days`를 7일로 설정해 불필요한 스토리지 비용을 방지하고 최신 빌드본 위주로 관리함.
- 성공한 빌드 결과물(JAR)은 배포 단계에서 그대로 재사용하도록 업로드함.

### 의존성 캐싱

- Gradle 라이브러리 등 매번 다운로드받는 의존성을 GitHub 캐시에 저장하여 전체 빌드 시간을 30% 이상 단축함.

## 🔻 구현 상세