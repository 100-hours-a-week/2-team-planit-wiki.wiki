### 🎯 핵심 목표: 가상머신(VM) 환경에서의 수동/자동 배포 흐름 이해 및 기초 인프라 구축

### 🔻 목차

[1. AWS 초기 인프라 구축](#1-AWS-초기-인프라-구축)

[2. RunPod 초기 인프라 구축](#2-RunPod-초기-인프라-구축)

[3. 도메인 및 접속 설정](#3-도메인-및-접속-설정)

[4. 서버 환경 구축](#4-서버-환경-구축)

[5. 자원 사용량 측정](#5-자원-사용량-측정)

<br>

# 1. AWS 초기 인프라 구축

## 🔻 IAM 권한 설정

### IAM 권한 설정 개요 

대상 | 목적 | 부여 권한(Managed Policy) | 비고
-- | -- | -- | --
클라우드 팀 | 인프라 생성/변경/운영 | AmazonEC2FullAccess, AmazonVPCFullAccess, CloudWatchFullAccess, AmazonS3FullAccess | 서비스 운영 전반 담당
클라우드 팀 | 비용/청구 정보 조회 | AWSBillingReadOnlyAccess | Billing 콘솔 접근은 별도 계정 설정 필요
백엔드/AI 팀 | 리소스 조회(모니터링/트러블슈팅) | ReadOnlyAccess | 변경/삭제 불가
서버 | 애플리케이션의 S3 데이터 접근 | (커스텀 정책) s3:PutObject, s3:GetObject, s3:DeleteObject | 버킷/경로(prefix) 단위로 제한
GitHub Actions (CI/CD) | 보안그룹 인바운드 설정 | AmazonEC2FullAccess | CD 단계에서 보안그룹 인바운드 임시 등록/해제

### **클라우드 팀 권한**

1. **서비스 제어 권한:** 클라우드 팀은 인프라 운영 주체로서 EC2/VPC/모니터링/S3 구성을 직접 관리한다.
    - AmazonEC2FullAccess
        - EC2 인스턴스 및 관련 리소스(보안그룹, EBS 등) 생성/수정/삭제
    - AmazonVPCFullAccess
        - VPC, Subnet, Route Table, NACL, IGW/NAT 등 네트워크 구성 관리
    - CloudWatchFullAccess
        - 로그/메트릭/알람/대시보드 생성 및 운영
    - AmazonS3FullAccess
        - S3 버킷 및 오브젝트(업로드/다운로드/삭제)와 버킷 설정(정책, CORS, Lifecycle 등) 관리
2. **비용 정보 조회 권한:** 클라우드 팀은 비용 추적 및 리소스 비용 관리 목적으로 Billing 조회 권한을 가진다.
    - AWSBillingReadOnlyAccess
        - 비용/청구 관련 조회 기능 접근(읽기 전용)

### **백엔드/AI 팀(사람 계정) 권한**

백엔드/AI 팀은 운영 리소스를 **조회**하여 상태 확인 및 원인 분석을 수행하되, 인프라 변경은 클라우드 팀을 통해 진행한다.

- ReadOnlyAccess
    - 대부분 AWS 서비스의 리소스 조회(Get/List/Describe) 권한
    - 생성/수정/삭제 권한은 포함하지 않음
- **서버(Role) S3 접근 권한(애플리케이션 전용)**
    - 서버는 유저 업로드 파일을 다루기 위해 S3에 접근하며, 권한은 **필요 작업만 최소 단위로 부여**한다.
        - s3:PutObject : 이미지 저장
        - s3:GetObject : 이미지 조회
        - s3:DeleteObject : 게시물 삭제/정리 시 이미지 삭제

### **GitHub Actions (CI/CD) 권한**

- 배포 자동화 권한: GitHub Actions는 CD 파이프라인에서 AWS 리소스(EC2 관련)를 제어하여 배포를 수행한다.
    - **AmazonEC2FullAccess**
- 보안그룹 인바운드 규칙 추가/해제(배포 시점에 GitHub Actions IP를 22번 포트로 임시 허용)
- EC2 및 관련 리소스 조회/관리(보안그룹, 네트워크 인터페이스 등)
- 운영 측면에서 배포 자동화를 위해 EC2 권한을 부여하되, 향후 안정화 이후에는 아래 범위로 권한을 축소하는 것을 권장한다.
    - AuthorizeSecurityGroupIngress, RevokeSecurityGroupIngress 중심의 최소 권한 정책
    - 대상 Security Group/리전 단위 제한


## **🔻 네트워크(VPC)**

### VPC 구성

- Public Subnet 1개
- Internet Gateway 연결, 라우팅 테이블 연결

## **🔻 보안 그룹(Security Group)**

### 인바운드 규칙

- SSH(22): ip 기반 제한
- HTTP(80): 0.0.0.0/0
- HTTPS(443): 0.0.0.0/0

<img width="1499" height="416" alt="스크린샷 2026-01-19 오후 7 14 26" src="https://github.com/user-attachments/assets/f5d51fd0-5d28-48c2-940a-63e06537d333" />

## 🔻 EC2 인스턴스 생성

<img width="1197" height="552" alt="스크린샷 2026-01-19 오후 7 33 13" src="https://github.com/user-attachments/assets/bdb2c169-c359-4197-9bf6-135728c75627" />

- 인스턴스 타입: **t4g.medium**
- 스토리지: **SSD 30GB**
- 목적: “서버 설정/배포 파이프라인/연결 테스트” 용도

## 🔻 S3 버킷 생성
<img width="1073" height="249" alt="스크린샷 2026-01-20 오후 4 28 15" src="https://github.com/user-attachments/assets/142de52b-b8c5-4eb5-ade0-336b8c283481" />

### CloudFront 적용
- ACM 인증서 발급
<img width="671" height="335" alt="스크린샷 2026-01-20 오후 7 28 44" src="https://github.com/user-attachments/assets/dd19efc8-ceeb-4d31-a5a1-ebf731dce094" />

- CloudFront 적용
<img width="1393" height="475" alt="스크린샷 2026-01-20 오후 4 49 39" src="https://github.com/user-attachments/assets/067849ba-9b92-475c-8c10-5030d9360dd4" />

- 오류 페이지 설정
    - HTTP error code
        - 502:	WAS가 꺼져 있을 때
        - 503:	서버 가용량 초과 및 점검 시
        - 504: 백엔드 응답 지연 시
    - Error caching minimum TTL
        - 중단 시 첫번째 사용자가 서버에 도달해 에러를 확인하고, 이후 사용자에게는 cloudfront가 캐싱해둔 페이지를 서빙한다.
        - 너무 짧게 설정하면 중단 상태에서 매우 잦은 빈도로 서버에 요청을 보내게 된다.
        - 너무 길게 설정하면 서버가 복구되어도 해당 시간만큼 에러 페이지가 띄워져있게 된다.
        - 배포 완료 후 즉각적인 확인이 중요하지만 서버 부하를 예방해야 하므로 10초로 설정한다.
    - Customize error response
        - 서비스에 알맞는 error page를 띄운다.
    - HTTP Response code
        - 503: 사용자에게 단순히 페이지가 안 나오는 것이 아니라, 서버 상태에 의한 일시적 중단임을 알린다.

<img width="1507" height="655" alt="스크린샷 2026-01-29 오후 2 42 45" src="https://github.com/user-attachments/assets/6904d952-3a90-49cd-8e82-accef9c8854c" />


# 2. RunPod 초기 인프라 구축

## **🔻 LLM 모델 배포 계획**

### Pod 컨테이너 유형 선정

- 사용 LLM 모델
    - wicaksana-bithealth/Text-To-SQL-GPT-OSS-20B-Finetuned
- 최소 요구 스펙 : 위 모델을 안정적으로 실행하기 위한 최소 요구 스펙.
    - 모델 볼륨: 15 GB
    - GPU 메모리: 15 GB
    - KV Cache: 약 6~7 GB
    - 총 필요 VRAM: 약 22GB

GPU 모델 | VRAM (GB) | 시스템 RAM (GB) | vCPU | 추론 속도 (상대적) | 비용 (gpu + disk)
-- | -- | -- | -- | -- | --
RTX A4000, RTX | 16 | - | 9 | 보통 | 약 $0.25
RTX A5000 | 24 | 25 | 9 | 높음 | 약 $0.29
RTX 3090 | 24 | 124 | 32 | 높음 | 약 $0.46
RTX 4090 | 24 | 31 | 12 | 매우 높음 | 약 $0.59
RTX A6000 | 48 | 50 | 8 | 매우 높음 | 약 $0.49

RTX A5000은 VRAM 24GB로 요구사항(22GB)을 충족하면서도, 시간당 비용이 3090/4090 대비 낮아 가성비가 좋다. 따라서 현재 예산/성능 요구에 가장 적합한 선택으로 판단했다.

### Pod 컨테이너 설정

Pod 생성 시 아래와 같이 환경을 구성합니다.

- GPU모델 : RTX A5000
- Pod Template: vllm(상세 내용 미정)
- LLM 모델 : wicaksana-bithealth/Text-To-SQL-GPT-OSS-20B-Finetuned
- 스토리지 설정:
    - Container Disk: 10 GB (실행 시 필요한 라이브러리 저장하기 위한 공간)
    - Volume Disk: 30 GB (모델 및 기타 파일을 저장하기 위한 공간)
- 네트워크 포트:
    - 8000/TCP: API 엔드포인트
    - 22/TCP: SSH 접속
- GPU Count: 1
- Container Start Command : 미정

### Pod 운영 계획

RTX A5000 운영을 위한 Pod 실행 계획입니다.

1. 운영 기간
    - 테스트 기간 : 2일 (26.01.31-26.02.01)
    - 서비스 기간 : 49일 (26.02.02-26.03.22)
    - 합계 : 51일 (26.01.31-26.03.22)
2. 운영 시간
    - 정규 운영 시간: 매일 PM 02:00 ~ AM 02:00 (총 12시간)
    - 특별 운영 (오픈 이벤트): 02월 02일 AM 08:00 ~ AM 10:00 (총 2시간, 정규 운영 시간과 별개로 추가 운영)


# 3. 도메인 및 접속 설정

## 🔻 도메인 구입

<img width="511" height="253" alt="스크린샷 2026-01-19 오후 4 52 33" src="https://github.com/user-attachments/assets/d722e3be-2b5b-408c-97af-bbc301e1d0ed" />

## 🔻 접속 설정

### 탄력적 IP 할당

<img width="1780" height="323" alt="스크린샷 2026-01-19 오후 4 53 20" src="https://github.com/user-attachments/assets/b67c18aa-06ea-4f4b-89ec-788cd5f5080f" />

### DNS

<img width="1483" height="343" alt="스크린샷 2026-01-19 오후 5 11 55" src="https://github.com/user-attachments/assets/d9aad6af-1027-4c24-af89-e9cec2807b7e" />

### Caddy 설정

- caddyfile

```toml
planit-ai.store {
    # 정적 파일이 위치한 경로 지정
    root * /usr/share/caddy/dist

    # 압축 전송 활성화 (성능 최적화)
    encode zstd gzip

    # API 요청 처리 (Reverse Proxy)
    # /api/로 시작하는 요청은 백엔드 서버로 보냅니다.
    handle /api/* {
        reverse_proxy localhost:8080
    }

    # 그 외 모든 요청 처리 (정적 파일 및 SPA 대응)
    handle {
        # 요청한 파일이 없으면 index.html을 보여줌
        try_files {path} /index.html
        
        # 정적 파일 서빙 활성화
        file_server
    }
}
```

단일 인스턴스이므로 WAS가 동일한 인스턴스에 띄워진다. → localhost:8080
`certificate obtained successfully` → https 적용 완료 확인


# 4. 서버 환경 구축

## 🔻 WS

### 배포 (정적 파일 업로드)

```toml
# 로컬 PC 터미널에서 실행
npm install
npm run build

# 프론트 정적 파일 전송
scp -i "planit-keypair.pem" -r ./프론트파일경로/dist/* ubuntu@3.39.61.9:/home/ubuntu/temp_dist/

# 서버 터미널에서 실행
# 파일 옮기고 권한 부여
sudo cp -r /home/ubuntu/temp_dist/* /usr/share/caddy/dist
sudo chown -R caddy:caddy /usr/share/caddy/dist
```

- 업로드 결과 확인
<img width="1459" height="839" alt="스크린샷 2026-01-20 오후 7 23 49" src="https://github.com/user-attachments/assets/496d2765-9747-4b09-92f0-5471c3b7948c" />

index.html가 도메인에 올바르게 업로드된 화면

## 🔻 WAS

### Java 21 설치

```bash
# 패키지 목록 업데이트
sudo apt update

# OpenJDK 21 설치
sudo apt install openjdk-21-jdk -y

# 설치 확인
java -version
```

- 배포

```bash
# 로컬에서 실행
./gradlew clean build

scp -i "/경로/to/planit-keypair.pem" \
./build/libs/planit-0.0.1-SNAPSHOT.jar \
ubuntu@3.39.61.9:/home/ubuntu/

# 인스턴스에서 실행
sudo mv /home/ubuntu/planit-0.0.1-SNAPSHOT.jar /var/www/planit/backend/
cd /var/www/planit/backend
nohup java -jar -Dspring.profiles.active=prod planit-0.0.1-SNAPSHOT.jar > app.log 2>&1 &

tail -f app.log
curl -I https://planit-ai.store/api/health
```

<img width="611" height="163" alt="스크린샷 2026-01-20 오후 8 25 40" src="https://github.com/user-attachments/assets/985220d9-132c-43aa-87f3-3b79457fb132" />

WAS health check 완료 화면

## 🔻 AI

### python 3.11 설치

```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository -y ppa:deadsnakes/ppa
sudo apt update

sudo apt install -y python3.11

python3.11 -V
```

- 배포

```bash
# 로컬 실행
uv sync --frozen

uv build

scp -i planit-keypair.pem planit_agent-0.1.0-py3-none-any.whl ubuntu@3.39.61.9:/tmp

# 인스턴스 실행
python3 -m venv ~/planit-venv
source ~/planit-venv/bin/activate
pip install --upgrade pip
pip install planit_agent-0.1.0-py3-none-any.whl

nohup uvicorn app.main:app --host 0.0.0.0 --port 8000 > ~/ai.log 2>&1 &
```

## 🔻 DB

- MySQL 설치

```bash
# 패키지 목록 업데이트
sudo apt update

# MySQL 서버 설치
sudo apt install mysql-server -y
```

mysql 유저 생성
```bash
-- 1. 프로젝트 전용 데이터베이스 생성
CREATE DATABASE planit_db;

-- 2. 유저 생성
CREATE USER '****'@'localhost' IDENTIFIED BY '****';

-- 3. 생성한 유저에게 데이터베이스 접근 권한 부여
GRANT ALL PRIVILEGES ON planit_db.* TO '****'@'localhost';

-- 4. 변경 사항 적용 및 나가기
FLUSH PRIVILEGES;
EXIT;
```

## 🔻 Timezone 설정

```bash
sudo timedatectl set-timezone Asia/Seoul
```


## 🔻 로그 관리 프로세스

### 목적

백엔드/AI/CADDY 로그 파일이 장시간 누적되며 디스크 용량을 고갈시키는 문제를 방지하기 위해, 로그를 주기적으로 회전하고 압축 및 보관 개수 관리를 수행한다. 

### 동작 방식

- 매일 대상 로그 파일을 **회전 파일로 복사**하고, 기존 로그 파일은 **0바이트로 초기화**하여 같은 경로로 계속 로그가 기록되도록 유지
- 회전된 로그는 날짜가 포함된 파일명으로 생성되며 일정 개수만 남기고 오래된 파일은 자동 삭제
- 회전된 로그 파일은 gzip으로 압축되어 저장 공간을 절약

### 대상 로그 파일 위치

- Backend: /var/www/planit/backend/app.log
- AI: /var/www/planit/ai/app.log
- Caddy Access: /var/log/caddy/access.log (미정)
- Caddy Error: /var/log/caddy/error.log(미정)

### 사전 준비

- logrotate 설치 확인

```bash
logrotate --version

# 미설치 시 
sudo apt-get update
sudo apt-get install -y logrotate
```

- 로그 디렉토리/파일 존재 및 권한 확인

```bash
ls -al /var/www/planit/backend/app.log
ls -al /var/www/planit/ai/app.log
ls -al /var/log/caddy
```

- logrotate  설정

```bash
sudo vi /etc/logrotate.d/planit

## 설정 파일 내용
/var/www/planit/backend/app.log
/var/www/planit/ai/app.log
/var/log/caddy/access.log
/var/log/caddy/error.log
{
  daily
  rotate 14
  missingok
  notifempty
  compress
  delaycompress
  dateext
  dateformat -%Y%m%d
  copytruncate
  su root root
  create 0644 root root
}
```

### 실행 검증

- 동작 실행

```bash
# 실제 회전 없이 동작 확인
sudo logrotate -d /etc/logrotate.d/planit

# 즉시 회전(강제 실행)
sudo logrotate -f /etc/logrotate.d/planit
```

- 결과 확인


# 5. 자원 사용량 측정
<img width="643" height="457" alt="스크린샷 2026-01-20 오후 8 44 52" src="https://github.com/user-attachments/assets/34138008-5058-4ce8-82ff-806b2fedda12" />

- CPU
    - 애플리케이션이 사용하는 비중 0.2%
- 메모리
    - 총 메모리: 약 4GB
    - 점유 메모리: 약 1GB
    - 여유 메모리: 2.8GB