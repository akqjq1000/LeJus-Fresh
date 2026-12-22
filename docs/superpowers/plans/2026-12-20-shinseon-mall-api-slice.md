# 신선마켓 쇼핑몰 1차(API 슬라이스) 구현 계획

> 상태: **완료** (2026-12-20, `부록.md` Part 6). 아래 체크박스는 작업 중 표시하지 않았다.

> **For agentic workers:** 네이티브 실행(이 세션에서 직접). 단계는 체크박스로 추적.

**Goal:** 외부 요청이 `proxy → WAF → shopapi(Tomcat/Java) → fresh_db`까지 흐르는 동작하는 상품/주문 REST API 한 줄기를 세운다.

**Architecture:** 고정 스택 위 수직 슬라이스. MySQL 스키마+시드 → Java servlet WAR(Tomcat 8.5/JDK8) → Apache(WAF) ProxyPass → nginx(proxy) TLS 진입. 약한 설정은 유지(하드닝 없음).

**Tech Stack:** MySQL 8, Java 8 servlet + JDBC(mysql-connector-j) + Gson, Maven, Tomcat 8.5.43, Apache mod_proxy, nginx.

**Spec:** `docs/superpowers/specs/2026-12-20-shinseon-mall-build-design.md`

## Global Constraints
- 티어별 기술/호스트 고정(§3). 런타임 버전 변경·하드닝 금지.
- DB 연결 계정은 기존 `fresh_admin@%` 사용(1차 유지).
- 소스 보관: repo `app/shop-api/`. 시드 데이터는 명백한 더미.
- 접근: 리눅스 root SSH 키(내 PC). shopweb(Windows)는 범위 밖.

## Review Focus
- `GET /api/products?category=<slug>` 없는 카테고리 → 빈 배열 + 200(500 아님).
- `GET /api/products/{id}` 없는 id → 404 JSON.
- `POST /api/orders` 재고 부족/없는 product → 4xx + 메시지, 주문 미생성.
- DB 연결 실패 시 → 500 JSON(스택트레이스 노출은 1차 허용, 기록).
- 한글 상품명 → utf8mb4 깨짐 없이 JSON 반환.

---

### Task 1: fresh_db 스키마 + 시드
**Files:** Create `app/db/schema.sql`, `app/db/seed.sql`  · Host: db `172.16.130.11`
- [ ] schema.sql 작성: categories/members/products/orders/order_items/cart_items (설계 §5.1, InnoDB, utf8mb4, FK).
- [ ] seed.sql 작성: 카테고리 4, 상품 ~10, 회원 2(customer/seller), 더미 비밀번호 해시.
- [ ] 적재: db 호스트로 scp 후 `mysql fresh_db < schema.sql && mysql fresh_db < seed.sql`.
- [ ] 검증: `mysql -N fresh_db -e "show tables"` 6개, `select count(*) from products` ≥ 10, 한글명 정상.

### Task 2: devbuild 빌드 환경
**Host:** devbuild `172.16.150.11`
- [ ] `apt-get install -y openjdk-8-jdk maven` (사용자 승인된 설치).
- [ ] 검증: `javac -version`(1.8), `mvn -v` 정상.

### Task 3: API 소스 작성 + WAR 빌드
**Files:** Create `app/shop-api/pom.xml`, `src/main/java/.../*.java`, `src/main/webapp/WEB-INF/web.xml`
**Produces:** `shop-api.war` (contextRoot `/api` 또는 ROOT에 `/api/*`)
- [ ] Maven 프로젝트: packaging war, servlet-api provided, mysql-connector-j, gson.
- [ ] JDBC util: `jdbc:mysql://172.16.130.11:3306/fresh_db`, 계정 fresh_admin.
- [ ] 서블릿/엔드포인트: `/api/health`, `/api/categories`, `/api/products`(+?category), `/api/products/{id}`, `POST /api/orders`(재고 차감, 트랜잭션). Review Focus 케이스 처리.
- [ ] 빌드: devbuild에서 `mvn -q package` → `shop-api.war` 산출.
- [ ] 검증(로컬): war 생성 확인, `jar tf` 로 WEB-INF/classes 포함 확인.

### Task 4: shopapi 배포
**Host:** shopapi `172.16.120.13` (Tomcat `/opt/tomcat`)
- [ ] war scp → `/opt/tomcat/webapps/`, mysql-connector-j 가 war에 포함(또는 Tomcat lib).
- [ ] Tomcat 재기동(기존 기동 방식 확인 후 동일하게).
- [ ] 검증: shopapi에서 `curl -s localhost:8080/api/health` 200, `/api/products` 시드 JSON. db 방화벽/바인드(3306 0.0.0.0) 이미 OK.

### Task 5: WAF ProxyPass + proxy 경로
**Hosts:** waf `172.16.110.11`, proxy `172.16.110.12`
- [ ] waf Apache: `a2enmod proxy proxy_http`, 가상호스트에 `ProxyPass /api/ http://172.16.120.13:8080/api/` + `ProxyPassReverse`, reload.
- [ ] proxy nginx: 현재 `proxy_pass http://172.16.110.11` 유지(필요 시 `/api/` location 확인), reload.
- [ ] 검증: waf에서 `curl -s localhost/api/products` JSON; proxy에서 `curl -sk https://localhost/api/products -H 'Host: shop.fresh.com'` JSON.

### Task 6: 외부 end-to-end 검증
- [ ] 내 PC에서 `curl -sk --resolve shop.fresh.com:443:172.16.110.12 https://shop.fresh.com/api/products` → 시드 상품 JSON.
- [ ] `/api/health` 200, 한글명 정상, Review Focus 케이스 1~2개 스팟 확인.
- [ ] 부록.md에 1차 구축 결과 기록(선택).
