일시: 2024-11-18

참석자: 정유진, 임형준, 노진환, 김도윤, 김정호

# 💡 현재 진행 상황 보고

K005_김도윤

- https://github.com/boostcampwm-2024/and04-Nature-Album/pull/126
    - Room에도 저장하여 UI에 그리기
    - 파이어베이스에는 백그라운드에 저장
- 수정도 일부 함

K012_김정호

- 🪖 국방의 의무 🪖
- https://github.com/boostcampwm-2024/and04-Nature-Album/pull/128

K020_노진환

- 🥶 얼죽아
- 앱 테스트 진행
    - 도감 → home → 카메라를 시도했으나 도감으로 가버리는 오류 발견
    - 사진 저장 화면에서 사진 크기에 따라 라운딩 적용 안되는 오류

<img src="https://github.com/user-attachments/assets/ac5d42f9-9e10-4e71-a275-1e6585d05144" width="20%">


K043_임형준

- 살짝 감기기운이 있는 것 같기도 하지만 아직은 양호한 상태
- 토요일 : UI 수정
    - https://github.com/boostcampwm-2024/and04-Nature-Album/pull/125
- 일요일 : Preview 문제 해결. 하지만 한 번 더 일부 수정 필요!
    - https://github.com/boostcampwm-2024/and04-Nature-Album/pull/127

K046_정유진

- 안드로이드 스튜디오 에러 해결
- **[Fix] SavePhotoScreen 애니메이션 무한 로딩 문제 해결 위임 받음**

# 💡 이번 주 목표

### 지도 기능 및 친구 기능 완성

- recomposition, compose 이해
- 지도 기능 완성
    - 바텀싯
    - 클러스터링
- 이미지 압축
- 파이어베이스 동기화
- 친구 추가 + 친구 지도 확인하기
- 앨범 동작 디테일
    - 날짜만 표시
    - 위도/경도 대신 주소로 변환
        - **Location**과 **GeoCoder**
    - 사진 설명은 상세 보기
    - 사진 클릭 시 사진만 볼지 어떻게 할 지 (추후 논의)
    
- 추후 논의: AI 등의 추가 기능

### 친구 추가 페이지 Screen 필요

- USER 검색 (email)
- 친구 목록
- 친구 추가
- 친구 관리(삭제)
- 팔로우 형식인지 승인 형식인지

# 💡 오늘 진행 예정

- 회의 진행
    - 친구: 팔로우 형식인지 승인 형식인지
    - DB 구조
    - 동기화 정책

- 유진, 형준 : Compose, Recomposition 이해하여 우리 앱 최적화시키기
- 진환 : 앨범 디테일, 클러스터링
- 도윤 :  이미지 압축 문서화 위주로 구현 & 학습 및 **밀린 문서화 진행**
    - [K046_3주차 성장 일지 - 결과 및 회고](https://www.notion.so/9af43a4dd98d47e89eb7204abf3092ef?pvs=21) ⇒ ⭐ 용수님네에서 참고할 것 (wiki보기) : 이미지 리사이징, 포맷, 압축 관련 문서 있을 것임