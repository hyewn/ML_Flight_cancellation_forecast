# 제주공항 항공편 결항 예측

기상 및 항공기 운항 데이터를 활용하여 제주공항의 항공편 결항 가능성을 예측하는 머신러닝 팀 프로젝트

## 프로젝트 개요

- 학습 데이터 기간 | 2022년 ~ 2024년
- 테스트 데이터 기간 | 2025년
- 데이터 출처 | 항공기상청, 항공정보포털시스템

## 담당 역할

- 항공기상청 및 항공정보포털시스템 데이터 크롤링
- 기상·운항 데이터 전처리 및 학습 데이터셋 구축

## 적용 모델

| 구분 | 모델 |
| --- | --- |
| 머신러닝 | Logistic Regression, Random Forest, XGBoost |
| 시계열 분석 | ARIMA, SARIMAX |
| 딥러닝 | LSTM, GRU |

## 기술 스택

- Language : Python
- Data Collection : Selenium, Requests
- Data Processing : Pandas, NumPy
- Modeling : Scikit-learn, XGBoost, TensorFlow, Statsmodels
