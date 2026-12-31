# 박정진 · Jeongjin Park

**AI & ML Engineer · Data Scientist** @ LG CNS (Agentic AI 솔루션 Delivery 팀, 선임 · `2020.01 – 현재`)  
Seoul, South Korea · English (Business) · Japanese (Basic)

통계학을 전공하고 서울대학교에서 데이터사이언스 석사를 마쳤습니다. 통계적 오류 진단 기반의 예측·최적화 모델링 및 상시 재학습 MLOps 운영 경험을 바탕으로, 최근에는 현업 적용과 조직 확산을 전제로 한 **엔터프라이즈 Agentic AI 시스템**을 설계·구축하고 있습니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-jjp--portfolio.vercel.app-111827?style=flat-square)](https://jjp-portfolio.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-jeongjin--park-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/jeongjin-park)
[![Email](https://img.shields.io/badge/Email-pkmon1d%40naver.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:pkmon1d@naver.com)

---

## Core Competencies

1. **문제 정의 및 통계·ML 모델링** — 통계적 관점에서 모델 가정과 분산 증폭 등 구조적 오류를 진단·개선하고, 예측·최적화 모델(`XGBoost`, 포아송 회귀·몬테카를로, `Multi-Armed Bandit`)로 비즈니스 제약을 해결합니다.
2. **파이프라인 최적화 및 장기 운영** — 컬럼 프루닝·반복문 벡터화·`dtype` 최적화로 배치 병목을 개선하고, `AWS`·`GCP`·`Databricks` 기반 주기적 재학습 MLOps 체계를 장기 운영합니다.
3. **실무형 Agentic AI 구축 및 확산** — `LangGraph` Multi-Agent, `RAG`, SQL 파싱·코드 실행 위임 가드레일을 결합해 현업 신뢰도를 높이고, 클라우드 이관·SSO 모듈화로 계열사 확산을 주도합니다.

---

## Work Experience Highlights

**LG CNS** · Agentic AI 솔루션 Delivery 팀, 선임 (`2020.01 – 현재`)

- **LG전자 TV 사업부 경영지표 분석·시각화 및 리포트 생성 Agent** (`2026.05 – 2026.10`)  
  `LangGraph`·`BigQuery` 기반 핵심 KPI 6종 자연어 조회 및 `ASP → 물량 → Mix` 자동 드릴다운 구현. 실행 전 SQL 파싱 검증·Python 코드 실행 위임·근거 Display 2단계 가드레일로 산술 오차를 원천 차단하고, 보고 초안 작성을 **수 시간 → 수 분 단위**로 단축.
- **LG Winning Tech Advisor 과제 평가 Agent 및 계열사 확산** (`2026.02 – 2026.05`)  
  제안서(PDF) 기반 온디맨드 외부 자료(특허·논문·시장·뉴스·재무) 수집 및 2단계 평가·PDF 리포트 자동화 파이프라인 구축. `Azure → GCP` 이관 및 계열사별 SSO 미들웨어·도메인 프롬프트 모듈화로 LG전자 확산 완료 및 타 계열사 확장 기반 마련.
- **Amazon 마케팅 최적화 플랫폼(MOP)** (`2025.04 – 2026.01`)  
  희소 키워드의 ASIN 예측 후 통계적 Top-Down 분배, 두 확률변수 곱셈 분산 증폭 오류 진단·재설계, 포아송 회귀·몬테카를로 할인율 최적화 및 웹 UI 시각화 구현. 전처리 벡터화·`dtype` 최적화 및 `AWS` 주 단위 재학습 MLOps 10개월 운영으로 **ROAS +15% 이상, 운영 공수 20% 절감**.
- **LG U+ 캠페인 발신 최적화 및 고객센터 앱 배너 개인화** (`2022.01 – 2022.12`)  
  피로도 모델링·비접촉 회복 감쇠(Time Decay) 제약 최적화 구축 및 레거시 R → SQL·Python 전환. Thompson Sampling 기반 Multi-Armed Bandit으로 **배너 CTR +22%** 달성 및 12개월 상시 운영.
- **LG그룹 통합 CDP 기반 Customer360 프로파일 구축** (`2020.01 – 2021.02`)  
  `PySpark` 대규모 전처리·`SMOTE` 불균형 보정 기반 구매 전환 예측 및 DMP 자동 적재로 **캠페인 반응률 +12%** 향상, 배포 후 Data Drift 감지·재학습 루프 구축. *(외 가전 IoT ThinQ UX 가설 검정, GA 온라인 행동 페르소나 9종 분석 수행)*

> 전체 경력 상세 및 프로젝트 배경은 [포트폴리오 사이트](https://jjp-portfolio.vercel.app)에서 확인하실 수 있습니다.

---

## Research & Awards

| Project | Role & Venue / Award | Links |
| :--- | :--- | :--- |
| **[CP-Explainer](https://github.com/JJEliPark/cp-explainer)**<br/>Core-Periphery 네트워크 구조 노코드 분석·시각화 시스템 | M.S. Thesis (제1저자)<br/>🏆 **2024 한국데이터마이닝학회 추계학술대회 최우수논문상** | [Live Demo](https://cp-explainer.cloud.run/) · [Thesis](https://s-space.snu.ac.kr/bitstream/10371/220553/1/000000186807.pdf) · [Video](https://www.youtube.com/watch?v=GAMnm-1YHw8) |
| **[Revelio](https://github.com/JJEliPark/ViBA-PacificVis2024)**<br/>Google My Activity 기반 개인 라이프로그 시각화 | 공동 연구 (토픽 모델링 · 시각화 뷰)<br/>🏆 **IEEE PacificVis 2024 Best Poster Award** | [Live Demo](https://swannekim.github.io/ViBA-PacificVis2024/Revelio/) · [Video](https://www.youtube.com/watch?v=MGzVo_8N2q8) |
| **[MOE: Manga Organized with Edges](https://github.com/holinessnine/ani-net)**<br/>애니메이션·제작사 관계 XAI 네트워크 시각화 | 공동 연구 (BERT 임베딩 · 커뮤니티 분석 · 프론트엔드)<br/>**IEEE PacificVis 2025 Poster Accepted** | [Live Demo](https://moe-project-test.netlify.app/) |

---

## Technical Stack

| Category | Core | Working Knowledge |
| :--- | :--- | :--- |
| **AI & ML** | `Agentic AI` · `LangGraph` · `LLM / RAG` · `XGBoost` · `Statistical Modeling` · `Multi-Armed Bandit` | `BERT / NLP` · `Network Analysis` · `HDBSCAN · PCA` · `Monte Carlo Simulation` |
| **Data & Engineering** | `Python` · `SQL` · `PySpark` · `FastAPI` · `pytest` | `React` · `TypeScript` · `D3.js` · `Sigma.js` · `R` · `GitLab` |
| **Cloud & MLOps** | `AWS` · `GCP` · `Databricks` · `BigQuery` · `MLOps` | `Azure` · `Docker` · `Spark MLlib` · `SSO / API Integration` |

---

## Education & Certifications

- **Seoul National University (DIAL Lab)** — M.S. in Data Science (`2023.03 – 2025.02`)
- **Korea University** — B.S. in Statistics (`2014.03 – 2020.02`)
- **Certifications**
  - `Databricks Certified Data Engineer Professional` · Databricks (`2025.11`)
  - `빅데이터 분석기사` · 한국데이터산업진흥원 (`2021.12`)
