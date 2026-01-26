
# 1. 도입 배경

## 🔻 현재 인프라의 제약 사항

- 빠른 구축과 인프라 단순화를 최우선 가치로 설정하여 v1 빅뱅 배포 구조를 설계하였다.
- 현재는 단일 인스턴스 구조를 사용하며, 서버의 여유 메모리 자원이 충분하지 않은 상태이다.
- 이에 따라 ASG나 IaC, 무중단 배포와 같은 고도화된 자동 장애 감지 및 자가 복구 프로세스는 아직 적용하지 않았다.

## 🔻시스템 도입의 필요성

### 수동 롤백 프로세스

- 중단 배포 방식의 한계: 이전 버전의 서버를 유지하지 않는 빅뱅 배포 방식이므로, 신규 배포 중 장애가 발생했을 때 즉각적으로 이전 상태로 되돌릴 수 있는 롤백 기능이 필수적이다.
- 자동 롤백의 리스크: 관리자의 개입 없는 자동 롤백은 대응 속도가 빠르다는 장점이 있으나, 시스템이 모든 장애의 맥락을 완벽히 파악하기 어렵다. 잘못된 자동 롤백은 데이터 정합성 오류나 2차 장애를 유발할 수 있으므로, 최종 판단은 사람이 수행하는 수동 롤백 프로세스를 정립한다.

### 장애 알림 시스템

- 모니터링의 물리적 한계: 2명의 인프라 담당자가 24시간 실시간으로 서버 상태를 직접 감시하는 것은 현실적으로 불가능하다.
- 대응 골든타임 확보: 장애 발생 시 관리자에게 즉시 통보함으로써 인지 시점과 대응 시작 사이의 간극을 최소화한다.
- 인프라 운영 효율화: 복잡하고 비용이 많이 드는 자동화 도구 대신, 직관적인 알림 시스템과 정립된 대응 프로세스만으로도 서비스 가용성을 충분히 확보할 수 있다.


# 2. 수동 롤백 프로세스

## 🔻 롤백 방식

### 롤백 방법 비교

- GitHub Artifact 재배포 방식
    - GitHub Actions에서 이전에 성공했던 빌드 결과물(Artifact)을 다시 다운로드하여 EC2에 전송하는 방식
    - 장점: 별도의 서버 저장 공간을 차지하지 않으며, 기존 CD 로직을 거의 그대로 재사용할 수 있어 신뢰도가 높다.
    - 특이사항: GitHub Actions의 Artifact 보관 주기(기본 90일) 내에 있는 버전으로만 되돌릴 수 있다.
- EC2 서버 내 로컬 백업 방식
    - 배포 스크립트 실행 시, 새로운 JAR 파일을 올리기 전에 기존에 실행 중이던 JAR 파일을 백업 파일로 서버 내에 보관하는 방식
    - 장점: 네트워크 전송 과정(Artifact 다운로드 및 SCP 전송)이 생략되므로 롤백 속도가 매우 빠르다.
    - 단점: 서버 디스크 용량을 추가로 사용하며, 직전 버전으로만 롤백이 가능하다. 여러 버전을 보관하려면 별도 관리가 필요하다
- AWS S3 저장소 활용
    - 빌드된 JAR 파일을 GitHub가 아닌 본인의 AWS S3 버킷에 버전별로 저장하는 방식
    - 장점: 보관 주기를 본인이 원하는 대로 무제한 설정할 수 있으며, 인프라 내에서 파일 이동이 일어나므로 전송 안정성이 높다.
    - 단점: 별도의 외부 저장소인 S3를 관리하는 비용과 시간이 소모된다.

### 결론 - GitHub Artifact 재배포 방식

1. 구현의 간결성: 별도의 외부 저장소(S3)나 컨테이너 레지스트리를 구축할 필요 없이 기존 GitHub Actions 환경 내에서 모든 프로세스를 완결할 수 있다.
2. EC2 리소스 최적화: 서버의 제한된 디스크 용량과 메모리를 소모하지 않고, 파일 저장을 GitHub 인프라에 위임함으로써 단일 인스턴스의 부담을 최소화한다.
3. 관리 일관성: 배포 이력과 롤백 이력이 GitHub Actions 상에 통합되어 관리되므로 운영 가시성이 높다.

### 운영 전략 변경

1. 보관 주기 연장: 기존 7일이었던 아티팩트 보관 주기를 30일로 변경하여, 장애 발견 지연에 따른 복구 불능 리스크를 방지한다.
2. 버전 식별 자동화: 관리자가 일일이 성공 버전을 찾지 않아도 되도록, GitHub CLI를 활용하여 최신 성공 빌드를 자동으로 추적하는 워크플로우를 구축한다.


## 🔻 롤백 프로세스 구현

[FE - Rollback](https://github.com/100-hours-a-week/2-team-planit-fe/tree/5fb99dcf7b94c307e0dfe944f7559bc3a63d02bd)

[BE - Rollback](https://github.com/100-hours-a-week/2-team-planit-be/commit/418923dcb1fa367ba09ca55f8427e2c34daf09d6)

[AI - Rollback](https://github.com/100-hours-a-week/2-team-planit-ai/tree/05a24e1c87e9f56080ac5313005e6edeae15fc4b)


# 3. 장애 알림 시스템 설계

## **🔻 프로세스 헬스 체크 : 크론 기반 감시 스크립트 + 디스코드 웹훅**

- 개요
    - 서버 내부에서 1분마다 프로세스 헬스 체크를 실행하여 서비스 접근 가능 여부를 빠르게 탐지
    - 실패하면 디스코드 웹훅으로 알림 전송
- 수집 지표
    - 로컬 헬스 체크
- 알림 조건
    - `/api/health` 엔드포인트 1분 주기로 호출 시 실패 (타임아웃/5xx/비정상 바디)

## 🔻 프로세스 자원 사용량 : 성능 결함 탐지 스크립트 + 디스코드 웹훅

- 개요
    - 서버 내부에서 주기적으로 웹서버/백엔드/AI 프로세스의 상태 지표를 수집
    - 임계치를 초과하거나 지속/반복 패턴이 관찰되면 디스코드 웹훅으로 알림 전송
- 수집 지표
    - 프로세스 CPU 사용률
    - 프로세스 RSS
    - (선택) TPS : 추후 수집하여 알림 메시지에 추가 예정
- 알림 조건
    - CPU 점유율이 90% 이상
    - JVM의 RSS 메모리 사용량이 전체 메모리의 85%를 초과

## **🔻 API 응답 체크 : Curl 기반 점검 +** 디스코드 웹훅

- 개요
    - 주요 API(예: 게시물 목록/상세)를 주기적으로 호출하여 **상태코드/지연시간** 이상을 감지하면 알림 전송
    - 구현: Bash 스크립트(curl) + Discord Webhook
- 점검 대상
    - 특정 API 엔드포인트(예: GET /posts, GET /posts/{id} 등)
- 수집 지표
    - HTTP 상태코드 (예: 200, 202 등)
    - 응답 지연시간(ms)
- 알림 조건
    - **상태코드 이상**: 허용 상태코드 목록에 포함되지 않는 응답 코드가 탐지됨
    - **지연시간 이상**: 응답 지연시간이 임계치(ms)를 초과함
    
## **🔻 로그 기반 장애 감지 : Log Stream Watch + Pattern Match + 디스코드 웹훅**

- 개요
    - EC2 내 주요 로그 파일을 **실시간 스트리밍으로 감시**하고, 사전에 정의한 **에러 패턴(정규식)**이 탐지되면 디스코드로 알림 전송
- 수집 대상(로그 파일)
    - /var/www/planit/backend/app.log (backend)
    - /var/www/planit/ai/app.log (ai)
    - /var/log/caddy/error.log (web)
- 수집 지표(형태)
    - 로그 라인 기반 이벤트 감지(패턴 탐지)
- 알림 조건
    - 아래 규칙 중 **하나라도** 로그 라인에 매칭되면 알림 전송
        - SQLException → DB/SQL 오류 의심 (ERROR)
        - OutOfMemoryError → 메모리(OOM) 의심 (CRITICAL)
        - timed out → 타임아웃/지연 의심 (WARN)
        - APPLICATION FAILED TO START → 기동 실패 (CRITICAL)
        - upstream prematurely closed → 업스트림(백엔드) 문제 의심 (ERROR)

## 🔻 인스턴스 상태 체크 : CloudWatch Alarm + SNS(Email)

- 개요
    - EC2 상태 체크 실패(Instance Status Check) → 알림
    - 구현: CloudWatch Alarm + SNS(Email)
- 수집 지표
    - 인스턴스 상태
- **알림 조건**
    - StatusCheckFailed ≥ 0.99 가 탐지됨


# 4. 장애 알림 시스템 구현
### 프로세스 헬스 체크, 프로세스 자원 사용량, API 응답 체크, 로그 기반 장애 감지 (srcipt + discord webhook)
[Cloud - Alert](https://github.com/100-hours-a-week/2-team-planit-cloud/tree/7572bd90df683f09511153c22c30ec6edd0c7528)

### 인스턴스 상태 체크 (CloudWatch + SNS)
- CloudWatch 경보 생성(StatusCheckFailed)
<img width="1238" height="340" alt="스크린샷 2026-01-26 오전 9 42 31" src="https://github.com/user-attachments/assets/a09ed5fd-8332-4fa8-a021-7df75457c1ae" />


- 알림 등록(SNS)
<img width="1602" height="506" alt="스크린샷 2026-01-26 오후 4 05 19" src="https://github.com/user-attachments/assets/90077bce-5460-4245-8985-a14f62911662" />

- SNS 구독 설정(E-Mail)
<img width="1606" height="229" alt="스크린샷 2026-01-26 오후 4 07 39" src="https://github.com/user-attachments/assets/7870566b-8e9e-47ee-8fd2-da0821a63e7f" />

- 알림 테스트
<img width="1586" height="371" alt="스크린샷 2026-01-26 오후 4 15 38" src="https://github.com/user-attachments/assets/aee4dcdd-1425-447f-9d1e-28eea4ebb8e3" />

