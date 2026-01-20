핵심 목표: 가상머신(VM) 환경에서의 수동/자동 배포 흐름 이해 및 기초 인프라 자동화하기

# 빅뱅 배포 구현 (VM 환경에서의 애플리케이션 실행)

## 1. AWS 초기 인프라 구축

### 1. IAM 권한 설정

- 클라우드
    - AdministratorAccess 부여

- 백엔드, AI
    - ReadOnlyAccess 부여

### 2. 네트워크 (VPC)

- VPC 구성
    - Public Subnet 1개
    - Internet Gateway 연결, 라우팅 테이블 연결

### 3. 보안 그룹

- 인바운드 규칙 
  - SSH(22): ip 기반 제한
  - HTTP(80): 0.0.0.0/0
  - HTTPS(443): 0.0.0.0/0

<img width="1499" height="416" alt="스크린샷 2026-01-19 오후 7 14 26" src="https://github.com/user-attachments/assets/f5d51fd0-5d28-48c2-940a-63e06537d333" />

### 4. 인스턴스 생성

- 인스턴스 타입: **t4g.medium**
- 스토리지: **SSD 30GB**
- 목적: “서버 설정/배포 파이프라인/연결 테스트” 용도

<img width="1197" height="552" alt="스크린샷 2026-01-19 오후 7 33 13" src="https://github.com/user-attachments/assets/bdb2c169-c359-4197-9bf6-135728c75627" />

## 2. RunPod 초기 인프라 구축

- 모델
    - wicaksana-bithealth/Text-To-SQL-GPT-OSS-20B-Finetuned
    - 모델 크기: 약 **20GB**

- 서버리스 일정 생성(콜드스타트/실행) 예상: **약 5분**
    - 예상 비용
        - **RAM 16GB** : 약 **49.5원**
        - **RAM 24GB** : 약 **58.5원**


## 2. 도메인 및 접속 설정

### 도메인 구입

<img width="511" height="253" alt="스크린샷 2026-01-19 오후 4 52 33" src="https://github.com/user-attachments/assets/d722e3be-2b5b-408c-97af-bbc301e1d0ed" />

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
certificate obtained successfully → https 적용 완료 확인

## 3. 서버 환경 구축

### WAS

- Java 21

```bash
# 패키지 목록 업데이트
sudo apt update

# OpenJDK 21 설치
sudo apt install openjdk-21-jdk -y

# 설치 확인
java -version
```

### DB

- MySQL

```bash
# 패키지 목록 업데이트
sudo apt update

# MySQL 서버 설치
sudo apt install mysql-server -y
```

### Timezone 설정

```bash
sudo timedatectl set-timezone Asia/Seoul
```