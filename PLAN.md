# 프로젝트 마이그레이션 구현 계획

본 문서는 `AGENTS.md`에 정의된 목표와 기술 스택을 바탕으로, 프로젝트를 모던 웹 스택으로 전환하기 위한 상세 단계를 정의합니다.

## 구현 단계 (작업 목록)

### Phase 1: 프론트엔드 초기화 및 레이아웃 구성
- [ ] 서브 폴더(예: `/web`) 또는 프로젝트 루트에 새로운 Vite + React + TS 프로젝트를 초기화합니다.
- [ ] 다수의 지표를 다루기 위한 라우팅 환경(예: `react-router-dom` 활용)을 설정합니다.
- [ ] 다음을 포함하는 핵심 Layout 컴포넌트를 생성합니다:
    - **Header**: 웹사이트 타이틀과 로고(플레이스홀더) 포함.
    - **Navigation/Sidebar**: 다양한 지표 사이를 전환할 수 있는 메뉴.
    - **Footer**: 표준 형태의 웹사이트 푸터.
- [ ] 순수 CSS를 사용하여 프리미엄하고 모던한 디자인을 적용합니다 (생동감 있는 색상, 깔끔한 타이포그래피, 부드러운 애니메이션, 반응형 디자인).

### Phase 2: 데이터 파이프라인 리팩토링
- [ ] `credit_chart.py` (및 관련 로직)에서 Plotly의 HTML 직접 내보내기 기능을 중단하도록 수정합니다.
- [ ] `credit_chart.py`가 데이터를 처리한 후, 깔끔하게 구조화된 JSON 파일(예: `./public/data/credit_balance.json`) 형태로 프론트엔드에서 사용할 수 있도록 데이터를 내보내도록 업데이트합니다.

### Phase 3: React 환경에서의 차트 구현
- [ ] React 프론트엔드 내에서 파이썬이 생성한 JSON 데이터를 불러오는 로직을 작성합니다.
- [ ] JS 차트 라이브러리(Recharts 또는 ECharts 등)를 사용하여 React 컴포넌트 내에 기존의 신용거래 잔고 차트를 재구현합니다.
- [ ] 차트가 반응형으로 작동하며, 새로 도입된 프리미엄 디자인 시스템과 잘 어울리도록 스타일링합니다.

### Phase 4: CI/CD 파이프라인 업데이트
- [ ] `.github/workflows/weekly-update.yml` 파일명을 `.github/workflows/daily-update.yml`로 변경합니다.
- [ ] `cron` 스케줄을 매일 실행되도록 업데이트합니다 (예: 한국 시간 오전 8시를 위한 `0 23 * * *`).
- [ ] 워크플로우 단계를 다음과 같이 수정합니다:
    1. Python 환경 설정 및 `requirements.txt` 설치.
    2. Python 스크립트를 실행하여 JSON 데이터를 생성 (프론트엔드의 public/data 폴더에 저장).
    3. Node.js 환경 설정.
    4. 프론트엔드 디렉토리에서 `npm install` 및 `npm run build` 실행.
    5. 빌드된 결과물(`dist` 디렉토리)을 GitHub Pages로 배포.
