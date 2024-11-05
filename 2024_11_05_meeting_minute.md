일시: 2024-11-05

참석자: 정유진, 임형준, 노진환, 김도윤, 김정호

# 💡 병합 관련

Compose Navigation 적용 시 람다 함수를 어떻게 전달?

⇒ Navigation에서 관리하고 전달

# 💡 Composable 관리

- HomeScreen이 존재하기에 MainActivity에서 권한 요청하기 보다는 HomeScreen에서 하는 것이 좋을 것 같음

# 💡 오늘 진행 예정

진환

- coil glide 정리
- intent 카메라 사진 저장하여 폴더에 저장

정호

- 권한 2회 물어보는 것 확인
- string resource

유진

- coil glide 정리
- Room DB
- UI 뼈대

형준

- Room DB 관련 시작

도윤

- 라벨 검색 기능

### 추후 고려 사항

공통 modifer 만들 것인가?

# 💡 진행 상황 점검

진환

- coil glide 정리  ✅
- intent 카메라 사진 저장하여 폴더에 저장 ✅

정호

- 권한 2회 물어보는 것 확인 ✅
- string resource ➡️

유진

- coil glide 정리 ✅
- Room DB ➡️
- UI 뼈대 ➡️

형준

- Room DB 관련 시작 ➡️

도윤

- 라벨 검색 기능 ➡️

feature/ui-composable-home

- UI 뼈대
- compose navigation
- home screen 옮기는 코드 들어간 상태
    - feature/requestPermission-camera 흡수 완료
    - 권한 물어보고 카메라 실행 가능
    - 카메라 촬영

feature/ui-composable-save-photo

(feature/requestPermission-camera 에서 작업한 거 merge 함)

- 성공한 uri 전달 진행중

feature/room-db

- Data, Dao 제작
- Repository 작업 진행 중

feature/ui-composable-album

- UI 뼈대

ui-composable-search-label

- Room 대기중 클릭하면 진환님 화면 넘기는 것 하면 됨

# ❓Database 관련 고민

## Flow를 사용할까?

- Flow 학습 후 필요 부분만 적용해보자.

# 스스로 학습하기

- Flow
- Navigation

# ❓라벨 선택 관련

![image](https://github.com/user-attachments/assets/bc5ba416-eb40-47ad-aab0-873995985b7f)

- 백로그에 라벨 선택 완료 후 추가한다라고 되어 있음
- 혼동을 방지하기 위해 백로그 수정
- 라벨 선택하면 바로 사진 저장 화면에 적용되도록 함

## 멘토님께 질문 드리기

[[GPS, Camera 권한 요청 코드는 어디서 처리 위치  관련 질문](https://www.notion.so/GPS-Camera-54691654e7574838a5271727f311cf0d?pvs=21) ](https://elegant-girl-2f0.notion.site/GPS-Camera-54691654e7574838a5271727f311cf0d?pvs=4)

- GPS 및 Camera 권한은 어디서 처리하는 것이 좋을지 결론이 나지 않았음
- 아직 Compose에 대한 지식이 많지 않기도 했고, 결과가 나지 않아 멘토님께 질문을 남겨 피드백을 요청드렸음

## GPS 및 카메라 권한 요청 처리 방식

[[[GPS 및 Camera 권한 요청 처리 방식](https://www.notion.so/GPS-Camera-13504a26712d809fa6ccd77dcd13a8d7?pvs=21)](https://www.notion.so/GPS-Camera-13504a26712d809fa6ccd77dcd13a8d7?pvs=21) ](https://elegant-girl-2f0.notion.site/GPS-Camera-13504a26712d809fa6ccd77dcd13a8d7?pvs=4)

- 멘토님께서 남겨주신 피드백을 바탕으로 정리하는 시간을 가졌음
- 투표를 거쳤고, 결과적으로는 Composable 내에서 권한 처리하기로 결정