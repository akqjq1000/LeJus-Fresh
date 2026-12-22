# 신선마켓 고객 쇼핑몰 Phase 1 구현 계획

> 상태: **완료** (`부록.md` Part 8). 아래 체크박스는 작업 중 표시하지 않았다.

> **실행:** 이 세션에서 네이티브로 구현(executing-plans). 단위 테스트 프레임워크가 없는 원격 VM 환경이므로 각 작업의 "테스트"는 **라이브 환경 통합 검증**(curl/DB/브라우저)으로 한다: 먼저 실패를 확인 → 구현 → 통과 확인.

**Goal:** 고객이 홈→검색→상품상세→장바구니→체크아웃→주문내역을 완주하고 회원가입/로그인하는 최소 쇼핑몰을 Linux에 올린다.

**Architecture:** shopapi(Tomcat/Java8)에 인증·검색·장바구니·다중주문 API 추가, proxy(nginx)의 `shop.fresh.com` 루트를 정적 SPA로 전환(`/api`는 WAF→shopapi 유지). 세션은 HttpSession 쿠키.

**Tech Stack:** Java 8 Servlet + Gson + JDBC(MySQL 8), PBKDF2(JDK 표준), 정적 HTML/CSS/JS(해시 라우팅), nginx.

**Spec:** `docs/superpowers/specs/2026-12-21-shinseon-storefront-design.md`

## Global Constraints
- 쓰기 API는 **POST만**(WAF CRS 911100이 PUT/DELETE 차단). 수정은 `POST /api/.../{id}`.
- 비밀번호 **평문 금지** → PBKDF2WithHmacSHA256, salt 동봉, 반복 120000, `pbkdf2$iter$salt$hash` 형식으로 `members.password_hash` 저장.
- 재고 **음수 금지**, 주문 금액은 **서버 재계산**(클라 값 불신).
- 모든 API same-origin `/api`. JSON 응답. 세션 쿠키 `JSESSIONID`(HttpOnly 기본).
- DB 접속정보는 기존 `setenv.sh`(DB_*/db.pass) 사용. 비밀번호 등 비밀값은 채팅에 출력하지 않는다.
- 그 외 의도적 취약/EOL 설정은 **강화하지 않음**(방침).

## Review Focus
- **미로그인 상태로 보호 자원 접근**(장바구니/주문/me) → 401. (Task 3,4,5)
- **재고 초과 주문** → 409, 트랜잭션 롤백으로 부분 차감 없음. (Task 5)
- **중복 이메일 가입** → 409. (Task 3)
- **빈 장바구니/존재하지 않는 상품 결제** → 400/404. (Task 5)
- **검색어에 특수문자/SQL 메타문자** → 파라미터 바인딩으로 안전, 결과만 필터. (Task 4)

---

### Task 1: DB 마이그레이션 — orders 배송·결제 컬럼
**Files:** Create `app/db/migrations/2026-12-21-orders-shipping.sql`; Modify `app/db/schema.sql`(동기화).
**Interfaces:** Produces — `orders.receiver_name/receiver_phone/receiver_address/payment_method` (모두 NULL 허용, payment_method DEFAULT 'mock').

- [ ] 1. 마이그레이션 SQL 작성: `ALTER TABLE orders ADD COLUMN receiver_name VARCHAR(100) NULL, ADD COLUMN receiver_phone VARCHAR(30) NULL, ADD COLUMN receiver_address VARCHAR(255) NULL, ADD COLUMN payment_method VARCHAR(20) NOT NULL DEFAULT 'mock';`
- [ ] 2. db 호스트(172.16.130.11)에 적용, `SHOW COLUMNS FROM orders` 로 4개 컬럼 확인.
- [ ] 3. `schema.sql`의 orders 정의에 동일 컬럼 반영(재생성 시 일관).

### Task 2: Db 헬퍼 트랜잭션 보조 + PBKDF2 유틸
**Files:** Create `app/shop-api/src/main/java/com/fresh/shop/Pw.java`; Modify `Db.java`(필요 시 `update`/`insert` 헬퍼 확인).
**Interfaces:** Produces — `Pw.hash(String)`→`String`, `Pw.verify(String plain, String stored)`→`boolean`.

- [ ] 1. `Pw.hash`: SecureRandom salt(16B) + PBKDF2WithHmacSHA256(120000, 256bit) → `pbkdf2$120000$<b64salt>$<b64hash>`.
- [ ] 2. `Pw.verify`: 저장 문자열 파싱 후 동일 파라미터로 재계산, 상수시간 비교.
- [ ] 3. 검증: 로컬 `javac`/간이 main 또는 배포 후 register→login 왕복으로 확인(Task 3에서).

### Task 3: 인증 API (AuthServlet)
**Files:** Create `AuthServlet.java` (`@WebServlet({"/api/auth/register","/api/auth/login","/api/auth/me","/api/auth/logout"})`).
**Interfaces:** Consumes — `Pw`. Produces — HttpSession attr `memberId`,`memberName`; helper로 다른 서블릿이 `(Integer) session.getAttribute("memberId")` 사용.

- [ ] 1. `POST /register`: {email,password,name,phone?} → email 중복 409, 유효성 400, 성공 201 {id,email,name} + 세션 로그인.
- [ ] 2. `POST /login`: {email,password} → `Pw.verify` 실패 401, 성공 200 {id,name} + 세션 설정.
- [ ] 3. `GET /me`: 세션 있으면 200 {id,email,name}, 없으면 401.
- [ ] 4. `POST /logout`: 세션 무효화 200.
- [ ] 5. 검증(배포 후): register→me(200)→logout→me(401)→login→me(200); 중복 register 409; 틀린 비번 401.

### Task 4: 상품 검색/정렬 + 장바구니 API
**Files:** Modify `ProductServlet.java`; Create `CartServlet.java`(`@WebServlet({"/api/cart","/api/cart/*"})`).
**Interfaces:** Consumes — 세션 `memberId`. Produces — cart 행 {productId,name,price,quantity,stock}.

- [ ] 1. `GET /api/products?q=&categoryId=&sort=`: q는 `name LIKE ?`(바인딩), categoryId 필터, sort=`latest`(기본, id DESC)|`price_asc`|`price_desc`. 기존 전체목록 동작 보존.
- [ ] 2. `GET /api/cart`: 미로그인 401, 로그인 시 내 cart_items 조인 반환.
- [ ] 3. `POST /api/cart`: {productId,quantity} → 재고 확인, UPSERT(`uq_cart`), 200 장바구니 반환. 미로그인 401.
- [ ] 4. `POST /api/cart/{productId}`: {quantity} → 0이면 삭제, 그 외 수량설정(재고 초과 409). 미로그인 401.
- [ ] 5. 검증: 로그인 쿠키로 담기/수량변경/삭제 반영, 미로그인 401, 특수문자 q 안전.

### Task 5: 다중품목 주문 API 확장 (OrderServlet)
**Files:** Modify `OrderServlet.java`.
**Interfaces:** Consumes — 세션 `memberId`, cart_items. Produces — order+order_items, 재고 차감.

- [ ] 1. `POST /api/orders`: 미로그인 401. body {items?:[{productId,quantity}], useCart?:true, receiverName,receiverPhone,receiverAddress}. items 없고 useCart면 cart_items 사용.
- [ ] 2. 트랜잭션: 각 품목 `SELECT ... FOR UPDATE` 재고확인(초과 409 롤백), order insert(총액=서버 재계산, status=paid, payment_method=mock, 배송정보), order_items insert, 재고 차감, 사용한 cart 비우기.
- [ ] 3. 빈 품목/없는 상품 400/404. 성공 201 {orderId,total,status}.
- [ ] 4. `GET /api/orders`: 미로그인 401, 본인 주문 목록(품목·배송지·상태) 반환. `GET /api/orders/{id}` 본인 것만.
- [ ] 5. 검증: 다중품목 주문→재고 차감 확인→주문내역 노출; 재고초과 409 후 차감 없음; 미로그인 401.

### Task 6: 고객 SPA (정적)
**Files:** Create `app/shop/index.html`, `app/shop/app.js`, `app/shop/style.css`.
**Interfaces:** Consumes — 모든 `/api/*`. 해시 라우팅 `#/`,`#/search?q=`,`#/product/:id`,`#/cart`,`#/checkout`,`#/orders`,`#/login`,`#/signup`.

- [ ] 1. 셸/라우터/상단바(로고·검색바·로그인상태·장바구니수) + 신선식품 톤 CSS(seller/admin과 동일 팔레트 변수).
- [ ] 2. 홈/카테고리: 카테고리 탭 + 상품 그리드(카드: 이미지자리·이름·가격·재고배지·담기).
- [ ] 3. 상품상세: 설명·수량·장바구니담기·바로구매.
- [ ] 4. 장바구니: 품목/수량변경/삭제/합계/주문하기.
- [ ] 5. 체크아웃: 배송지 폼 + 모의결제 → `POST /api/orders` → 주문완료 화면.
- [ ] 6. 회원가입/로그인/로그아웃, 주문내역.
- [ ] 7. 검증: 브라우저에서 전 흐름 클릭 완주.

### Task 7: 배포
**Files:** Modify proxy `/etc/nginx/conf.d/default.conf`(shop.fresh.com `location /`를 정적 루트로), 정적 파일 `172.16.110.12:/var/www/shop/`; WAR 재빌드·shopapi 재배포.
- [ ] 1. shopapi: `mvn package`(로컬) → `ROOT.war` scp → Tomcat 재기동, `/api/health` db:up.
- [ ] 2. proxy: `/var/www/shop`에 SPA 업로드, `shop.fresh.com` `location /` → `root /var/www/shop; try_files $uri $uri/ /index.html;`(SPA 폴백), `/api/`는 WAF 유지. `nginx -t` && reload.

### Task 8: End-to-end 검증 (내 PC)
- [ ] 1. `--resolve shop.fresh.com:443:172.16.110.12`로: 비로그인 홈/검색/상세, 회원가입→로그인→me, 장바구니 담기/수량/삭제, 체크아웃→주문생성(다중)→재고차감→주문내역.
- [ ] 2. 경계: 재고초과 409, 미로그인 결제 401, 중복가입 409, 틀린 로그인 401.
- [ ] 3. 브라우저 렌더 확인(홈·장바구니·주문완료).

### Task 9: 부록 기록
- [ ] `부록.md` Part 8: 고객몰 Phase 1 구축 내역·설정변경·검증결과. 테스트로 생성된 더미 회원/주문 정리.
