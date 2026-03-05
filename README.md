# 프로젝트 소개1(Helmo)
- Helmo는 halmat+monitoring의 합성어로 건설 현장 및 작업 환경에서 작업자의 안전모 착용 여부를 AI로 자동 판별하고 점수화하여 관리하는 안전 관리 시스템이다.
- 기존의 안전 관리 방식은 관리자가 직접 확인하거나 CCTV를 수동으로 확인해야 하는 비효율적인 방식이 많다.
- Helmo는 이러한 문제를 해결하기 위해 AI 기반 객체 탐지 모델을 활용하여 안전모 착용 여부를 자동으로 판별하고, 이를 점수화하여 체계적인 안전 평가를 문서화하여 상위기관에 제공하는 웹 서비스이다.

# 프로젝트 상세 개요
- period : 2025-07 ~ 2025-09
- Role : AI 모델 설계 및 학습, Full-Stack 시스템 아키텍처 구현

# 기술 스택(Tech Stack)
- AI: Python (ver. 3.11), FastAPI (ver. 0.100+), YOLOv8 (Ultralytics), PyTorch (ver. 2.0+), OpenCV (ver. 4.8)
- Backend: Node.js (ver. 18.x / 20.x LTS), Express (ver. 4.18), JWT (jsonwebtoken ver. 9.0), Axios (ver. 1.5), Multer (ver. 1.4)
- Frontend: React (ver. 18.2), Context API (Built-in), Chart.js (ver. 4.4), html2pdf.js (ver. 0.10)
- Database: MySQL (ver. 8.0)
- Tools: GitHub, VS Code, Google Colab

# 시스템 아키텍쳐(Architecture)
- 확장성과 유지보수성을 고려한 3-Tier 계층 구조를 채택.
- Frontend: 사용자 UI 및 분석 결과 시각화, 권한(Admin/Worker) 기반 페이지 접근 제어
- Backend API (Node.js): 메인 비즈니스 로직 처리, JWT 기반 사용자 인증 및 보안, AI 서버와의 통신 중개자 역할
- AI Server (FastAPI): YOLOv8 모델을 통한 이미지 분석 및 객체 탐지 전담 서버

# 주요 라이브러리 버전
- [requirements.txt](requirements.txt) 파일 참조
