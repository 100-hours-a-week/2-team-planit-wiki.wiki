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

<img width="1353" height="225" alt="스크린샷 2026-02-18 오후 10 25 46" src="https://github.com/user-attachments/assets/1272d9df-bafd-46e1-bd58-6669a0eaea28" />

### Route53

초기 설정: v1 가중치 0/255, v2 가중치 255/255

<img width="873" height="237" alt="스크린샷 2026-02-19 오전 1 34 21" src="https://github.com/user-attachments/assets/ac9aaaf2-48f4-4e94-9bd1-1eccce807202" />


# 3. 컴퓨팅 및 관리 서비스 설정

## **🔻 EC2 인스턴스 생성**

### v2 인스턴스 유형 선정

- v1 리소스 점유율
    - 네트워크/패킷 입출력 (1분간 최대)
        - 네트워크 입력: 1.26G / 출력: 352.7M
        - 패킷 입력: 1.02M / 출력: 905.84K
    - 메모리 점유율

항목 | 점유 메모리 (MiB) | 점유율 (%) | 비고
-- | -- | -- | --
MySQL | 603 MiB | 15.7% |  
Python | 530 MiB | 13.8% | AI 일정 생성 요청용 서버
Java (Spring) | 434 MiB | 11.3% | 백엔드 애플리케이션
Caddy | 37 MiB | 0.9% | 웹 서버 (매우 가벼운 수준)
OS (Kernel & System) | 272 MiB | 7.1% | 커널 및 기본 시스템 서비스

- v2 인스턴스  유형
    - Java - t4g small, 2GB
    - Python - t4g small, 2GB
    - NAT - t4g.small
        - v1에서 네트워크 입력 1.26GB는 초당 약 168Mbps, 패킷 입력 1.02M개는 초당 약 17,000 PPS(Packets Per Second)로 환산된다.
        - 가용 영역별 분산: 각 가용영역에 NAT를 독립적으로 배치하므로 피크 타임에 WAS가 양쪽 가용영역으로 분산되면 각 NAT 인스턴스는 해당 영역의 트래픽만 처리하면 된다.
        - t4g.small: 2 vCPU와 2GiB 메모리를 갖추고 있으며, 초당 약 2만 건 내외의 패킷을 처리하기에 적합하다. 현재 파악된 최대 패킷 수(약 1.7만 PPS)를 수용할 수 있는 가장 경제적인 선택지이다.
    - MySQL - t4g small, 2GB 2대, t4g nano, 0.5GB 1대
    - MongoDB - t4g small

## **🔻 S3+Cloudfront 정적 자원 서빙**

### 1. S3 버킷 생성

planit-v2-fe-s3-bucket

### 2. S3 버킷 Cloudfront에 연결

<img width="1307" height="503" alt="스크린샷 2026-02-19 오전 1 06 51" src="https://github.com/user-attachments/assets/4719db71-ddf7-4fe9-9175-204196b681b4" />

## **🔻 Inbound 접속 환경 구축**

<img width="978" height="323" alt="스크린샷 2026-02-19 오후 8 51 45" src="https://github.com/user-attachments/assets/f3d0cbfe-ea18-4366-a2c4-7f4b6ce93cc4" />

# 7. 무중단 배포 및 마이그레이션 전략

## 🔻 무중단 마이그레이션

### 목표

- DB 마이그레이션
    - 서비스 가동 중단 최소화: 데이터 규모가 클수록 전체 데이터를 복사하는 시간이 늘어나지만, CDC(Change Data Capture) 기술을 활용하여 복제 지연 시간을 0에 수렴하게 만든다.
    - 데이터 무손실 및 정합성 유지: 원본 DB와 대상 DB 간의 바이너리 로그 기반 실시간 동기화를 통해 이관 과정에서 발생하는 단 한 건의 사용자 요청도 누락되지 않도록 관리한다.
    - 복제 구조의 가용성 선제적 확보: 단일 노드 이관에 그치지 않고, v2 환경의 목표 형태인 Replica-Set과 Arbiter 구성을 단계적으로 완료하여 마이그레이션 이후 발생할 수 있는 장애에 즉각 대응한다.
- Canary 방식을 통한 인프라 안정성 검증
    - 점진적 트래픽 전환: v2 인프라로의 급격한 트래픽 유입 대신, 10%에서 100%까지 단계적으로 비율을 높여가며 신규 네트워크망(NAT 인스턴스, 프라이빗 서브넷 등)의 부하 처리 능력을 검증한다.
    - 롤백 용이성 극대화: v2 인프라에서 병목 현상이나 통신 장애가 감지될 경우, Route 53의 가중치 설정을 즉시 변경하여 트래픽을 기존 v1 인프라로 즉각 회귀시킨다.

### 시나리오

1. v2 인프라 구축 완료. Proxy SQL 세팅
    - 현재 상태
        - v1 읽기/쓰기 →  v1 DB
        - v2 읽기 → v2 DB  /  쓰기 → v1 DB
    - Proxy SQL 점검
        1. Replica 연결 상태 확인 (v2 DB에서 실행)
            1. sudo mysql -u root -p
            2. SHOW REPLICA STATUS\G  →  Replica_IO_Running과 Replica_SQL_Running이 둘 다 **Yes**인지 확인
2. v1 DB의 스냅샷 저장
    - 기존 데이터 보호하고, v2로 빠르게 옮기기 위해 스냅샷을 저장한다. (DB ins)
        
        ```bash
        # 실행
        cd /tmp
        mysqldump -h10.0.1.92 -P3307 -udumpuser -pdumptemp123 \
          --single-transaction --routines --triggers --events \
          --no-tablespaces --source-data=2 \
          planit_db > planit_db_snapshot.sql
          
        # 파일 생성 확인
        ls -la /tmp/planit_db_snapshot.sql
        
        # binlog 정보 포함 여부 확인
        head -30 /tmp/planit_db_snapshot.sql
        ```
        
    - v1 변경사항을 기록하기 위해 binlog position을 저장한다.
        
        ```bash
        # 실행
        mysql -h127.0.0.1 -P3306 -uplanit -pplanit22 -e "SHOW MASTER STATUS;" | tee /tmp/binlog_position.txt
        # 확인
        cat /tmp/binlog_position.txt
        ```
        
3. Primary-Read Replica 구조
    1. v2 DB가 v1 DB를 복제하여 Replication lag=0이 되도록 한다.
        1. `SHOW REPLICA STATUS\G`  →  ‘Seconds_Behind_Source: 0’ 인지 확인
4. v2 DB Primary로 승격
    - 역복제 설정으로 v1 DB를 Read Replica로, v2 DB를 Primary로 설정한다.
        1. v1 DB를 `SET GLOBAL read_only = ON;`으로 변경 (v1)
            
            ```bash
            # 설정
            mysql -h127.0.0.1 -P3307 -uroot -p -e "SET GLOBAL read_only = ON;"
            # 확인
            mysql -h127.0.0.1 -P3307 -uroot -p -e "SHOW VARIABLES LIKE 'read_only';"
            ```
            
        2. v2 DB에서 `Replication Lag = 0` 확인.
        3. v2 DB 승격  (v2 db)
            
            ```bash
            mysql -u root -p
            # 복제 중지 및 설정 초기화
            STOP REPLICA;
            RESET REPLICA ALL;
            # read_only 해제 (Primary로 쓰기 허용)
            SET GLOBAL read_only = OFF;
            # 확인
            SHOW VARIABLES LIKE 'read_only';
            ```
            
        4. 역복제 설정 (v2 db에서 실행)
            
            ```bash
            # (4-1) v2 바이너리 로그 포지션 확인 (v2 db)
            SHOW MASTER STATUS;
            
            # v1에 planit@'10.0.20.%' 복제 권한 부여 
            mysql -u root -p
            GRANT REPLICATION SLAVE ON *.* TO 'planit'@'10.0.1.%';
            FLUSH PRIVILEGES;
            
            #기존 소스 정리  (v1)
            STOP REPLICA;
            RESET REPLICA ALL;
            # v2를 소스로 지정 
            CHANGE REPLICATION SOURCE TO
              SOURCE_HOST='10.0.20.242',
              SOURCE_PORT=3306,
              SOURCE_USER='planit',
              SOURCE_PASSWORD='planit22',
              SOURCE_LOG_FILE='4-1에서_확인한_File',
              SOURCE_LOG_POS=4-1에서_확인한_Position;
            
            START REPLICA;
            SHOW REPLICA STATUS\G
            # Replica_IO_Running: Yes, Replica_SQL_Running: Yes
            ```
            
        5. ProxySQL에서 writer를 v2로 변경 (v2 BE)
            
            ```bash
            docker exec -it planit-proxysql mysql -h127.0.0.1 -P6032 -uadmin -padmin
            
            UPDATE main.mysql_servers SET hostgroup_id = 1 WHERE hostname = '10.0.1.92';
            UPDATE main.mysql_servers SET hostgroup_id = 0 WHERE hostname = '10.0.20.242';
            LOAD MYSQL SERVERS TO RUNTIME;
            SAVE MYSQL SERVERS TO DISK;
            
            # 확인
            SELECT hostname, port, hostgroup_id, status FROM runtime_mysql_servers;
            ```
            
    - 이때, 쓰기 요청이 잠시 불가능해지므로 백엔드에서 쓰기 요청을 여러차례 시도하도록 한다.
5. WAS 연결 후 서비스 정상 작동 및 DB 정합성이 검증 → DB 이전 완료
    
    `SHOW REPLICA STATUS\G`
    
    (v1) 
    
    ```bash
    mysql -h 127.0.0.1 -P 6032 -u admin -padmin -e "
      SELECT hostgroup_id, hostname, port, comment FROM mysql_servers ORDER BY hostgroup_id;
    "
    ```
    
    (v2)
    
    ```bash
    sudo docker exec planit-proxysql mysql -h 127.0.0.1 -P 6032 -u admin -padmin -e "
      SELECT hostgroup_id, hostname, port, comment FROM mysql_servers ORDER BY hostgroup_id;
    "
    ```
    
6. Route53 가중치 조절로 v2 인프라에 트래픽 분산
    1. 10%에서 100%까지 단계적으로 비율을 높여가며 트래픽 분산
    - 장애 발생 시 v2 트래픽 차단, DB 쓰기를 v1으로 하여 롤백
        
        **DB 역할 복구**
        
        1. v2 DB: SET GLOBAL read_only = ON;
            
            `mysql -u root -p -e "SET GLOBAL read_only = ON;”`
            
        2. v2 DB: v1 복제로 전환 (v1을 소스로 replication 설정)
            
            ```bash
            mysql -u root -p
            
            STOP REPLICA;
            RESET REPLICA ALL;
            
            mysql -h 127.0.0.1 -P 3307 -u root -p -e "SHOW BINARY LOG STATUS;"
            CHANGE REPLICATION SOURCE TO
              SOURCE_HOST='10.0.1.92',
              SOURCE_PORT=3307,
              SOURCE_USER='planit',
              SOURCE_PASSWORD='planit22',
              SOURCE_LOG_FILE='binlog.000XXX',
              SOURCE_LOG_POS=XXXX;
              
            START REPLICA;
            SHOW REPLICA STATUS\G
            ```
            
        3. v1: SET GLOBAL read_only = OFF; (다시 Primary)
            
            ```bash
            mysql -h 127.0.0.1 -P 3307 -u root -p -e "SET GLOBAL read_only = OFF;"
            mysql -h 127.0.0.1 -P 3307 -u root -p -e "SHOW VARIABLES LIKE 'read_only';" 
            ```
            
        4. v1: v2에 대한 replica 설정 제거
            
            ```bash
            mysql -h 127.0.0.1 -P 3307 -u root -p
            STOP REPLICA;
            RESET REPLICA ALL;
            EXIT;
            ```
            
        5. 필요 시 v2 → v1 방향 복제만 다시 구성 (v2가 v1 복제하도록)
        
        **ProxySQL writer를 v1으로 되돌리기** 
        
        (v1)
        
        ```bash
        mysql -h 127.0.0.1 -P 6032 -u admin -padmin
        UPDATE mysql_servers SET hostgroup_id = 0 WHERE hostname = '127.0.0.1' AND port = 3307;
        UPDATE mysql_servers SET hostgroup_id = 1 WHERE hostname = '10.0.20.242' AND port = 3306;
        
        LOAD MYSQL SERVERS TO RUNTIME;
        SAVE MYSQL SERVERS TO DISK;
        ```
        
        (v2)
        
        ```bash
        sudo docker exec -it planit-proxysql mysql -h 127.0.0.1 -P 6032 -u admin -padmin
        
        UPDATE mysql_servers SET hostgroup_id = 0 WHERE hostname = '10.0.1.92' AND port = 3306;
        UPDATE mysql_servers SET hostgroup_id = 1 WHERE hostname = '10.0.20.242' AND port = 3306;
        
        LOAD MYSQL SERVERS TO RUNTIME;
        SAVE MYSQL SERVERS TO DISK;
        
        SELECT hostgroup_id, hostname, port, comment FROM mysql_servers ORDER BY hostgroup_id;
        EXIT;
        ```
        
7. 안정성 검증 후 v2에 트래픽 100%

## 🔻 무중단 배포

### 목표

- 무중단 배포의 최우선 목표는 새로운 버전의 애플리케이션을 배포하는 과정에서도 사용자에게 서비스 끊김 없는 경험을 제공하는 것이다.
- 배포 주기가 짧은 백엔드 환경에서 가동 중지 시간을 완전히 제거하여 비즈니스 연속성을 확보하고 서비스 신뢰도를 높인다.
- 개별적으로 분리된 인스턴스 환경을 활용해 트래픽을 안전하게 교체함으로써 배포 시 발생할 수 있는 예기치 못한 장애 리스크를 분산한다.
- 빈번한 코드 변경 사항을 운영 환경에 즉시 반영할 수 있는 구조를 만들어 기술적 민첩성과 시장 경쟁력을 강화한다.
- 배포 직후 결함이 발견되더라도 즉각적인 롤백을 통해 서비스를 정상 상태로 빠르게 복구할 수 있는 안정적인 운영 환경을 구축한다.

### Instance Refresh + Rolling 배포 방식

- 작동 원리
    - 시작 템플릿 업데이트: 새로운 Docker 이미지 태그로 User Data를 수정하여 새 버전을 생성한다.
    - 배포 시작: ASG에서 Instance Refresh를 실행한다.
    - 교체 프로세스: 설정한 최소 정상 상태 백분율(50%)에 따라 기존 인스턴스를 하나씩 종료한다.
        - 새 템플릿으로 인스턴스를 생성하고 ALB 타겟 그룹에 등록한다.
        - ALB 헬스 체크가 통과되면 트래픽 인입을 시작하고 다음 인스턴스를 교체한다.
1. **사용자 데이터(User Data) 관리 방식**
    - **관리 구조**
        - 리포지토리 내 resources/user-data.sh 경로에 설정 스크립트를 위치시킨다. 이 파일에는 ProxySQL 설치, 서비스 환경 설정, Docker 컨테이너 실행 로직 등이 포함된다.
    - **배포 시 주입 방식**
        - GitHub Actions CD 과정에서 해당 파일을 읽어들여 AWS CLI의 시작 템플릿 생성 명령에 전달한다. 이 방식을 통해 인프라 설정 변경 사항을 코드 리뷰로 검토할 수 있으며, 배포마다 일관된 환경을 보장한다.
2. **배포 정책 및 리프레시 설정**
    - **최소 정상 상태 백분율 (50%)**
        - 배포 진행 중 가용 가능한 인스턴스 비율을 전체의 50%로 유지한다.
        - 인스턴스가 2대 이상인 경우: 절반의 서버가 트래픽을 처리하는 동안 나머지 절반을 순차적으로 교체한다.
        - 인스턴스가 1대인 경우: 50% 설정 시 기존 서버가 먼저 종료된 후 새 서버가 생성될 수 있으므로, 아주 짧은 서비스 중단이 발생할 가능성이 있다. 이를 방지하려면 인스턴스 리프레시 옵션 중 Surge 용량 기능을 활성화하여 새 서버를 먼저 띄운 후 기존 서버를 끄는 방식을 권장한다.
    - **인스턴스 웜업 (Instance Warmup)**
        - 새 인스턴스가 생성된 후 ProxySQL이 DB 연결 상태를 확인하고 WAS가 커넥션 풀을 정상적으로 생성할 때까지의 대기 시간을 설정한다. 이 기간 동안 ALB는 헬스 체크를 수행하며, 통과 전까지는 트래픽을 유입시키지 않는다.
3. **전체 배포 파이프라인 흐름**
    1. 빌드 및 푸시: GitHub Actions에서 이미지 빌드 후 SHA, 타임스탬프, prod 태그를 붙여 ECR에 푸시한다.
    2. 템플릿 업데이트: scripts/user-data.sh 내용을 포함하여 시작 템플릿의 새 버전을 생성한다.
    3. 리프레시 실행: ASG의 시작 템플릿을 최신 버전으로 변경하고 Instance Refresh를 트리거한다.
    4. 모니터링: 50% 가용성을 유지하며 순차 교체되는 과정을 감시하고 완료한다.






