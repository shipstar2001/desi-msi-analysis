# DESI-MSI Mouse Brain Analysis

DESI-MSI(Desorption Electrospray Ionization Mass Spectrometry Imaging) 마우스 뇌 데이터 분석 코드입니다. 정상(Control) 마우스와 STZ 알츠하이머 모델 마우스의 뇌 조직 질량분석 데이터를 전처리하고, 차원 축소·클러스터링과 머신러닝 분류로 두 그룹을 구분합니다.

데이터(CSV)는 레포에 포함되어 있지 않습니다. 각 스크립트 실행 시 데이터 폴더/파일 경로를 입력합니다.

## 파일

| 파일 | 내용 |
| --- | --- |
| `preprocessing.py` | DESI-MSI 데이터 전처리: ALS 베이스라인 보정, 피크 검출, Savitzky-Golay 평활, 스케일링 |
| `pca_tsne_umap.py` | PCA / t-SNE / UMAP 차원 축소 및 시각화 |
| `random forest.py` | Random Forest 분류 (classification report, confusion matrix, ROC-AUC) |
| `xgboost.py` | XGBoost 분류 (classification report, confusion matrix, ROC-AUC) |

## 실행 환경

```bash
pip install -r requirements.txt
```

## 메모

원본 레포(`Bellerin`)에서 DESI 분석 관련 파일만 분리한 레포입니다.
