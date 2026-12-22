# 신선마켓 쇼핑몰 구축 — 설계 문서 (1차: API 우선 수직 슬라이스)

> 작성일: 2026-12-20 · 상태: **완료** (2026-12-20 구현, `부록.md` Part 6)
> 범위: "정상 동작하는 몰 먼저" 중 **1차 수직 슬라이스**(DB → API → proxy/WAF 경로연결). 보안 강화는 의도적으로 다음 단계로 미룸.

## 1. 목적 / 왜

신선마켓 서버들에는 런타임(nginx·Apache+ModSec·Tomcat·MySQL·NFS)만 올라와 있고 **실제 이커머스 애플리케이션이 전무**하다(2026-12-20 실측, `부록.md` Part 5). 이 문서는 그 위에 **동작하는 쇼핑몰**을 올리는 첫 걸음으로, 외부 요청이 `proxy → WAF → 백엔드 API → DB`까지 끝까지 흐르는 **검증 가능한 한 줄기**를 만든다. 사용자 선택: **정상 동작 우선, 취약점 의도는 나중**. 단 기존의 약한 설정(EOL 런타임, 내부 평문 HTTP, 광범위 DB 계정)은 이번 단계에서 **고치지 않고 그대로 둔다**(동작 우선 + 추후 진단 취지 보존).

## 2. 목표 / 비목표 / 금지

**목표(1차)**
- `fresh_db`에 쇼핑몰 핵심 스키마 + 시드 데이터 적재.
- shopapi(Tomcat/Java)에 최소 REST API 배포, fresh_db 연결.
- `proxy(nginx) → WAF(Apache) → shopapi(Tomcat)` 경로를 실제로 연결.
- 외부에서 `GET /api/products`가 시드 상품 목록을 JSON으로 끝까지 반환하는 것을 end-to-end로 확인.

**비목표(1차, 다음 단계)**
- 고객 스토어프론트 화면(shopweb/Windows) — **사용자가 직접**(§7 참조).
- 관리자 콘솔(admin/PHP), 판매자센터(seller/nginx) 애플리케이션.
- 결제 연동, 배송사(QuickArrival) API 연동, Tailscale.

**금지(anti-goals)**
- 이번 단계에서 보안 하드닝으로 환경을 바꾸지 않는다(TLS 강제, DB 계정 축소, ModSec On 전환 등 금지 — 동작 확인이 끝과 섞이지 않게).
- 운영 데이터처럼 보일 가짜 개인정보 생성 금지(시드는 명백한 더미).

## 3. 제약

- **스택 고정**: 티어별 기술은 기존 서버를 그대로 사용한다.
  - db `172.16.130.11` MySQL 8.0, DB명 `fresh_db`, 계정 `fresh_admin@%`(기존).
  - shopapi `172.16.120.13` CentOS 7, Tomcat **8.5.43**(`/opt/tomcat`, :8080), OpenJDK **1.8**.
  - waf `172.16.110.11` Apache 2.4 + mod_security2(현재 sites=기본, 백엔드 ProxyPass 없음).
  - proxy `172.16.110.12` nginx 1.14, `shop.fresh.com` 443 TLS(자체서명) → 현재 `proxy_pass http://172.16.110.11`.
- **접근**: 리눅스 호스트는 내 PC에서 root 키로 SSH 가능. **shopweb(Windows 2012R2 `172.16.120.11`)는 접근 수단 없음** → 1차 범위 밖.
- **빌드 도구**: devbuild에 JDK/Maven 없음(node·git·build-essential만). Java WAR 빌드 토굴 필요(§5.2).

## 4. 접근 방식 (검토 대안)

- **A. API 우선 수직 슬라이스 (채택)** — 접근 가능한 리눅스만으로 DB+API+경로연결을 먼저 세운다. 실제 proxy/WAF 체인을 통과하는 동작을 가장 빠르게 검증하고, 모든 상위 티어가 의존할 DB·API 기반을 먼저 확보. 단점: 1차엔 눈에 보이는 화면이 없음(JSON).
- B. 리눅스 임시 스토어프론트 — seller(nginx)에 고객 화면을 먼저. 장점: 즉시 클릭 가능. 단점: 설계상 스토어프론트=Windows shopweb이라 임시 배치가 되고 추후 이전 필요(이중 작업).
- C. Windows까지 한 번에 — 설계대로 shopweb에 구축. 단점: 지금 접근 불가, 범위가 커 1차 동작 확인이 늦고 위험.

→ 사용자 결정: **A 채택, Windows 작업은 분리해 사용자가 수행**.

## 5. 설계 (결정된 how)

### 5.1 DB 스키마 (`fresh_db`, MySQL 8)

신선식품 몰 기준 최소 세트. 엔진 InnoDB, utf8mb4.

- `categories(id PK, name, slug UNIQUE, created_at)`
- `members(id PK, email UNIQUE, password_hash, name, phone, address, role ENUM('customer','seller','admin'), created_at)`
- `products(id PK, category_id FK→categories, seller_id FK→members, name, description TEXT, price INT, stock INT, image_path, created_at)`
- `orders(id PK, member_id FK→members, status ENUM('pending','paid','shipped','done','cancelled'), total_amount INT, created_at)`
- `order_items(id PK, order_id FK→orders, product_id FK→products, quantity INT, unit_price INT)`
- `cart_items(id PK, member_id FK→members, product_id FK→products, quantity INT, UNIQUE(member_id,product_id))`

**시드(더미)**: 카테고리 4(채소·과일·정육·수산), 상품 약 10, 회원 2(customer 1 / seller 1). 비밀번호는 더미 해시.
**적재 방식**: `schema.sql` + `seed.sql`를 db 호스트에서 `mysql fresh_db < ...` 로 적재. 앱 연결 계정은 기존 `fresh_admin@%` 사용(1차 유지, 하드닝 대상으로 기록).

### 5.2 shopapi REST API (Tomcat 8.5 / Java 8)

- 산출물: `shop-api.war` → shopapi `/opt/tomcat/webapps/`에 배포(컨텍스트 `/api` 또는 ROOT에 `/api/*` 매핑).
- 의존: servlet-api(Tomcat 제공), `mysql-connector-j`, JSON 직렬화(Gson 등). JDBC로 `jdbc:mysql://172.16.130.11:3306/fresh_db`.
- 엔드포인트(1차):
  - `GET /api/categories`
  - `GET /api/products` (옵션 `?category=<slug>`)
  - `GET /api/products/{id}`
  - `POST /api/orders` (body: memberId + items[]) → orders/order_items 생성, 재고 차감
  - `GET /api/health` (경로 점검용)
- **빌드 토굴 결정(내 판단)**: devbuild에 `openjdk-8-jdk` + `maven` 설치해 Maven으로 WAR 빌드 후 shopapi로 scp 배포. (대안: shopapi의 JDK로 javac 수동 빌드 — 더 번거로워 비채택.) devbuild에 패키지 설치가 생기는 점은 승인 사항.

### 5.3 proxy → WAF → API 경로

- WAF(Apache) 가상호스트에 리버스프록시 추가: `ProxyPass /api/ http://172.16.120.13:8080/api/` + `ProxyPassReverse`. `mod_proxy`/`mod_proxy_http` 활성.
- proxy(nginx)는 이미 `proxy_pass http://172.16.110.11`(WAF)로 전달 중 → 추가 변경 최소. 필요 시 `/api/` location 명시.
- ModSec는 현재 설정(DetectionOnly 포함) 유지 — 동작을 막지 않음.
- **검증**: 외부에서 `curl -k --resolve shop.fresh.com:443:<proxy> https://shop.fresh.com/api/products` → 시드 상품 JSON 수신. (+ `/api/health` 200.)

### 5.4 빌드/배포 흐름

devbuild에서 소스 작성·빌드 → `shop-api.war` 산출 → shopapi로 scp → Tomcat 재기동. SQL은 db 호스트로 scp 후 적재. 공유가 필요하면 nfs `/srv/nfs/shop` 사용. 소스는 repo(LeJus-Fresh) 또는 devbuild에 보관(위치는 승인 시 확정).

## 6. 빌더에게 남기는 것

- 상품 이미지: 1차는 `image_path` 문자열만(실제 파일은 다음 단계, nfs 후보).
- 인증/세션: 1차 API는 비인증 조회 + 단순 주문 생성(로그인 흐름은 다음 단계).
- 패키지 버전 핀, 에러 응답 포맷(JSON) 등 세부는 빌더 재량.

## 7. Windows 작업 요약 (사용자 수행 — shopweb 고객 스토어프론트)

설계상 **고객이 보는 쇼핑몰 화면**은 shopweb(`172.16.120.11`, Windows Server 2012 R2)에 올라간다. 지금 접근 수단이 없어 1차 범위에서 제외하며, 아래는 사용자가 직접 할 일이다.

1. **접근 수단 마련**: RDP 또는 WinRM 활성화(또는 직접 콘솔). 가능하면 내 PC에서 접근할 방법 알려주면 이후 연동 지원.
2. **웹 서버**: IIS(기본) 또는 선택한 웹스택 설치, 80/443 리스닝.
3. **스토어프론트 페이지**: 상품 목록/상세/장바구니 화면. 데이터는 `https://shop.fresh.com/api/...`(이번에 만드는 API) 호출로 채움 — 즉 **API가 먼저 서면 화면만 붙이면 됨**.
4. **경로**: 외부 노출은 `proxy → WAF → shopweb`가 되도록(현재 proxy는 WAF로, WAF가 `/`를 shopweb로 보내도록 추후 구성 — 이건 내가 리눅스 쪽에서 지원 가능).
5. 완료되면 알려주면 API 연동·경로연결·end-to-end 확인을 이어서 지원.

## 8. 승인받을 사항 (요약)

- 이 1차 범위(DB+API+경로연결, 화면/관리자/판매자 제외).
- 약한 설정 유지(하드닝 안 함).
- devbuild에 JDK8+Maven 설치(빌드용).
- 소스/산출물 보관 위치(기본 제안: repo 내 `app/` 또는 devbuild).
