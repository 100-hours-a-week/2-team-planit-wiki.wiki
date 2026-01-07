# 단계 2: 모델 추론 성능 최적화
## 시간적 성능 지표
---
> 응답 속도를 측정한다.
- TTFQ (Time To First Question)
	- 에이전트 요청 → 최종 여행 설명 생성 완료까지의 전체 경과시간
	- $TTFQ = t_{first_q} - t_{req}$
- TPOT (Time Per Output Token): 첫 토큰 이후 각 토큰이 생성되는 평균 간격
	- 에이전트 요청 → 최종 여행 설명 생성에서 첫 토큰 이후 초당 토큰 생성 토큰 갯수
	- $TPOT= \frac{t_{last\_tok}−t_{first\_tok}}{N_{out} - 1}$
- E2E Latency (End-to-End Latency): 전체 작업 스케줄링 리포트가 완료되어 사용자에게 전달되는 총 시간
	- $E2E = t_{done} - t_{req}$
- Queuing Delay
	- $QDelay = t_{proc\_start} - t_{req}$
-  Compute Latency
	- $Compute = t_{done} - t_{proc\_start}$
## 처리량 및 부하 지표
---
> 시스템이 단위 시간당 처리할 수 있는 작업량과 확장성을 측정한다.
- TPS (Tokens Per Second): 초당 생성되는 토큰의 총량
	- $TPS_{} = \frac{N_{out}}{t_{last\_tok}- t_{last\_tok}}$
- RPS (Requests Per Second): 시스템이 장애 없이 초당 수용 가능한 최대 요청 수
	- $RPS_{complete} = \frac{\{requests∣t_{done}∈W\}​}{|W|}$
- TPOT (Time Per Output Token)
	- $TPOT = \frac{t_{last\_tok}−t_{first\_tok}}{N\_out−1}$

## 답변 품질측면 평가
---
> Agent의 출력 결과에 대한 품질을 측정한다.
### LLM as a Judge
- G-Eval
	1. 평가 대상을 설명하는 과제 소개.
	2. '좋은' 결과물이 무엇인지 설명하는 평가 기준.
### 정량적 지표
- Quality per Token
	- $QPToken = \frac{Q}{N_{total}}$

---
