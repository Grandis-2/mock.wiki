> 저장소 [`docs/api.md`](https://github.com/Grandis-2/mock/blob/epic/NV-1/docs/api.md)의 사본입니다(커밋 `4f0074e` 기준). Mock API 계약의 정본은 저장소 파일입니다. 계약을 바꾸려면 저장소의 이 파일을 고치는 PR로 합니다.

| 문서 정보 | 내용 |
| --- | --- |
| 대상 | 외부 예약 시스템 Mock · 기능 F-S-05 · F-A-03 |
| 버전 / 작성일 | 5.19 / 2026-10-19 |
| 서버 | `http://localhost:8081` |
| 개수 | 12개 |
| 기준 | 요청 본문은 본 서비스의 `RegisterRequestPayload` · `CancelRequestPayload`, 원장과 응답은 ERD v14.1의 `external_mock` 영역입니다. `customer_id` · `product_id`만 UUID(`BINARY(16)`)입니다 |

> **이 문서가 Mock API 계약의 정본입니다.** 계약을 바꾸려면 이 파일을 고치는 PR로 하고, 구현과 다르면 둘 가운데 하나가 버그입니다.

**요청은 본 서비스 형식, 원장과 응답은 ERD 형식입니다.** 요청은 본 서비스가 보내는 이름 그대로 받아 원장 칸으로 바꿔 넣고(1-7 「내용 비교」), 응답은 원장 이름(`customerId` · `productId` · `sku` · `externalNumber`)으로 나갑니다.

## 목차

1. [공통 사항](API-1-공통-사항)
   - [실행 전제](API-1-공통-사항#1-1-실행-전제) · [서버 · 인증 · 응답 형식](API-1-공통-사항#1-2-서버--인증--응답-형식) · [오류 분류 계약](API-1-공통-사항#1-3-오류-분류-계약) · [요청 검증](API-1-공통-사항#1-4-요청-검증) · [지연 · 실패 적용 범위](API-1-공통-사항#1-5-지연--실패-적용-범위) · [멱등 키](API-1-공통-사항#1-6-멱등-키) · [내용 비교](API-1-공통-사항#1-7-내용-비교) · [등록 자원의 필드](API-1-공통-사항#1-8-등록-자원의-필드)
2. [예약](API-2-예약)
   - [예약 등록](API-2-예약#2-1-예약-등록-post-externalreservations) `POST /external/reservations`
   - [원장 목록 조회](API-2-예약#2-2-원장-목록-조회-get-externalreservations) `GET /external/reservations`
   - [번호로 단건 조회](API-2-예약#2-3-번호로-단건-조회-get-externalreservationsexternalnumber) `GET /external/reservations/{externalNumber}`
   - [키로 등록 상태 조회](API-2-예약#2-4-키로-등록-상태-조회-get-externalreservationsby-keyexternalkey) `GET /external/reservations/by-key/{externalKey}`
   - [예약 취소](API-2-예약#2-5-예약-취소-post-externalcancellations) `POST /external/cancellations`
3. [럭키드로우](API-3-럭키드로우)
   - [응모](API-3-럭키드로우#3-1-응모-post-externaldraw-entries) `POST /external/draw-entries`
   - [회차 조회](API-3-럭키드로우#3-2-회차-조회-get-externaldrawsdrawid) `GET /external/draws/{drawId}`
   - [추첨](API-3-럭키드로우#3-3-추첨-post-externaldrawsdrawiddraw) `POST /external/draws/{drawId}/draw`
4. [설정](API-4-설정)
   - [설정 조회](API-4-설정#4-1-설정-조회-get-externalconfig) `GET /external/config`
   - [설정 변경](API-4-설정#4-2-설정-변경-put-externalconfig) `PUT /external/config`
5. [결함 주입 · 운영](API-5-결함-주입-운영)
   - [결함 주입](API-5-결함-주입-운영#5-1-결함-주입-post-externalfaults) `POST /external/faults`
   - [기록 초기화](API-5-결함-주입-운영#5-2-기록-초기화-post-externalreset) `POST /external/reset`
