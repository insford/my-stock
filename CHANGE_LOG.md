# 📝 변경 이력 (CHANGE_LOG.md)

본 문서는 `my-stock` 프로젝트의 버전별 신규 기능 추가, 아키텍처 개선, 버그 수정 및 보안 패치 내역을 기록하는 공식 변경 이력 문서입니다.  
형식은 [Keep a Changelog](https://keepachangelog.com/ko/1.0.0/)의 규격을 준수합니다.

---

## [v1.4.1] - 2026-12-04

### 📐 Strategy — 매트릭스 v2.1 (레벨 경계 +500pt 상향)
* KOSPI 경계를 한 단계 올려 **4,500~8,500**으로 조정 (L9 ≥ 8,500 … L0 < 4,500). 비중 30~70%, 10단계, 대칭 구조, 안전장치(쿨다운 1일·서킷 -5%)는 동일. 중앙 50% 경계 6,000 → 6,500.
* 근거: 5년 백테스트(쿨다운 1일 + 서킷 -5%, 총수익 기준) +355.6% / MDD -31.2% / 20회 (v2 4,000~8,000: +339.8% / -29.0% / 18회). 중앙이 실측 중앙값(약 6,690)에 근접.
* 동기화: `index.html`(`KOSPI_LEVEL_MATRIX`), `trade_logger.py`, `migrate_to_sqlite.py`·`update_history.py` DDL 기본값(4500/8500), `portfolio_state.js`·`market_history.db` `account_state`, 문서(`AGENTS.md`, 전략 가이드, `README.md`, `AGENT_TEAM_GUIDE.md`, `PERSONA.md`, `DB_SCHEMA.md`, `BACKLOG.md`).

---

## [v1.4.0] - 2026-12-04

### 📐 Strategy — 리밸런싱 매트릭스 v2 (대칭 30~70% 10단계, 캡 폐지)
* **매트릭스 교체**: KOSPI 4,000~8,000, 500pt 경계 10단계(L0~L9), 반도체 목표 **70.0% → 30.0%** (단계당 약 4.44%p). 중앙 6,000 기준 상·하단 완전 대칭(L(i) + L(9−i) = 100%), 기존 77.5% 캡 폐지.
  * 구버전: KOSPI 4,500~8,000, L0~L8, 32.5%~77.5%(L0~L2 77.5% 캡, 상단 3단계·하단 5단계 비대칭).
* **안전장치(§6.3) 개정**:
  * 버퍼 플로어 오버라이드(CD+SOFR+금 < 20% 시 매수 보류) **폐지** — 30~70% 매트릭스는 L0에서도 순수 버퍼 19.5%를 구조적으로 확보. 기존 구현은 예수금을 합산하지 않아 버퍼를 과소평가하고, 반도체 목표 > 70% 구간에서 구조적 데드락이 발생하던 문제도 함께 해소.
  * 레벨 전환 쿨다운 **3영업일 → 1영업일**, 적용 범위 L0~L2 → **전 레벨**, 하향 전환으로 생긴 매수 방향(gap < 0) 신호만 보류.
  * 일일 -5% 서킷브레이커 유지.
* **의사결정 근거** (Jake 확정, 팀 교차검증: 퀀트·리스크·반도체·매크로·데이터):
  * 2021-12~2026-12 5년 백테스트(총수익 기준): 30-70 10단 누적 +309.7% / MDD -32.0% (연환산÷MDD 1.06, 신규 후보 중 최고). 40-60 10단 +257.7% / -35.6%, 반도체 70% 고정 +352.3% / -46.7%.
  * 2026-06-18~12-03 하락장: 30-70 10단 -20.6% / MDD -31.3% vs 40-60 -26.1% / -34.7%, 50:50 고정 -29.1% / -37.4%, 70% 고정 -35.8% / -46.4%.
  * 안전장치 그리드(경계 ±200pt × 시작일 0~4주, 25개 변형 평균): 쿨다운 1일 + 서킷 -5% = +322.5% / MDD -30.2% vs 쿨다운 3일 = +305.7% / -31.9%.

### 🐛 Fixes
* `index.html`: 매트릭스·레벨 DOM을 단일 상수 배열(`KOSPI_LEVEL_MATRIX`) 기반으로 통합, 액션 가이드 "5:5 비율" 오타(→ 55:45), `8.0` 갭 하드코딩을 `strategy_config.min_trigger_gap_percent`로 교체, 4500/8000 하드코딩·죽은 `#kospiProgressMarker` 코드 제거, `loadPortfolioStateFromJS()`의 `strategy_config` 미반영, 액션 가이드 카드 `.normal` 미토글(정상 구간 붉은 배경), 쿨다운 방향(gap < 0) 검증 누락 수정, 종목별 정수 주수(±N주) 표시 추가(반도체·기타자산 매매 금액이 상쇄되도록 예수금·레거시 보유분은 주문 대상에서 제외).
* `index.html` 안전장치 판정 개선: 레벨 전환 쿨다운을 기기별 localStorage 상태(구 `mystock_level_transition_v1`, 정리됨) 대신 **전일 종가 레벨 대비 현재 레벨**로 판정 — 대시보드를 며칠 뒤 처음 열어도 오탐하지 않음. 서킷브레이커도 같은 전일 종가 기준으로 계산. KOSPI 시세가 없을 때(폴백) 임시 레벨로 매매 안내를 하지 않고 경고 표시. 헤더·매트릭스 범위 문구를 판정 상수 기준으로 통일.
* `trade_logger.py`: `strategy_config`가 비정상 형식일 때 매매 기록 중 예외로 중단되던 문제 방어.
* `trade_logger.py`: 구버전(6,000~8,500, L0~L6) 매트릭스 제거 및 매매 기록 시 `portfolio_state.js`의 `strategy_config`를 6000/8500으로 덮어쓰던 버그 수정.
* `migrate_to_sqlite.py`, `update_history.py`: `account_state` DDL 기본값 6000/8500 → 4000/8000.

### 🔄 Sync
* 설정·DB: `portfolio_state.js` `strategy_config`(4000/8000/8.0), `market_history.db` `account_state.kospi_min_level/kospi_max_level`.
* 문서: `AGENTS.md`(§2, §5.1, §6.1, §6.3), `guide/국내주식_리밸런싱_전략.md`, `README.md`, `AGENT_TEAM_GUIDE.md`, `PERSONA.md`, `DB_SCHEMA.md`, `BACKLOG.md`.

---

## [v1.3.2] - 2026-09-09

### 💼 Portfolio Rebalancing (11차 국내 4대 헤지자산 및 해외 우주·인컴 매수 집행)
* **국내 계좌 (기타 안전·헤지자산 4종 대규모 추가 매수)**:
  * TIGER 미국S&P500: 438주 ➔ **633주** (+195주 매수)
  * ACE KRX금현물: 581주 ➔ **883주** (+302주 매수)
  * ACE 미국30년국채액티브(H): 2,228주 ➔ **3,346주** (+1,118주 매수)
  * TIGER 미국달러SOFR: 261주 ➔ **397주** (+136주 매수)
  * 현금 예수금: 51,315,556원 ➔ **22,428,532원** (-28,887,024원 집행)
  * 기타자산 총 평가액: **105,901,815원** (1억 원 돌파)
  * 총 운용 자산: **423,626,847원** (약 4.24억 원 달성)
* **해외 계좌 (스페이스X & TLTW 추가 매수)**:
  * 스페이스X (SPCX): 33주 ➔ **35주** (+2주 매수)
  * 미국20년국채 바이라이트 (TLTW): 1주 ➔ **5주** (+4주 매수)
  * 달러 예수금: $17.38 ➔ **$11.46**
  * 해외 총 평가액: **$30,541.37** (약 4,085만 원)
* **시장 환경**:
  * KOSPI 7,051.64 pt 돌파로 L3(중립/피벗 7,000~7,500) 레벨 진입.
* **동기화 완료**: `portfolio_state.js`, `portfolio_state_us.js`, `portfolio_state_history_2026.js`, `market_history.db`, `guide/매매일지.md`.

---

## [v1.3.1] - 2026-09-08

### 💼 Portfolio Rebalancing (10차 국내주식 리밸런싱 집행 완료)
* **2026-09-07 반도체 차익 실현 및 현금 실탄 확보 반영**:
  * **체결 당시 코스피**: 6,995.39 pt (L2 구간 상단 / L3 임계선 근접)
  * **매매 내역**:
    * 삼성전자: 556주 ➔ **531주** (-25주 매도)
    * SK하이닉스: 87주 ➔ **82주** (-5주 매도)
    * 현금 예수금: 35,832,238원 ➔ **51,315,556원** (+15,483,318원 증가)
  * **리밸런싱 성과**:
    * 매매 전 반도체 비중: **73.00%** (목표 62.5%, 이격도 **+10.50%p** ➔ 🚨 매매 필요 트리거 발동)
    * 매매 후 반도체 비중: **69.29%** (목표 62.5%, 이격도 **+6.79%p** ➔ 🟢 **정상 범위 유지/관망 완벽 복귀**)
  * **동기화 완료**: `portfolio_state.js`, `portfolio_state_history_2026.js`, `market_history.db`, `guide/매매일지.md`.

---

## [v1.3.0] - 2026-09-06

### 🚀 Added (신규 기능 - 해외주식 트래커 확장 및 실제 보유 종목 전면 반영)
* **해외주식 포트폴리오 트래커 탭 신규 구축 (`index.html`, `guide/data/portfolio_state_us.js`)**:
  * **상단 글로벌 계좌 스위처 바 (`.account-switcher-bar`)**:
    * `[🇰🇷 국내 계좌 (KOSPI 밴드 리밸런싱)]`과 `[🇺🇸 해외 계좌 (빅테크·ETF 트래커)]`를 0ms 원클릭으로 전환.
    * **전체 운용 자산 요약 배너**: 국내 + 해외 원화 환산 총합계 및 계좌 비중(예: `🇰🇷 98.0% | 🇺🇸 2.0%`) 실시간 동적 산출.
  * **듀얼 통화 요약 & 환효과 분리 카드 (FX Attribution)**:
    * 해외 총 자산(USD $ & KRW ₩ 환산), 종목 순수 평가손익($ 기준), 환율 변동에 의한 환차손익(₩ 기준), 달러 예수금을 3초 내 직관적 판독.
  * **실보유 7개 핵심 해외 종목 & 달러 예수금 전면 동기화**:
    * **인베스코 나스닥100 ETF (QQQM)**: 40주, 나스닥 핵심 지수.
    * **테슬라 (TSLA)**: 17주, 자율주행·에너지.
    * **스페이스X (SPCX)**: 33주, 우주항공·통신.
    * **알파벳 Class A (GOOGL)**: 14주, 빅테크·AI 플랫폼.
    * **마이크론 테크놀로지 (MU)**: 2주, 글로벌 메모리 반도체.
    * **엔비디아 (NVDA)**: 1주, AI 가속기.
    * **미국20년국채 바이라이트 ETF (TLTW)**: 1주, 미국채 월배당 인컴.
    * **8월 1일 일괄 매수 기준일 및 27거래일 일별 자산 추이 전면 동기화**:
      * 2026-08-01을 해외 포트폴리오 7개 종목 일괄 매수 편입 기준일로 설정(`is_trade: true`, 🚩 깃발 마커 표시).
      * 2026-08-03부터 2026-09-06까지 26거래일 동안의 일별 종가(SQLite DB 실데이터) 기반 시계열 자산 평가 추이(총 27개 스냅샷)를 구축하여 매매가 없던 기간 동안의 순수 자산 가치 변동 그래프 완성.
      * 취득 기준가(2026-08-01 종가: QQQM $283.29, TSLA $311.21, SPCX $108.37, GOOGL $356.13, MU $823.03, NVDA $200.75, TLTW $21.30, 환율 1,420.60원) 기반 주가 수익률(+10.0%) 및 환차손익(-4.9%) 정밀 분리.
  * **해외 자산 추이 & 포트폴리오 비중 차트 동적 연동 (Chart.js)**:
    * **자산변화그래프 (Stacked Bar Chart)**: 국내 계좌 규격과 100% 동일한 종목별 스택 막대그래프 구현, 7개 보유 종목 + 달러 현금의 27개 일별 시계열 자산 추이 및 매매 집행일(🚩) 마커 플러그인, `[💵 USD ($)]` 및 `[₩ KRW (원화)]` 듀얼 통화 전환 지원.
    * **원/달러 환율 오버레이 라인 차트 (우측 보조축 `y1`)**: 막대그래프 상단에 1달러당 원화 환율(₩/USD) 추이를 부드러운 스카이블루 대시 라인(`borderDash: [4, 3]`)으로 오버레이, 우측 전용 독립 Y축(`y1`)에 원화 눈금(예: `1,350원`, `1,400원`) 표시, 툴팁에 일별 환율 및 등락률 독립 표기.
    * **비중 분포 도넛 차트**: 7대 자산군 및 현금 10-Color 팔레트 기반 배분율 시각화.
    * **모바일 뷰포트 반응형 레이아웃 및 Chart.js 최적화**:
      * **CSS Grid & Flexbox Canvas Blowout 방지**: `.chart-container`의 `display: flex` 제거 및 `width: 100%; max-width: 100%; min-width: 0;`, `canvas { max-width: 100% !important; }`, `.grid-details { grid-template-columns: 100%; }` 모바일 단일 컬럼 강제로 가로 스크롤 폭주(650~800px) 현상 원천 차단.
      * **모바일 범례(Legend) 및 축(Axis) 슬림화**: 범례 라벨 단축(티커 4자 표기, 툴팁에선 풀네임 유지), X축 일자 축약(`MM.DD` 형식, `maxTicksLimit: 6`), Y축 좌측 `$30k` 및 우측 환율 `1,350` 단위 간소화로 모바일 375~390px 화면에서 차트 영역 100% 온전 표출.
      * **비활성 탭 렌더링 가드 & 디바운스 리사이즈**: 비활성(hidden) 상태 차트 인스턴스 생성 방지, 탭 전환 시 `requestAnimationFrame` 레이아웃 리플로우 동기화, 화면 회전 대응 150ms 디바운스 리사이즈 핸들러 탑재.
  * **해외 매매 일지 및 신규 매매 기록 모달**:
    * 7개 전 종목 매수/매도/달러 입출금 지원, 체결가 및 적용 환율 기록, 브라우저 로컬 즉시 반영.

* **실시간 시세 및 SQLite 히스토리 데이터 파이프라인 전면 연동 (`update_prices.py`, `update_history.py`, `market_history.db`)**:
  * `update_prices.py`: Yahoo Finance API를 통해 원/달러 환율(`USDKRW=X`), GOOGL, MU, NVDA, QQQM, SPCX, TSLA, TLTW 8개 해외 자산 실시간 시세 30분 주기 자동 수집.
  * `update_history.py`: 해외 주식 7종 및 환율 일별 종가 데이터를 SQLite DB(`guide/data/market_history.db`)에 일별 자동 upsert 수집 및 동기화 지원.
  * **GitHub Actions 워크플로 스케줄 고도화 (`.github/workflows/monitor.yml`)**:
    * **미국 정규장 & 장 마감 종가 정산 세션 신설**: KST 22:00 ~ 익일 07:00 (월 밤~토 아침, UTC 13:00~22:00) 30분 주기 배치 추가.
    * **해외계좌 마감 시간 완벽 대응**: 서머타임 마감(KST 05:00), 동절기 마감(KST 06:00), 애프터마켓 최종 종가 확정(KST 07:00) 및 금요일 미국장 토요일 새벽 마감 정산 누락 없이 100% 자동 동기화.
    * **국내 증시 세션 정밀 분리**: 개장 전(KST 08:00~08:30) 및 정규/시간외(KST 09:00~19:00) 분리 최적화.

---

## [v1.2.1] - 2026-09-02

### 🎨 UX & UI Improvements (사용자 경험 개선)
* **계좌 동기화 뱃지 UI/UX 전면 개편 (`index.html`)**:
  * **3초 인지 원칙 적용**: 라벨을 `🗄️ 계좌DB:`로 직관화하고, 괄호 안에 `(매매: MM. DD. HH:MM)` 컨텍스트를 명시하여 좌측 실시간 시세 시간과의 인지 부조화(Mental Model Mismatch)를 완벽 해소.
  * **모바일 터치 어포던스 및 토스트 연동**: 모바일 환경에서 뱃지 탭(클릭) 시 계좌 매매 버전과 최신 시세 수집 일시를 하단 토스트로 안내하는 `showDbVersionToast()` 추가.
  * **반응형 텍스트 최적화**: 배포 진행 중 텍스트를 `⏳ 배포 동기화 중 (매매: 시간)`으로 슬림화하여 모바일 초소형 뷰포트에서의 불규칙한 줄바꿈 방지.

### 🛡️ Fixed & Code Quality (안정성 강화)
* **`formatUnixTimestamp` 비정상 입력값 방어**:
  * `ts`에 `Number()` 변환 및 `isNaN`, 음수 필터링을 추가하여 비정상 타임스탬프 파싱 시 `RangeError` 크래시 원천 차단.
* **Smart Merge 매매 직후/새로고침 툴팁 상세도 일원화 (DRY)**:
  * 매매 모달에서 매매 즉시 반영 시점과 새로고침 후 시점의 뱃지 툴팁 정보를 일치시켜 상태 전이의 일관성 확보.

---

## [v1.2.0] - 2026-08-28

### 🚀 Added (신규 기능)
* **단일 통합 SQLite 데이터베이스 전면 구축 (`guide/data/market_history.db`)**:
  * 계좌 상태(`account_state`), 보유 수량(`account_holdings`), 매매 이력(`trade_history`), 일별 시장 시세(`market_history`) 4대 테이블 통합.
  * 실시간 종목별 평가액 뷰(`v_account_valuation`) 및 전일 대비 등락률 뷰(`v_market_history`) 신설.
  * `idx_code_date`, `idx_trade_date` 최적화 인덱스 적용.
* **로컬 CLI 매매 기록 도구 (`trade_logger.py`) 신규 개발**:
  * 대화형 인터랙티브 마법사(`python trade_logger.py -i`) 지원.
  * 명령행 한 줄 거래 기록 (`buy`, `sell`, `rebalance`, `deposit`, `withdraw`) 및 자동 Git 커밋/푸시(`--commit --push`) 지원.
  * 포트폴리오 실시간 현황(`--status`) 및 과거 매매 이력(`--history`) 터미널 뷰어 제공.
* **웹 대시보드 매매 기록 및 GitHub 연동 엔진 (`index.html`)**:
  * 상단 `[⚙️ GitHub 연동 설정]` 모달: GitHub PAT를 브라우저 `localStorage`에 안전하게 보관 및 원클릭 연결 테스트 지원.
  * `[➕ 매매 기록 입력]` 모달: 실시간 시세 자동완성, 매수/매도/리밸런싱/입출금 탭, 실시간 비중 및 이탈 격차 프리뷰 제공.
  * GitHub REST Contents API를 통해 브라우저에서 직접 4대 파일(`market_history.db`, `portfolio_state.js`, `portfolio_state_history_2026.js`, `매매일지.md`)을 원클릭으로 0.5초 만에 커밋 & 푸시.
* **Smart Merge (스마트 머지) 엔진 구축**:
  * GitHub Pages CDN 배포 딜레이(15~45초) 중 브라우저 새로고침 시, 서버 DB와 로컬 DB의 `trade_history` (`MAX(trade_id)`, `COUNT(*)`)를 교차 비교.
  * 로컬 매매 기록을 100% 안전하게 보존하면서 서버의 최신 시세(`market_history`)만 인메모리 Upsert 병합하여 데이터 유실 원천 방지.
* **데이터 무손실 마이그레이션 스크립트 (`migrate_to_sqlite.py`) 개발**:
  * 기존 JS/MD 파일의 계좌 및 10건의 과거 매매 데이터를 SQLite DB로 100% 무손실 이관.
* **공식 데이터베이스 스키마 명세서 (`DB_SCHEMA.md`) 작성**:
  * Mermaid ER 다이어그램, DDL 스키마, 자산 코드 매핑, 주요 SQL 쿼리 예제 수록.

### 🛡️ Fixed & Security (버그 수정 및 무결성 강화)
* **[Critical] 정기 시세 수집 시 `PRAGMA user_version` 보존**:
  * `update_history.py`에서 `mode != "init"` 시 계좌 버전을 훼손하지 않도록 수정하여 로컬 매매 덮어쓰기 유실 결함 완벽 해결.
* **[High] 유령 현금(Ghost Cash) 생성 결함 차단**:
  * `index.html`에서 보유 수량 초과 매도 시 `Math.min(shares, currentHolding)` 클램프 적용 및 실제 체결 수량 기반으로만 예수금 가산.
* **[High] Fail-Safe 선제 스냅샷 롤백 파이프라인 구축**:
  * DB 수정 직전에 **메모리 상태, History 배열, WASM DB 바이너리, LocalStorage 캐시/버전 5종 스냅샷**을 선제 백업.
  * 원격 푸시 실패 시 `catch` 블록에서 메모리/DB/LocalStorage를 100% 원상태로 완전 롤백 복구.
* **[High] `trade_logger.py` 단일 트랜잭션 DB Lock 방지**:
  * `sync_legacy_files`에 기존 활성 `conn`을 전달하여 중복 연결 생성으로 인한 `database is locked` 오류 차단 및 원자적 롤백 결합.
  * `atomic_write_file` (.tmp ➔ atomic replace) 유틸리티 적용으로 파일 쓰기 중 크래시 방지.
* **[High] 4대 파일 일괄 동기화 무결성 확보**:
  * `portfolio_state_history_2026.js` 푸시 시 `[...dynamicHistoryList, rawSnapshot]` 직렬화로 신규 매매 누락 방지.
  * `매매일지.md` 커밋 단계의 `try-catch` swallow를 제거하여 4개 파일 중 하나라도 실패 시 전체 롤백되도록 트랜잭션 원자성 보장.
* **[Medium] 실시간 시세 로딩 지연 가드 (`isLiveMarketReady`)**:
  * 시세 API 통신 완료 전 0원/placeholder 단가로 매매가 집행되는 것을 모달 오픈 및 저장 실행 시점에 이중 차단.
* **[Medium] 리밸런싱 정수 제약 강제**:
  * HTML input 태그에 `step="1"` 부여 및 JS `parseInt(..., 10)` 적용으로 소수점 주식 수 저장 방지.
* **[Medium] 레거시 자산 청산 드롭다운 지원**:
  * 매매 입력 드롭다운에 `us10b`(KODEX 미국채10년액티브) 및 `fadu`(파두) 옵션 추가 및 시뮬레이션 계산 로직 편입.
* **[UX/UI] 에러 피드백 및 Empty State UI 복원**:
  * `updateDashboard` 예외 발생 시 사용자 안내 토스트 표출.
  * `renderHistoryTab`에서 데이터 부재 시 직관적인 Empty State 카드(`📭`) 표출 및 지표 0 초기화.
* **[Security] Stored/DOM XSS 방어**:
  * `escapeHtml()` 유틸리티 함수 도입으로 `item.note` 기반 XSS 및 GitHub PAT 탈취 위험 원천 차단.
* **[Encoding] 다국어 UTF-8 Base64 표준 인코딩**:
  * `utf8ToBase64()`, `base64ToUtf8()` 표준 TextEncoder/TextDecoder 구현으로 한글/특수문자 무손실 직렬화.

---

## [v1.1.0] - 2026-08-27

### 🚀 Added
* **SQLite-WASM (`sql.js`) 인메모리 데이터 엔진 도입**:
  * GitHub Pages 정적 환경에서 `guide/data/market_history.db` 바이너리를 직접 fetch하여 브라우저 메모리 내 SQLite 쿼리 실행.
* **50거래일 자산 히스토리 & 리밸런싱 타임라인 차트 (`index.html`)**:
  * Chart.js 기반 50일 연속 누적 스택 바 차트 구현.
  * 매매 집행 당일 깃발(🚩) 마커 및 툴팁 상세 매매 사유/금액 표시 기능.
  * 기간 필터 (`1M`, `3M`, `ALL`) 지원.
* **자동 시세 수집 배치 파이프라인 (`update_history.py`)**:
  * 네이버 금융 모바일 API 및 야후 파이낸스 API 기반 8대 종목/지수 일별 종가 자동 수집.
  * GitHub Actions 워크플로우(`.github/workflows/monitor.yml`) 연동 (평일 30분 주기 실행).

---

## [v1.0.0] - 2026-08-19

### 🚀 Added
* **국내주식 스마트 포트폴리오 리밸런싱 대시보드 최초 런칭**:
  * KOSPI 6,000 ~ 8,500 박스권 연동 7단계(L0~L6) 동적 목표 비중 매트릭스 전략 구현.
  * **Trigger-Relaxed (±8.0%p 갭)** 리밸런싱 알림 알고리즘 탑재.
* **핵심 자산 포트폴리오 구성**:
  * 반도체 코어 2종: 삼성전자 (55%), SK하이닉스 (45%)
  * 방어 및 헤지 5종: KODEX CD금리 (25%), TIGER SOFR (20%), ACE 미국30년국채 (20%), ACE KRX금현물 (20%), TIGER S&P500 (15%)
* **Glassmorphism Dark UI & 모바일 반응형 디자인**:
  * Zero-Build Vanilla JavaScript SPA 아키텍처.
  * 모바일 MTS 화면(360px~480px) 전용 카드 뷰 및 반응형 레이아웃 지원.
