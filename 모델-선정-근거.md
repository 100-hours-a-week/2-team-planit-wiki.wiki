# 1. 테스트 환경 및 데이터셋 구성
## 1.1 데이터셋 구축 배경

실제 서비스 환경에서의 정합성을 보장하기 위해 다음과 같은 기준으로 테스트 데이터셋을 구축하였습니다.

- **실제 DB 스키마 활용:** 개발 단계의 실제 데이터베이스 스키마를 그대로 사용하여, 테이블 구조와 관계가 서비스 환경과 동일합니다.
    
- **더미 데이터기반:** 개인정보 보호 및 보안을 위해 실제 유저 데이터 대신, 서비스 로직 검증에 적합한 더미 데이터를 생성하여 적재하였습니다.
    
- **사용자 시나리오:** 단순 조회뿐만 아니라, 실제 사용자가 여행 일정을 계획하거나 수정할 때 발생할 수 있는 구체적인 요구사항(교통수단 변경, 일정 순서 교환 등)을 시뮬레이션하여 질문을 생성하였습니다.

## 1.2 테스트 환경

정확한 모델 성능 측정을 위해 고성능 컴퓨팅 환경과 실제 서비스와 동일한 DB 버전을 사용하여 테스트를 수행하였습니다.

- **Database:** **MySQL 8.4.7**
    
- **GPU:** NVIDIA RTX A6000 x 4 (Multi-GPU)
    
- **Batch Size:** 16
    
- **Total Test Cases:** 100
    
## 1.3 난이도 기준

테스트 케이스는 쿼리의 복잡도와 로직의 깊이에 따라 3단계로 분류됩니다.

- **쉬움 (Easy):** 단일 테이블 대상의 단순 조건(`WHERE`)을 이용한 조회(`SELECT`)나 업데이트(`UPDATE`) 수행.
    
- **보통 (Medium):** 서브쿼리(Subquery)를 포함한 다중 쿼리 구조를 필요로 하는 조회나 업데이트.
    
- **어려움 (Advanced):** `JOIN` 연산, 중첩된 서브쿼리, 또는 `CASE` 문이나 여러 쿼리를 동시에 실행해야 하는 복잡한 트랜잭션 로직 포함.

### 1.4 테스트 데이터 샘플

테스트셋은 총 100개의 (자연어 질문, SQL Query) 쌍으로 구성되어 있습니다.

JSON

```
[
  {
    "test_case": { "scenario": "교통 수단 수정", "complexity": "medium" },
    "user_question": "2일 차 마지막 이동은 'TAXI'로 해.",
    "sql_query": "UPDATE itinerary_item_transports SET transport = 'TAXI' ...",
    "query_explanation": "2일 차 마지막 교통편의 수단을 택시로 변경합니다."
  },
  {
    "test_case": { "scenario": "일정 순서 교환(Case)", "complexity": "advanced" },
    "user_question": "1일 차랑 3일 차 일정을 서로 바꿔줘.",
    "sql_query": "UPDATE itinerary_items SET day_index = CASE day_index WHEN 1 ...",
    "query_explanation": "CASE 문을 사용하여 1일 차와 3일 차의 day_index를 스왑(Swap)합니다."
  }
]
```


# 2. 평가 개요

자연어(한국어)로 입력된 여행 일정 수정 요청을 실행 가능한 SQL 쿼리로 변환하는 LLM의 성능을 측정하기 위함입니다. 평가의 핵심은 **비즈니스 로직의 정확성**과 **서비스 가능한 응답 속도** 확보에 있습니다.

---

## 2.1 세부 평가 지표

평가 지표는 크게 **기능적 정확성(Accuracy)**, **운영 성능(Performance)**, **안전성(Robustness)** 세 가지 차원에서 측정합니다.

### 2.1.1 기능적 정확성 - 가중치 60%

쿼리가 실제 DB에서 오류 없이 실행되고, 의도한 데이터 변경이 일어났는지를 평가합니다.

| **지표명**                   | **정의**   | **측정 방법**                                               | **비고**        |
| ------------------------- | -------- | ------------------------------------------------------- | ------------- |
| **Execution Accuracy**    | 실행 성공률   | 생성된 SQL이 문법 오류(Syntax Error) 없이 실행되는지 여부                | MySQL 8.x 기준  |
| **Logic Match Rate**      | 결과 일치율   | 실행 결과(변경된 Table State)가 정답(Ground Truth)과 100% 일치하는지 여부 | 데이터 정합성 핵심 지표 |
| **Complex Query Success** | 고난이도 처리율 | `Advanced` 난이도(JOIN, Subquery, CASE문) 문제의 정답률           | 가중치 1.5배 적용   |

### 2.1.2 운영 성능 - 가중치 30%

실제 채팅 서비스 환경에서 사용자 경험을 저해하지 않는지 평가합니다.

| **지표명**             | **정의**   | **기준값 (Threshold)**         | **비고**                  |
| ------------------- | -------- | --------------------------- | ----------------------- |
| **E2E Latency**     | 응답 지연 시간 | 단일 쿼리 생성 시간 **3초 이내**       | RTX 4090 단일 기준          |
| **Output Speed**    | 토큰 생성 속도 | **200 tokens/sec 이상**       | vLLM 서빙 기준              |
| **VRAM Efficiency** | 메모리 효율성  | 모델 로드 및 추론 시 **20GB 이하** 사용 | 24GB VRAM 내 여유 공간 확보 필수 |

### 2.1.3 안전성 및 형식 준수 - 가중치 10%

시스템 안정성과 보안 위협, 후처리 용이성을 평가합니다.

| **지표명**                  | **정의**   | **감점 요인**                     |
| ------------------------ | -------- | ----------------------------- |
| **Format Adherence**     | 출력 형식 준수 | SQL 외의 사족(설명, 마크다운 등) 포함 시 감점 |
| **Schema Hallucination** | 스키마 환각   | 존재하지 않는 테이블/컬럼 참조 여부          |

---

## 2.2 난이도별 가중치 및 데이터셋 구성

데이터셋은 총 100개를 유지하되, 비즈니스 중요도에 따라 난이도별 배점을 달리합니다.

- **Easy (10%)**: 단순 조건 조회/수정 (예: "예산 10만원으로 바꿔줘")
    
- **Medium (50%)**: 서브쿼리가 필요한 조건부 수정 (예: "2일 차 첫 번째 일정을 삭제해줘")
    
- **Advanced (40%)**: 로직이 복잡한 트랜잭션 (예: "1일 차랑 3일 차 일정 순서 바꿔줘")
    

---

## 2.3 최종 점수 산출 공식

각 모델의 최종 점수는 아래 공식에 따라 100점 만점으로 환산합니다.

$$\text{Total Score} = (A \times 0.6) + (P \times 0.3) + (R \times 0.1)$$

- **A (Accuracy Score):** $\frac{\text{Correct Queries}}{\text{Total Queries}} \times 100$
    
- **P (Performance Score):** 기준 시간(3초) 초과 시간당 1점 감점
    
- **R (Robustness Score):** 형식 위반 건당 1점 감점
    

---

## 2.4 통과 기준 (Acceptance Criteria)

서비스 도입을 위해서는 다음 기준을 **모두** 만족해야 합니다.

1. **종합 점수:** 85점 이상
    
2. **필수 조건:**
    
    - **Logic Match Rate(정답률):** 전체 80% 이상
        
    - **Advanced 난이도 정답률:** 70% 이상 (복잡한 로직 처리 능력 필수)
        
    - **치명적 쿼리:** 0건 (DB 에러 방지)
        
    - **평균 응답 속도:** 3.0초 미만
        
---

# 3. 모델 선정 (Model Selection)

## 3.1 모델 평가

**[모델 별 종합 성능 비교표]**

| **모델명**               | **파라미터** | **총점 (100)** | **Advanced (36)** | **Medium (54)**   | **Easy (10)**    | **실행 오류** | **결과 불일치** | **실행 시간** | **출력 속도**     | **비고**    |
| --------------------- | -------- | ------------ | ----------------- | ----------------- | ---------------- | --------- | ---------- | --------- | ------------- | --------- |
| **oss-20b-finetuned** | **20B**  | **85%**      | **91.7% (33/36)** | **83.3% (45/54)** | **70.0% (7/10)** | **9건**    | **5건**     | **01:14** | **531.8 t/s** | **최종 선정** |
| oss (base)            | 20B      | 83%          | 88.9% (32/36)     | 81.5% (44/54)     | 70.0% (7/10)     | 7건        | 9건         | 01:25     | 588.9 t/s     | Base 모델   |
| namu                  | 7B       | 41%          | 30.6% (11/36)     | 46.3% (25/54)     | 50.0% (5/10)     | 41건       | 17건        | 00:14     | 396.5 t/s     | 낮은 정확도    |
| qwen-2.5              | 3B       | 13%          | 16.7% (6/36)      | 3.7% (2/54)       | 50.0% (5/10)     | 61건       | 25건        | 01:04     | 226.7 t/s     | 잦은 오류     |
| frony                 | -        | 4%           | 0.0% (0/36)       | 0.0% (0/54)       | 40.0% (4/10)     | 84건       | 11건        | 00:43     | 286.8 t/s     | 사용 불가     |

- **실행 오류 (Execution Error):** SQL 문법 오류 또는 존재하지 않는 컬럼 참조 등으로 쿼리 실행 자체가 실패한 경우.
    
- **결과 불일치 (Mismatch):** 쿼리는 실행되었으나, 비즈니스 로직(조건절 누락 등)이 틀려 정답 데이터와 다른 결과가 나온 경우.
    

## 3.2 종합 평가 결과 요약

| **순위** | **모델명**               | **종합 점수** | **판정**     | **A: 정확도(60%)** | **P: 성능(30%)** | **R: 안전성(10%)** | **상세 지표 (Lat / Acc)** | **비고**                             |
| ------ | --------------------- | --------- | ---------- | --------------- | -------------- | --------------- | --------------------- | ---------------------------------- |
| **1**  | **oss-20b-finetuned** | **90.1점** | **✅ Pass** | **85점**         | **100점**       | **91점**         | 2.96s / 85%           | **유일한 합격**<br><br>(Advanced 91.7%) |
| 2      | oss (base)            | 89.1점     | ❌ Fail     | 83점             | 100점           | 93점             | **3.40s** / 83%       | **속도 기준 미달**<br><br>(3.0s 초과)      |
| 3      | namu (7B)             | 60.5점     | ❌ Fail     | 41점             | 100점           | 59점             | 0.56s / 41%           | 정확도/안전성 미달<br>(MySQL 문법 오류 발생)     |
| 4      | qwen-2.5 (3B)         | 41.7점     | ❌ Fail     | 13점             | 100점           | 39점             | 2.56s / 13%           | 한국어 이해 부족                          |
| 5      | frony                 | 24.0점     | ❌ Fail     | 4점              | 100점           | 16점             | 1.72s / 4%            | 사용 불가<br>프롬프트 최적화를 하지 못함           |

## 3.2 오류 원인 분석 (Failure Analysis)

모델 선정 과정에서 탈락한 모델들의 주요 실패 원인을 분석한 결과, 크게 **언어 이해도**와 **프롬프트 민감도** 문제가 식별되었습니다.

1. **한국어 이해 부족 (Language Barrier):**
    
    - `qwen-2.5`, `frony` 등 다국어 지원이 제한적인 모델들은 한국어로 된 질문(예: "~로 바꿔줘", "마지막 일정")의 뉘앙스를 정확한 SQL 조건절(WHERE, ORDER BY ... LIMIT)로 변환하지 못해 낮은 성능을 보였습니다.
        
2. **프롬프트 최적화 미비 (Prompt Sensitivity):**
    
    - `namu`나 `sqlcoder` 계열 모델들은 해당 모델이 선호하는 특정 프롬프트 구조(Instruction Format)가 있으나, 이번 테스트에서는 공통된 범용 프롬프트를 적용했습니다. 이로 인해 모델의 잠재 성능이 충분히 발휘되지 못하고 실행 오류(Execution Error)나 환각(Hallucination)이 발생했습니다.
        
3. **복잡한 로직 처리 실패:**
    
    - Advanced 난이도(JOIN, 다중 쿼리 등)에서 경량 모델들은 문법적 오류(Syntax Error)를 다수 범했습니다.
        

## 3.3 선정 결과 및 근거

**최종 선정 모델: `oss-20b-sql-finetuned`** (wicaksana-bithealth/Text-To-SQL-GPT-OSS-20B-Finetuned)

**[선정 근거]**

1. **높은 정확도 및 논리적 완성도:**
    
    - 테스트 모델중 가장 높은 85%의 정화도를 보여주며 사용자의 의도를 가장 정확하게 파악하고 SQL쿼리를 생성하였습니다.
        
2. **고난이도 쿼리 처리:
    
    -  **Advanced 난이도**에 해당하는 복잡한 로직에서 **91.7%**의 성공률을 기록했습니다.
        
3. **빠른 성능:**
    
    - 20B 모델이지만 양자화를 통해서 7B과 유사한 메모리를 사용하여 빠른 속도를 보여줍니다.
        

---

# 4. 인프라 선정 (Infrastructure Selection)

## 4.1 선정 과정 (Requirements Analysis)

테스트 환경(A6000 x 4)은 대량의 벤치마크를 빠르게 수행하기 위함이었으나, 실제 서비스 서빙(Serving) 환경은 비용 효율성을 고려하여 **단일 GPU** 구성을 목표로 하였습니다.

- **성능 추산 (Performance Estimation):**
    
    - 테스트 결과(4 GPUs): 100건 처리에 74초 소요.
        
    - **단일 GPU 환산 시:** 100건 처리에 약 **296초(약 5분)** 소요 예상.
        
    - **건당 Latency:** **약 2.96초/query**. 이는 실시간 채팅 서비스의 응답 속도로 충분히 수용 가능한 범위입니다.
        
- **모델 스펙:**
    
    - 20B 모델 (4-bit Quantization) + vLLM 구동 시 약 14~16GB VRAM 필요.
        

## 4.2 선정 결과 및 근거

vLLM 엔진의 최적화 성능을 활용하여 단일 GPU로도 충분한 속도를 낼 수 있는 **NVIDIA RTX 4090 (24GB)**를 최종 선정하였습니다.

- **Cloud Provider:** RunPod.io
    
- **Selected GPU:** **NVIDIA RTX 4090 (24GB VRAM)**
    
- **Serving Framework:** **vLLM**
    

**[선정 근거]**

1. **vLLM 구동 최적화:** 양자화된 모델 로드 후 약 10GB의 여유 VRAM을 vLLM의 KV Cache로 활용하여, 긴 SQL 쿼리 생성 시에도 OOM 없이 안정적인 추론이 가능합니다.
    
2. **비용 효율성:** 테스트에 사용된 고사양 장비(A6000 x 4) 대신, 시간당 비용이 저렴한 RTX 4090 1대로 구성을 최적화하였습니다.
    
3. **충분한 추론 속도:** 단일 4090 사용 시에도 건당 약 3초 이내의 응답 속도가 예상되므로, 사용자 경험(UX)을 저해하지 않습니다.
    

---

# 5. 테스트 프롬프트 

모델의 성능을 극대화하기 위해 XML 기반의 스키마 정의와 Few-Shot Learning 기법이 적용된 프롬프트를 사용하였습니다.

## 5.1 데이터베이스 스키마

LLM이 테이블 간의 관계(FK)를 명확히 이해할 수 있도록 XML 형식을 사용했습니다.

XML

```
<database name="travel_service">
    <tables>
        <table name="trips">
            <columns>
                <column name="id" type="INT" primaryKey="true">Trip ID</column>
                <column name="title" type="VARCHAR(255)">Title</column>
                <column name="total_budget" type="INT">Budget</column>
                <column name="arrival_date" type="DATE">Arrival Date</column>
                <column name="departure_date" type="DATE">Departure Date</column>
                <column name="travel_city" type="VARCHAR(100)">City</column>
            </columns>
        </table>
        <table name="itinerary_item_transports">
            <columns>
                <column name="transport_id" type="INT" primaryKey="true">Transport ID</column>
                <column name="itinerary_item_id" type="INT">Item ID</column>
                <column name="transport" type="VARCHAR(50)">Type (BUS, SUBWAY...)</column>
                <column name="start_time" type="TIME">Start Time</column>
                <column name="duration_time" type="TIME">Duration</column>
                <column name="event_order" type="INT">Order</column>
            </columns>
        </table>
    </tables>
</database>
```

## 5.2 프롬프트 템플릿

역할 부여, 명확한 가이드라인, 그리고 난이도별 Few-Shot 예제를 포함하여 결과의 일관성을 확보했습니다.

Markdown

```
### Role
You are a Senior MySQL Database Engineer and Data Analyst. Your task is to generate precise and executable MySQL queries based on the user's natural language request.

### Context
You are managing a 'Travel Itinerary Service' database. Users will ask to modify their travel plans, such as updating budgets, changing schedules, or deleting items.

### Database Schema (XML)
Here is the complete database structure. Use this to understand table relationships and column names.
{schema}

### Critical SQL Guidelines
1. **Dialect**: Use strict MySQL syntax.
2. **Date/Time**: 
   - Use `ADDTIME(col, 'HH:MM:SS')` or `SUBTIME(col, 'HH:MM:SS')` for time calculations.
   - Date format is 'YYYY-MM-DD', Time format is 'HH:MM:SS'.
3. **Update Logic**:
   - When updating based on a rank/order (e.g., "2nd place"), use a subquery with `LIMIT` and `OFFSET`.
   - **Important**: In MySQL, you cannot update a table that is currently being selected in the `WHERE` clause. You MUST use a nested subquery alias (e.g., `FROM (SELECT ...) as sub`) or use `UPDATE ... JOIN` syntax to avoid Error 1093.
4. **Swapping**:
   - If the user asks to "swap" or "switch" items (e.g., "swap day 1 and 2"), use a `CASE` statement within a single `UPDATE` query.
5. **Current Context ID**: 
   - The user is asking about ID **{target_id}**. Use this ID in your `WHERE` clause.

### Few-Shot Examples (Pattern Matching)

**Example 1 (Easy - Update Budget)**
User: "Set the total budget to 1,500,000 won."
SQL: UPDATE trips SET total_budget = 1500000 WHERE id = 12;

**Example 2 (Medium - Update Time with Subquery)**
User: "Change the start time of the 2nd place on Day 1 to 10 AM."
SQL: UPDATE itinerary_item_places SET start_time = '10:00:00' WHERE id = (SELECT id FROM (SELECT p.id FROM itinerary_item_places p JOIN itinerary_items i ON p.itinerary_item_id = i.id WHERE i.travel_id = 34 AND i.day_index = 1 ORDER BY p.event_order LIMIT 1 OFFSET 1) as sub);

**Example 3 (Advanced - Swap Days)**
User: "Switch the schedule of Day 1 and Day 2."
SQL: UPDATE itinerary_items SET day_index = CASE day_index WHEN 1 THEN 2 WHEN 2 THEN 1 ELSE day_index END WHERE travel_id = 38 AND day_index IN (1, 2);

### User Request
User Question: "{question}"

### Output
Provide ONLY the SQL query. Do not include markdown formatting (like ```sql), explanations, or comments.
SQL:
```