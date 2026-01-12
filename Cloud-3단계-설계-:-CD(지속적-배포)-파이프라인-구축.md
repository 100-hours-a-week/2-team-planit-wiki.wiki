# 3단계 설계 - CD(지속적 배포) 파이프라인 구축

## 🔻 도입 배경

### 기본 정보

- 개발 기간: 3개월, 2025.12.22 (월) - 2026.03.26 (목)
- 개발 인원: 총 5명 (풀스택 2, 인프라 2, AI 1)

### 도입 배경

- 서버 구성
    - 단일 AWS EC2, T4g.medium 인스턴스
        - Caddy(WS), Spring Boot(WAS), MySQL(DB), MongoDB(DB)
    - RunPod Serverless
        - Custom AI Model
    - CI 도구
        - GitHub Actions

<img width="2816" height="500" alt="아키텍처 다이어그램 2-1" src="https://github.com/user-attachments/assets/734e5a74-b12c-4647-9efa-352e4497e473" />

- 배경
    - 서버 아키텍처는 1차 설계 구조에서 바뀌지 않는다.
    - 서버 아키텍처는 v3 업데이트 개발 과정에서 수정/확장된다. 따라서 현재의 CD 과정은 v2 업데이트 완료까지 적용된다.
    - 형상 관리 도구로 Github를 사용하고, CI 도구로는 GitHub Actions를 사용한다.
    - 해당 서비스는 24시간 이용이 가능해야한다. 20대 한국인을 타켓층으로 하는 서비스로, 사용자는 새벽 시간대(3시-5시)에 가장 적을 것으로 예상된다.
- 기간
    - 2026.02.09 - 2026.03.08 (4주)
    - 1차 배포 후 v2 업데이트 기간부터 v2 업데이트 완료까지

### CD 도입 필요성

- 빈번한 기능 업데이트와 배포 효율성
    - 문제: 배포 기간은 v2 업데이트 기간으로, 서비스 검증이 완료된 v1 서비스에 새로운 v2 기능을 수시로 반영해야 하므로 배포 작업이 매우 빈번하다.
    - 해결
        - CD 자동화 파이프라인을 구축하면 코드를 제출시 CD 파이프라인이 작동하여 빠르고 간편하게 배포를 완료할 수 있다.
        - 단순 반복 배포 작업 과정을 제거해 비즈니스 로직 개발에 집중할 수 있다.
- 서비스 중단 최소화
    - 문제
        - 실사용자가 상주하는 환경에서 장애가 발생할 경우, 담당자가 직접 복구하기 전까지 서비스가 중단되므로 사용자 경험과 서비스에 대한 신뢰성이 하락한다.
        - 매번 명령어를 직접 입력하는 수작업 방식은 오타나 실행 순서 누락 등 실수 가능성이 있다.
        - 여러명의 담당자가 각자 배포를 진행하므로 다른 작업 방식이나 명령어를 사용하면 배포 환경이 달라질 수 있다.
    - 해결
        - 장애 발생시 클릭 한 번 혹은 자동 감지로 짧은 시간 내에 즉각적인 롤백이 가능하다.
        - 무중단 배포 전략을 적용해놓는다면 사용자는 중단 없이 서비스를 이용할 수 있다.
        - 수동 입력 과정이 제거되어 명령어 오타나 설정을 누락할 가능성이 없다.
- Serverless CPU Woker(Runpod) 호환성 및 관리
    - 문제: AI 모델은 WAS와 서로 요청을 주고받도록 연결되어 있어 환경 호환성 문제를 신경써야 한다.
    - 해결
        - 서버 설정과 GPU 워커 구성을 코드로 관리하면 서버리스 환경의 설정 실수를 방지하고 AI 모델 업데이트 시 발생할 수 있는 환경 호환성 문제를 미리 방지할 수 있다.
            - 환경 호환성 문제: API 스키마 불일치, 엔드포인트 불일치, 런타임 라이브러리 차이
        - CD 프로세스 내에서 사용량 패턴에 따라 Runpod 워커의 상태를 제어하거나, 트래픽이 몰리는 시간대에 워커를 자동으로 예열하는 로직을 배포 전략에 포함할 수 있다.


### 우선 순위

1. 사용자 경험
    - 서비스 검증을 마치고 사용자 유치 단계에 진입함에 따라 서비스 신뢰도 확보가 필수적이다.
    - 고정 사용자층 확보와 커뮤니티 활성화를 위해 사용자 편의성과 가용성을 최우선순위로 설정하였다.
2. 비용
    - 총 130만원의 지원금이 확보된 상태지만, 추후 사용자 급증에 따른 리소스 확장 및 기술 고도화 단계를 대비하여 예비비를 확보해 두어야 한다.
3. 배포 환경 설정에 대한 시간 자원
    - 개발 담당 팀원들이 4주의 개발 기간 동안 원활하게 이용할 수 있도록 초기 CD 파이프라인을 신속하게 구축해야 한다.

### 고려사항

배포 검증 및 모니터링, 보안(예: 배포 시 시크릿 관리) 등 필요한 고려사항

- 메모리 점유율
    - 다음 표에서 시스템의 권장 메모리 할당량의 합계는 3.17GB로, 전체 가용 자원(medium, 4GB)에서 약 79.2%를 점유한다.
    - 평상시 운영 중에도 Swap 메모리를 일부 사용할 가능성이 있고, 배포 시점에 병렬 처리를 실행할 여유 공간이 없다.
    - RAM 크기 산정 근거
        - [[1단계 설계 - Big Bang 방식 수작업 배포 설계](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/Cloud-1%EB%8B%A8%EA%B3%84-%EC%84%A4%EA%B3%84-%E2%80%90-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84))

컴포넌트 | 최소 RAM | 권장 RAM
-- | -- | --
Caddy | 10 MB | 30MB
Spring Boot | 390MB | 400MB
MySQL 8.x | 390MB | 512MB
MongoDB | 180MB | 256MB
OS (ubuntu) | 450MB | 2GB
합계 | 약 1.39GB | 약 3.17GB

- RunPod Serverless의 특성
    - 이미지 기반 업데이트: Docker 컨테이너 이미지를 기반으로 작동하므로 모델 업데이트나 추론 코드 변경 시 수 기가바이트(GB)의 대용량 이미지를 빌드하고 레지스트리에 Push해야 한다.
    - Cold Start와 지연: 새로운 이미지로 엔드포인트를 업데이트하면, RunPod는 기존 워커를 종료하고 새로운 이미지를 가져와 워커를 시작한다. 이 과정에서 수 초에서 수 분의 Cold Start가 발생할 수 있다.
    - 상태 비동기화: EC2의 WAS 코드와 RunPod의 AI 모델 버전이 서로 호환되어야 한다. WAS는 업데이트되었으나 AI 모델은 구버전이거나, 그 반대의 경우 API 호출 오류가 발생할 수 있다.
    - 결론: EC2의 순차적 배포와 RunPod의 비동기 업데이트를 하나의 워크플로우 안에서 조율이 필요하다.


## **🔻 CD 파이프라인 흐름도**

<img width="2816" height="1536" alt="Gemini_Generated_Image_kybdopkybdopkybd" src="https://github.com/user-attachments/assets/71f6824a-0c03-4728-aa36-f149bccb0573" />


## **🔻 CD 설계 설명서**

### CD 도구 비교

- GitHub Actions
    - GitHub에 내장된 워크플로우 자동화 도구로, CI와 CD를 하나의 플랫폼에서 관리한다.
    - 장점: 별도 서버 설치가 필요 없으며 GitHub 저장소와의 통합성이 높다. 마켓플레이스를 통한 액션 재사용이 매우 편리하다.
    - 단점: 복잡한 배포 전략(Canary 등)을 수동으로 구현해야 하며, 대규모 인프라 제어 기능은 전용 도구에 비해 부족하다.
- AWS CodeDeploy
    - EC2, Lambda, ECS 등 AWS 리소스로의 코드 배포를 자동화하는 AWS 전용 관리형 서비스이다.
    - 장점: AWS 에코시스템(ALB, ASG 등)과 연동이 강력하며 무중단 배포 설정을 클릭 몇 번으로 수행한다. 인프라 보안 관리가 용이하다.
    - 단점: AWS 환경에 종속(Vendor Lock-in)되며, 타 클라우드나 온프레미스 환경 적용에는 제약이 따른다.
- Jenkins
    - 가장 오래되고 널리 쓰이는 오픈소스 자동화 서버로, 수천 개의 플러그인을 보유하고 있다.
    - 장점: 커스터마이징 자유도가 무한대에 가까우며 모든 환경에 적용 가능함. 방대한 커뮤니티 자료가 존재한다.
    - 단점: 서버를 직접 구축하고 보안 패치 및 플러그인 업데이트를 관리해야 하는 운영 부담이 매우 크다.
- ArgoCD
    - 쿠버네티스 환경을 위한 선언적 GitOps CD 도구로, Git 저장소의 설정과 클러스터 상태를 동기화한다.
    - 장점: 직관적인 웹 GUI를 제공하며 배포 상태를 실시간으로 시각화함. 수동 조작 없이 Git 변경만으로 배포가 완료된다.
    - 단점: 쿠버네티스 환경에서만 사용 가능하며, 별도의 학습 곡선과 인프라 설정이 필요하다.
- FluxCD
    - ArgoCD와 함께 GitOps를 대표하는 경량화된 오픈소스 CD 도구이다.
    - 장점: 시스템 자원 소모가 적고 보안성이 높으며 쿠버네티스 표준 API를 충실히 따른다.
    - 단점: 별도의 공식 GUI가 기본 제공되지 않아 터미널 기반의 설정 관리가 주를 이룬다.
- Spinnaker
    - 넷플릭스에서 개발한 멀티 클라우드 지원 엔터프라이즈급 CD 플랫폼이다.
    - 장점: 카나리 분석, 블루-그린 등 고도화된 배포 전략을 표준화된 방식으로 제공한다. 대규모 마이크로서비스 관리에 최적화된다.
    - 단점: 설치 및 설정이 매우 복잡하며, 시스템 구동을 위해 필요한 하드웨어 리소스(메모리 등)가 상당히 크다.
- Harness
    - AI와 머신러닝 기술을 접목하여 배포 품질을 자동으로 검증하고 제어하는 상용 CD 플랫폼이다.
    - 장점: 배포 후 로그와 성능 지표를 분석하여 이상 징후 발생 시 자동으로 롤백을 수행한다. 기업용 보안 및 거버넌스 기능이 탁월하다.
    - 단점: 고가의 비용이 발생하며, 소규모 프로젝트나 학습용으로는 진입 장벽이 높다.

구분 | GitHub Actions | Jenkins | AWS CodeDeploy | ArgoCD | FluxCD | Spinnaker | Harness
-- | -- | -- | -- | -- | -- | -- | --
구현 난도 | 하 | 상 | 중 | 중 | 중상 | 상 | 상
운영 비용 | 하 (SaaS) | 중 (서버 관리) | 중 (AWS 요금) | 하 (오픈소스) | 하 (오픈소스) | 상 (고비용) | 상 (엔터프라이즈)
관리형(SaaS) 여부 | O | X | O | X | X | X (Managed 있음) | O
K8s 전용 여부 | X | X | X | O | O | X | X
GitOps 지원 | △ | X | X | O | O | X | △
GUI 대시보드 | O | O | O | O | X | O | O


### 배포 도구 선택 - GitHub Actions

- 위의 후보군 중 다음 세가지 조건을 만족하는 배포 전략을 정리한 표이다.
    - (1)비용이 ‘상’ 등급이 아닐 것
    - 배포 환경 설정에 대한 시간 자원 확보 → (2)구현 난도가 ‘상’이 아닐 것, (3) GUI 대시보드를 지원할 것

구분 | GitHub Actions | AWS CodeDeploy | ArgoCD
-- | -- | -- | --
구현 난도 | 하 | 중 | 중
운영 비용 | 하 (SaaS) | 중 (AWS 요금) | 하 (오픈소스)
관리형(SaaS) 여부 | O | O | X
K8s 전용 여부 | X | X | O
GitOps 지원 | △ | X | O
GUI 대시보드 | O | O | O

- GitHub Actions 선택 근거
    - 소규모 인프라 환경
        - ArgoCD는 쿠버네티스 클러스터 내부에서 컨트롤러 형태로 실행되므로 쿠버네티스 환경이 필수이다.
        - 현재 서비스는 단일 EC2 기반의 소규모 구조이므로, 대규모 클러스터 관리 도구인 ArgoCD를 도입하는 것은 불필요하다.
    - 구현 난도
        - AWS CodeDeploy는 EC2 인스턴스 내 전용 에이전트 설치, IAM 역할(Role) 구성, S3 버킷 연동 등 AWS 내부 인프라 설정을 직접 관리하는 과정이 필요하다.
        - ArgoCD는 K8s 클러스터 생성, YAML 매니페스트 관리, Helm 혹은 Kustomize 설정 등 선행 학습과 구축 시간이 많이 소요된다.
        - 형상 관리 도구로 GitHub을 이미 사용 중이므로, 별도의 연동 과정 없이 `.github/workflows` 경로에 YAML 설정 파일 하나만 작성하면 즉시 배포 파이프라인 구축이 가능하다.
    - SaaS 기능 활용
        - Managed Runners: 빌드와 테스트를 수행할 가상 머신을 GitHub이 직접 제공하여 사용자가 빌드 서버를 관리할 필요가 없다.
        - 시크릿 관리: API 키, DB 비밀번호 등을 암호화하여 안전하게 보관하고 배포 시점에만 주입해 준다.
        - 마켓플레이스: 전 세계 개발자들이 만들어둔 수만 개의 자동화 액션을 검색하여 복사/붙여넣기 수준으로 즉시 활용 가능하다.
        - 워크플로우 가시성: 배포 전 과정의 로그를 실시간으로 확인하고 과거 이력을 그래프 형태로 추적할 수 있는 UI를 제공한다.
    - 비용
        - GitHub Actions는 월마다 2,000분의 무료 티어를 제공한다.
        - CI/CD 과정이 1회 실행에 평균 5분 정도 소요된다고 가정할 때, 매월 약 400회(2000/5) 동작이 가능하다. 4주 운영 기준 매일 약 14회의 배포를 무료로 수행할 수 있다.


### 배포 전략 비교

- 재생성 배포 (Recreate Strategy)
    - 기존 애플리케이션을 완전히 종료하여 리소스를 반환한 후, 새로운 애플리케이션을 시작한다.
    - 장점: 메모리 경합이 전혀 발생하지 않는다. T4g.medium의 한정된 자원 내에서 가장 안정적으로 작동한다.
    - 단점: Spring Boot 애플리케이션의 시작 시간이 약 20~40초 소요된다고 가정할 때, 이 시간 동안 사용자는 502 Bad Gateway 오류 화면을 보게 된다. (다운타임 발생)
- Caddy 버퍼링을 활용한 재생성 (Caddy-Buffered Recreate)
    
    이 전략은 물리적으로는 '재생성 배포'를 수행하여 메모리 안정성을 확보하되, 앞단의 Caddy 웹 서버가 가진 '요청 버퍼링(Request Buffering)'과 '재시도(Retry)' 기능을 활용하여 사용자에게는 다운타임이 없는 것처럼 보이게 하는 기법이다
    
    - 메커니즘
        1. 배포 시작 전, Caddy 설정을 통해 백엔드 연결 실패 시 즉시 에러를 반환하지 않고 요청을 Queue에 적재한다.
            1. 이때 인스턴스의 유휴 메모리에 적재한다
            2. 일반적인 HTTP 요청 헤더와 본문은 수 KB 수준으로, 배포 중 100명이 동시 접속하여 대기하더라도 점유되는 메모리는 수 MB 내외이다.
            3. 요청을 유지하는 것은 고도의 연산이 필요한 작업이 아니며, Caddy는 Go 언어로 작성되어 동시성 처리가 효율적이므로 t4g.medium의 CPU 크레딧 소모에 크게 영향을 주지 않는다.
        2. 기존 Spring Boot 앱을 종료 (포트 닫힘)
        3. 새로운 Spring Boot 앱을 시작 (부팅 시간 20~40초)
        4. 이 기간 동안 들어오는 사용자 요청은 Caddy가 메모리에 붙잡고 있는다. 사용자는 브라우저에서 '로딩 중' 상태를 보게 된다.
        5. 앱이 부팅 완료되어 포트가 열리면, Caddy는 적재된 요청을 일시에 백엔드로 보낸다
    - 장점
        - 한 번에 하나의 JVM만 실행하므로 OOM 위험이 없다.
        - 인스턴스의 유휴 메모리에 적재하므로 별도의 인프라 비용이 없다.
    - 단점
        - 배포 순간에 접속한 사용자는 응답 지연을 경험한다.
        - Go의 GC 메커니즘은 성능을 위해 물리 메모리를 여유있게 점유하므로 트래픽이 급증할 때 메모리 사용량이 순간적으로 높아질 수 있다.
    - 출처: [[Caddy Doc](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy)](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy)
- 스왑 기반 블루/그린 (Swap-backed Blue/Green)
    - 가상 메모리(Swap)를 활용해 물리 메모리의 한계를 우회한다. 배포 시점에 기존 애플리케이션(Blue)을 Swap 영역으로 강제로 이동시키고, 물리 메모리에 새로운 애플리케이션(Green)을 로드한다.
    - 장점: 이론적으로 무중단 배포가 가능하다.
    - 단점: T4g 인스턴스는 EBS 볼륨을 사용하며, Swap I/O가 폭증할 경우 I/O Wait으로 인해 CPU 크레딧이 급격히 소진된다. 이로인해 애플리케이션이 응답하지 않는 '브라운아웃(Brownout)' 상태를 유발하며, 다운타임보다 더 나쁜 사용자 경험을 제공할 수 있다.
- 외부 로드 밸런서(ALB) 기반 블루/그린
    - 신규 버전(Green) 인스턴스를 별도로 생성한 후, ALB에서 타겟 그룹을 교체하여 트래픽을 한 번에 전환한다.
    - 장점: 물리적으로 분리된 환경이므로 기존 서비스에 영향이 전혀 없다. 롤백이 매우 빠르다(타겟 그룹 재교체).
    - 단점: 단일 인스턴스 환경이므로 롤링 배포를 수행할 대상 풀이 존재하지 않다.
- 롤링 배포
    - 여러 개의 인스턴스가 존재할 때 하나씩 교체하는 방식이다.
    - ALB 기반 블루/그린과 마찬가지로, 단일 인스턴스 환경이므로 롤링 배포를 수행할 대상 풀이 존재하지 않다.
- 내부 포트 기반 블루/그린
    - 단일 서버 내에서 포트 번호를 달리하여 새 버전을 띄우고 트래픽을 전환하는 방식이다.
    - 장점: 네트워크 설정 변경만으로 즉시 트래픽 전환이 가능하다.
    - 단점: 배포 시점에 두 개의 Spring Boot 앱이 동시에 메모리를 점유한다. 4GB RAM 환경에서 JVM 두 개가 동작하면 메모리 부족으로 인해 기존 앱이나 새 앱 중 하나가 강제 종료될 확률이 높다.
- 카나리 배포
    - Caddy나 가중치 기반 로드 밸런서를 사용하여 전체 트래픽 중 일부(예: 5~10%)만 신규 버전에 먼저 노출하여 오류를 점검하는 방식이다.
    - 장점: 실제 사용자의 피드백을 통해 신규 버전의 안정성을 검증할 수 있음. 장애 발생 시 영향도를 최소화한다.
    - 단점
        - 단일 t4g.medium 서버에서 두 앱을 동시에 띄워야 하므로 자원 부족 문제가 심화될 수 있다.
        - 트래픽 분산 처리를 위한 설정이 복잡하다.
- 섀도우 배포
    - 테스트용 신규 버전에 실제 운영 트래픽을 복제하여 전달하는 방식하고, 사용자는 기존 버전의 응답만 받는다.
        - Caddy의 `mirror` 기능
    - 장점
        - 운영 환경과 동일한 조건에서 성능 테스트 및 버그 검증이 가능하다.
        - 사용자 입장에서 서비스 중단이 없다.
    - 단점
        - 트래픽을 두 번 처리해야 하므로 서버 부하가 2배로 증가한다.
        - 데이터베이스 쓰기 작업이 포함될 경우 데이터 오염 방지를 위한 추가적인 처리가 필요하다.
- AWS App Runner (PaaS)
    - 서버 관리 부담을 완전히 제거하고 AWS에 배포 프로세스를 위임하는 방식이다.
    - 장점: 인프라 설정 및 배포 스크립트 작성 시간이 크게 줄어든다. ARM64 인스턴스를 기본으로 지원하여 성능 효율이 높다.
    - 단점: t4g.medium 직접 운영 대비 비용이 상대적으로 높다. 세부적인 서버 설정(OS 커널 튜닝 등)이 제한적이다.
        - 비용 산정 (환율 1,350원, 4주 기준)
            - 메모리 유지 비용: $0.007/GB-hour, 4GB × $0.007 × 672시간 = 약 $18.82
            - CPU 비용(Idle): $0.064/vCPU-hour, 2 vCPU × $0.0064 × 672시간 = 약 $8.60
            - CPU 비용 (Active): $0.0064/vCPU-hour, 2 vCPU × $0.064 × 672시간 = 약 $86.02
            - 요청이 발생하지 않을 경우 약 37,000원, 24시간 트래픽 지속 발생할 경우 약 141,500원

구분 | 재생성 | 스왑 블루/그린 | ALB 블루/그린 | 내부 포트 블루/그린 | 카나리 | 섀도우 | Caddy 버퍼링 재생성 | AWS App Runner
-- | -- | -- | -- | -- | -- | -- | -- | --
다운타임 | O | X | X | X | X | X | X | X
사용자 경험(UX) | 하 (에러 페이지) | 하 (지연/끊김) | 상 | 중 (일시 지연) | 상 (위험 분산) | 상 | 중 (로딩 지연) | 상
메모리 안전성 | 상 | 하 (OOM 위험) | 하 | 하 (OOM 위험) | 하 (OOM 위험) | 하 (OOM 위험) | 상 | 상
CPU 부하 | 하 | 상 (I/O Wait) | 하 | 중 | 중 | 상 (2배 부하) | 하 | 하
구현 난도 | 하 | 중상 | 중 | 중 | 상 | 상 | 중 | 하
롤백 용이성 | 느림 | 빠름 | 최상 | 빠름 | 빠름 | 최상 | 느림 | 빠름
인프라 추가 | X | X | O | X | O | O | X | X
비용 | X | X | O (인프라 추가) | X | O (인프라 추가) | O (인프라 추가) | X | O (PaaS)

### 배포 전략 선택 - Caddy **버퍼링 재생성**

- 위의 후보군 중 다음 네가지 조건을 만족하는 배포 전략을 정리한 표이다.
    - 사용자 경험이 최우선순위이다 → 다운타임이 발생하지 않을 것, 메모리 안전성이 ‘하’ 등급이 아닐 것, CPU 부하가 ‘상’ 등급이 아닐 것
    - 단일 인스턴스로 제한되어 있다 → 추가 인스턴스를 필요로 하지 않을 것

구분 | Caddy 버퍼링 재생성 | AWS App Runner
-- | -- | --
다운타임 | X | X
사용자 경험(UX) | 중 (로딩 지연) | 상
메모리 안전성 | 상 | 상
CPU 부하 | 하 | 하
구현 난도 | 중상 | 하
롤백 용이성 | 느림 | 빠름
인프라 비용 | X | O (PaaS 비용)

- Caddy 버퍼링 재생성 선택 근거
    - 배포 시간대 전략
        - 접속자가 가장 적은 새벽 시간대(3:00-5:00)를 배포 시간으로 정하고, 사용자에게 사전에 공지해 서비스 지연에 대한 심리적 거부감을 최소화한다.
    - 비용 효율성 극대화
        - 구현 난도가 낮고 자동화된 App Runner가 유리할 수 있으나, 4주 기준 약 14만 원(AWS 총 지원금의 14%)이 소요되므로 비용 효율성을 고려하여 기술적 노력을 투입하기로 결정하였다.
        - App Runner에 투입될 비용을 서버 인스턴스 사양 업그레이드(CPU/RAM)에 직접 투자하는 것이 전체적인 서비스 성능 향상에 더 유리하다고 판단하였다.
- Caddy 문제-보완책
    - 문제
        - Caddy는 Go 언어의 가비지 컬렉션 특성상 사용하지 않는 메모리를 즉각 OS에 반환하지 않고 성능을 위해 한동안 보유한다.
        - reverse proxy를 통해 대량의 정적 파일을 서빙하거나 동시 접속자가 급증할 때 Caddy의 메모리 점유율이 순간적으로 높아질 수 있다.
        - 메모리가 고갈되면 리눅스 커널의 OOM Killer가 프로세스를 강제 종료한다. 이때 메모리를 가장 많이 쓰는 MySQL이나 Spring Boot를 종료할 가능성이 높고, 이로 인해 서비스 전체가 마비될 수 있다.
    - 서비스 특징
        - 인스턴스 4GB(T4g medium) 중 여유 공간은 약 830MB(20.8%)로, 여유롭지 않다.
        - MySQL과 MongoDB는 사용할 메모리 최대치를 설정할 수 있고, Spring Boot는 사용자 수가 늘어나더라도 메모리는 일정 수준에서 유지된다.
    - 보완책
        - MySQL과 MongoDB의 캐시 크기를 명시적으로 제한하여 사용자가 늘어나도 이들이 RAM의 60% 이상을 침범하지 못하게 설정한다.
        - Caddy의 `GOMEMLIMIT`을 설정하여 예측 불가능한 스파이크가 시스템의 마지막 여유분을 사용하지 못하도록 한다.
        - Swap 메모리(약 2GB)를 통해 OOM Killer가 작동하지 않도록 추가 여유분을 할당한다.

### 배포 방식 - 지속적 전달

- 배포 배경 (확정 사항)
    - 브랜치 전략: main, develop, feature/* 브랜치로 구성된 하이브리드 전략을 채택하였다.
        - 전략 선택 근거: [[2단계: CI(지속적 통합) 파이프라인 구축 설계](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/Cloud-2%EB%8B%A8%EA%B3%84-%EC%84%A4%EA%B3%84-%E2%80%90-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84))
    - 인프라 환경: 리소스 효율화를 위해 별도의 스테이징 또는 테스트 서버를 운영하지 않으며, 로컬 개발 환경과 실제 운영 서버(EC2)로 환경을 단순화했다.
    - 배포 시점: 서비스 일시 지연이 발생하는 재생성 배포 방식을 사용하므로, 사용자 접속이 가장 적은 새벽 시간대를 주 배포 시점으로 설정하였다.

- 지속적 전달 방식
    1. develop 브랜치에서 검증 완료된 변경 사항을 PR을 통해 main 브랜치에 병합한다.
    2. CD 파이프라인을 통해 jar 파일이 생성된다.
    3. 담당자가 정해진 배포 시각에 수동 배포를 진행한다.
    4. 변경사항이 적용된 운영 서버에서 장애가 없는지 점검한다.

- 선택 근거
    - 브랜치 보호 전제를 설정했더라도 검토자인 개발 담당 팀원이 2인이므로 오류를 놓칠 가능성이 있다.
    - 정해진 시각에 자동 배포를 진행할 경우, 배포 직후 발생하는 예기치 못한 장애에 담당자가 즉각 대응하기 어렵다.
    - 병합 시점과 실제 배포 시점(새벽) 사이에 시간적 간격을 두어, 배포 전 최종적으로 설정을 점검하거나 예기치 못한 결함을 확인할 기회를 확보한다.

- 브랜치별 배포 환경 및 CI/CD 적용 방식

브랜치 명칭 | 대상 환경 | 적용 방식 | 트리거 이벤트
-- | -- | -- | --
main | 운영 환경 (Production) | CI (Build/Test)CD (지속적 배포) | develop → main PR 병합 시
develop | 통합 검증 환경 (Test) | CI (Build/Test) | feature → develop PR 병합 시
feature/* | 개발 환경 (Dev) | - | feature/* 브랜치에 Push 발생 시


## 🔻 설정 및 스크립트 명세

### 승인 절차 설정

1. 각 GitHub Repository > Settings > Environments 메뉴에서 production 환경을 생성한다.
2. Deployment branches를 main으로 설정한다.
3.  배포 전 승인 단계를 설정하기 위해 Required reviewers를 활성화하고 담당자를 지정한다.

### GitHub Secrets 등록

Secret을 등록하면 `${{ secrets.변수명 }}` 형태의 문법을 통해 `.yml` 파일에서 호출할 수 있다. 깃허브는 이 값이 로그에 노출되지 않도록 자동으로 마스킹(***) 처리한다.

1. 각  GitHub Repository > Settings > Security > Secrets and variables > Actions를 클릭한다.
2. 우측 상단의 *New repository secret* 버튼을 클릭하여 새로운 변수를 등록한다.
3. Secret 변수 명세

Name | Value 예시 | 역할
-- | -- | --
EC2_HOST | 13.124.xxx.xxx | EC2 인스턴스의 탄력적 IP 또는 퍼블릭 DNS 주소
EC2_USERNAME | ubuntu | EC2 접속 계정 이름 (Ubuntu 기본값: ubuntu)
EC2_SSH_KEY | -----BEGIN RSA PRIVATE KEY----- ... | .pem 파일의 텍스트 내용 전체 (비공개 키)
MYSQL_PASSWORD | user_password_1234 | Spring Boot의 application.yml 등에 주입할 DB 비밀번호
MONGODB_URI | mongodb://user:pass@localhost:27017 | MongoDB 접속을 위한 커넥션 스트링


### FE 설정 파일

- fe-cd.yml
```yaml
name: Frontend CD

on:
  pull_request:
    branches: [ main ]
    types: [ closed ]

jobs:
  deploy:
    if: github.event.pull_request.merged == true  # develop -> main 병합 완료시 실행
    runs-on: ubuntu-latest
    environment: production  # 담당자 승인이 필요함

    steps:
      - name: 소스 코드 체크아웃
        uses: actions/checkout@v4  # 현재 코드를 인스턴스에 전송

      - name: Node.js 설정
        uses: actions/setup-node@v4
        with:
          node-version: '20'  # Node.js 20 버전 불러오기

      - name: 패키지 설치 및 react 빌드
        run: |
          npm install
          npm run build

      - name: 빌드된 정적 파일을 SCP로 서버에 전송
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          source: "dist/*"  # 빌드 결과물만 전송
          target: "/var/www/frontend"  # Caddy가 바라보고 있는 경로
          strip_components: 1  # 'dist/' 폴더 계층을 제외하고 전송하기

      - name: 배포 완료 및 Caddy 상태 확인
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            # 파일이 잘 전송되었는지 확인하기 위해 Caddy 새로고침
            sudo systemctl reload caddy
            echo "FE 정적 파일 배포가 성공적으로 완료되었습니다"
```

### BE

- be-cd.yml
```yaml
name: Backend CD

on:
  pull_request:
    branches: [ main ]  # main 브랜치로 들어오는 PR 대상
    types: [ closed ]    # PR이 닫혔을 때 실행

jobs:
  deploy:
    # PR이 반려되지 않고 실제로 '병합(Merged)'된 경우에만 실행
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest
    # GitHub 저장소 설정의 Environments에서 승인 절차를 거치도록 지정
    environment: production 

    steps:
      - name: 소스 코드 체크아웃
        uses: actions/checkout@v4

      - name: JDK 17 설정
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Gradle 빌드 (테스트 제외)
        run: |
          chmod +x ./gradlew
          ./gradlew clean build -x test

      - name: 빌드된 JAR 파일을 SCP로 서버에 전송
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          source: "build/libs/*.jar"       # 전송할 파일 경로
          target: "/home/ubuntu/app/be"    # 서버 내 목적지 경로
          strip_components: 2              # 경로에서 상위 2개 폴더 제거

      - name: SSH 접속 후 백엔드 서비스 재시작
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            # 서비스 재시작 및 배포 로그 기록
            sudo systemctl restart spring-boot-app
            echo "Deployment completed at $(date)" >> /home/ubuntu/app/be/deploy.log
            free -m >> /home/ubuntu/app/be/deploy.log
```

