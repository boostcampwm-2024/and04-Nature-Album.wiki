# 💥 lmpl does not exist

## 문제 정의

`java.lang.RuntimeException: Unable to start activity ComponentInfo{com.and04.naturealbum/com.and04.naturealbum.MainActivity}: java.lang.RuntimeException: Cannot find implementation for com.and04.naturealbum.AppDatabase. AppDatabase_Impl does not exist`

![image](https://github.com/user-attachments/assets/8adfa210-5245-4d31-b756-a03a7aad8d07)

- 프로젝트에서 Room 데이터베이스를 사용하려 할 때, `AppDatabase_Impl does not exist`라는 런타임 오류가 발생
- Room이 데이터베이스의 구현체를 생성하지 못했음을 의미

## 문제 해결 방법

- gradle Kapt 혹은 Ksp 설정 확인

## 문제 해결 진행

1. **Kapt 설정 확인:**
    - `build.gradle.kts` 파일에 `kapt` 플러그인을 추가하고, Room 컴파일러에 대한 `kapt` 의존성을 설정
    - 그러나 빌드 시 `Unresolved reference: kapt` 오류가 발생하여 진행을 할 수 없었다.
2. **Ksp로 전환:**
    - `kapt` 대신 `ksp`(Kotlin Symbol Processing)를 사용하기로 결정
    - **`build.gradle.kts` 수정하여 Ksp 관련 추가**
3. 빌드 및 실행
- `ksp`로 전환한 후 프로젝트를 빌드하고 실행한 결과, `AppDatabase_Impl` 클래스가 정상적으로 생성되어 오류가 해결됨

## 결과

- `ksp` 로 `AppDatabase_Impl` 클래스가 정상적으로 생성되어 오류가 해결

**추가 확인 사항:**

- `kapt`를 사용하려 했을 때 발생한 `Unresolved reference: kapt` 오류의 원인은 아직 명확하지 않음
- `kapt` 설정이 올바르게 되었음에도 불구하고 문제가 발생한 것으로 보아, 플러그인 버전 호환성이나 Gradle 설정의 문제일 수 있다고 봄
- 향후 `kapt`를 사용해야 하는 상황이 발생할 경우, 해당 오류의 원인을 추가로 조사하고 해결 방안을 모색해야 하나 현재 프로젝트는 `ksp`로 정상 작동 되므로 이로 진행.

# 💥 Cannot access database on the main thread

## 문제 정의

- Ksp를 통해 impl 문제를 해결하고 나니 아래와 같은 메세지 발생

![image](https://github.com/user-attachments/assets/060c73b6-c379-47ca-bd1e-86f611c3dde8)

- 원인은 MainActivity의 onCreate()에서 Database에 접근했으나, Database 접근은 main thread에서 할 수 없는 것
- “**장기간 UI가 잠길 수 있으므로 기본 스레드의 데이터베이스에 액세스할 수 없습니다.”**

## 문제 해결 방법

- Main Thread가 아닌 IO Thread에서 Database에 접근하도록 변경

## 문제 해결 진행

- `*CoroutineScope*(Dispatchers.IO).*launch`*
- Room DB 테스트를 위해 IO Thread에서 Database에 접근하도록 변경

## 결과

- 지금은 임시적으로 `CoroutineScope` 에서 처리하나, 이후에는 Repository + Viewmodel을 사용하여 ViewmodelScope에서 진행할 예정

# 💥 room-complier kapt **추가 확인 사항**

- Hlit 관련 kapt를 추가할 때 kapt가 제대로 정상 작동됨을 확인하고 다시 room-complier 관련 확인을 진행했다. 그리고 room-complier 자체가 ksp를 kapt 대신 사용하라고 안내가 되고 있음을 확인했다.
- kapt 관련 문제가 아닌 room-complier의 권장 문제였기 때문이었던 것이다.

![image](https://github.com/user-attachments/assets/ac1c8d85-3ea8-4a07-9856-2b9c44065712)