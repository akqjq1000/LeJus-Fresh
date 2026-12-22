# 신선마켓 고객 쇼핑몰(storefront) 구축 설계

> 작성: 2026-12-21 · 선행: `2026-12-20-shinseon-mall-build-design.md`(API·판매자·관리자)
> 이 문서는 **고객이 실제로 쇼핑하는 화면과 흐름**을 추가하는 설계다. 승인 후 `writing-plans`로 구현 계획을 만든다.

## 1. 의도와 배경(why)

현재 플랫폼은 **백오피스(API·판매자센터·관리자)만** 있고 고객이 상품을 둘러보고 담고 사는 화면이 통째로 없다.
그래서 기능이 빈약하게 느껴진다. 실제 이커머스(쿠팡·마켓컬리·네이버쇼핑)의 핵심은 고객 쇼핑 여정이므로, 이를
**단계적(C)으로, Linux에** 올려 "진짜 쇼핑되는 몰"을 먼저 세운다.

## 2. 목표 / 비목표 / 안티목표

**목표**
- 고객이 **홈→탐색/검색→상품상세→장바구니→결제→주문내역**을 끝까지 완주할 수 있다.
- **회원가입·로그인**으로 내 주문을 본다.
- 이후 리뷰·이미지·쿠폰이 "붙을 자리"가 되는 구조를 만든다.

**비목표(이번 라운드 아님, 다음 단계)**
- 실결제 PG 연동(결제는 모의 처리), 배송사 실제 연동, 추천/랭킹 알고리즘, 모바일 앱.

**안티목표(실패 신호)**
- 로그인 없이는 아무것도 못 보는 몰(탐색은 비로그인 허용해야 함).
- 비밀번호 평문 저장. 재고 음수 허용. 장바구니/주문 금액이 서버 검증 없이 클라이언트 값 신뢰.

## 3. 제약(constraints)

- 기존 스택 유지: shopapi(Tomcat 8.5 / Java 8 / Gson / JDBC), MySQL 8 `fresh_db`, proxy(nginx)+WAF(apache+ModSecurity).
- **WAF CRS 911100이 PUT/DELETE를 차단** → 쓰기는 모두 `POST` 사용(판매자 API 전례와 동일).
- "정상 동작 몰 먼저" 방침: 의도적 취약/EOL 설정은 **강화하지 않음**. 단, 신규 코드에서 **비밀번호 평문·재고 음수·클라 금액 신뢰**는 기본 위생 수준으로 막는다(기능 정합성 문제라서).
- 공개 진입: `https://shop.fresh.com` → proxy(nginx 172.16.110.12). `/api/`는 WAF(172.16.110.11)→shopapi(172.16.120.13:8080) 경유 유지.

## 4. 접근안(approaches) — 선택: C + Linux

- **A. 고객몰 전체 일괄** — 범위 크고 한 번에 검증 어려움. 탈락.
- **B. 기능만 심화(UI 없음)** — 쇼핑할 화면이 없어 why와 충돌. 탈락.
- **C. 단계적 수직 슬라이스(채택)** — 최소 쇼핑 흐름을 먼저 띄우고 리뷰·이미지·쿠폰을 얹는다.

**호스팅(채택): proxy nginx에 정적 SPA + `/api`는 WAF→shopapi 프록시.**
`seller.fresh.com`이 이미 쓰는 "정적 `/` + `/api` 프록시" 패턴을 그대로 적용. shop.fresh.com의 `location /`를
현재 `proxy_pass WAF`에서 **정적 루트(`/var/www/shop`)** 로 바꾸고, `location /api/`는 WAF 경유 유지.
(대안: shopapi Tomcat ROOT에 정적 동봉. 단일 오리진이지만 WAF 라우팅을 루트까지 바꿔야 해 변경폭이 큼 → 비채택.)
Windows shopweb으로의 이전은 나중에 `location /`만 되돌리면 되므로 열어둔다.

## 5. 결정한 설계(how)

### 5.1 데이터 모델 변경 (최소)
- `orders`에 배송·결제 컬럼 추가: `receiver_name VARCHAR(100)`, `receiver_phone VARCHAR(30)`, `receiver_address VARCHAR(255)`, `payment_method VARCHAR(20) DEFAULT 'mock'`. (기존 행 호환 위해 NULL 허용)
- 신규 테이블 없음(1차). 장바구니는 **서버 `cart_items`**(로그인 사용자)로, 비로그인은 클라이언트 임시 담기 후 로그인 시 병합.
- `members.password_hash`에 **해시 저장**(평문 금지). Java 8 표준만으로 **PBKDF2(SHA-256, salt 동봉)** 사용.

### 5.2 API 추가/확장 (shopapi, 모두 same-origin `/api`)
- `POST /api/auth/register` — email/password/name/phone → 회원 생성(customer), 중복 409.
- `POST /api/auth/login` — email/password → 성공 시 **HttpSession 쿠키**(JSESSIONID). `GET /api/auth/me` 현재 로그인 조회, `POST /api/auth/logout`.
- `GET /api/products?q=&categoryId=&sort=` — 검색어/카테고리/정렬(최신·가격) 확장(기존 목록 API 보강).
- `GET /api/products/{id}` — 상세(기존).
- 장바구니(로그인): `GET /api/cart`, `POST /api/cart`(담기/수량), `POST /api/cart/{productId}`(수량변경·0이면 삭제).
- `POST /api/orders` — **다중 품목** 주문(장바구니 또는 명시 품목) + 배송정보 + 재고 트랜잭션 차감(기존 단일 로직 확장). 결제는 `payment_method=mock`로 `status=paid` 처리.
- `GET /api/orders` — 로그인 사용자 본인 주문 목록/상세(배송지·품목 포함).

### 5.3 고객 SPA (정적, proxy `/var/www/shop`)
`index.html`(SPA 셸) + `app.js` + `style.css`(마켓컬리/쿠팡 톤의 신선식품 그리드). 화면:
- **홈/카테고리**: 카테고리 탭 + 상품 그리드(카드: 이미지자리·이름·가격·재고배지·담기).
- **검색**: 상단 검색바 → `/api/products?q=`.
- **상품상세**: 상세 설명·수량 선택·장바구니 담기·바로구매.
- **장바구니**: 품목/수량/합계, 수량변경·삭제, 주문하기.
- **결제(체크아웃)**: 배송지 입력(이름/연락처/주소) + 모의결제 → 주문생성.
- **주문완료 / 주문내역**: 주문번호·상태·품목.
- **회원가입/로그인/내정보(간단)**.

라우팅은 해시 기반(`#/`, `#/product/1`, `#/cart`, `#/orders`, `#/login`) — 정적 호스팅으로 충분.

### 5.4 단계(phases)
- **Phase 1(이번 구현 대상)**: 5.1~5.3 전부 = 완주 가능한 최소 몰.
- **Phase 2(다음)**: 상품 이미지 업로드·표시, 리뷰·평점, 찜(위시리스트).
- **Phase 3**: 쿠폰·적립·회원등급, 검색 필터/정렬 고도화, 추천 블록.

## 6. 빌더에게 남기는 것

- SPA의 세부 마크업/클래스명, 색·여백 등 비주얼 디테일(설계의 톤 안에서 구현자 재량).
- PBKDF2 반복횟수 등 상수(합리적 기본값; 평문 금지만 고정).
- 검색 정렬 기본값(최신순) 외 세부 쿼리 튜닝.

## 7. 검증 기준(완료 정의)

내 PC에서 `https://shop.fresh.com`(또는 `--resolve`)로:
1. 비로그인 홈/검색/상세 조회 OK.
2. 회원가입→로그인→`/api/auth/me` 본인 확인.
3. 장바구니 담기·수량변경·삭제 반영.
4. 체크아웃→주문생성(다중품목)→재고 차감 확인→주문내역 노출.
5. 재고 초과/음수, 미로그인 결제, 잘못된 로그인 등 경계 응답(4xx) 정상.
