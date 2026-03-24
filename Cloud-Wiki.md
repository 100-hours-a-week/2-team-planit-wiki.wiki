# ✈️ Planit Cloud Wiki


## 🗓️ 개발 일정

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


## 📚 설계 및 구현 과정

### 클라우드 배포 설계

[1단계 설계 : Big Bang 방식 수작업 배포 설계](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/Cloud-1%EB%8B%A8%EA%B3%84-%EC%84%A4%EA%B3%84-%E2%80%90-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84)

[2단계 설계 : CI(지속적 통합) 파이프라인 구축 설계](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/Cloud-2%EB%8B%A8%EA%B3%84-%EC%84%A4%EA%B3%84-%E2%80%90-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84)

[3단계 설계 : CD(지속적 배포) 파이프라인 구축](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/Cloud-3%EB%8B%A8%EA%B3%84-%EC%84%A4%EA%B3%84-:-CD(%EC%A7%80%EC%86%8D%EC%A0%81-%EB%B0%B0%ED%8F%AC)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95)

[4단계 설계 : Docker 컨테이너화 배포](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/Cloud-4%EB%8B%A8%EA%B3%84-%EC%84%A4%EA%B3%84-:-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC)

[5단계 설계 : Kubeadm 오케스트레이션](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/5%EB%8B%A8%EA%B3%84-%EC%84%A4%EA%B3%84-:-Kubeadm-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98)

### 배포 과정

[M1 빅뱅 배포 구현](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/Cloud-M1-%E2%80%90-%EB%B9%85%EB%B1%85-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%ED%98%84)

[M2 빅뱅 배포용 CICD](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/Cloud-M2-%E2%80%90-%EB%B9%85%EB%B1%85-%EB%B0%B0%ED%8F%AC%EC%9A%A9-CICD)

[M3 수동 롤백 프로세스 정립 및 장애 알림 시스템 구축](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/Cloud-M3-%E2%80%90-%EC%88%98%EB%8F%99-%EB%A1%A4%EB%B0%B1-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-%EC%A0%95%EB%A6%BD-%EB%B0%8F-%EC%9E%A5%EC%95%A0-%EC%95%8C%EB%A6%BC-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%B6%95)

[M4 SLI/SLO 설계 문서화 및 CD 검증](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/M4-SLI-SLO-%EC%84%A4%EA%B3%84-%EB%AC%B8%EC%84%9C%ED%99%94-%EB%B0%8F-CD-%EA%B2%80%EC%A6%9D)

[M5 E2E  테스트 시나리오 설계, 구현 및 문서화](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/M5-E2E--%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-%EC%84%A4%EA%B3%84,-%EA%B5%AC%ED%98%84-%EB%B0%8F-%EB%AC%B8%EC%84%9C%ED%99%94)

[M6 부하 테스트 시나리오 설계, 구현 및 문서화](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/M6-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-%EC%84%A4%EA%B3%84,-%EA%B5%AC%ED%98%84-%EB%B0%8F-%EB%AC%B8%EC%84%9C%ED%99%94)

[M7 1차 배포 완료: 오픈 후 이슈 리포트, 병목 지점 파악, 비용 예측 리포트 작성](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/M8-1%EC%B0%A8-%EB%B0%B0%ED%8F%AC-%EC%99%84%EB%A3%8C:-%EC%98%A4%ED%94%88-%ED%9B%84-%EC%9D%B4%EC%8A%88-%EB%A6%AC%ED%8F%AC%ED%8A%B8,-%EB%B3%91%EB%AA%A9-%EC%A7%80%EC%A0%90-%ED%8C%8C%EC%95%85,-%EB%B9%84%EC%9A%A9-%EC%98%88%EC%B8%A1-%EB%A6%AC%ED%8F%AC%ED%8A%B8-%EC%9E%91%EC%84%B1)

[M8 도커 기반 배포 구조 전환](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/M9-%EB%8F%84%EC%BB%A4-%EA%B8%B0%EB%B0%98-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%EC%A1%B0-%EC%A0%84%ED%99%98)

[M9 무중단 마이그레이션 수행 과정 및 결과](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/M9.5-%EB%AC%B4%EC%A4%91%EB%8B%A8-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EC%88%98%ED%96%89-%EA%B3%BC%EC%A0%95-%EB%B0%8F-%EA%B2%B0%EA%B3%BC)

[M10 중앙 집중식 모니터링 시스템 구축](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/M13-%EC%A4%91%EC%95%99-%EC%A7%91%EC%A4%91%EC%8B%9D-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%B6%95)

[M11 IaC 를 활용한 인프라(VPC, EC2, SG) 변환](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/M3-IaC-%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EC%9D%B8%ED%94%84%EB%9D%BC(VPC,-EC2,-SG)-%EB%B3%80%ED%99%98)

[M12 2차 배포 완료: 이슈 리포트, 병목 파악, 컨테이너 기반 비용 예측 리포트](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/M16-2%EC%B0%A8-%EB%B0%B0%ED%8F%AC-%EC%99%84%EB%A3%8C:-%EC%9D%B4%EC%8A%88-%EB%A6%AC%ED%8F%AC%ED%8A%B8,-%EB%B3%91%EB%AA%A9-%ED%8C%8C%EC%95%85,-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88-%EA%B8%B0%EB%B0%98-%EB%B9%84%EC%9A%A9-%EC%98%88%EC%B8%A1-%EB%A6%AC%ED%8F%AC%ED%8A%B8)

[M15 장애 대응 시나리오 (fault injection) 및 랜덤 부하테스트 진행](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/%5BM15%5D-%EC%9E%A5%EC%95%A0-%EB%8C%80%EC%9D%91-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-(fault-injection)-%EB%B0%8F-%EB%9E%9C%EB%8D%A4-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A7%84%ED%96%89)

### 트러블 슈팅

## ☁️ 배포 환경 및 CI/CD 파이프라인

### 배포 환경

* AWS EC2
* RunPod

### CI/CD 파이프라인

GitHub Actions
