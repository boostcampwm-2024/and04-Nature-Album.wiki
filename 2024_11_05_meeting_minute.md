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