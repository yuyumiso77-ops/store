# 매장조사 통합관리 (store) — 작업 가이드 (CLAUDE.md)

FootJoy 본사용 **매장 조사·진열·사은품 통합 관리** 앱. Railway Node.js 단일 서버 + 정적 프런트엔드.
- 배포 도메인: `store-production-1ba3dada.up.railway.app`  (본사용 관리 화면: **`/admin`**)
- 자매 앱: **FJ Sales Operations**(매출 대시보드, 저장소 `yuyumiso77-ops/test`, `test-production-1ab926c5.up.railway.app`). 상단 메뉴로 상호 링크.

## 🔒 보안 (가장 중요 — 저장소가 PUBLIC)
- **비밀번호·계정·API 키·개인정보·내부 민감자료를 절대 커밋하지 않는다.**
  - 본사 로그인 계정 = `FJ_ACCOUNTS` 환경변수(Railway) 또는 `DATA_DIR/accounts.json`. 비상용 Basic 비번 = `ADMIN_PASSWORD` env.
  - `ANTHROPIC_API_KEY`(AI 요약용)는 Railway 환경변수에만.
- 회의록 등 내부 자료 링크는 비공개 아티팩트. 비밀번호는 채팅에 출력 금지.

## 로그인 (admin)
- `/admin`은 **FJ Sales와 같은 아이디/비밀번호**로 로그인(쿠키 `fj_auth`, HMAC 서명, 30일). 미로그인 시 `/login`으로 이동.
  - 계정 소스: `FJ_ACCOUNTS` env → `DATA_DIR/accounts.json`. 두 앱에 **같은 FJ_ACCOUNTS 값**을 넣어야 통일됨(도메인이 달라 쿠키는 공유 안 됨 → 앱별 1회 로그인).
  - 비상용 폴백: HTTP Basic `admin` / `ADMIN_PASSWORD`.
- 매장(staff)용 기록 화면(`/`)은 `STAFF_PASSWORD`(비우면 공개). `guard(req,res,'admin'|'staff')`로 분기.

## 배포 / 로컬
- **`git push origin main`** → Railway 자동 재배포. 빌드 단계 없음.
- 로컬: `PORT=5599 ADMIN_PASSWORD=admin1234 node server.js`. `/admin`은 Basic `admin:admin1234` 또는 FJ 계정 로그인.
- Playwright + Chromium 사전 설치. 스크린샷은 스크래치패드에. `cdn.jsdelivr.net`(폰트) 프록시 차단은 무해.

## 구조
- `server.js`: 라우트 `/admin`·`/api/admin/*`(조사 회차 reports/rounds, 고객 반응 evaluations, 진열 vmd/display, 사은품 gifts, 재고/판매/생산 import, AI 요약 `ai-summary*`), `/login`·`/logout`, 매장용 `/` 및 `/api/*`, 정적.
  - 데이터는 `DATA_DIR`(기본 `./data`, Railway는 볼륨) — `db.json`, 업로드 이미지/파일, `rounds/`.
- `public/admin.html`: 본사 관리 SPA. 상단 헤더 `header.brand-title` + 탭(`.modetabs`). CSS는 `style.css` + `admin-theme.css`.
- 공개 자산 화이트리스트(로그인 전): `/logo.png` 등. `/login`도 공개.
- AI 요약(`bulk-ai.js`): `/api/admin/ai-summary-all` 폴링. 키 없으면 비활성.

## 규칙
- 한국어 UI. 다크/라이트 모두 확인. 라이트 테마는 `admin-theme.css`가 주도(`body.admin`).
- 변경 후: `node -c server.js` → 로컬 서버 + Playwright 렌더/콘솔에러(0) 확인 → `git diff --stat` → `git push origin main`.
