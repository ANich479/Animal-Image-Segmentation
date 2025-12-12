# 🐾 Animal Image Segmentation Project

## 📌 Overview
이 프로젝트는 **데이콘(Dacon) 동물 이미지 세그멘테이션 챌린지** (수업 내 비공개 대회) 수행 결과물입니다.  
다양한 동물 이미지에서 **배경(Background), 외곽선(Border), 동물(Animal)** 영역을 픽셀 단위로 정확하게 분할하는 Semantic Segmentation 모델을 개발했습니다.

단순한 모델 적용을 넘어, **Transformer 기반 모델 도입, Hybrid Loss 설계, Test-Time Augmentation(TTA), 4-Fold Ensemble**을 통해 성능을 극대화했습니다.

* **Task**: Multi-class Semantic Segmentation (3 Classes)
* [cite_start]**Final Score**: **mIoU 0.83015** (Private Leaderboard Best Score) [cite: 51]
* **Model**: SegFormer-B3 based Ensemble

---

## 🛠 Approach & Method

### 1. Model Architecture: SegFormer-B3
[cite_start]초기 CNN 기반(U-Net++, EfficientNet) 모델의 한계인 경계선 검출 문제를 해결하기 위해 **Transformer 기반의 SegFormer-B3**를 채택했습니다. [cite: 20, 23]
* [cite_start]**Selection Reason**: B4, B5 등 더 큰 모델도 실험했으나, 데이터셋 규모 대비 과적합(Overfitting) 문제와 학습 효율성을 고려했을 때 B3가 최적의 성능을 보였습니다. [cite: 119]
* **Pretrained Weights**: ImageNet & ADE20K Pretrained weights 사용.

### 2. Training Strategy
* [cite_start]**Hybrid Loss Function**: 클래스 불균형과 경계면 인식 성능을 동시에 잡기 위해 복합 손실 함수를 설계했습니다. [cite: 94]
    $$\mathcal{L}_{total} = \mathcal{L}_{Dice} + \mathcal{L}_{CE} + 0.5 \times \mathcal{L}_{Lovasz}$$
* [cite_start]**Differential Learning Rate**: Encoder($6e^{-5}$)와 Decoder($3e^{-4}$)에 서로 다른 학습률을 적용하여, 사전 학습된 특징은 보존하면서 헤드 부분의 학습을 가속화했습니다. [cite: 98, 99]
* [cite_start]**EMA (Exponential Moving Average)**: 학습 후반부 가중치 진동을 억제하고 일반화 성능을 높이기 위해 EMA를 적용했습니다. [cite: 101]

### 3. Data Augmentation (Albumentations)
[cite_start]동물의 비정형적인 형태를 모델이 잘 학습하도록 강도 높은 증강 기법을 적용했습니다. [cite: 74, 82]
* **Geometric**: ElasticTransform, GridDistortion, ShiftScaleRotate (형태 변형 대응)
* **Regularization**: CoarseDropout (가려진 객체 인식 유도), GaussNoise

### 4. Inference Optimization
* [cite_start]**4-Fold Ensemble**: 교차 검증된 4개 모델의 Logit을 평균하여 예측 신뢰도를 확보했습니다. [cite: 105]
* [cite_start]**TTA (Test Time Augmentation)**: Multi-scale (0.75, 1.0, 1.25) 및 Horizontal Flip을 적용하여 추론 성능을 보정했습니다. [cite: 107]
* [cite_start]**Post-processing**: Morphology 연산(Open/Close) 및 픽셀 수 기반 필터링(min_size=200)으로 노이즈를 제거했습니다. [cite: 110, 111]

---

## 📊 Experiments & Results

| Stage | Model | Techniques | Validation mIoU | Note |
|:---:|:---:|:---|:---:|:---|
| 1 | U-Net++ (Eff-B4) | Dice+Focal | 0.8228 | [cite_start]Baseline [cite: 7] |
| 2 | SegFormer-B3 | Dice+CE | 0.8263 | [cite_start]Transformer 도입 [cite: 28] |
| 3 | SegFormer-B4 | Advanced Aug | 0.8182 | [cite_start]Overfitting 발생 (Performance Drop) [cite: 39] |
| **4** | **SegFormer-B3** | **Ensemble + TTA + Lovasz** | **0.8301** | [cite_start]**Final Best Model** [cite: 49] |

> **Retrospective (Lesson Learned)** > 무조건 큰 모델(B4)이 좋은 성능을 보장하지 않음을 확인했습니다. [cite_start]데이터셋의 크기와 특성에 맞춰 적절한 모델(B3)을 선택하고, **Lovasz Loss**나 **TTA** 같은 디테일한 최적화 기법이 성능 향상에 더 결정적임을 배웠습니다. [cite: 120, 127]

<br>

## 📂 File Structure
데이터셋은 저작권 및 대회 규정상 포함되어 있지 않습니다. 코드를 실행하려면 아래 구조로 데이터를 위치시켜야 합니다.

```text
├── data/
│   ├── train/
│   │   ├── images/     # 학습 이미지 (*.jpg)
│   │   └── trimaps/    # 학습 마스크 (*.png)
│   └── test/
│       └── images/     # 테스트 이미지
├── results/            # 실험 결과 이미지
├── main.ipynb          # 전체 학습 및 추론 코드
└── requirements.txt    # 필요 라이브러리