# 신체 정보로 남성 체지방률 예측하기

나이, 키, 몸무게, 신체 둘레와 BMI로 체지방률을 예측하고 평균 절대 오차(MAE)가 가장 작은 회귀 모델을 선택한다.

## Google Colab 실행 방법

1. GitHub에서 Code → Download ZIP을 선택하고 압축을 푼다.
2. https://colab.research.google.com 에서 파일 → 노트북 업로드로 BodyFat.ipynb를 연다. 기본 Python 3 CPU 런타임을 사용한다.
3. 왼쪽 폴더 아이콘을 눌러 /content 아래에 data 폴더를 만든다. data 폴더에 압축을 푼 data/bodyfat.csv를 업로드한다. 최종 경로는 /content/data/bodyfat.csv이다.
4. 업로드가 끝나면 런타임 → 모두 실행을 선택한다. 별도 설치나 API 키는 필요 없다. 새 런타임에서는 CSV를 다시 업로드한다.
5. 모델별 평가표와 선택된 모델 이름을 확인한다. 파일을 찾지 못하면 폴더 이름과 파일명의 대소문자를 확인한다.

## 데이터와 평가

[원본 Kaggle Body Fat Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/body-fat-prediction-dataset)에서 남성 252명 중 키 100cm 미만 또는 체지방률 0% 이하인 두 행을 제외했다. 체지방률 산출에 사용되는 Density는 입력에서 제외했다.

동일한 5겹 교차검증으로 250명의 검증 예측을 모아 평가한다. MAE와 RMSE는 낮을수록, R²는 높을수록 좋다. 아래는 로컬 실행 결과이며 패키지 버전에 따라 차이가 생길 수 있다.

| 모델 | MAE (%p) | RMSE (%p) | R² |
|---|---:|---:|---:|
| Linear Regression | 3.683 | 4.522 | 0.700 |
| Random Forest | 3.865 | 4.769 | 0.666 |
| SVR | 4.574 | 5.685 | 0.525 |
