# 신선마켓 부분 환불 구현 계획

> 작성: 2026-12-23 · 상태: **운영 배포 완료. 테스트 키 등록 후 실제 부분 취소 확인만 남음**
> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [x]`) syntax for tracking.

**목표:** 구매자가 상품과 수량을 골라 취소·반품하고 그 몫만 환불받게 한다.

**구조:** 금액 계산과 환불 상태 처리를 새 클래스 `Refunds` 한 곳에 모으고, 전액 취소와 반품 환불도 이 경로로 옮긴다. 결제사 호출 전후로 커밋을 나누는 지금 방식과 `PaymentJob`의 재확인을 그대로 쓴다.

**기술:** Java 8 서블릿(Tomcat 8.5), MySQL 8.0, PHP 5.4, 프레임워크 없는 JavaScript. 시험은 Docker와 Node.

**설계:** [부분 환불 설계](../specs/2026-12-23-shinseon-partial-refund-design.md)

## 공통 조건
- 금액은 정수(원). 나눗셈은 Java `long` 정수 나눗셈, MySQL `DIV`를 쓴다. MySQL `/`와 `FLOOR`는 반올림 오차가 있어 쓰지 않는다.
- 잠금 순서: 회원 → 주문 → 결제 → 상품(id순). 결제사를 부르는 동안 트랜잭션을 열어 두지 않는다.
- 반품 배송비 3,000원은 `Refunds.RETURN_FEE` 한 곳에만 둔다.
- Java 8과 PHP 5.4 문법만 쓴다. 새 라이브러리는 넣지 않는다.
- 비밀키와 결제키를 로그, 이력, 화면에 남기지 않는다.
- `app/`은 GitHub에 올리지 않는다. 작업마다 커밋하는 대신 시험 통과를 완료 기준으로 한다.
- 운영 서버와 운영 DB는 작업 6에서 사용자 승인을 받은 뒤에만 바꾼다.

## 특히 확인할 것
| 상황 | 기대 | 작업 |
|---|---|---|
| 같은 부분 취소를 두 번 누름(동시 10건) | 환불 1건, 나머지는 409 | 3 |
| 토스는 환불했는데 응답이 끊김 | 다시 확인해 한 번만 반영 | 3 |
| 3개를 1개씩 세 번 환불해 나머지 원이 생김 | 합계가 결제액과 정확히 같음 | 2 |
| 적립금이 상품 금액을 넘어 배송비까지 냄 | 마지막 환불에서 배송비에 쓴 적립금도 복원 | 2 |
| 화면을 연 사이 다른 창에서 일부를 환불함 | 금액이 달라져 409, 환불하지 않음 | 3 |

## 파일
| 파일 | 역할 |
|---|---|
| `app/db/migrations/2026-12-23-partial-refund.sql` 신규 | 표와 열 추가, 기존 주문의 몫 채우기 |
| `app/shop-api/.../Refunds.java` 신규 | 몫 나누기, 환불 계산, 요청, 확정, 반영 |
| `Payments.java`, `Pg.java`, `PaymentJob.java` | 취소를 `Refunds`로 넘김, 금액을 정한 취소, 재확인 |
| `Returns.java`, `OrderServlet.java` | 상품을 고른 반품, 미리 계산, 응답 추가 |
| `Shipments.java`, `SellerServlet.java`, `ProductServlet.java`, `ReviewServlet.java` | 환불한 수량 제외 |
| `app/shop/refund.js` 신규, `orders.js`, `after.js`, `product.js`, `index.html`, `style.css` | 상품 고르기와 금액 표시 |
| `app/admin/common_orders.php`, `order.php`, `returns.php`, `index.php`, `product.php`, `app/seller/app.js` | 환불 내역과 매출 |
| `app/test/` 신규 | 격리 시험 환경. 지금은 저장된 시험이 없다 |

---

### 작업 1: 격리 시험 환경과 DB 변경

**파일:** 신규 `app/test/compose.yml`, `app/test/fake-pg.js`, `app/test/lib.js`, `app/test/schema.test.js`, `app/db/migrations/2026-12-23-partial-refund.sql`

**제공:**
- `lib.js`: `login()` → 요청 함수, `order({items, coupon, points})` → 승인까지 끝낸 주문 번호, `db(sql, args)`, `pg(mode)`
- 가짜 토스 `pg(mode)`: `ok`, `refuse`(취소 400), `drop`(환불하고 응답을 끊음), `down`(처리하지 않고 끊음), `mismatch`(잔액이 다름), `nopartial`. 멱등키가 같으면 첫 응답을 돌려주고, 취소하면 `balanceAmount`를 줄인다.

- [x] compose에 MySQL 8.0, Tomcat 8.5·JDK 8, Maven, PHP 5.4, 가짜 토스를 둔다. API에는 `-Dpay.url`, `-Dpay.conf`, `-Dpay.tick=2`, `-Dinternal.allow`로 시험 값을 넣는다. 운영 주소는 넣지 않는다.
- [x] 지금 코드로 기준 시험을 먼저 통과시킨다: 주문 → 승인 → 전액 취소 → `cancelled`, 재고·쿠폰·적립금 복원.
- [x] 실패하는 시험을 쓴다: 변경 전 주문(A 20,000 + B 15,000, 쿠폰 3,500)에 마이그레이션을 적용하면 `coupon_share`가 2000, 1500이다. 적용 전후 `total_amount` 합계가 같다.
- [x] 마이그레이션을 쓴다.

```sql
ALTER TABLE order_items ADD coupon_share INT NOT NULL DEFAULT 0, ADD points_share INT NOT NULL DEFAULT 0, ADD refunded_qty INT NOT NULL DEFAULT 0;
ALTER TABLE orders ADD refunded_amount INT NOT NULL DEFAULT 0;
ALTER TABLE payments ADD canceled_amount INT NOT NULL DEFAULT 0, ADD partial_ok TINYINT NOT NULL DEFAULT 1;
CREATE TABLE refunds (
  id INT AUTO_INCREMENT PRIMARY KEY, order_id INT NOT NULL, payment_id INT NULL, return_id INT NULL,
  kind ENUM('cancel','return') NOT NULL, status ENUM('requested','done','failed') NOT NULL DEFAULT 'requested',
  amount INT NOT NULL, points INT NOT NULL, shipping_fee INT NOT NULL DEFAULT 0, return_fee INT NOT NULL DEFAULT 0,
  requested_by ENUM('buyer','admin') NOT NULL, fail_code VARCHAR(100) NULL, fail_message VARCHAR(300) NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP, done_at DATETIME NULL,
  KEY ix_rf_order (order_id, id), KEY ix_rf_payment (payment_id, status),
  CONSTRAINT fk_rf_order FOREIGN KEY (order_id) REFERENCES orders(id),
  CONSTRAINT fk_rf_payment FOREIGN KEY (payment_id) REFERENCES payments(id),
  CONSTRAINT fk_rf_return FOREIGN KEY (return_id) REFERENCES return_requests(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```
  `refund_items(refund_id, order_item_id, quantity, amount, points)`와 `return_items(return_id, order_item_id, quantity)`는 앞의 두 열을 기본키로, 각 표를 외래키로 둔다. 기존 주문의 몫은 설계 3장의 누적 식으로 채운다. `cancelled`·`returned` 주문은 `refunded_qty=quantity`로, 그중 `returned`이거나 결제가 `canceled`이거나 결제 방식이 `mock`이면 `refunded_amount=total_amount`로 둔다. `payments.status='canceled'`면 `canceled_amount=amount`로 둔다.
- [x] 시험 통과를 확인한다: `node --test app/test/schema.test.js`

### 작업 2: 금액 계산

**파일:** 신규 `Refunds.java`, `app/test/amount.test.js` · 수정 `OrderServlet.java`

**제공:**
```java
static final int RETURN_FEE = 3000;
static final class Line { int itemId, productId, quantity, amount, points; }
static final class Plan { List<Line> lines; int amount, points, shippingFee, returnFee; boolean last; }
/** 상품별 몫. lines는 단가×수량, total은 나눌 금액 */
static int[] split(long total, long[] lines);
/** pick은 productId→수량, null이면 남은 전체. reason이 null이면 취소. 주문을 잠근 상태에서 부른다 */
static Plan plan(ApiServlet.Ctx x, Map<String,Object> order, Map<Integer,Integer> pick, String reason) throws Exception;
/** 본문의 items를 읽는다. 없으면 null */
static Map<Integer,Integer> pick(ApiServlet.Ctx x) throws ApiException;
```

- [x] `refund-quote`로 실패하는 시험을 쓴다.

| 주문 | 요청 | 기대 |
|---|---|---|
| A 20,000 + B 15,000, 쿠폰 3,500 | B, `changed` | `amount` 10500, `returnFee` 3000, `last` false |
| 같음 | B, `damaged` | 13500, 반품 배송비 0 |
| 10,000원 1개, 배송비 3,000 | 전체 취소 | 13000, `shippingFee` 3000, `last` true |
| 3,333원 × 3, 쿠폰 1,000, 배송비 3,000 | 1개씩 세 번 | 세 `amount`의 합이 결제액 11,999 |
| 10,000원, 배송비 3,000, 적립금 12,000 | 전체 취소 | `amount` 1000, `points` 12000 |
| 2,000원짜리가 든 주문 | 그 상품만 `changed` | `amount` 0, `returnFee` 2000 |
| 모든 주문 | 남은 수량보다 많음, 없는 상품, 수량 0, 같은 상품 두 번 | 400 |
| 다른 회원의 주문 | 아무 상품 | 404 |

- [x] 실패를 확인한 뒤 `Refunds`의 계산과 `POST /api/orders/{id}/refund-quote`를 만든다. 주문을 만들 때 `split`으로 두 몫을 저장한다.
- [x] 통과를 확인한다: `node --test app/test/amount.test.js`

### 작업 3: 환불 처리와 부분 취소

**파일:** 수정 `Refunds.java`, `Pg.java`, `Payments.java`, `PaymentJob.java`, `OrderServlet.java` · 신규 `app/test/cancel.test.js`

**제공:**
```java
// Pg
static Res cancel(String paymentKey, String key, int amount, String reason);
// Refunds: 기록·커밋 → 결제사 → 반영. "done", "failed", "requested" 중 하나를 돌려준다
static String run(ApiServlet.Ctx x, Map<String,Object> order, Map<String,Object> payment, Plan plan, String kind, Integer returnId, String by) throws Exception;
/** PaymentJob이 부른다. 먼저 조회하고, 잔액이 요청 전과 같을 때만 다시 요청한다 */
static String resume(ApiServlet.Ctx x, Map<String,Object> payment) throws Exception;
```
`Payments.requestCancel`과 `settleCancel`은 지운다. `Payments.release`는 결제 대기 주문에만 쓰고 반품 분기를 뺀다. 결제한 주문의 재고·쿠폰·적립금·주문 상태는 `Refunds`의 반영 함수 하나에서만 바꾼다.

- [x] 실패하는 시험을 쓴다.

| 시험 | 기대 |
|---|---|
| `paid` 주문에서 B 취소 | 200 `partial`, 주문은 `paid`, B 재고만 복원, 쿠폰 미복원, 가짜 토스 잔액 18,000 |
| 이어서 남은 A 취소 | `cancelled`, 결제 `canceled`, 쿠폰 복원, `refunded_amount` 31,500 |
| 같은 부분 취소 동시 10건(`expectedAmount` 포함) | 환불 1건, `refunded_qty` 1회만 증가 |
| `drop` | 202 뒤 `done`, 토스 취소 1건 |
| `down` 뒤 `ok` | 202 뒤 `done`, 토스 취소 1건 |
| 요청 직후 API 재시작 | 다시 켜진 뒤 `done`, 토스 취소 1건 |
| `refuse` | 409, 환불 `failed`, 결제 `done`, 수량·재고 그대로 |
| `mismatch` | `requested` 유지, 이력에 `잔액 불일치` 한 번만 |
| `nopartial`에서 일부 취소 / 전체 취소 | 409 / 200 |
| `expectedAmount`가 다름 | 409, 환불 행 없음 |
| `preparing`에서 구매자 일부 취소 | 409 |
| 모의결제·0원 주문의 일부 취소 | 결제사 호출 없이 `partial` |
| 결제 연동을 끈 상태에서 토스 주문 취소 | 503, 주문 그대로 |

- [x] 실패를 확인한 뒤 구현한다. 성공은 설계 6장의 잔액 식으로만 판단한다. 승인할 때 `isPartialCancelable`이 `false`면 `partial_ok=0`으로 저장한다.
- [x] 새 시험과 작업 1의 기준 시험을 함께 통과시킨다: `node --test app/test/`

### 작업 4: 부분 반품과 환불한 수량 제외

**파일:** 수정 `Returns.java`, `OrderServlet.java`, `Shipments.java`, `SellerServlet.java`, `ProductServlet.java`, `ReviewServlet.java`, `common_orders.php` · 신규 `app/test/return.test.js`

**사용:** 작업 2의 `plan`·`pick`, 작업 3의 `run`

- [x] 실패하는 시험을 쓴다.

| 시험 | 기대 |
|---|---|
| `shipped`에서 B를 `changed`로 신청 → 승인 → 환불 | 10,500원, 주문은 `shipped`, 반품 `refunded`, 재고 그대로 |
| 이어서 구매확정(구매자, 관리자 PHP 각각) | 적립 180원(남은 18,000원의 1%) |
| `done`에서 315원 적립된 뒤 B를 `damaged`로 환불 | 적립 135원 회수, 잔액은 음수가 되지 않음 |
| 남은 A까지 반품 | `returned`, 쿠폰 복원 |
| `return_items`가 없는 예전 반품 환불 | 남은 상품 전체 환불 |
| 반품 환불을 토스가 거절 | 반품 `collecting`, 주문 그대로 |
| B를 전부 취소한 주문의 배송 요청 | 배송 업체에 보내는 상품명이 A뿐 |
| 다른 판매자의 상품을 전부 취소 | 남은 상품의 판매자가 배송을 요청할 수 있음 |
| 판매 수량, 판매자 30일 매출 | 환불한 수량 제외 |
| 전부 환불된 상품의 새 후기 | 403 |

- [x] 실패를 확인한 뒤 구현한다. 구매확정 적립은 Java와 PHP가 같은 식을 쓴다: 상품별로 `cash - cash*refunded_qty DIV quantity`를 더해 100으로 나눈 몫(`cash = unit_price*quantity-coupon_share-points_share`).
- [x] `node --test app/test/`를 통과시킨다.

### 작업 5: 화면

**파일:** 신규 `app/shop/refund.js`, `app/test/ui.test.js` · 수정 `orders.js`, `after.js`, `product.js`, `index.html`, `style.css`, `app/admin/order.php`, `returns.php`, `index.php`, `product.php`, `app/seller/app.js`

**제공:** `refundPick(o, getReason)` → 상품 선택과 수량, `refund-quote` 결과를 보여 주는 화면 조각. 취소 창과 반품 양식이 함께 쓴다.

- [x] 실패하는 브라우저 시험을 쓴다.
  - 취소 창은 처음에 모두 선택돼 있고, B만 고르면 `환불 금액 13,500원`이 보인다.
  - 반품에서 단순 변심을 고르면 `반품 배송비 -3,000원`과 `환불 금액 10,500원`이 보인다.
  - 일부만 고르면 `쿠폰은 모든 상품을 환불할 때만 돌려드립니다`가 보인다. 쿠폰을 쓰지 않은 주문에는 보이지 않는다.
  - 아무것도 고르지 않으면 실행 단추를 누를 수 없다. 금액을 계산하는 동안에도 누를 수 없다.
  - 상품이 하나이고 수량이 1이면 선택 칸 없이 지금처럼 묻는다.
  - 환불한 상품에 `1개 환불`, 결제 내역에 `환불한 금액`이 보인다.
  - 202면 `환불을 처리하고 있습니다. 끝나면 주문 내역에 표시됩니다`가 보인다.
- [x] 구매자 화면을 만든다. 상품 화면의 교환·환불 안내에 `단순 변심 반품은 반품 배송비 3,000원을 빼고 환불합니다.`를 넣는다.
- [x] 관리자 주문 화면에 환불 내역(시각, 종류, 상품, 현금, 적립금, 뺀 배송비, 상태)을 넣는다. 반품 환불 확인 문구에는 신청 상품과 실제 환불 금액을 보인다. 이 금액은 신청할 때 `return_requests`에 저장하지 않고 PHP에서 설계 3장의 식으로 계산하며, 시험에서 API 값과 같은지 확인한다.
- [x] 관리자 매출은 `total_amount-refunded_amount`, 상품별 판매는 `quantity-refunded_qty`로 바꾼다. 판매자 화면은 환불한 수량을 따로 표시한다.
- [x] 브라우저 시험과 전체 시험을 통과시킨다.

### 작업 6: 문서와 배포

- [x] API 규격서(6장 취소·반품, 6.7, 변경 이력)와 DB 규격서(새 표, 상태, 잠금)를 고친다.
- [x] 입점과 정산 규정 3장에서 "전액만 환불" 문장을 지우고 반품 배송비 3,000원을 넣는다.
- [x] **사용자에게 배포 승인을 받는다.** 새 API를 배포하면 로그인이 끊길 수 있다고 알린다.
- [x] `payments.status='canceling'`과 `return_requests.status='refunding'`이 0건인지 확인한다. 있으면 끝난 뒤 배포한다.
- [x] DB, API, 화면, 관리자 파일을 백업한다. API를 멈추고 DB 변경 → API → 관리자 → 화면 순서로 배포한다.
- [x] 운영에서 조회, 로그인 없는 요청의 401, 내부 API의 외부 403, `refund-quote`의 WAF 통과를 확인한다.
- [x] 부록, 서버 현황, 계획서 현황에 결과와 백업 위치를 적는다.
- [ ] 테스트 키를 등록한 뒤 토스페이와 네이버페이에서 부분 취소를 1건씩 확인한다. 그전에는 완료로 표시하지 않는다.

되돌리기: 부분 환불이 생기기 전에는 이전 API와 화면으로 되돌리고 추가한 표와 열은 남긴다. 생긴 뒤에는 되돌리지 않고 고쳐서 다시 배포한다.

## 진행 기록 (2026-12-23)
**구현 전 검토**: 금액 규칙, 잠금 순서, 결제사 호출 전 커밋, 잔액으로 하는 성공 판단은 지금 코드와 맞는다. 한 가지만 고쳤다.

| 달라진 점 | 이유 |
|---|---|
| `refund-quote`가 `seq`를 돌려주고 취소·반품이 다시 보낸다 | `expectedAmount`만으로는 3개 중 1개를 취소하는 요청이 되풀이되면 두 번 환불된다 |
| 부분 취소가 안 되는 결제는 단순 변심도 전액 환불 | 반품 배송비를 빼면 부분 취소가 된다 |
| 결제 전 주문은 `refund-quote`와 일부 취소가 409 | 환불할 돈이 없다 |
| 주문 응답에 `earnable`(구매확정하면 받을 적립금) 추가 | 화면이 상품별 몫을 모르므로 서버가 계산한다 |
| 내 상품이 모두 환불된 주문은 판매자에게 받는 분 정보를 보내지 않음 | 배송할 상품이 없다 |
| 반품 배송비 3,000원이 PHP에도 있음(`common_orders.php`) | 관리자 화면이 환불 금액을 미리 보여 준다. 8가지 주문에서 API와 값이 같은지 시험한다 |
| 시험 환경은 compose 대신 `app/test/up.sh` | 운영과 같은 Tomcat·JDK를 쓰고, 관리자 화면은 관리자 서버의 임시 폴더에서 PHP 5.4로 확인했다 |

**시험 결과**: 새 시험 209개(DB 변경 10, 금액 40, 취소 45, 반품 32, 화면·관리자 82)와 기존 기능 회귀 시험(결제, 반품, 배송, 판매자, 구매자·관리자 화면 12종)을 통과했다. 기존 화면 시험 3종(`p11`, `payui11`, `ui11`)은 취소·반품 창이 금액을 계산할 때까지 기다리도록 고친 뒤 통과했고, 초기 버전용 `rules` 시험은 지금의 가입 규칙과 맞지 않아 제외했다. 결제사는 가짜 토스를 썼다

**배포할 때 주의**: 부분 환불이 생기기 전에 이전 API로 되돌렸다가 다시 올리면, 그사이 들어온 주문의 몫이 0이므로 마이그레이션의 "기존 주문의 몫" 두 문장을 다시 실행한다.

**확인하지 못한 것**: 실제 토스 부분 취소(테스트 키 미등록).
