# 1. v2 인프라 아키텍처

![v2 인프라](https://github.com/user-attachments/assets/a042b964-dec4-4309-b3c8-30ce2c45ca77)

# 2. AWS 기초 네트워크 및 인프라 구축

## **🔻 네트워크 설계**

### VPC

- v1 인스턴스와 동일 VPC에 배치

### Region 및 Subnet

- ap-northeast-2a
    - planit-v2-public-subnet-a
    - planit-v2-private-subnet-a
    - planit-v2-db-subnet-a
- ap-northeast-2c
    - planit-v2-public-subnet-c
    - planit-v2-private-subnet-c
    - planit-v2-db-subnet-c

### 라우팅 테이블

<img width="1147" height="327" alt="스크린샷 2026-02-18 오전 12 56 34" src="https://github.com/user-attachments/assets/7246abe2-4207-44a1-997f-91c11dda98e1" />

## 🔻 부하 분산 및 보안

### 보안그룹

- planit-v2-alb-sg
    - 인바운드
        - HTTP  TCP  80  CloudFront
        - HTTPS  TCP  443  CloudFront
        - TCP  80  AI-SG
    - 아웃바운드
        - TCP  8080  BE-SG
        - TCP  8081  BE-SG
- planit-v2-be-sg
    - 인바운드
        - TCP  8080  ALB-SG
        - TCP  8081  ALB-SG
    - 아웃바운드
        - MySQL  TCP  3306  DB-SG
        - TCP  27017  DB-SG
        - TCP  6379  Queue-SG
        - HTTPS  TCP  443  모든트래픽
- planit-v2-ai-sg
    - 인바운드
        - TCP  8000  ALB-SG
    - 아웃바운드
        - MySQL  TCP  3306  DB-SG
        - TCP  27017  DB-SG
        - HTTPS  TCP  443  모든트래픽
- planit-v2-queue-sg
    - 인바운드
        - TCP  6379  BE-SG
    - 아웃바운드
        - 모든 트래픽
- planit-v2-db-sg
    - 인바운드
        - MySQL  TCP  3306  BE-SG
        - MySQL  TCP  3306  AI-SG
        - TCP  27017  BE-SG
        - TCP  27017  AI-SG
    - 아웃바운드
        - HTTPS  TCP  443  모든트래픽
- planit-v2-nat-sg
    - 인바운드
        - HTTP  TCP  80  PrivateSubnet대역
        - HTTPS  TCP  443  PrivateSubnet대역
    - 아웃바운드
        - HTTP  TCP  80  모든트래픽
        - HTTPS  TCP  443  모든트래픽

### ASG

- BE WAS
    - 리소스 기반 자동 증설
    - 스케줄 기반 증설

<img width="1069" height="285" alt="스크린샷 2026-02-18 오후 5 16 07" src="https://github.com/user-attachments/assets/dd188366-f371-4236-92ca-797c75c6d109" />

- AI WAS
    - 리소스 기반 자동 증설
    - 스케줄 기반 증설

### ALB

- 외부 to BE
    - 리스너: HTTP 80
    - 규칙
        - /api/ws/* → Web Socket 인스턴스
            - 고정 on → 고정 유형: 로드 밸런서 생성 쿠키
        - /api/* → BE 인스턴스
        - /ai/* → AI 인스턴스

<img width="1005" height="407" alt="스크린샷 2026-02-18 오후 10 21 38" src="https://github.com/user-attachments/assets/fd41f335-fcdd-4de9-b347-51f503c047dd" />

- WAS to AI
    - 리스너: HTTP 5000
    - 대상그룹: AI 인스턴스

### ACM









