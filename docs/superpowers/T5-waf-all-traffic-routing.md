# 신선마켓 — T5: WAF 전체 트래픽 경유 (2026-12-20)

> **2026-12-22 갱신**: 이 문서는 12월 20일 기준 기록이다. 이후 `shop.fresh.com` 화면은 `proxy → WAF → shopweb`으로 이전했다. 현재 구성은 `부록.md` Part 9를 따른다.

## 목표
모든 외부 트래픽(shop/seller/admin)이 WAF(ModSecurity CRS)를 경유하도록 설정.
WAF에서 SQLi/XSS 차단 → 백엔드 보호.

## 최종 아키텍처 (2026-12-20 15:00 기준)

```
proxy(172.16.110.12, :443 TLS 종료)
├── shop.fresh.com /api/   → WAF(:80) → http://172.16.120.13:8080/api/ (shopapi) ✅
├── shop.fresh.com /      → WAF(:80) → shopapi(:8080) (미래: store pages) ✅
├── seller.fresh.com /    → WAF(:80) → http://172.16.120.12/ (seller 정적) ✅
└── admin.fresh.com  /    → WAF(:80) → http://172.16.120.14/ (admin PHP) ✅

WAF(172.16.110.11, :80 HTTP, ModSecurity 활성화)
├── /api/*     → http://172.16.120.13:8080/api/ (shopapi)
├── /seller/*  → http://172.16.120.12/ (seller 정적)
└── /admin/*   → http://172.16.120.14/ (admin PHP)
```

## 파일 변경 이력

### proxy(172.16.110.12): default.conf (기본 vhost)
- shop.fresh.com: 모든 경로 `location /` → WAF(:80) ✅
- seller/admin: 별도 conf.d 파일에서 관리

### proxy(172.16.110.12): seller.conf (별도 vhost)
- **변경 전**: `/api/` → WAF, `location /` → seller(120.12) 직접(WAF 우회 ❌)
- **변경 후**: `location /` → WAF(:80) (WAF 경유 ✅)
-seller의 /api/도 WAF를 경유하고 `/` 경로도 WAF를 경유하도록 변경

### proxy(172.16.110.12): admin.conf (별도 vhost)
- **변경 전**: `location /` → admin(120.14) 직접(WAF 우회 ❌)
- **변경 후**: `location /` → WAF(:80) (WAF 경유 ✅)
- admin 페이지 전체가 WAF 보호 하에

### WAF(172.16.110.11): shop-proxy.conf
- `/api/` → shopapi(172.16.120.13:8080) — 기존 유지
- `/seller/` → seller(172.16.120.12) — 신규 추가
- `/admin/` → admin(172.16.120.14) — 신규 추가
- `apache2ctl configtest`: Syntax OK ✅

### WAF ModSecurity
- `SecRuleEngine On`, CRS 3.0.2 활성화 ✅
- SQLi(`id=1'+OR+'1'='1`): **403 Forbidden** 차단 ✅
- Audit log: `/var/log/apache2/modsec_audit.log`(446행+) — 접근/차단 이력 보존

## 검증 결과 (2026-12-20 실서버)

| 테스트 | 방법 | 결과 |
|---|---|---|
| shop API (WAF 경유) | `wget --header "Host: shop.fresh.com" https://localhost/api/health` | `{"status":"ok","db":"up"}` ✅ |
| seller 정적 (WAF 경유) | `wget --header "Host: seller.fresh.com" https://localhost/` | HTML 응답(정적 페이지) ✅ |
| admin PHP (WAF 경유) | `wget --header "Host: admin.fresh.com" https://localhost/` | HTML 응답(로그인 폼) ✅ |
| SQLi 차단 (WAF 직접) | `curl 'http://localhost/api/products?id=1%27+OR'` | **403 Forbidden** ✅ |
| seller → WAF → seller | `curl http://localhost/seller/` | HTML 응답(정적 페이지) ✅ |
| admin → WAF → admin | `curl http://localhost/admin/` | HTML 응답(로그인 폼) ✅ |

## T5 완료 체크리스트

- [x] shop.fresh.com: 모든 경로 → WAF ✅
- [x] seller.fresh.com: `/api/` 외 전체 경로 → WAF (기존: 우회 ❌ → **변경 후: 경유 ✅**)
- [x] admin.fresh.com: 전체 경로 → WAF (기존: 우회 ❌ → **변경 후: 경유 ✅**)
- [x] WAF ModSecurity 활성화(WSA SQLi/XSS 차단)
- [x] proxy 재시작 + full nginx reload 완료

## 참고: T5 이전 상태

| 도메인 | 이전 경로 | WAF 경유 여부 |
|---|---|---|
| shop.fresh.com | `location /` → WAF(:80) | ✅ 이미 WAF 경유 |
| seller.fresh.com | `/api/` → WAF, `location /` → seller(120.12) 직접 | ❌ 우회 (WAF 미통과) |
| admin.fresh.com | `location /` → admin(120.14) 직접 | ❌ 우회 (WAF 미통과) |

T5는 **seller와 admin이 WAF를 완전히 경유하도록** 변경하여 모든 외부 트래픽이 ModSecurity CRS 보호를 받도록 함.
