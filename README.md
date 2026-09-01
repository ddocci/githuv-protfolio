# 🛡️ Helmo: AI 기반 실시간 안전모 착용 관리 및 등급 평가 플랫폼

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://github.com/ddocci/github-portfolio/blob/main/images/upload.png"/>
  <img src="https://img.shields.io/badge/FastAPI-0.100+-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-2.0+-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF?style=for-the-badge"/>
  <br/>
  <img src="https://img.shields.io/badge/Node.js-18.x-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Express-4.18-000000?style=for-the-badge&logo=express&logoColor=white"/>
  <img src="https://img.shields.io/badge/React-18.2-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
</p>

## 📝 Project Overview
* **Helmo**(Helmet + Monitoring)는 건설 현장 및 작업 환경에서 작업자의 안전모 착용 여부를 AI로 자동 판별하고 수치화하여 관리하는 **지능형 안전 관리 플랫폼**입니다.
* 기존 CCTV 수동 확인 방식의 비효율성을 개선하기 위해 객체 탐지(Object Detection) 모델 기반의 자동화 솔루션을 제공합니다.
* 현장 분석 데이터를 바탕으로 체계적인 안전 평가 리포트(PDF)를 생성하여 상위 기관 제출 및 행정 자동화를 지원합니다.

---

## 📅 Project Info
* **Period**: 2025.07 ~ 2025.09 [(주)유큐브 AI 인턴십 프로젝트]
* **Role**: **Project Leader (기여도 80%)**
  * **AI**: YOLOv8 파인튜닝, 1만 장 데이터셋 구축, 미착용 오탐 이슈 해결
  * **Backend**: Node.js - FastAPI 3-Tier 아키텍처 설계, DB Lock Retry 알고리즘 구현
  * **Frontend**: React 대시보드 상태 최적화, PDF 보고서 자동화 컴포넌트 개발

---

## 🏗️ System Architecture
확장성과 유지보수성을 고려한 **3-Tier MSA 형태의 계층 구조**를 채택했습니다.

```text
[ Frontend (React) ] ──(REST API/JWT)──> [ Backend API (Node.js/Express) ]
                                                   │
                                            (HTTP / Multer)
                                                   ▼
                                         [ AI Server (FastAPI) ] ──> [ YOLOv8 Model ]
                                                   │
                                                   ▼
                                          [ Database (MySQL) ]



## 🛠 기술 스택 (Tech Stack)
* **AI**: Python (3.11), FastAPI (0.100+), YOLOv8, PyTorch (2.0+), OpenCV (4.8)
* **Backend**: Node.js (18.x/20.x), Express (4.18), JWT (9.0), Axios (1.5), Multer (1.4)
* **Frontend**: React (18.2), Context API, Chart.js (4.4), html2pdf.js (0.10)
* **Database**: MySQL (8.0)
* **Tools**: GitHub, VS Code, Google Colab

---

## 🏗️ 시스템 아키텍처 (Architecture)
확장성과 유지보수성을 고려한 **3-Tier 계층 구조**를 채택했습니다.

* **Frontend**: 사용자 UI 및 분석 결과 시각화, 권한(Admin/Worker) 기반 페이지 접근 제어 구현
* **Backend API (Node.js)**: 메인 비즈니스 로직 처리, JWT 기반 사용자 인증 및 보안, AI 서버와의 통신 중개
* **AI Server (FastAPI)**: YOLOv8 모델을 통한 실시간 이미지 분석 및 객체 탐지 전담

---

## 🚀 주요 서비스 기능 시연

### 1. 보안 및 권한 관리 (Authentication)
![로그인 화면](./images/login.png)
* **JWT 기반 인증**: 세션 방식 대비 서버 부하를 줄이고 보안성을 높인 JWT 토큰 방식을 채택했습니다.
* **권한별 접근 제어 (RBAC)**: '근로자'와 '관리자' 타입을 구분하여 각 권한에 맞는 대시보드 접근 권한을 부여합니다.
* **보안 파이프라인**: 모든 API 요청 시 토큰 인가(Authorization) 과정을 거쳐 현장 통계 데이터의 무단 접근을 방지합니다.

### 2. 실시간 안전 지표 대시보드
![메인 화면](./images/main.png)
* **종합 지표 시각화**: Chart.js를 활용하여 일/주/월 단위의 안전모 착용 통계를 시각적 대시보드로 제공합니다.
* **캘린더 이력 관리**: 날짜별 분석 현황을 직관적으로 확인하고 실시간 업로드 상태를 파악할 수 있습니다.
* **객관적 안전 등급 산출**: 평균 착용률 데이터를 바탕으로 **안전 등급(A~F)**을 자동 계산하여 관리 효율을 높였습니다.
* **성능 최적화**: 프론트엔드 로직 개선을 통해 불필요한 서버 요청을 제거하여 **전체 성능을 67% 향상**시켰습니다.

### 3. 랜덤 캡처 기반 이미지 관리
![업로드 화면](/images/upload.png)
* **지속성 확보 시스템**: 시간대별 랜덤 추출 이미지를 활용하여 작업자의 지속적인 안전 수칙 준수를 유도합니다.
* **타임라인 UI**: 07:00~17:00까지의 데이터를 그리드 형태로 배치하여 현장 상황을 한눈에 파악합니다.
* **백그라운드 AI 분석**: 다수의 이미지를 FastAPI 서버로 전송하여 YOLOv8 기반의 실시간 객체 탐지를 수행합니다.

### 4. 정밀 분석 및 데이터 무결성
![결과 화면](./images/result.png)
* **실시간 착용률 산출**: 탐지 인원 대비 착용 인원을 대조하여 즉각적인 수치를 반환합니다.
* **바운딩 박스 시각화**: Helmet(안전모)과 No-helmet(미착용)을 다른 색상의 박스로 표시하여 분석 신뢰성을 확보합니다.
* **DB 동시성 해결**: 대량의 분석 데이터 유입 시 발생하는 이슈를 **Lock Retry 로직**으로 해결하여 데이터 무결성을 보장합니다.

---

## 📄 행정 자동화: 월간 안전 보고서 생성 (PDF Export)

### 1. 관리자 피드백 입력 및 데이터 검토
![보고서 입력 화면](./images/pdf.png)
* 월간 안전모 착용 추이 그래프를 확인하며 관리자가 특이사항 및 개선 제안을 직접 입력합니다.

### 2. 월간 요약 및 최종 안전 등급 산출
![보고서 메인 페이지](./images/pdf2.png)
* 평균 착용률과 탐지 인원을 합산하여 객관적인 최종 안전 등급(A~F)을 자동 부여합니다.

### 3. 데이터 투명성을 위한 일별 세부 통계
![일별 통계 테이블](./images/pdf3.png)
* 한 달간의 분석 결과를 날짜별 리스트로 정리하여 데이터의 신뢰성을 확보합니다.

### 4. 종합 의견 및 개선 가이드라인
![보고서 하단 의견](./images/pdf4.png)
* 현장 개선 사항과 총평을 기록하여 실질적인 안전 관리 프로세스를 완성합니다.

## 🧠 AI 개발 과정 (AI Development Process)

**Ultralytics의 YOLOv8** 모델을 기반으로, 실제 건설 현장의 복잡한 환경에서도 높은 신뢰도를 유지할 수 있도록 다음과 같은 4단계 파인튜닝 과정을 수행했습니다.

### 1단계: 데이터 수집 및 라벨링 (Data Collection)
![데이터 수집](./images/Labeling.png)

* **데이터 소스**: AIHub 및 Roboflow 플랫폼을 활용하여 실제 현장 상황이 반영된 **약 10,000장**의 이미지를 확보했습니다.
* **라벨링 작업**: 안전모 착용 여부를 **이진 분류(Binary Classification)**로 정의하고, 일관된 기준에 따라 1만 장의 데이터를 **수동 라벨링(Manual Labeling)**하여 학습 데이터의 품질을 극대화했습니다.

### 2단계: 데이터셋 구성 (Dataset Split)
모델의 객관적인 성능 검증을 위해 수집된 데이터를 엄격한 비율로 분할하여 관리했습니다.
* **학습용 (70%)**: 모델 훈련 및 가중치 업데이트에 사용
* **검증용 (20%)**: 하이퍼파라미터 튜닝 및 최적 모델 선택의 기준으로 활용
* **테스트용 (10%)**: 학습에 사용되지 않은 미보유 데이터를 통해 최종 성능 평가

### 3단계: 모델 선정 및 파인튜닝 (Model Fine-tuning)
* **기본 모델**: 실시간 객체 탐지에 최적화된 **YOLOv8** 엔진을 채택하고, **전이 학습(Transfer Learning)** 기법을 적용하여 초기 학습 속도와 정확도를 높였습니다.
* **하이퍼파라미터 최적화**: 최적의 성능 달성을 위해 **학습률(Learning Rate)**과 **학습 반복 횟수(Epochs)** 등을 세밀하게 조정하며 파라미터 튜닝을 진행했습니다.

### 4단계: 성능 평가 및 오탐지 해결 (Evaluation & Improvement)
* **초기 모델의 한계**: 라벨링 작업 전의 초기 모델은 정밀도 68%, mAP 62% 수준에 머물렀으며, 특히 **'대머리' 객체를 안전모로 오탐지**하는 치명적인 결함이 있었습니다.
* **최종 모델의 성과**: 1만 장의 전수 데이터 학습 후, 모든 지표에서 혁신적인 향상을 기록했습니다.
    * **정밀도(Precision)**: **92%** (+24% 향상)
    * **재현율(Recall)**: **90%** (+30% 향상)
    * **mAP**: **91%** (+29% 향상)
![대머리 해결](./images/predict.png)
* **문제 해결**: 추가 학습을 통해 초기 결함이었던 대머리 오탐지 문제를 완벽히 극복하고, 현장 실무에 즉시 적용 가능한 수준의 신뢰도를 확보했습니다.
