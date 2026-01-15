# DB 종류

- **결정(채택):**
    - MySQL

- **적용 범위/대상:**
    - 사용자(User)
    - 여행 일정 / 그룹
    - 게시글, 댓글, 좋아요
    - 알림
    - 권한 및 관계 데이터

- **요구사항(왜 필요했나):**
    - 사용자–게시글–댓글–좋아요–알림 간 **명확한 FK 관계** 필요
    - 다중 테이블 수정이 포함된 요청에서 **트랜잭션 롤백 보장** 필요
    - 목록 조회 시 **JOIN + 조건 필터링 + 정렬** 쿼리 다수 발생

- **대안(후보 기술):**
    - A안: PostgreSQL
    - B안: MongoDB

- **비교 및 트레이드오프:**
    - **장점(채택안):**
        - InnoDB 기반 ACID 트랜잭션 제공
        - FK 제약조건을 통한 데이터 무결성 강제 가능
        - JOIN, GROUP BY, ORDER BY 기반 조회 성능이 검증됨

    - **단점/리스크(채택안):**
        - 대규모 트래픽 환경에서 **복잡한 JOIN 쿼리 증가 시 성능 튜닝 필요**
        - 수평 확장(Sharding) 시 **애플리케이션 레벨의 설계 부담 증가**
        - JSON 기반 비정형 데이터 처리에는 구조적으로 적합하지 않음

    - **왜 대안을 안 골랐나(핵심 한 줄씩):**
        - PostgreSQL: 고급 SQL 기능은 강력하지만, 고급 쿼리 기능(JSONB, Window Function 등)은 본 서비스에서 사용 계획 없음. 현재 도메인에서는 MySQL 대비 **명확한 사용 이점이 없음**
        - MongoDB: FK, 조인 기반 무결성 보장이 어려워 핵심 도메인에 부적합

## **결론(최종 선택 이유 요약):**

본 서비스는 사용자–콘텐츠–상호작용 간 관계가 명확하고,

다중 테이블 수정이 빈번한 **트랜잭션 중심 도메인**이다.

이에 따라 FK 제약과 안정적인 ACID 트랜잭션을 제공하는

**MySQL이 요구사항에 가장 직접적으로 부합**한다.

---

# 채팅 DB 종류

- **결정(채택):**
    - MongoDB

- **적용 범위/대상:**
    - 채팅 메시지
    - 채팅방별 메시지 로그
    - 메시지 읽음 상태
    - 채팅 메타데이터

- **요구사항(왜 필요했나):**
    - 메시지 1건 단위로 **독립적인 저장**
    - 초당 다량의 insert 요청 발생
    - 채팅방 기준으로 **시간순 조회(index 기반)**가 핵심

- **대안(후보 기술):**
    - A안: MySQL
    - B안: PostgreSQL

- **비교 및 트레이드오프:**
    - **장점(채택안):**
        - 메시지 단위를 document로 바로 저장 가능
        - append-only 쓰기 패턴에 유리
        - `{roomId, createdAt}` 기준 인덱스 설계 용이

    - **단점/리스크(채택안):**
        - FK 제약이 없어 **참조 무결성을 DB 레벨에서 강제할 수 없음**
        - 다중 컬렉션 간 JOIN 기반 조회에는 적합하지 않음
        - 복잡한 트랜잭션이 필요한 도메인에는 부적합

    - **왜 대안을 안 골랐나(핵심 한 줄씩):**
        - MySQL: 대량 insert 상황에서 트랜잭션·인덱스 관리 비용이 커, 채팅의 append-only 쓰기 패턴과 맞지 않음
        - PostgreSQL: SON 지원은 강력하지만, 채팅은 관계형 처리보다 **쓰기 처리량과 단순 조회 패턴**이 더 중요했음

## **결론(최종 선택 이유 요약):**

> 채팅 데이터는
> 
> 
> **대량 insert와 시간순 조회에 최적화된 MongoDB를 사용한다.**
> 

---

# 캐시 / 인메모리

- **결정(채택):**
    - Redis

- **적용 범위/대상:**
    - 알림 미확인 개수
    - 좋아요 / 조회수 카운트
    - 세션 및 인증 보조 데이터
    - 빈번한 조회가 발생하는 집계 데이터

- **요구사항(왜 필요했나):**
    - 반복 조회되는 데이터에 대해 빠른 응답 필요
    - TTL 기반 데이터 관리
    - 다중 서버 환경에서 공유 가능한 캐시 계층 필요

- **대안(후보 기술):**
    - A안: 캐시 미사용 (DB 직접 조회)
    - B안: 애플리케이션 로컬 메모리 캐시
    - C안: Memcached

- **비교 및 트레이드오프:**
    - **장점(채택안):**
        - In-memory 기반 초고속 읽기/쓰기
        - TTL, Atomic 연산, Pub/Sub 등 서버 친화적 기능 제공
        - 캐시 외에도 다양한 보조 데이터 저장 용도로 활용 가능

    - **단점/리스크(채택안):**
        - FK 제약이 없어 **참조 무결성을 DB 레벨에서 강제할 수 없음**
        - 다중 컬렉션 간 JOIN 기반 조회에는 적합하지 않음
        - 복잡한 트랜잭션이 필요한 도메인에는 부적합

    - **왜 대안을 안 골랐나(핵심 한 줄씩):**
        - DB 직접 조회: 반복 트래픽 처리에 비효율
        - 로컬 메모리 캐시: 인스턴스 간 데이터 공유 불가
        - Memcached: 단순 KV 캐시에 한정됨

## **결론(최종 선택 이유 2~3줄 요약):**

> Redis는
> 
> 
> **고트래픽 환경에서 DB 부하를 분산시키는 핵심 계층**이다.
>
---
<h1>Java와 Spring - 버전별 차이</h1>
<ul>
<li>
<p><strong>결정(채택):</strong></p>
<ul>
<li>Java 21</li>
<li>Spring Boot 3.x</li>
</ul>
</li>
<li>
<p><strong>적용 범위/대상:</strong></p>
<ul>
<li>백엔드 API 서버 전반</li>
<li>인증/인가, 트랜잭션 처리</li>
</ul>
</li>
<li>
<p><strong>요구사항(왜 필요했나):</strong></p>
<ul>
<li>동시 요청이 많은 환경에서의 <strong>처리 효율 개선</strong></li>
<li>향후 성능 개선을 <strong>추가 설정 없이 활용 가능</strong></li>
</ul>
</li>
<li>
<p><strong>대안(후보 기술):</strong></p>

버전 | 특징 | 왜 대안을 안 골랐나
-- | -- | --
Java 11 | LTS | Spring Boot 3.x 미지원
Java 17 | LTS | virtual thread 미제공
Java 21 | LTS, 최신 JVM 개선 | 선택
Java 25 | 비 LTS | 안정성, 호환성 검증 부족


</li>
<li>
<p><strong>비교 및 트레이드오프:</strong></p>
<ul>
<li><strong>장점(채택안):</strong>
<ul>
<li>Virtual Thread 지원으로 <strong>동시성 처리 모델 확장 가능</strong></li>
<li>최신 JVM 최적화로 <strong>성능 및 리소스 효율 개선</strong></li>
<li>LTS 버전으로 <strong>장기 운영 및 유지보수 안정성 확보</strong></li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>왜 대안을 안 골랐나 (핵심 한 줄씩)</strong></p>
<ul>
<li><strong>Spring Boot 2.x:</strong> Java 21을 공식 지원하지 않아 장기 운영 기준에 부적합</li>
</ul>
</li>
<li>
<p><strong>NestJS:</strong> Java 기반 백엔드와의 기술 스택 일관성이 떨어짐</p>
</li>
<li>
<p><strong>FastAPI:</strong> 빠른 개발에는 적합하지만, 대규모 트랜잭션·보안·운영 측면에서 Spring 생태계 대비 검증 부족</p>
</li>
</ul>
<h2><strong>결론(최종 선택 이유 요약):</strong></h2>
<blockquote>
<p>Java 21은</p>
<p><strong>LTS 안정성과 최신 JVM 성능 개선을 동시에 확보할 수 있는 선택</strong>이다.</p>
<p>Spring Boot 3.xx는 인증, 트랜잭션, 데이터 접근까지 하나의 생태계로 안정적으로 가져갈 수 있어서 선택이다.</p>
</blockquote>
<hr>
<h1>Java – Kotlin / Node.js / Python 비교</h1>
<ul>
<li><strong>결정(채택):</strong>
<ul>
<li>Java</li>
</ul>
</li>
<li><strong>비교 및 트레이드오프:</strong>
<ul>
<li><strong>왜 대안을 안 골랐나:</strong></li>
<li>Node.js : Node.js는 기본적으로 한 개의 이벤트 루프에서 모든 요청을 처리하기 때문에 복잡한 트랜잭션 처리에 한계</li>
<li>Python : 한 프로세스 안에서는 한 번에 하나의 스레드만 CPU를 사용해야하기 때문에 병렬 처리 제약과 대규모 서버 운영 사례가 제한적이어서 제외</li>
<li>Kotlin : Kotlin은 Java보다 상대적으로 최근에 나왔기 때문에 운영 안정성 측면에서 Java가 더 적합하다고 판단</li>
</ul>
</li>
</ul>
<h2><strong>결론(최종 선택 이유 요약):</strong></h2>
<p>본 서비스는 사용자–콘텐츠–상호작용 간 관계가 명확하고,</p>
<p>다중 테이블 수정이 빈번한 <strong>트랜잭션 중심 도메인</strong>이다.</p>
<p>이에 따라 FK 제약과 안정적인 ACID 트랜잭션을 제공하는</p>
<p><strong>MySQL이 요구사항에 가장 직접적으로 부합</strong>한다.</p>
<hr>
<h1>Spring - 다른 프레임워크 비교 (AOP/DI)</h1>
<ul>
<li><strong>결정(채택):</strong>
<ul>
<li>Spring Boot</li>
</ul>
</li>
<li><strong>비교 및 트레이드오프:</strong>
<ul>
<li><strong>왜 대안을 안 골랐나:</strong>
<ul>
<li>NextJS : 프론트 중심 프레임워크라, <strong>트랜잭션/DI/AOP 같은 서버 표준 기능을 일관되게 적용하기엔 한계</strong></li>
<li>FastAPI : <strong>AOP 기반 공통 로깅/권한/트랜잭션을 프레임워크 레벨로 강제하기 어렵고</strong> 규모가 커질수록 구조를 직접 잡아야 함</li>
<li>Django : DI/AOP 기반으로 횡단 관심사를 표준 패턴으로 분리, 적용하는 구조는 제한적</li>
</ul>
</li>
</ul>
</li>
</ul>
<h2><strong>결론(최종 선택 이유 요약):</strong></h2>
<p>인증, 트랜잭션, 로깅 등</p>
<p><strong>횡단 관심사를 구조적으로 분리해야 하는 서버에서는 Spring이 가장 적합하다.</strong></p>
<!-- notionvc: ae28cd2f-17d4-4eb7-aa5f-46aa812d69b8 -->