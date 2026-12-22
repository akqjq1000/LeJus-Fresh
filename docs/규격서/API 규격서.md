# 신선마켓 API 규격서

> 버전 1.1 · 2026-12-22 · 배포된 소스와 격리 환경의 실제 응답을 기준으로 작성
> 함께 볼 문서: [DB 규격서](DB%20규격서.md)

## 1. 개요

| 항목 | 값 |
|---|---|
| 기본 주소 | `https://shop.fresh.com/api` (판매자센터는 `https://seller.fresh.com/api`도 같은 API로 연결) |
| 요청 경로 | 브라우저 → proxy → WAF → fresh-shopapi `172.16.120.13:8080` |
| 구현 | Java 8 서블릿, Tomcat 8.5 (`app/shop-api`) |
| 형식 | JSON, UTF-8 |
| 메서드 | 조회는 `GET`, 쓰기는 모두 `POST`. WAF가 `PUT`·`DELETE`를 403으로 막는다 |

### 1.1 인증

가입하거나 로그인하면 `JSESSIONID` 쿠키(`HttpOnly`)를 받고, 이후 요청에 이 쿠키를 보낸다. 30분 동안 요청이 없으면 세션이 끝난다. 표의 인증 열이 "필요"인 API는 로그인하지 않으면 401을 돌려준다. "판매자"인 API는 역할이 `seller`인 회원만 쓸 수 있고, 다른 역할이면 403이다. 역할은 요청마다 DB에서 확인한다.

### 1.2 요청 규칙

- `Content-Type: application/json`으로 JSON 객체를 보낸다.
- 한글 등 ASCII가 아닌 문자는 `\uXXXX`로 바꿔 보낸다. WAF의 JSON 처리 문제를 피하기 위한 규칙이며 현재 화면도 이렇게 보낸다.
- 본문 크기는 WAF에서 128KB까지, 6~12장 API에서는 100,000자까지 허용한다.

### 1.3 응답 규칙

- **값이 `NULL`인 필드는 응답에서 빠진다.** 예를 들어 할인하지 않는 상품에는 `original_price`가 없다.
- `claimed`, `used`, `valid`, `is_default`는 `true/false`가 아니라 `1/0`이다.
- 금액은 원 단위 정수다. 시각은 한국 시각 `YYYY-MM-DD HH:mm`이다.
- DB 컬럼에서 온 필드는 `snake_case`, 요청과 계산 결과는 대체로 `camelCase`다.

### 1.4 오류

오류는 아래 형식이다. 화면에는 `error` 문구를 그대로 보여 준다.

```jsonc
// 404
{
  "error": "찾을 수 없습니다"
}
```

| 코드 | 의미 |
|---|---|
| 400 | 입력값 오류 |
| 401 | 로그인 필요 또는 로그인 실패 |
| 403 | 권한 없음(API, JSON) 또는 WAF 차단(HTML) |
| 404 | 대상이 없음. 다른 회원의 주문·배송지·후기도 404 |
| 409 | 현재 상태와 충돌(재고 부족, 중복, 금액 변경, 처리할 수 없는 주문 상태) |
| 413 | 본문이 너무 큼 |
| 500 | 서버 오류 |

없는 주소는 Tomcat의 HTML 404를 돌려주므로, 응답을 해석하기 전에 `Content-Type`을 확인한다.

## 2. API 목록

| 메서드 | 경로 | 기능 | 인증 |
|---|---|---|---|
| GET | `/api/health` | 상태 확인 | — |
| POST | `/api/auth/register` | 회원가입 | — |
| POST | `/api/auth/login` | 로그인 | — |
| POST | `/api/auth/logout` | 로그아웃 | — |
| GET | `/api/auth/me` | 내 정보 | 필요 |
| POST | `/api/auth/profile` | 이름·연락처 변경 | 필요 |
| POST | `/api/auth/password` | 비밀번호 변경 | 필요 |
| GET | `/api/categories` | 분류 목록 | — |
| GET | `/api/products` | 상품 목록·검색 | — |
| GET | `/api/products/{id}` | 상품 상세 | — |
| GET | `/api/cart` | 장바구니 조회 | 필요 |
| POST | `/api/cart` | 장바구니 담기 | 필요 |
| POST | `/api/cart/{productId}` | 수량 변경·삭제 | 필요 |
| POST | `/api/orders/quote` | 주문 금액 계산 | 필요 |
| POST | `/api/orders` | 주문 생성 | 필요 |
| GET | `/api/orders` | 내 주문 목록 | 필요 |
| GET | `/api/orders/{id}` | 내 주문 상세 | 필요 |
| POST | `/api/orders/{id}/cancel` | 주문 취소 | 필요 |
| POST | `/api/orders/{id}/confirm` | 구매확정 | 필요 |
| GET | `/api/reviews?productId=` | 상품 후기 | — |
| GET | `/api/reviews/mine` | 후기 작성 대상과 내 후기 | 필요 |
| POST | `/api/reviews` | 후기 작성 | 필요 |
| POST | `/api/reviews/{id}/delete` | 후기 삭제 | 필요 |
| GET | `/api/wishlist` | 찜 목록 | 필요 |
| POST | `/api/wishlist` | 찜 추가·해제 | 필요 |
| GET | `/api/coupons` | 발급 중인 쿠폰 | — |
| GET | `/api/coupons/mine` | 보유 쿠폰 | 필요 |
| POST | `/api/coupons` | 쿠폰 받기 | 필요 |
| GET | `/api/points` | 적립금 잔액·내역 | 필요 |
| GET | `/api/addresses` | 배송지 목록 | 필요 |
| POST | `/api/addresses` | 배송지 추가 | 필요 |
| POST | `/api/addresses/{id}/default` | 기본 배송지 지정 | 필요 |
| POST | `/api/addresses/{id}/delete` | 배송지 삭제 | 필요 |
| GET | `/api/seller/products` | 내 판매 상품 목록 | 판매자 |
| POST | `/api/seller/products` | 상품 등록 | 판매자 |
| POST | `/api/seller/products/{id}` | 가격·재고 수정 | 판매자 |

아래 예시에서 목록은 첫 항목만 싣는다.

## 3. 상태·회원

### GET `/api/health`
DB까지 연결되면 200, 연결하지 못하면 500과 `"status":"degraded","db":"down"`을 돌려준다.

```jsonc
// 200
{
  "status": "ok",
  "db": "up"
}
```

### POST `/api/auth/register`

| 필드 | 타입 | 필수 | 규칙 |
|---|---|---|---|
| `email` | string | ✔ | 이메일 형식, 중복 불가 |
| `password` | string | ✔ | 4자 이상 |
| `name` | string | ✔ | 공백 불가 |
| `phone` | string | | |

가입과 동시에 로그인된다. 역할은 항상 `customer`다. 오류: 400 입력값, 409 이미 가입된 이메일

```jsonc
// 201
{
  "id": 3,
  "email": "hong@example.com",
  "name": "홍길동"
}
```

### POST `/api/auth/login`
요청: `email`, `password` (필수). 오류: 400 누락, 401 이메일 또는 비밀번호 불일치

```jsonc
// 200
{
  "id": 3,
  "name": "홍길동"
}
```

### POST `/api/auth/logout`
세션을 없앤다. 로그인하지 않은 상태에서도 200이다.

```jsonc
// 200
{
  "ok": true
}
```

### GET `/api/auth/me`

```jsonc
// 200
{
  "id": 3,
  "email": "hong@example.com",
  "name": "홍길동",
  "phone": "010-1234-5678",
  "role": "customer"
}
```

### POST `/api/auth/profile`
요청: `name`(필수, 100자 이하), `phone`(30자 이하, 생략하면 빈 값으로 저장). 오류: 400

```jsonc
// 200
{
  "ok": true
}
```

### POST `/api/auth/password`
요청: `current`(현재 비밀번호), `next`(새 비밀번호, 4자 이상). 오류: 400 현재 비밀번호 불일치 또는 길이 부족. 응답은 위와 같다.

## 4. 분류·상품

### GET `/api/categories`

```jsonc
// 200
[
  {
    "id": 1,
    "name": "채소",
    "slug": "vegetable"
  }
]
```

### GET `/api/products`

| 쿼리 | 설명 |
|---|---|
| `q` | 상품명 부분 일치 |
| `category` | 분류 slug (`vegetable`, `fruit`, `meat`, `seafood`) |
| `categoryId` | 분류 번호 |
| `minPrice`, `maxPrice` | 판매가 범위(원, 경계 포함) |
| `inStock=1` | 재고가 있는 상품만 |
| `onSale=1` | 할인 상품만 |
| `ids` | 상품 번호 목록(쉼표 구분, 앞에서 20개까지). 응답 순서는 `sort`를 따른다 |
| `sort` | `latest`(기본), `price_asc`, `price_desc`, `popular`(판매량), `rating`(평점), `reviews`(후기 수), `discount`(할인율) |

조건은 모두 AND로 결합한다. 숫자가 아닌 숫자 조건과 모르는 `sort` 값은 무시한다. 페이지 나누기는 없고 전체를 돌려준다.

```jsonc
// 200
[
  {
    "id": 10,
    "name": "생연어 400g",
    "description": "횟감용 노르웨이 생연어",
    "price": 18900,
    "original_price": 23900,
    "stock": 30,
    "image_path": "/img/salmon.jpg",
    "category_id": 4,
    "category_name": "수산",
    "category_slug": "seafood",
    "seller_id": 2,
    "rating": 0,
    "review_count": 0,
    "sales_count": 0
  }
]
```

| 필드 | 설명 |
|---|---|
| `price`, `original_price` | 판매가, 할인 전 가격(없으면 필드가 빠짐) |
| `rating`, `review_count` | 평균 별점(소수 첫째 자리), 후기 수. 후기가 없으면 0 |
| `sales_count` | 취소를 제외한 누적 판매 수량 |
| `image_path` | 이미지 경로. 현재 실제 파일은 없다 |

### GET `/api/products/{id}`
목록 항목과 같은 객체 하나를 돌려준다. 오류: 400 번호 형식, 404 없음

## 5. 장바구니

세 API 모두 처리 후의 장바구니 전체를 돌려준다. 비어 있으면 `[]`다.

```jsonc
// 200
[
  {
    "productId": 10,
    "name": "생연어 400g",
    "price": 18900,
    "original_price": 23900,
    "stock": 30,
    "quantity": 2,
    "category_slug": "seafood"
  }
]
```

| API | 요청 | 동작 | 오류 |
|---|---|---|---|
| GET `/api/cart` | — | 조회 | 401 |
| POST `/api/cart` | `productId`, `quantity`(1 이상) | 기존 수량에 더한다 | 400, 404 없는 상품, 409 재고 초과 |
| POST `/api/cart/{productId}` | `quantity` | 수량을 바꾼다. 0 이하면 삭제 | 400, 404, 409 |

## 6. 주문

### 6.1 금액 규칙

금액은 항상 서버가 DB 값으로 계산한다.

- 배송비: 상품 금액(할인 전)이 30,000원 이상이면 무료, 아니면 3,000원
- 쿠폰: 상품 금액이 `min_amount` 이상일 때 한 장. 정률은 원 미만을 버리고 `max_discount`까지만 할인
- 적립금: 잔액과 결제할 금액 안에서 사용. 결제할 금액보다 많이 보내면 그 금액으로 줄인다
- **결제 금액 = 상품 금액 − 쿠폰 할인 + 배송비 − 적립금**
- 구매확정 적립: (결제 금액 − 배송비)의 1%, 원 미만 버림

### 6.2 POST `/api/orders/quote`
저장하지 않고 금액만 계산한다.

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `items` | array | △ | `[{"productId":1,"quantity":2}]`. 같은 상품은 수량을 합친다 |
| `useCart` | boolean | △ | `true`면 장바구니 전체. `items`가 있으면 `items`를 쓴다 |
| `memberCouponId` | int | | 보유 쿠폰 번호(`/api/coupons/mine`의 `id`) |
| `points` | int | | 사용할 적립금 |

`items`와 `useCart` 중 하나는 필요하다.

```jsonc
// 200
{
  "items": [
    {
      "productId": 10,
      "name": "생연어 400g",
      "price": 18900,
      "quantity": 2
    }
  ],
  "itemsAmount": 37800,
  "shippingFee": 0,
  "couponDiscount": 3000,
  "pointsUsed": 0,
  "pointBalance": 0,
  "maxPoints": 0,
  "totalAmount": 34800
}
```

`maxPoints`는 이 주문에 쓸 수 있는 최대 적립금이다.

오류: 400 상품 없음·수량 오류·쿠폰 조건 미달·적립금 부족, 404 판매하지 않는 상품, 409 재고 부족·이미 사용한 쿠폰

### 6.3 POST `/api/orders`
`quote`의 필드에 아래를 더해 보낸다. 모의결제라서 바로 `paid` 상태가 된다.

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `receiverName` | string | ✔ | 100자 이하 |
| `receiverPhone` | string | ✔ | 30자 이하 |
| `receiverAddress` | string | ✔ | 255자 이하 |
| `expectedTotal` | int | | 화면에 표시한 금액. 서버 계산과 다르면 409. 보내는 것을 권장 |

성공하면 201이며 재고 차감, 쿠폰 사용, 적립금 차감이 함께 처리된다. `useCart`로 주문하면 주문한 상품을 장바구니에서 뺀다. `items`로 주문하면 장바구니는 그대로다.

```jsonc
// 201
{
  "orderId": 1,
  "totalAmount": 34800,
  "status": "paid"
}
```

### 6.4 GET `/api/orders`, GET `/api/orders/{id}`
목록은 최신순 배열, 상세는 객체 하나다. 상태 값은 [DB 규격서](DB%20규격서.md) 3장을 참고한다. Phase 2 이전 주문에는 `items_amount`가 없다.

```jsonc
// 200
{
  "id": 1,
  "receiver_name": "홍길동",
  "receiver_phone": "010-1234-5678",
  "receiver_address": "서울시 강남구 테스트로 1",
  "status": "paid",
  "payment_method": "mock",
  "total_amount": 34800,
  "items_amount": 37800,
  "shipping_fee": 0,
  "coupon_discount": 3000,
  "points_used": 0,
  "points_earned": 0,
  "created_at": "2026-12-22 23:45",
  "items": [
    {
      "productId": 10,
      "name": "생연어 400g",
      "quantity": 2,
      "unit_price": 18900
    }
  ]
}
```

### 6.5 POST `/api/orders/{id}/cancel`
`pending`·`paid` 주문만 취소한다. 재고, 쿠폰, 사용한 적립금을 복원한다. 본문은 `{}`. 오류: 404, 409 취소할 수 없는 상태

```jsonc
// 200
{
  "id": 2,
  "status": "cancelled"
}
```

### 6.6 POST `/api/orders/{id}/confirm`
`shipped` 주문만 구매확정한다. 본문은 `{}`. 오류: 404, 409 배송 중이 아님

```jsonc
// 200
{
  "id": 1,
  "status": "done",
  "pointsEarned": 348
}
```

## 7. 후기

### GET `/api/reviews?productId={id}`
최신순 100건까지 돌려준다. 작성자 이름은 일부를 가린다. 오류: 400 상품 번호 누락

```jsonc
// 200
[
  {
    "id": 1,
    "rating": 5,
    "content": "신선하고 맛있어요",
    "author": "홍*동",
    "created_at": "2026-12-22 23:45"
  }
]
```

### GET `/api/reviews/mine`
구매확정한 상품 목록이다. `reviewId`가 없으면 아직 후기를 쓰지 않은 상품이다.

```jsonc
// 200
[
  {
    "productId": 10,
    "name": "생연어 400g",
    "category_slug": "seafood",
    "reviewId": 1,
    "rating": 5,
    "content": "신선하고 맛있어요",
    "created_at": "2026-12-22 23:45"
  }
]
```

### POST `/api/reviews`
요청: `productId`, `rating`(1~5), `content`(5~1000자). 오류: 400, 403 구매확정하지 않은 상품, 409 이미 작성함

```jsonc
// 201
{
  "id": 1
}
```

### POST `/api/reviews/{id}/delete`
본문은 `{}`. 본인 후기만 지운다. 응답 `{"ok":true}`, 오류: 404

## 8. 찜

GET과 POST 모두 처리 후의 찜 목록(상품 객체 배열, 4장과 같음)을 최근 찜한 순으로 돌려준다.

POST `/api/wishlist` 요청: `productId`, `on`(`true` 추가, `false` 해제). 같은 요청을 반복해도 결과가 같다. 오류: 404 없는 상품

## 9. 쿠폰

### GET `/api/coupons`
현재 발급 중인 쿠폰이다. `claimed`는 로그인한 회원이 이미 받았는지를 나타내며 비로그인이면 0이다. `type`이 `percent`면 `value`는 %다.

```jsonc
// 200
[
  {
    "code": "WELCOME3000",
    "name": "첫 구매 3,000원 할인",
    "type": "fixed",
    "value": 3000,
    "min_amount": 20000,
    "ends_at": "2027-12-31",
    "claimed": 0
  }
]
```

### GET `/api/coupons/mine`
`id`가 주문에 쓰는 `memberCouponId`다. `used`가 0이고 `valid`가 1이면 쓸 수 있다.

```jsonc
// 200
[
  {
    "id": 1,
    "code": "WELCOME3000",
    "name": "첫 구매 3,000원 할인",
    "type": "fixed",
    "value": 3000,
    "min_amount": 20000,
    "ends_at": "2027-12-31",
    "used": 0,
    "valid": 1
  }
]
```

### POST `/api/coupons`
요청: `code`. 오류: 404 없거나 기간이 지난 쿠폰, 409 이미 받음

```jsonc
// 201
{
  "id": 1
}
```

## 10. 적립금

### GET `/api/points`
내역은 최신순 100건까지다. `amount`가 음수면 사용이다.

```jsonc
// 200
{
  "balance": 348,
  "history": [
    {
      "id": 1,
      "order_id": 1,
      "amount": 348,
      "reason": "구매확정 적립",
      "created_at": "2026-12-22 23:45"
    }
  ]
}
```

## 11. 배송지

네 API 모두 처리 후의 배송지 목록(기본 배송지가 먼저)을 돌려준다.

```jsonc
// 201
[
  {
    "id": 1,
    "label": "집",
    "receiver_name": "홍길동",
    "receiver_phone": "010-1234-5678",
    "receiver_address": "서울시 강남구 테스트로 1",
    "is_default": 1
  }
]
```

| API | 요청 | 동작 | 오류 |
|---|---|---|---|
| GET `/api/addresses` | — | 조회 | 401 |
| POST `/api/addresses` | `label`(50자), `receiverName`(100자), `receiverPhone`(30자), `receiverAddress`(255자) 필수, `isDefault` 선택 | 추가(201). 첫 배송지는 자동으로 기본이 된다 | 400, 409 10개 초과 |
| POST `/api/addresses/{id}/default` | `{}` | 기본 배송지로 지정 | 404 |
| POST `/api/addresses/{id}/delete` | `{}` | 삭제. 기본 배송지를 지우면 가장 최근 배송지가 기본이 된다 | 404 |

## 12. 판매자 상품

판매자센터 화면(`https://seller.fresh.com`)이 사용한다. `/api/auth/login`으로 로그인한 판매자만 쓸 수 있으며 **자기 상품만** 조회하고 수정한다. 판매자 번호는 로그인 세션에서 가져오므로 요청에 `sellerId`를 보내도 무시한다. 공통 오류: 401 로그인 필요, 403 판매자가 아님

### GET `/api/seller/products`

```jsonc
// 200
[
  {
    "id": 1,
    "name": "유기농 상추 300g",
    "description": "아삭한 국내산 유기농 상추",
    "price": 3500,
    "stock": 120,
    "category_id": 1,
    "category_name": "채소"
  }
]
```

### POST `/api/seller/products`
요청: `categoryId`, `name`(200자 이하), `price`(0 이상), `stock`(0 이상) 필수, `description`(5000자 이하) 선택. 성공하면 201. 오류: 400 입력값, 없는 분류

```jsonc
// 201
{
  "id": 11,
  "name": "시금치 200g",
  "price": 2500,
  "stock": 40
}
```

### POST `/api/seller/products/{id}`
요청: `price`, `stock` 중 하나 이상(0 이상). 하나라도 잘못되면 아무것도 바꾸지 않는다. 오류: 400, 404 없는 상품 또는 다른 판매자의 상품

```jsonc
// 200
{
  "id": 11,
  "updated": true
}
```

## 13. 알려진 제한

| 구분 | 내용 |
|---|---|
| 보안 | 회원·분류·장바구니 API와 상태 확인은 500 응답에 내부 오류 문구를 그대로 담는다(회원정보·비밀번호 변경 제외) |
| 보안 | 로그인 시 세션 번호를 새로 발급하지 않고, 로그인 실패 횟수를 제한하지 않는다 |
| 동작 | 가입·로그인·회원정보 변경 API에 빈 본문을 보내면 내용 없는 200을 돌려준다. 처리는 되지 않는다 |
| 기능 | 결제는 모의결제이며, 상품·주문 목록에 페이지 나누기가 없다 |

## 부록. 관리자 화면 요청

관리자 화면은 JSON API가 아니라 PHP 페이지(`https://admin.fresh.com/admin/`)이며 HTML을 돌려준다. 관리자 계정으로 로그인한 세션이 필요하고, 아래 POST는 폼 형식으로 `_csrf` 토큰을 함께 보낸다.

| 페이지 | `action` | 필드 | 동작 |
|---|---|---|---|
| `index.php` | — | — | 현황, 재고 30개 미만 상품, 최근 주문 5건 |
| `members.php` | — | — | 회원 목록 |
| `products.php` | `add` | `category_id`, `seller_id`, `name`, `description`, `price`, `stock` | 상품 등록 |
| `products.php` | `update` | `id`, `price`, `stock` | 가격·재고 수정 |
| `products.php` | `delete` | `id` | 상품 삭제. 주문·장바구니에 있으면 실패 |
| `orders.php` | `status` | `id`, `status` | 주문 상태 변경. 취소 시 복원, 완료 시 적립 |

## 변경 이력

| 날짜 | 내용 |
|---|---|
| 2026-12-20 | 상품·분류·판매자 API |
| 2026-12-21 | 회원·장바구니·주문 API |
| 2026-12-22 | 후기·찜·쿠폰·적립금·배송지, 주문 견적·취소·구매확정, 상품 필터·정렬 추가. 규격서 1.0 작성 |
| 2026-12-22 | 1.1: 판매자 API에 로그인·역할·소유 상품 확인 추가, `sellerId` 요청값 제거 |
