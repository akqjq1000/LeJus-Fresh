# 신선마켓 DB 규격서

> 버전 1.0 · 2026-12-22 · 운영 DB(`fresh_db`)의 실제 구조를 읽어 작성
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
| 테이블 | 12개. 트리거·저장 프로시저 없음 |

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
```

`orders.member_coupon_id` → `member_coupons.id`는 논리적 참조이며 FK 제약이 없다.

## 3. 주문 상태

| 값 | 의미 | 다음 상태 |
|---|---|---|
| `pending` | 결제 대기. 현재 API는 만들지 않음 | `paid`(관리자), `cancelled`(구매자·관리자) |
| `paid` | 결제 완료. 주문 생성 시 상태 | `shipped`(관리자), `cancelled`(구매자·관리자) |
| `shipped` | 배송 중 | `done`(구매자 구매확정·관리자), `cancelled`(관리자) |
| `done` | 구매확정 | 없음 |
| `cancelled` | 취소 | 없음 |

관리자 화면은 `pending`·`paid`·`shipped` 사이의 변경 순서를 제한하지 않는다. 예를 들어 `paid`에서 바로 `done`으로 바꿀 수 있다.

- 취소: 재고, 쿠폰(`used_at`), 사용한 적립금을 복원한다.
- 구매확정: `(total_amount - shipping_fee)`의 1%(원 미만 버림)를 적립한다.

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
| `role` | `enum('customer', 'seller', 'admin')` | 불가 | `customer` | 역할. API 가입은 항상 `customer` |
| `created_at` | `datetime` | 불가 | 현재 시각 | 가입 시각 |

인덱스: UNIQUE `email`(email)

관리자 페이지 로그인은 이 테이블이 아니라 admin 서버의 `config.php` 계정을 쓴다. 회원 비밀번호는 fresh-shopapi의 `/root/set-password.sh 이메일`로 설정할 수 있다.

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
| `image_path` | `varchar(255)` | 허용 | — | 이미지 경로. 현재 실제 파일이 없어 화면은 분류 아이콘을 쓴다 |
| `created_at` | `datetime` | 불가 | 현재 시각 | 등록 시각 |

인덱스: `fk_products_category`(category_id), `fk_products_seller`(seller_id)

주문되었거나 장바구니에 담긴 상품은 FK 때문에 삭제할 수 없다.

### 4.4 `orders` — 주문

| 컬럼 | 타입 | NULL | 기본값 | 설명 |
|---|---|---|---|---|
| `id` **PK** | `int` | 불가 | 자동 증가 | 주문 번호 |
| `member_id` FK | `int` | 불가 | — | 주문 회원 → `members.id` |
| `receiver_name` | `varchar(100)` | 허용 | — | 받는 사람 |
| `receiver_phone` | `varchar(30)` | 허용 | — | 받는 사람 연락처 |
| `receiver_address` | `varchar(255)` | 허용 | — | 배송 주소 |
| `status` | `enum('pending', 'paid', 'shipped', 'done', 'cancelled')` | 불가 | `pending` | 주문 상태(3장 참고) |
| `payment_method` | `varchar(20)` | 불가 | `mock` | 결제 수단. 현재 `mock`(모의결제)만 사용 |
| `total_amount` | `int` | 불가 | `0` | 최종 결제 금액(원) |
| `created_at` | `datetime` | 불가 | 현재 시각 | 주문 시각 |
| `items_amount` | `int` | 허용 | — | 상품 금액 합계. Phase 2 이전 주문은 NULL |
| `shipping_fee` | `int` | 불가 | `0` | 배송비 |
| `coupon_discount` | `int` | 불가 | `0` | 쿠폰 할인액 |
| `points_used` | `int` | 불가 | `0` | 사용한 적립금 |
| `points_earned` | `int` | 불가 | `0` | 구매확정으로 적립된 금액 |
| `member_coupon_id` | `int` | 허용 | — | 사용한 `member_coupons.id`. FK 제약 없음 |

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

인덱스: `fk_oi_order`(order_id), `fk_oi_product`(product_id)

상품명은 저장하지 않는다. 상품명을 바꾸면 과거 주문에도 바뀐 이름이 보인다.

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
| `type` | `enum('fixed', 'percent')` | 불가 | — | `fixed` 정액(원), `percent` 정률(%) |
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

인덱스: `ix_addr_member`(member_id)

회원당 최대 10개, 기본 배송지 하나. 둘 다 API에서 관리한다.

## 5. 트랜잭션과 잠금

API의 새 쓰기 요청은 요청 하나를 한 트랜잭션으로 처리한다. 주문·취소·구매확정은 교착 상태를 막기 위해 아래 순서로 `FOR UPDATE` 잠금 또는 갱신을 한다. DB를 직접 다루는 코드를 추가할 때도 같은 순서를 지킨다.

1. `members` (해당 회원)
2. `orders` (해당 주문)
3. `products` (id 오름차순)

장바구니와 로그인·회원정보 API는 문장마다 자동 커밋된다.

## 6. 설치와 변경 이력

새 DB는 아래 순서로 만든다. `schema.sql`에는 2026-12-21 변경까지 들어 있으므로 그 마이그레이션은 다시 실행하지 않는다. `schema.sql`은 기존 테이블을 지우므로 운영 DB에서 실행하지 않는다.

1. `app/db/schema.sql`
2. `app/db/seed.sql`
3. `app/db/migrations/2026-12-22-phase2.sql`

| 날짜 | 파일 | 내용 |
|---|---|---|
| 2026-12-20 | `schema.sql` | 기본 테이블 6개 |
| 2026-12-21 | `migrations/2026-12-21-orders-shipping.sql` | 주문 배송 정보와 결제 수단 |
| 2026-12-22 | `migrations/2026-12-22-phase2.sql` | 할인가, 주문 금액 내역, 테이블 6개 추가 |
