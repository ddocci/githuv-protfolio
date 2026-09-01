# 🛡️ Helmo: AI 기반 실시간 안전모 착용 관리 및 등급 평가 플랫폼

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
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
