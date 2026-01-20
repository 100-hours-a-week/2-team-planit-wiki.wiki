핵심 목표: 가상머신(VM) 환경에서의 수동/자동 배포 흐름 이해 및 기초 인프라 자동화하기

# 빅뱅 배포 구현 (VM 환경에서의 애플리케이션 실행)

## 1. AWS 초기 인프라 구축

### 1. IAM 권한 설정

- 클라우드
    - AdministratorAccess 부여

- 백엔드, AI
    - ReadOnlyAccess 부여

### 네트워크 (VPC)

- VPC 구성
    - Public Subnet 1개
    - Internet Gateway 연결, 라우팅 테이블 연결

### 보안 그룹

- 인바운드 규칙 
  - SSH(22): ip 기반 제한
  - HTTP(80): 0.0.0.0/0
  - HTTPS(443): 0.0.0.0/0

<img width="1499" height="416" alt="스크린샷 2026-01-19 오후 7 14 26" src="https://github.com/user-attachments/assets/f5d51fd0-5d28-48c2-940a-63e06537d333" />

### 4. 인스턴스 생성

- 인스턴스 타입: **t4g.medium**
- 스토리지: **SSD 30GB**
- 목적: “서버 설정/배포 파이프라인/연결 테스트” 용도











