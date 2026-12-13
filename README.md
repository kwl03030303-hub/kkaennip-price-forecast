# 깻잎 도매가격 예측

기계학습실습 기말 프로젝트 · 23011848 김우린 (데이터사이언스학과)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kwl03030303-hub/kkaennip-price-forecast/blob/main/kkaennip_forecast.ipynb)

발표 영상: https://youtu.be/_rnAHmxkOTo

## 프로젝트 소개

가격 흐름, 명절, 날씨, 다른 채소 가격을 이용해 가락시장 깻잎 가격을 내일부터 1주 뒤까지 예측했습니다.

- 데이터: 2021년 1월 ~ 2026년 12월, 1,798일
- 모델: 10개 모델을 비교한 뒤 Voting(Ridge + RandomForest + LightGBM)을 최종 모델로 선택
- 결과(1주 뒤 예측): 평균 오차 4,827원. "오늘 가격 그대로" 예측(6,010원)보다 19.7% 줄었습니다.

## 실행 방법 (Colab)

1. 위의 **Open in Colab** 버튼을 누릅니다.
2. Colab 메뉴에서 **런타임 → 모두 실행**을 누릅니다.
3. 경고 창이 뜨면 **무시하고 계속하기**를 누릅니다.
4. 2~3분 정도 기다리면 끝까지 실행됩니다.

데이터와 글꼴은 첫 셀이 자동으로 내려받기 때문에 따로 올릴 필요가 없습니다.

## 실행 확인

아래 값이 나오면 정상입니다.

- 첫 셀: `데이터 파일 확인: True`
- 테스트 결과: `MAE : 4,827원` (Colab 버전에 따라 몇 원 차이가 날 수 있음)
- 그래프의 한글이 깨지지 않고 보임

오류가 나면 **런타임 → 런타임 연결 해제 및 삭제**를 누른 뒤 다시 **모두 실행**합니다.

## 파일 구성

| 파일 | 내용 |
|---|---|
| `kkaennip_forecast.ipynb` | 전체 코드 |
| `data/kkaennip_daily.csv` | 학습용 데이터 |
| `data/raw/` | 원본 데이터 5개 |
| `data/README.md` | 데이터 열 설명 |
| `fonts/NanumGothic.ttf` | 그래프 한글 글꼴 |

## 데이터 출처

KAMIS 도매가격, Open-Meteo 날씨, 가락시장 반입물량, 네이버 데이터랩 검색량, 공휴일 정보
