# 🦋 Masto-Net — 멀티모달 기반 유방암 진단 보조 시스템

**DINOv2 기반 유방촬영술·초음파 영상 특징 융합을 활용한 유방암 양성·악성 분류 시스템**

Masto-Net(마스토넷)은 PINK SIGNAL 팀이 개발한 의료 AI 프로젝트로, 유방촬영술(Mammography)과 초음파(Ultrasound) 영상을 함께 분석하여 유방암 진단을 보조하는 멀티모달 AI 시스템입니다.

DINOv2 기반 특징 추출과 Dual-ROI Fusion 구조를 활용하여 서로 다른 의료 영상에서 얻은 정보를 통합하고, 양성(Benign) 및 악성(Malignant)을 분류하도록 구성했습니다.

---

## 📌 프로젝트 개요

| 구분 | 내용 |
|---|---|
| 프로젝트명 | Masto-Net (마스토넷) |
| 팀명 | PINK SIGNAL |
| 개발 기간 | 2026.03 ~ 2026.06 |
| 개발 형태 | 6인 팀 프로젝트 |
| 프로젝트 분야 | 의료 AI · 멀티모달 딥러닝 · 유방암 진단 보조 |
| 핵심 기술 | DINOv2, Dual-ROI Fusion, Multimodal Learning |
| 활용 데이터 | VinDr-Mammo, BUSI |
| 분류 대상 | Benign / Malignant |
| 최종 모델 성능 | Accuracy 92.11%, ROC-AUC 0.9473 |

---

## 🎯 개발 배경 및 목적

유방암 진단에는 유방촬영술과 초음파 검사 등 여러 의료 영상 검사가 활용됩니다.

하지만 단일 영상만을 활용한 분석은 각 검사 방식이 제공하는 정보를 충분히 반영하지 못할 수 있습니다.

특히 치밀유방에서는 유방촬영술만으로 병변을 확인하기 어려울 수 있어 초음파 검사와의 상호보완적 활용이 중요합니다.

본 프로젝트는 서로 다른 영상 모달리티의 특징을 통합하여 유방암 양성·악성 분류를 보조하는 AI 시스템 구축을 목표로 했습니다.

**프로젝트 목표**

- 유방촬영술 및 초음파 영상 입력 환경 구성
- 모달리티별 영상 특징 추출
- DINOv2 기반 특징 표현 학습 구조 활용
- Dual-ROI Fusion 기반 특징 융합
- 양성·악성 분류 및 결과 제공
- Grad-CAM, XAI 기반 분석 결과 해석 지원
- 웹 기반 통합 진단 보조 인터페이스 구성

---

## 📂 데이터셋 구성

### 1. VinDr-Mammo

유방촬영술 영상 데이터를 활용하여 유방 조직 및 병변 관련 특징을 분석했습니다.

### 2. BUSI

Breast Ultrasound Images(BUSI) 데이터셋을 활용하여 초음파 영상과 병변 ROI 정보를 분석했습니다.

### 3. Synthetic Pairing

실제 동일 환자의 유방촬영술과 초음파 영상이 쌍으로 제공되는 데이터셋을 사용한 것은 아닙니다.

서로 다른 공개 데이터셋의 영상을 동일 라벨 기준으로 조합하는 Synthetic Pairing 방식을 활용하여 멀티모달 학습 데이터를 구성했습니다.

따라서 실제 동일 환자의 두 영상 간 관계를 학습한 것으로 해석해서는 안 되며, 실제 임상 적용을 위해서는 환자 단위로 대응되는 멀티모달 데이터에서의 추가 검증이 필요합니다.

---

## 🧠 AI 모델 구조

### 1. 영상 전처리

- 유방촬영술 및 초음파 영상 전처리
- 데이터 라벨 확인
- 병변 ROI 기반 입력 구성
- 멀티모달 학습 데이터 준비

### 2. DINOv2 특징 추출

각 영상 모달리티에서 DINOv2 기반 특징을 추출합니다.

- Mammography Feature Extraction
- Ultrasound Feature Extraction
- ROI Feature Extraction

### 3. Dual-ROI Fusion

모달리티별 영상 특징과 ROI 정보를 결합하여 양성·악성 분류에 활용합니다.

### 4. 분류 및 결과 해석

- Benign / Malignant 이진 분류
- 예측 결과 및 분류 지표 제공
- Grad-CAM, XAI 기반 결과 시각화 구조

---

## ⚙️ 시스템 분석 흐름

```text
Mammography Images       Ultrasound Images
        |                        |
        v                        v
   Preprocessing            Preprocessing
        |                        |
        v                        v
   DINOv2 Encoder           DINOv2 Encoder
        |                        |
        +-----------+------------+
                    |
                    v
             Dual-ROI Fusion
                    |
                    v
             Classification
                    |
                    v
             Benign / Malignant
                    |
                    v
          Analysis & Visualization
                    |
                    v
              Web Interface
```

---

## 📊 모델 성능 평가

최종 발표에서 기존 MMIBC 모델과 개선 모델의 성능을 비교했습니다.

| 평가 지표 | 기존 MMIBC 모델 | 개선 모델 |
|---|---:|---:|
| Accuracy | 85.00% | **92.11%** |
| Macro F1 | 0.79 | **0.88** |
| Weighted F1 | 0.84 | **0.92** |
| ROC-AUC | 미제시 | **0.9473** |
| Malignant Recall | 0.61 | **0.73** |

개선 모델은 기존 모델 대비 정확도와 악성 재현율이 향상된 것으로 보고되었습니다.

**평가 시 주의사항**

- 위 성능은 프로젝트 내부 평가 결과입니다.
- Synthetic Pairing 데이터 구성의 한계가 존재합니다.
- 실제 동일 환자 기반 멀티모달 데이터에서의 추가 검증이 필요합니다.
- 임상 진단 정확도나 실제 의료 현장 적용 가능성을 보장하지 않습니다.

---

## 🛠 기술 스택

| 구분 | 기술 |
|---|---|
| Programming | Python |
| Deep Learning | DINOv2, Multimodal Learning |
| Medical Imaging | Mammography, Ultrasound, ROI |
| Feature Fusion | Dual-ROI Fusion |
| Explainable AI | Grad-CAM, XAI |
| Dataset | VinDr-Mammo, BUSI |
| Quality Assurance | 품질 보증, 테스트 및 결과 검증 |

※ 기술 스택은 최종 발표자료에서 확인된 내용을 기준으로 작성했습니다.


---

## 📈 프로젝트 성과

- 유방촬영술과 초음파 영상을 통합하는 멀티모달 분석 구조 구성
- DINOv2 기반 특징 추출 및 Dual-ROI Fusion 적용
- 내부 평가 정확도 92.11% 기록
- 악성 재현율 0.61에서 0.73으로 개선
- 의료 영상 AI 분석 결과를 제공하는 웹 UI 구성
- 품질 검증 및 테스트 기반 프로젝트 완성도 확보

---

## 🚀 실행 및 데이터 안내

본 저장소는 Masto-Net 프로젝트의 개발 결과와 주요 산출물을 포트폴리오 목적으로 정리한 것입니다.

원본 의료 영상 데이터 및 별도 재배포 권한이 확인되지 않은 학습 자료는 저장소에 포함하지 않습니다.

전체 모델 실행에는 데이터셋, 모델 가중치, Python 학습 환경 및 관련 의존성이 필요합니다.

실제 실행 방법은 공개 가능한 소스코드의 구성과 실행 환경을 확인한 후 문서화할 예정입니다.

---

## 📎 참고 사항

본 프로젝트는 의료 AI 연구 및 교육 목적으로 개발되었습니다.

- AI 예측 결과는 의료 전문가의 진단을 대체하지 않습니다.
- 실제 임상 적용을 위해서는 별도의 외부 검증이 필요합니다.
- Synthetic Pairing 기반 실험 결과의 일반화에는 제한이 있습니다.
- 의료 영상 데이터는 원본 제공자의 이용 조건을 따라야 합니다.


---

**Masto-Net — DINOv2 기반 멀티모달 유방암 진단 보조 시스템**
