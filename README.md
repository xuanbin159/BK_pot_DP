# BK_pot_DP
# Data Preprocessing

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xuanbin159/BK_pot_CL/blob/main/1_data_preprocessing.ipynb)

## 개요

본 저장소는 논문 *"Transforming Market Whitespaces into New Product Concepts: A Text Embedding and Inversion Approach"* (Journal of Engineering Design, https://doi.org/10.1080/09544828.2025.2568820) 에서 사용된 데이터 전처리 코드를 포함하고 있습니다. 원시 제품 데이터의 정제부터 학습/테스트 분할까지 전체 전처리 과정을 다룹니다.

## 노트북 구성

| 노트북 | 내용 |
|---|---|
| `prereviews.ipynb` | 원시 제품 설명 필터링(50단어 이상), GPT-4o를 활용한 텍스트 표준화 및 요약 생성 |
| `1_data_preprocessing.ipynb` | 표준화된 데이터 로드, 연도별 출시 분포 시각화, 날짜 기준 학습/테스트 데이터 분할 |

## 실행 순서

`prereviews.ipynb`를 먼저 실행하여 원시 데이터를 표준화한 뒤, `1_data_preprocessing.ipynb`에서 학습/테스트 분할을 수행합니다.

## 실행 환경

Google Colab 환경에서 실행되며, Google Drive 마운트와 OpenAI API 키가 필요합니다.

## 의존성

```
openai, pandas, numpy, matplotlib, tqdm, numerize
```
