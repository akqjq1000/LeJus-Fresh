# 신선마켓 DB 규격서

> 버전 1.11 · 2026-12-23 · 운영 DB(`fresh_db`)의 실제 구조를 읽어 작성
> 함께 볼 문서: [API 규격서](API%20규격서.md)

## 1. 개요

| 항목 | 값 |
|---|---|
| 서버 | fresh-db `172.16.130.11:3306` |
| DBMS | MySQL 8.0.42 (InnoDB) |
| 데이터베이스 | `fresh_db` |
| 문자셋 | `utf8mb4`, 테이블 정렬 `utf8mb4_unicode_ci` |
| 접속 계정 | `fresh_admin` (`fresh_db` 전체 권한). 비밀번호는 문서에 적지 않는다 |
| 접속하는 서버 | fresh-shopapi(`172.16.120.13`), admin(`172.16.120.14`) |
| 테이블 | 36개. 트리거 2개(`admin_logs`), 저장 프로시저 없음 |

**공통 규칙**
- 금액은 모두 원 단위 `int`다.
- `DATETIME`은 UTC로 저장한다. 화면에 표시할 때 `CONVERT_TZ(컬럼,'+00:00','+09:00')`로 한국 시각으로 바꾼다.
- 새 테이블에는 `COLLATE utf8mb4_unicode_ci`를 명시한다. 운영 DB의 기본 정렬은 `utf8mb4_0900_ai_ci`라서 생략하면 기존 테이블과 달라진다.

## 2. 관계도

```mermaid
erDiagram
  categories ||--o{ products : category_id
  members ||--o{ products : seller_id
  members ||--o{ orders : member_id
  orders ||--o{ order_items : order_id
  orders ||--o{ payments : order_id
  payments ||--o{ payment_events : payment_id
  products ||--o{ order_items : product_id
  members ||--o{ cart_items : member_id
  products ||--o{ cart_items : product_id
  members ||--o{ reviews : member_id
  products ||--o{ reviews : product_id
  members ||--o{ wishlist_items : member_id
  products ||--o{ wishlist_items : product_id
  coupons ||--o{ member_coupons : coupon_id
  members ||--o{ member_coupons : member_id
  members ||--o{ point_ledger : member_id
  orders ||--o{ point_ledger : order_id
  members ||--o{ addresses : member_id
  members ||--o{ member_agreements : member_id
  policies ||--o{ member_agreements : "code, version"
  products ||--o{ product_details : product_id
  products ||--o{ product_images : product_id
  members ||--o{ product_questions : member_id
  products ||--o{ product_questions : product_id
  orders ||--o{ return_requests : order_id
  return_requests ||--o{ return_items : return_id
  order_items ||--o{ return_items : order_item_id
  orders ||--o{ refunds : order_id
  payments ||--o{ refunds : payment_id
  return_requests ||--o{ refunds : return_id
  refunds ||--o{ refund_items : refund_id
  order_items ||--o{ refund_items : order_item_id
  orders ||--o{ shipments : order_id
  shipments ||--o{ shipment_events : shipment_id
  couriers ||--o{ shipments : courier
  members ||--o{ notices : member_id
  members ||--o| sellers : member_id
  members ||--o{ seller_applications : member_id
  members ||--o{ restock_alerts : member_id
  products ||--o{ restock_alerts : product_id
  reviews ||--o{ review_images : review_id
```

FK 제약이 없는 논리적 참조:

| 컬럼 | 대상 |
|---|---|
| `orders.member_coupon_id` | `member_coupons.id` |
| `notices.order_id` | `orders.id` |
| `product_logs.product_id`, `seller_id`, `admin_id` | `products.id`, `members.id`, `admin_users.id` |
| `seller_applications.admin_id`, `admin_logs.admin_id` | `admin_users.id` |

상품을 지우면 `product_details`, `product_images`, `product_questions`, `restock_alerts`, `reviews`, `wishlist_items`의 행이, 후기를 지우면 `review_images`의 행이 함께 지워진다(`ON DELETE CASCADE`). 나머지 FK는 참조하는 행이 있으면 삭제를 막는다.

## 3. 주문 상태

> 결제 키를 등록하기 전에는 모의결제로 동작해 `payments`에 행이 생기지 않는다.

| 값 | 의미 | 다음 상태 |
|---|---|---|
| `pending` | 결제 대기 | `paid`(결제사 승인), `cancelled`(구매자·관리자, 45분 지나면 자동) |
| `paid` | 결제 완료. 모의결제와 0원 주문은 처음부터 이 상태 | `preparing`(판매자·관리자가 배송 업체를 골라 요청), `cancelled`(구매자·관리자) |
| `preparing` | 배송 준비중. 배송 업체에 요청했고 아직 출발하지 않음 | `shipped`(**배송 업체가 출발**), `paid`(판매자·관리자의 요청 취소, 업체의 거절·취소), `cancelled`(관리자) |
| `shipped` | 배송 중 | `done`(구매자 구매확정·관리자), `paid`(관리자, 발송 취소), `cancelled`(관리자), `returned`(반품 환불) |
| `done` | 구매확정 | `returned`(반품 환불) |
| `cancelled` | 취소 | 없음 |
| `returned` | 반품 완료 | 없음 |

관리자 화면은 위 표의 순서로만 상태를 바꾼다(`app/admin/common_orders.php`). DB 자체에는 순서 제한이 없다.

- 결제가 `confirming`·`unknown`·`canceling`인 동안에는 주문 상태를 바꾸지 않는다.
- 취소: 승인된 결제는 환불이 끝난 뒤 취소한다. 재고, 쿠폰(`used_at`), 사용한 적립금을 복원한다.
- 일부 환불: 고른 수량의 `refunded_qty`를 늘리고 주문 상태는 그대로 둔다. 취소면 그 수량의 재고를 복원한다. 남은 상품이 없어지면 `cancelled`나 `returned`로 바꾸고 배송비와 쿠폰을 돌려준다.
- 구매확정: 환불하지 않은 상품의 결제 금액(쿠폰과 적립금 몫을 뺀 값)의 1%(원 미만 버림)를 적립한다.
- 반품: 신청한 상품만 환불한다. 남은 상품이 없을 때 `returned`로 바꾸고 쿠폰을 복원한다. 사용한 적립금은 환불한 만큼 복원하고 구매확정으로 준 적립금은 줄어든 만큼 잔액 안에서 회수한다. 재고는 늘리지 않는다. 반품이 진행 중이면 다른 상태로 바꾸지 않는다.
- 배송 준비중·배송중인 주문의 취소와 요청 취소: QuickArrival의 배송을 먼저 취소한다. 이미 출발했거나 확인하지 못하면 주문도 바꾸지 않는다.

## 4. 테이블

### 4.1 `categories` — 상품 분류

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 분류 번호 |
| `name` | `varchar(100)` | 불가 | — | 분류 이름 |
| `slug` | `varchar(100)` | 불가 | — | URL용 영문 이름 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 등록 시각 |

인덱스: UNIQUE `slug`(slug)

초기 데이터: 1 채소 `vegetable`, 2 과일 `fruit`, 3 정육 `meat`, 4 수산 `seafood`

### 4.2 `members` — 회원(구매자·판매자·관리자)

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 회원 번호 |
| `email` | `varchar(190)` | 불가 | — | 로그인 이메일 |
| `password_hash` | `varchar(255)` | 불가 | — | 비밀번호 해시. `pbkdf2$반복횟수$salt$hash` (PBKDF2-HMAC-SHA256, 120,000회) |
| `name` | `varchar(100)` | 불가 | — | 이름 |
| `phone` | `varchar(30)` | 허용 | — | 연락처 |
| `address` | `varchar(255)` | 허용 | — | 주소. 현재 API에서 쓰지 않음(배송지는 `addresses`) |
| `role` | `enum('customer','seller','admin')` | 불가 | `customer` | 역할. API 가입은 항상 `customer` |
| `created_at` | `datetime` | 불가 | 현재 시각 | 가입 시각 |
| `birth_date` | `date` | 허용 | — | 생년월일(선택 입력) |
| `withdrawn_at` | `datetime` | 허용 | — | 탈퇴 시각. NULL이면 이용 중 |

인덱스: UNIQUE `email`(email)

탈퇴하면 이메일을 `withdrawn-{id}@deleted.invalid`로, 이름을 `탈퇴회원`으로 바꾸고 연락처·생년월일·비밀번호 해시를 지운다. 주문이 참조하므로 행은 남긴다. 관리자 페이지 로그인은 이 테이블이 아니라 admin 서버의 `config.php` 계정을 쓴다.

### 4.3 `products` — 상품

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 상품 번호 |
| `category_id` FK | `int` | 불가 | — | 분류 → `categories.id` |
| `seller_id` FK | `int` | 허용 | — | 판매자 회원 → `members.id` |
| `name` | `varchar(200)` | 불가 | — | 상품명 |
| `description` | `text` | 허용 | — | 설명 |
| `price` | `int` | 불가 | `0` | 판매가(원) |
| `original_price` | `int` | 허용 | — | 할인 전 가격(원). `price`보다 클 때만 할인으로 표시 |
| `stock` | `int` | 불가 | `0` | 재고 수량. 주문 시 차감, 취소 시 복원 |
| `image_path` | `varchar(255)` | 허용 | — | 이미지 경로. 쓰지 않음(사진은 `product_images`) |
| `created_at` | `datetime` | 불가 | 현재 시각 | 등록 시각 |
| `paused_at` | `datetime` | 허용 | — | 판매자가 판매를 중지한 시각 |
| `blocked_at` | `datetime` | 허용 | — | 관리자가 판매를 중지한 시각 |
| `admin_note` | `varchar(300)` | 허용 | — | 관리자의 중지 사유 또는 수정 요청 |
| `review_at` | `datetime` | 허용 | — | 판매자가 관리자에게 확인을 요청한 시각 |

인덱스: `fk_products_category`(category_id), `fk_products_seller`(seller_id)

`paused_at`과 `blocked_at`이 모두 비어 있어야 판매한다. 판매자는 `blocked_at`을, 관리자는 `paused_at`을 바꾸지 않는다. `seller_id`가 비어 있으면 관리자가 직접 관리하는 직영 상품이다.

주문되었거나 장바구니에 담긴 상품은 FK 때문에 삭제할 수 없다. 앱은 주문이 없는 상품만 삭제하며 이때 장바구니에서 먼저 뺀다.

### 4.4 `orders` — 주문

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 주문 번호 |
| `member_id` FK | `int` | 불가 | — | 주문 회원 → `members.id` |
| `receiver_name` | `varchar(100)` | 허용 | — | 받는 사람 |
| `receiver_phone` | `varchar(30)` | 허용 | — | 받는 사람 연락처 |
| `receiver_address` | `varchar(255)` | 허용 | — | 배송 주소 |
| `status` | `enum('pending','paid','shipped','done','cancelled','returned','preparing')` | 불가 | `pending` | 주문 상태(3장 참고) |
| `payment_method` | `varchar(20)` | 불가 | `mock` | 결제 방식. `mock` 모의결제, `toss` 토스페이먼츠, `free` 전액 할인 |
| `total_amount` | `int` | 불가 | `0` | 최종 결제 금액(원) |
| `created_at` | `datetime` | 불가 | 현재 시각 | 주문 시각 |
| `items_amount` | `int` | 허용 | — | 상품 금액 합계. Phase 2 이전 주문은 NULL |
| `shipping_fee` | `int` | 불가 | `0` | 배송비 |
| `coupon_discount` | `int` | 불가 | `0` | 쿠폰 할인액 |
| `points_used` | `int` | 불가 | `0` | 사용한 적립금 |
| `points_earned` | `int` | 불가 | `0` | 구매확정으로 적립된 금액 |
| `member_coupon_id` | `int` | 허용 | — | 사용한 `member_coupons.id`. FK 제약 없음 |
| `receiver_postcode` | `varchar(5)` | 허용 | — | 우편번호 5자리. 2026-12-23 이전 주문은 NULL |
| `receiver_address2` | `varchar(100)` | 허용 | — | 상세주소 |
| `delivery_note` | `varchar(100)` | 허용 | — | 배송 요청사항 |
| `agreed_at` | `datetime` | 허용 | — | 주문 내용 확인·결제 동의 시각 |
| `shipped_at` | `datetime` | 허용 | — | 배송 업체가 출발한 시각. 이 컬럼을 만들기 전 주문은 2026-12-23 적용 시각 |
| `done_at` | `datetime` | 허용 | — | 구매확정 시각. 반품 기간(7일)의 기준 |
| `refunded_amount` | `int` | 불가 | `0` | 지금까지 환불한 현금(원) |

인덱스: `fk_orders_member`(member_id)

`total_amount = items_amount - coupon_discount + shipping_fee - points_used`

### 4.5 `order_items` — 주문 상품

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 번호 |
| `order_id` FK | `int` | 불가 | — | 주문 → `orders.id` |
| `product_id` FK | `int` | 불가 | — | 상품 → `products.id` |
| `quantity` | `int` | 불가 | `1` | 수량 |
| `unit_price` | `int` | 불가 | `0` | 주문 당시 단가(원) |
| `coupon_share` | `int` | 불가 | `0` | 이 상품이 나눠 받은 쿠폰 할인 |
| `points_share` | `int` | 불가 | `0` | 이 상품이 나눠 받은 적립금 사용액 |
| `refunded_qty` | `int` | 불가 | `0` | 환불한 수량 |

인덱스: `fk_oi_order`(order_id), `fk_oi_product`(product_id)

상품명은 저장하지 않는다. 상품명을 바꾸면 과거 주문에도 바뀐 이름이 보인다.

쿠폰과 적립금의 몫은 상품 금액에 비례해 정수로 나누며 합계가 할인액과 정확히 같다. 적립금이 상품 금액을 넘으면 넘은 만큼은 배송비에 쓴 것으로 본다.

### 4.6 `cart_items` — 장바구니

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 번호 |
| `member_id` FK | `int` | 불가 | — | 회원 → `members.id` |
| `product_id` FK | `int` | 불가 | — | 상품 → `products.id` |
| `quantity` | `int` | 불가 | `1` | 수량 |

인덱스: `fk_ci_product`(product_id), UNIQUE `uq_cart`(member_id, product_id)

회원·상품 조합은 한 행이며 다시 담으면 수량을 더한다.

### 4.7 `reviews` — 구매 후기

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 후기 번호 |
| `product_id` FK | `int` | 불가 | — | 상품 → `products.id` |
| `member_id` FK | `int` | 불가 | — | 작성 회원 → `members.id` |
| `rating` | `tinyint` | 불가 | — | 별점 1~5 (API에서 검사) |
| `content` | `varchar(1000)` | 불가 | — | 내용. API에서 5~1000자로 제한 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 작성 시각 |
| `reply` | `varchar(1000)` | 허용 | — | 판매자 답글 |
| `replied_at` | `datetime` | 허용 | — | 답글 시각. 답글을 지워도 남겨 두어 알림이 되풀이되지 않게 한다 |
| `edited_at` | `datetime` | 허용 | — | 작성자가 마지막으로 고친 시각 |

인덱스: `ix_review_product`(product_id), UNIQUE `uq_review`(member_id, product_id)

구매확정(`done`)한 상품에 회원당 하나.

### 4.8 `wishlist_items` — 찜

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `member_id` **PK** FK | `int` | 불가 | — | 회원 → `members.id` |
| `product_id` **PK** FK | `int` | 불가 | — | 상품 → `products.id` |
| `created_at` | `datetime` | 불가 | 현재 시각 | 찜한 시각 |

인덱스: `fk_wl_product`(product_id)

### 4.9 `coupons` — 쿠폰 정의

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 쿠폰 번호 |
| `code` | `varchar(40)` | 불가 | — | 발급 코드 |
| `name` | `varchar(100)` | 불가 | — | 이름 |
| `type` | `enum('fixed','percent')` | 불가 | — | `fixed` 정액(원), `percent` 정률(%) |
| `value` | `int` | 불가 | — | 할인 값(원 또는 %) |
| `min_amount` | `int` | 불가 | `0` | 최소 상품 금액(원) |
| `max_discount` | `int` | 허용 | — | 최대 할인액(원). NULL이면 제한 없음 |
| `starts_at` | `datetime` | 불가 | — | 시작 시각(UTC) |
| `ends_at` | `datetime` | 불가 | — | 종료 시각(UTC) |
| `active` | `tinyint` | 불가 | `1` | 1 사용, 0 중지 |

인덱스: UNIQUE `code`(code)

현재 데이터: `WELCOME3000`(3,000원, 20,000원 이상), `FRESH10`(10%, 30,000원 이상, 최대 5,000원)

### 4.10 `member_coupons` — 회원 보유 쿠폰

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 보유 쿠폰 번호. 주문 시 `memberCouponId`로 전달 |
| `member_id` FK | `int` | 불가 | — | 회원 → `members.id` |
| `coupon_id` FK | `int` | 불가 | — | 쿠폰 → `coupons.id` |
| `issued_at` | `datetime` | 불가 | 현재 시각 | 발급 시각 |
| `used_at` | `datetime` | 허용 | — | 사용 시각. NULL이면 미사용, 주문 취소 시 NULL로 복원 |

인덱스: `fk_mc_coupon`(coupon_id), UNIQUE `uq_member_coupon`(member_id, coupon_id)

회원당 쿠폰별 1장.

### 4.11 `point_ledger` — 적립금 원장

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 번호 |
| `member_id` FK | `int` | 불가 | — | 회원 → `members.id` |
| `order_id` FK | `int` | 허용 | — | 관련 주문 → `orders.id` |
| `amount` | `int` | 불가 | — | 변동액(원). 적립·환급은 양수, 사용은 음수 |
| `reason` | `varchar(100)` | 불가 | — | 사유: `주문 사용`, `주문 취소 환급`, `구매확정 적립` |
| `created_at` | `datetime` | 불가 | 현재 시각 | 발생 시각 |

인덱스: `fk_pl_order`(order_id), `ix_pl_member`(member_id)

잔액 컬럼은 없다. 회원별 `SUM(amount)`가 잔액이다.

### 4.12 `addresses` — 배송지

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 배송지 번호 |
| `member_id` FK | `int` | 불가 | — | 회원 → `members.id` |
| `label` | `varchar(50)` | 불가 | — | 배송지 이름(집, 회사 등) |
| `receiver_name` | `varchar(100)` | 불가 | — | 받는 사람 |
| `receiver_phone` | `varchar(30)` | 불가 | — | 연락처 |
| `receiver_address` | `varchar(255)` | 불가 | — | 주소 |
| `is_default` | `tinyint` | 불가 | `0` | 1이면 기본 배송지 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 등록 시각 |
| `receiver_postcode` | `varchar(5)` | 허용 | — | 우편번호 5자리. 이전 배송지는 NULL |
| `receiver_address2` | `varchar(100)` | 허용 | — | 상세주소 |

인덱스: `ix_addr_member`(member_id)

회원당 최대 10개, 기본 배송지 하나. 둘 다 API에서 관리한다.

### 4.13 `policies` — 약관·방침

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `code` **PK** | `varchar(20)` | 불가 | — | 약관 코드: `terms`, `privacy_consent`, `age14`, `marketing`, `privacy` |
| `version` **PK** | `varchar(20)` | 불가 | — | 버전. 시행일이며 같은 날 다시 고치면 `2026-12-23.2`처럼 붙인다 |
| `title` | `varchar(100)` | 불가 | — | 제목 |
| `kind` | `enum('required','optional','notice')` | 불가 | — | `required` 필수 동의, `optional` 선택 동의, `notice` 고지만 |
| `content` | `mediumtext` | 불가 | — | 본문 |
| `effective_at` | `datetime` | 불가 | — | 시행 시각 |

시행 시각이 지난 가장 최근 버전을 쓴다. 시행 시각이 같으면 `version`이 큰 것을 쓴다. 지금 `privacy`는 `2026-12-23.2`, 나머지는 `2026-12-22`가 쓰인다. 약관을 바꿀 때는 기존 행을 고치지 않고 새 버전을 추가한다. 필수 약관의 새 버전이 시행되면 회원은 다음 접속 때 다시 동의해야 한다.

### 4.14 `member_agreements` — 약관 동의 이력

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 번호 |
| `member_id` FK | `int` | 불가 | — | 회원 → `members.id` |
| `code` FK | `varchar(20)` | 불가 | — | 약관 코드 → `policies.code` |
| `version` FK | `varchar(20)` | 불가 | — | 동의한 버전 → `policies.version` |
| `agreed` | `tinyint` | 불가 | — | 1 동의, 0 거부·철회 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 처리 시각 |

인덱스: `fk_ma_policy`(code, version), `ix_ma_member`(member_id, code, id)

추가만 하고 고치지 않는다. 회원별·코드별 마지막 행이 현재 상태다. `policies`와 FK 제약은 없다.

### 4.15 `product_details` — 상품 상세정보

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `product_id` **PK** FK | `int` | 불가 | — | 상품 → `products.id` |
| `origin` | `varchar(100)` | 허용 | — | 원산지 |
| `volume` | `varchar(100)` | 허용 | — | 용량·수량 |
| `producer` | `varchar(100)` | 허용 | — | 생산자·수입자 |
| `storage_method` | `varchar(200)` | 허용 | — | 보관방법 |
| `shelf_life` | `varchar(200)` | 허용 | — | 소비기한·품질유지기한 |
| `allergy` | `varchar(200)` | 허용 | — | 알레르기 유발물질 |
| `detail` | `text` | 허용 | — | 상세 설명(줄바꿈 있는 일반 글) |

NULL인 항목은 화면에 "판매자에게 문의해 주세요"로 표시한다.

### 4.16 `product_images` — 상품 사진

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 사진 번호. `/api/images/{id}` |
| `product_id` FK | `int` | 불가 | — | 상품 → `products.id` |
| `sort` | `int` | 불가 | `0` | 순서. 가장 작은 값이 대표 사진 |
| `data` | `mediumblob` | 불가 | — | JPEG(긴 변 1200px 이하로 다시 만든 것) |
| `created_at` | `datetime` | 불가 | 현재 시각 | 등록 시각 |

인덱스: `ix_pi_product`(product_id, sort, id)

상품당 최대 8장. 목록을 조회할 때 `data`를 함께 읽지 않는다.

### 4.17 `product_questions` — 상품 문의

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 번호 |
| `product_id` FK | `int` | 불가 | — | 상품 → `products.id` |
| `member_id` FK | `int` | 불가 | — | 작성 회원 → `members.id` |
| `kind` | `enum('product','delivery','stock','etc')` | 불가 | `product` | 문의 유형 |
| `content` | `varchar(1000)` | 불가 | — | 문의 내용 |
| `secret` | `tinyint` | 불가 | `0` | 1이면 비밀글. 작성자와 판매자에게만 내용을 보낸다 |
| `answer` | `varchar(1000)` | 허용 | — | 판매자 답변 |
| `answered_at` | `datetime` | 허용 | — | 답변 시각 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 작성 시각 |

인덱스: `fk_pq_member`(member_id), `ix_pq_product`(product_id, id)

답변이 달리면 작성자가 고치거나 지울 수 없다.

### 4.18 `payments` — 결제 시도

결제를 시도할 때마다 한 행이 생기며, 주문의 현재 결제는 `id`가 가장 큰 행이다.

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 번호 |
| `order_id` FK | `int` | 불가 | — | 주문 → `orders.id` |
| `pg_order_id` | `varchar(64)` | 불가 | — | 결제사에 보내는 주문번호. 승인 멱등키로도 쓴다. 중복 불가 |
| `payment_key` | `varchar(200)` | 허용 | — | 결제사 결제키. 중복 불가. 화면과 이력에 표시하지 않는다 |
| `status` | `enum('ready','confirming','unknown','done','failed','canceling','canceled','expired')` | 불가 | `ready` | 아래 표 |
| `amount` | `int` | 불가 | — | 결제 금액 |
| `method` | `varchar(50)` | 허용 | — | 토스페이, 네이버페이 등 |
| `from_cart` | `tinyint` | 불가 | `0` | 1이면 승인 후 장바구니에서 뺀다 |
| `cancel_try` | `int` | 불가 | `0` | 취소 요청 번호. 취소 멱등키에 쓴다 |
| `fail_code` | `varchar(100)` | 허용 | — | 승인 또는 취소가 거절된 코드 |
| `fail_message` | `varchar(300)` | 허용 | — | 거절 이유. 구매자의 주문 화면에 보인다 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 시도 시각 |
| `updated_at` | `datetime` | 불가 | 현재 시각 | 마지막 처리 시각 |
| `confirming_at` | `datetime` | 허용 | — | 승인을 요청한 시각 |
| `approved_at` | `datetime` | 허용 | — | 승인 시각 |
| `canceled_at` | `datetime` | 허용 | — | 취소 시각 |
| `canceled_amount` | `int` | 불가 | `0` | 지금까지 취소한 금액 |
| `partial_ok` | `tinyint` | 불가 | `1` | 0이면 일부만 취소할 수 없는 결제 |

| `status` | 뜻 |
|---|---|
| `ready` | 결제창을 연 상태. 승인을 요청한 적 없음 |
| `confirming` / `unknown` | 승인 요청 중 / 결과를 몰라 조회로 확인 중 |
| `done` / `failed` | 승인됨 / 거절됨 |
| `canceling` / `canceled` | 취소 요청 중 / 전액 취소됨. 일부만 취소하면 `done`으로 돌아간다 |
| `expired` | 승인 없이 끝남 |

인덱스: `uq_pay_pg_order`, `uq_pay_key`, `ix_pay_order`(order_id, id), `ix_pay_status`(status, updated_at)

### 4.19 `payment_events` — 결제 처리 이력

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 번호 |
| `payment_id` FK | `int` | 불가 | — | 결제 → `payments.id` |
| `type` | `varchar(20)` | 불가 | — | `confirm`, `cancel`, `retry`, `expire` |
| `result` | `varchar(200)` | 불가 | — | 요청자 또는 결과 코드. 카드 정보와 결제키는 남기지 않는다 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 시각 |

인덱스: `ix_pe_payment`(payment_id, id)

### 4.20 `return_requests` — 반품

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 번호 |
| `order_id` FK | `int` | 불가 | — | 주문 → `orders.id` |
| `status` | `enum('requested','collecting','refunding','refunded','rejected','withdrawn')` | 불가 | `requested` | 아래 표 |
| `reason` | `enum('damaged','wrong','quality','changed')` | 불가 | — | 파손, 다른 상품, 품질, 단순 변심 |
| `detail` | `varchar(500)` | 불가 | 빈 문자열 | 구매자가 쓴 내용 |
| `admin_note` | `varchar(300)` | 허용 | — | 회수 안내 또는 거절 사유. 구매자에게 보인다 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 신청 시각 |
| `updated_at` | `datetime` | 불가 | 현재 시각 | 마지막 처리 시각 |

| 상태 | 의미 |
|---|---|
| `requested` → `collecting` | 신청 → 관리자가 승인해 회수 중 |
| `refunding` → `refunded` | 환불 요청 중 → 환불 완료. 결제사가 거절하면 `collecting`으로 돌아간다 |
| `rejected` / `withdrawn` | 관리자 거절 / 구매자 철회 |

인덱스: `ix_rr_order`(order_id, id), `ix_rr_status`(status, id). 한 주문에 진행 중인 반품은 하나이며 주문 행을 잠가 지킨다.

### 4.21 `notices` — 구매자 알림

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 번호 |
| `member_id` FK | `int` | 불가 | — | 받는 회원 → `members.id` |
| `title` | `varchar(200)` | 불가 | — | 문구 |
| `link` | `varchar(100)` | 불가 | — | 쇼핑몰 화면 주소. `#/orders/{번호}`, `#/my/questions/{번호}`, `#/my/reviews/{번호}`, `#/product/{번호}` 등 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 90일이 지나면 지운다 |
| `read_at` | `datetime` | 허용 | — | 읽은 시각 |
| `order_id` | `int` | 허용 | — | 주문 알림의 주문. 화면이 상품명을 찾는 데 쓴다. FK 없음 |

인덱스: `ix_nt_member`(member_id, id), `ix_nt_created`(created_at)

### 4.22 `restock_alerts` — 재입고 알림 신청

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `member_id` **PK** FK | `int` | 불가 | — | 신청한 회원 → `members.id` |
| `product_id` **PK** FK | `int` | 불가 | — | 상품 → `products.id`. 상품을 지우면 함께 지워진다 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 신청 시각 |

인덱스: `fk_ra_product`(product_id)

재고가 생기면 알림을 보내고 행을 지운다. 회원당 50개까지(API에서 검사).

### 4.23 `review_images` — 후기 사진

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 사진 번호 |
| `review_id` FK | `int` | 불가 | — | 후기 → `reviews.id`. 후기를 지우면 함께 지워진다 |
| `data` | `mediumblob` | 불가 | — | JPEG, 긴 변 1200px 이하 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 올린 시각 |

인덱스: `ix_ri_review`(review_id, id)

후기마다 3장까지(API에서 검사).

### 4.24 `login_attempts` — 로그인 실패 기록

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 번호 |
| `k` | `char(64)` | 불가 | — | 계정·접속 주소의 SHA-256. 이메일과 주소를 그대로 저장하지 않는다 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 실패 시각. 하루 뒤 지운다 |

인덱스: `ix_la_key`(k, created_at), `ix_la_created`(created_at)

관리자 로그인도 이 표를 쓴다.

### 4.25 `shipments` — 배송 업체에 맡긴 배송

배송을 요청할 때마다 한 줄이 생긴다. 2026-12-23 이전에 발송한 주문에는 없다. QuickArrival에 보내는 주문 번호는 `order_id-id`다.

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 번호 |
| `order_id` FK | `int` | 불가 | — | 주문 → `orders.id` |
| `courier` FK | `varchar(20)` | 불가 | — | 배송 업체 → `couriers.code`. 기본값이 없어 업체를 고르지 않으면 저장되지 않는다 |
| `status` | `enum('queued','rejected','received','assigned','out','delivered','failed','cancelled','accepted')` | 불가 | `queued` | 아래 표 |
| `tracking_no` | `varchar(12)` | 허용 | — | QuickArrival 운송장 |
| `reason` | `varchar(20)` | 허용 | — | 배송 실패나 접수 거절의 사유 코드 |
| `error` | `varchar(200)` | 허용 | — | 접수 거절 사유, 업체가 취소했다는 표시, 마지막 통신 오류. 판매자와 관리자에게만 보낸다 |
| `tries` | `int` | 불가 | `0` | 보낸 횟수 |
| `last_event` | `int` | 불가 | `0` | 마지막으로 반영한 상태 내역 번호 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 요청 시각 |
| `updated_at` | `datetime` | 불가 | 현재 시각 | 마지막 처리 시각 |

| `status` | 뜻 |
|---|---|
| `queued` | 전송 대기 |
| `received` → `accepted` | 업체 확인 대기 → 접수 완료 |
| `assigned` → `out` | 기사 배정 → 출발 |
| `delivered` / `failed` | 완료 / 실패 |
| `rejected` / `cancelled` | 접수 거절 / 취소 |

인덱스: `ix_ship_order`(order_id, id), `ix_ship_status`(status, updated_at), `fk_ship_courier`(courier)

### 4.26 `courier_cursor` — 배송 상태를 받은 위치

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `tinyint` | 불가 | — | 항상 1 |
| `last_event` | `int` | 불가 | — | QuickArrival에서 마지막으로 받은 상태 내역 번호 |

### 4.27 `shipment_events` — 배송 이력

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | — | QuickArrival의 내역 번호를 그대로 쓴다 |
| `shipment_id` FK | `int` | 불가 | — | 배송 → `shipments.id` |
| `status` | `enum('received','assigned','out','delivered','failed','cancelled','accepted','rejected')` | 불가 | — | 4.25와 같고 `queued`만 없다 |
| `reason` | `varchar(20)` | 허용 | — | 실패나 거절의 사유 코드 |
| `created_at` | `datetime` | 불가 | — | 업체가 처리한 시각(분 단위) |

인덱스: `ix_se_shipment`(shipment_id, id)

### 4.28 `couriers` — 배송 업체

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `code` **PK** | `varchar(20)` | 불가 | — | 업체 코드 |
| `name` | `varchar(50)` | 불가 | — | 화면에 보이는 이름 |
| `active` | `tinyint` | 불가 | `1` | 0이면 고를 수 없다 |

지금은 `quickarrival` 하나다. 업체를 추가하려면 이 표와 함께 전송 코드(`Shipments`, `DeliveryJob`)도 만들어야 한다.

### 4.29 `product_logs` — 상품 변경 기록

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 번호 |
| `product_id` | `int` | 불가 | — | 상품 번호. 상품을 지워도 기록이 남도록 FK를 두지 않는다 |
| `product_name` | `varchar(200)` | 불가 | — | 그때의 상품명 |
| `seller_id` | `int` | 허용 | — | 이 기록을 볼 판매자. 직영 상품이면 비어 있다. FK 없음 |
| `actor` | `enum('seller','admin')` | 불가 | — | 처리한 쪽 |
| `action` | `varchar(20)` | 불가 | — | 아래 표 |
| `changes` | `mediumtext` | 허용 | — | 바뀐 항목. `[[이름, 전, 후], …]` JSON |
| `reason` | `varchar(300)` | 허용 | — | 사유 또는 남긴 말 |
| `seen_at` | `datetime` | 허용 | — | 판매자가 관리자의 조치를 본 시각 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 기록 시각 |
| `admin_id` | `int` | 허용 | — | 처리한 관리자. 관리자 화면에만 보인다. 2026-12-23 이전 기록은 비어 있다. FK 없음 |

| 처리한 쪽 | `action` |
|---|---|
| 판매자 | `create`, `edit`, `photo_add`, `photo_main`, `photo_delete`, `pause`, `resume`, `review`, `delete` |
| 관리자 | `block`, `unblock`, `ask`, `close`, `category`, `seller`, `photo_delete`. 직영 상품에는 `create`, `edit`, `delete`도 남는다 |

인덱스: `ix_plog_product`(product_id, id), `ix_plog_seller`(seller_id, actor, id). 담당 판매자를 바꾸면 이전 담당자와 새 담당자에게 한 줄씩 남긴다.

### 4.30 `admin_users` — 관리자 계정

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 번호 |
| `login` **UNIQUE** | `varchar(50)` | 불가 | — | 아이디. 대소문자를 구분한다 |
| `name` | `varchar(50)` | 불가 | — | 기록에 남는 이름 |
| `role` | `enum('owner','manager','support')` | 불가 | — | 최고 관리자, 운영, 상담 |
| `password_hash` | `char(60)` | 불가 | — | bcrypt |
| `must_change` | `tinyint(1)` | 불가 | `1` | 임시 비밀번호. 바꾸기 전에는 다른 화면을 쓸 수 없다 |
| `active` | `tinyint(1)` | 불가 | `1` | 0이면 사용 중지. 계정은 지우지 않는다 |
| `session_ver` | `int` | 불가 | `1` | 올리면 열려 있던 로그인이 끊긴다 |
| `last_login_at` | `datetime` | 허용 | — | 마지막 로그인 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 만든 시각 |

인덱스: UNIQUE `login`(login)

쇼핑몰 회원(`members.role='admin'`)과는 관계가 없다.

### 4.31 `admin_logs` — 관리자 작업 기록

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `bigint` | 불가 | 자동 증가 | 번호 |
| `admin_id` | `int` | 허용 | — | 관리자. 없는 아이디로 로그인하거나 서버 명령이면 NULL. FK 없음 |
| `admin_name` | `varchar(50)` | 불가 | — | 그때의 이름 |
| `action` | `varchar(60)` | 불가 | — | `화면:단추`, 또는 `login`·`logout`·`view` |
| `target_type` | `varchar(20)` | 허용 | — | 대상의 종류 |
| `target_id` | `int` | 허용 | — | 대상의 번호. FK 없음 |
| `result` | `enum('started','ok','failed','denied')` | 불가 | — | `started`로 남아 있으면 결과를 확인하지 못한 처리다 |
| `detail` | `varchar(500)` | 불가 | 빈 문자열 | 비밀번호와 검색어는 적지 않는다 |
| `ip` | `varchar(45)` | 불가 | — | 접속 주소 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 시각 |

인덱스: `ix_al_admin`(admin_id, created_at), `ix_al_target`(target_type, target_id, id), `ix_al_time`(created_at)

트리거 `admin_logs_keep`이 삭제를, `admin_logs_final`이 끝난 기록의 수정을 막는다. `TRUNCATE`와 표 삭제는 막지 못한다.

### 4.32 `sellers` — 판매자와 사업자 정보

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `member_id` **PK** FK | `int` | 불가 | — | 회원 → `members.id` |
| `shop_name` | `varchar(100)` | 불가 | — | 상호. 상품 화면의 판매자 이름 |
| `owner_name` | `varchar(100)` | 허용 | — | 대표자 |
| `biz_no` | `char(10)` | 허용 | — | 사업자등록번호. 비어 있으면 등록 전(심사 도입 전 판매자) |
| `mail_order_no` | `varchar(50)` | 허용 | — | 통신판매업 신고번호 |
| `phone` | `varchar(30)` | 허용 | — | 연락처 |
| `postcode` | `char(5)` | 허용 | — | 사업장 우편번호 |
| `address` | `varchar(255)` | 허용 | — | 사업장 주소 |
| `address2` | `varchar(100)` | 허용 | — | 상세주소 |
| `approved_at` | `datetime` | 불가 | 현재 시각 | 승인 시각 |
| `suspended_at` | `datetime` | 허용 | — | 정지 시각. 정지하면 상품이 팔리지 않는다 |
| `suspend_reason` | `varchar(500)` | 허용 | — | 정지 사유. 판매자에게 보인다 |
| `closed_at` | `datetime` | 허용 | — | 종료 시각. 이때 `members.role`은 `customer` |

인덱스: `ix_sl_biz`(biz_no)

판매자 권한은 `members.role`로 판단한다. 같은 사업자등록번호는 API와 관리자 화면이 막는다(DB의 유일 조건은 아니다).

### 4.33 `seller_applications` — 판매자 신청

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 번호 |
| `member_id` FK | `int` | 불가 | — | 신청한 회원 → `members.id` |
| `kind` | `enum('new','change')` | 불가 | — | 신규, 사업자 정보 변경 |
| `status` | `enum('pending','approved','rejected','cancelled')` | 불가 | `pending` | 심사 중, 승인, 거절, 신청자가 취소 |
| `shop_name` | `varchar(100)` | 불가 | — | 상호 |
| `owner_name` | `varchar(100)` | 불가 | — | 대표자 |
| `biz_no` | `char(10)` | 불가 | — | 사업자등록번호 |
| `mail_order_no` | `varchar(50)` | 불가 | — | 통신판매업 신고번호 |
| `phone` | `varchar(30)` | 불가 | — | 연락처 |
| `postcode` | `char(5)` | 불가 | — | 사업장 우편번호 |
| `address` | `varchar(255)` | 불가 | — | 사업장 주소 |
| `address2` | `varchar(100)` | 불가 | 빈 문자열 | 상세주소 |
| `intro` | `varchar(1000)` | 불가 | 빈 문자열 | 판매할 상품이나 변경 이유 |
| `reason` | `varchar(500)` | 허용 | — | 거절 사유 |
| `admin_id` | `int` | 허용 | — | 심사한 관리자. FK 없음 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 신청 시각 |
| `decided_at` | `datetime` | 허용 | — | 심사하거나 취소한 시각 |

인덱스: `ix_sa_member`(member_id, id), `ix_sa_status`(status, id)

승인되지 않은 신청은 탈퇴할 때 지운다.

### 4.34 `refunds` — 환불

취소나 반품으로 돈을 돌려줄 때마다 한 행이 생긴다. 이 기능 전의 환불은 행이 없다.

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 번호. 결제사 취소 멱등키 `{pg_order_id}-refund-{id}`에 쓴다 |
| `order_id` FK | `int` | 불가 | — | 주문 → `orders.id` |
| `payment_id` FK | `int` | 허용 | — | 결제 → `payments.id`. 결제사를 거치지 않으면(모의결제, 0원) NULL |
| `return_id` FK | `int` | 허용 | — | 반품 → `return_requests.id` |
| `kind` | `enum('cancel','return')` | 불가 | — | 취소, 반품 |
| `status` | `enum('requested','done','failed')` | 불가 | `requested` | 결제사 결과를 기다림, 반영함, 결제사가 거절함 |
| `amount` | `int` | 불가 | — | 돌려준 현금. 배송비를 더하고 반품 배송비를 뺀 값 |
| `points` | `int` | 불가 | — | 돌려준 적립금 |
| `shipping_fee` | `int` | 불가 | `0` | 돌려준 주문 배송비 |
| `return_fee` | `int` | 불가 | `0` | 뺀 반품 배송비 |
| `requested_by` | `enum('buyer','admin')` | 불가 | — | 요청한 쪽 |
| `fail_code` | `varchar(100)` | 허용 | — | 거절 코드 |
| `fail_message` | `varchar(300)` | 허용 | — | 거절 이유 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 요청 시각 |
| `done_at` | `datetime` | 허용 | — | 끝난 시각 |

인덱스: `ix_rf_order`(order_id, id), `ix_rf_payment`(payment_id, status). 한 결제에 진행 중인 환불은 하나다.

### 4.35 `refund_items` — 환불한 상품

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `refund_id` **PK** FK | `int` | 불가 | — | 환불 → `refunds.id` |
| `order_item_id` **PK** FK | `int` | 불가 | — | 주문 상품 → `order_items.id` |
| `quantity` | `int` | 불가 | — | 환불한 수량 |
| `amount` | `int` | 불가 | — | 이 상품의 현금 몫 |
| `points` | `int` | 불가 | — | 이 상품의 적립금 몫 |

### 4.36 `return_items` — 반품 신청 상품

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `return_id` **PK** FK | `int` | 불가 | — | 반품 → `return_requests.id` |
| `order_item_id` **PK** FK | `int` | 불가 | — | 주문 상품 → `order_items.id` |
| `quantity` | `int` | 불가 | — | 신청한 수량 |

행이 없는 예전 반품은 남은 상품 전체로 본다.

## 5. 트랜잭션과 잠금

API의 새 쓰기 요청은 요청 하나를 한 트랜잭션으로 처리한다. 주문·취소·구매확정은 교착 상태를 막기 위해 아래 순서로 `FOR UPDATE` 잠금 또는 갱신을 한다. DB를 직접 다루는 코드를 추가할 때도 같은 순서를 지킨다.

1. `members` (해당 회원)
2. `orders` (해당 주문)
3. `payments` (해당 주문의 최근 결제)
4. `shipments` (해당 주문의 최근 배송)
5. `products` (id 오름차순)

- 결제사를 부르기 전에 상태를 커밋해 잠금을 풀고, 응답은 새 트랜잭션에서 반영한다.

- 회원 행 잠금은 **트랜잭션의 첫 조회**여야 한다. 잠금 없는 조회를 먼저 하면 그 시점의 스냅샷이 고정돼, 잠근 뒤에도 재고·적립금·쿠폰의 옛 값을 읽는다. API에서는 `Ctx.member()`가 이 순서를 지킨다.
- 장바구니 API만 문장마다 자동 커밋된다.

## 6. 설치와 변경 이력

새 DB는 아래 순서로 만든다. `schema.sql`에는 2026-12-21 변경까지 들어 있으므로 그 마이그레이션은 다시 실행하지 않는다. `schema.sql`은 기존 테이블을 지우므로 운영 DB에서 실행하지 않는다.

1. `app/db/schema.sql`
2. `app/db/seed.sql`
3. `app/db/migrations/2026-12-22-phase2.sql`
4. `app/db/migrations/2026-12-22-phase3.sql`
5. `app/db/migrations/2026-12-23-payments.sql`
6. `app/db/migrations/2026-12-23-phase5.sql`
7. `app/db/migrations/2026-12-23-shipments.sql`
8. `app/db/migrations/2026-12-23-shipment-events.sql`
9. `app/db/migrations/2026-12-23-shipping-flow.sql`
10. `app/db/migrations/2026-12-23-product-governance.sql`
11. `app/db/migrations/2026-12-23-admin-accounts.sql`
12. `app/db/migrations/2026-12-23-sellers.sql`
13. `app/db/migrations/2026-12-23-feedback.sql`
14. `app/db/migrations/2026-12-23-privacy-policy.sql`
15. `app/db/migrations/2026-12-23-privacy-policy-2.sql`
16. `app/db/migrations/2026-12-23-partial-refund.sql`

`seed.sql`은 시험용 회원과 상품을 넣는다. 관리자 계정은 만들어지지 않으므로 admin 서버에서 따로 만든다.

| 날짜 | 파일 | 내용 |
|---|---|---|
| 2026-12-20 | `schema.sql` | 기본 테이블 6개 |
| 2026-12-21 | `migrations/2026-12-21-orders-shipping.sql` | 주문 배송 정보와 결제 수단 |
| 2026-12-22 | `migrations/2026-12-22-phase2.sql` | 할인가, 주문 금액 내역, 테이블 6개 추가 |
| 2026-12-23 | `migrations/2026-12-22-phase3.sql` | 생년월일·탈퇴, 우편번호·상세주소·배송 요청·주문 동의, 테이블 5개 추가 |
| 2026-12-23 | `migrations/2026-12-23-payments.sql` | 결제 시도와 처리 이력 테이블 2개 추가 |
| 2026-12-23 | `migrations/2026-12-23-phase5.sql` | 주문에 `returned` 상태와 발송·구매확정 시각, 테이블 5개 추가 |
| 2026-12-23 | `migrations/2026-12-23-shipments.sql` | 배송 연동 테이블 2개 추가 |
| 2026-12-23 | `migrations/2026-12-23-shipment-events.sql` | 배송 이력 테이블 추가 |
| 2026-12-23 | `migrations/2026-12-23-shipping-flow.sql` | 배송 업체 테이블, 배송 업체 열, 주문 `preparing`과 배송 `accepted` 상태 추가 |
| 2026-12-23 | `migrations/2026-12-23-product-governance.sql` | 상품 판매 중지·관리자 요청 열 4개와 `product_logs` 추가 |
| 2026-12-23 | `migrations/2026-12-23-admin-accounts.sql` | `admin_users`, `admin_logs`와 트리거 2개, `product_logs.admin_id` 추가 |
| 2026-12-23 | `migrations/2026-12-23-sellers.sql` | `sellers`, `seller_applications`, `notices.order_id` 추가. 기존 알림의 문구와 주소 변환 |
| 2026-12-23 | `migrations/2026-12-23-feedback.sql` | `reviews`에 `reply`, `replied_at`, `edited_at`, `product_questions`에 `kind` 추가 |
| 2026-12-23 | `migrations/2026-12-23-privacy-policy.sql`, `-2.sql` | 개인정보 처리방침 새 버전 `2026-12-23`, `2026-12-23.2`. 구조는 바뀌지 않음 |
| 2026-12-23 | `migrations/2026-12-23-partial-refund.sql` | 부분 환불. 테이블 3개와 `order_items` 열 3개, `orders` 열 1개, `payments` 열 2개 추가. 기존 주문의 몫 채움 |
