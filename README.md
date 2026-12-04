# 📈 국내주식 스마트 포트폴리오 리밸런싱 대시보드 (`my-stock`)

KOSPI 4,500 ~ 8,500 박스권 전략(반도체 30~70% 10단계 매트릭스) 기반의 국내주식 포트폴리오 자동 시세 수집 및 실시간 비중 리밸런싱 대시보드 프로젝트입니다.

---

## 🚀 시스템 동작 구조 (Architecture & Flow)

GitHub Actions 워크플로가 주식 시장 운영 시간 동안 30분 마다 최신 시세를 자동 수집하여 `live_market.js`를 갱신하며, `index.html` 웹 대시보드(`https://insford.github.io/my-stock/`)는 이 시세 데이터와 사용자의 보유 수량(`portfolio_state.js`)을 기반으로 실시간 비중 및 매매 가이드를 계산하여 제공합니다.

```mermaid
flowchart TD
    subgraph GitHub_Actions["GitHub Actions (자동 시세 수집 스케줄러)"]
        CRON["cron: */30 23,0-11 * * 1-5"] --> WORKFLOW["monitor.yml"]
        WORKFLOW --> UPDATER["update_prices.py"]
        
        subgraph Market_API["시세 API 이중 수집"]
            UPDATER --> NAVER["1차: 네이버 증권 API"]
            NAVER -- "실패 시" --> YAHOO["2차 Fallback: 야후 파이낸스 API"]
        end
        
        NAVER --> JS_SAVE["live_market.js 생성/갱신"]
        YAHOO --> JS_SAVE
        JS_SAVE --> GIT_PUSH["git-auto-commit (Git Push)"]
    end

    subgraph Data_Storage["데이터 저장소 (Git Repository)"]
        GIT_PUSH --> DATA_MARKET["guide/data/live_market.js"]
        DATA_HOLDINGS["guide/data/portfolio_state.js\n(사용자 보유 주식 수량)"]
    end

    subgraph Web_Dashboard["웹 대시보드 (index.html)"]
        CLIENT["사용자 접속"] --> FETCH_DATA["포트폴리오 & 시세 데이터 로드"]
        DATA_MARKET --> FETCH_DATA
        DATA_HOLDINGS --> FETCH_DATA
        
        FETCH_DATA --> CALC["1. 종목별 평가액 & 총자산 계산\n2. 반도체 비중(삼전+하이닉스) 계산\n3. KOSPI 지수 레벨(L0~L9) 목표비중 산출"]
        CALC --> GAP_CHECK{"비중 이탈 격차\n|gap| >= 8.0%p ?"}
        
        GAP_CHECK -- "예 (이탈)" --> REBAL_ALERT["🚨 리밸런싱 매매 실행 가이드\n(추천 종목별 매도/매수 주식 수량 안내)"]
        GAP_CHECK -- "아니오 (정상)" --> NORMAL_CARD["🟢 정상 범위 유지 가이드\n(관망 안내)"]
        
        REBAL_ALERT --> UI["대시보드 UI 동적 업데이트\n- 계좌 총 평가액 & KOSPI 지수 레벨\n- 4,500~8,500 지수 매트릭스 하이라이트\n- 7개 보유종목 세부 비중 도넛 차트\n- 반응형 모바일 카드 / 데스크톱 표"]
        NORMAL_CARD --> UI
    end
```

---

## 📂 주요 파일 및 폴더 구조

```text
my-stock/
├── index.html                               # 📈 국내주식 실시간 포트폴리오 리밸런싱 대시보드 (메인 SPA)
├── server.sh                                # 🚀 로컬 테스트용 웹서버 제어 스크립트 (start/stop/status)
├── update_prices.py                         # 30분 주기 실시간 시세 수집 스크립트 (Naver/Yahoo)
├── update_history.py                        # 최근 3거래일 시장 히스토리 SQLite 수집 스크립트
├── DB_SCHEMA.md                             # 📊 SQLite 데이터베이스 스키마 & Mermaid ERD 명세서
├── BACKLOG.md                               # 포트폴리오 전면 SQLite 마이그레이션 개발 백로그
├── AGENT_TEAM_GUIDE.md                      # 🤖 사내 시니어 8인 에이전트 팀 & 오케스트레이션 가이드
├── PERSONA.md                               # 👥 8대 시장 국면 및 투자 전략가 페르소나 정의서
├── .github/
│   └── workflows/
│       └── monitor.yml                      # 30분 주기 실시간 시세 & SQLite 히스토리 DB 통합 자동 갱신 워크플로우
├── dc/                                      # 🏛️ 퇴직연금(DC) 20년 백테스트 & 장기 투자
│   ├── index.html                           # DC 퇴직연금 인터랙티브 시뮬레이션 대시보드
│   ├── DC_GUIDE.md                          # 미래에셋 DC 장기 투자 계획서 및 자동매수 가이드
│   └── data/                                # 20년(2006~2025) 백테스트 시뮬레이션 데이터 (JSON/JS)
└── guide/
    ├── 시장데이터_히스토리_수집_계획서.md     # SQLite-WASM 기반 일별 히스토리 수집 계획서
    ├── 국내주식_리밸런싱_전략.md              # KOSPI 4,500~8,500 매매조건 완화형 전략 문서
    ├── 국내주식_리밸런싱_종목선택.md          # 포트폴리오 편입 종목 및 ETF 분석
    ├── 매매일지.md                           # 리밸런싱 매매 기록 일지
    ├── 포트폴리오_2026-07-31.md              # 최초 포트폴리오 진단 및 구성 내역
    └── data/
        ├── market_history.db                # [자동 갱신] 일별 종가 SQLite 바이너리 DB (WASM 쿼리)
        ├── portfolio_state.js               # [사용자 관리] 국내 계좌 보유 주식 수량 데이터
        ├── portfolio_state_us.js            # [사용자 관리] 해외 계좌 빅테크·ETF 보유 데이터
        ├── portfolio_state_history_2026.js  # [사용자 관리] 국내 매매 집행 이력 스냅샷
        └── live_market.js                  # [자동 갱신] 수집된 최신 실시간 시세 및 환율
```

---

## 📊 데이터베이스 스키마 (Database Schema)

본 프로젝트는 포트폴리오 상태, 매매 이력 및 시장 시세를 **단일 통합 SQLite DB(`guide/data/market_history.db`)**로 완벽히 통합 관리합니다. 상세 스키마 DDL 및 Mermaid ER 다이어그램은 [DB_SCHEMA.md](./DB_SCHEMA.md)에서 확인하실 수 있습니다.

* **핵심 테이블**:
  * `account_state`: 계좌 설정 파라미터, 예수금 잔액, 리밸런싱 트리거 기준 (기본값: `min_trigger_gap` 8.0%p, `kospi_min_level` 4500, `kospi_max_level` 8500)
  * `account_holdings`: 종목별 실시간 보유 주식 수량
  * `trade_history`: 과거/신규 매매 거래 내역 (거래일자, 유형, 수량, 예수금, 평가액)
  * `market_history`: 일자별·종목별 50거래일 종가 데이터
* **핵심 뷰**:
  * `v_account_valuation`: 최신 시장 종가와 보유 수량을 조인한 실시간 종목별 평가액
  * `v_market_history`: 윈도우 함수(`LAG`) 기반 전일 종가 및 전일 대비 등락률(%) 자동 연산
* **최적화 인덱스**: `idx_code_date`, `idx_trade_date`

---

## 🎯 핵심 전략 요약 (KOSPI 4,500 ~ 8,500 완화형 매트릭스 v2)

> **개정 (2026-12-04, Jake 확정, 팀 교차검증(퀀트·리스크·반도체·매크로·데이터))**: 기존 7단계 매트릭스를 **KOSPI 4,500~8,500 / 반도체 30~70% 10단계(L0~L9) 대칭 매트릭스**로 개편했습니다. 500pt 경계, 단계당 약 4.44%p 이동, 최대 비중 캡 없음.
>
> **v2.1 경계 상향 (2026-12-04, Jake 지시)**: 레벨 경계를 한 단계(+500pt) 올려 **KOSPI 4,500~8,500**으로 조정(비중 30~70%·10단계·대칭 구조는 동일, 중앙 50% 경계 6,000 → **6,500**). 중앙이 실측 중앙값(2026-06~12, 약 6,690)에 가까워지고 6월 고점(9,114) 구간까지 단계적으로 덜어냅니다. 동일 조건(쿨다운 1일 + 서킷 -5%, 총수익 기준) 5년 백테스트: **+355.6% / MDD -31.2% / 20회** (v2 4,000~8,000: +339.8% / -29.0% / 18회), 2026-06-18 이후 하락장 **-20.0% / MDD -31.3%** (v2: -17.7% / -28.6%) — 수익은 높고 낙폭은 2%p 내외 깊어지는 트레이드오프.

* **매매 조건 완화 (Trigger-Relaxed)**: 잦은 손절/차익실현 매매를 방지하기 위해 목표 비중과의 격차가 **±8.0%p 이상 이탈할 때만 굵직하게 리밸런싱 매매**를 실행합니다.
* **지수 레벨별 반도체 목표 비중** (경계값은 하한 포함, 예: 정확히 8,500 → L9 / 6,000 → L4):

| 단계 | KOSPI 지수 구간 | 시장 성격 | 반도체 목표 비중 | 기타자산 목표 비중 |
| :---: | :--- | :---: | :---: | :---: |
| **L9** | 8,500 이상 | 과열 고점 | **30.0%** | 70.0% |
| **L8** | 8,000 ~ 8,500 | 상단 강세 | **34.4%** | 65.6% |
| **L7** | 7,500 ~ 8,000 | 완만한 상단 | **38.9%** | 61.1% |
| **L6** | 7,000 ~ 7,500 | 중립 상단 | **43.3%** | 56.7% |
| **L5** | 6,500 ~ 7,000 | 중립 하단 | **47.8%** | 52.2% |
| **L4** | 6,000 ~ 6,500 | 하단 반등 | **52.2%** | 47.8% |
| **L3** | 5,500 ~ 6,000 | 저평가 | **56.7%** | 43.3% |
| **L2** | 5,000 ~ 5,500 | 딥밸류 | **61.1%** | 38.9% |
| **L1** | 4,500 ~ 5,000 | 위기 | **65.6%** | 34.4% |
| **L0** | 4,500 미만 | 극단 위기 바닥 | **70.0%** | 30.0% |

* **대칭 구조**: 6,500(반도체 50% 경계)을 중심으로 상·하단 완전 대칭(L(i) + L(9−i) = 100%)이며 별도 중립 레벨은 없습니다.
* **배분 비율 (변경 없음)**: 반도체 내부 삼성전자 55 : SK하이닉스 45 / 기타자산 CD 25 · SOFR 20 · US30B 20 · 금현물 20 · S&P500 15.
* **운영 안전장치**:
  1. **레벨 전환 쿨다운 (1영업일, 전 레벨)**: KOSPI가 레벨 경계를 하향 통과한 전환일 당일에는 그 전환으로 생긴 매수 방향(현재 반도체 비중 < 목표) 신호를 집행하지 않고, 다음 영업일 종가로 재평가합니다. 상향 전환에는 적용하지 않습니다.
  2. **급락 서킷브레이커 (-5.0%)**: 당일 KOSPI 종가가 전일 대비 -5.0% 초과 하락한 날은 리밸런싱 신호를 하루 정지하고 다음 거래일에 재평가합니다.
  * *구 버퍼 플로어 오버라이드는 폐지되었습니다 — 30~70% 매트릭스는 L0에서도 순수 안전자산 버퍼(CD+SOFR+금) 30% × 65% = 19.5%를 구조적으로 확보합니다.*
* **선택 근거 (5년 백테스트 2021-12~2026-12, v2 4,000~8,000 기준)**: 30-70 10단 누적 +309.7% / MDD -32.0%(연환산÷MDD 1.06, 신규 후보 중 최고). 2026-06-18~12-03 하락장 -20.6% / MDD -31.3%로 40-60(-26.1%/-34.7%), 50:50 고정(-29.1%/-37.4%), 70% 고정(-35.8%/-46.4%) 대비 우위. 쿨다운 1일+서킷 -5%는 쿨다운 3일 대비 수익 +322.5% vs +305.7%, MDD -30.2% vs -31.9%, 5년 매매 20.1회 vs 17.4회(경계 ±200pt × 시작일 0~4주 25개 변형 평균).

---

## 🛠️ 매매 집행 후 기록 및 상태 업데이트 방법

매매를 집행한 후, 취향에 따라 **웹 UI** 또는 **CLI 도구**로 간편하게 기록할 수 있습니다.

### 방법 1. 웹 대시보드 UI에서 직접 기록 (추천 - 모바일/PC 모두 지원)
1. 웹 대시보드([https://insford.github.io/my-stock/](https://insford.github.io/my-stock/)) 접속
2. 상단 `[⚙️ GitHub 연동 설정]`에서 GitHub Personal Access Token (PAT) 등록
3. `[➕ 매매 기록 입력]` 클릭 ➔ 종목, 수량, 체결단가 입력 후 `[🚀 GitHub에 커밋 & 푸시]` 클릭
4. 4대 파일(`market_history.db`, `portfolio_state.js`, `portfolio_state_history_2026.js`, `매매일지.md`)이 일괄 동기화되며, 실패 시 100% 원상태로 롤백(Fail-Safe)됩니다!
5. **Smart Merge 탑재**: GitHub Pages 배포 딜레이 중 새로고침해도 로컬 최신 매매가 보존되고 서버 최신 시세만 병합됩니다.

### 방법 2. 초간편 로컬 CLI 도구 (`trade_logger.py`)
터미널에서 한 줄 명령어로 기록하고 Git Push까지 자동 완료:
```bash
# 1. 대화형 인터랙티브 마법사 실행
python trade_logger.py -i

# 2. 명령어 직접 실행 (예: 삼성전자 20주 매수 & 자동 커밋/푸시)
python trade_logger.py buy samsung 20 260500 -n "밴드 하단 추가 매수" --commit --push

# 3. 현재 포트폴리오 현황 및 매매 이력 조회
python trade_logger.py --status
python trade_logger.py --history
```

### 방법 3. 수동 파일 수정
* `guide/data/portfolio_state.js`의 보유 수량 및 예수금 수정 후 `git commit & push`
* 또는 `migrate_to_sqlite.py`를 실행하여 SQLite DB로 일괄 재동기화
