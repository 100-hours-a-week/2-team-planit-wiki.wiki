# 1단계: 모델 API 설계
---
## API 엔트포인트 목록
| 번호  | Endpoint                 | 기능                   |
| --- | ------------------------ | -------------------- |
| 1   | `/api/v1/itinerary`      | 테마에 따른 적절한 여행 일정을 생성 |
| 2   | `/api/v1/chatbot`        | 챗봇에게 전달하는 메시지        |
| 3   | `/api/v1/recommoedit`    | 사용자 일정 게시글 추천        |
| 4   | `/api/v1/recommoedpoint` | 사용자 장소 게시글 추천        |
| 7   | `/api/health`            | 서버의 온라인 상태를 전달       |

----
## 2. API 호출 예시

### 1. `POST /api/v1/itinerary` \[여행 일정 생성\]
#### Request

- JSON 형식
```JSON
{
	"travelId": ,
	"arrivalDate": ,
	"arrivalTime": ,
	"departureDate": ,
	"departureTime": ,
	"travelCity": ,
	"totalBudege": , 
	"theme": [],
	"companion": [],
	"pace": ,
	"wantedPlace": []
}
```

##### Header
| 파라미터         | 타입   | 필수여부 | 설명               |
| ------------ | ---- | ---- | ---------------- |
| Content-Type | JSON | 필수   | application/json |

##### Elements
| 필드            | 타입           | 필수여부 | 설명                        |
| ------------- | ------------ | ---- | ------------------------- |
| travelId      | integer      | 필수   | 여행을 구분하는 여해의 키값           |
| arrivalDate   | YYYY-MM-DD   | 필수   | 도착일                       |
| arrivalTime   | HH:MM        | 필수   | 도착 시간                     |
| departureDate | YYYY-MM-DD   | 필수   | 출발일                       |
| departureTime | HH:MM        | 필수   | 출발 시간                     |
| travelCity    | string       | 필수   | 여행 도시                     |
| totalBudget   | integer      | 필수   | 여행 예산                     |
| theme         | List[String] | 필수   | 여행 테마                     |
| companion     | List[String] | 필수   | 여행 동행인                    |
| pace          | String       | 필수   | 여행 페이스                    |
| wantedPlace   | List[String] | 선택   | 가고 싶은 장소의 구글 `place id` 값 |


#### 호출 예시
- 일반 
```json
{
	"travelId": 1234,
	"arrivalDate": "YYYY-MM-DD",
	"arrivalTime": "HH:MM",
	"departureDate": "YYYY-MM-DD",
	"departureTime": "HH:MM",
	"travelCity": "도쿄",
	"totalBudege": 100000, 
	"theme": ["맛집탐방", "액티비티", "사진명소"],
	"companion": ["영유아", "어린이", "반려동물"],
	"pace": "빡빡하게",
	"wantedPlace": [
		"ChIJdd4hrRugMWARa9_V_5WfAIo", 
		"ChIJdd4hrRugMWARa9_V_5WfAIo"
	]
}
```

- companion이 선택되지 않은 경우
```json
{
	"travelId": 1234,
	"arrivalDate": "YYYY-MM-DD",
	"arrivalTime": "HH:MM",
	"departureDate": "YYYY-MM-DD",
	"departureTime": "HH:MM",
	"travelCity": "도쿄",
	"totalBudege": 100000, 
	"theme": ["맛집탐방", "액티비티", "사진명소"],
	"companion": [], // 개인으로 청년으로 판단
	"pace": "빡빡하게",
	"wantedPlace": [
		"ChIJdd4hrRugMWARa9_V_5WfAIo", 
		"ChIJdd4hrRugMWARa9_V_5WfAIo"
	]
}
```

#### Response
- JSON형식
```JSON
{
	"message": ,
	"itineraries": [
		{
			"day": ,
			"date": , 
			"activiteies": [
				{
					"type": ,
					"placeId": ,
					"startTime": ,
					"cost": ,
					"duration": ,
					"memo": 
				},
			]
		},
	]	
}
```
##### Elements
| 필드          | 타입              | 필수여부 | 설명                                 |
| ----------- | --------------- | ---- | ---------------------------------- |
| message     | String          | 필수   | 사용자가 선택한 여행 테마 리스트<br>없는 경우: 400에러 |
| itineraries | List[Itinerary] | 필수   | 사용자가 선택한 동행인 리스트<br>없는 경우: 빈 리스트   |

- Itinerary

| 필드          | 타입             | 설명        |
| ----------- | -------------- | --------- |
| day         | int            | 일자        |
| date        | YYYY-MM-DD     | 일자의 실제 날짜 |
| activiteies | List[activity] | 일자의 이벤트들  |

- activity

| 필드        | 타입      | 설명                                                                                              |
| --------- | ------- | ----------------------------------------------------------------------------------------------- |
| type      | String  | 이벤트 타입 (enum)<br>- Route: 이동 수단<br>- Restaurant: 식당<br>- Attraction: 관광지<br>- accommodation: 숙소 |
| placeId   | String  | 구글 지도상 장소 ID<br>구글에 없는 장소의 경우: 빈 문자열 ""                                                         |
| startTime | HH:MM   | 이벤트 시작 날짜                                                                                       |
| cost      | integer | 이벤트에서 사용되는 비용                                                                                   |
| duration  | integer | 이벤트에서 머무는 시간                                                                                    |
| memo      | String  | 참고사항<br>없는 경우: 빈 문자열 ""                                                                         |
##### Status Code

| Status Code                | Type                | message                              | 상황                                    |
| -------------------------- | ------------------- | ------------------------------------ | ------------------------------------- |
| 202 Accepted               |                     | Success                              | 작업을 받은 경우                             |
| 400 Bad Request            | Invalid JSON        | Malformed JSON                       | JSON을 파싱할 수 없을 때                      |
|                            | Validation Error    | Missing required field: 'field name' | 필수 필드가 비어 있는 경우                       |
| 415 Unsupported Media Type | Unsupported Media   | Unsupported media type               | Content-Type이 JSON이 아닌 경우             |
| 500 Internal Server Error  | Internal Error      | Internal server error                | 서버 내부 오류                              |
| 502 Bad Gateway            | Bad gateway         | Bad gateway                          | 의존서버 호출이 실패한 경우                       |
| 503 Service Unavailable    | Service Unavailable | Service unavailable                  | 서비스 점검/장애/과부하 등으로 일시적으로 처리 불가(재시도 권장) |

#### 응답 예시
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
##### HTTP 400 `Bad Request`
- JSON으로 파싱할 수 없는 경우
```JSON
{
	"message": "Malformed JSON",
	"itineraries": null
}
```
- 필수 파라미터가 없는 경우
```JSON
{
	"message": "Missing required field: 'userId'",
	"itineraries": null
}
```

##### HTTP 415 Unsupported Media Type
```JSON
{
	"message": "Unsupported media type",
	"itineraries": null
}
```

##### HTTP 500 Internal Server Error
- AI API서버 내부에서 에러가 발생한 경우
```JSON
{
	"message": "Internal server error",
	"itineraries": null
}
```
##### HTTP 502 Bad gateway
- 의존서버 호출이 실패한 경우
```JSON
{
	"message": "Bad gateway",
	"itineraries": null
}
```
##### 503 Service Unavailable
- 서비스 점검/장애/과부하 등으로 일시적으로 처리 불가(재시도 권장)
```JSON
{
	"message": "Service Unavailable",
	"itineraries": null
}
```

---

***
### 2. `POST /api/v1/chatbot`
#### Request
- JSON 형식
```JSON
{
	"travelId": ,
	"messsage": ,
}
```

##### Header
| 파라미터         | 타입   | 필수여부 | 설명               |
| ------------ | ---- | ---- | ---------------- |
| Content-Type | JSON | 필수   | application/json |

##### Elements
| 필드       | 타입      | 필수여부 | 설명               |
| -------- | ------- | ---- | ---------------- |
| travelId | integer | 필수   | 여행을 구분하는 여행의 키 값 |
| messsage | String  | 필수   | AI에게 전달할 메시지     |


#### 호출 예시
- 일반 
```json
{
	"travelId": 1234,
	"messsage": "3일차의 일정을 다른 카페로 변경해줘",
}
```


#### Response
- JSON형식
```JSON
{
	"message": ,
	"travelId": ,
	"response": ,
}
```
##### Elements
| 필드       | 타입      | 필수여부 | 설명                |
| -------- | ------- | ---- | ----------------- |
| message  | String  | 필수   | 응답에 대한 설명         |
| travelId | integer | 필수   | 메시지를 요청한 요청자      |
| response | String  | 필수   | 사용자 요청에 대한 챗봇의 응답 |

##### Status Code

| Status Code                        | Type                | message                                            | 상황                                    |
| ---------------------------------- | ------------------- | -------------------------------------------------- | ------------------------------------- |
| 200 Success                        |                     | Success                                            | 작업을 성공적으로 전달한 경우                      |
| 202 Accepted                       |                     | Success                                            | 작업을 받은 경우                             |
| 400 Bad Request                    | Invalid JSON        | Malformed JSON                                     | JSON을 파싱할 수 없을 때                      |
|                                    | Validation Error    | Missing required field: 'field name'               | 필수 필드가 비어 있는 경우                       |
|                                    | Over max Tokens     | maximum context length is 2048 tokens. 2723 tokens | 모델의 최대 입력 토큰을 초과한 경우                  |
| 415 Unsupported Media Type         | Unsupported Media   | Unsupported media type                             | Content-Type이 JSON이 아닌 경우             |
| 500 Internal Server Error          | Internal Error      | Internal server error                              | 서버 내부 오류                              |
| 502 Bad Gateway                    | Bad gateway         | Bad gateway                                        | 의존서버 호출이 실패한 경우                       |
| 503 Service Unavailable            | Service Unavailable | Service unavailable                                | 서비스 점검/장애/과부하 등으로 일시적으로 처리 불가(재시도 권장) |
|                                    |                     |                                                    |                                       |
| HTTP 400 Bad Request (over tokens) |                     |                                                    |                                       |

#### 응답 예시
##### HTTP 200 `Success`
- 일정 생성에 성공한 경우
```JSON
{
	"message": "Success",
	"travelId": 1234,
	"response": "3일차에 ㅁㅁ카페를 대신 추가하였습니다.",
}
```
##### HTTP 400 `Bad Request`
- JSON으로 파싱할 수 없는 경우
```JSON
{
	"message": "Malformed JSON",
	"travelId": 1234,
	"response": null,
}
```
- 필수 파라미터가 없는 경우
```JSON
{
	"message": "Missing required field: 'field name'",
	"travelId": 1234,
	"response": null,
}
```

##### HTTP 415 Unsupported Media Type
- 헤더의 컨텐츠 타입이 JSON이 아닌 경우
```JSON
{
	"message": "Unsupported media type: 'type'",
	"travelId": 1234,
	"response": null,
}
```

##### HTTP 500 Internal Server Error
- AI API서버 내부에서 에러가 발생한 경우
```JSON
{
	"message": "Internal server error",
	"travelId": 1234,
	"response": null,
}
```
##### HTTP 502 Bad gateway
- 의존서버 호출이 실패한 경우
```JSON
{
	"message": "Bad gateway",
	"travelId": 1234,
	"response": null,
}
```
##### 503 Service Unavailable
- 서비스 점검/장애/과부하 등으로 일시적으로 처리 불가(재시도 권장)
```JSON
{
	"message": "Service unavailable",
	"travelId": 1234,
	"response": null,
}
```
