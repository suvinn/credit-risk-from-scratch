# credit-risk-from-scratch

개인 신용대출의 부도 확률(PD) 모형을 **수식부터 직접 구현**하는 프로젝트입니다.
WoE·로지스틱 회귀·AUC·PSI 같은 신용평가의 핵심 도구를 라이브러리 없이 먼저 만들고, `scikit-learn`·`scipy`의 결과와 일치하는지 테스트로 확인합니다.

- 기간: 2026.12 – 2027.02
- 개발 일지: [Lemma by Lemma › credit-risk-from-scratch](https://suvinn.github.io/categories/credit-risk-from-scratch/)

## 왜 만드나

은행은 부도를 "맞히는" 것만으로는 부족합니다. 위험한 사람을 위에 세우는 **순서**(구분력)와, PD 숫자 자체가 실제 부도율과 맞는 **수준**(calibration)을 함께 봐야 금리·충당금·자본을 정할 수 있습니다. 이 프로젝트는 그 과정을 데이터 탐색부터 바젤 IRB 자본 공식까지 직접 구현하며 따라갑니다.

## 데이터

Kaggle [Home Credit – Credit Risk Model Stability](https://www.kaggle.com/competitions/home-credit-credit-risk-model-stability)를 씁니다.

- 약 153만 건의 대출 신청, 2019-01 ~ 2020-10 (92주)
- 전체 부도율 3.14%
- 주차 변수(`WEEK_NUM`)가 있어, 시간이 지나도 모형이 안정적인지 분석할 수 있습니다.

대회 규칙상 데이터는 재배포할 수 없어 이 저장소에 포함하지 않습니다. 아래 "실행하기"를 따라 직접 내려받아 주세요.

## 진행 상황

| 단계 | 목표 시점 | 내용 | 상태 |
| --- | --- | --- | --- |
| 데이터 분석 | 2026.12 | 부도 정의와 시간 구조, 변수별 부도율, 결측·누수 점검 | 진행 중 |
| 스코어카드 | 2027.01 초 | WoE binning, 로지스틱 회귀(뉴턴법), 점수표, AUC·KS·Gini 직접 구현, 시간 기준 검증 | 예정 |
| 심화 | 2027.01 말 | calibration, PSI, 변수 군집, Vasicek 모형과 IRB 자본 공식 | 예정 |
| 설명 | 2027.02 | 거절 사유 코드와 LLM 설명문, 심사자 화면 | 예정 |
| 문서화 | 2027.02 말 | 모형 문서, 데모 | 예정 |

## 노트북

| 노트북 | 내용 |
| --- | --- |
| [01_target_time.ipynb](notebooks/01_target_time.ipynb) | 부도율과 주차별 추이, 부도 정의·성과 기간, 2020년 4월 저건수 구간 |

## 실행하기

Python 3.12 기준입니다.

```bash
git clone https://github.com/suvinn/credit-risk-from-scratch.git
cd credit-risk-from-scratch

python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Kaggle 대회 페이지에서 규칙에 동의한 뒤, API 토큰(~/.kaggle/kaggle.json)을 준비합니다.
mkdir -p data && cd data
kaggle competitions download -c home-credit-credit-risk-model-stability
unzip home-credit-credit-risk-model-stability.zip
cd ..

jupyter lab
```

노트북은 `notebooks/` 폴더에서 `../data/parquet_files/train/` 경로로 데이터를 읽습니다.

## 폴더 구조

```
data/        대회 데이터 (git에 포함하지 않음)
notebooks/   분석 노트북
src/         직접 구현한 모듈 (예정)
tests/       라이브러리 결과와 비교하는 테스트 (예정)
docs/        모형 문서 (예정)
```
