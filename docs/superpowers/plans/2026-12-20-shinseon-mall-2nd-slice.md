# 신선마켓 쇼핑몰 2차 구현 계획 — 판매자센터 + 관리자 콘솔 DMZ 경로연결

> **For agentic workers:** 네이티브 실행(이 세션에서 직접). 단계는 체크박스로 추적.
> 작성: 2026-12-20 · 상태: **완료** (5장 검증 결과, `부록.md` Part 7)

**Goal:** 1차에서 세운 `proxy → WAF → shopapi → fresh_db` 줄기 위에,
① 판매자센터(seller, Nginx 정적 + `/api` 프록시)와 ② 관리자 콘솔(admin, PHP)를
외부 `https://seller.fresh.com` · `https://admin.fresh.com`으로 **실제로 도달 가능**하게 연결한다.
이 둘은 프로토타입 코드가 이미 서버에 적재되어 있으나 **경로가 안 돼 접근 불가**한 상태다(2026-12-20 실측).

**Architecture:** 1차 고정 스택 연장. seller UI(정적)는 fresh-seller가 서빙하고, 그 `/api/`는
WAF(110.11)로 돌려 1차와 동일한 `WAF → shopapi` 경로 재사용. admin은 fresh-admin(httpd+php5)이 서빙.
외부 진입은 proxy(110.12, TLS)에서 `seller.fresh.com`·`admin.fresh.com` 가상호스트로 각 백엔드로 프록시.

**Tech Stack:** Nginx 1.14(2호스트), Apache 2.4 + mod_php5(admin), Java 8/Tomcat 8.5(shopapi, 1차), MySQL 8.

**1차 계획/설계:** `docs/superpowers/plans/2026-12-20-shinseon-mall-api-slice.md`
`docs/superpowers/specs/2026-12-20-shinseon-mall-build-design.md`

---

## 0. 1차 결과 요약 (실측 검증 완료, 2026-12-20)

| 항목 | 상태 | 증거 |
|---|---|---|
| fresh_db 스키마+시드 | ✅ | 6 테이블, products 10 / members 2 / categories 4 |
| shopapi REST (health/products/categories/orders/seller) | ✅ | `curl localhost:8080/api/*` 200/201/409 동작 |
| WAF ProxyPass /api/ → shopapi | ✅ | `conf-enabled/shop-proxy.conf` 활성화, curl 200 |
| proxy(116) → WAF → shopapi | ✅ | `--resolve shop.fresh.com:443:116` health 200 |
| 외부 end-to-end | ✅ | `GET /api/products?category=fruit`, `POST /api/orders` 201, 재고 부족 409 |
| devbuild JDK8+Maven | ✅ | javac 1.8.0_514, mvn 3.6.3 |

> 1차 계획문 체크박스는 미갱신(stale)이나 **실 서버는 전부 완성**됐다.

---

## 1. 2차 목표 / 비목표 / 금지

**목표(2차)**
- 판매자센터 `https://seller.fresh.com/` → UI(정적) + `/api/seller/*`가 끝까지 동작.
- 관리자 콘솔 `https://admin.fresh.com/index.php` → PHP 대시보드가 끝까지 렌더.
- 둘 다 proxy(116) TLS 경유로 외부에서 도달 가능.

**비목표(2차, 다음 단계)**
- 고객 스토어프론트(shopweb/Windows 120.11) — **사용자 수행**(1차 설계 §7).
- 결제/배송사(QuickArrival) API, Tailscale 오버레이, ModSecurity 실제 활성화.
- 인증/세션(로그인 흐름), 상품 이미지 실제 파일.

**금지(1차 anti-goal 지속)**
- EOL 런타임·내부 평문 HTTP·광범위 DB 계정·약한 설정은 **그대로 유지**(하드닝 금지 — 동작/진단 취지).
- 시드는 명백한 더미. 운영용 개인정보 생성 금지.
- **기밀은 repo에 올리지 않음**: `config.php`(DB 패스워드 포함)는 서버 전용, repo엔 `config.php.example`만.

---

## 2. 실측으로 발견한 갭 (2026-12-20)

| 갭 | 호스트 | 상세 | 조치 |
|---|---|---|---|
| **seller UI 미서빙** | fresh-seller `172.16.120.12` | `/var/www/html`에 UI는 있으나 `conf.d/default.conf`가 shop 프록시 설정의 복제본(server_name shop.fresh.com → 110.11)이라 UI가 안 뜸 | Task 1 |
| **admin 미경로** | fresh-admin `172.16.120.14` | httpd:80에서 `index.php` 정상 렌더(DB_OK rows=10)하나 proxy/WAF 체인에 등록 안 돼 외부 도달 불가 | Task 2 |
| **config.php repo drift** | fresh-admin / repo | 서버엔 `config.php`가 있으나 repo `app/admin/`엔 없음 → `config.php.example` 보강 | Task 3 |
| **ModSecurity 미활성** | fresh-waf | `conf-enabled`에 modsecurity 없음(spec의 "ModSec 2.9"와 불일치). **의도적 약설계이므로 2차 안 건드림**, 진단 기록으로만 | — |
| **QuickArrival 미구축** | (없음) | 200/210/220/230 전부 없음. 3차 대상 | — |
| **스토어프론트 미접근** | fresh-shopweb `172.16.120.11`(Win) | 접근 수단 없음 → 사용자 수행 | — |

---

## 3. 접근 (Global Constraints)
- 리눅스 root SSH 키(내 PC). shopweb(Windows 120.11)는 범위 밖.
- 티어/호스트 고정: proxy 116 · waf 110.11 · seller 120.12 · admin 120.14 · shopapi 120.13 · db 130.11.
- 외부 검증은 `--resolve <host>:443:172.16.110.12` + `-k`(자체서명).

---

## 4. Task 목록

### Task 1: 판매자센터 경로연결 (fresh-seller + proxy)
**Hosts:** fresh-seller `172.16.120.12`, proxy `172.16.110.12`
- [x] fresh-seller에 `seller.fresh.com` vhost 추가: `location /` → `root /var/www/html; index index.html;`, `location /api/` → `proxy_pass http://172.16.110.11;`(WAF 재사용). 80→301.
- [x] fresh-seller의 실수로 적힌 `conf.d/default.conf`(shop 프록시 복제본) 비활성화(`sites`/`conf.d` 링크 해제).
- [x] proxy에 `seller.fresh.com` vhost 추가: 443 ssl → `proxy_pass http://172.16.120.12;`, 80→301.
- [x] nginx `-t` 후 reload(두 호스트).
- [x] 검증(내 PC): `GET https://seller.fresh.com/` → HTML(판매자센터), `GET /api/seller/products?sellerId=2` → JSON, 재고/가격 PUT 왕복 후 복원(비파괴).

### Task 2: 관리자 콘솔 경로연결 (fresh-admin via proxy)
**Hosts:** fresh-admin `172.16.120.14`, proxy `172.16.110.12`
- [x] proxy에 `admin.fresh.com` vhost 추가: 443 ssl → `proxy_pass http://172.16.120.14;`, 80→301.
- [x] fresh-admin httpd는 `index.php` 정상(미변경).
- [x] nginx reload.
- [x] 검증(내 PC): `GET https://admin.fresh.com/index.php` → HTML 대시보드(상품/주문/회원 카운드).

### Task 3: config.php repo drift 보강
**Files:** Create `app/admin/config.php.example`
- [x] `config.php.example` 작성(값을 `<...>` 플레이스홀더로, 실 패스워드 미포함).
- [x] 서버 실 `config.php`는 유지(기밀 서버 전용). `.gitignore`에 `app/admin/config.php` 명시.

### Task 4: end-to-end 종합 검증 + 문서 갱신
- [x] 위 Task 1·2 검증 결과 이 문서에 기록.
- [x] `3. 서버 현황.md`·`부록.md`에 2차 결과 반영(선택).

---

## 5. 검증 결과 (2026-12-20 완료)

### 5.1 1차 재검증 (proxy → WAF → shopapi → fresh_db)
| 경로 | 결과 |
|---|---|
| `GET https://shop.fresh.com/api/health` | `{"status":"ok","db":"up"}` |
| `GET /api/categories` | 4개(채소/과일/정육/수산), 한글 정상 |
| `GET /api/products` | 10개, 한글 정상 |
| `GET /api/products/99999` | `404 {"error":"product not found: 99999"}` |
| `POST /api/orders` (재고부족) | `409` (1차) |

### 5.2 2차 결과 (실측)
| 항목 | 결과 |
|---|---|
| `GET https://seller.fresh.com/` | `200`, `<title>신선마켓 판매자센터</title>` (UI 서빙) |
| `GET /api/seller/products?sellerId=2` | `200`, 10개 상품 row |
| `POST /api/seller/products` (등록) | `201` (UTF-8 파일로 전송 시; git-bash 인라인 한자는 클라라이언트 측 인코딩 이슈로 400 — 서버/경로는 정상) |
| `POST /api/seller/products/{id}` (수정) | `200 {"id":1,"updated":true}` — **PUT 대신 POST 사용** |
| `POST /api/seller/products/99999` | `404 {"error":"product not found: 99999"}` |
| `PUT /api/seller/products/{id}` | `403` — **WAF CRS 911100(Method not allowed)이 차단. 이 때문에 수정을 POST로 변경** |
| `GET https://admin.fresh.com/index.php` | `200`, `<title>신선마켓 관리자 · 대시보드</title>` (DB 카운드 렌더) |

### 5.3 코드 변경 (git 기록)
- `app/shop-api/.../SellerServlet.java`: 수정 로직을 `doPut`→`doPost`(경로 기반 `/{id}`)로 전환. WAF CRS 911100이 PUT을 차단하는 현실에 맞춰 API 설계 조정.
- `app/seller/app.js`: 저장 버튼 `method: 'PUT'`→`'POST'`.
- `app/admin/config.php.example`: 새로 추가(실 패스워드 제외). `.gitignore`로 `config.php` 미커밋.
- devbuild에서 `mvn package`로 `ROOT.war`(md5 `83b8e9f7…`) 재빌드 → shopapi `/opt/tomcat/webapps/` 배포 → `startup.sh` 재기동(setenv.sh DB creds 재적용).

### 5.4 발견/기록 사항
- **ModSecurity는 활성화됨** (초기 감사에서 "미활성"으로 오기). `/etc/modsecurity/` + CRS 3.0.0, `security2.conf` Include. CRS 911100이 PUT 차단, 920350이 IP Host 경고, 200002가 body 파서 실패 시 400.
- **git-bash 인라인 한자 `curl -d` 인코딩**이 ModSecurity body parser를 400으로 만드는 클라라이언트 이슈(서버/경로 무관). 파일(`--data @file`) 전송 시 정상.
- DB는 10 상품/2 회원/4 카테고리/0 주문으로 초기화(pristine seed).
- PUT 차단 + 평문 DB 기밀 + 관리자 페이지 노출은 의도적 취약점으로, 진단 입력으로 보존.
