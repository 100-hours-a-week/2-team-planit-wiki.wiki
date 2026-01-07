# ✈️ Planit Cloud Wiki

### [[서비스 바로가기]()](url)

### [[Frontend Repository](https://github.com/100-hours-a-week/2-team-serviceName-fe)]
### [[Backend Repository](https://github.com/100-hours-a-week/2-team-serviceName-be)]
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
추후 지정

### CheckStyle 설정

| 항목         | 규칙                        |
| ---------- | ------------------------- |

<br />

## 클라우드 배포 설계

[1단계 설계 : Big Bang 방식 수작업 배포 설계](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/Cloud-1%EB%8B%A8%EA%B3%84-%EC%84%A4%EA%B3%84-%E2%80%90-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84)

<br />

## 트러블 슈팅

* [[표시할 이름]()](링크)

<br />

## 배포 환경 및 CI/CD 파이프라인

### 배포 환경

* AWS EC2
* RunPod

### CI/CD 파이프라인

1. GitHub PR 생성
2. GitHub Actions 실행
3. 테스트 및 빌드
4. Docker 이미지 생성
5. EC2 자동 배포

<br />