# Steam 게임 성공 요인 분석 (Steam Game Success Analysis)

Steam 게임 데이터를 분석해 게임의 **상대적 인기도**와 관련된 특성을 탐색하고, 머신러닝 모델이 인기 있는 게임을 분류할 수 있는지 평가한 데이터 분석 기말 프로젝트입니다.

- 과목: 데이터 분석
- 작성자: 아이다나
- 작성일: 2026년 11월

## 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 데이터셋 | Hugging Face `Z02Z/steam-games-dataset` |
| 원본 데이터 | 122,876개 게임, 41개 열 |
| 분석 대상 | 소유자 수 구간이 `0 - 0`인 기록을 제외한 100,991개 게임 |
| 인기도 대리 지표 | 추정 소유자 수 구간의 중간값 (`owners_mid`) |
| 목표 변수 | `owners_mid` ≥ 35,000 (75 퍼센타일)이면 성공(1), 아니면 비성공(0) |
| 모델 | Logistic Regression, Decision Tree, Random Forest, XGBoost |

## 주요 결과

- 성공 게임 비율은 약 25.32%로 클래스가 불균형합니다.
- 조사한 가격 범주 중 무료 게임의 관측 성공률이 가장 높았습니다 (39.05%).
- XGBoost가 가장 높은 ROC-AUC(0.8311)와 Accuracy(0.8255)를 기록했고, 기본 임계값 0.5에서는 Random Forest의 F1-score(0.6129)가 가장 높았습니다.
- XGBoost의 임계값을 약 0.3157로 조정하면 F1-score가 0.6264로 향상되었습니다.

## 한계

- 추정 소유자 수는 구간 값이므로 중간값은 근사치입니다.
- 목표 변수는 상대적 인기도이며 매출이나 이익을 의미하지 않습니다.
- DLC 수, 일부 Steam 카테고리 등은 출시 후에 바뀔 수 있어 시간적 정보 누출 가능성이 있습니다.
- 최적 임계값은 테스트 데이터에서 찾았으므로 성능이 다소 낙관적일 수 있습니다.
- 결과는 통계적 연관성이며 인과관계를 의미하지 않습니다.

## 폴더 구조

```
steam-game-success-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── Game_Success_Analysis.ipynb
├── report/        (선택) 최종 보고서 PDF
└── slides/        (선택) 발표 자료 PDF
```

데이터 파일(`data/`)은 용량이 커서(약 180MB) 저장소에 포함하지 않았습니다. 노트북을 실행하면 자동으로 내려받습니다.

## 실행 방법

1. 저장소를 내려받습니다.
   ```bash
   git clone https://github.com/<사용자이름>/steam-game-success-analysis.git
   cd steam-game-success-analysis
   ```
2. 가상환경을 만들고 패키지를 설치합니다.
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate

   pip install -r requirements.txt
   ```
3. Jupyter에서 `notebooks/Game_Success_Analysis.ipynb`를 열고 **Run All**을 실행합니다.
   - 두 번째 셀이 데이터셋을 `data/raw/steam_games.parquet`에 자동으로 내려받습니다.
   - 노트북은 `notebooks/` 폴더 기준 상대 경로(`../data/raw/`)를 사용하므로 폴더 위치를 바꾸지 마세요.

## 사용한 도구

Python, pandas, NumPy, matplotlib, seaborn, scikit-learn, XGBoost
