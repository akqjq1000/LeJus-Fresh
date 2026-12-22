# 신선마켓 구매자 쇼핑몰 Phase 2 — 설계와 구현 계획

> 작성: 2026-12-22 · 선행: `specs/2026-12-21-shinseon-storefront-design.md`(Phase 1~3 로드맵)
> 사용자가 "계획 수립 후 작업 진행"을 지시해 별도 승인 단계 없이 구현한다. 아래 정책값은 구현자가 정한 기본값이다.

## 목표
구매자가 상품을 비교하고, 혜택을 적용해 주문하고, 주문 후 취소·확정·리뷰까지 스스로 처리할 수 있게 한다.

## 제외 (다음 단계)
상품 사진 업로드, 실결제(PG), 상품 문의, 회원 등급, 부분 취소·반품, 쿠폰 관리 화면.

## 접근 방식
- **채택**: 기존 구조(정적 SPA + Java 서블릿 + MySQL)에 테이블과 API를 추가한다. 서버 구성과 WAF 설정은 바꾸지 않는다.
- 제외: Spring Boot·React로 재작성. 기능 추가보다 이전 작업이 커지고, 의도한 구형 스택 구성과도 맞지 않는다.

## 정책
| 항목 | 값 |
|---|---|
| 배송비 | 3,000원, 상품 금액(할인 전) 30,000원 이상 무료 |
| 결제 금액 | 상품 금액 − 쿠폰 + 배송비 − 적립금. 서버가 계산하고 화면 금액과 다르면 409 |
| 적립 | 구매확정 시 (결제 금액 − 배송비)의 1% |
| 취소 | `pending`·`paid`만 가능. 재고, 쿠폰, 사용 적립금 복원 |
| 구매확정 | `shipped`에서만 가능 → `done` |
| 리뷰 | 구매확정한 상품만, 회원당 상품별 1개, 1~5점, 5~1000자. 작성자 이름은 일부 가림 |
| 쿠폰 | 회원당 1회 발급, 주문당 1장 |

## 데이터
`app/db/migrations/2026-12-22-phase2.sql`. 추가만 하며 이전 버전 코드도 그대로 동작한다.
- 컬럼: `products.original_price`, `orders`의 금액 내역
- 테이블: `reviews`, `wishlist_items`, `coupons`, `member_coupons`, `point_ledger`, `addresses`

## API (쓰기는 모두 POST)
| 경로 | 기능 |
|---|---|
| `GET /api/products` | `sort=popular,rating,reviews,discount`, `minPrice`, `maxPrice`, `inStock`, `onSale`, `ids` 추가 |
| `/api/reviews`, `/api/reviews/mine`, `/api/reviews/{id}/delete` | 리뷰 |
| `/api/wishlist` | 찜 |
| `/api/coupons`, `/api/coupons/mine` | 쿠폰 목록·발급·보유 |
| `/api/points` | 적립금 |
| `/api/addresses`, `/{id}/default`, `/{id}/delete` | 배송지 |
| `/api/auth/profile`, `/api/auth/password` | 회원정보 |
| `/api/orders/quote`, `/{id}/cancel`, `/{id}/confirm` | 견적·취소·확정 |

## 동시성
트랜잭션 안에서 회원 → 주문 → 상품(id순) 순서로 잠가 재고 초과 판매, 쿠폰·적립금 중복 사용을 막는다.

## 작업 순서
1. 마이그레이션 → 2. API → 3. 화면 → 4. 관리자 주문 처리 → 5. Docker 격리 환경에서 API·브라우저 시험 → 6. DB·코드 백업 후 배포 → 7. 운영 확인(쓰기 시험 없음)
