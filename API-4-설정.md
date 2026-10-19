> 저장소 [`docs/api.md`](https://github.com/Grandis-2/mock/blob/epic/NV-1/docs/api.md) 「4. 설정」의 사본입니다(커밋 `f2ef751` 기준). Mock API 계약의 정본은 저장소 파일입니다. 계약을 바꾸려면 저장소의 이 파일을 고치는 PR로 합니다.

**목차**

- [4-1. 설정 조회: GET /external/config](#4-1-설정-조회-get-externalconfig)
- [4-2. 설정 변경: PUT /external/config](#4-2-설정-변경-put-externalconfig)

## 4-1. 설정 조회: GET /external/config

### 요구사항

- 현재 적용 중인 지연 · 실패 설정을 조회합니다.
- 설정을 바꾼 뒤 현재 적용값을 다시 확인할 수 있어야 합니다(요구사항 4.4).

### Request

**Headers**

```text
Accept: application/json
```

**Body**: 없음

### 시스템 처리

1. 현재 설정을 그대로 돌려줍니다.
2. 설정 버전과 마지막 적용 시각을 함께 돌려줍니다.

### Response

**200 OK**

```json
{
  "registerLatencyMs": 500,
  "latencyJitter": 0.4,
  "latencyTailRate": 0.0,
  "latencyTailMinMs": 0,
  "latencyTailMaxMs": 0,
  "bodyLatencyMs": 500,
  "failureRate": 0.05,
  "failureMode": "HTTP_5XX",
  "mixedResponses": [],
  "configVersion": 4,
  "appliedAt": "2026-09-16T09:40:00.000Z",
  "timeoutHoldMs": 7000,
  "workerReadTimeoutMs": 3000
}
```

| 필드 | 설명 |
| --- | --- |
| `registerLatencyMs` | 지연의 **평균**. 꼬리를 걸어도 전체 평균은 이 값입니다 |
| `latencyJitter` | 지연을 흔드는 폭. 실제 대기는 `평균 × (1 ∓ 이 값)` 균등분포입니다. **조회만 되고 변경은 안 됩니다.** 설정 파일로 정합니다 |
| `latencyTailRate` · `latencyTailMinMs` · `latencyTailMaxMs` | 지연의 느린 꼬리. 요청마다 이 비율로 [최소, 최대] 균등에서 뽑습니다. 비율 0이면 꼬리 없음(구간도 0) |
| `bodyLatencyMs` | 꼬리에 걸리지 않은 요청의 평균. 전체 평균이 `registerLatencyMs`가 되도록 꼬리만큼 낮춘 값(반올림)이고, 지터는 여기에만 걸립니다. **조회만 됩니다** |
| `mixedResponses` | `failureMode=MIXED`에서 섞는 실패 응답 종류. MIXED가 아니면 빈 목록, MIXED인데 고르지 않았으면 다섯 전부 |
| `configVersion` · `appliedAt` | 설정을 바꿀 때마다 오르는 버전과 그 시각 |
| `timeoutHoldMs` · `workerReadTimeoutMs` | 유지 시간과 워커 읽기 타임아웃(4-2). **조회만 되고 변경은 안 됩니다.** 설정 파일로 정합니다. 부하 보고서가 어떤 조건의 Mock이었는지 남기는 데 씁니다 |

설정은 DB가 아니라 설정 파일 기본값 + 메모리라, 한 대(`memory`)면 재기동할 때 기본값으로 돌아갑니다. 등록 기록은 DB라 남습니다.

**여러 대(`mock.shared-state=redis`)면** 설정과 결함을 Redis에서 나누며, 계약에서 달라지는 점은 아래 셋입니다(원리는 [README](https://github.com/Grandis-2/mock/blob/epic/NV-1/README.md) 「설계와 기술 특이점」 4, 띄우는 법은 [운영 · 시연 가이드](운영-시연-가이드) 2-6).

- **재기동해도 기본값으로 돌아가지 않고 공유된 설정을 따릅니다.**
- 응답 헤더 `X-Mock-Config-Version`은 모든 서버에서 같은 설정이면 같은 버전입니다. 서버마다 다르면 아직 따라잡는 중입니다.
- 설정을 바꾼 뒤 부하를 걸 때는 1 ~ 2초 기다리고 시작합니다.

---

## 4-2. 설정 변경: PUT /external/config

### 요구사항

- 지연과 실패율을 재기동 없이 바꿉니다. 시연에서 쓰는 조작 패널입니다(과제 명세).
- 각 등록 시도는 시작 시점의 설정 버전을 고정합니다.
- 유효 범위를 벗어난 값은 거절합니다. **범위 검사는 API에서 합니다**(설정 테이블이 없으므로 DB 제약이 없습니다).
- 적용 실패를 저장 성공으로 표시하지 않습니다. 응답은 실제 적용값입니다(요구사항 4.4).

### Request

**Headers**

```text
Content-Type: application/json
Accept: application/json
```

**Body**

| 필드 | 타입 | 필수 | 제약 |
| --- | --- | --- | --- |
| `registerLatencyMs` | integer | 필수 | 지연의 **평균**. `default=500` · `min=0` · `max=60000` |
| `failureRate` | number | 필수 | `default=0.05` · `min=0` · `max=1` |
| `failureMode` | string | 선택 | `HTTP_5XX`(기본) / `TIMEOUT` / `MIXED` |
| `mixedResponses` | string[] | 선택 · **MIXED일 때만** | 섞을 종류. `HTTP_500` · `HTTP_500_NO_BODY` · `HTTP_502` · `HTTP_503` · `HTTP_504` 가운데서 고릅니다. 생략하면 다섯 전부 |
| `latencyTailRate` | number | 선택(꼬리 묶음) | 꼬리에 걸릴 확률. `min=0` · **1 미만** |
| `latencyTailMinMs` | integer | 선택(꼬리 묶음) | 꼬리 구간 하한. `min=0` · `max=60000` · 최대 이하 |
| `latencyTailMaxMs` | integer | 선택(꼬리 묶음) | 꼬리 구간 상한(포함). `min=0` · `max=60000` |

`latencyJitter` · `timeoutHoldMs`는 받지 않습니다(설정 파일로만, 보내면 400). 분포의 모양을 실행 중에 바꾸려면 아래 꼬리를 씁니다.

### 지연 꼬리 (선택)

대부분 빠르고 드물게 수 초 걸리는 외부 시스템, 특히 **워커 타임아웃 뒤에 늦게 커밋되는 등록**을 만듭니다. 지연 대기는 잠금 밖이라 기다리는 동안 키 조회는 404이고, 워커가 포기한 뒤에 커밋됩니다. 응답 유실 결함은 커밋한 뒤 끊어서 키 조회가 처음부터 ACTIVE이므로 이 경우가 아닙니다.

- 요청마다 `latencyTailRate` 확률로 [`latencyTailMinMs`, `latencyTailMaxMs`] 균등에서 뽑고, 나머지는 몸통에서 뽑습니다.
- **전체 평균은 `registerLatencyMs` 그대로입니다.** 몸통 평균을 `(평균 − 비율 × 꼬리 평균) ÷ (1 − 비율)`로 낮춥니다. 예를 들어 500 · 2%가 2 ~ 4초면 몸통 평균은 449ms(`bodyLatencyMs`)입니다. 지터는 몸통에만 걸립니다.
- 세 칸은 **함께 보내거나 함께 뺍니다.** 다 빼면 꼬리 없음이고(통째 교체라 앞 설정의 꼬리를 남기지 않습니다), 일부만 보내면 400입니다. 비율만 보내고 구간을 빠뜨린 실수가 조용히 "꼬리 없음"이 되지 않게 하기 위해서입니다.
- 비율이 0이면 꼬리 없음이고 아래 평균 검사를 건너뜁니다(지연 0 · 꼬리 0도 받습니다). 비율이 0보다 크면 `비율 × 꼬리 평균 < registerLatencyMs`여야 합니다. 그렇지 않으면 꼬리만으로 평균을 넘겨 맞출 수 없습니다.
- 실제로 뽑힌 대기는 등록 응답의 `X-Mock-Injected-Latency-Ms`로 나갑니다. 기동할 때는 늘 꼬리 없음입니다.

```json
{
  "registerLatencyMs": 500,
  "failureRate": 0.05,
  "latencyTailRate": 0.02,
  "latencyTailMinMs": 2000,
  "latencyTailMaxMs": 4000
}
```

```json
{
  "registerLatencyMs": 2000,
  "failureRate": 0.0,
  "failureMode": "HTTP_5XX"
}
```

### 실패 모드 3종

실패할지는 `failureRate`(확률)가 정하고, 걸린 뒤의 모양은 `failureMode`가 정합니다. 셋 다 커밋 전이라 저장되지 않습니다.

| 모드 | 실패에 걸리면 | 워커가 보는 것 |
| --- | --- | --- |
| `HTTP_5XX` (기본) | 즉시 500 + `UPSTREAM_UNAVAILABLE` | 일시 실패 |
| `TIMEOUT` | 응답하지 않은 채 연결을 **유지 시간** 동안 붙잡았다가 본문 없는 500으로 끝냅니다. 유지 시간이 워커 읽기 타임아웃보다 길어 워커에게는 타임아웃으로 보입니다 | 결과 불명 |
| `MIXED` | `mixedResponses` 가운데 하나를 같은 확률로 보냅니다(아래 표) | 종류에 따라 다름 |

**MIXED**는 워커의 5xx 처리와 로그를 종류별로 볼 때 씁니다. 실제 연동에서는 500 말고도 앞단 장비의 502 · 503 · 504가 오는데, 워커가 갈라야 하는 것은 상태 번호가 아니라 **`errorCode` 유무**입니다(1-3 오류 분류 계약).

| `mixedResponses` 값 | 응답 | 워커가 보는 것 |
| --- | --- | --- |
| `HTTP_500` | 500 + JSON `errorCode: UPSTREAM_UNAVAILABLE` (`HTTP_5XX`와 같음) | 일시 실패 |
| `HTTP_500_NO_BODY` | 본문 없는 500 | 결과 불명 |
| `HTTP_502` · `HTTP_503` · `HTTP_504` | 그 상태 + HTML 본문, `errorCode` 없음. `Accept`와 상관없이 HTML | 결과 불명 |

- 생략하면 다섯 전부, 하나만 주면 그 응답만 나옵니다. 그래서 시연에서 "지금 503을 보여 준다"가 됩니다.
- `TIMEOUT`은 섞지 않습니다. 연결을 붙잡아 무겁고, 따로 고를 수 있기 때문입니다.
- 429는 아직 없습니다. "5xx인데 저장된" 경우도 만들지 않습니다. 커밋 전에 보내므로 키 조회는 늘 404입니다.
- 주입한 실패에는 표식 헤더 `X-Mock-Injected-Failure`가 붙습니다(2-1 Response). 워커는 이 헤더로 분기하지 않습니다.

```json
{
  "registerLatencyMs": 500,
  "failureRate": 0.05,
  "failureMode": "MIXED",
  "mixedResponses": ["HTTP_502", "HTTP_503", "HTTP_504"]
}
```

### 유지 시간과 워커 타임아웃

유지 시간은 Mock 설정 `mock.timeout-hold-ms`(**기본 7000ms**)이고, 본 서비스 워커의 HTTP 읽기 타임아웃(`nova.worker.mock.read-timeout`, **기본 · 운영 3초**)보다 2초 이상 길어야 워커가 타임아웃을 겪습니다. 워커 타임아웃은 Mock 설정 `mock.worker-read-timeout-ms`(기본 3000ms)로 옮겨 적습니다.

| 유지 시간 | 결과 |
| --- | --- |
| `0 < 유지 < 워커 + 2000` | **Mock이 뜨지 않습니다.** 짧으면 워커가 타임아웃 대신 본문 없는 500을 받기 때문입니다(둘이 같으면 동시 200건 가운데 32%가 500) |
| `0` | 시험 전용입니다. 붙잡지 않고 바로 본문 없는 500으로 끝내므로 운영 · 시연에서 쓰지 않습니다 |
| 워커 타임아웃 + 2초 이상 | 워커가 타임아웃을 겪고, Mock도 곧 연결을 정리합니다 |
| 너무 김 | 부하 중 연결이 쌓입니다. 1,000 RPS · 실패율 1.0 · 유지 10초면 약 1만 개로 톰캣 기본 최대 연결(8,192)을 넘습니다 |

### 시스템 처리

1. 값의 범위, 꼬리 묶음 규칙(위 "지연 꼬리"), 섞기 규칙(위 "MIXED")을 검사하고 어긋나면 400입니다. 설정을 건드리지 않습니다.
2. 설정을 바꾸고 `configVersion`을 1 올립니다.
3. `appliedAt`을 기록합니다.
4. 진행 중인 등록 시도는 시작 시점 버전을 유지하고, 변경은 그 뒤의 시도부터 적용합니다.
5. 반영된 설정을 그대로 돌려줍니다.

### Response

**200 OK**: `GET /external/config`와 같은 형식입니다.

**주요 오류**

| 응답 | errorCode | 설명 |
| --- | --- | --- |
| 400 | `INVALID_REQUEST` | 범위 밖 값 · 꼬리 칸 일부만 · 꼬리 최소 > 최대 · 꼬리만으로 평균을 넘음 |
| 400 | `INVALID_REQUEST` | `mixedResponses`: MIXED가 아닌데 보냄(조용히 버리면 섞이고 있다고 믿게 됨) · 빈 목록 · 같은 값 두 번 · 모르는 값(`mixedResponses[1] 은(는) … 중 하나여야 합니다`) |

### 확인 시나리오

| 시나리오 | 기대 결과 |
| --- | --- |
| 등록 진행 중 설정 변경 | 진행 중 시도는 원래 버전 유지 |
| 음수 지연 · 0 ~ 1 밖 실패율 | 400 |
| 꼬리 칸 세 개를 다 줌 | 적용, `bodyLatencyMs`가 보정값 (2% · 2 ~ 4초면 449) |
| 꼬리 칸을 다 뺌 | 꼬리 없음, 앞 설정의 꼬리를 남기지 않음 |
| 꼬리 칸 일부만 · 비율 1 이상 · 최소 > 최대 · 비율 × 꼬리 평균 ≥ 평균 | 400, 설정 그대로 |
| 지연 0 · 꼬리 0 | 적용 (비율 0이면 몸통 평균 검사를 건너뜀) |
| `failureMode=MIXED` · 목록 생략 · 실패율 1.0 | 다섯 종류가 섞여 나옴. 설정 응답 `mixedResponses`에 다섯 |
| `mixedResponses: ["HTTP_503"]` | 실패는 전부 503 + HTML |
| `HTTP_5XX`에 `mixedResponses` · 빈 목록 · 중복 · `HTTP_429` | 400, 설정 그대로 |

**재기동 시험과 겹칠 때 주의합니다.** 한 대(memory)면 설정이 메모리라 재기동하면 기본값으로 돌아가므로, 시연 순서에 "재기동 후 설정 재입력"을 넣어 두는 것이 좋습니다. 여러 대(redis)면 재기동해도 공유된 설정이 남습니다.

---

[← 3. 럭키드로우](API-3-럭키드로우) · [API 명세](API-명세) · [5. 결함 주입 · 운영 →](API-5-결함-주입-운영)
