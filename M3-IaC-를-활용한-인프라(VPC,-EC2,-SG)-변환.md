# 1. IaC 도입의 필요성 및 기대 효과

## 🔻 v2 수동 운영의 한계점

### 하이브리드 인프라 관리의 가시성과 일관성 확보

- v2 아키텍처 특징: WS, WAS, NAT 인스턴스, MongoDB 서버와 같이 사용자가 직접 관리하는 IaaS 리소스와 RDS, S3, Cloudflare와 같은 PaaS/SaaS 기반 관리형 서비스가 결합된 형태이다.
- 수동 관리의 복잡성 해결: 서로 다른 관리 콘솔을 오가며 설정하는 방식은 리소스 간의 연결 고리를 파악하기 어렵게 만든다. IaC를 도입하면 전체 리소스를 하나의 코드로 정의하여 인프라의 전체 형상을 한눈에 파악할 수 있다.

## 🔻 IaC 필요성

### 정교한 네트워크 보안 및 라우팅 자동화

- RDS와 직접 설치하는 MongoDB가 공존하는 환경에서는 네트워크 접근 제어가 더욱 중요하다.
- 보안 그룹 정책 최적화: WAS 계층에서 RDS 및 MongoDB로의 접근 권한을 코드로 명확히 정의하여 인바운드 규칙 설정 오류로 인한 보안 사고를 예방한다.
- NAT 및 엔드포인트 설정 자동화: 프라이빗 서브넷 인스턴스들의 외부 통신을 위한 NAT 인스턴스 설정(Source/Dest Check 해제 등)과 S3 게이트웨이 엔드포인트 연결을 위한 라우팅 테이블 갱신을 자동화하여 네트워크 신뢰성을 높인다.

### 장애 복구 및 고가용성 체계 강화

- 인프라를 코드로 정의하면 장애 발생 시 대응 속도를 획기적으로 개선할 수 있다.
- 자가 치유 구현: NAT 인스턴스 장애 시 ASG가 새 인스턴스를 생성하고, IaC 코드가 해당 리소스를 라우팅 테이블에 즉시 반영하는 로직을 구축할 수 있다.
- 신속한 재구축: 예기치 못한 재해로 인프라가 손실되더라도, 저장된 코드를 실행하여 최단 시간 내에 동일한 사양의 데이터베이스와 서버 환경을 복구할 수 있다.

### 변경 이력 관리와 협업 효율성

- PlanIt 협업 방식: 2명의 인프라 담당자가 배포와 클라우드 환경 구성을 모두 담당한다.
- 인프라의 버전 관리: Git과 같은 버전 관리 시스템을 사용하여 인프라의 변경 사항을 추적한다. DB 사양 변경이나 보안 정책 업데이트 이력을 기록하여 문제 발생 시 원인 파악과 롤백을 용이하게 한다.
- 문서화 대체: 잘 작성된 IaC 코드는 그 자체로 최신 상태의 인프라 명세서 역할을 하므로, 별도의 수동 문서 업데이트 없이 팀원 간의 원활한 협업을 지원한다.

# 2. IaC 설계

## 🔻 IaC 도구 선정

### IaC 도구 비교

- Terraform (HashiCorp)
    - 가장 널리 사용되는 선언형 IaC 도구로, HCL(HashiCorp Configuration Language)을 사용하여 인프라를 정의한다.
    - 장점
        - AWS뿐만 아니라 Cloudflare, Azure, GCP 등 3,000개 이상의 프로바이더를 지원하여 통합 관리에 최적화되어 있다.
        - 거대한 커뮤니티: 풍부한 모듈과 문서가 존재하여 문제 해결 및 학습이 용이하다.
        - Plan 기능: 실제 리소스를 생성하기 전 변경 사항을 미리 확인하여 안정적인 배포를 지원한다.
    - 단점
        - 라이선스 변경: 최근 BSL(Business Source License)로 전환되어 상업적 이용 시 제약이 발생할 수 있다.
        - 상태 파일 관리: tfstate 파일의 잠금(Locking)과 공유를 위해 S3 및 DynamoDB와 같은 백엔드 설정이 추가로 필요하다.
    - 비용
        - CLI 버전: 무료이다.
        - Terraform Cloud: 500개 리소스까지는 무료이나, 이후 리소스당 혹은 사용자당 비용이 발생한다.
- OpenTofu (Linux Foundation)
    - Terraform의 BSL 라이선스 전환에 대응하여 리눅스 재단에서 포크(Fork)한 완전 오픈소스 도구이다.
    - 장점
        - 완전한 오픈소스: Mozilla Public License 2.0을 따르며 상업적 제한이 없다.
        - Terraform 호환성: 기존 Terraform 코드와 워크플로우를 그대로 사용할 수 있어 전환 비용이 낮다.
        - 커뮤니티 주도: 특정 기업의 이익에 휘둘리지 않는 투명한 거버넌스를 유지한다.
    - 단점
        - 상대적으로 짧은 역사: Terraform에 비해 엔터프라이즈 환경에서의 안정성 검증 기간이 짧다.
    - 비용
        - 완전 무료: 별도의 유료 라이선스가 존재하지 않는다.
- AWS CloudFormation
    - AWS에서 공식적으로 제공하는 서비스로, YAML 또는 JSON 형식을 사용하여 AWS 리소스를 관리한다.
    - 장점
        - AWS 최적화: 신규 AWS 서비스의 지원 속도가 가장 빠르며, 콘솔과의 연동이 강력하다.
        - 자동 상태 관리: 사용자가 별도의 상태 파일을 관리할 필요가 없으며 AWS 내부에서 자동으로 처리한다.
        - 무료 사용: AWS 리소스를 생성하는 데 도구 자체의 비용이 들지 않는다.
    - 단점
        - 클라우드 종속성: AWS 전용 도구이므로 Cloudflare와 같은 외부 서비스와의 연동이 매우 복잡하거나 불가능하다.
        - 문법의 한계: 복잡한 로직을 구현하기 어렵고 파일 크기가 커질수록 가독성이 떨어진다.
    - 비용
        - 무료: 단, 사용자 정의 리소스 사용 시 람다 호출 비용 등이 발생할 수 있다.
- AWS CDK (Cloud Development Kit)
    - Java, Python, TypeScript 등 익숙한 프로그래밍 언어를 사용하여 인프라를 정의하는 고수준 프레임워크이다.
    - 장점
        - 개발자 친화적: 반복문, 조건문, 클래스 등 프로그래밍 문법을 사용하여 인프라 로직을 유연하게 짤 수 있다.
        - 추상화 수준: L2, L3 컨스트럭트를 사용하여 복잡한 설정을 몇 줄의 코드로 간소화할 수 있다.
    - 단점
        - 중간 단계의 복잡성: 결국 CloudFormation 템플릿으로 변환(Synthesis)되어 배포되므로, 문제 발생 시 두 영역을 모두 이해해야 한다.
    - 비용
        - 무료: 배포된 AWS 리소스 비용만 지불한다.
- Pulumi
    - Terraform과 유사하게 다양한 클라우드를 지원하면서도, 범용 프로그래밍 언어를 사용하는 현대적인 도구이다.
    - 장점
        - 강력한 로직 구현: 실제 프로그래밍 언어를 사용하므로 복잡한 인프라 종속성을 코드로 쉽게 처리한다.
        - 테스트 용이성: 일반적인 소프트웨어 테스트 프레임워크를 인프라 코드 검증에 활용할 수 있다.
    - 단점
        - 상태 관리 의존성: 기본적으로 Pulumi Cloud 서비스를 통해 상태를 관리하며, 이를 벗어날 경우 설정이 복잡하다.
    - 비용
        - 개인용: 무료이다.
        - 팀용: 관리 리소스 양에 따라 월별 과금이 발생한다.

### 도구 선정 - Terraform

- NAT 인스턴스 기반의 복잡한 네트워크 로직
    - NAT 인스턴스의 Source/Dest Check 해제와 ASG 기반의 자가 치유(Self-healing) 로직이 포함되어 있다.
    - 세밀한 속성 제어와 리소스 간의 의존성 관리에는 Terraform의 선언적 구조가 적합하다. 특히 NAT 인스턴스 장애 시 라우팅 테이블을 업데이트하는 Lambda 함수나 IAM 권한 등을 하나의 모듈로 묶어 관리하기 편리하다.

## 🔻 IaC 전환 범위

### IaC 관리 대상

- 공통 기반 및 상태 관리 (Backend)
    - 테라폼 자체의 운영을 위한 기초 자원을 코드로 관리한다. 이는 팀 프로젝트에서 인프라 변경 충돌을 방지하고 상태를 안전하게 보관하기 위함이다.
- 네트워크 및 연결 인프라
    - VPC 및 서브넷, 게이트웨이 및 라우팅, NAT 환경 등 서비스의 뼈대가 되는 가상 네트워크 환경 전체를 전환 범위에 포함한다.
- 계층별 보안 정책
    - 인스턴스와 데이터베이스를 보호하기 위한 방화벽 규칙을 계층화하여 정의한다.
- 컴퓨팅 리소스
    - 실제 서비스 로직이 구동되는 서버 자원을 코드로 정의하여 가변성을 제어한다.
- 데이터 및 스토리지
    - 영속성 데이터를 다루는 관리형 서비스들을 포함한다.
- 외부 서비스 연동
    - AWS 외부의 인프라 요소도 테라폼 프로바이더를 통해 통합 관리한다.
- SSL/TLS 인증서 발급 및 갱신
    - 인증서를 어떤 도메인에 연결할지, 그리고 검증을 위한 DNS 레코드를 생성하는 과정

### 제외 대상

- 민감한 비밀번호 및 접근 키
    - 대상: RDS 마스터 비밀번호, MongoDB 루트 계정 정보 등
    - 민감 정보를 테라폼 코드나 State 파일(tfstate)에 평문으로 저장하는 것은 보안상 매우 위험하다. AWS Secrets Manager나 Parameter Store에 수동으로 값을 입력한 뒤, 테라폼에서는 해당 경로를 참조만 하도록 설계하는 것이 안전하다.

## 🔻 네트워크 구조 정의

### VPC 및 서브넷 분리 전략

- 리전 및 네트워크 기본 설정
    - 대상 리전: 서울 리전(ap-northeast-2)
    - VPC CIDR 대역: 10.0.0.0/16
    - 가용 영역(AZ): 2개 활용(ap-northeast-2a, ap-northeast-2c)을 통한 고가용성 확보
- 서브넷 분리 전략
    - Public Subnet: 외부 인터넷과 연결되는 관문 역할. ALB(Application Load Balancer)와 NAT Instance 배치함.
    - Private Subnet a1(Application Layer): 외부에서 직접 접근 불가능한 영역. Backend WAS, AI WAS, Chat WAS, Queue(Message Broker) 배치함.
    - Private Subnet a2(Database Layer): 데이터 보안을 위해 가장 깊은 계층에 배치. MySQL, MongoDB 등 데이터베이스 전용 공간으로 활용함.

### 보안 그룹 정책

- ALB SG: 80, 443 포트를 전체 개방(0.0.0.0/0)하여 외부 트래픽 수용함.
- Application SG: ALB SG로부터 들어오는 8080 등 특정 포트만 허용하여 불필요한 노출 차단함.
- Database SG: Application SG의 소스 IP에서 오는 DB 포트(3306, 27017)만 허용함.

### 고가용성 및 확장성 설계

- NAT Instance
    - 자동 복구 설정
        - AWS CloudWatch Alarm과 EC2 Status Check를 연동함.
        - 인스턴스 상태 이상 감지 시 자동으로 인스턴스를 중지 및 재시작하여 가동 시간을 유지함.
- ASG
    - 설정: 트래픽 증가에 따라 EC2 인스턴스를 자동으로 확장하거나 축소함.
    - 가용성: 가용 영역 2개에 인스턴스를 균등하게 분배하여 특정 영역 장애 시에도 서비스 연속성 보장함.

## 🔻 IaC 환경 구성

- 상태 관리
    - Backend: Terraform Cloud(TFC)를 원격 백엔드로 사용합니다.
    - 상태 파일 잠금: TFC는 자체적으로 State Locking 기능을 제공하므로 DynamoDB와 같은 별도의 잠금용 DB가 필요하지 않다.
    - 보안: 상태 파일이 로컬이나 GitHub에 노출되지 않고 TFC 플랫폼 내에 암호화되어 저장되므로 보안성이 매우 높다.
- 코드 관리 및 워크플로우
    - 버전 관리: Terraform 코드는 GitHub 리포지토리에서 관리한다.
    - TFC-GitHub 연동: GitHub에 코드가 Push되면 Terraform Cloud가 이를 감지하여 `Plan` 및 `Apply`를 수행하는 VCS 기반 워크플로우를 구축한다.
    - 모듈 설계
        - `modules/network`: VPC, Subnet, Route Table, IGW, NAT Instance
        - `modules/security`: SG, IAM Role
        - `modules/compute`: EC2, ASG, ALB

# 3. IaC 구현

## 🔻 계정 및 저장소 준비

1. Terraform Cloud 계정 및 조직 설정
<img width="1082" height="430" alt="image" src="https://github.com/user-attachments/assets/b34b0e2e-aea1-47de-84f9-283d4a0ef0b7" />

2. GitHub Cloud Repo에 Terraform Cloud 연결
3. AWS 자격 증명 등록
<img width="850" height="508" alt="image" src="https://github.com/user-attachments/assets/c74253eb-8ca5-4e1f-b9aa-456cbfdd81a6" />

## 🔻 기초 환경 설정 코드 작성

### 1. 기초 네트워크 인프라 (`modules/network`)

- Subnet
- Route Table

### 2. 보안 그룹 및 IAM 설정 (`modules/security`)

- IAM
- Security Group

### 3. 영속성 리소스 (`modules/storage`)

- DB EC2
- EBS
- S3

### 4. 컴퓨팅 및 트래픽 제어 (`modules/compute`)

- EC2
- ASG
- ALB
- Cloudfront
- Route53

### 5. 외부 서비스 연동 (`modules/external`)

- RunPod

## 4. 배포 및 연결성 검증

- 인프라 프로비저닝: Terraform Plan 확인 후 실제 리소스 생성(Apply)
- 네트워크 연결성 테스트: 프라이빗 서브넷 내 인스턴스의 외부 통신(NAT) 및 S3 접근 확인
- 장애 복구 검증: NAT 인스턴스 강제 종료 시 ASG를 통한 자가 치유 및 라우팅 갱신 확인
