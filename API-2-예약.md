> 저장소 [`docs/api.md`](https://github.com/Grandis-2/mock/blob/epic/NV-1/docs/api.md) 「2. 예약」의 사본입니다(커밋 `f2ef751` 기준). Mock API 계약의 정본은 저장소 파일입니다. 계약을 바꾸려면 저장소의 이 파일을 고치는 PR로 합니다.

**목차**

- [2-1. 예약 등록: POST /external/reservations](#2-1-예약-등록-post-externalreservations)
- [2-2. 원장 목록 조회: GET /external/reservations](#2-2-원장-목록-조회-get-externalreservations)
- [2-3. 번호로 단건 조회: GET /external/reservations/{externalNumber}](#2-3-번호로-단건-조회-get-externalreservationsexternalnumber)
- [2-4. 키로 등록 상태 조회: GET /external/reservations/by-key/{externalKey}](#2-4-키로-등록-상태-조회-get-externalreservationsby-keyexternalkey)
- [2-5. 예약 취소: POST /external/cancellations](#2-5-예약-취소-post-externalcancellations)

## 2-1. 예약 등록: POST /external/reservations

### 요구사항

- 본 서비스가 접수한 예약을 등록하고 외부 예약번호를 발급합니다. 형식은 **`R-yyyyMMdd-NNNNNNNNNN`**(UTC 발급일 + 10자리 난수)이고, 겹치면 새 번호로 다시 뽑습니다. 부하 시험을 반복해도 번호가 잘 겹치지 않게 10자리입니다(5-2 reset).
- 같은 키 · 같은 내용의 성공 요청은 같은 외부 예약번호를 돌려줍니다(과제 명세).
- **같은 키 · 다른 내용의 요청은 422로 거절합니다**(요구사항 5.3 · ERD).
- 키 선점 · 등록 · 결과 기록을 원자적으로 처리합니다.
- 성공만 저장 · 재생하며, 일시 실패는 저장하지 않습니다.
- 커밋 후 응답만 유실된 경우 저장된 성공을 재생합니다.
- 취소 표식이 있는 키는 재생보다 먼저 거절합니다.
- 설정된 지연과 실패 확률을 이 API에만 적용합니다.

### Request

**Headers**

```text
Content-Type: application/json
Accept: application/json
Idempotency-Key: 9f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f
```

| 이름 | 위치 | 타입 | 필수 | 제약 |
| --- | --- | --- | --- | --- |
| `Idempotency-Key` | header | string | 필수 | 영문 · 숫자 · `. _ -` 1 ~ 100자(1-6 멱등 키). 본 서비스는 `preorder_token`(`char(36)` UUID)을 보냅니다 |

**Body**: 본 서비스의 `RegisterRequestPayload` 그대로입니다. 원장에 들어가는 칸은 1-7 「내용 비교」 표를 따릅니다.

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `ourReservationId` | string | 필수 | 우리 `preorder_token`. **`Idempotency-Key` 헤더와 같아야 합니다.** 다르면 400이고 어느 키로도 저장하지 않습니다 |
| `customerRef` | string | 필수 | `customers.id`(UUID) 문자열 → `customer_id`. **소문자 표준 UUID** |
| `itemCode` | string | 필수 | `products.id`(UUID) 문자열 → `product_id`. 같은 규칙 |
| `optionCode` | string | 필수 | `product_options.sku` → `sku`. `maxLength=80` |
| `qty` | integer | 필수 | 수량. **1만** 받습니다. 저장하지 않습니다 |
| `scope` | string | 필수 | 요청 범위. 지금은 `preorder`. `maxLength=50`. 저장 · 비교하지 않습니다 |

```json
{
  "ourReservationId": "9f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f",
  "customerRef": "0199a3f2-7c4e-7a10-8b2d-3f4e5a6b7c8d",
  "itemCode": "0199a3f2-7c4e-7b20-9c3e-4f5a6b7c8d9e",
  "optionCode": "SM-G999-256-BLK",
  "qty": 1,
  "scope": "preorder"
}
```

### 시스템 처리

지연 · 실패 판정은 **잠금 밖**에서 먼저 처리합니다. 잠금을 쥐는 시간을 짧게 유지하고, 지연 중에도 취소 요청이 들어올 수 있게 하기 위해서입니다.

**트랜잭션 밖**

1. 설정된 `registerLatencyMs`를 **평균으로** 대기합니다(`× (1 ∓ latencyJitter)` 균등분포). **잠금을 아직 잡지 않았으므로 그사이 취소 요청이 표식을 남길 수 있습니다.**
2. 설정된 `failureRate`로 일시 실패를 일으킵니다. 커밋 전이므로 아무것도 저장하지 않습니다.

**트랜잭션 안**

3. 키 행을 **잠금 읽기**로 잠급니다. 같은 키의 다른 요청이 처리 중이면 그 트랜잭션이 끝날 때까지 기다립니다. 행이 없으면 잠금이 걸리지 않으며(READ COMMITTED), 같은 새 키의 동시 요청은 6단계 INSERT에서 직렬화됩니다.
4. **취소 표식이 있으면 409 `KEY_CANCELED`입니다.** 등록을 만들지 않으며, 재생보다 먼저 검사합니다.
5. 등록이 이미 있으면 다음과 같습니다.
   - **내용이 같으면** 201 + `X-Idempotent-Replay: true`로 재생합니다.
   - **내용이 다르면** 422 `KEY_PAYLOAD_MISMATCH`입니다. 기존 등록을 바꾸지 않습니다.
6. 등록을 커밋하고 201로 응답합니다. INSERT가 1062(중복 키)를 받으면 다른 요청(등록 · 취소)이 먼저 만든 것이므로 3단계부터 다시 합니다. ERD가 1062를 정상 분기로 정했습니다.
7. `RESPONSE_LOST_AFTER_COMMIT` 결함이 걸려 있으면, 커밋한 뒤 유지 시간 동안 응답하지 않습니다(결과 불명).

> 지연이 트랜잭션 밖이라 재생되는 요청도 지연을 한 번 겪습니다. 순서를 이렇게 둔 이유는 [README](https://github.com/Grandis-2/mock/blob/epic/NV-1/README.md) 「설계와 기술 특이점」 1에 있습니다.

### Response

**201 Created**

응답 헤더는 `X-Idempotent-Replay`(boolean) · `X-Mock-Config-Version`(integer) · `X-Mock-Injected-Latency-Ms`(integer)이고, 주입한 실패에만 `X-Mock-Injected-Failure`(string)가 붙습니다.

| 헤더 | 설명 |
| --- | --- |
| `X-Mock-Injected-Latency-Ms` | 이 요청에 **실제로 뽑힌 지연**(ms)이며, 0이어도 싣습니다. 지연이 원장을 보기 전이라 201만이 아니라 409 · 422 · 500에도 실립니다(형식이 틀린 400에는 없음). 부하 판정이 요청마다 `관측 − 이 값`으로 Mock이 더한 시간을 구할 때 쓰며, 워커는 쓰지 않습니다 |
| `X-Mock-Injected-Failure` | **일부러 낸 실패에만** 붙는 시험용 표식이고, 값은 그 종류입니다(`HTTP_500` · `HTTP_500_NO_BODY` · `HTTP_502` · `HTTP_503` · `HTTP_504` · `TIMEOUT`). 부하 판정이 주입 실패와 Mock의 진짜 오류를 가를 때 씁니다. **실제 장비는 이 헤더를 보내지 않으므로 워커는 이것으로 분기하지 않습니다** |

```json
{
  "externalKey": "9f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f",
  "externalNumber": "R-20260916-0048213579",
  "customerId": "0199a3f2-7c4e-7a10-8b2d-3f4e5a6b7c8d",
  "productId": "0199a3f2-7c4e-7b20-9c3e-4f5a6b7c8d9e",
  "sku": "SM-G999-256-BLK",
  "status": "ACTIVE",
  "confirmedAt": "2026-09-16T10:00:03.412Z",
  "canceledAt": null
}
```

**주요 오류**

| 응답 | errorCode | 설명 |
| --- | --- | --- |
| 400 | `INVALID_REQUEST` | 필수 값 누락 · 계약에 없는 필드 · 키 길이 · `ourReservationId` ≠ 헤더 키 · 참조가 소문자 표준 UUID가 아님 · `qty` ≠ 1 |
| 409 | `KEY_CANCELED` | 취소 표식이 있는 키 |
| **422** | **`KEY_PAYLOAD_MISMATCH`** | **같은 키로 다른 `customerRef` · `itemCode` · `optionCode`** (`scope`는 비교하지 않음) |
| 500 | `UPSTREAM_UNAVAILABLE` | `failureMode=HTTP_5XX`의 주입 실패(MIXED의 `HTTP_500`도 같습니다). 커밋 전 |
| 500 | 없음 (본문 없음) | `failureMode=MIXED`의 `HTTP_500_NO_BODY`. 커밋 전. 워커에게는 결과 불명 |
| 502 · 503 · 504 | 없음 (HTML 본문) | `failureMode=MIXED`의 앞단 장비 흉내. `Content-Type: text/html`, `Accept`와 상관없이 HTML. 커밋 전. 워커에게는 결과 불명 |

MIXED의 HTML 본문은 대표 모양입니다(장비마다 문구가 달라 정답이 없습니다). 워커는 문구가 아니라 상태와 `errorCode` 유무로 분기해야 합니다.

```html
<html>
<head><title>502 Bad Gateway</title></head>
<body>
<center><h1>502 Bad Gateway</h1></center>
</body>
</html>
```

```json
{
  "errorCode": "KEY_PAYLOAD_MISMATCH",
  "errorMessage": "같은 키로 다른 내용이 요청되었습니다. optionCode 이(가) 다릅니다.",
  "replayable": false,
  "externalNumber": "R-20260916-0048213579"
}
```

### 확인 시나리오

| 시나리오 | 기대 결과 |
| --- | --- |
| 같은 키 · 같은 내용 연속 2회 | 같은 번호. 2회차 `X-Idempotent-Replay: true` |
| **같은 키 · 다른 optionCode** | **422 `KEY_PAYLOAD_MISMATCH`. 기존 등록 그대로** |
| `ourReservationId`가 헤더 키와 다름 | 400 `INVALID_REQUEST`. 어느 키로도 저장 안 됨 |
| `customerRef`가 대문자 UUID · 하이픈 없는 표기 · 숫자 `"1001"` | 400 `INVALID_REQUEST`. 소문자 표기와 같은 신청으로 보지 않음(등록된 키에도 422 · 재생이 아님) |
| `qty`가 1이 아님 | 400 `INVALID_REQUEST` (422 아님) |
| 같은 키 · `scope`만 다름 | 201 재생 (`scope`는 비교하지 않음) |
| 같은 키 동시 10건 | 정확히 1건만 등록. 번호 1개. 9건은 `X-Idempotent-Replay: true` |
| 취소된 키로 등록 시도 | 409 `KEY_CANCELED`. 등록 생성 안 됨 |
| **등록 성공 → 취소 → 같은 키 재등록** | **409 `KEY_CANCELED`.** 201 재생이 아님 |
| 실패율 1.0으로 10회 실패 → 0.0 변경 후 재시도 | 즉시 성공. 저장된 실패를 재생하지 않음 |
| `RESPONSE_LOST_AFTER_COMMIT` 주입 후 재시도 | 저장된 성공 재생. 등록 1건 |
| 커밋 직후 강제 종료 → 재기동 → 같은 키 재요청 | 저장된 성공 재생. 새 번호 발급 없음 |

- **동시 요청 시나리오는 최소 100회 반복해야 의미가 있습니다.** 동시성 버그는 경합에서만 나오므로, 한 번 통과는 증명이 아닙니다.
- **실패율 시나리오는 100%로 돌려야 드러납니다.** 일시 실패를 저장하면 실패율을 0%로 내려도 저장된 실패가 영원히 재생되어, 예약이 최종 확정에 도달하지 못합니다. 5%로만 시험하면 보이지 않습니다.

---

## 2-2. 원장 목록 조회: GET /external/reservations

### 요구사항

- 원장의 모든 행을 외부 키 순서로 한 페이지씩 돌려줍니다. 등록 행과 취소 표식 행(등록 전 취소)을 모두 줍니다.
- **정합성 검사가 Mock 쪽 등록을 전부 받아 갈 때 씁니다.** 키 조회는 본 서비스가 아는 키만 물을 수 있어서, "Mock에만 있는 등록"이나 "같은 회원 · 상품의 활성 등록 2건"을 찾지 못하기 때문입니다.
- 등록용 지연 · 실패 설정을 적용하지 않습니다.

### Request

**Headers**

```text
Accept: application/json
```

| 이름 | 위치 | 타입 | 필수 | 제약 |
| --- | --- | --- | --- | --- |
| `cursor` | query | string | 선택 | 이 외부 키보다 큰 행부터 줍니다. 앞 응답의 `nextCursor`를 그대로 보냅니다. 없으면 처음부터입니다. 영문 · 숫자 · `. _ -` 1 ~ 100자 |
| `size` | query | integer | 선택 | 한 페이지 건수. 1 ~ 1000, 기본 500 |

**Body**: 없음

```text
GET /external/reservations?size=500
GET /external/reservations?cursor=9f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f&size=500
```

### 시스템 처리

1. 쿼리 파라미터를 본문처럼 엄격하게 검사합니다. **모르는 이름 · 같은 이름 두 번 · 빈 값 · 범위를 벗어난 `size`는 400입니다.** 모르는 이름을 버리면 `productId=…`로 거른 줄 알고 전체를 받기 때문입니다.
2. 외부 키가 `cursor`보다 큰 행을 키 순서로 `size`건 읽습니다. 잠그지 않으므로, 진행 중인 등록을 기다리지 않고 목록 읽기가 등록을 막지도 않습니다.
3. 더 남아 있으면 `nextCursor`에 이 페이지 마지막 행의 키를, 없으면 `null`을 넣습니다. 남은 행이 딱 `size`건이어도 `null`입니다(빈 페이지를 한 번 더 부르지 않게).

**외부 키 순서로 넘기는 이유.** 키는 바뀌지 않으므로, 넘기는 사이에 등록 · 취소가 들어와도 원래 있던 행은 정확히 한 번씩 나옵니다. 오프셋 방식이면 앞쪽에 새 행이 끼는 순간 한 행이 두 번 나오거나 빠집니다. 넘기는 중에 새로 생긴 행은 나올 수도 안 나올 수도 있습니다.

### Response

**200 OK**

`items` 한 건은 `POST /external/reservations`의 201과 같은 형식입니다. 취소 표식만 있는 행은 `externalNumber` · `customerId` · `productId` · `sku` · `confirmedAt`이 `null`입니다. 값이 없어도 필드를 생략하지 않습니다.

```json
{
  "items": [
    {
      "externalKey": "1d6e82a4-1260-06c4-8e9f-0a1b2c3d4e5f",
      "externalNumber": null,
      "customerId": null,
      "productId": null,
      "sku": null,
      "status": "CANCELED",
      "confirmedAt": null,
      "canceledAt": "2026-09-16T10:10:00.000Z"
    },
    {
      "externalKey": "9f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f",
      "externalNumber": "R-20260916-0048213579",
      "customerId": "0199a3f2-7c4e-7a10-8b2d-3f4e5a6b7c8d",
      "productId": "0199a3f2-7c4e-7b20-9c3e-4f5a6b7c8d9e",
      "sku": "SM-G999-256-BLK",
      "status": "ACTIVE",
      "confirmedAt": "2026-09-16T10:00:03.412Z",
      "canceledAt": null
    }
  ],
  "nextCursor": "9f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f"
}
```

**주요 오류**

| 응답 | errorCode | 설명 |
| --- | --- | --- |
| 400 | `INVALID_REQUEST` | 모르는 쿼리 파라미터 · 같은 파라미터 두 번 · `cursor` 형식이 틀림 · `size`가 1 ~ 1000 정수가 아님 |

### 확인 시나리오

| 시나리오 | 기대 결과 |
| --- | --- |
| `nextCursor`를 따라 끝까지 부름 | 모든 행이 키 순서로 한 번씩. 마지막 응답의 `nextCursor`는 `null` |
| 취소 표식만 있는 키 | 목록에 나옴(`status` `CANCELED`, 번호 · 상품 필드 `null`) |
| 실패율 100% | 200, 지연 · 실패를 적용하지 않음 |
| `?productId=<상품 UUID>` | 400. 거르지 않고 전체를 주는 일이 없음 |

---

## 2-3. 번호로 단건 조회: GET /external/reservations/{externalNumber}

### 요구사항

- 외부 예약번호로 단건 조회하며, 취소된 등록도 돌려줍니다.
- 관리자 화면에서 특정 예약의 외부 상태를 확인할 때 씁니다.
- 등록용 지연 · 실패 설정을 적용하지 않습니다.

### Request

**Headers**

```text
Accept: application/json
```

| 이름 | 위치 | 타입 | 필수 | 제약 |
| --- | --- | --- | --- | --- |
| `externalNumber` | path | string | 필수 | 영문 · 숫자 · `. _ -` 1 ~ 100자 |

**Body**: 없음

### 시스템 처리

1. 번호 형식이 틀리면 400이고 조회하지 않습니다. 404 `NOT_FOUND`는 "그 기록이 없다"에만 씁니다.
2. 외부 예약번호로 등록 행을 조회합니다.
3. 취소된 등록이면 `status`를 `CANCELED`로, `canceledAt`을 채워 돌려줍니다. 숨기지 않습니다.
4. 없으면 404입니다.

### Response

**200 OK**: `POST /external/reservations`의 201과 같은 형식입니다.

**주요 오류**

| 응답 | errorCode | 설명 |
| --- | --- | --- |
| 400 | `INVALID_REQUEST` | 번호 형식이 틀림 |
| 404 | `NOT_FOUND` | 등록되지 않았습니다 |

### 확인 시나리오

| 시나리오 | 기대 결과 |
| --- | --- |
| 취소된 등록 단건 조회 | 200 반환 (숨기지 않음) |

---

## 2-4. 키로 등록 상태 조회: GET /external/reservations/by-key/{externalKey}

### 요구사항

- 외부 키로 등록과 취소 표식을 함께 조회합니다.
- **응답 유실 후 재시도하기 전에 확인하는 용도입니다.** 응답이 유실되면 본 서비스는 외부 번호를 모르므로, 번호 기준 조회로는 확인할 수 없습니다.
- `external_key`가 PK라 한 키의 등록은 최대 1건이고, `registrations` 배열은 0 ~ 1개입니다.
- `storedOutcome`에는 성공만 나타납니다. 일시 실패는 저장하지 않기 때문입니다.
- 기록이 전혀 없으면 404입니다. 이는 **조회 시점에 커밋됐거나 트랜잭션 안에 있는 등록이 없다**는 뜻입니다. 지연 구간(트랜잭션 밖)에서 기다리는 요청과 아직 도착하지 않은 요청은 포함하지 않으므로, 404 뒤에 같은 키가 등록될 수 있습니다.

### Request

**Headers**

```text
Accept: application/json
```

| 이름 | 위치 | 타입 | 필수 | 제약 |
| --- | --- | --- | --- | --- |
| `externalKey` | path | string | 필수 | 영문 · 숫자 · `. _ -` 1 ~ 100자. 우리 `preorder_token` |

**Body**: 없음

### 시스템 처리

1. **키 행을 잠금 읽기(`SELECT ... FOR SHARE`)로 조회합니다.** 같은 키의 등록 트랜잭션이 커밋될 때까지 기다립니다.
2. 취소 표식이 있으면 `cancelMarkerAt`에 시각을 돌려줍니다. `registrations[].canceledAt`과 같은 칸(`canceled_at`)입니다. **등록 후 취소된 키도 채웁니다.** 워커는 이것 하나로 "취소된 키"를 압니다.
3. 이 키로 만들어진 등록을 배열로 돌려줍니다.
4. 재생 대상으로 저장된 결과를 `storedOutcome`으로 알립니다. `SUCCESS` 또는 `null`입니다. **등록 후 취소된 키는 `null`**입니다. 다시 등록하면 201 재생이 아니라 409 `KEY_CANCELED`이기 때문입니다.
5. 등록과 취소 표식이 모두 없으면 404입니다.

| 키의 상태 | `cancelMarkerAt` | `registrations` | `storedOutcome` |
| --- | --- | --- | --- |
| 등록됨 | `null` | 1개 (`ACTIVE`) | `SUCCESS` |
| 등록 후 취소 | 취소 시각 | 1개 (`CANCELED`) | `null` |
| 취소 표식만 | 취소 시각 | 0개 | `null` |
| 기록 없음 | 404 | | |

> **1번이 잠금 읽기인 이유.** 일반 `SELECT`는 커밋 중인 등록을 보지도 기다리지도 않아, 404를 받은 워커가 재등록하면 **중복 등록**이 됩니다. 반대로 지연 구간(잠금 전)의 등록은 이 조회도 보지 못해 404로 보입니다. 지연 3,000ms 등록을 보내고 0.3초 뒤에 조회하면 404이고, 4초 뒤에는 ACTIVE입니다.

### Response

**200 OK**

```json
{
  "externalKey": "9f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f",
  "cancelMarkerAt": null,
  "registrations": [
    {
      "externalNumber": "R-20260916-0048213579",
      "status": "ACTIVE",
      "confirmedAt": "2026-09-16T10:00:03.412Z",
      "canceledAt": null
    }
  ],
  "storedOutcome": "SUCCESS"
}
```

**주요 오류**

| 응답 | errorCode | 설명 |
| --- | --- | --- |
| 400 | `INVALID_REQUEST` | 키가 비었거나 100자를 넘음 |
| 404 | `NOT_FOUND` | 키에 대한 기록이 없습니다. 등록 · 취소 표식 어느 것도 없음 |

### 본 서비스의 판단

| 응답 | 워커가 하는 일 |
| --- | --- |
| 404 | 지금은 등록이 없습니다 → **같은 키로** 다시 등록합니다. 지연 중인 등록이 있어도 같은 키라 한 건만 남습니다(먼저 커밋된 것을 재생) |
| `registrations`에 ACTIVE 있음 | 이미 됐습니다 → 그 번호로 확정 반영합니다. **재등록 금지** |
| `cancelMarkerAt` 있음 | 취소된 키입니다 → 확정하지 않고 정리합니다 |

**404를 보고 포기하지 않습니다.** 재시도를 다 써도 등록 작업은 DEAD_LETTER로 남기고 **Mock 취소를 보내지 않습니다.** 관리자가 같은 키로 재처리해 푸는데, 취소 표식이 있으면 재처리가 409 `KEY_CANCELED`로 막히기 때문입니다. 그사이 늦게 커밋된 등록이 있어도 재처리가 같은 키로 그 등록을 재생해 같은 번호로 맞춰집니다.

**같은 키로 `POST /external/cancellations`를 보내는 것은 예약을 취소로 끝낼 때뿐입니다**(사용자 · 관리자 취소, 결제 기한 만료). 취소는 항상 200이고, 표식 뒤에 늦게 도착한 등록은 409 `KEY_CANCELED`로 거절되어 외부에만 남는 등록(유령 등록)이 생기지 않습니다.

이 API가 없으면 응답이 유실됐을 때 **중복 등록 아니면 유실** 둘 가운데 하나가 됩니다.

---

## 2-5. 예약 취소: POST /external/cancellations

### 요구사항

- 외부 키 또는 외부 예약번호로 활성 등록을 비활성화합니다(기능명세).
- 업무상 거절이 없습니다(과제: "잘못 등록된 예약을 되돌리는 용도, 항상 성공 가정"). **키로 취소하면 미등록 · 이미 취소된 대상도 200입니다.**
- 키 취소는 등록이 없어도 취소 표식을 영속 저장합니다.
- 표식이 있는 키에 늦게 도착한 등록은 `KEY_CANCELED`로 거절됩니다.
- 반복 호출의 업무 효과는 한 번입니다.
- 지연 · 실패 설정을 적용하지 않습니다.

### Request

**Headers**

```text
Content-Type: application/json
Accept: application/json
```

**Body**: `externalKey`와 `reservationNo` 가운데 하나 이상이 필수입니다. 본 서비스의 `CancelRequestPayload` 그대로입니다.

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `externalKey` | string | 조건부 | 우리 `preorder_token`. 영문 · 숫자 · `. _ -` 1 ~ 100자 |
| `reservationNo` | string | 조건부 | Mock이 발급한 예약번호(등록 응답의 `externalNumber`). 영문 · 숫자 · `. _ -` 1 ~ 100자. 등록이 확인되지 않았으면 `null` |
| `reason` | string | 선택 | `USER_CANCEL` · `ADMIN_CANCEL` · `DEADLINE_EXCEEDED` · `GHOST_COMPENSATION`(정합성 검사의 키로 취소) 등. **저장하지 않습니다** (ERD에 칸 없음) |

```json
{
  "externalKey": "9f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f",
  "reservationNo": null,
  "reason": "GHOST_COMPENSATION"
}
```

### 시스템 처리

1. 같은 키 행을 잠그고 등록과 취소를 직렬화합니다.
2. 활성 등록이 있으면 `CANCELED`로 바꾸고 취소 시각을 남깁니다.
3. 이미 취소된 등록이면 아무것도 바꾸지 않습니다.
4. **등록 기록이 없어도 취소 표식 행을 만듭니다.** 같은 새 키를 등록 요청이 먼저 INSERT했으면 1062를 받으므로, 다시 잠금 읽기로 조회해 2단계부터 합니다.
5. 지연 구간에서 기다리던 등록이 뒤늦게 진행돼도 표식 때문에 활성화되지 못합니다.
6. `reservationNo`만 받았으면 그 번호의 등록을 찾아 그 키로 1 ~ 3단계를 합니다. **그 번호의 등록이 없으면 404입니다.** 키가 없어 표식을 남길 수 없고, 번호는 Mock이 등록할 때만 발급하므로 그 번호로 늦게 오는 등록도 없기 때문입니다.
7. 둘 다 받았으면 **같은 등록을 가리켜야 합니다.** 키의 등록 번호가 다르거나 그 번호가 다른 키의 등록이면 400이고 아무것도 바꾸지 않습니다. 키만 보고 취소하면 워커는 그 번호를 취소했다고 믿는데 다른 등록이 꺼지기 때문입니다. 키에 번호가 없고 그 번호의 등록도 없으면 키로 처리합니다.
8. 이번 호출로 실제 비활성화한 등록이 있었는지를 `hadActiveRegistration`으로 알립니다.
9. 취소된 행을 다시 활성화하지 않습니다.

### Response

**200 OK**: 활성 등록을 비활성화함

```json
{
  "externalKey": "9f1c2d3e-4a5b-6c7d-8e9f-0a1b2c3d4e5f",
  "externalNumbers": ["R-20260916-0048213579"],
  "hadActiveRegistration": true,
  "cancelMarkerAt": "2026-09-16T10:10:00.000Z",
  "canceledAt": "2026-09-16T10:10:00.000Z"
}
```

**200 OK**: 미등록 키, 표식만 남김

```json
{
  "externalKey": "1d6e82a4-1260-06c4-8e9f-0a1b2c3d4e5f",
  "externalNumbers": [],
  "hadActiveRegistration": false,
  "cancelMarkerAt": "2026-09-16T10:10:00.000Z",
  "canceledAt": "2026-09-16T10:10:00.000Z"
}
```

`cancelMarkerAt`과 `canceledAt`은 ERD의 같은 칸 `canceled_at`이라 항상 같은 값입니다. `externalNumbers`는 0 ~ 1개입니다(키가 PK).

**주요 오류**

| 응답 | errorCode | 설명 |
| --- | --- | --- |
| 400 | `INVALID_REQUEST` | `externalKey`와 `reservationNo`가 둘 다 없음 |
| 400 | `INVALID_REQUEST` | 키 · 번호가 비었거나 100자를 넘음 |
| 400 | `INVALID_REQUEST` | 키와 번호가 서로 다른 등록을 가리킴 |
| 404 | `NOT_FOUND` | 번호만 받았는데 그 번호의 등록이 없음 |

### 확인 시나리오

세 순서 모두 최종 활성 등록이 0건이어야 합니다.

| 시나리오 | 기대 결과 |
| --- | --- |
| 등록 성공 → 취소 | `hadActiveRegistration: true` · `status: CANCELED` |
| **지연 중 등록 → 취소 → 지연 종료** | **취소가 즉시 200. 뒤늦게 진행된 등록이 `KEY_CANCELED`** |
| 취소(미등록 키) → 지연 등록 도착 | 409 `KEY_CANCELED`. 등록 생성 안 됨 |
| 같은 대상 취소 2회 | 둘 다 200. 2회차 `hadActiveRegistration: false`. 취소 시각 그대로 |
| 같은 새 키로 등록 · 취소 동시 | 취소는 모두 200. 최종 활성 0. 끈 등록은 등록이 있었을 때만 1건 |

두 번째 시나리오는 `registerLatencyMs`를 크게 잡아 만듭니다. 경합 시나리오는 최소 100회 반복합니다.

---

[← 1. 공통 사항](API-1-공통-사항) · [API 명세](API-명세) · [3. 럭키드로우 →](API-3-럭키드로우)
