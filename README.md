# 반품정산킷 (ReturnSettleKit) v1.0 — v48_returnsettle_kr

쿠팡·스마트스토어·지마켓 등 **오픈마켓 셀러용 반품 정산 도구**입니다. 반품·교환·취소 한 건의 **회수비·왕복택배비·재포장·폐기/할인 손실**을 입력하고 **귀책사유**(구매자 변심 / 판매자 오배송·불량 / 택배사 파손·분실 / 기타)를 고르면 **환불 차감액·실환불액·판매자 부담·택배사 청구액·순손실**을 자동 계산합니다. **택배사 클레임 근거(청구액·접수 기한 D-day·증빙 체크리스트 6·청구 문구)**, **CS 안내 문구 1클릭 복사**, **A4 반품손실 리포트 인쇄/PDF**, **CSV 2종·JSON 백업/복원**까지 담은 단일 HTML 완제품입니다.
설치 0 · 회원가입 0 · 서버 전송 0 · 외부 CDN 0 · localStorage 3키(`returnsettle_v1_cases` · `returnsettle_v1_active` · `returnsettle_v1_settings`)만 사용합니다. 조명·기존 회사명과 무관한 트랙 B 48호(국내)입니다.

| 항목 | 내용 |
|---|---|
| 폴더 | `work/independent_ventures/v48_returnsettle_kr/` |
| 체험판 URL | https://lightpia74.github.io/returnsettle/ (저장소 `lightpia74/returnsettle`) |
| 정식판 | `dist/pro/index.html` · `dist/판매용/ReturnSettleKit_v1.0.zip` |
| 가격 | **크몽 12,000원 싱글 · 코드마켓 12,000원 · 재능넷 12,000원 · 크티 9,000원** (마켓 등록은 별도 담당 — 원고·이미지·`_upload/` 준비) |
| 브랜드 로고 | `../assets/elloo_icon_b64.txt`(최종 확정 시안 4 · 160×160 WebP data URI 3,235자)를 파비콘 + 상단 흰색 라운드 배지 `<img id="ellooImg">` 36×36 (`aspect-ratio:1/1; object-fit:contain`) |

## 1. 폴더 구조

```
v48_returnsettle_kr/
├─ src/
│  ├─ template.html      HTML 골격 ({{ELLOO_FAVICON}} · {{STYLE}} · {{BODY}} · {{APP_JS}})
│  ├─ style.css          화면 + A4 인쇄 CSS (@media print · @page A4 210×297mm)
│  ├─ body.html          화면 마크업 + DEMO/PRO 전용 블록(<!--DEMO-ONLY-->, <!--PRO-ONLY-->)
│  ├─ app.js             계산·렌더·CSV/JSON·시트·이벤트 (단일 IIFE, 서버 호출 0)
│  ├─ assemble.py        템플릿 + CSS + 본문 + JS + 엘루 WebP → src/index.html
│  └─ index.html         조립 산출물
├─ build.py              dist/pro/index.html · dist/demo/index.html 생성 + 정적 검사(--check)
├─ package.py            dist/판매용/ReturnSettleKit_v1.0.zip (index.html == dist/pro + 사용안내.txt + 사용안내.pdf)
├─ tools/make_guide_pdf.py   사용안내.txt → 사용안내.pdf (A4, NanumGothic)
├─ tests/qa.py           로컬 브라우저 QA (정식판+체험판, Python 독립 모델 전수 대조) → tests/qa_report.json
├─ tests/live_check.py   실서버 https://lightpia74.github.io/returnsettle/ 확인 + 스크린샷
├─ listing/kmong.md      크몽 원고(설명·FAQ 10)
├─ listing/markets.md    코드마켓·재능넷·크티 원고와 공통 규칙
├─ 사용안내.txt / .pdf   구매자 사용안내 (4쪽)
├─ screens/              QA 캡처 (pro_* · demo_*)
└─ dist/                 pro · demo · 판매용 ZIP
```

## 2. 핵심 계산 (v1.0)

```
결제금액 = 수량 × 판매단가
손실률 = 미개봉·개봉 0% · 할인 판매 → 입력 손실률(기본 30%) · 폐기 → 100%
재고 손실 = round(상품 원가 × 손실률 ÷ 100)
재포장비 = [재포장 필요] 체크 시 입력 재포장비, 아니면 0
왕복 택배비 = 출고 택배비 + 회수 택배비

[구매자 변심]
  환불 차감액 = 출고 택배비 + (구매자 직접 결제가 아니면 회수 택배비)
  구매자 회수비 보전 = 0
[판매자 오배송·불량 / 택배사 파손·분실 / 기타]
  환불 차감액 = 0
  구매자 회수비 보전 = 구매자가 회수비를 직접 결제했으면 회수 택배비

실환불액 = max(0, 결제금액 − 환불 차감액 + 구매자 회수비 보전)
판매자 직접 비용 = 출고 택배비 + (구매자 직접 결제가 아니면 회수 택배비) + 재포장비 + 재고 손실 + 기타 비용
판매자 부담액 = 판매자 직접 비용 + 구매자 회수비 보전
택배사 청구액 = 택배사 귀책일 때만 min(max(0, 실환불 + 판매자 직접 비용 − 결제금액),
                                round((상품가액 + 운송료) × 인정률 ÷ 100))
                 상품가액 = 상품 원가(0이면 결제금액)
순손실 = 실환불액 + 판매자 직접 비용 − 택배사 청구액 − 결제금액
       = 판매자 부담액 − 환불 차감액 − 택배사 청구액
접수 기한(참고) = 사고일 + 30일 · 회수 기한 = 반품 접수일 + 3일
```

## 3. 예시 데이터 (`[예시 불러오기]`)

스토어: 한빛스토어 · 김민준 · CJ대한통운 · 편도 3,000원 · 재포장비 1,500원 · 인정률 100%.

| # | 주문 | 귀책 | 결제 | 차감 | 실환불 | 판매자 부담 | 택배사 청구 | 순손실 |
|---|---|---|---:|---:|---:|---:|---:|---:|
| c1 | 쿠팡 20261215-0001 박서연 — 무선 미니 가습기 500ml | 구매자 변심 | 32,900 | 6,000 | 26,900 | 7,500 | 0 | 1,500 |
| c2 | 스마트스토어 20261216-0002 이지우 — 스테인리스 텀블러 600ml ×2 | 판매자 오배송·불량 | 37,800 | 0 | 40,800 | 7,500 | 0 | 7,500 |
| c3 | 지마켓 20261217-0003 최민호 — 도자기 머그컵 세트 4P | 택배사 파손·분실 | 24,000 | 0 | 24,000 | 17,000 | 17,000 | 0 |
| c4 | 11번가 20261212-0004 정하윤 — 캠핑 접이식 의자 | 구매자 변심(할인 30%) | 45,000 | 6,000 | 39,000 | 14,100 | 0 | 8,100 |
| 합계 | 4건 | | 139,700 | 12,000 | 130,700 | 46,100 | 17,000 | 17,100 |

- c2: 구매자가 회수비 3,000원 직접 결제 → 실환불 37,800 + 보전 3,000 = 40,800.
- c3: 상품 원가 11,000 · 폐기 100% → 재고 손실 11,000 · 판매자 부담 17,000 · 청구 기준 17,000(상품가액 11,000 + 운송료 6,000) · 청구 17,000 → 순손실 0. 사고일 2026-12-18 → 접수 기한 2027-01-17(D-29, 2026-12-19 기준), 증빙 4/6.
- c4: 상품 원가 22,000 × 30% = 재고 손실 6,600.
- 체험판은 앞 3건만(반품 3건 제한) 불러옵니다 — 결제 94,700 · 실환불 91,700 · 판매자 부담 32,000 · 청구 17,000 · 순손실 9,000.

## 4. 체험판 / 정식판

| 구분 | 체험판 (`dist/demo/index.html`) | 정식판 (`dist/pro/index.html`) |
|---|---|---|
| 저장 범위 | 반품 **3건** (추가·복제 차단, 과다 저장 로드·JSON 복원 절단) | 무제한 |
| A4 인쇄 | 화면 `.sh-wm` · 인쇄 `.pwm` 워터마크 “체험판 — 반품정산킷 정식판 아님” | 워터마크 0 |
| CSV | 반품정산 내역 CSV · 귀책별 집계 CSV 잠금 카드(`data-lock`) | `ReturnSettleKit_반품정산.csv` · `ReturnSettleKit_귀책별집계.csv` (UTF-8 BOM·CRLF·수식 주입 방어) |
| JSON | 잠금 카드 | `ReturnSettleKit_백업_YYYY-MM-DD.json` 저장 · 파일 선택 복원(거부 4종·정규화) |
| 안내 | 상단 체험판 배너 · `처음부터 시작` · 대기자 폼 `entry.1834814202` · 형제 무료 도구 48개 | 체험 문구 0 · 외부 링크/URL 0 |
| 공통 | CS 문구 1클릭 복사 · 택배사 청구 문구 복사 · 예시 불러오기 · 설정 · 클레임 체크리스트 | 동일 |

- 정식판 정적 검사: `var DEMO = false`, `체험`·`정식판`·`크몽`·`12,000원`·`demoBanner`·`data-lock=`·`docs.google.com`·`http://`/`https://` 0.
- 체험판 형제 링크 48개 = 1~47호 + 글로벌 Receipt2CSV(quotekit-demo · launchcheck · receiptkit · fieldlog · shiftcheck · yearend-kit · bidmargin · … · auctionbid(46호) · weddingbudget(47호) · receipt2csv).

## 5. 재현

```bash
cd work/independent_ventures/v48_returnsettle_kr
python3 src/assemble.py
python3 build.py            # 또는 --check
python3 tools/make_guide_pdf.py
python3 package.py          # → dist/판매용/ReturnSettleKit_v1.0.zip
LD_LIBRARY_PATH=/workspace/.pwlibs python3 tests/qa.py
LD_LIBRARY_PATH=/workspace/.pwlibs python3 tests/live_check.py
```

## 6. 주의(재현)

- 정식판 정적 금지어(`체험`·`정식판`·`크몽`·`12,000원`·`data-lock=`·`__RS_DEMO__`·`demoBanner`·`demoReset`)는 `<!--DEMO-ONLY-->` 블록의 `window.__RS_DEMO__`·배너·잠금 카드에만 있습니다. 공유 JS는 `window['__RS_DEMO'+'__']`·`$('demo' + 'Reset')`로 씁니다.
- `change` 이벤트는 `scheduleRefresh()`(setTimeout 0)로 지연하고 `input`만 즉시 다시 계산합니다 — 입력칸을 고친 뒤 버튼 클릭이 재렌더로 먹히지 않는 문제를 막기 위해서입니다.
- `claimRate`·`lossPct`는 0~100으로 보정하고, `qty`는 1~999, 비용·원가는 0 이상으로 정규화합니다.
- `calcReturn`의 `burden`(판매자 부담액) = `sellerCosts`(직접 비용) + `reimburseRet`(구매자 선결제 회수비 보전). `netLoss`(순손실) = `refundAmount + sellerCosts − claimAmount − sale`.
- 택배사 청구액은 `min(preClaim, claimRaw)` — 아무리 인정률이 높아도 실제 손실(preClaim)을 넘지 않습니다. 상품 원가가 0이면 상품가액을 결제금액으로 대신합니다.
- D-day는 `setToday('2026-12-19')`(QA) 기준입니다. `claimDeadline = 사고일 + 30일`, `pickupDeadline = 반품 접수일 + 3일`.
- CSV 다운로드 비교는 `newline=""`로 읽어 `\r\n`을 유지해야 Python 모델 문자열과 일치합니다.
- PDF 텍스트 비교는 `norm()`으로 공백을 제거한 뒤 합니다(`반품정산·손실리포트`, `실환불금액:26,900원`).
- 다건(반품이 많을 때) PDF 2쪽 경고는 `fitCheck()`의 `scrollHeight / 1122` 추정 기반이며, 실제 쪽수는 같거나 더 적을 수 있습니다(경고는 보수적).
- GitHub App/`gh` 토큰은 403/무효 — 공개는 브라우저 GitHub 세션 `/new` → `/upload/main` → Settings>Pages main /(root) 경로를 씁니다. `browser_close`는 호출하지 않습니다.
- 크몽 등록은 별도 담당: 원고(`listing/`), 이미지·`_upload/` ASCII 패키지(`docs/kmong_pack_20261219_returnsettle/`)만 준비합니다.
