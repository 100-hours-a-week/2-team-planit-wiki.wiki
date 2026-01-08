
# 1단계: 모델 API 설계
---
## API 엔트포인트 목록
| Endpoint            | 기능                   |
| ------------------- | -------------------- |
| `/api/v1/itinerary` | 테마에 따른 적절한 여행 일정을 생성 |
| `/api/health`       | 서버의 온라인 상태를 전달       |
| `/api/v1/chatbot`   | 챗봇에게 전달하는 메시지        |

----
## 2. API 호출 예시

### 2-1. `POST /api/v1/itinerary`
#### 호출
```json
{
	"theme": ["맛집탐방", "액티비티", "사진명소"],
	"companion": ["영유아", "어린이", "반려동물"]
}

```
- 파라미터
	- `theme (List[String])`: 사용자의 여행 태마
		- 빈 리스트의 경우 가장 일반적인 여행

	- `companion (List[String])`: 여행의 동행자 유형
		- 빈 리스트인 경우 개인으로 고려함

#### 응답
##### HTTP 200 `Success`
- 일정 생성에 성공한 경우
```JSON
{
	"message": "Success",
	"itineraries": [
		{
			"day": 1,
			"date": "2026-01-06", 
			"activiteies": [
				{
					"type": "Restaurant",
					"placeId": "ChIJdd4hrRugMWARa9_V_5WfAIo",
					"startTime": "00:00",
					"cost": 10000,
					"duration": 120,
					"memo": "메모 내용"
				},
				{
					"type": "Route",
					"placeId": null,
					"startTime": "00:00",
					"cost": 30,
					"duration": 120,
					"memo": "메모 내용"
				},
				{
					"type": "attraction",
					"placeId": "ChIJdd4hrRugMWARa9_V_5WfAIo",
					"startTime": "00:00",
					"cost": 10000,
					"duration": 120,
					"memo": "메모 내용"
				}
			]
		},
		{
			"day": 2,
			"date": "2026-01-07",
			"activiteies": [...]
		}
	]	
}
```
- 파라미터 설명
	- `message (String)` : 요청 처리 결과
	- `itineraries (List[Object])`: 생성한 일정으로 각 일자별 계획을 가진 객체의 리스트
		- `day (int)`: 일자
		- `date (String YYYY-MM-DD)`:  해당 일자의 날짜
		- `activiteies (List[Object])`: 일자의 이벤트 리스트
			- `type (String)`: 이벤트 타임(숙소, 관광지, 식당)
			- `placeId (String)`: 장소의 구글 ID
			- `startTime (int)`: 일정 시작 시간
			- `cost (int)`: 일정에 할당된 비용
			- `duration (int)`: 일정에 소비하는 시간 (분 단위)
			- `memo (String)`: 특이사항
##### HTTP 400 `Bad Request`
- 파싱할 수 없는 경우
	- 파라미터가 없는 경우
```JSON
{
	"message": "Missing required field: 'userId'",
	"itineraries": null
}
```


##### HTTP 500 Internal Server Error
- AI서버가 모델 서버와 연결이 끊어 진 경우
```JSON
{
	"message": "Internal server error",
	"itineraries": null
}
```

- AI API서버 내부에서 일정 생성 에러가 발생한 경우
```JSON
{
	"message": "Failed to generate itineraries",
	"itineraries": null
}
```

---
### `POST /api/v1/chatbot`
#### 호출
```json
{
	"sessionId": "da9af39af9aej9d",
	"tripId": "adfc0ff0780fd",
	"message": "일정 수정 해줘"
}

```

#### 응답

- 첫번쨰 응답
```JSON
HTTP 200 OK
data: {
  "id": "chatcmpl-abc123",
  "model": "NousResearch/Meta-Llama-3-8B-Instruct",
  "choices": [
    {
      "index": 0,
      "delta": { "role": "assistant", "content": "" },
      "finish_reason": null
    }
  ]
}
```

- 이후 응답
```JSON
data: {
  "id": "chatcmpl-abc123",
  "model": "NousResearch/Meta-Llama-3-8B-Instruct",
  "choices": [
    {
      "index": 1,
      "delta": { "content": "안녕하세요" },
      "finish_reason": null
    }
  ]
}
```

- 마지막 응답
```JSON
data: [DONE]
```

ex)
```JSON
시작:data: {"id":"...","object":"chat.completion.chunk", ...}
2: data: {"id":"...","object":"chat.completion.chunk", ...}

마지막: data: [DONE]
```

스트리밍 생성 전
##### HTTP 400 Bad Request (over tokens)
- 토큰 개수가 LLM의 최대 토큰 개수보다 많은 경우
```JSON
{
  "message": "This model's maximum context length is 2048 tokens. However, you requested 2723 tokens"
}

```
##### HTTP 400 Bad Request (Invaild Request)
```JSON
{
  "message": "message": "Missing required field: 'message'",
}
```

##### HTTP 503 Service Unavailable
```JSON
{
	"message": "vLLM server is unavailable."
}
```

스트리밍 생성 후

##### HTTP 500 Service Unavailable
```JSON
data: {
 "type":"error",
 "httpStatus":500,
 "code":"UPSTREAM_UNAVAILABLE",
 "message":"vLLM server is unavailable."
}
```

---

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
