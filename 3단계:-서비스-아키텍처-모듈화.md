# 0. 모듈 분리 기준
1. 도메인 별 분리
	- 핵심 비지니스 모델별로 분리
2. 데이터 구조 별 분리
	- 서로 다른 데이터 구조를 가지거나 데이터 구조를 포함 하는 경우로 분리
3. 변경이 자주 발생하는 경우
	- 변경이 발생하는 경우 분리
4. 외부 의존성의 여부
	- 외부 의존성을 가지는 경우 Client 모듈을 이용하여 

# 1.  전체 아키텍처 개요
```mermaid
graph TD
    %% 스타일 정의
    classDef default stroke-width:1px;
    classDef apiServer stroke-width:2px;
    classDef persona stroke-width:2px;
    classDef chatbot stroke-width:2px;
    classDef schedule stroke-width:2px;
    classDef poi stroke-width:2px;
    classDef inference stroke-width:2px;
    classDef nodeStyle stroke:#333,rx:5,ry:5;

    %% 외부 백엔드
    Backend[백엔드]:::nodeStyle

    %% API 서버 영역
    subgraph APIServer [API Server]
        direction TB
        
        API_Uvicorn[uvicorn]:::nodeStyle
        API_FastAPI[Fast API]:::nodeStyle

        %% 페르소나 생성 서브그래프
        subgraph PersonaGen ["페르소나 생성 (Langchain)"]
            direction TB
            PersonaNode[여행 페르소나<br>생성]:::nodeStyle
        end

        %% 챗봇 서브그래프
        subgraph ChatBotGroup ["챗봇 (LangGraph)"]
            direction TB
            ChatBot[Chat Bot]:::nodeStyle
            SchDel[일정 삭제]:::nodeStyle
            SchEdit[일정 수정]:::nodeStyle
            SchAdd[일정 추가]:::nodeStyle
            
            ChatBot --> SchDel
            ChatBot --> SchEdit
            ChatBot --> SchAdd
        end

        %% 일정 생성 서브그래프
        subgraph ScheduleGroup [일정 생성]
            direction TB
            SchAgent[일정 관리 에이전트]:::nodeStyle
            SchCreate[일정 생성]:::nodeStyle
            SchAdjust[일정 조정]:::nodeStyle
            StaticCheck[정적 제한 검증]:::nodeStyle
            
            SchAgent --> SchCreate
            SchAgent --> SchAdjust
            SchAgent --> StaticCheck
        end

        %% POI 검색 서브그래프
        subgraph POIGroup [POI 검색]
            direction TB
            POISearch[POI 검색]:::nodeStyle
            WebSearch[Web 검색]:::nodeStyle
            VectorDB[벡터 DB]:::nodeStyle
            InfoSum[정보 요약]:::nodeStyle
            PersonaCheck[페르소나 검증]:::nodeStyle
            
            POISearch --> WebSearch
            POISearch -- 정보 검색 쿼리 요청 --> VectorDB
            WebSearch --> InfoSum
            VectorDB -- 정보 전달 --> InfoSum
            InfoSum --> PersonaCheck
        end

        %% LLM 관련 노드
        LLMReq[LLM 요청]:::nodeStyle
        LLMClient[LLM Client]:::nodeStyle

        %% API Server 내부 연결
        API_Uvicorn <-->|응답 생성 / 요청 전달| API_FastAPI
        
        %% FastAPI <-> 페르소나
        API_FastAPI -->|사용자 페르소나| PersonaNode
        PersonaNode -->|사전 몰입 + 페르소나 생성 요청| API_FastAPI

        %% FastAPI <-> 챗봇
        API_FastAPI -->|일정 생성 요청| ChatBot
        ChatBot -->|여행 일정| API_FastAPI

        %% FastAPI <-> 일정 생성
        API_FastAPI -->|챗봇 유선| SchAgent
        SchAgent -->|요청 결과 전달| API_FastAPI

        %% POI 연결
        SchAdd -->|POI 요청| POISearch
        SchCreate -->|POI 요청| POISearch
        SchCreate -.->|POI 리스트| POISearch
        
        %% LLM 연결 흐름
        PersonaNode <--> |LLM 호출|LLMClient
        InfoSum -->|정보 요약 요청| LLMReq
        LLMReq -->|요약 결과| InfoSum
        LLMReq <--> |LLM 호출|LLMClient
        

    end

    %% 추론 서버 영역
    subgraph InfServer [추론 서버]
        direction LR
        Inf_Uvicorn[uvicorn]:::nodeStyle
        Inf_FastAPI[Fast API]:::nodeStyle
        Inf_Model[추론 모델]:::nodeStyle

        Inf_Uvicorn -->|요청 전달| Inf_FastAPI
        Inf_FastAPI -->|참조 전달| Inf_Model
        Inf_Model -->|토큰| Inf_FastAPI
        Inf_FastAPI -->|스트림 생성| Inf_Uvicorn
    end

    %% 전체 시스템 연결
    Backend <--> API_Uvicorn
    LLMClient -->|유입| Inf_Uvicorn
    Inf_Uvicorn -->|토큰 전달| LLMClient

    %% 스타일 적용
    class APIServer apiServer
    class PersonaGen persona
    class ChatBotGroup chatbot
    class ScheduleGroup schedule
    class POIGroup poi
    class InfServer inference
```
## 구성 요소

| 모듈                                | 역할                                        |
| --------------------------------- | ----------------------------------------- |
| API Server (Uvicorn + FastAPI)    | 외부 단일 진입점(API Gateway) 및 오케스트레이션          |
| 페르소나 생성 (LangChain)               | 여행 페르소나 생성/갱신                             |
| 챗봇 (LangGraph)                    | 대화 상태 기반 일정 CRUD(추가/수정/삭제) 의도 처리          |
| 일정 관리 에이전트                        | 일정 생성/조정 및 정적 제한(정책·제약) 검증                |
| POI 검색 모듈                         | POI 탐색(Web/Vector DB), 정보 요약, 페르소나 적합성 검증 |
| LLM 요청 / LLM Client               | 프롬프트/툴/스트리밍 응답을 표준화하여 추론 서버에 위임           |
| 추론 서버 (Uvicorn + FastAPI + 추론 모델) | 모델 추론 및 토큰 스트리밍 제공                        |
| 벡터 DB                             | POI/문서 임베딩 기반 검색(RAG)                     |
## 사용자 주요 흐름
### 페르소나 생성
```mermaid
flowchart 

  %% 페르소나 생성
  subgraph S1[페르소나 생성]
    B1[Backend] --> A1[API Server]
    A1 --> P1[페르소나 생성]
    P1 --> L1[LLM Client/추론 서버]
    L1 --> R1[페르소나 반환]
  end
```
### 챗봇 기반 일정 CRUD
```mermaid
flowchart 

%% 챗봇 기반 일정 CRUD
  subgraph S2[챗봇 기반 일정 CRUD]
    B2[Backend] --> A2[API Server]
    A2 --> C2["챗봇 (LangGraph)"]
    C2 -->|필요 시| O2[일정 관리]
    C2 -->|필요 시| S2P[POI 검색]
    S2P --> |데이터 전달| C2
    O2 --> |데이터 전달| C2
  end
```
### 일정 생성
```mermaid
flowchart 

  %% 일정 생성
  subgraph S3[일정 생성]
    B3[Backend] --> A3[API Server]
    A3 --> M3[일정 관리 에이전트]
    M3 --> P3["POI 검색 (POI 리스트)"]
    P3 --> G3[일정 생성/검증]
    G3 --> R3[반환]
  end
```

# 3. 모듈별 책임과 기능

## 3.1 API Server (Uvicorn + FastAPI)
##### 분기 기준
- **데이터 구조 별 분리:** 외부 공개 API 스키마(요청/응답 DTO) 표준화가 필요
- **외부 의존성의 여부:** Backend와 통신하는 집입점
##### 책임
- 외부 요청의 **단일 진입점(API Gateway)** 역할 수행
- 요청 라우팅
##### 주요기능
- REST API 제공(필요 시 
- 챗봇 응답에 대한SSE 스트리밍 프록시
- 요청/응답 스키마 관리 및 버저닝
##### 분리시 장점
- Backend 단순화
- 변경사항이 Backend에 전파되지 않음
- 내부 모듈의 독립 개발/테스트/배포가 쉬워짐
- 장애 격리(특정 모듈 장애 시 폴백) 및 운영 관측성 강화
##### 분리시 단점
- 네트워크 홉/레이어 증가로 지연 및 장애 지점 증가 가능
- API 스키마/버전 관리 비용 증가

| 항목    | 내용                                                             |
| ----- | -------------------------------------------------------------- |
| 책임    | 외부 단일 진입점으로서 요청 라우팅을 수행한다.                                     |
| 주요 기능 | REST API 제공, 요청/응답 스키마 관리, 모듈 호출 순서 제어, 타임아웃/재시도, 스트리밍 응답 프록시. |
| 분리 이유 | Backend를 단순화하고, 도메인 모듈을 느슨하게 결합하여 독립 개발/테스트/스케일링이 가능하도록 한다.    |

## 3.3 페르소나 생성 모듈 (LangChain)
##### 분기 기준
- **도메인 별 분리:** 사용자 선호/제약을 구조화하는 페르소나
- **데이터 구조 별 분리:** Persona 스키마 중심
- **변경이 자주 발생하는 경우:** 프롬프트/체인/템플릿 실험이 잦음
##### 책임
- 사용자 입력/이력 기반 페르소나를 생성하고, 이후 일정/추천 모듈이 활용 가능한 형태로 제공
##### 주요기능
- 페르소나 생성/갱신 프롬프트 체인 구성
- Persona를 LLM이 이해할 수 있는 자연어로 변경
##### 분리시 장점
- 프롬프트 실험를  빠르게 반복 가능
- 페르소나 산출물(데이터 구조)을 표준화하여 재사용성 증가
##### 분리시 단점
- 페르소나 스키마 변경 시 하위 모듈(일정/POI 필터)과 계약 조정 비용 발생 가능

| 항목    | 내용                                                                 |
| ----- | ------------------------------------------------------------------ |
| 책임    | 사용자 입력/이력 기반의 '여행 페르소나'를 생성·갱신하여 이후 일정 생성/추천의 기준으로 제공한다.           |
| 주요 기능 | 페르소나 스키마 생성(선호/예산/동행/스타일/금지사항), 요약 및 지속성(스토리지 연동 시), 사전 응답 템플릿 생성. |
| 분리 이유 | 페르소나 프롬프트/체인 변경이 잦고 실험적이므로, 일정/챗봇 로직과 분리해 실험 속도와 안정성을 동시에 확보한다.    |

## 3.4 챗봇 모듈 (LangGraph)
##### 분기 기준
- **도메인 별 분리:** 사용자 의도 기반 업무 수행
- **변경이 자주 발생하는 경우:** 프롬프트/체인/템플릿 실험이 잦음
##### 책임
- 대화 상태를 관리하며, 사용자의 요청을 **일정 CRUD(추가/수정/삭제)** 의도로 해석하고 필요한 모듈을 호출해 결과를 구성
##### 주요기능
- 상태 그래프 기반 대화 흐름 제어(분기/루프/확인 질문)
- 사용자의 의도 분류
- 툴 호출(일정 관리, POI 검색, LLM) 및 결과 통합
##### 분리시 장점
- 다양한 채널(웹/앱/메신저)에서 동일 챗봇 로직 재사용 가능
##### 분리시 단점
- 상태/컨텍스트 관리 비용 증가(세션 저장, 컨텍스트 제한 등)

| 항목    | 내용                                                               |
| ----- | ---------------------------------------------------------------- |
| 책임    | 대화 상태와 사용자의 의도(일정 추가/수정/삭제)를 해석하고 필요한 하위 모듈을 호출한다.               |
| 주요 기능 | 대화 상태 관리, 의도 분류, 툴 호출(일정 관리/POI/LLM), 사용자 확인 질문, 최종 응답 생성.       |
| 분리 이유 | 대화 플로우는 상태 머신/그래프 구조로 관리하는 것이 유리하며, 일정 생성(최적화) 로직과 구분해 복잡도를 낮춘다. |

## 3.5 일정 관리 에이전트
##### 분기 기준
- **도메인 별 분리:** 
- **데이터 구조 별 분리:** Itinerary(일자/아이템/시간/동선/검증결과) 구조를 가짐
- **변경이 자주 발생하는 경우:** 최적화 로직과 프롬프트가 점진적으로 고도화
- **외부 의존성의 여부:** 챗봇과 일정 추가에서 POI를 요청
##### 책임
- 벡터 검색과 웹 검색을 이용하여 POI 후보를 생성하고 페르소나를 이용하여 검증하여 최종 POI를 생성
##### 주요기능
- 웹 검색으로 여행지 검색
- 벡터 DB에서 여행지 검색
- 페르소나를 이용한 여행지 선호도 검사
##### 분리시 장점
- 계획 알고리즘/검증 규칙을 독립적으로 개선 가능
- 일정 관련 요구사항(제약 추가/변경)에 대한 영향 범위 최소화
- 성능 튜닝(캐시/휴리스틱/최적화)과 품질 개선을 별도 트랙으로 추진 가능
##### 분리시 단점
- 상태/컨텍스트 관리 비용 증가(세션 저장, 컨텍스트 제한 등)

| 항목    | 내용                                                                   |
| ----- | -------------------------------------------------------------------- |
| 책임    | 일정(여행 플랜)의 생성/조정과 제약 검증을 담당하는 계획(Planning) 도메인.                      |
| 주요 기능 | 일정 생성(일자/시간대/동선), 일정 조정(사용자 요청 반영), 정적 제한 검증(운영 정책, 이동시간/영업시간/예산 등). |
| 분리 이유 | 계획 알고리즘/제약 로직은 점진적으로 고도화되므로 독립 모듈로 두어 성능 개선과 회귀 테스트를 쉽게 한다.          |
## 3.6 POI 검색 모듈
##### 분기 기준
- **도메인 별 분리:** 후보 POI 탐색/정리/검증(Search + Curation)
- **데이터 구조 별 분리:** POI 엔티티(위치/카테고리/영업시간/요약/출처) 중심 구조
- **변경이 자주 발생하는 경우:** 검색 소스/랭킹/요약 방식이 자주 바뀜
- **외부 의존성의 여부:** Web 검색 API, Vector DB 등 외부 의존
##### 책임
- 일정/챗봇이 사용할 POI 후보를 수집하고, 요약과 출처를 붙여 신뢰 가능한 형태로 제공하며, 페르소나 적합성을 필터링
##### 주요기능
- 벡터 DB 기반 검색(RAG) + 필요 시 Web 검색 결합
- POI 정보 요약(핵심 포인트, 추천 이유)
- 페르소나 적합성 검증(금지사항/선호 기반 필터)
##### 분리시 장점
- 검색 소스 교체(파트너 DB, 검색 API 변경) 시 영향 범위 최소
- 일정/챗봇에서 검색 세부 구현을 몰라도 됨(계약 기반)
- 품질 개선(랭킹, 필터, 요약)을 검색 모듈 내에서 독립적으로 수행 가능
##### 분리시 단점
 - 상태/컨텍스트 관리 비용 증가(세션 저장, 컨텍스트 제한 등)

| 항목    | 내용                                                                       |
| ----- | ------------------------------------------------------------------------ |
| 책임    | 후보 POI를 탐색하고, 신뢰 가능한 요약 정보를 구성하며, 페르소나 적합성(취향/금지사항)을 검사한다.               |
| 주요 기능 | POI 검색(벡터 DB 기반 RAG + Web 검색), 정보 요약, 출처 관리, 페르소나 검증(예: '조용한 카페 선호' 필터). |
| 분리 이유 | 검색/요약/필터링은 데이터 소스 변화가 잦아 변경 격리가 필요하며, 일정/챗봇과 분리해 재사용성을 높인다.              |
## 3.7 LLM 요청 & LLM Client
##### 분기 기준
- **도메인 별 분리:** LLM 호출 표준화/정책 적용
- **변경이 자주 발생하는 경우:** 모델 교체, 
- **외부 의존성의 여부:** 다른 모듈에서 LLM 사용에 의존 → Client로 격리 필요
##### 책임
- 도메인 모듈이 LLM을 일관된 방식으로 사용할 수 있도록 표준 인터페이스 제공(프롬프트/툴콜/스트리밍/에러)
##### 주요기능
- 메시지 포맷/프롬프트 템플릿 공통화
- 툴(Function) 스키마 등록 및 호출 결과 파싱
- 스트리밍 처리(SSE/chunk) 및 백프레셔 제어
- 재시도/타임아웃/레이트리밋/코스트 추적(usage)
##### 분리시 장점
- 모델 변경 시 도메인 모듈 영향 최소
- 보안(키 관리), 비용/성능 관측을 중앙에서 통제
- 프롬프트 품질 가이드/가드레일을 표준화 가능
##### 분리시 단점
- 다양한 모델 특성(컨텍스트 길이, 툴콜 방식)을 흡수해야 하는 유지보수 부담

| 항목    | 내용                                                                |
| ----- | ----------------------------------------------------------------- |
| 책임    | 모든 모듈의 LLM 호출을 표준화(프롬프트, 도구/함수 호출, 응답 스트리밍, 오류 처리)하여 추론 서버에 전달한다. |
| 주요 기능 | 메시지 포맷 표준화, 모델 파라미터 관리, 스트리밍(SSE/Chunk) 수신, 토큰/비용/레이트리밋 로깅.       |
| 분리 이유 | 모델/벤더 변경, 스트리밍 방식 변경 시 영향 범위를 최소화하고, 호출 정책을 중앙에서 관리한다.            |
## 3.8 추론 서버 (Uvicorn + FastAPI + 추론 모델)
##### 분기 기준
- **도메인 별 분리:** 모델 서빙과 추론
- **변경이 자주 발생하는 경우:** 모델 버전업/서빙 최적화/인프라 튜닝 빈번
- **외부 의존성의 여부:** GPU/드라이버/런타임 등 인프라 의존이 큼 → 독립 배포가 유리
##### 책임
- 모델 추론 수행 및 토큰 스트리밍 제공(성능/안정성/버전 관리 포함)
##### 주요기능
- 모델 로딩/서빙, 헬스체크
- 스트리밍 생성(SSE/chunk), 배치/캐시(선택)
- 모델 버전 관리 및 롤백
- 자원 관리(GPU/메모리), 오토스케일/큐잉(선택)
##### 분리시 장점
- AI 기능과 인프라(서빙) 요구사항을 분리 → 독립 스케일링 가능
- 모델 운영(버전/롤백/성능 튜닝)을 서비스 로직과 분리
- 장애 시 영향 범위가 제한됨
##### 분리시 단점
- 운영 난이도 증가(GPU 인프라, 배포 파이프라인, 모니터링)
- API Server ↔ 추론 서버 간 네트워크 지연/장애 고려 필요

| 항목    | 내용                                                  |
| ----- | --------------------------------------------------- |
| 책임    | LLM 추론을 수행하고 토큰 스트리밍을 제공한다(자체 호스팅 또는 프록시 형태 가능).    |
| 주요 기능 | 모델 로딩/서빙, 배치/캐시(선택), 스트리밍 생성, 헬스체크, 모델 버전 관리.       |
| 분리 이유 | 모델 서빙은 인프라/성능 요구가 높고 독립 확장이 필요하므로 API Server와 분리한다. |
## 3.9 벡터 DB
##### 분기 기준
- **도메인 별 분리:** 유사도 검색 기반 지식 저장소(RAG)
- **데이터 구조 별 분리:** embedding + metadata + index 구조
- **변경이 자주 발생하는 경우:** 인덱스/임베딩 모델/필터링 전략이 수시로 조정
##### 책임
- POI/문서 임베딩을 저장하고 빠른 유사도 검색을 제공하여 POI 검색 모듈의 RAG 기반 탐색을 지원
##### 주요기능
- 임베딩 저장/검색(top-k), 메타데이터 필터
- 품질/성능 튜닝(거리 함수, 파라미터)
##### 분리시 장점
- RAG 품질 개선(임베딩/인덱스 튜닝)을 독립적으로 수행 가능
- 데이터 소스 확장(POI 외 문서/리뷰 등) 용이
##### 분리시 단점
- 데이터 적재/동기화 파이프라인 필요(운영 비용 증가)

# 4. 모듈별 인터페이스
| 시작점        | 도착점        | 인터페이스                          |
| ---------- | ---------- | ------------------------------ |
| Backend    | API Server | - HTTPS REST/JSON              |
| API Server | 내부 모듈      | - Fast API의 라우팅 기능             |
| LLM Client | 추론 서버      | - HTTP(S) JSON <br>- 스트리밍(SSE) |
| POI 검색     | Vector DB  | - JSON 스키마로 표준화                |
| POI 검색     | Web 검색     | - 외부 검색 API (JSON 스키마 활용)      |
