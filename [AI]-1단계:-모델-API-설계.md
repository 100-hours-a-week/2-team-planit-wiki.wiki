# 1단계: 모델 API 설계
## 목차
1. [API 엔트포인트 목록](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/AI-Wiki#api-%EC%97%94%ED%8A%B8%ED%8F%AC%EC%9D%B8%ED%8A%B8-%EB%AA%A9%EB%A1%9D)
2. [API 호출](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/AI-Wiki#2-api-%ED%98%B8%EC%B6%9C-%EC%98%88%EC%8B%9C)

   a. [`POST /api/v1/itinerary` \[여행 일정 생성)\]](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/AI-Wiki#1-post-apiv1itinerary-%EC%97%AC%ED%96%89-%EC%9D%BC%EC%A0%95-%EC%83%9D%EC%84%B1)

   b. [`POST /api/v1/chatbot` \[AI 챗봇\]](https://github.com/100-hours-a-week/2-team-planit-wiki/wiki/AI-Wiki#2-post-apiv1chatbot)


## 1. API 엔트포인트 목록
| 번호  | Endpoint            | 기능                   |
| --- | ------------------- | -------------------- |
| 1   | `/api/v1/itinerary` | 테마에 따른 적절한 여행 일정을 생성 |
| 2   | `/api/v1/chatbot`   | 챗봇에게 전달하는 메시지        |

#### 예외 응답
- 예외 응답 형식
```JSON
{
  "error": {
	"code": ,       // 에러 코드
    "message": ,    // 에러 메시지
	"endpoint": , // 에러가 발생한 endpoint
	"details": {    // 에러 정보 필요시 필드 추가 가능
	
    }
  }
}
```

----
## 2. API 호출

### 1. `POST /api/v1/itinerary` \[여행 일정 생성\]
#### Request

- JSON 형식
```JSON
{
	"tripId": ,
	"arrivalDate": ,
	"arrivalTime": ,
	"departureDate": ,
	"departureTime": ,
	"travelCity": ,
	"totalBudget": , 
	"travelTheme": [],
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
| tripId      | integer      | 필수   | 여행을 구분하는 여해의 키값           |
| arrivalDate   | YYYY-MM-DD   | 필수   | 도착일                       |
| arrivalTime   | HH:MM        | 필수   | 도착 시간                     |
| departureDate | YYYY-MM-DD   | 필수   | 출발일                       |
| departureTime | HH:MM        | 필수   | 출발 시간                     |
| travelCity    | string       | 필수   | 여행 도시                     |
| totalBudget   | integer      | 필수   | 여행 예산                     |
| travelTheme         | List[String] | 필수   | 여행 테마                     |
| companion     | List[String] | 필수   | 여행 동행인                    |
| pace          | String       | 필수   | 여행 페이스                    |
| wantedPlace   | List[String] | 선택   | 가고 싶은 장소의 구글 `place id` 값 |


#### 호출 예시
- 일반 
```json
{
	"tripId": 1234,
	"arrivalDate": "YYYY-MM-DD",
	"arrivalTime": "HH:MM",
	"departureDate": "YYYY-MM-DD",
	"departureTime": "HH:MM",
	"travelCity": "도쿄",
	"totalBudege": 100000, 
	"travelTheme": ["맛집탐방", "액티비티", "사진명소"],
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
	"tripId": 1234,
	"arrivalDate": "YYYY-MM-DD",
	"arrivalTime": "HH:MM",
	"departureDate": "YYYY-MM-DD",
	"departureTime": "HH:MM",
	"travelCity": "도쿄",
	"totalBudege": 100000, 
	"travelTheme": ["맛집탐방", "액티비티", "사진명소"],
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
	"tripId": ,
	"itineraries": [
		{
			"day": ,
			"date": , 
			"activities": [
				{
					"type": ,
					"googlePlaceId": ,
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
| 필드                                     | 타입              | 설명                                                                                              |
| -------------------------------------- | --------------- | ----------------------------------------------------------------------------------------------- |
| message                                | String          | 응답의 상태 메시지                                                                                      |
| tripId                                | int          | 여행 ID                                                                                      |
| itineraries                            | List[Itinerary] | 일정 목록                                                                                           |
| `itineraries[].day`                    | int             | 일자                                                                                              |
| `itineraries[].date`                   | YYYY-MM-DD      | 일자의 실제 날짜                                                                                       |
| `itineraries[].activities`             | List[activity]  | 일자의 이벤트들                                                                                        |
| `itineraries[].type`                   | String          | 이벤트 타입 (enum)<br>- route: 이동 수단<br>- restaurant: 식당<br>- attraction: 관광지<br>- accommodation: 숙소 |
| `itineraries[].activities[]. googlePlaceId`   | String          | 구글 지도상 장소 ID<br>구글에 없는 장소의 경우: null<br>nullable: true                                           |
| `itineraries[].activities[].startTime` | HH:MM           | 이벤트 시작 날짜                                                                                       |
| `itineraries[].activities[].cost`      | integer         | 이벤트에서 사용되는 비용<br>- 'route'인 경우: null                                                                                   |
| `itineraries[].activities[].duration`  | integer         | 이벤트에서 머무는 시간(분)                                                                                 |
| `itineraries[].activities[].memo`      | String          | 참고사항<br>- 없는 경우: 빈 문자열 ""<br>- 'route'인 경우: null                                                                         |
| `itineraries[].activities[].transport`      | String          | 'route'만 가지는 고유의 값                                                                         |
#### Status Code

| Status Code                | Type                     | message                              | 상황                                    |
| -------------------------- | ------------------------ | ------------------------------------ | ------------------------------------- |
| 202 Accepted               | `ACCEPTED`               | Accepted                             | 작업을 받은 경우                             |
| 400 Bad Request            | `MALFORMED_JSON`         | Malformed JSON                       | JSON을 파싱할 수 없을 때                      |
|                            | `VALIDATION_ERROR`       | Missing required field: 'field name' | 필수 필드가 비어 있는 경우                       |
| 415 Unsupported Media Type | `UNSUPPORTED_MEDIA_TYPE` | Unsupported media type               | Content-Type이 JSON이 아닌 경우             |
| 500 Internal Server Error  | `INTERNAL_ERROR`         | Internal server error                | 서버 내부 오류                              |
| 502 Bad Gateway            | `BAD_GATEWAY`            | Bad gateway                          | 의존서버 호출이 실패한 경우                       |
| 503 Service Unavailable    | `SERVICE_UNAVAILABLE`    | Service unavailable                  | 서비스 점검/장애/과부하 등으로 일시적으로 처리 불가(재시도 권장) |

#### 응답 예시
##### HTTP 200 `Accepted`
- 일정 생성에 성공한 경우
```JSON
{
	"message": "Success",
	"tripId": 123,
	"itineraries": [
		{
			"day": 1,
			"date": "2026-01-06", 
			"activiteies": [
				{
					"type": "restaurant",
					"googlePlaceId": "ChIJdd4hrRugMWARa9_V_5WfAIo",
					"startTime": "00:00",
					"cost": 10000,
					"duration": 120,
					"memo": "메모 내용",
					"name": "식당"
					"googleUrl": "http://map.google.com"
				},
				{
					"type": "route",
					"transport": null,
					"startTime": "00:00",
					"duration": 120,
				},
				{
					"type": "attraction",
					"googlePlaceId": "ChIJdd4hrRugMWARa9_V_5WfAIo",
					"startTime": "00:00",
					"cost": 10000,
					"duration": 120,
					"memo": "메모 내용",
					"name": "관광지"
					"googleUrl": "http://map.google.com"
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
  "error": {
    "code": "MALFORMED_JSON",
    "message": "Malformed JSON",
    "endpoint": "POST /api/v1/itinerary",
  }
}

```
- 필수 파라미터가 없는 경우
```JSON
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Missing required field: 'arrivalDate'",
    "endpoint": "POST /api/v1/itinerary",
  }
}

```

##### HTTP 415 `Unsupported Media Type`
```JSON
{
  "error": {
    "code": "UNSUPPORTED_MEDIA_TYPE",
    "message": "Unsupported media type",
    "endpoint": "POST /api/v1/itinerary",
    "details": {
      "received": "text/plain"
    }
  }
}

```

##### HTTP 500 `Internal Server Error`
- AI API서버 내부에서 에러가 발생한 경우
```JSON
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "Internal server error",
	"endpoint": "POST /api/v1/itinerary",
  }
}

```
##### HTTP 502 `Bad gateway`
- 의존서버 호출이 실패한 경우
```JSON
{
  "error": {
    "code": "BAD_GATEWAY",
    "message": "Bad gateway",
    "endpoint": "POST /api/v1/itinerary",
  }
}

```
##### HTTP 503 `Service Unavailable`
- 서비스 점검/장애/과부하 등으로 일시적으로 처리 불가(재시도 권장)
```JSON
{
  "error": {
    "code": "SERVICE_UNAVAILABLE",
    "message": "Service unavailable",
	"endpoint": "POST /api/v1/itinerary",
  }
}
```

***
### 2. `POST /api/v1/chatbot`
#### Request
- JSON 형식
```JSON
{
	"tripId": ,
	"userMessage": ,
}
```

##### Header
| 파라미터         | 타입   | 필수여부 | 설명               |
| ------------ | ---- | ---- | ---------------- |
| Content-Type | JSON | 필수   | application/json |

##### Elements
| 필드          | 타입      | 필수여부 | 설명               |
| ----------- | ------- | ---- | ---------------- |
| tripId    | integer | 필수   | 여행을 구분하는 여행의 키 값 |
| userMessage | String  | 필수   | AI에게 전달할 메시지     |

#### 호출 예시
- 일반 
```json
{
	"tripId": 1234,
	"userMessage": "3일차의 일정을 다른 카페로 변경해줘",
}
```


#### Response
- JSON형식
```JSON
{
	"message": ,
	"tripId": ,
	"response": ,
}
```
##### Elements
| 필드       | 타입      | 필수여부 | 설명                |
| -------- | ------- | ---- | ----------------- |
| message  | String  | 필수   | 응답에 대한 설명         |
| tripId | integer | 필수   | 메시지를 요청한 요청자      |
| response | String  | 필수   | 사용자 요청에 대한 챗봇의 응답 |

##### Status Code

| Status Code                | code                      | message                                            | 상황                                    |
| -------------------------- | ------------------------- | -------------------------------------------------- | ------------------------------------- |
| 200 Success                | `SUCCESS`                 | Success                                            | 작업을 성공적으로 전달한 경우                      |
| 202 Accepted               |                           |                                                    | 작업을 받은 경우                             |
| 400 Bad Request            | `MALFORMED_JSON`          | Malformed JSON                                     | JSON을 파싱할 수 없을 때                      |
|                            | `VALIDATION_ERROR`        | Missing required field: 'field name'               | 필수 필드가 비어 있는 경우                       |
|                            | `CONTEXT_LENGTH_EXCEEDED` | maximum context length is 2048 tokens. 2723 tokens | 모델의 최대 입력 토큰을 초과한 경우                  |
| 415 Unsupported Media Type | `UNSUPPORTED_MEDIA_TYPE`  | Unsupported media type                             | Content-Type이 JSON이 아닌 경우             |
| 500 Internal Server Error  | `INTERNAL_ERROR`          | Internal server error                              | 서버 내부 오류                              |
| 502 Bad Gateway            | `BAD_GATEWAY`             | Bad gateway                                        | 의존서버 호출이 실패한 경우                       |
| 503 Service Unavailable    | `SERVICE_UNAVAILABLE`     | Service unavailable                                | 서비스 점검/장애/과부하 등으로 일시적으로 처리 불가(재시도 권장) |


#### 응답 예시
##### HTTP 200 `Success`
- 일정 생성에 성공한 경우
```JSON
{
	"message": "Success",
	"tripId": 1234,
	"response": "3일차에 ㅁㅁ카페를 대신 추가하였습니다.",
}
```
##### HTTP 400 `Bad Request`
- JSON으로 파싱할 수 없는 경우
```JSON
{
  "error": {
    "code": "MALFORMED_JSON",
    "message": "Malformed JSON",
    "endpoint": "POST /api/v1/chatbot",
  }
}
```
- 필수 파라미터가 없는 경우
```JSON
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Missing required field: 'tripId'",
    "endpoint": "POST /api/v1/chatbot",
    "details": {
      "fields": [
        {
          "field": "tripId",
          "reason": "REQUIRED",
          "expectedType": "integer",
          "received": null
        }
      ]
    }
  }
}

```
- 입력 토큰이 최대 입력 토큰의 수를 넘긴 경우
```JSON
{
  "error": {
    "code": "CONTEXT_LENGTH_EXCEEDED",
    "message": "This model's maximum context length is 2048 tokens. However, you requested 2723 tokens.",
    "endpoint": "POST /api/v1/chatbot",
    "details": {
      "limits": {
        "maxTokens": 2048,
        "requestedTokens": 2723
      }
    }
  }
}
```
##### HTTP 415 Unsupported Media Type
- 헤더의 컨텐츠 타입이 JSON이 아닌 경우
```JSON
{
  "error": {
    "code": "UNSUPPORTED_MEDIA_TYPE",
    "message": "Unsupported media type",
    "endpoint": "POST /api/v1/chatbot",
    "details": {
      "received": "text/plain"
    }
  }
}

```

##### HTTP 500 Internal Server Error
- AI API서버 내부에서 에러가 발생한 경우
```JSON
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "Internal server error",
	"endpoint": "POST /api/v1/chatbot",
  }
}

```
##### HTTP 502 Bad gateway
- 의존서버 호출이 실패한 경우
```JSON
{
  "error": {
    "code": "BAD_GATEWAY",
    "message": "Bad gateway",
    "endpoint": "POST /api/v1/chatbot",
    "details": {
      "upstream": {
        "service": "llm-gateway",
        "status": 502,
        "message": "Upstream connection failed"
      }
    }
  }
}

```
##### 503 Service Unavailable
- 서비스 점검/장애/과부하 등으로 일시적으로 처리 불가(재시도 권장)
```JSON
{
  "error": {
    "code": "SERVICE_UNAVAILABLE",
    "message": "Service unavailable",
	"endpoint": "POST /api/v1/chatbot",
  }
}

```

---
# 변경 이력
> 여행일정 api 요청바디에서 theme -> travelTheme, travelId -> tripId으로 변경
> 2026-01-23
- ctrl-F로 검색해서 모두 수정

> 수정요청:
> 일정생성 응답 바디에 tirpId 추가
> 2026-01-27
- POST /api/v1/itinerary
- Response JSON에 추가

> Type 필드 소문자로 변경 필요 ("route")
- (`POST /api/v1/itinerary` \[여행 일정 생성\]`)
- 일관성을 위하여 Type 필드를 모두 소문자로 작성

> placeId는 자체 DB 용으로 쓰이는 변수명이라 googlePlaceId로 변경 필요
- (`POST /api/v1/itinerary` \[여행 일정 생성\]`)
- placeId -> googlePlaceId

> 이동정보는 memo와cost가 null임
- (`POST /api/v1/itinerary` \[여행 일정 생성\]`)
- 설명에 route인 경우 null로 명시하도록 변경
- 응답 예시 변경

> 일정생성 응답 body에서 transport필드가 누락
- (`POST /api/v1/itinerary` \[여행 일정 생성\]`)
기존
```JSON
{
    "type": ,
    "googlePlaceId": ,
    "startTime": ,
    "cost": ,
    "duration": ,
    "memo": 
}
```

변경
```JSON
{
    "type": ,
    "transport":,
    "startTime": ,
    "duration": ,
}
```
- (`itineraries[].activities[].transport`,  String,  'route'만 가지는 고유의 값)