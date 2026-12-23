# QuickArrival API·DB 규격서

> 버전 1.2 · 2026-12-23 · 소스와 격리 환경의 실제 응답을 기준으로 작성
> 함께 볼 문서: [배송 업무 기능 계획](../superpowers/plans/2026-12-23-quickarrival-delivery.md), 신선마켓 [API](API%20규격서.md)·[DB](DB%20규격서.md) 규격서

## 1. 개요

| 항목 | 값 |
|---|---|
| 고객 화면 | `https://192.168.200.11/` (자체 서명 인증서. 80은 443으로 넘긴다) |
| 기사 화면 | `https://192.168.200.11/driver/` |
| 관리자 화면 | `https://192.168.230.11/` (사내망에서만 접속) |
| API | 고객·기사 `https://192.168.200.11/api/…`, 관리자 `https://192.168.230.11/api/…` → qa-api `192.168.210.11:8080` (PHP 7.4) |
| 연동 API | `https://192.168.210.11:8443/api/partner/…` (TLS 1.2, 자체 서명 인증서). 신선마켓 shopapi만 접속할 수 있고 다른 경로는 403. 웹 서버를 거치면 404 |
| DB | qa-db `192.168.220.11:3306`, MySQL 5.7, `qa_db` |
| 형식 | JSON(UTF-8). 본문은 `Content-Type: application/json`, 100KB까지 |
| 시각 | DB는 UTC, 응답은 한국 시간 `YYYY-MM-DD HH:MM` |
| 오류 | `{"error": "설명"}` |

| 코드 | 뜻 |
|---|---|
| 400 | 입력 오류 |
| 401 | 로그인 필요, 로그인 실패, 서명 오류 |
| 403 | 권한 없음, 임시 비밀번호를 아직 바꾸지 않음 |
| 404 / 405 | 없음(기사에게는 남의 배송도 404) / 메서드 오류 |
| 409 | 지금 상태에서 할 수 없음, 중복 |
| 413 / 429 | 본문이 너무 큼 / 시도 횟수 초과 |

## 2. 공개 API

| 메서드 | 경로 | 요청 | 응답 |
|---|---|---|---|
| GET | `/api/health` | — | `{"status":"ok","db":"up"}`, DB가 끊기면 503 `"db":"down"` |
| POST | `/api/track` | `trackingNo`(12자리), `phone`(뒤 4자리) | `trackingNo`, `status`, `receiverName`(가림), `sender`, `items`, `events[{status, reason, at}]` |

`/api/track`은 qa-web에서만 쓸 수 있다. 운송장이 없을 때와 전화번호가 틀렸을 때 응답이 같다(404). 실패는 15분 동안 주소마다 30번, 운송장마다 10번으로 제한한다.

## 3. 직원 API

로그인 쿠키 `QASESSION`(HttpOnly, Secure, SameSite=Strict)을 쓴다. 4시간 쓰지 않으면 끝난다.

기사는 qa-web, 관리자는 qa-admin에서만 로그인한다. 다른 웹에서는 비밀번호가 맞아도 401이고 쿠키도 통하지 않는다. 권한이 "관리자"인 API를 qa-web에서 부르면 404다.

| 메서드 | 경로 | 권한 | 요청 | 응답 |
|---|---|---|---|---|
| POST | `/api/auth/login` | — | `login`, `password` | `id, login, name, phone, role, mustChange` |
| POST | `/api/auth/logout` | — | `{}` | `ok` |
| GET | `/api/auth/me` | 직원 | — | 로그인 응답과 같음 |
| POST | `/api/auth/password` | 직원 | `current`, `next`(10자 이상) | `ok`. 다른 기기는 로그아웃 |
| GET | `/api/staff` | 관리자 | — | 직원 배열. `open`은 진행 중인 배송 수 |
| POST | `/api/staff` | 관리자 | `login, name, role`(`admin`·`driver`)`, phone`(기사 필수) | 201 `id, login, tempPassword` |
| POST | `/api/staff/{id}` | 관리자 | `name, phone, active` | `ok`. 진행 중인 배송이 있는 기사는 멈출 수 없다(409) |
| POST | `/api/staff/{id}/reset` | 관리자 | `{}` | `tempPassword` |
| POST | `/api/deliveries/search` | 직원 | 관리자: `status, driver, q, page` | 관리자: `items, total, page, per, counts`. 기사: 내 배송 `items` |
| GET | `/api/deliveries/{id}` | 관리자 | — | 배송과 처리 내역 `events` |
| POST | `/api/deliveries` | 관리자 | `sender` + 받는 사람 정보 | 201 `id, trackingNo` |
| POST | `/api/deliveries/assign` | 관리자 | `ids`(1~100), `driverId` | `ok, count`. 하나라도 안 되면 모두 취소 |
| POST | `/api/deliveries/{id}/status` | 담당 기사, 관리자 | `status`(`out`·`delivered`·`failed`), `reason`, `memo` | `id, status` |
| POST | `/api/deliveries/{id}/cancel` | 관리자 | `memo` | `id, status` |

- **받는 사람 정보**: `receiverName`(50자), `receiverPhone`, `postcode`(5자리), `address`(5~255자), `address2`(100자), `note`(100자), `items`(200자)
- **실패 사유**: `absent` 부재, `address` 주소 확인, `refused` 거절, `damaged` 파손, `other` 기타(메모 필수)
- 기사에게 끝난 배송은 하루 동안 가린 이름과 결과만 보낸다.
- 검색어에 이름과 전화번호가 들어가므로 검색은 접속 기록에 남지 않게 POST로 받는다.
- 로그인 실패는 15분 동안 계정+주소 5번, 계정 20번, 주소 50번으로 제한한다. 계정별 횟수는 웹마다 따로 센다.

**상태**: `received` → `assigned` → `out` → `delivered` 또는 `failed`. `failed`는 다시 배정할 수 있다. 취소(`cancelled`)는 관리자가 `received`·`assigned`·`failed`에서, 고객사가 `received`·`assigned`에서 할 수 있다.

## 4. 고객사 연동 API

| 헤더 | 값 |
|---|---|
| `X-QA-Client` | 고객사 코드 (`shinseon`) |
| `X-QA-Timestamp` | 유닉스 시각(초). 5분 넘게 다르면 거절 |
| `X-QA-Nonce` | 요청마다 새로 만드는 값. 영문·숫자·`_`·`-` 16~64자. 다시 쓰면 거절 |
| `X-QA-Signature` | HMAC-SHA256(16진수 소문자) |

서명할 문자열은 아래 다섯 줄을 줄바꿈(`\n`)으로 이은 것이다. 본문이 없으면 빈 문자열의 해시를 쓴다.

```text
POST
/api/partner/deliveries
1766450000
3f9c0a7be1d24c58a6b0e7f1
<본문의 SHA-256 16진수>
```

| 메서드 | 경로 | 요청 | 응답 |
|---|---|---|---|
| POST | `/api/partner/deliveries` | `orderNo`(영문·숫자·`_`·`-` 40자) + 받는 사람 정보 | 201 `orderNo, trackingNo, status`. 같은 내용을 다시 보내면 200과 기존 운송장, 내용이 다르면 409 |
| POST | `/api/partner/deliveries/{orderNo}/cancel` | `{}` | `orderNo, trackingNo, status`. 이미 취소했으면 그대로 200 |
| GET | `/api/partner/events?after={id}` | 마지막으로 받은 `id` | `[{id, orderNo, trackingNo, status, reason, at}]` 200건까지. 기사 이름과 메모는 보내지 않는다. 5초 지난 변경부터 나온다 |

키는 qa-api의 `/etc/quickarrival/partners.php`(root:apache 640)에만 있다. 신선마켓은 같은 키를 shopapi의 `/opt/tomcat/conf/quickarrival.properties`(root:tomcat 640)에 두고, 인증서는 `quickarrival.crt` 하나만 신뢰한다. 인증서는 2029-03-27에 만료된다. 새로 발급하면 shopapi의 파일도 함께 바꾼다.

## 5. DB

| 테이블 | 내용 | 주요 열과 제약 |
|---|---|---|
| `staff` | 직원 | `login` 유일, `role`(admin·driver), `password_hash`(bcrypt), `must_change`, `session_ver`(올리면 모든 로그인 종료), `active` |
| `deliveries` | 배송 | `tracking_no` 유일(무작위 12자리), (`client`, `order_no`) 유일, `status`, `driver_id` → staff. 직접 등록은 `client='manual'`, `order_no` 없음 |
| `delivery_events` | 처리 내역 | `delivery_id` → deliveries, `status`, `reason`, `memo`, `actor_id` → staff(고객사 처리면 NULL) |
| `attempts` | 로그인·조회 실패 | `k`(SHA-256). 하루 뒤 삭제 |
| `partner_nonces` | 쓴 난수 | (`client`, `nonce`) 기본 키. 한 시간 뒤 삭제 |

모두 InnoDB, utf8mb4. 잠금은 `staff` → `deliveries`(id 오름차순) 순서로 잡는다.
