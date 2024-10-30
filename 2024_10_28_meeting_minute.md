# 2024-10-28 회의록

**일시**: 2024-10-28  
**참석자**: 정유진, 임형준, 노진환, 김도윤, 김정호

---

## 논의한 주요 주제

### ZEP 및 Zoom 활용
- **ZEP 생성**: 도윤님이 ZEP 생성 예정.
- **활용 방안**:
  - 데일리 스크럼, 그룹 회고 등 녹화가 필요한 경우는 Zoom을 이용.
  - 그 외 시간에는 ZEP 사용.

### NCP 계정 생성 및 관리자 설정
- **계정 생성**: And04 팀명으로 ID를 생성하고, 아래 ID/PW를 공유함.

### 오프라인 미팅 (서울)
- **일정**: 11/7 (목요일) 오후 서울역 근처에서 미팅 예정.
- **준비 사항**:
  - 저녁 메뉴와 작업 장소 조사 필요.

### 프로젝트 아이디어
- 새로운 아이디어가 추가되면 아이디어 페이지에 기록.
- 아이디어 선정 후 필요 기술 조사 예정.

### Repo 명칭 후보
- 후보:
  - 생물 도감
  - Nature Album
  - Discovery Map

---

### 첫날 작업
1. 저장소 생성
2. 그라운드룰 정하기
3. 협업 방식 + 브랜치 전략 정하기
4. README 기본 내용 작성
5. 아이디어 회의

=> Home에 작성된 wiki 확인
---

## 협업 전략

### 브랜치 구조
- **PR 구조**: feature ⇒ dev ⇒ main
  - main: default 브랜치
  - dev: main으로 PR하여 최종 머지
  - feature 브랜치: 작업 후 dev로 PR하여 데일리 스크럼에서 검토 후 머지

### feature 네이밍
- 네이밍 예시: `feature/ui-design`
- **string 관리**:
  - 각 화면에 따라 구분하여 작성, 스네이크 케이스로 네이밍.
  - UI 요소에 대한 설명 포함.

### XML id 규칙
- 참고 링크: [Android XML ID 규칙](https://github.com/PRNDcompany/android-style-guide/blob/main/Resource.md)

### 그라운드룰
- **GIT** 관리
- **코어타임 준수**
- **50:10 규칙**
- **세미나 참석**
- **상호 존중과 배려**
- **질문하기**: 자유롭게 질문할 수 있는 분위기 조성

---

## AI 기능 논의 (추후 적용 예정)

- **이미지 검색 API**: 네이버 개발자 센터의 이미지 검색 API 검토.
  - 예시 범주: 고양이, 개, 새, 사람 등.
  - 특정 새(예: 해오라기)를 인식하려면 추가 학습이 필요할 것으로 판단.
- 참고 링크:
  - [Google ML Kit](https://developers.google.com/ml-kit?hl=ko)
  - [TensorFlow Lite Object Detection](https://www.tensorflow.org/lite/android/tutorials/object_detection?hl=ko)

---

## 백로그 및 기능 정의

### 백로그 작성
1. Feature List 및 프로덕트 백로그 작성
   - 요구사항을 기반으로 기능을 정의하고 세분화.
   - GitHub Issues, Projects 혹은 Google Sheets 사용하여 백로그 관리.

### 주요 기능
- **도감 등록**: 카메라로 사진을 찍고, 라벨링 및 설명 추가 후 저장.
- **지도 표시**: GPS 위치 저장 및 네이버 지도 API 사용하여 지도 상에 위치 표시.
- **친구 추가**: 친구의 생태 지도와 도감을 함께 볼 수 있는 기능.

---

## 기타 논의 사항

### Firebase 및 로그인 전략
1. **1차 목표**: Local Database (비회원 기능)
2. **2차 목표**: Firebase 로그인 연동, Local DB를 Firebase로 이전
   - 장점: 기기 변경 시 데이터 보존 및 보안 강화.

### 도감 및 지도 기능
- **도감**: 사진과 라벨링 정보를 등록하여 도감에서 확인 가능.
- **지도 표시**: 사진 찍을 때 GPS 위치를 저장하고, 특정 위치에 대표 생물 정보를 표시.

--- 
# 💡 10/29 해야할 것

- 네이버 지도 api 정독 후 아이디어 회의
- 사용 기술 정리하기
- 앱 이름 천천히 빠르게 생각해오기
- 피그마 경진 대회
- 최종적으로 기획 다듬기
- 장소 섭외 및 저녁 식사 메뉴 선정
    - 못먹는 음식 : 회, 오이냉국,
- https://material-foundation.github.io/material-theme-builder/ 여기서 색 정하기
