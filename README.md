# Smart Korean Menu Analyzer for Foreigners

## 프로젝트 소개

Smart Korean Menu Analyzer는 한국 음식점 메뉴를 잘 이해하지 못하는 외국인과 관광객들을 위한 **Computer Vision 기반 애플리케이션**입니다.

사용자가 메뉴 사진을 업로드하면 **OCR (Optical Character Recognition)** 을 이용하여 한국어 메뉴 텍스트를 인식하고, 음식 이름을 영어 번역, 재료 정보, 매운맛 단계(spicy level), 알레르기 유발 성분(allergy warning), 그리고 pork 포함 여부 등을 분석하여 제공합니다.

본 프로젝트의 목표는 외국인들이 한국 음식 정보를 더 쉽고 안전하게 이해할 수 있도록 돕는 것입니다.

---

## 주요 기능

- 메뉴 이미지에서 한국어 텍스트 인식
- OpenCV 기반 Image Preprocessing
- OCR 기반 음식 이름 추출
- 음식 이름 영어 번역
- 음식 재료 및 설명 제공
- pork 포함 여부 분석
- allergy warning 제공
- spicy level 분석

---

## 시스템 동작 과정

1. 사용자가 메뉴 이미지를 업로드
2. OpenCV를 이용하여 이미지 전처리(Image Preprocessing) 수행
3. OCR을 이용해 메뉴 텍스트 추출
4. 음식 정보 분석
5. 번역 및 경고 정보를 화면에 출력

---

## 개발 환경 및 사용 기술

- Python
- OpenCV
- pytesseract
- Streamlit
- NumPy

---

## 기대 결과

본 애플리케이션은 외국인 사용자가 한국 음식 메뉴를 보다 편리하게 이해하고, 음식 선택 시 알레르기나 pork 등의 위험 요소를 쉽게 확인할 수 있도록 돕는 것을 목표로 합니다.

또한 수업에서 학습한 Computer Vision 및 Image Processing 기술을 실제 문제 해결에 적용하는 프로젝트가 되는 것을 목표로 합니다.

---

## 향후 개선 방향

- 다양한 언어 지원(Multi-language Support)
- 실시간 카메라 인식 기능
- 음식 추천 시스템
- vegetarian / halal 음식 표시 기능
- 어려운 메뉴 이미지에 대한 OCR 성능 향상
