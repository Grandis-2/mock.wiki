> 저장소 [`docs/api.md`](https://github.com/Grandis-2/mock/blob/epic/NV-1/docs/api.md) 「3. 럭키드로우」의 사본입니다(커밋 `f2ef751` 기준). Mock API 계약의 정본은 저장소 파일입니다. 계약을 바꾸려면 저장소의 이 파일을 고치는 PR로 합니다.

**목차**

- [3-1. 응모: POST /external/draw-entries](#3-1-응모-post-externaldraw-entries)
- [3-2. 회차 조회: GET /external/draws/{drawId}](#3-2-회차-조회-get-externaldrawsdrawid)
- [3-3. 추첨: POST /external/draws/{drawId}/draw](#3-3-추첨-post-externaldrawsdrawiddraw)

본 서비스가 응모비 결제를 마친 응모를 한 건씩 받아 쌓고, 마감 뒤 요청을 받으면 그 가운데 당첨 인원만큼 무작위로 뽑습니다. 부르는 쪽은 본 서비스 worker(`draw-register` 큐)이고, 이 장은 본 서비스 계약 `contracts/draw-entry-sync.md`의 「Mock 담당과 정할 것」에 대한 답입니다.

```text
회원 응모비 결제 (order)
  └ DRAW_ENTRY_PAID ─▶ SQS ─▶ worker ─▶ POST /external/draw-entries      응모 한 건씩 · 몇 건일지 모름 · 같은 응모가 두 번 올 수 있음
마감 뒤 (order)
  └ DRAW_REQUESTED(paidEntries, winnerCount) ─▶ worker
        GET  /external/draws/{drawId}          받은 응모 수 확인: paidEntries 와 다르면 기다렸다 다시
        POST /external/draws/{drawId}/draw     winnerCount 명 추첨 → winnerEntryIds
  └ DRAW_RESULT_READY ◀─ worker                order 가 당첨자 0원 주문
```

| 항목 | 규칙 |
| --- | --- |
| 회차 | `drawId`는 본 서비스에서 관리자가 만든 **드로우 하나의 id**이고, 새 드로우는 늘 새 `drawId`입니다. **Mock은 회차를 미리 모릅니다.** 처음 보는 `drawId`로 응모가 오면 그 회차를 만듭니다. 회차 등록 API를 따로 두면 순서 보장이 없어 응모가 먼저 닿을 수 있기 때문입니다 |
| 마감 | Mock은 마감 시각을 모릅니다. **추첨 전까지 오는 응모는 모두 받습니다**(본 서비스 계약 「마감 뒤에도 온다」) |
| 식별자 | `entryId` · `drawId`는 등록 키와 같은 규칙입니다(영문 · 숫자 · `. _ -` 1 ~ 100자). 본 서비스는 UUID를 보냅니다. `customerId`는 소문자 표준 UUID만 받습니다 |
| 줄 세우기 | 응모와 추첨은 **회차 행을 잠가** 한 줄로 섭니다. 같은 추첨 요청은 최소 한 번 전달과 worker 재전송 때문에 정상 흐름에서도 겹쳐 오는데, 그래야 한 번만 뽑고 나머지에는 처음 결과를 줍니다. 추첨 중에 응모가 하나 더 와도 센 수와 뽑은 대상이 어긋나지 않습니다(추첨 전에 오면 대상에 들고, 뒤에 오면 409 `DRAW_CLOSED`) |
| 지연 · 실패 | 응모와 추첨에 등록과 같은 설정을 씁니다(1-5). 실패는 커밋 전이라 저장 · 추첨하지 않습니다. 회차 조회에는 넣지 않습니다. 키별 결함(응답 유실 · 느린 성공)은 걸지 않습니다 |
| 결과 불명 | 5xx나 타임아웃이면 **조회 없이 같은 요청을 다시 보냅니다.** 응모(같은 `entryId`)와 추첨(같은 회차 · 같은 본문)은 재생되므로 두 번 쌓이거나 두 번 뽑히지 않습니다. 응모는 추첨 뒤에 다시 보내도 재생입니다. 등록의 키 조회 같은 API는 두지 않습니다 |
| 저장 | `external_mock`의 `draws` · `draw_entries`([schema.sql](https://github.com/Grandis-2/mock/blob/epic/NV-1/docs/schema.sql), 운영은 `db/migrations`) |
| 초기화 | `POST /external/reset`이 두 표도 비웁니다 |

## 3-1. 응모: POST /external/draw-entries

### 요구사항

- 응모를 한 건씩 받아 쌓습니다. 몇 건일지는 모릅니다.
- 같은 응모가 다시 오면 새로 쌓지 않고 처음 결과를 줍니다(SQS 최소 한 번 전달 · worker 재시도).
- 같은 회차에 같은 회원은 하나입니다. 본 서비스가 보장하지만, 어기면 거절합니다.
- 추첨한 회차에는 새 응모를 받지 않습니다.

### Request

**Headers**

```text
Idempotency-Key: 0199a3f2-8a10-7b21-9c32-4d5e6f708192
Content-Type: application/json
Accept: application/json
```

**Body**: 본 서비스 봉투의 값을 그대로 옮깁니다.

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `entryId` | string | 필수 | 응모 id(봉투 `aggregateId`). **`Idempotency-Key`와 같아야 합니다**(다르면 400) |
| `drawId` | string | 필수 | 회차 id(`payload.drawId`) |
| `customerId` | string | 필수 | 회원 id(`payload.customerId`). 소문자 표준 UUID |

```json
{
  "entryId": "0199a3f2-8a10-7b21-9c32-4d5e6f708192",
  "drawId": "0199a3f1-0000-7000-8000-000000000001",
  "customerId": "0199a3f0-0000-7000-8000-000000000002"
}
```

### 시스템 처리

1. 지연 → 실패 판정(걸리면 500, 저장 없음). 트랜잭션 밖입니다.
2. 회차 행을 잠급니다. **없으면 만듭니다**(`OPEN`). 처음 보는 회차로 두 응모가 동시에 오면, 진 쪽은 1062를 받고 다시 잠금 읽기로 이어 갑니다.
3. 같은 `entryId`가 있으면 내용(`drawId` · `customerId`)을 비교합니다. 같으면 **재생**(추첨 뒤여도)하고, 다르면 422 `KEY_PAYLOAD_MISMATCH`입니다. 다른 회차로 왔으면 2단계에서 만든 회차도 롤백되어 남지 않습니다.
4. 회차가 이미 추첨됐으면 409 `DRAW_CLOSED`입니다.
5. 같은 회차에 같은 회원의 다른 응모가 있으면 409 `CUSTOMER_ALREADY_ENTERED`입니다.
6. 새 응모를 저장합니다.

**3이 4보다 먼저인 이유.** 추첨 뒤에 온 재전송은 이미 받은 응모를 다시 보낸 것이지 새 응모가 아닙니다. 409로 거절하면 worker는 들어간 응모를 안 들어간 것으로 믿습니다.

### Response

**201 Created**: 재생도 201이며, 헤더로 가릅니다.

```text
X-Idempotent-Replay: false
X-Mock-Config-Version: 3
```

```json
{
  "entryId": "0199a3f2-8a10-7b21-9c32-4d5e6f708192",
  "drawId": "0199a3f1-0000-7000-8000-000000000001",
  "customerId": "0199a3f0-0000-7000-8000-000000000002",
  "receivedAt": "2026-10-14T03:00:00.123Z"
}
```

재생은 처음 응답과 같은 본문에 `X-Idempotent-Replay: true`이고, 응모 수는 늘지 않습니다. 당첨 여부는 싣지 않습니다(회차 조회 · 추첨 응답에 있습니다).

**주요 오류**

| 응답 | errorCode | 설명 | worker |
| --- | --- | --- | --- |
| 400 | `INVALID_REQUEST` | 형식 · 필드 · 헤더 오류, 본문 `entryId` ≠ `Idempotency-Key` | DLQ (다시 보내도 같음) |
| 409 | `DRAW_CLOSED` | 추첨한 회차에 새 응모. `replayable: true` | DLQ. order의 「드로우 추첨 뒤 결제 완료」 ERROR와 함께 사람이 정리 |
| 409 | `CUSTOMER_ALREADY_ENTERED` | 같은 회차에 같은 회원의 다른 응모. `replayable: true` | DLQ (본 서비스 버그) |
| 422 | `KEY_PAYLOAD_MISMATCH` | 같은 응모 id로 다른 회차 · 회원. 메시지에 다른 칸 이름 | DLQ (본 서비스 버그) |
| 500 | `UPSTREAM_UNAVAILABLE` | 주입 실패. 저장 없음 | 재시도 |
| 500 본문 없음 · HTML 502 ~ 504 | 없음 | `failureMode=MIXED`일 때 | 재시도 |

### 확인 시나리오

| 시나리오 | 기대 결과 |
| --- | --- |
| 처음 보는 회차로 응모 | 201, 회차 `OPEN` 생성 |
| 같은 응모 2회 | 2회차 201 재생, 본문 같음, 응모 수 그대로 |
| 같은 회차에 같은 회원 · 다른 응모 | 409 `CUSTOMER_ALREADY_ENTERED`, 저장 없음 |
| 추첨 뒤 새 응모 / 이미 받은 응모 재전송 | 409 `DRAW_CLOSED` / 201 재생 |
| 처음 보는 회차에 다른 회원 10명 동시 | 회차 1개, 응모 10건 모두 새로 (MySQL 100회) |
| 같은 응모 10건 동시 | 새 응모 1건 + 재생 9건 (MySQL 100회) |
| 같은 회원의 다른 응모 10건 동시 | 1건만 받고 9건 409 (MySQL 100회) |

## 3-2. 회차 조회: GET /external/draws/{drawId}

### 요구사항

- worker가 추첨 전에 **Mock이 받은 응모 수**를 결제 완료 수(`paidEntries`)와 대조할 때 부릅니다.
- 추첨 결과도 줍니다(추첨 응답과 같은 모양).
- 지연 · 실패를 넣지 않습니다.

### Request

**Headers**

```text
Accept: application/json
```

| 경로 변수 | 설명 |
| --- | --- |
| `drawId` | 회차 id. 영문 · 숫자 · `. _ -` 1 ~ 100자. 아니면 400입니다(404가 아닙니다. "아직 응모가 없다"와 섞이지 않게 하기 위해서입니다) |

### 시스템 처리

1. 회차, 받은 응모 수, 당첨 응모를 **REPEATABLE READ** 한 트랜잭션으로 읽습니다. 문장마다 그때의 커밋을 보면, 그사이에 추첨이 커밋될 때 "`OPEN`인데 당첨이 있는" 응답이 나가기 때문입니다. 잠그지 않으므로 응모와 추첨을 막지 않습니다.
2. 진행 중(커밋 전)인 응모는 세지 않습니다. worker는 수가 다르면 기다렸다가 다시 대조합니다(본 서비스 계약).

### Response

**200 OK**: 응모 받는 중

```json
{
  "drawId": "0199a3f1-0000-7000-8000-000000000001",
  "status": "OPEN",
  "entryCount": 1523,
  "winnerCount": null,
  "winnerEntryIds": [],
  "drawnAt": null
}
```

| 필드 | 설명 |
| --- | --- |
| `status` | `OPEN`(응모 받는 중) / `DRAWN`(추첨 끝, 이후 새 응모는 409) |
| `entryCount` | 이 회차로 받은 응모 수. 추첨 뒤에는 늘지 않습니다 |
| `winnerCount` · `drawnAt` | `DRAWN`일 때만 값이 있고, 그 전에는 생략하지 않고 `null`입니다 |
| `winnerEntryIds` | 당첨 응모 id, 뽑힌 순서. `OPEN`이면 **빈 배열**입니다(`null`이 아닙니다) |

**주요 오류**

| 응답 | errorCode | 설명 |
| --- | --- | --- |
| 404 | `NOT_FOUND` | **이 회차로 받은 응모가 아직 없습니다.** 응모 수 0으로 읽으면 됩니다 |
| 400 | `INVALID_REQUEST` | `drawId` 형식 오류 |

## 3-3. 추첨: POST /external/draws/{drawId}/draw

### 요구사항

- 받은 응모 가운데 `winnerCount`명을 **겹치지 않게, 모두 같은 확률로** 뽑습니다. 1명도 되고 여러 명도 됩니다.
- 회차마다 한 번입니다. 같은 요청이 다시 오면 다시 뽑지 않고 처음 결과를 줍니다(회차 id가 멱등 키이며, `Idempotency-Key` 헤더를 받지 않습니다).

### Request

**Headers**

```text
Content-Type: application/json
Accept: application/json
```

**Body**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `winnerCount` | integer | 필수 | 당첨 인원(`DRAW_REQUESTED.payload.winnerCount`). 1 이상이고, 받은 응모 수보다 작아야 합니다 |
| `expectedEntryCount` | integer | 선택 | 기대 응모 수(`payload.paidEntries`). 1 이상. **없으면 수를 확인하지 않습니다** |

```json
{
  "winnerCount": 10,
  "expectedEntryCount": 1523
}
```

**`expectedEntryCount`를 두는 이유.** 본 서비스 계약은 "조회로 수를 대조한 뒤 추첨"이라, 두 호출 사이에 응모가 하나 더 닿으면 대조는 맞았는데 추첨 대상이 달라집니다. 추첨 요청에 기대 수를 실으면 Mock이 회차를 잠근 채 세고 뽑으므로 그 틈이 없습니다.

**worker는 이 칸을 보내고**, 409 `ENTRY_COUNT_MISMATCH`를 다른 4xx와 달리 **"늦춰 다시"**로 읽습니다. 보내지 않으면 Mock은 수를 확인하지 않고 원래 흐름(조회 → 추첨)대로 동작합니다.

### 시스템 처리

1. 지연 → 실패 판정(걸리면 500, 추첨하지 않음). 트랜잭션 밖입니다.
2. 회차 행을 잠급니다. **없으면** 기대 수를 보냈을 때 409 `ENTRY_COUNT_MISMATCH`(받은 수 0), 보내지 않았을 때 404 `NOT_FOUND`입니다. 회차를 만들지 않습니다. 회차는 응모가 만듭니다.
3. 이미 추첨했으면 요청(`winnerCount` · `expectedEntryCount`)을 저장된 값과 비교합니다. 같으면 **저장된 결과를 재생**(200, `X-Idempotent-Replay: true`)하고, 다르면 422 `KEY_PAYLOAD_MISMATCH`입니다.
4. `expectedEntryCount`가 있고 받은 응모 수와 다르면 409 `ENTRY_COUNT_MISMATCH`입니다. 아무것도 바꾸지 않고, 메시지에 받은 수를 담습니다.
5. `winnerCount` ≥ 받은 응모 수면 422 `INVALID_WINNER_COUNT`입니다(본 서비스는 전원 당첨이면 부르지 않습니다).
6. 응모 가운데 `winnerCount`개를 뽑습니다. `SecureRandom`으로 부분 Fisher–Yates 셔플을 합니다(남은 후보 가운데 하나를 고르게 골라 앞으로 빼기를 당첨 인원만큼). 당첨 응모에 뽑힌 순서(1부터)를 적고, 회차를 `DRAWN`으로 바꿉니다.

### Response

**200 OK**: 재생도 200이며, 헤더로 가릅니다(`X-Idempotent-Replay` · `X-Mock-Config-Version`).

```json
{
  "drawId": "0199a3f1-0000-7000-8000-000000000001",
  "status": "DRAWN",
  "entryCount": 1523,
  "winnerCount": 10,
  "winnerEntryIds": ["0199a3f2-…", "0199a3f2-…"],
  "drawnAt": "2026-10-14T04:00:00.000Z"
}
```

회차 조회와 같은 모양입니다. `winnerEntryIds`는 정확히 `winnerCount`개이고, 겹치지 않으며, 그 회차가 받은 응모 가운데서 나옵니다(본 서비스 계약 `DRAW_RESULT_READY` 조건). 순서는 뽑힌 순서이며 뜻은 없습니다. worker는 이 목록을 그대로 order에 넘깁니다.

**주요 오류**

| 응답 | errorCode | 설명 | worker |
| --- | --- | --- | --- |
| 409 | `ENTRY_COUNT_MISMATCH` | 받은 수 ≠ 기대 수(처음 보는 회차는 받은 수 0). 아무것도 바꾸지 않음 | **늦춰 다시**(가시성 지연). 본 서비스 계약의 "다르면 기다렸다 다시 대조" |
| 404 | `NOT_FOUND` | 기대 수 없이, 받은 응모가 없는 회차 | 늦춰 다시 (응모가 아직 안 닿음) |
| 422 | `KEY_PAYLOAD_MISMATCH` | 추첨한 회차에 다른 당첨 인원 · 기대 수. 메시지에 다른 칸 이름 | DLQ (본 서비스 버그) |
| 422 | `INVALID_WINNER_COUNT` | 당첨 인원 ≥ 받은 응모 수 | DLQ (본 서비스 버그) |
| 400 | `INVALID_REQUEST` | 형식 오류, `winnerCount` 없음 · 1 미만, `expectedEntryCount` 1 미만, 모르는 필드 | DLQ |
| 500 | `UPSTREAM_UNAVAILABLE` | 주입 실패. 추첨하지 않음 | 재시도 |

### 확인 시나리오

| 시나리오 | 기대 결과 |
| --- | --- |
| 응모 5건 · 2명 추첨 | 200 `DRAWN`, 겹치지 않는 2명, 회차 조회와 같은 응답 |
| 같은 추첨 2회 | 2회차 200 재생, 같은 결과 |
| 기대 수 4 · 받은 수 3 → 응모 1건 더 → 다시 | 409 `ENTRY_COUNT_MISMATCH`("받은 수=3") → 200 |
| 같은 추첨 10건 동시 | 추첨 1번 + 재생 9번, 10건 모두 같은 당첨 (MySQL 100회) |
| 추첨 1건과 새 응모 5건 동시 | 추첨이 센 수 = 실제로 들어간 응모 수, 늦은 응모는 409 (MySQL 100회) |
| 5명 가운데 1명 × 5만 번 | 각자 1만 ± 500번, 모두 같은 확률 |

---

[← 2. 예약](API-2-예약) · [API 명세](API-명세) · [4. 설정 →](API-4-설정)
