일시: 2024-11-06

참석자: 정유진, 임형준, 노진환, 김도윤, 김정호

# 💡 현재 진행 상황 보고

K012_김정호 & K020_노진환

PR 관련

- Activity 권한 설정 ⇒ HomeScreen으로 이전
- 사진 찍으면 save photo로 이동 Navigation 추가
- save photo 화면 추가
- 권한 flow 그림 수정

K005_김도윤

- Hilt 추가 완료
- Room branch에 merge하는 작업이 필요한 상태

K043_임형준 & K046_정유진

- Room DB 설계 및 구현

# 💡 오전 진행할 것

1. 리뷰 적용된 PR 코드 리뷰 및 적용
2. [Merge] dev ⬅️ feature/ui-composable-home
3. Room DB 관련 수정 사항 공유 및 Hilt 등 정리
4. 고민 사항 공유
5. 내일 오프라인 일정 확인

# 1️⃣ 리뷰 적용된 PR 코드 리뷰 및 적용

# 💡 코드 리뷰 진행

### **[PR] 카메라 권한 허용 후 카메라 시작 #69**

dev ⬅️ feature/ui-composable-home

## 추가 개발 컨벤션

### ✅ commit 전 체크할 항목

- 고차함수 it 대신 변수명 지정해주기 (타입은 X)
- button 등의 아직 개발 전인 onClick에 TODO로 주석 써주기

```kotlin
Button(
            onClick = {/*TODO*/},
```

- 파라미터 명시하기!

```kotlin
  RadioButton(
      selected = selected,
      {}, // <- onClick = { .. } 으로 수정하기!
      modifier = modifier
          .size(24.dp)
  )
```

- enabledEgeToEdge 제거하기 (scaffold가 역할 대신)
- commit 전 import 정리하기
- commit 전 자동 정렬하기
- 파일 끝 Enter 추가하기
    - 아래와 같이 표시되면 안됨
        
        ![image](https://github.com/user-attachments/assets/12b28b6c-0095-43dd-89ef-1c0b52e613b2)
        
- 패키지 수정은?? → [Refactor]

### ✅ 접근성 관련

- description 추가하기
- role 추가하기

### 접근성 관련 참고하면 좋을 링크

https://nuli.navercorp.com/community/article/1133175

## 추가 생각해볼 것

- Log.d 어떻게 처리하면 좋을까?
- PR 옵션 설정

![image](https://github.com/user-attachments/assets/2912a0b0-3258-47c9-961d-2c01770d7821)


# 2️⃣ [Merge] dev ⬅️ feature/ui-composable-home

- 완료

# 3️⃣ Room DB 관련 수정 사항 공유 및 Hilt 등 정리

- roomDB FK 추가
- Hilt 추가 된 것 dev에 적용 예정
- 형준, 유진, 도윤 PR 준비하고 올리기

# 4️⃣ 고민 사항 공유

## ❓ 취소 버튼 누르면 어디로 가나요?

- UI 요구사항 참고: [취소] 버튼을 클릭 시 카메라 화면으로 돌아가 재촬영할 수 있다.
    
    → 카메라 촬영 intent 관리위치를 Home이 아니라 다른곳에서 관리해야할지도??
    
- 수면부족
    - 컨디션 관리 중요합니다!

## ❓ 사용자가 권한 허용했을 때 권한 허용했으나 GPS가 꺼져 있는 경우

1. 안내하고 다이얼로그 버튼 누르면 GPS 키게 하기 
2. 안내 없이 우리가 강제로 켜버리기 
    - 처음에 앱 안내 할 때 안내해주면 좋을 것 같습니다.
    - https://maily.so/tipster/posts/mvpzl2pnrk9
    - ⇒ 추후 안내해주는 것을 앱 시작에 넣는 방향으로 진행하고 일단 보류

### 결론

- ~~안내는 추후 추가하고, 우선 기능 개발을 하기 위해 현재는 권한 허용되어 있으면 자동으로 켜지도록 해두기~~
- 공식문서에서 위치를 변경할 때 사용자한테 메세지를 띄우라고 한다. 그러므로 사용자에게 안내하는 방향으로 결정하였다.
    - 출처 : https://developer.android.com/develop/sensors-and-location/location/change-location-settings?hl=ko

# 5️⃣ 내일 오프라인 일정 확인

일시: 2024-11-07, 11시

장소: 용산 청년지음

(유진) - 먼저 도착해서 자리잡아두기

(진환, 도윤, 정호) - 일찍 도착해서 근처 카페?

(형준) - 캐리어만 던져두고 열심히 갈 예정