# Background Task

![image](https://github.com/user-attachments/assets/fdf82a95-624f-4ce7-a05f-042b21abb662)

백그라운드 작업을 선택할 때 위와 같이 조건에 따라 API를 선택할 수 있다.

# WorkManager

![image](https://github.com/user-attachments/assets/c3720d72-2687-47c3-aa8a-07baf5f9ab49)

## 특징

### 1. 제약 조건

- Wifi 상태에서 작업 실행
- 배터리 충전 중일 경우 실행
- 기기가 유휴 상태일 경우
- …

다양한 조건을 설정하여 조건에 맞는 경우 작업을 실행할 수 있다.

### 2. 작업 예약 관리

- 일회성 또는 반복적으로 실행할 작업을 예약할 수 있다.
- 작업 그룹을 함께 모니터링하거나 취소할 수 있다.
- 예약된 작업은 내부적으로 관리되는 SQLite 데이터베이스에 저장되며 WorkManager에서 기기를 재부팅해도 작업이 유지되고 다시 예약되도록 보장
- 절전 기능을 사용하고 권장사항(Doze Mode)을 준수
    - 배터리 소모를 우려하지 않아도 됨

### 3. 신속 처리 작업

- 백그라운드에서 즉시 실행할 작업을 예약할 수 있다.

### 4. 재시도 정책

- 작업이 실패해도 다시 실행할 수 있다. `Result.retry()`

### 5. 작업 체이닝

- 순차적으로 실행되어야 할 작업과 동시에 실행될 작업을 설정할 수 있다.

---

### 주요 클래스

 

- **Worker**
    - 백그라운드에서 실행하고자 하는 실제 작업의 코드를 작성하는 클래스
    - Worker 클래스를 상속 받고 `doWork()` 메서드를 오버라이드하여 사용
- **WorkRequest**
    - 작업 실행 요청에 관한 클래스
    - WorkRequest를 만드는 과정에서 Worker를 전달
    - WorkRequest를 만들 때 Worker를 실행할 시점에 적용되는 **`Constraints`**등을 지정할 수도 있다.
        - **`Constraints`**는 여러가지 조건을 지정할 수 있는 객체 (ex: WIFI 연결 시에만 작업 실행, 배터리 충전 중일 경우 작업 실행 등등)
- **WorkManager**
    - 실제로 WorkRequest를 예약하고 실행
    - 지정된 제약 조건을 준수하면서 시스템 리소스에 부하를 분산하는 방식으로 WorkRequest를 예약

---

## 사용 방법

### 1. 초기 세팅

**app/build.gradle**

```kotlin
dependencies {
    // WorkManager dependency
    implementation "androidx.work:work-runtime-ktx:2.10.0"
    
    // Hilt with WorkManager
    implementation("androidx.hilt:hilt-work:1.7.5")
    kapt("androidx.hilt:hilt-compiler:1.2.0")
}
```

### 2. Worker Class 생성

```kotlin
class WorkerClass(
	appContext: Context,
  workerParams: WorkerParameters
): Worker(appContext, workerParams) {

	override fun doWork(): Result {
			// TODO TASK
	}
}
```

### 2-2. WorkManager Hilt로 주입 받기

WorkManager에서도 Repository 등 여러가지 객체를 사용해야 하는 경우가 생긴다.

Hilt는 WorkManager 또한 지원해주기 때문에 Hilt를 통해 주입 받을 수 있다.

**Setting**

1. Manifest 추가
    
    ```kotlin
    <application
    	...
    >
    	...
    	<provider
    	    android:name="androidx.startup.InitializationProvider"
    	    android:authorities="${applicationId}.androidx-startup"
    	    tools:node="remove">
    	</provider>
    	...
    </application>
    ```
    

1. Application
    
    ```kotlin
    @HiltAndroidApp
    class MyApplication: Application(), Configuration.Provider {
    		@Inject
        lateinit var workerFactory: HiltWorkerFactory
    
        override val workManagerConfiguration: Configuration
            get() = Configuration.Builder()
                .setWorkerFactory(workerFactory)
                .build()
    }
    ```
    
    WorkerManager가 Hilt를 사용하기 위해서는 HiltWorkerFactory가 필요하다.
    
    WorkManager가 HiltWorkerFactory를 통해 Worker를 생성해주기 때문에 위와 같이 HiltWorkerFactory를 주입해주는 작업이 필요하다.
    

1. Worker
    
    ```kotlin
    @HiltWorker
    class WorkerClass @AssistedInject constructor(
    	@Assisted appContext: Context,
      @Assisted workerParams: WorkerParameters,
      private val repository: Repository
    ): Worker(appContext, workerParams) {
    
    	override fun doWork(): Result {
    			// TODO TASK
    	}
    }
    ```
    
    **`@HiltWorker` 를 통해  `androidx.work.ListenableWorker` 를 주입 받는다.**
    
    ListenableWorker는 WorkManager에서 비동기로 작업을 수행할 수 있는 클래스이다.
    
    - **`@AssistedInject` :** 런타임 데이터를 포함한 객체를 factory 패턴으로 생성할 수 있다.
        - 기존 `@Inject` 는 미리 명시 된 모듈에서만 의존성을 주입 받을 수 있다면 `@AssistedInject` 는 런타임 도중에 주입이 가능하다.
        - 위의 Application에서 런타임 도중 초기화 시켜준 HiltWorkerFactory를 `@AssistedInject` 로 주입 시켜주는 것으로 보인다.
    - `@Assisted` : 해당 어노테이션이 달린 생성자들은 `@AssistedInject` 로 주입 받은 HiltWorkerFactory를 통해 데이터를 주입 받는다.
        - 해당 어노테이션이 달리지 않은 생성자는 기존과 같이 모듈에서 주입 받는다.

### 3. WorkRequest

1. 일회성 작업 - `OneTimeWorkRequest` , `OneTimeWorkRequestBuilder`
2. 주기적인 작업 - `PeriodicWorkRequestBuilder`

```kotlin
val val constraints = Constraints.Builder()
                .setRequiredNetworkType(NetworkType.UNMETERED) //Wifi 연결 시 실행
                .setRequiresCharging(true) // 충전 중
                .setRequiresBatteryNotLow() // 배터리 충분
                .setRequiresDeviceIdle() // 유휴 상태
                .setRequiresStorageNotLow() // 저장 공간
                .build()

val request = OneTimeWorkRequestBuilder<SyncWorker>()
				.setInitialDelay() //작업 지연
				.setConstraints(constraints)
				.build()
```

이외에도 다양한 작업과 기능들이 존재한다.

자세한 내용은 공식문서에서 확인이 가능하다.

---

## 특정 시간은 어떻게?

WorkManager를 사용하다보니 특정 시간에 작업을 수행하는 기능이 없었다.

그렇다면 AlarmManager를 사용해야 하는가? 

동기화는 네트워크와 연결하여 이미지를 포함한 데이터들을 주고 받게 되는데 이를 AlarmManager에서 작업을 하게 되면 배터리 소모가 클 수 있다. (이에 대한 자세한 내용은 추가적인 학습 필요)

다행이 WorkManager에는 지연이라는 기능이 있었다. 등록한 시점부터 지연 시간을 지정하여 해당 시간 이후에 작업이 실행되게 할 수 있었고, 이를 통해 문제를 해결할 수 있었다.

현재 시간과 트리거 시간 사이의 남은 시간을 구한 후 이를 WokrManager 지연 시간으로 등록하면 특정 시간에 작업을 수행할 수 있게 된다.

```kotlin
val duration = getDurationTime()
val workRequest = OneTimeWorkRequestBuilder<SynchronizationWorker>()
								// 현재 시간부터 정각까지 지연 후 실행
                .setInitialDelay(duration.seconds, TimeUnit.SECONDS)
                .setConstraints(constraints)
                .build()

private fun getDurationTime(): Duration {
    val triggerHour = HOUR
    val triggerMinute = MINUTE

    val newSyncTime = LocalTime.of(triggerHour, triggerMinute)
    val now: LocalDateTime = LocalDateTime.now().truncatedTo(ChronoUnit.MINUTES)
    val nowTime: LocalTime = now.toLocalTime()

    val plusDay = if (nowTime == newSyncTime || nowTime.isAfter(newSyncTime)) 1 else 0

    val nextTriggerTime = now.plusDays(plusDay.toLong())
        .withHour(newSyncTime.hour)
        .withMinute(newSyncTime.minute)

    return Duration.between(LocalDateTime.now(), nextTriggerTime) //다음 정각까지 남은 시간
}
```

---

## 사소한 트러블 슈팅

[앱 종료 상황에서 테스트 시 발생한 문제](https://github.com/boostcampwm-2024/and04-Nature-Album/wiki/%EC%95%B1_%EC%A2%85%EB%A3%8C_%EC%83%81%ED%99%A9%EC%97%90%EC%84%9C_WorkManager_%ED%85%8C%EC%8A%A4%ED%8A%B8%ED%95%98%EB%8A%94%EB%8D%B0_%EB%8F%99%EC%9E%91%EC%9D%84_%ED%95%98%EC%A7%80_%EC%95%8A%EB%8A%94%EB%8B%A4!)

---

## 동기화 방법

![image](https://github.com/user-attachments/assets/258e8d1e-fad3-41d7-bcbb-e41bcb757005)


### 공통 작업

- 서버에서 라벨과 사진 정보 모두 가져오기
- 로컬에서 라벨과 사진 정보를 조인하여 모두 가져오기
- 두 개의 데이터를 Filter로 비교하여 필요한 데이터들을 추출
- 비동기적으로 서버와 로컬에 각 데이터 저장

### 서버에서 로컬 저장 방법

1. 라벨 먼저 로컬에 저장, 저장하면서 반환 된 id 값을 Map에 저장 
(key - label name, value - label id to fileName)
2. 사진 정보 로컬에 저장
3. 사진 정보의 fileName이 Map에 있다면 대표이미지로, 사진 저장 후 반환 된 id 값과 label id값을 Album Table에 저장

### 현재 문제점

- 서버와 로컬의 데이터를 모두 가져와 Filter로 비교하기 때문에 O(n^2)의 시간 복잡도가 소요 됨
- 지금은 문제가 없지만 도감이 많아지면 걸리는 시간 소요가 기하급수적으로 늘어남

### 아이디어

- 현재 탐색을 any()/none()이 아닌 이진탐색으로 진행
    - 이진 탐색으로 진행 시 시간복잡도는 O(NlogN)
- Room DB에 서버 저장 유무에 대한 속성 추가
    - 현재 전부 불러와 비교하는 방식이 아닌 서버에 저장이 안된 데이터만 불러 올 수 있음

---

## 참고 자료
안드로이드 공식 문서   
[백그라운드 작업 개요](https://developer.android.com/develop/background-work/background-tasks?hl=ko)   
[WarkManager 시작하기](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started?hl=ko&_gl=1*1wanrcz*_up*MQ)

블로그   
[AssistedInject란 무엇인가?](https://charlezz.medium.com/assistedinject%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80-35fbc90069a1)   
[Assisted Inject 사용하기](https://velog.io/@cmplxn/Assisted-Inject-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)

기타   
[Dagger-Assisted Injection(공식사이트)](https://dagger.dev/dev-guide/assisted-injection)