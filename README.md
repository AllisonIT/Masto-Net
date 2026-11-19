# 🦋 Masto-Net — 멀티모달 기반 유방암 진단 보조 시스템

**DINOv2 기반 유방촬영술·초음파 영상 특징 융합을 활용한 유방암 양성·악성 분류 시스템**

Masto-Net(마스토넷)은 **PINK SIGNAL** 팀이 개발한 의료 AI 프로젝트로, 유방촬영술(Mammography)과 초음파(Ultrasound) 영상을 함께 분석하여 유방암 진단을 보조하는 멀티모달 AI 시스템입니다.

DINOv2 기반 특징 추출과 ROI Fusion 및 Dual-ROI Fusion 구조를 활용하여 서로 다른 의료 영상에서 얻은 정보를 통합하고, 양성(Benign)과 악성(Malignant)을 분류하도록 구성했습니다.

---

## 📌 프로젝트 개요

| 구분 | 내용 |
|---|---|
| **프로젝트명** | Masto-Net (마스토넷) |
| **팀명** | PINK SIGNAL |
| **개발 기간** | 2026.03 ~ 2026.06 |
| **개발 형태** | 6인 팀 프로젝트 |
| **프로젝트 분야** | 의료 AI · 멀티모달 딥러닝 · 유방암 진단 보조 |
| **핵심 기술** | DINOv2, Cross-Attention, Gated Fusion, Dual-ROI Fusion |
| **활용 데이터** | VinDr-Mammo, BUSI |
| **분류 대상** | Benign / Malignant |
| **내부 평가 성능** | Accuracy 92.11%, ROC-AUC 0.9473 |

---

## 🎯 개발 배경 및 목적

유방암 진단에는 유방촬영술과 초음파 검사 등 다양한 의료 영상 검사가 활용됩니다.

하지만 단일 영상만을 활용한 분석은 각 검사 방식이 제공하는 정보를 충분히 반영하지 못할 수 있습니다.

특히 치밀유방에서는 유방촬영술만으로 병변을 확인하기 어려울 수 있어 초음파 검사와의 상호보완적 활용이 중요합니다.

본 프로젝트는 서로 다른 영상 모달리티의 특징을 통합하여 유방암 양성·악성 분류를 보조하는 AI 시스템 구축을 목표로 했습니다.

**주요 개발 목표**

- 유방촬영술 및 초음파 영상 데이터 전처리
- DINOv2 기반 모달리티별 특징 추출
- 병변 관심영역(ROI) 기반 영상 분석
- Cross-Attention 및 Gated Fusion 기반 멀티모달 특징 결합
- Dual-ROI Fusion 구조를 활용한 분류 모델 개선
- 클래스 불균형을 고려한 학습 및 악성 재현율 개선 실험
- Grad-CAM 기반 분석 결과 시각화
- 웹 기반 진단 보조 인터페이스 구성

---

## 📂 데이터셋 구성

### 1. VinDr-Mammo

유방촬영술 영상 데이터를 활용하여 유방 조직 및 병변 관련 특징을 분석했습니다.

### 2. BUSI

Breast Ultrasound Images(BUSI) 데이터셋을 활용하여 초음파 영상과 병변 관심영역(ROI) 정보를 분석했습니다.

초음파 병변 마스크를 활용한 ROI 추출 및 데이터 전처리 과정을 구성했습니다.

### 3. Synthetic Pairing

본 프로젝트에서는 실제 동일 환자의 유방촬영술과 초음파 영상이 쌍으로 제공되는 데이터셋을 사용하지 않았습니다.

대신 서로 다른 공개 데이터셋의 영상을 동일 라벨 기준으로 조합하는 **Synthetic Pairing** 방식을 활용하여 멀티모달 학습 데이터를 구성했습니다.

이 방식은 멀티모달 특징 융합 구조를 실험하는 데 활용되었지만, 실제 동일 환자의 두 영상 사이에 존재하는 의학적 연관성을 반영하지 못한다는 한계가 있습니다.

따라서 본 프로젝트의 결과를 실제 동일 환자 기반 멀티모달 진단 성능으로 해석해서는 안 되며, 임상 적용을 위해서는 환자 단위로 대응되는 데이터에서의 추가 검증이 필요합니다.

---

## 🧠 AI 모델 구조 및 주요 구현 기능

### 1. 의료 영상 전처리

유방촬영술과 초음파 영상의 입력 특성을 고려하여 모델 학습용 데이터를 구성했습니다.

- 의료 영상 크기 조정 및 정규화
- 데이터 증강(Augmentation)
- 초음파 병변 마스크 기반 ROI 추출
- ROI Bounding Box 생성 및 관심영역 Crop
- 학습·검증·테스트 데이터 구성
- Synthetic Pairing 기반 멀티모달 데이터셋 생성

### 2. DINOv2 기반 단일모달 특징 추출

유방촬영술과 초음파 영상에 각각 DINOv2 기반 인코더를 적용하여 영상 특징을 추출하도록 구성했습니다.

- Mammography Feature Extraction
- Ultrasound Feature Extraction
- 단일모달 분류 모델 학습 및 평가
- 사전 학습 모델 활용 및 Fine-tuning 실험

### 3. 멀티모달 특징 융합

두 영상 모달리티에서 추출한 특징을 결합하여 양성·악성 분류에 활용합니다.

주요 구현 요소는 다음과 같습니다.

- **Cross-Attention:** 서로 다른 영상 모달리티 간 특징의 상호작용 반영
- **Gated Multimodal Unit:** 모달리티별 특징 결합
- **Residual Block:** 특징 융합 후 분류를 위한 신경망 구조
- **Multimodal Fusion:** 유방촬영술과 초음파 영상 특징 통합

### 4. ROI Fusion 및 Dual-ROI Fusion

초음파 병변 관심영역을 활용한 ROI Fusion 모델과 Dual-ROI Fusion 모델 구조를 실험했습니다.

- 초음파 병변 ROI 추출
- ROI 기반 멀티모달 데이터셋 구성
- ROI Fusion 모델 학습 및 평가
- Dual-ROI Fusion 모델 구조 구현
- 다양한 ROI 융합 방식 및 실험 설정 비교

### 5. 악성 재현율 개선 실험

악성 병변의 분류 성능을 분석하기 위해 클래스 불균형 대응 및 분류 기준 조정 방법을 실험했습니다.

- Focal Loss
- Class-Balanced Focal Loss
- 클래스 가중치 조정
- Threshold Tuning
- Logit Adjustment
- Accuracy, Precision, Recall, F1-Score, ROC-AUC 평가

각 방법은 실험 및 비교 목적으로 구현되었으며, 모든 방법이 최종 모델에 동시에 적용된 것은 아닙니다.

### 6. XAI 기반 결과 해석

의료 AI 예측 결과를 이해하는 데 도움을 주기 위한 시각화 기능을 구성했습니다.

- Grad-CAM 기반 시각화 코드
- 영상별 모델 예측 결과 분석
- 병변 관심영역 및 모델 특징 분석 지원

---

## ⚙️ 시스템 분석 흐름

```text
Mammography Images           Ultrasound Images
        |                            |
        v                            v
   Preprocessing               Preprocessing
        |                            |
        |                       ROI Extraction
        |                            |
        v                            v
   DINOv2 Encoder              DINOv2 Encoder
        |                            |
        +-------------+--------------+
                      |
                      v
          Multimodal Feature Fusion
          (Cross-Attention / Gated)
                      |
                      v
            ROI / Dual-ROI Fusion
              Experimentation
                      |
                      v
              Classification
                      |
                      v
              Benign / Malignant
                      |
                      v
          Evaluation & Visualization
                      |
                      v
                 Web Interface
```

※ 위 흐름은 프로젝트의 주요 모델 구성 요소와 실험 과정을 개념적으로 표현한 것입니다. 개별 실험 모델의 실제 내부 구조는 각 소스코드를 참고해 주세요.

---

## 📊 모델 성능 평가

최종 발표에서 기존 MMIBC 모델과 개선 모델의 내부 평가 성능을 비교했습니다.

| 평가 지표 | 기존 MMIBC 모델 | 개선 모델 |
|---|---:|---:|
| Accuracy | 85.00% | **92.11%** |
| Macro F1 | 0.79 | **0.88** |
| Weighted F1 | 0.84 | **0.92** |
| ROC-AUC | 미제시 | **0.9473** |
| Malignant Recall | 0.61 | **0.73** |

**주요 평가 결과**

- 정확도: 85.00% → 92.11% (**7.11%p 향상**)
- Macro F1: 0.79 → 0.88
- Weighted F1: 0.84 → 0.92
- 악성 재현율: 0.61 → 0.73 (**12%p 향상**)
- 개선 모델 ROC-AUC: 0.9473

위 수치는 프로젝트 최종 발표에서 보고된 내부 실험 결과입니다.

**평가 시 주의사항**

- Synthetic Pairing 데이터 구성에 따른 한계가 존재합니다.
- 실제 동일 환자의 유방촬영술·초음파 데이터를 이용한 검증 결과가 아닙니다.
- 독립적인 외부 임상 데이터 검증이 필요합니다.
- 실제 의료 현장에서의 진단 정확도나 적용 가능성을 보장하지 않습니다.

---

## 📁 주요 소스코드 구성

본 저장소에는 단일모달 모델부터 멀티모달 특징 융합, ROI 기반 분석, 성능 개선 실험까지의 주요 Python 코드가 포함되어 있습니다.

| 폴더 / 파일 | 주요 내용 |
|---|---|
| `unimodal_model/` | DINOv2 기반 단일모달 모델, 학습 및 평가 |
| `multimodal_model/` | 멀티모달 모델 구조, 데이터셋 처리, 학습 및 평가 |
| `roi_fusion/` | 초음파 ROI 생성 및 ROI 기반 모델 학습 |
| `dual_roi_fusion/` | Dual-ROI Fusion 모델 및 성능 평가 |
| `recall_optimization/` | Focal Loss, Class-Balanced Loss, Threshold Tuning, Logit Adjustment 실험 |
| `baselines/` | 베이스라인 모델 비교 |
| `dino_nn.py` | DINOv2 관련 소스코드 |
| `src/training/` | 프로젝트 모델 학습 관련 코드 |

본 저장소는 연구 개발 과정의 주요 모델과 실험 코드를 공개 가능한 범위에서 정리한 포트폴리오입니다.

실험 코드에는 서로 다른 버전과 설정이 포함될 수 있으며, 저장소에 포함된 모든 실험 코드가 최종 서비스에 적용된 것은 아닙니다.

---

## 🛠 기술 스택

| 구분 | 기술 |
|---|---|
| Programming | Python |
| Deep Learning Framework | PyTorch, torchvision |
| AI Backbone | DINOv2 |
| Model Architecture | Cross-Attention, Gated Multimodal Unit, Residual Block |
| Multimodal Learning | ROI Fusion, Dual-ROI Fusion |
| Image Processing | OpenCV, Pillow |
| Data Processing | NumPy, Pandas |
| Model Evaluation | scikit-learn |
| Visualization | Matplotlib, Seaborn, TensorBoard |
| Explainable AI | Grad-CAM |
| Dataset | VinDr-Mammo, BUSI |
| Quality Assurance | 기능 테스트 및 모델 결과 검증 |

---


## 📈 프로젝트 성과

**팀 프로젝트 주요 성과**

- 유방촬영술과 초음파 영상을 활용한 멀티모달 분석 구조 구성
- DINOv2 기반 영상 특징 추출 모델 활용
- ROI Fusion 및 Dual-ROI Fusion 구조 개발·실험
- 클래스 불균형 및 악성 재현율 개선 방법 비교
- 개선 모델 내부 평가 정확도 92.11% 기록
- 악성 재현율 0.61에서 0.73으로 개선
- 의료 영상 AI 분석 결과를 제공하는 웹 인터페이스 구성

**QA 관점의 기여**

- 프로젝트 기능 및 모델 분석 결과 검증 지원
- 테스트를 통한 오류 및 품질 문제 확인
- 최종 결과물의 품질 점검 과정 참여

---

## 🚀 실행 및 데이터 안내

본 저장소는 Masto-Net 프로젝트의 개발 결과와 주요 산출물을 포트폴리오 목적으로 정리한 것입니다.

원본 의료 영상 데이터와 재배포 권한이 확인되지 않은 학습 자료는 저장소에 포함하지 않습니다.

전체 AI 모델 학습 및 평가를 위해서는 다음 항목이 필요합니다.

- Python 및 관련 라이브러리 설치
- VinDr-Mammo 및 BUSI 데이터셋 준비
- 모델 설정 파일의 데이터 경로 확인
- 필요한 사전 학습 모델 가중치 준비
- 모델 학습 및 평가 스크립트 실행 환경 구성

현재 저장소는 주요 모델 구조와 실험 코드를 확인하기 위한 포트폴리오 형태이며, 데이터셋과 모델 가중치가 포함되지 않아 모든 기능을 즉시 재현할 수 있는 상태는 아닙니다.

또한 일부 코드의 상대경로 및 import 구조는 실행 환경에 맞게 조정이 필요할 수 있습니다.

---

## 📎 참고 및 유의사항

본 프로젝트는 **의료 AI 연구 및 교육 목적**으로 개발되었습니다.

- AI 예측 결과는 의료 전문가의 진단을 대체하지 않습니다.
- 실제 임상 적용을 위해서는 독립적인 외부 데이터 검증이 필요합니다.
- Synthetic Pairing 기반 실험 결과의 일반화에는 제한이 있습니다.
- 데이터 사용 및 재배포는 원본 제공자의 이용 조건을 따라야 합니다.
- 공개된 소스코드는 팀 프로젝트에서 개발한 연구·실험 결과물입니다.

---

**🦋 Masto-Net — DINOv2 기반 멀티모달 유방암 진단 보조 시스템**

*PINK SIGNAL | 2026.03 – 2026.06*
