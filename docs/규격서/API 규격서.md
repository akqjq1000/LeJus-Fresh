# 신선마켓 API 규격서

> 버전 1.14 · 2026-12-23 · 운영에는 결제 키가 아직 없어 모의결제로 동작한다 · 소스와 격리 환경의 실제 응답을 기준으로 작성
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
- 본문은 100,000자까지 허용한다(장바구니 API 제외). 사진 업로드만 `multipart/form-data`를 쓰며 proxy에서 1MB까지 허용한다.
- WAF가 본문을 검사하므로 `select` 같은 SQL 단어가 든 글은 403(HTML)으로 막힐 수 있다. 비밀번호 항목(`password`, `current`, `next`)만 가입·로그인·비밀번호 변경·탈퇴 API에서 검사하지 않는다.

### 1.3 응답 규칙

- **값이 `NULL`인 필드는 응답에서 빠진다.** 예를 들어 할인하지 않는 상품에는 `original_price`가 없다.
- `claimed`, `used`, `valid`, `is_default`는 `true/false`가 아니라 `1/0`이다.
- `paused`, `blocked`, `seen`, `suspended`, `closed`, `on_sale`, `edited`, `secret`, `answered`, `mine`, `unread`, `shared`도 `1/0`이다.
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
| 409 | 현재 상태와 충돌(재고 부족, 판매 중지, 중복, 금액 변경, 처리할 수 없는 주문 상태) |
| 413 | 본문 또는 사진이 너무 큼 |
| 429 | 비밀번호를 여러 번 틀림. 15분 뒤 다시 시도(1.5) |
| 500 | 서버 오류 |
| 503 | 결제사나 배송 업체에 연결하지 못했거나 결제 연동이 꺼져 있음 |

### 1.5 로그인 시도 제한
로그인, 비밀번호 변경, 탈퇴에서 비밀번호를 틀린 횟수를 15분 단위로 센다. 한 접속 주소에서 한 계정 5번, 한 계정 전체 20번, 한 주소 전체 50번을 넘으면 맞는 비밀번호도 429로 거절한다. 성공하면 그 계정의 횟수를 지운다. 접속 주소는 `X-Forwarded-For`를 오른쪽부터 읽어 우리 proxy·WAF를 건너뛴 첫 주소다.

없는 주소는 Tomcat의 HTML 404를 돌려주므로, 응답을 해석하기 전에 `Content-Type`을 확인한다.

## 2. API 목록

| 메서드 | 경로 | 기능 | 인증 |
|---|---|---|---|
| GET | `/api/health` | 상태 확인 | — |
| GET | `/api/policies` | 약관·방침 목록 | — |
| GET | `/api/policies/{code}` | 약관·방침 하나 | — |
| POST | `/api/auth/check-email` | 이메일 사용 가능 확인 | — |
| POST | `/api/auth/register` | 회원가입 | — |
| POST | `/api/auth/login` | 로그인 | — |
| POST | `/api/auth/logout` | 로그아웃 | — |
| GET | `/api/auth/me` | 내 정보 | 필요 |
| POST | `/api/auth/profile` | 회원정보 변경 | 필요 |
| POST | `/api/auth/password` | 비밀번호 변경 | 필요 |
| POST | `/api/auth/agreements` | 약관 동의·철회 | 필요 |
| POST | `/api/auth/withdraw` | 회원 탈퇴 | 필요 |
| GET | `/api/categories` | 분류 목록 | — |
| GET | `/api/products` | 상품 목록·검색 | — |
| GET | `/api/products/{id}` | 상품 상세 | — |
| GET | `/api/images/{id}` | 상품 사진 | — |
| GET | `/api/questions?productId=` | 상품 문의 | — |
| GET | `/api/questions/mine` | 내 문의 | 필요 |
| POST | `/api/questions` | 문의 작성 | 필요 |
| POST | `/api/questions/{id}/update` | 문의 수정 | 필요 |
| POST | `/api/questions/{id}/delete` | 문의 삭제 | 필요 |
| GET | `/api/cart` | 장바구니 조회 | 필요 |
| POST | `/api/cart` | 장바구니 담기 | 필요 |
| POST | `/api/cart/{productId}` | 수량 변경·삭제 | 필요 |
| POST | `/api/orders/quote` | 주문 금액 계산 | 필요 |
| POST | `/api/orders` | 주문 생성 | 필요 |
| GET | `/api/orders` | 내 주문 목록 | 필요 |
| GET | `/api/orders/{id}` | 내 주문 상세 | 필요 |
| POST | `/api/orders/{id}/pay` | 결제하지 못한 주문 다시 결제 | 필요 |
| POST | `/api/payments/confirm` | 결제 승인 | 필요 |
| POST | `/api/orders/{id}/refund-quote` | 환불 금액 미리 계산 | 필요 |
| POST | `/api/orders/{id}/cancel` | 주문 취소(전체 또는 일부 상품) | 필요 |
| POST | `/api/orders/{id}/confirm` | 구매확정 | 필요 |
| POST | `/api/orders/{id}/return` | 반품 신청 | 필요 |
| POST | `/api/orders/{id}/return/withdraw` | 반품 철회 | 필요 |
| GET | `/api/reviews?productId=` | 상품 후기 | — |
| GET | `/api/reviews/mine` | 후기 작성 대상과 내 후기 | 필요 |
| POST | `/api/reviews` | 후기 작성 | 필요 |
| POST | `/api/reviews/{id}/update` | 후기 수정 | 필요 |
| POST | `/api/reviews/{id}/images` | 후기 사진 추가 | 필요 |
| GET | `/api/review-images/{id}` | 후기 사진 | — |
| POST | `/api/reviews/{id}/delete` | 후기 삭제 | 필요 |
| GET | `/api/notices` | 알림 목록 | 필요 |
| GET | `/api/notices/unread` | 읽지 않은 알림 수 | 필요 |
| POST | `/api/notices/read` | 알림 읽음 처리 | 필요 |
| GET | `/api/restock` | 신청한 재입고 알림 | 필요 |
| POST | `/api/restock` | 재입고 알림 신청·취소 | 필요 |
| GET | `/api/wishlist` | 찜 목록 | 필요 |
| POST | `/api/wishlist` | 찜 추가·해제 | 필요 |
| GET | `/api/coupons` | 발급 중인 쿠폰 | — |
| GET | `/api/coupons/mine` | 보유 쿠폰 | 필요 |
| POST | `/api/coupons` | 쿠폰 받기 | 필요 |
| GET | `/api/points` | 적립금 잔액·내역 | 필요 |
| GET | `/api/addresses` | 배송지 목록 | 필요 |
| POST | `/api/addresses` | 배송지 추가 | 필요 |
| POST | `/api/addresses/{id}/update` | 배송지 수정 | 필요 |
| POST | `/api/addresses/{id}/default` | 기본 배송지 지정 | 필요 |
| POST | `/api/addresses/{id}/delete` | 배송지 삭제 | 필요 |
| GET | `/api/seller/products` | 내 판매 상품 목록 | 판매자 |
| POST | `/api/seller/products` | 상품 등록 | 판매자 |
| POST | `/api/seller/products/{id}` | 상품 수정 | 판매자 |
| POST | `/api/seller/products/{id}/images` | 사진 추가 | 판매자 |
| POST | `/api/seller/products/{id}/images/{imageId}/main` | 대표 사진 지정 | 판매자 |
| POST | `/api/seller/products/{id}/images/{imageId}/delete` | 사진 삭제 | 판매자 |
| POST | `/api/seller/products/{id}/pause` · `/resume` | 판매 중지·재개 | 판매자 |
| POST | `/api/seller/products/{id}/review` | 관리자에게 확인 요청 | 판매자 |
| POST | `/api/seller/products/{id}/delete` | 상품 삭제 | 판매자 |
| GET | `/api/seller/products/{id}/logs` | 상품 변경 기록 | 판매자 |
| GET | `/api/seller/alerts` | 내 상품에 대한 관리자의 조치 | 판매자 |
| POST | `/api/seller/alerts` | 관리자의 조치를 읽음으로 표시 | 판매자 |
| GET | `/api/seller/summary` | 판매 현황 | 판매자 |
| POST | `/api/seller/close` | 판매 종료 | 판매자 |
| GET | `/api/seller-application` | 판매자 신청 상태와 사업자 정보 | 필요 |
| POST | `/api/seller-application` | 판매자 신청, 사업자 정보 변경 신청 | 필요 |
| POST | `/api/seller-application/cancel` | 심사 중인 신청 취소 | 필요 |
| GET | `/api/seller/orders` | 내 상품이 든 주문 | 판매자 |
| GET | `/api/seller/couriers` | 고를 수 있는 배송 업체 | 판매자 |
| POST | `/api/seller/orders/{id}/ship` | 배송 업체에 배송 요청 | 판매자 |
| POST | `/api/seller/orders/{id}/unship` | 배송 요청 취소 | 판매자 |
| GET | `/api/seller/reviews` | 내 상품의 후기 | 판매자 |
| POST | `/api/seller/reviews/{id}/reply` | 후기 답글 | 판매자 |
| GET | `/api/seller/questions` | 내 상품의 문의 | 판매자 |
| POST | `/api/seller/questions/{id}/answer` | 문의 답변 | 판매자 |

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

### GET `/api/policies`, GET `/api/policies/{code}`
현재 시행 중인 버전만 돌려준다. `kind`: `required`(필수 동의), `optional`(선택 동의), `notice`(고지). 목록은 배열, 코드를 지정하면 객체 하나다. 오류: 404 없는 코드

```jsonc
// 200
{
  "code": "age14",
  "version": "2026-12-22",
  "title": "만 14세 이상입니다",
  "kind": "required",
  "content": "만 14세 미만 아동은 법정대리인의 동의가 필요하여 가입할 수 없습니다.",
  "effective_at": "2026-12-22"
}
```

### POST `/api/auth/check-email`
요청: `email`. 오류: 400 형식

```jsonc
// 200
{
  "available": true
}
```

### POST `/api/auth/register`

| 필드 | 타입 | 필수 | 규칙 |
|---|---|---|---|
| `email` | string | ✔ | 이메일 형식, 중복 불가 |
| `password` | string | ✔ | 8~64자, 영문과 숫자 포함 |
| `name` | string | ✔ | 100자 이하 |
| `phone` | string | ✔ | 국내 번호. `010-1234-5678` 형식으로 저장 |
| `birthDate` | string | | `YYYY-MM-DD`, 만 14세 이상 |
| `agreements` | object | ✔ | `{"terms":true,"privacy_consent":true,"age14":true,"marketing":false}`. 필수 약관은 모두 `true` |
| `receiverPostcode`, `receiverAddress`, `receiverAddress2` | string | | 기본 배송지. 우편번호나 주소를 보내면 둘 다 필요 |

가입과 동시에 로그인되고, 동의 이력과 기본 배송지가 함께 저장된다. 역할은 항상 `customer`다. 오류: 400 입력값, 409 이미 가입된 이메일

```jsonc
// 201
{
  "id": 67,
  "email": "hong@example.com",
  "name": "홍길동"
}
```

### POST `/api/auth/login`
요청: `email`, `password` (필수). 오류: 400 누락, 401 이메일 또는 비밀번호 불일치, 429(1.5)

```jsonc
// 200
{
  "id": 67,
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
로그인은 30분 동안 요청이 없으면 끝나고 그 뒤에는 401을 받는다. `sessionSeconds`(1800)가 그 시간이며 화면이 자동 로그아웃에 쓴다(조작이 없는 시간을 재서 이 시간이 되면 `/auth/logout`을 부른다). 401을 받은 요청은 처리되지 않았으므로 다시 로그인한 뒤 그대로 다시 보내도 된다. `agreed`가 `false`면 필수 약관의 현재 버전에 동의하지 않은 회원이다. 화면은 약관 동의 화면을 먼저 보여 준다. 서버가 다른 API를 막지는 않는다.

```jsonc
// 200
{
  "id": 67,
  "email": "hong@example.com",
  "name": "홍길동",
  "phone": "010-1234-5678",
  "role": "customer",
  "birth_date": "1990-05-05",
  "created_at": "2026-12-23 00:15",
  "agreed": true,
  "marketing": false,
  "sessionSeconds": 1800
}
```

### POST `/api/auth/profile`
요청: `name`, `phone` 필수, `birthDate` 선택(생략하면 지움). 규칙은 가입과 같다. 응답은 `me`와 같다. 오류: 400

```jsonc
// 200
{
  "id": 67,
  "email": "hong@example.com",
  "name": "홍길동",
  "phone": "010-1234-5678",
  "role": "customer",
  "created_at": "2026-12-23 00:15",
  "agreed": true,
  "marketing": false,
  "sessionSeconds": 1800
}
```

### POST `/api/auth/password`
요청: `current`(현재 비밀번호), `next`(새 비밀번호, 가입과 같은 규칙). 응답 `{"ok":true}`. 오류: 400, 429

### POST `/api/auth/agreements`
요청: `agreements`(바꿀 항목만). 필수 약관은 철회할 수 없고, 처리 후에도 빠진 필수 약관이 있으면 400이다. 응답은 `me`와 같다.

### POST `/api/auth/withdraw`
요청: `password`. 회원정보를 익명으로 바꾸고 배송지·찜·장바구니·알림·재입고 신청과 승인되지 않은 판매자 신청을 지운다. 주문 기록은 남긴다. 다른 기기의 로그인도 무효가 된다. 응답 `{"ok":true}`. 오류: 400 비밀번호 불일치, 403 판매자·관리자(판매자는 판매를 종료한 뒤 탈퇴한다), 409 진행 중인 주문이나 반품이 있음, 429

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
판매자나 관리자가 중지한 상품과 정지된 판매자의 상품은 나오지 않는다.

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
    "stock": 28,
    "image_path": "/img/salmon.jpg",
    "image_id": 12,
    "category_id": 4,
    "on_sale": 1,
    "category_name": "수산",
    "category_slug": "seafood",
    "seller_id": 2,
    "rating": 0,
    "review_count": 0,
    "sales_count": 2
  }
]
```

| 필드 | 설명 |
|---|---|
| `price`, `original_price` | 판매가, 할인 전 가격(없으면 필드가 빠짐) |
| `rating`, `review_count` | 평균 별점(소수 첫째 자리), 후기 수. 후기가 없으면 0 |
| `sales_count` | 결제 대기·취소·반품과 환불한 수량을 제외한 누적 판매 수량 |
| `on_sale` | 살 수 있으면 1. 목록에서는 항상 1 |
| `image_id` | 대표 사진 번호(없으면 필드가 빠짐). 주소는 `/api/images/{image_id}` |
| `image_path` | 쓰지 않음 |

### GET `/api/products/{id}`
판매자가 중지했거나 판매자가 정지된 상품은 `on_sale`이 0이고, 관리자가 중지한 상품은 404다. 중지한 상품을 장바구니에 담거나 주문·견적·재입고 알림을 요청하면 409다. 장바구니와 찜 목록에도 `on_sale`이 나온다.

목록 항목에 `images`(사진 번호, 첫 번째가 대표), `details`, `seller_name`(상호), `question_count`를 더한 객체다. 사업자 정보를 등록한 판매자면 `seller`(`name`, `owner_name`, `biz_no`, `mail_order_no`, `phone`, `postcode`, `address`, `address2`)가 있다. `details`에는 `origin`, `volume`, `producer`, `storage_method`, `shelf_life`, `allergy`, `detail` 중 입력한 것만 있다. 오류: 400 번호 형식, 404 없음

```jsonc
// 200
{
  "id": 10,
  "name": "생연어 400g",
  "description": "횟감용 노르웨이 생연어",
  "price": 18900,
  "original_price": 23900,
  "stock": 28,
  "image_path": "/img/salmon.jpg",
  "image_id": 12,
  "category_id": 4,
  "on_sale": 1,
  "category_name": "수산",
  "category_slug": "seafood",
  "seller_id": 2,
  "rating": 0,
  "review_count": 0,
  "sales_count": 2,
  "images": [
    12
  ],
  "details": {
    "origin": "노르웨이산",
    "volume": "400g",
    "storage_method": "냉장 보관(0~5℃)"
  },
  "seller_name": "박판매",
  "question_count": 0
}
```

### GET `/api/images/{id}`
`image/jpeg`를 돌려준다. 사진은 바뀌지 않으므로 1년 동안 캐시한다. 오류: 404

### GET `/api/questions?productId={id}`
최신순 100건이다. 다른 사람의 비밀글은 `content`와 `answer`가 빠지고 `answered`로 답변 여부만 알 수 있다. `mine`이 1이면 내 글이다. `kind`는 문의 유형으로 `product`(상품), `delivery`(배송), `stock`(재입고), `etc`(기타) 중 하나다. 답변이 있으면 `answered_at`이, 내용까지 볼 수 있으면 `answer`도 더 있다. 작성자가 탈퇴했으면 `author`는 "탈퇴한 회원"이다(후기도 같다). 오류: 400 상품 번호 누락

```jsonc
// 200
[
  {
    "id": 11,
    "kind": "product",
    "content": "횟감으로 먹어도 되나요?",
    "secret": 1,
    "answered": 0,
    "mine": 1,
    "author": "홍*동",
    "created_at": "2026-12-23 00:15"
  }
]
```

### GET `/api/questions/mine`
내가 쓴 문의 전체를 최신순으로 돌려준다. 답변이 있으면 `answer`와 `answered_at`, 상품 사진이 있으면 `image_id`가 더 있다.

```jsonc
// 200
[
  {
    "id": 11,
    "productId": 10,
    "name": "생연어 400g",
    "category_slug": "seafood",
    "kind": "product",
    "content": "횟감으로 먹어도 되나요?",
    "secret": 1,
    "created_at": "2026-12-23 00:15"
  }
]
```

### POST `/api/questions`, POST `/api/questions/{id}/update`, POST `/api/questions/{id}/delete`
작성: `productId`, `kind`(선택, 기본 `product`), `content`(5~1000자), `secret`(선택). 성공하면 201과 `id`. 수정: `kind`, `content`, `secret`을 모두 새 값으로 바꾼다. `kind`를 빼면 `product`, `secret`을 빼면 공개가 된다. 삭제: `{}`. 둘 다 본인 글이며 답변 전일 때만 되고 응답은 `{"ok":true}`다. 오류: 400, 404, 409 답변이 등록됨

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
    "stock": 28,
    "on_sale": 1,
    "quantity": 2,
    "category_slug": "seafood",
    "image_id": 12
  }
]
```

| API | 요청 | 동작 | 오류 |
|---|---|---|---|
| GET `/api/cart` | — | 조회 | 401 |
| POST `/api/cart` | `productId`, `quantity`(1 이상) | 기존 수량에 더한다 | 400, 404 없는 상품, 409 재고 초과·판매 중지 |
| POST `/api/cart/{productId}` | `quantity` | 수량을 바꾼다. 0 이하면 삭제 | 400, 404, 409 재고 초과·판매 중지 |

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
  "totalAmount": 34800,
  "payMode": "toss" // 결제 키가 없으면 "mock"
}
```

`maxPoints`는 이 주문에 쓸 수 있는 최대 적립금이다.

오류: 400 상품 없음·수량 오류·쿠폰 조건 미달·적립금 부족, 404 없는 상품, 409 재고 부족·판매 중지·이미 사용한 쿠폰. 수량은 상품마다 100,000개, 상품 금액은 10억 원까지다

### 6.3 POST `/api/orders`
`quote`의 필드에 아래를 더해 보낸다. 결과는 결제 방식에 따라 다르다.

| 경우 | `status` | `payment_method` |
|---|---|---|
| 결제 키가 등록됨 | `pending`. 응답의 `payment`로 결제창을 연다(6.7) | `toss` |
| 결제 키가 등록됐고 할인으로 0원 | `paid` | `free` |
| 결제 키가 없음 | `paid` | `mock` |

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `receiverName` | string | ✔ | 100자 이하 |
| `receiverPhone` | string | ✔ | 국내 번호 |
| `receiverPostcode` | string | ✔ | 숫자 5자리 |
| `receiverAddress` | string | ✔ | 5~255자 |
| `receiverAddress2` | string | | 상세주소, 100자 이하 |
| `deliveryNote` | string | | 배송 요청사항, 100자 이하 |
| `agree` | boolean | ✔ | 주문 내용 확인과 결제 동의. `true`가 아니면 400 |
| `expectedTotal` | int | | 화면에 표시한 금액. 서버 계산과 다르면 409. 보내는 것을 권장 |

성공하면 201이며 재고 차감, 쿠폰 사용, 적립금 차감이 함께 처리된다. `useCart`로 주문하면 주문한 상품을 장바구니에서 뺀다(`pending`이면 승인된 뒤에 뺀다). `items`로 주문하면 장바구니는 그대로다.

```jsonc
// 201
{
  "orderId": 48,
  "totalAmount": 34800,
  "status": "pending",
  "payment": { // pending일 때만
    "clientKey": "test_ck_...",
    "pgOrderId": "FM0f3c...", // 결제사에 보내는 주문번호. 시도마다 새로 만든다
    "amount": 34800,
    "orderName": "생연어 400g"
  }
}
```

결제 오류: 400 결제 금액이 1~99원, 409 결제하지 않은 주문이 5건 이상

### 6.4 GET `/api/orders`, GET `/api/orders/{id}`
목록은 최신순 배열, 상세는 객체 하나다. 상태 값은 [DB 규격서](DB%20규격서.md) 3장을 참고한다. Phase 2 이전 주문에는 `items_amount`가 없다.

```jsonc
// 200
{
  "id": 48,
  "receiver_name": "홍길동",
  "receiver_phone": "010-1234-5678",
  "receiver_postcode": "06236",
  "receiver_address": "서울시 강남구 테스트로 1",
  "receiver_address2": "101호",
  "delivery_note": "문 앞에 놓아 주세요",
  "status": "paid",
  "payment_method": "mock",
  "total_amount": 34800,
  "items_amount": 37800,
  "shipping_fee": 0,
  "coupon_discount": 3000,
  "points_used": 0,
  "points_earned": 0,
  "created_at": "2026-12-23 00:15",
  "items": [
    {
      "productId": 10,
      "name": "생연어 400g",
      "quantity": 2,
      "refunded_qty": 0, // 환불한 수량
      "unit_price": 18900,
      "category_slug": "seafood",
      "image_id": 12
    }
  ],
  "refunded_amount": 0, // 지금까지 환불한 현금
  "refunds": [], // 환불 내역. 최근 것부터(아래 설명)
  "earnable": 348, // 지금 구매확정하면 받을 적립금. paid·preparing·shipped에만 있다
  "cancelable": true, // 구매자가 지금 취소할 수 있는지
  "payment": { // 최근 결제 시도. 모의결제와 0원 주문은 이 항목이 없다
    "status": "done", // DB 규격서 4.18
    "method": "토스페이",
    "partial_ok": 1, // 0이면 일부만 환불할 수 없는 결제
    "approved_at": "2026-12-23 00:16" // 거절되면 fail_message, 취소하면 canceled_at이 있다
  },
  "shipment": { // 최근 배송. 요청하지 않았거나 연동 전 주문은 이 항목이 없다
    "status": "out", // DB 규격서 4.25
    "courier": "QuickArrival",
    "tracking_no": "222196074539",
    // reason: 배송 실패·접수 거절일 때만 있는 사유 코드
    "updated_at": "2026-12-24 09:10",
    "history": [ // 이 배송의 이력. 오래된 것부터
      { "status": "received", "at": "2026-12-23 18:02" },
      { "status": "out", "at": "2026-12-24 09:10" }
    ]
  },
  "returnable": false, // 지금 반품을 신청할 수 있는지
  "return_request": { // 최근 반품. 없으면 이 항목이 없다
    "status": "collecting", // DB 규격서 4.20
    "reason": "damaged",
    "detail": "포장이 터져 있었어요",
    "admin_note": "내일 택배 기사가 방문합니다",
    "items": [ { "productId": 10, "name": "생연어 400g", "quantity": 1 } ], // 신청한 상품
    "created_at": "2026-12-25 10:00",
    "updated_at": "2026-12-25 11:30"
  }
}
```

`refunds`의 한 건: `{"kind":"cancel","status":"done","amount":13500,"points":0,"shipping_fee":0,"return_fee":0,"at":"2026-12-23 17:10","items":[{"productId":10,"name":"생연어 400g","quantity":1}]}`. `kind`는 `cancel`·`return`, `status`는 [DB 규격서](DB%20규격서.md) 4.34를 따른다. `amount`는 배송비(`shipping_fee`)를 더하고 반품 배송비(`return_fee`)를 뺀 현금이다.

### 6.5 취소와 환불 금액
환불 금액은 항상 서버가 계산한다. 주문할 때 쿠폰 할인과 적립금을 상품 금액에 비례해 나눠 두고, 환불하는 수량만큼 돌려준다. 배송비와 쿠폰은 남은 상품을 모두 환불할 때만 돌려준다.

**POST `/api/orders/{id}/refund-quote`** — 환불하지 않고 금액만 계산한다. 본문 `{"items":[{"productId":10,"quantity":1}],"reason":"changed"}`. `items`가 없으면 남은 상품 전체, `reason`이 있으면 반품으로 계산한다.

```jsonc
// 200
{
  "amount": 10500,         // 돌려받을 현금
  "points": 0,             // 돌려받을 적립금
  "shippingFee": 0,        // amount에 포함한 주문 배송비
  "returnFee": 3000,       // amount에서 뺀 반품 배송비. 단순 변심(changed)만
  "couponRestored": false, // 쿠폰을 돌려주는지
  "last": false,           // 남은 상품을 모두 환불하는지
  "seq": 0                 // 이 주문의 환불 횟수. 취소·반품 요청에 그대로 보낸다
}
```

오류: 400 남은 수량보다 많음·주문에 없는 상품·잘못된 수량, 404, 409 결제 대기 주문·환불할 상품이 없음·일부만 환불할 수 없는 결제

**POST `/api/orders/{id}/cancel`** — `pending`·`paid` 주문만 취소한다. 본문 `{"items":[…],"expectedAmount":13500,"seq":0}`. `items`가 없으면 남은 상품 전체이고 본문 `{}`도 된다. `items`를 보내면 `seq`가 꼭 있어야 한다. `expectedAmount`나 `seq`가 지금과 다르면 409이며 환불하지 않는다.

| 응답 | 뜻 |
|---|---|
| 200 `{"id":49,"status":"cancelled"}` | 전부 취소됨. 재고, 쿠폰, 남은 적립금을 복원 |
| 200 `{"id":49,"status":"partial"}` | 고른 상품만 취소됨. 주문은 `paid`로 남고 그 상품의 재고와 적립금만 복원 |
| 202 `{"id":49,"status":"canceling"}` | 결제사 응답을 받지 못함. 서버가 1분마다 확인해 끝낸다 |

오류: 400, 404, 409 취소할 수 없는 상태(배송 준비중부터)·결제 처리 중·금액이 바뀜·결제사가 거절, 503 결제 연동이 꺼져 환불할 수 없음

### 6.6 POST `/api/orders/{id}/confirm`
`shipped` 주문만 구매확정한다. 본문은 `{}`. 오류: 404, 409 배송 중이 아님·반품 진행 중

```jsonc
// 200
{
  "id": 48,
  "status": "done",
  "pointsEarned": 348
}
```

### 6.7 결제

1. `POST /api/orders`의 `payment`로 토스페이먼츠 결제창을 연다. 구매자 이름과 연락처는 보내지 않는다.
2. 결제창은 `https://shop.fresh.com/?paymentKey=…&orderId=…&amount=…`로 돌아온다.
3. 화면이 그 값으로 승인 API를 부른다. 인증 후 10분이 지나면 승인되지 않는다.

**POST `/api/payments/confirm`** — `{"paymentKey":"…","orderId":"FM0f3c…","amount":34800}`. 같은 값으로 다시 불러도 한 번만 승인하고 같은 결과를 준다.

| 응답 | 뜻 |
|---|---|
| 200 `{"orderId":48,"status":"paid"}` | 승인됨 |
| 202 `{"orderId":48,"status":"checking"}` | 결과 확인 중. 다시 결제하지 말고 같은 요청으로 다시 묻는다 |
| 402 `{"orderId":48,"status":"failed","error":"…"}` | 결제사가 거절. 주문은 `pending`이라 다시 결제할 수 있다 |
| 400 / 404 / 409 | 금액 불일치 / 내 주문이 아님 / 이미 끝났거나 시간이 지난 결제 |

**POST `/api/orders/{id}/pay`** — 본문 `{}`. 새 결제 시도를 만들고 `{"orderId":48,"status":"pending","payment":{…}}`를 준다. 이전 시도는 쓸 수 없게 된다. 오류: 404, 409 결제를 기다리는 주문이 아님·결과 확인 중·주문 후 2시간 지남, 503 결제 연동이 꺼짐

마지막 결제 시도에서 45분이 지난 미결제 주문은 자동으로 취소된다.

**POST `/api/internal/orders/{id}/cancel`** — 관리자 서버(`172.16.120.14`) 전용. 배송 준비중·배송중인 주문도 취소하며, 이때 QuickArrival의 배송을 먼저 취소한다. 기사가 출발했거나 배송이 끝났으면 409, 배송사의 응답을 받지 못하면 503이고 주문은 그대로 남는다. 다른 주소에서 부르면 403이고 WAF에서도 막는다. 응답은 6.5와 같다.

**POST `/api/internal/orders/{id}/unship`** — 관리자 서버 전용. 배송을 취소하고 주문을 `paid`로 되돌린다. 오류: 409 배송 준비중·배송중이 아님·이미 출발함, 503 배송사의 응답을 받지 못함

### 6.8 반품
상품과 수량을 골라 반품한다. `shipped`이거나 구매확정 후 7일 안인 주문만, 주문마다 3번까지 신청할 수 있다.

**POST `/api/orders/{id}/return`** — `reason`(`damaged` 파손, `wrong` 다른 상품, `quality` 품질, `changed` 단순 변심), `detail`(500자까지. `changed`가 아니면 5자 이상), `items`, `expectedAmount`, `seq`(6.5와 같다). 응답 201 `{"id":48,"status":"requested","amount":10500,"points":0}`. 단순 변심이면 반품 배송비 3,000원을 뺀다. 환불할 현금이 그보다 적으면 그 현금까지만 뺀다. 일부만 환불할 수 없는 결제는 전체만 반품할 수 있고 반품 배송비를 빼지 않는다. 오류: 400, 404, 409 신청할 수 없는 상태·기간 지남·이미 진행 중·횟수 초과·금액이 바뀜

**POST `/api/orders/{id}/return/withdraw`** — 본문 `{}`. 관리자가 승인하기 전에만 철회한다. 오류: 404, 409

**POST `/api/internal/orders/{id}/refund`** — 관리자 서버 전용. 회수 중인 반품에서 신청한 상품만 환불한다. 200 `{"id":48,"status":"returned"}`(남은 상품 없음. 주문이 `returned`로 바뀐다) 또는 `{"id":48,"status":"partial"}`(주문 상태는 그대로), 두 응답 모두 `amount`와 `points`가 함께 온다. 202 `{"id":48,"status":"refunding"}`(결제사 응답을 받지 못해 1분마다 확인), 409 회수 중이 아님·결제사가 거절(회수 중으로 남는다), 503 결제 연동이 꺼짐

## 7. 후기

### GET `/api/reviews?productId={id}`
최신순 100건까지 돌려준다. 작성자 이름은 일부를 가린다. `edited`가 1이면 고친 후기다. 판매자 답글이 있으면 `reply`와 `replied_at`이 더 있다. 오류: 400 상품 번호 누락

```jsonc
// 200
[
  {
    "id": 6,
    "rating": 5,
    "content": "신선하고 맛있어요",
    "edited": 0,
    "images": [
      3
    ],
    "author": "홍*동",
    "created_at": "2026-12-23 00:15"
  }
]
```

### GET `/api/reviews/mine`
구매확정한 상품을 최근 주문순으로 돌려준다. 반품한 상품은 후기를 쓴 것만 나온다. `reviewId`가 없으면 아직 후기를 쓰지 않은 상품이다. `edited`, `reply`, `replied_at`은 상품 후기 조회와 같다. 상품 사진이 있으면 `image_id`가 더 있다.

```jsonc
// 200
[
  {
    "productId": 10,
    "name": "생연어 400g",
    "category_slug": "seafood",
    "reviewId": 6,
    "rating": 5,
    "content": "신선하고 맛있어요",
    "edited": 0,
    "images": [
      3
    ],
    "created_at": "2026-12-23 00:15"
  }
]
```

### POST `/api/reviews`
요청: `productId`, `rating`(1~5), `content`(5~1000자). 오류: 400, 403 구매확정하지 않은 상품, 409 이미 작성함

```jsonc
// 201
{
  "id": 6
}
```

### POST `/api/reviews/{id}/update`
요청: `rating`, `content`, `removeImages`(선택, 지울 사진 번호 배열, 3개까지). 본인 후기만 고친다. 새 사진은 아래 API로 따로 올린다. 판매자 답글은 그대로 남는다. 응답 `{"id":6}`. 오류: 400, 404

### POST `/api/reviews/{id}/images`
`multipart/form-data`의 `file` 한 장(JPG·PNG, 5MB까지. proxy를 거치면 1MB까지). 본인 후기에 3장까지 붙인다. 서버가 긴 변 1200px JPEG로 다시 저장한다. 응답 201 `{"id":3}`. 오류: 400 사진이 아님, 404 본인 후기가 아님, 409 3장 초과, 413

후기 조회 응답의 `images`는 사진 번호 배열이며 `GET /api/review-images/{번호}`로 읽는다.

### POST `/api/reviews/{id}/delete`
본문은 `{}`. 본인 후기만 지운다. 응답 `{"ok":true}`, 오류: 404

### 알림과 재입고
- `GET /api/notices`: 최근 50건. `id`, `title`, `link`(화면 주소 `#/…`), `unread`(1/0), `created_at`, `items`(상품 종류 수). 주문 알림이면 `orderId`, 첫 상품의 `name`·`category_slug`·`image_id`가 더 있다. `link`는 주문 `#/orders/{번호}`, 문의 답변 `#/my/questions/{번호}`, 후기 답글 `#/my/reviews/{번호}`, 재입고 `#/product/{번호}`, 판매자 심사 `#/my/seller`다. 90일이 지나면 지운다
- `GET /api/notices/unread`: `{"unread":2}`
- `POST /api/notices/read`: `{"upTo":15}`. 그 번호까지 읽음으로 바꾸고 남은 수를 돌려준다
- `GET /api/restock`: `[{"productId":9,"name":"완도 활전복 5미"}]`
- `POST /api/restock`: `{"productId":9,"on":true}`. 응답은 위 목록과 같다. 회원당 50개까지. 재고가 생기면 1분 안에 알림함으로 한 번 보내고 신청을 지운다. 오류: 404 없는 상품, 409 지금 살 수 있는 상품·판매 중지·개수 초과

## 8. 찜

GET과 POST 모두 처리 후의 찜 목록(4장의 상품 목록과 같은 객체. 중지한 상품도 `on_sale` 0으로 나온다)을 최근 찜한 순으로 돌려준다.

POST `/api/wishlist` 요청: `productId`, `on`(`true` 추가, `false` 해제). 같은 요청을 반복해도 결과가 같다. 오류: 404 없는 상품·관리자가 중지한 상품

## 9. 쿠폰

### GET `/api/coupons`
현재 발급 중인 쿠폰이다. `claimed`는 로그인한 회원이 이미 받았는지를 나타내며 비로그인이면 0이다. `type`이 `percent`면 `value`는 %다. 할인 한도가 있으면 `max_discount`가 더 있다.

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
    "id": 10,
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
  "id": 10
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
      "id": 13,
      "order_id": 48,
      "amount": 348,
      "reason": "구매확정 적립",
      "created_at": "2026-12-23 00:15"
    }
  ]
}
```

## 11. 배송지

다섯 API 모두 처리 후의 배송지 목록(기본 배송지가 먼저)을 돌려준다.

```jsonc
// 201
[
  {
    "id": 23,
    "label": "집",
    "receiver_name": "홍길동",
    "receiver_phone": "010-1234-5678",
    "receiver_postcode": "06236",
    "receiver_address": "서울시 강남구 테스트로 1",
    "receiver_address2": "101호",
    "is_default": 1
  }
]
```

| API | 요청 | 동작 | 오류 |
|---|---|---|---|
| GET `/api/addresses` | — | 조회 | 401 |
| POST `/api/addresses` | `label`(50자), `receiverName`(100자), `receiverPhone`, `receiverPostcode`(숫자 5자리), `receiverAddress`(5~255자) 필수, `receiverAddress2`(100자), `isDefault` 선택 | 추가(201). 첫 배송지는 자동으로 기본이 된다. 받는 분·연락처·우편번호·주소·상세주소가 모두 같은 배송지가 있으면 새로 만들지 않고 200 | 400, 409 10개 초과 |
| POST `/api/addresses/{id}/update` | 추가와 같음 | 수정. `isDefault`가 `true`면 기본으로 바꾼다. `false`여도 기본이 풀리지는 않는다 | 400, 404 |
| POST `/api/addresses/{id}/default` | `{}` | 기본 배송지로 지정 | 404 |
| POST `/api/addresses/{id}/delete` | `{}` | 삭제. 기본 배송지를 지우면 가장 최근 배송지가 기본이 된다 | 404 |

## 12. 판매자

판매자센터 화면(`https://seller.fresh.com`)이 사용한다. `/api/auth/login`으로 로그인한 판매자만 쓸 수 있으며 **자기 상품만** 조회하고 수정한다. 판매자 번호는 로그인 세션에서 가져오므로 요청에 `sellerId`를 보내도 무시한다. 공통 오류: 401 로그인 필요, 403 판매자가 아님. 정지된 판매자는 상품 등록·수정·사진·재개·확인 요청·삭제가 409이고, 판매 중지와 주문 배송, 답변은 할 수 있다

### GET `/api/seller/products`
내 상품 전체를 번호순으로 돌려준다. 상품정보 고시와 상세 설명은 `origin`, `volume`, `producer`, `storage_method`, `shelf_life`, `allergy`, `detail`이며 입력한 것만 있다. 관리자의 요청이 있으면 `admin_note`, 확인을 요청했으면 `review_at`이 더 있다.

```jsonc
// 200
[
  {
    "id": 20,
    "name": "시금치 200g",
    "description": "국산",
    "price": 2300,
    "original_price": 3000,
    "stock": 40,
    "category_id": 1,
    "category_name": "채소",
    "category_slug": "vegetable",
    "paused": 0,
    "blocked": 0,
    "sales_count": 3,
    "origin": "국내산",
    "volume": "200g",
    "images": [
      21
    ]
  }
]
```

### POST `/api/seller/products`
요청: `categoryId`, `name`(200자 이하), `price`(0 이상), `stock`(0 이상)과 상품정보 고시 6개 필수. 성공하면 201. 오류: 400 입력값, 없는 분류

| 항목 | 필수 | 설명 |
|---|---|---|
| `volume`, `origin`, `producer` | 필수 | 용량·원산지·생산자, 각 100자 |
| `storageMethod`, `shelfLife`, `allergy` | 필수 | 보관방법·소비기한·알레르기, 각 200자. 없으면 "해당 없음"으로 적는다 |
| `description` | 선택 | 한 줄 소개, 5000자 |
| `originalPrice` | 선택 | 할인 전 가격. 판매가보다 높아야 한다. 0이면 할인 해제 |
| `detail` | 선택 | 상세 설명, 5000자 |

```jsonc
// 201
{
  "id": 20,
  "name": "시금치 200g",
  "price": 2500,
  "stock": 40
}
```

### POST `/api/seller/products/{id}`
요청: 등록의 필드 중 바꿀 것만(`categoryId` 포함). 상세정보에 빈 값을 보내면 지운다. 하나라도 잘못되면 아무것도 바꾸지 않는다. 오류: 400, 404 없는 상품 또는 다른 판매자의 상품

```jsonc
// 200
{
  "id": 20,
  "updated": true
}
```

### 판매 중지·재개·확인 요청·삭제
성공하면 `{"id":20,"ok":true}`다. 남의 상품은 404다.

| 경로 (`/api/seller/products/{id}` 뒤) | 요청 | 409 |
|---|---|---|
| `/pause`, `/resume` | `{}` | 이미 그 상태임. 관리자의 중지는 `resume`으로 풀리지 않는다 |
| `/review` | `{"message":"고쳤습니다"}` (선택, 300자) | 관리자의 요청이 없거나 이미 확인을 요청함 |
| `/delete` | `{}` | 주문 내역이 있거나 관리자가 중지함 |

### GET `/api/seller/products/{id}/logs` · GET `/api/seller/alerts`
최신순 50건이다. 기록은 담당한 기간의 것만, 알림은 관리자가 한 일만 나온다. `changes`는 JSON 문자열이다. `POST /api/seller/alerts`에 `{"upTo":31}`을 보내면 그 번호까지 읽음으로 바꾸고 알림 목록을 돌려준다. 읽지 않은 수는 `/api/seller/summary`의 `alerts`다.

```jsonc
// 200
[{"id":31,"productId":20,"name":"시금치 200g","actor":"seller","action":"edit","changes":"[[\"판매가\",\"2500\",\"2300\"]]","seen":0,"created_at":"2026-12-23 12:21"}]
```

### POST `/api/seller/products/{id}/images`
`multipart/form-data`의 `file` 하나. JPG·PNG, 5MB·2,500만 화소까지(proxy 한도는 1MB라 화면에서 줄여 보낸다). 서버가 긴 변 1200px 이하 JPEG로 다시 만들어 저장하므로 위치 정보 같은 부가 정보는 남지 않는다. 오류: 400 사진이 아님, 404, 409 8장 초과, 413

```jsonc
// 201
{
  "images": [
    21
  ]
}
```

`.../images/{imageId}/main`과 `.../images/{imageId}/delete`는 본문 `{}`이며 응답은 위와 같다(200).

### 판매자 신청과 종료
- `GET /api/seller-application`: `{"role","seller","application"}`. `seller`는 등록된 사업자 정보(`shop_name`, `owner_name`, `biz_no`, `mail_order_no`, `phone`, `postcode`, `address`, `address2`, `approved_at`, `suspended`, `suspend_reason`, `closed`), `application`은 가장 최근 신청(`shop_name`부터 `address2`까지와 `id`, `kind`, `status`, `intro`, `reason`, `created_at`, `decided_at`)이다. 없으면 빠진다
- `POST /api/seller-application`: `shopName`, `ownerName`, `bizNo`(10자리, 검증 숫자 확인), `mailOrderNo`, `phone`, `postcode`, `address`, `agree:true` 필수, `address2` 선택, `intro`(신규 신청이면 10자 이상). 구매자가 보내면 신규(`new`), 판매자가 보내면 변경(`change`) 신청이다. 응답 201은 조회와 같다. 오류: 400, 403 관리자 계정, 409 심사 중인 신청이 있음·다른 판매자의 사업자등록번호, 429 30일에 5번 초과
- `POST /api/seller-application/cancel`: 본문 `{}`. 응답은 조회와 같다. 오류: 409 심사 중인 신청이 없음
- `POST /api/seller/close`: 본문 `{}`. 상품을 모두 판매 중지로 바꾸고 심사 중인 신청을 취소한 뒤 역할을 구매자로 되돌린다. 응답 `{"ok":true}`. 오류: 409 끝나지 않은 주문이나 반품이 있음

### GET `/api/seller/summary`
`seller`에 상호와 정지 상태가 들어 있다(위 `seller`와 같음).

최근 30일(한국 날짜, 오늘 포함) 판매와 처리할 일. 금액은 내 상품의 단가 × 수량 합계로 배송비와 쿠폰 할인을 반영하지 않으며, 취소·반품·결제 대기 주문과 환불한 수량은 제외한다.

```jsonc
// 200
{
  "amount": 4800,
  "orders": 3,
  "quantity": 4,
  "daily": [ { "date": "2026-12-23", "amount": 4800, "orders": 3 } ], // 판매가 있는 날만
  "today": "2026-12-23",
  "toShip": 2,    // 발송 대기 주문
  "preparing": 1, // 배송 준비중 주문
  "shipping": 0,  // 배송중 주문
  "waiting": 0,   // 답변 대기 문의
  "alerts": 1,    // 읽지 않은 관리자 알림
  "seller": { "shop_name": "싱싱농장", "suspended": 0, "closed": 0, "approved_at": "2026-12-23 14:10" } // 등록한 사업자 정보도 함께 있다
}
```

### GET `/api/seller/orders`
내 상품이 든 최근 주문 200건. 결제하지 않은(`pending`) 주문은 나오지 않는다. 다른 판매자의 품목은 빼고 보낸다. 반품한 적이 있으면 `return_status`에 최근 반품 상태가, 배송을 요청했으면 `shipment`(6.4에 거절·오류 내용 `error` 추가)가 들어 있다. 받는 분 정보(`receiver_*`, `delivery_note`)는 `paid`·`preparing`·`shipped` 주문에만 들어 있고, 내 상품이 모두 환불된 주문에는 없다. 품목의 `refunded_qty`는 환불한 수량이다.

```jsonc
// 200
[
  {
    "id": 31,
    "status": "paid",
    "created_at": "2026-12-23 00:15",
    "receiver_name": "홍길동",
    "receiver_phone": "010-1234-5678",
    "receiver_postcode": "04524",
    "receiver_address": "서울시 중구 예시로 1",
    "shared": 0, // 1이면 다른 판매자의 상품이 함께 있다
    "items": [ { "productId": 20, "name": "시금치 200g", "quantity": 2, "refunded_qty": 0, "unit_price": 2300 } ]
  }
]
```

### POST `/api/seller/orders/{id}/ship`
본문 `{"courier":"quickarrival"}`. `courier`는 `GET /api/seller/couriers`(`[{"code":"quickarrival","name":"QuickArrival"}]`)의 `code`이며 필수다. `paid` 주문을 `preparing`으로 바꾼다. 응답 `{"id":31,"status":"preparing"}`. 1분 안에 배송 업체에 전달되고, **업체가 출발하면 `shipped`가 된다**. 업체가 거절하거나 출발 전에 취소하면 `paid`로 돌아간다. 오류: 400 업체를 고르지 않음·고를 수 없는 업체, 404 내 상품이 없는 주문, 409 다른 판매자의 상품이 함께 있음(관리자가 처리) 또는 발송 대기 상태가 아님·결제 취소 처리 중

### POST `/api/seller/orders/{id}/unship`
본문 `{}`. 출발 전인 `preparing` 주문의 요청을 취소하고 `paid`로 되돌린다. 오류: 404, 409 배송 준비중이 아님·이미 출발함·다른 판매자의 상품이 함께 있음, 503 배송 업체가 취소를 확인하지 않음

### GET `/api/seller/reviews`
내 상품의 최근 후기 200건. 필드는 `id`, `productId`, `name`, `rating`, `content`, `author`(가운데를 가린 이름), `created_at`, `images`(사진 번호 배열), `edited`, 답글이 있으면 `reply`와 `replied_at`

### POST `/api/seller/reviews/{id}/reply`
요청: `reply`(1000자까지). 다시 보내면 고치고 빈 값이면 지운다. 상품 화면에 공개되며, 처음 달 때만 후기를 쓴 회원에게 알린다. 응답 `{"ok":true}`. 오류: 400, 404 내 상품의 후기가 아님

### GET `/api/seller/questions`
답변하지 않은 문의가 오래된 순으로 먼저 나오고, 답변한 문의가 최신순으로 이어진다. 200건까지. `kind`는 문의 유형, `wait_hours`는 답변하지 않은 문의가 기다린 시간이다. 답변했으면 `answer`와 `answered_at`이 있다.

```jsonc
// 200
[
  {
    "id": 12,
    "productId": 20,
    "name": "시금치 200g",
    "kind": "product",
    "wait_hours": 5,
    "content": "언제 수확했나요?",
    "secret": 0,
    "author": "홍*동",
    "created_at": "2026-12-23 00:15"
  }
]
```

### POST `/api/seller/questions/{id}/answer`
요청: `answer`(1~1000자). 다시 보내면 답변을 고친다. 처음 답변할 때만 문의한 회원에게 알린다. 응답 `{"ok":true}`. 오류: 400, 404

## 13. 알려진 제한

| 구분 | 내용 |
|---|---|
| 보안 | 분류·장바구니 API와 상태 확인(`detail`)은 500 응답에 내부 오류 문구를 그대로 담는다. 장바구니의 일부 오류 문구는 영어다 |
| 보안 | 이메일·휴대폰의 본인 확인을 하지 않는다 |
| 보안 | WAF 오탐: SQL 단어가 든 문의·후기·상품 설명이 403으로 막힐 수 있다 |
| 기능 | 결제는 테스트 결제(또는 모의결제)만 지원한다. 교환과 웹훅 수신은 없다. 토스의 실제 부분 취소는 테스트 키를 등록한 뒤 확인해야 한다 |
| 배송 | QuickArrival과 연결이 끊겨도 보낼 주문이 없으면 기록이 남지 않는다. 배송 상태가 오래 바뀌지 않으면 연결을 확인한다 |
| 기능 | 상품·주문 목록에 페이지 나누기가 없다 |

## 부록. 관리자 화면 요청

관리자 화면은 JSON API가 아니라 PHP 페이지(`https://admin.fresh.com/`)이며 HTML을 돌려준다. 관리자마다 따로 만든 계정으로 로그인한 세션이 필요하고, 아래 POST는 폼 형식으로 `_csrf` 토큰을 함께 보낸다. 처리한 뒤 303으로 목록이나 상세 화면에 돌아가 결과를 보여 준다. 예전 주소 `/admin/`도 열린다.

역할은 최고 관리자, 운영, 상담이다. 상담은 모든 화면을 볼 수 있지만 `ship`, `preparing`, `paid`, `return_accept`, `return_reject`, `answer`만 할 수 있다. `accounts.php`와 `logs.php`는 최고 관리자만 연다(403). 권한이 없는 요청은 처리하지 않고 기록한다.

| 페이지 | `action` | 필드 | 동작 |
|---|---|---|---|
| `index.php?days=7·30·90` | — | — | 처리할 일, 매출·주문·평균 금액·신규 회원과 직전 기간 비교, 일별 매출, 많이 팔린 상품, 최근 주문, 재고 부족. 매출과 판매 수량은 환불을 뺀 값이다 |
| (모든 페이지) | — | `logout` | 로그아웃 |
| (모든 페이지) | — | `auto_out` | 자동 로그아웃. 입력하던 양식을 함께 보내면 같은 관리자가 다시 로그인할 때 채운다 |
| `orders.php?status·q·from·to·page` | `ship` | `ids[]`, `courier` | 주문 검색(회원, 받는 분, 주문 번호, 판매자 상호). 목록에 판매자를 보인다. 선택한 주문의 배송을 한 업체에 요청. `status=stuck`은 배송 업체가 거절하거나 취소한 주문 |
| `order.php?id` | `preparing`(배송 요청)·`paid`(요청 취소)·`done`·`cancelled` | `courier`(배송 요청) | 주문·결제 상세, 환불 내역, 판매자별 사업자 정보와 판매 금액, 상태 변경. 결제 대기를 직접 결제완료로, 배송 준비중을 직접 배송중으로 바꿀 수 없다. 취소는 API 서버가 환불까지 처리한다. 취소 시 재고·쿠폰·적립금 복원, 구매확정 시 적립 |
| `order.php?id` | `return_accept`, `return_reject`, `return_refund` | `note`(승인 안내·거절 사유, 300자) | 반품 회수 승인, 거절, 상품 확인 후 환불. 신청한 상품과 환불할 금액을 보인다 |
| `returns.php?tab·page` | — | — | 반품 목록: 처리할 반품, 환불 중, 끝난 반품. 판매자를 함께 보인다 |
| `products.php?q·cat·state·page` | `quick` | `id`, `price`, `stock` | 상품 검색, 가격·재고 수정 |
| `product.php[?id]` | `save` | `category_id`, `seller_id`, `name`, `description`, `price`, `original_price`, `stock`, 상품정보 고시 6개, `detail` | 직영 상품 등록·수정 |
| `product.php?id` | `block`, `unblock`, `ask`, `close`, `category`, `seller` | `reason`, `category_id`, `seller_id` | 판매 중지·재개, 수정 요청·확인, 분류·담당 판매자 변경 |
| `product.php?id` | `delete`, `photo_delete` | `image`, `reason`(사진) | 직영 상품 삭제(주문 내역이 있으면 거절), 사진 삭제 |
| `members.php?q·role·page` | — | — | 회원 검색 |
| `sellers.php?tab·q·page`, `?id` | `approve`, `reject` | `checked`(승인), `reason`(거절) | 판매자 신청 목록과 심사, 판매자 목록 |
| `member.php?id` | `suspend`, `resume`, `close` | `reason`(정지·종료) | 회원 상세, 판매자 정지·재개·종료 |
| `index.php?ping` | — | — | 로그인 연장. 204, 끝났으면 401 |
| `coupons.php` | `add`, `on`, `off` | `code`, `name`, `type`, `value`, `min_amount`, `max_discount`, `starts`, `ends` | 쿠폰 발급·중지·재개 |
| `feedback.php?tab·wait·page` | `answer`, `review_delete` | `id`, `answer` | 문의 답변, 후기 삭제. 문의 유형, 판매자, 판매자 답글, 수정 여부를 보인다 |
| `accounts.php` | `add`, `role`, `off`, `on`, `reset` | `login`, `name`, `role`, `id` | 관리자 계정 만들기, 역할 변경, 사용 중지·재개, 비밀번호 재설정. 임시 비밀번호는 한 번만 보인다 |
| `logs.php?kind·who·from·to·about·page` | — | — | 작업 기록 |
| `me.php` | `verify`, `password` | `login_pass` | 지금 비밀번호 확인, 새 비밀번호 저장(10자 이상) |

상태 변경 순서: 결제 대기 → 발송 대기 → 배송 준비중 → 배송중(배송 업체가 출발) → 구매확정. 배송 준비중과 배송중은 발송 대기로 되돌릴 수 있고, 취소는 구매확정 전까지 가능하다. 반품이 진행 중이면 상태를 바꿀 수 없다. 로그인은 접속 주소마다 15분에 한 계정 5번, 전체 20번까지 틀릴 수 있고, 1시간 쓰지 않으면 끊긴다.

관리자 로그인은 1시간 쓰지 않으면 끝난다. 화면은 2분 전에 알리고 시간이 되면 로그아웃한다. 끝난 뒤 보낸 POST는 처리하지 않고, 같은 관리자로 다시 로그인하면 양식에 다시 채운다(비밀번호 제외).

## 변경 이력

| 날짜 | 내용 |
|---|---|
| 2026-12-20 | 상품·분류·판매자 API |
| 2026-12-21 | 회원·장바구니·주문 API |
| 2026-12-22 | 후기·찜·쿠폰·적립금·배송지, 주문 견적·취소·구매확정, 상품 필터·정렬 추가. 규격서 1.0 작성 |
| 2026-12-22 | 1.1: 판매자 API에 로그인·역할·소유 상품 확인 추가, `sellerId` 요청값 제거 |
| 2026-12-23 | 1.2: 약관·동의·탈퇴, 우편번호·상세주소, 상품 상세정보·사진·문의, 판매자 상품 편집 추가. 가입·주문·배송지 필수 항목 변경 |
| 2026-12-23 | 1.3: 판매자 주문·발송·현황·후기 API 추가. 상품 등록 시 상품정보 고시 6개 필수, 수정 시 분류 변경 가능. 관리자 화면 개편 |
| 2026-12-23 | 1.4: 테스트 결제 승인·재결제·환불, 관리자용 내부 취소 API 추가. 주문 응답에 `payment` 추가 |
| 2026-12-23 | 1.5: 반품, 알림, 재입고 알림, 후기 사진, 로그인 시도 제한(429) 추가 |
| 2026-12-23 | 1.6: QuickArrival 배송 연동. 주문 응답에 `shipment`, 관리자용 발송 취소 API 추가. 배송지 주소는 5자 이상 |
| 2026-12-23 | 1.7: `shipment`에 시각별 이력 `history` 추가 |
| 2026-12-23 | 1.8: 배송 요청에 배송 업체 `courier` 필수, 주문 상태 `preparing`, 판매자 요청 취소 `unship` 추가. 배송중은 배송 업체가 출발할 때 바뀐다 |
| 2026-12-23 | 1.9: 상품 판매 중지와 `on_sale`, 판매자의 중지·재개·확인 요청·삭제, 상품 변경 기록과 관리자 알림 추가 |
| 2026-12-23 | 1.10: 관리자 계정·역할·작업 기록 화면 추가. API는 바뀌지 않음 |
| 2026-12-23 | 1.11: 판매자 신청·변경·종료 API, 상품의 판매자 사업자 정보, 알림의 상품명, `sessionSeconds`, 같은 배송지 중복 저장 방지 추가. 관리자 화면의 역할 바꾸기를 심사로 대체 |
| 2026-12-23 | 1.12: 문의 유형과 수정, 후기 수정, 판매자의 후기 답글 추가. 알림이 해당 문의와 후기로 이동 |
| 2026-12-23 | 1.13: 소스와 다시 대조. 상품 목록·장바구니·주문·후기·판매자 응답의 빠진 필드와 오류 코드를 채우고, 상품 목록 예시에 잘못 있던 상세 필드를 뺌. API는 바뀌지 않음 |
| 2026-12-23 | 1.14: 상품과 수량을 골라 취소·반품하는 부분 환불, `refund-quote`, 단순 변심 반품 배송비 3,000원, 주문 응답의 환불 내역 추가 |
