일시: 2024-11-04

참석자: 정유진, 임형준, 노진환, 김도윤, 김정호

# 💡 프로젝트 생성

## 패키지명

com.팀명.프로젝트명

⇒ com.and04.naturealbum

## minSdk 24

- 사용자 점유율: 98% 이상
- 프로젝트 생성 시 기본 값

https://developer.android.com/about/versions/15/behavior-changes-all?hl=ko

gitignore 도움 사이트

https://www.toptal.com/developers/gitignore/

# 💡 안드로이드 빌드 관련

## 💥 아래의 실행 부분에 빨간 X 떴을 때

![image](https://github.com/user-attachments/assets/89a16219-5227-4f53-9722-83806ebd1c04)

https://relz.tistory.com/42

## ❓ 코틀린 버전? composeBom 버전?

- composeBom 최신버전 → 2024.10.01, 현재는 2024.04.01
- 코틀린 버전은 어떻게? 1.9.0? 2.0.20?
    - 경고가 뜨기 때문에 살펴봐야 한다.
    
    ![image](https://github.com/user-attachments/assets/9162e93d-6246-470f-bfee-ff677dbc7537)
    

https://developer.android.com/develop/ui/compose/compiler?hl=ko

### ❓ core ktx 버전?

https://developer.android.com/jetpack/androidx/releases/core?hl=ko

### 결론

- agp를 최신 버전으로 다운 받자 ⇒ 레이디버그  8.7.2

# 💡 구현 관련

- 기능을 구현하면서 UI를 동시에 구현하자

### UI 제작 용도의 branch명 후보

- **feature/ui-composable-album**
- **feature/ui-composable-camera**
- **feature/ui-composable-save-photo**
- **featrue/ui-composable-label**
- **feature/ui-composable-photo-detail**
- f**eature/ui-composable-home**
- feature/ui-composable-maps
- feature/ui-composable-login
- feature/ui-composable-splash

## feature/자율적-이름

- feature/save-photo : 사진을 받아와(uri? 비트맵??) 도감 저장화면 구현
- feature/room-db
- feature/show-album
- feature/

## ROOM 관련

![image](https://github.com/user-attachments/assets/3a6897d4-5ab4-4b68-a9bd-0d5118dfd760)

### Compose Viewmodel

- codelab : https://developer.android.com/codelabs/basic-android-kotlin-compose-viewmodel-and-state?hl=ko#0
- https://developer.android.com/develop/ui/compose/libraries?hl=ko#viewmodel

# 💡 우리의 협업 테스트

- UI 만들면서 작은 기능들 만들기

## 알잘딱깔센