# 🦋 Masto-Net — 멀티모달 기반 유방암 진단 보조 시스템

**DINOv2 기반 의료 영상 특징 융합 및 Dual-ROI 구조를 활용한 유방암 양성·악성 분류 시스템**

Masto-Net(마스토넷)은 **PINK SIGNAL** 팀이 개발한 의료 AI 프로젝트입니다.

유방촬영술(Mammography)과 초음파(Ultrasound) 영상에서 각각 추출한 특징을 결합하여 유방 병변의 양성(Benign)과 악성(Malignant)을 분류하는 멀티모달 딥러닝 시스템을 구현했습니다.

기존 멀티모달 모델에서 초음파 병변의 특징을 더욱 효과적으로 활용하기 위해, 초음파 원본 영상과 병변 관심영역(ROI)을 함께 입력하는 **Dual-ROI Fusion 구조**를 적용했습니다.

본 프로젝트는 의료 영상 분석 모델의 성능 개선과 웹 기반 진단 보조 시스템 구현을 목표로 진행되었습니다.

> ⚠️ 본 프로젝트는 연구 및 교육 목적으로 개발한 프로토타입이며, 실제 의료 진단이나 치료 결정에 사용할 수 없습니다.

---

## 📌 프로젝트 개요

| 구분 | 내용 |
|---|---|
| 프로젝트명 | Masto-Net (마스토넷) |
| 팀명 | PINK SIGNAL |
| 개발 기간 | 2026.03 ~ 2026.06 |
| 개발 형태 | 6인 팀 프로젝트 |
| 프로젝트 분야 | 의료 AI · 멀티모달 딥러닝 |
| 핵심 기술 | DINOv2, Cross-Attention, Gated Fusion, Dual-ROI Fusion |
| 활용 데이터 | VinDr-Mammo, BUSI |
| 분류 대상 | Benign / Malignant |
| 웹 기술 | FastAPI, HTML |
| 최종 발표 성능 | Accuracy 92.11%, ROC-AUC 0.9473 |

---

## 🎯 개발 배경 및 목적

유방암 진단에는 유방촬영술과 초음파 검사 등 다양한 영상 검사가 활용됩니다.

하지만 각 검사 방식은 제공하는 정보가 다르며, 단일 영상만으로는 병변의 특징을 충분히 파악하기 어려울 수 있습니다.

특히 치밀유방에서는 유방촬영술의 병변 식별에 한계가 있어 초음파 검사와의 상호보완적인 활용이 중요합니다.

이에 본 프로젝트에서는 서로 다른 의료 영상의 특징을 통합하고, 초음파 병변 영역을 추가로 분석하는 멀티모달 모델을 개발했습니다.

**주요 개발 목표**

- 유방촬영술 및 초음파 영상 전처리
- DINOv2 기반 의료 영상 특징 추출
- Cross-Attention 및 Gated Fusion을 이용한 특징 융합
- 초음파 원본과 ROI를 활용한 Dual-ROI 모델 구현
- 클래스 불균형 대응 및 악성 재현율 개선
- AI 예측 결과를 제공하는 웹 인터페이스 구성
- 기능 테스트 및 모델 분석 결과 검증

---

## 📂 데이터셋 구성

### 1. VinDr-Mammo

유방촬영술 영상 데이터를 활용하여 유방 조직 및 병변과 관련된 영상 특징을 분석했습니다.

### 2. BUSI

Breast Ultrasound Images(BUSI) 데이터셋을 활용하여 초음파 원본 영상과 병변 마스크 정보를 분석했습니다.

병변 마스크를 기반으로 관심영역(ROI)을 추출하여 모델 학습에 활용했습니다.

### 3. Synthetic Pairing

VinDr-Mammo와 BUSI는 동일 환자의 유방촬영술과 초음파 영상을 함께 제공하는 데이터셋이 아닙니다.

따라서 동일한 양성·악성 라벨을 기준으로 두 데이터셋의 영상을 조합하는 **Synthetic Pairing** 방식을 활용했습니다.

이는 멀티모달 특징 융합 구조를 실험하기 위한 방법이며, 실제 동일 환자의 영상 관계를 반영한 것은 아닙니다.

따라서 실제 임상 적용을 위해서는 환자 단위로 대응되는 멀티모달 데이터에 대한 추가 검증이 필요합니다.

---

## 🧠 AI 모델 구조

### 1. DINOv2 기반 단일모달 모델

유방촬영술과 초음파 영상에 각각 DINOv2 기반 인코더를 적용하여 특징을 추출했습니다.

- Mammography Feature Extraction
- Ultrasound Feature Extraction
- 사전 학습된 DINOv2 백본 활용
- Fine-tuning을 통한 분류 모델 학습
- 단일모달 모델별 성능 평가

### 2. 기존 멀티모달 모델 — 2-Input MMIBC

유방촬영술과 초음파 원본 영상의 특징을 결합하는 기본 멀티모달 모델입니다.

```text
Mammography Image      Ultrasound Image
        |                      |
        v                      v
   DINOv2 Encoder         DINOv2 Encoder
        |                      |
        +----------+-----------+
                   |
                   v
             Cross-Attention
                   |
                   v
              Gated Fusion
                   |
                   v
              Classification
                   |
                   v
            Benign / Malignant
```

**핵심 구현 기술**

- **Cross-Attention:** 서로 다른 영상의 특징 간 상호작용 반영
- **Gated Multimodal Unit:** 각 모달리티의 특징을 동적으로 결합
- **Residual Block:** 융합된 특징을 활용한 분류 구조

### 3. 개선 모델 — Triple-Input(Dual-ROI)

기존 모델을 확장하여 다음 세 가지 영상을 입력으로 사용했습니다.

- 유방촬영술 원본 영상
- 초음파 원본 영상
- 초음파 병변 ROI 영상

초음파 원본과 ROI에서 추출한 특징을 먼저 결합한 뒤, 유방촬영술 특징과 융합하여 최종 분류를 수행합니다.

```text
Mammography ──────── DINOv2 ────────────┐
                                        │
Ultrasound ── DINOv2 ──┐                │
                       ├─ DualUSContextFusion
Ultrasound ROI ─ DINOv2┘                │
                       │                │
                       └───────┬────────┘
                               │
                               v
                        Cross-Attention
                               │
                               v
                          Gated Fusion
                               │
                               v
                         Classification
                               │
                               v
                        Benign / Malignant
```

Dual-ROI 구조는 초음파 전체 영상의 주변 문맥과 병변 ROI의 국소적인 특징을 함께 활용하도록 설계했습니다.

### 4. 모델 성능 개선

악성 병변의 분류 성능을 분석하고 개선하기 위해 다양한 학습 및 평가 방법을 비교했습니다.

- Class-weighted Cross-Entropy
- Focal Loss
- Class-Balanced Focal Loss
- Weighted Sampling
- Threshold Tuning
- Logit Adjustment
- Early Stopping

이러한 방법들은 개별 실험에서 비교되었으며, 모두 최종 모델에 동시에 적용된 것은 아닙니다.

### 5. 모델 결과 분석 및 시각화

- Grad-CAM 기반 시각화
- Confusion Matrix 생성
- ROC Curve 분석
- Accuracy, Precision, Recall, F1-Score, ROC-AUC 평가

---

## 🌐 웹 기반 진단 보조 시스템

AI 모델의 분석 결과를 웹에서 확인할 수 있도록 **FastAPI 기반 프로토타입**을 구성했습니다.

**주요 기능**

- 유방촬영술 영상 업로드
- 초음파 원본 영상 업로드
- 초음파 ROI 영상 업로드
- Dual-ROI 모델 기반 분석
- 양성·악성 분류 결과 표시
- 악성 확률 및 분석 정보 제공
- 모델 결과 시각화

**처리 흐름**

```text
사용자 영상 업로드
        |
        v
    FastAPI 서버
        |
        v
    영상 전처리
        |
        v
   Dual-ROI AI 모델
        |
        v
   양성·악성 분류
        |
        v
   분석 결과 생성
        |
        v
      웹 화면
```

웹 화면에서 표시하는 AI 결과는 교육용 시연 결과이며, 실제 임상 진단 결과를 의미하지 않습니다.

---

## 📊 모델 성능 평가

프로젝트 최종 발표에서 기존 MMIBC 모델과 개선 모델의 내부 평가 성능을 비교했습니다.

| 평가 지표 | 기존 MMIBC 모델 | 개선 모델 |
|---|---:|---:|
| Accuracy | 85.00% | **92.11%** |
| Macro F1 | 0.79 | **0.88** |
| Weighted F1 | 0.84 | **0.92** |
| ROC-AUC | 미제시 | **0.9473** |
| Malignant Recall | 0.61 | **0.73** |

**주요 개선 결과**

- 정확도: 85.00% → 92.11% (7.11%p 향상)
- Macro F1: 0.79 → 0.88
- Weighted F1: 0.84 → 0.92
- 악성 재현율: 0.61 → 0.73 (12%p 향상)

※ 위 수치는 프로젝트 최종 발표 기준 내부 평가 결과입니다. Synthetic Pairing 방식의 한계가 있으며, 임상 환경에서의 진단 성능을 의미하지 않습니다.

---

## 📁 Repository 구조

```text
Masto-Net/
├── README.md
├── requirements.txt
├── usecase_sequence_diagram.uml
├── __init__.py
├── dino_nn.py
│
├── app/                         # FastAPI 기반 웹 데모
│
├── baselines/                   # 베이스라인 모델 비교
├── unimodal_model/              # DINOv2 단일모달 모델
├── multimodal_model/            # 2-Input 멀티모달 모델
├── roi_fusion/                  # ROI 기반 모델 학습 및 평가
├── dual_roi_fusion/             # Triple-Input(Dual-ROI) 모델
├── recall_optimization/         # 악성 재현율 개선 실험
│
└── src/
    └── training/
        └── dinov2/             # 원본 프로젝트 구조에 맞춘 모델 코드
```

### 주요 폴더 설명

| 폴더 / 파일 | 설명 |
|---|---|
| `app/` | FastAPI 기반 AI 분석 웹 데모 |
| `unimodal_model/` | DINOv2 기반 유방촬영술·초음파 단일모달 학습 및 평가 |
| `multimodal_model/` | Cross-Attention 및 Gated Fusion 기반 멀티모달 모델 |
| `roi_fusion/` | 초음파 ROI 생성 및 ROI 기반 모델 학습 |
| `dual_roi_fusion/` | Triple-Input(Dual-ROI) 모델 구현 및 평가 |
| `recall_optimization/` | 악성 재현율 개선을 위한 학습 및 평가 실험 |
| `baselines/` | 베이스라인 모델 성능 비교 |
| `src/training/dinov2/` | 원본 프로젝트의 패키지 경로를 유지한 AI 모델 소스코드 |
| `dino_nn.py` | DINOv2 관련 모델 코드 |
| `usecase_sequence_diagram.uml` | 시스템 설계 UML 문서 |

※ 현재 GitHub에는 일부 AI 모델 코드가 최상위 폴더와 `src/training/dinov2/` 경로에 중복으로 등록되어 있습니다. 추후 프로젝트 구조를 정리할 때 `src/training/dinov2/` 경로로 통일할 예정입니다.

**주요 폴더 설명**

| 폴더 | 설명 |
|---|---|
| `unimodal_model/` | DINOv2 기반 단일모달 모델 학습 및 평가 |
| `multimodal_model/` | 2-Input 멀티모달 모델 구현 |
| `roi_fusion/` | ROI 데이터 생성 및 ROI 기반 모델 학습 |
| `dual_roi_fusion/` | Triple-Input(Dual-ROI) 모델 학습 및 평가 |
| `recall_optimization/` | 악성 재현율 개선 관련 실험 |
| `baselines/` | 모델 성능 비교를 위한 베이스라인 |
| `app/` | FastAPI 기반 웹 인터페이스 |
| `docs/` | 시스템 설계 관련 문서 |

※ 폴더 구조는 프로젝트의 주요 코드 기준이며, 실제 GitHub 업로드 범위에 따라 일부 파일이 없을 수 있습니다.

---

## 🛠 기술 스택

| 구분 | 기술 |
|---|---|
| Programming | Python |
| Deep Learning | PyTorch, torchvision, DINOv2 |
| Model Architecture | Cross-Attention, Gated Fusion, Dual-ROI Fusion |
| Image Processing | OpenCV, Pillow, CLAHE |
| Data Processing | NumPy, Pandas |
| Model Evaluation | scikit-learn |
| Visualization | Matplotlib, Seaborn, TensorBoard, Grad-CAM |
| Backend | FastAPI, Uvicorn |
| Frontend | HTML |
| Dataset | VinDr-Mammo, BUSI |
| Collaboration / QA | Git, GitHub, 기능 테스트 및 결과 검증 |

---

## 👩‍💻 담당 역할 및 기여

**QA (Quality Assurance) — 품질 보증 및 테스트**

6인 팀 프로젝트에서 QA 역할을 담당했습니다.

- 주요 시스템 기능 및 동작 결과 점검
- 모델 분류 결과 및 평가 지표 확인
- 테스트 과정에서 발생한 오류와 문제점 검토
- 웹 인터페이스의 분석 결과 표시 기능 점검
- 최종 결과물의 품질 검증 지원

본 저장소에는 팀원들이 공동 개발한 코드가 포함되어 있으며, 모든 모델 및 웹 서비스 구현이 개인 단독 작업을 의미하지는 않습니다.

---

## 🚀 실행 및 데이터 안내

본 저장소는 Masto-Net 프로젝트의 주요 개발 코드와 결과물을 정리한 포트폴리오입니다.

### 개발 환경 설정

```bash
git clone https://github.com/AllisonIT/Masto-Net.git
cd Masto-Net
pip install -r requirements.txt
```

### 학습 데이터 및 모델 파일

학습과 추론을 위해서는 VinDr-Mammo 및 BUSI 데이터셋과 학습된 모델 가중치가 별도로 필요합니다.

원본 의료 영상 데이터와 `.pth` 모델 가중치는 저장소에 포함하지 않습니다.

### 웹 데모 실행

FastAPI 웹 코드와 필요한 모델 파일이 준비된 환경에서는 다음 명령어로 서버를 실행할 수 있습니다.

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

현재 저장소는 포트폴리오 목적으로 주요 모델 구조와 실험 코드를 정리한 것이며, 실행 환경에 따라 데이터 경로 및 설정 조정이 필요할 수 있습니다.

---

## 📈 프로젝트 성과

**팀 프로젝트 주요 성과**

- DINOv2 기반 유방촬영술·초음파 멀티모달 분류 모델 개발
- Cross-Attention 및 Gated Fusion 기반 특징 융합
- Triple-Input(Dual-ROI) 모델 구조 구현
- 악성 재현율 개선을 위한 다양한 실험 수행
- 최종 발표 기준 내부 평가 정확도 92.11% 기록
- FastAPI 기반 웹 진단 보조 프로토타입 구성

---

## 📎 참고 및 유의사항

본 프로젝트는 의료 AI 연구 및 교육 목적으로 개발되었습니다.

- 의료 전문가의 진단을 대체하지 않습니다.
- 실제 임상 적용을 위해서는 별도의 검증이 필요합니다.
- Synthetic Pairing 방식으로 구성한 데이터에는 한계가 있습니다.
- 의료 영상 데이터는 원본 제공자의 이용 조건을 준수해야 합니다.
- 팀 프로젝트 코드의 공개 및 재배포는 관련 권한을 확인해야 합니다.

---

**🦋 Masto-Net — DINOv2 기반 멀티모달 유방암 진단 보조 시스템**

*PINK SIGNAL | 2026.03 – 2026.06*
