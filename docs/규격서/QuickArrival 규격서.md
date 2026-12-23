# QuickArrival API·DB 규격서

> 버전 1.6 · 2026-12-23 · 소스와 격리 환경의 실제 응답을 기준으로 작성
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
| POST | `/api/track` | `trackingNo`(12자리), `phone`(뒤 4자리) | `trackingNo`, `status`, `receiverName`(가림), `sender`, `items`, `events[{status, reason, method, at}]` |

`/api/track`은 qa-web에서만 쓸 수 있다. 운송장이 없을 때와 전화번호가 틀렸을 때 응답이 같다(404). 실패는 15분 동안 주소마다 30번, 운송장마다 10번으로 제한한다.

## 3. 직원 API

로그인 쿠키 `QASESSION`(HttpOnly, Secure, SameSite=Strict)을 쓴다. 4시간 쓰지 않으면 끝난다. 화면은 `sessionSeconds`로 조작이 없는 시간을 재어 2분 전에 알리고, 시간이 되면 `auth/logout`을 부르고 로그인 화면으로 바꾼다. 다른 탭도 함께 로그아웃하며, 같은 직원이 로그인하면 보던 메뉴로 돌아간다.

기사는 qa-web, 관리자는 qa-admin에서만 로그인한다. 다른 웹에서는 비밀번호가 맞아도 401이고 쿠키도 통하지 않는다. 권한이 "관리자"인 API를 qa-web에서 부르면 404다.

| 메서드 | 경로 | 권한 | 요청 | 응답 |
|---|---|---|---|---|
| POST | `/api/auth/login` | — | `login`, `password` | `id, login, name, phone, role, mustChange, sessionSeconds` |
| POST | `/api/auth/logout` | — | `{}` | `ok` |
| GET | `/api/auth/me` | 직원 | — | 로그인 응답과 같음 |
| POST | `/api/auth/password` | 직원 | `current`, `next`(10자 이상) | `ok`. 다른 기기는 로그아웃 |
| GET | `/api/staff` | 관리자 | — | 직원 배열. `open`은 진행 중인 배송 수 |
| POST | `/api/staff` | 관리자 | `login, name, role`(`admin`·`driver`)`, phone`(기사 필수) | 201 `id, login, tempPassword` |
| POST | `/api/staff/{id}` | 관리자 | `name, phone, active` | `ok`. 진행 중인 배송이 있는 기사는 멈출 수 없다(409) |
| POST | `/api/staff/{id}/reset` | 관리자 | `{}` | `tempPassword` |
| POST | `/api/deliveries/search` | 직원 | 관리자: `status, driver, q, page` | 관리자: `items, total, page, per, counts`. 기사: 내 배송 `items`, 오늘 건수 `today` |
| GET | `/api/deliveries/{id}` | 관리자 | — | 배송과 처리 내역 `events` |
| POST | `/api/deliveries` | 관리자 | `sender` + 받는 사람 정보 | 201 `id, trackingNo`. 바로 `accepted` 상태가 된다 |
| POST | `/api/deliveries/accept` | 관리자 | `ids`(1~100) | `ok, count`. 고객사 요청의 접수 확인. 하나라도 `received`가 아니면 모두 취소 |
| POST | `/api/deliveries/{id}/reject` | 관리자 | `reason, memo` | `id, status`. 고객사 요청 거절. `received`에서만 |
| POST | `/api/deliveries/assign` | 관리자 | `ids`(1~100), `driverId` | `ok, count`. 하나라도 안 되면 모두 취소 |
| POST | `/api/deliveries/{id}/status` | 담당 기사, 관리자 | `status`(`out`·`delivered`·`failed`), `reason`(실패), `method`(완료, 기사는 필수), `memo`, `photo`(올려 둔 사진을 쓰면 `true`) | `id, status` |
| POST | `/api/deliveries/start` | 기사 | `ids`(1~300) | `ok, count`. 하나라도 `assigned`가 아니면 모두 취소 |
| POST | `/api/deliveries/order` | 기사 | `ids`(도는 순서대로) | `ok`. 기사가 바뀌면 순서를 지운다 |
| POST | `/api/deliveries/{id}/photo` | 담당 기사 | 본문이 JPEG(`Content-Type: image/jpeg`), 1,000,000바이트·긴 변 2000px까지 | `ok`. `out`에서만. 다시 올리면 앞의 것을 바꾼다 |
| GET | `/api/driver/summary` | 기사 | — | `days[{date, delivered, failed}]` 오늘부터 거꾸로 7일 |
| GET | `/api/photos/{id}` | 관리자 | — | `image/jpeg` |
| POST | `/api/deliveries/{id}/cancel` | 관리자 | `memo` | `id, status` |

- **받는 사람 정보**: `receiverName`(50자), `receiverPhone`, `postcode`(5자리), `address`(5~255자), `address2`(100자), `note`(100자), `items`(200자)
- **실패 사유**: `absent` 부재, `address` 주소 확인, `refused` 거절, `damaged` 파손, `other` 기타(메모 필수)
- **전달 방법**: `direct` 직접 전달, `door` 문 앞, `guard` 경비실, `box` 무인 택배함, `other` 기타(메모 필수). 고객 조회에 보인다. 신선마켓에는 보내지 않는다.
- **증빙 사진**: 서버가 위치·기기 정보를 지우고 저장하며 90일 뒤 지운다. 관리자 배송 상세의 `events[].photo`로 번호를 받는다.
- **거절 사유**: `area` 배송 불가 지역, `address` 주소 확인, `item` 취급할 수 없는 상품, `busy` 물량 초과, `other` 기타(메모 필수). 고객사에는 사유 코드만 보내고 메모는 보내지 않는다.
- 기사에게 끝난 배송은 하루 동안 가린 이름과 결과만 보낸다.
- 검색어에 이름과 전화번호가 들어가므로 검색은 접속 기록에 남지 않게 POST로 받는다.
- 로그인 실패는 15분 동안 계정+주소 5번, 계정 20번, 주소 50번으로 제한한다. 계정별 횟수는 웹마다 따로 센다.

**상태**: `received`(확인 대기) → `accepted`(접수 완료) → `assigned` → `out` → `delivered` 또는 `failed`. `failed`는 다시 배정할 수 있다. `received`에서 거절하면 `rejected`로 끝난다. 접수를 확인하지 않은 배송은 배정할 수 없다. 취소(`cancelled`)는 관리자가 `accepted`·`assigned`·`failed`에서, 고객사가 `received`·`accepted`·`assigned`에서 할 수 있다.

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

MySQL 5.7의 `qa_db`에 테이블 6개가 있다. 모두 InnoDB이고 시각은 UTC다. 글자는 utf8mb4이며 아이디·운송장·고객사 코드·주문 번호는 ascii다. 2026-12-23 운영 DB의 실제 구조를 읽어 작성했다.

### 5.1 `staff` — 직원

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int(11)` | 불가 | 자동 증가 | 번호 |
| `login` | `varchar(30)` | 불가 | — | 아이디. 유일 |
| `name` | `varchar(50)` | 불가 | — | 이름 |
| `phone` | `varchar(11)` | 불가 | 빈 문자열 | 연락처. 기사는 필수 |
| `role` | `enum('admin','driver')` | 불가 | — | 관리자, 기사 |
| `password_hash` | `varchar(255)` | 불가 | — | bcrypt |
| `must_change` | `tinyint(4)` | 불가 | `1` | 1이면 임시 비밀번호. 바꾸기 전에는 다른 API를 쓸 수 없다 |
| `session_ver` | `int(11)` | 불가 | `1` | 올리면 모든 로그인이 끝난다 |
| `active` | `tinyint(4)` | 불가 | `1` | 0이면 사용 중지 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 만든 시각 |

인덱스: UNIQUE `uq_staff_login`(login)

### 5.2 `deliveries` — 배송

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int(11)` | 불가 | 자동 증가 | 번호 |
| `tracking_no` | `char(12)` | 불가 | — | 운송장. 유일한 무작위 12자리 |
| `client` | `varchar(20)` | 불가 | — | 고객사 코드. 직접 등록은 `manual` |
| `order_no` | `varchar(40)` | 허용 | — | 고객사의 주문 번호. 직접 등록이면 비어 있다 |
| `sender` | `varchar(50)` | 불가 | — | 보내는 곳 |
| `receiver_name` | `varchar(50)` | 불가 | — | 받는 분 |
| `receiver_phone` | `varchar(11)` | 불가 | — | 연락처(숫자만) |
| `postcode` | `char(5)` | 불가 | — | 우편번호 |
| `address` | `varchar(255)` | 불가 | — | 주소 |
| `address2` | `varchar(100)` | 불가 | 빈 문자열 | 상세주소 |
| `note` | `varchar(100)` | 불가 | 빈 문자열 | 배송 요청사항 |
| `items` | `varchar(200)` | 불가 | — | 상품 요약 |
| `status` | `enum('received','assigned','out','delivered','failed','cancelled','accepted','rejected')` | 불가 | `received` | 상태(3장) |
| `driver_id` | `int(11)` | 허용 | — | 담당 기사 → `staff.id` |
| `route_no` | `smallint(6)` | 허용 | — | 기사가 정한 순서 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 접수 시각 |
| `updated_at` | `datetime` | 불가 | 현재 시각 | 마지막 처리 시각 |

인덱스: UNIQUE `uq_dl_tracking`(tracking_no), UNIQUE `uq_dl_order`(client, order_no), `ix_dl_status`(status, id), `ix_dl_driver`(driver_id, status)

### 5.3 `delivery_events` — 처리 내역

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int(11)` | 불가 | 자동 증가 | 번호 |
| `delivery_id` | `int(11)` | 불가 | — | 배송 → `deliveries.id` |
| `status` | `enum('received','assigned','out','delivered','failed','cancelled','accepted','rejected')` | 불가 | — | 바뀐 상태 |
| `reason` | `enum('absent','address','refused','damaged','other','area','item','busy')` | 허용 | — | 실패나 거절의 사유(3장) |
| `method` | `enum('direct','door','guard','box','other')` | 허용 | — | 전달 방법(3장) |
| `memo` | `varchar(200)` | 불가 | 빈 문자열 | 직원만 보는 메모 |
| `actor_id` | `int(11)` | 허용 | — | 처리한 직원 → `staff.id`. 고객사가 처리했으면 NULL |
| `created_at` | `datetime` | 불가 | 현재 시각 | 처리 시각 |

인덱스: `ix_ev_delivery`(delivery_id, id), `fk_ev_actor`(actor_id)

### 5.4 `delivery_photos` — 증빙 사진

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int(11)` | 불가 | 자동 증가 | 번호 |
| `delivery_id` | `int(11)` | 불가 | — | 배송 → `deliveries.id` |
| `event_id` | `int(11)` | 허용 | — | 처리 내역 → `delivery_events.id`. 확정하기 전이면 NULL |
| `data` | `mediumblob` | 불가 | — | JPEG |
| `created_at` | `datetime` | 불가 | 현재 시각 | 올린 시각. 90일 뒤 지운다 |

인덱스: UNIQUE `uq_ph_event`(event_id), `fk_ph_delivery`(delivery_id), `ix_ph_created`(created_at)

### 5.5 `attempts` — 로그인·조회 실패

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int(11)` | 불가 | 자동 증가 | 번호 |
| `k` | `char(64)` | 불가 | — | 계정·주소·운송장의 SHA-256 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 실패 시각. 하루 뒤 지운다 |

인덱스: `ix_at_key`(k, created_at), `ix_at_created`(created_at)

### 5.6 `partner_nonces` — 쓴 난수

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `client` **PK** | `varchar(20)` | 불가 | — | 고객사 코드 |
| `nonce` **PK** | `varchar(64)` | 불가 | — | 요청마다 새로 만드는 값 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 받은 시각. 한 시간 뒤 지운다 |

인덱스: `ix_pn_created`(created_at)

잠금은 `staff` → `deliveries`(id 오름차순) 순서로 잡는다.

새 DB는 `app/quickarrival/db`의 `mysql.sh`(MySQL 설치), `setup.sh`(DB, 계정, 접속 범위), `schema.sql`(최신 구조) 순서로 만든다. 같은 폴더의 `2026-12-23-driver.sql`과 `2026-12-23-accept.sql`은 이미 운영 중이던 DB에만 적용한 변경이다.
