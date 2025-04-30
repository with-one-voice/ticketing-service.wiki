<hr>
<h1>🪑 좌석 선점</h1>
<h2>✅ 시나리오</h2>
<p>목적 : 다수의 유저가 동시에 동일한 세션에서 좌석을 선점할 때 시스템 성능 측정</p>

항목 | 값
-- | --
Thred Group | 유저 : 300명 /  Ramp-up : 15s (초당 20명 증가) / Loop count : 1회
TimeOut | Connect : 3초, Response : 5초
HTTP Method | PATCH
URL | http://localhost/8080/api/seats/${sessionId}/hold
Headers | Content-type : application/json , Authorization : ${token}
Body |  


<p><strong>개선안</strong></p>
<ul>
<li><strong>API 동시성 제어 로직 필요</strong>
<ul>
<li>좌석 선점/티켓 생성 모두 원자성 보장, 동시 요청 충돌 방지 필요.</li>
<li>Redis 기반 분산 Lock 또는 DB-Level Lock 검토.</li>
</ul>
</li>
<li><strong>성공/실패 로그 명확화</strong>
<ul>
<li>실패 이유 (좌석 없음, 세션 종료, 예외 발생 등)를 별도 로그 필드로 수집해서 분석하세요.</li>
</ul>
</li>
<li><strong>비동기 처리 고려</strong>
<ul>
<li>티켓 생성이 오래 걸린다면 일부 작업을 비동기로 분리하여 병렬 처리할 수 있습니다.</li>
</ul>
</li>
<li><strong>성능 최적화</strong>
<ul>
<li>DB 인덱스, 트랜잭션 범위, 서비스 로직 경량화, Redis 캐시 적극 활용.</li>
</ul>
</li>
</ul>
<!-- notionvc: 96e25bd8-dd40-4f6e-ab36-692bec53b182 -->---

# 🪑 좌석 선점

## ✅ 시나리오

목적 : 다수의 유저가 동시에 동일한 세션에서 좌석을 선점할 때 시스템 성능 측정

| 항목 | 값 |
| --- | --- |
| Thred Group | 유저 : 300명 /  Ramp-up : 15s (초당 20명 증가) / Loop count : 1회 |
| TimeOut | Connect : 3초, Response : 5초 |
| HTTP Method | PATCH |
| URL | [http://localhost/8080/api/seats/${sessionId}/hold](http://localhost/8080/api/seats/$%7BsessionId%7D/hold) |
| Headers | Content-type : application/json , Authorization : ${token} |
| Body |  |

```json
{
	"seatIds" : ["476b0539-4436-4a24-86cd-fe159325884d"]
}
```

## ✅ 추측

- (동시성 제어 적용 전) → 일부는 200 OK 성공, 일부는 Fail
- 성공 응답 시 좌석 상태 : HOLD
- 응답시간 < 500ms

## ✅ 결과

### 1. View Results in Table

![image.png](attachment:f6ad88d4-faaf-44e3-8a78-2ea5ea7779b6:image.png)

- SampleTime 기준으로 500ms 초과가 다수, 828ms까지 응답 소요됨
- 일부 요청은 100ms 이하로 빠르게 처리됨
- **실패 원인 : 중복 좌석 선점 또는 동시성 제어 미적용**

### 2. Time-Per-Second

(초당 처리된 요청 수(성공/실패)를 나타냄)

![좌석선점TPS.png](attachment:397c0837-3df4-4ecc-8d35-af8b1fcb100a:좌석선점TPS.png)

- 초당 10~30건 정도의 처리량이 나옴
- 일정 시점에 실패(`빨간점`)**가 보임**
- **결과 해석 : API 처리량은 비교적 양호함. 하지만, 동시 요청에 문제 발생함. 락 적용이 안되었거나, 자원 선점 중복 발생 가능성 존재함.**

### 3. Response Time Over Time

(요청에 대한 응답시간 분포) 

![좌석선점RTOT.png](attachment:d55c6728-0990-4f40-be41-d877ec06fd81:좌석선점RTOT.png)

- 10초 경과 이후부터 응답 시간 급격히 증가해 **5초까지 도달**
- 결과 해석
    - 처음에는 요청이 잘 처리됨
    - **중간 이후 병목** 발생
    - 선점 로직이 선착순이 아니거나, **락 처리가 안되어 충돌**하면서 DB 등에서 지연 발생 가능

### 4. Active Threads Over Time

(시간 경과에 따라 활성 사용자 수가 어떻게 증가하고 감소하는지 보여줌)

![좌석선점ATOT.png](attachment:dd0da0cd-08e4-48f6-be88-af097cbede3b:좌석선점ATOT.png)

- **그래프 해석**
    - **00:00 ~ 00:06**:
        - 활성 사용자 수가 10~15명 수준으로 유지
        - 일부 요청이 빠르게 끝나면서 쓰레드가 소멸되거나 너무 빨리 시작되어 분포가 고르지 못한 상태
    - **00:07 이후 급격한 증가**:
        - 8초 이후부터 쓰레드가 본격적으로 ramp-up 되며 **10~15초 구간에서 최대치인 약 100명까지 도달**
        - 이는 설정한 15초 ramp-up의 후반부로, 거의 모든 쓰레드가 완료된 상태
    - **00:16 ~ 00:20**:
        - Loop가 1번이라 요청을 마친 쓰레드는 소멸되고, **총 활성 쓰레드 수는 감소**

## 🎯 종합 분석

| 항목 | 추정 수치 |
| --- | --- |
| **실제 최대 TPS** | 약 **25~30건/초** |
| **처리 가능한 동시 사용자 수** | 약 **100~120명** 수준까지는 비교적 안정적 |
| **응답 시간 급증 시점** | 약 **150명 이상 활성 시점 (~14초)** |

**안정적으로 처리 가능한 범위**

- 약 **100~120명 동시 요청**까지는 타임아웃 없이 수용 가능
- 이후는 **응답 시간 급증 + 요청 실패율 증가**

---

# 🎫 티켓 생성

## ✅ 시나리오

목적 : 다수의 유저가 특정 공연의 티켓을 동시에 생성 요청할 때 시스템 성능 측정

| 항목 | 값 |
| --- | --- |
| Thred Group | 유저 : 100명 /  Ramp-up : 10s (초당 10명 증가) / Loop count : 1회 |
| TimeOut | Connect : 3초, Response : 5초 |
| HTTP Method | POST |
| URL | http://localhost/8080/api/tickets |
| Headers | Content-type : application/json , Authorization : ${token} |
| Body |  |

```json
{
	"userId" : "a34c3a2a-e3ea-428d-a250-69749e64ce95",
	"sessionId" : "301be7aa-e924-4abb-85a4-e48f958a009f",
	"seatId" : "2ca35882-c356-4423-8110-f31a67e1a7d2"
}
```

## ✅ 추측

- 일부는 200 OK 성공, 일부는 Fail (동시성 제어 적용 전)
- 응답시간 < 1000ms

## ✅ 결과

### 1. View Results in Table

![image.png](attachment:c357e17d-91cc-4d6d-b1ed-f8c4d9ce1ba4:image.png)

- **성공 요청**은 주로 응답 시간이 **3000ms 이상**인 경우
- 응답 시간이 짧은 요청들 다수는 실패 상태
- 아마도 **예외 상황(좌석 중복, 동시성 이슈 등)**에 의한 **실패**일 가능성이 높음

### 2. Time-Per-Second

![티켓생성TPS.png](attachment:66876110-0964-4e74-9921-fe41b84c04cf:티켓생성TPS.png)

- 실패 요청이 대부분이며, 성공 요청은 극히 일부 시간대에만 발생
- TPS 최대치는 약 25TPS로, **100명 유저 대비 성공률 매우 낮음**

### 3. Response Time Over Time

![티켓생성RTOT.png](attachment:63648221-dad6-469d-8c36-dc94122e9417:티켓생성RTOT.png)

- 00:00:04~06 사이에 **최대 응답 시간 약 4000ms 도달**, 이후 감소하는 형태
- 병렬 요청이 몰리며 서버가 응답 지연을 일으키고, 쓰레드 수가 줄어들며 회복하는 흐름
- **초반 요청 지연**에 의해 **전체 부하 처리 효율 저하 발생**

### 4. Active Threads Over Time

![티켓생성ATOT.png](attachment:898f708a-52ef-48dd-995d-5cc673c0b965:티켓생성ATOT.png)

- 약 00:00:03 부터 100명의 쓰레드가 점진적으로 생성되기 시작해 00:00:08에 피크 (약 30명 이상)을 찍고 다시 줄어듦
- 10ms ramp-up 설정 대비 느리게 올라가는 이유는 서버 문제일 수 있음..
- 부하 걸기 전 이미 많은 요청이 큐에 쌓이거나 응답 지연 누적되고 있음을 시사함

## 🎯 종합 분석

| 항목 | 분석 결과 |
| --- | --- |
| **성공률** | 매우 낮음. 대부분 실패 처리됨 |
| **응답 시간** | 피크 시 4초 이상까지 증가. 서버 부하에 취약함 |
| **TPS** | 처리 가능한 최대 TPS는 약 25이며, 대부분 실패 TPS |
| **동시성 대응** | 거의 없음 — 성공 요청의 응답 시간이 길고, 실패 다수 발생 |

**개선안**

- **API 동시성 제어 로직 필요**
    - 좌석 선점/티켓 생성 모두 원자성 보장, 동시 요청 충돌 방지 필요.
    - Redis 기반 분산 Lock 또는 DB-Level Lock 검토.
- **성공/실패 로그 명확화**
    - 실패 이유 (좌석 없음, 세션 종료, 예외 발생 등)를 별도 로그 필드로 수집해서 분석하세요.
- **비동기 처리 고려**
    - 티켓 생성이 오래 걸린다면 일부 작업을 비동기로 분리하여 병렬 처리할 수 있습니다.
- **성능 최적화**
    - DB 인덱스, 트랜잭션 범위, 서비스 로직 경량화, Redis 캐시 적극 활용.