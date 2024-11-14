### Google-Service-Location

대부분의 경우 사용자의 현재 위치에 관심이 있으며 사용자의 현재 위치는 일반적으로 마지막으로 알려진 기기의 위치와 같습니다

[Android Developers 마지막으로 알려진 위치 가져오기 | Sensors and location](https://developer.android.com/develop/sensors-and-location/location/retrieve-current?hl=ko&_gl=1*11k8p0c*_up*MQ..*_ga*MTA2MTk3MzIzMS4xNzMwOTU4NTYw*_ga_6HH9YJMN9M*MTczMDk1ODU1OS4xLjAuMTczMDk1ODY0My4wLjAuMTcxMzkxOTI3MA..#BestEstimate)

통합 위치 정보 제공자는 Google Play 서비스의 Location API 중 하나입니다. 기본 위치 기술을 관리하고 단순한 API를 제공하므로, 높은 수준으로 요구사항(높은 정확성이나 저전력 등)을 지정할 수 있습니다. 이 API는 기기의 배터리 전력 사용을 최적화해 줍니다.

[Google for Developers FusedLocationProviderCliend | Google play services](https://developers.google.com/android/reference/com/google/android/gms/location/FusedLocationProviderClient)

최적의 위치 선택

```kotlin
private val client by lazy { LocationServices.getSettingsClient(context) }
```

The main entry point for interacting with the location settings-enabler APIs.

To use this API, first create a LocationSettingsRequest.Builder and add all of the LocationRequests that the app will be using:

```kotlin
private val builder by lazy {
        LocationSettingsRequest.Builder().addLocationRequest(
            LocationRequest.Builder(
                Priority.PRIORITY_BALANCED_POWER_ACCURACY,
                Long.MAX_VALUE,
            ).build()
        )
    }
```

LocationRequest.Builder(int priority, long intervalMillis)

- priority : [Google for Developers Priority | Google Play services](https://developers.google.com/android/reference/com/google/android/gms/location/Priority#PRIORITY_HIGH_ACCURACY) : 정확도와 전력 사용 기준
    - `*PRIORITY_BALANCED_POWER_ACCURACY` : 위치 정확도와 전력 사용간의 균형 유지*
- intervalMillis : 위치 업데이트 요청 간격
    - `Long.MAX_VALUE` : 우리는 단지 GPS 상태검사를 위해 LocationRequest 가 필요하기 때문에 intervalMillis가 필요없다. → 최대로

```kotlin
private fun resolveLocationSettings(
        resolvable: ResolvableApiException,
        showGPSActivationDialog: (IntentSenderRequest) -> Unit,
    ) {
        val intentSenderRequest = IntentSenderRequest.Builder(resolvable.resolution).build()
        try {
            showGPSActivationDialog(intentSenderRequest)
        } catch (e: IntentSender.SendIntentException) {
            e.printStackTrace()
        }
    }
```

ResolvableApiException 

- [Google for Developers ResolvableApiException](https://developers.google.com/android/reference/com/google/android/gms/common/api/ResolvableApiException)
- **앱의 요청과 시스템 설정이 충돌할 때 발생**하는 예외
- `ResolvableApiException.resolution`: PendingIntent
    - 실패를 해결하기 위한 PendingIntent (**나중에 실행될** Intent**를 예약**해두는 객체)

- 이 객체를 통해  `IntentSenderRequest`를 얻을 수 있다.
    - [Android Developers IntentSenderRequest](https://developers.google.com/android/reference/com/google/android/gms/common/api/ResolvableApiException)

### `IntentSenderRequest.Builder(@NonNull PendingIntent pendingIntent)`

- PendingIntent **객체를 입력으로 받아** 해당 PendingIntent에 내장된 IntentSender**를 추출하여 사용**
    - IntentSender : [Android Developers IntentSender](https://developer.android.com/reference/android/content/IntentSender.html?_gl=1*1byorrg*_up*MQ)
        - 어렵네..?
<details>
<summary>GPT 요약</summary>

### IntentSender란?
            
- **내가 설정한 작업**(예: 알림을 보내기, 설정 화면 열기 등)을 **다른 앱이 대신 수행할 수 있도록** 요청서를 만들어주는 역할입니다.
            
### **어떻게 작동하나요?**
            
- IntentSender는 **미리 준비해둔** Intent**를 특정 시점에 수행하도록** 하는 방법입니다.
            
**예시**: 알림을 클릭하면 특정 화면을 열도록 미리 설정해두는 것이 가능합니다. 알림을 클릭하는 시점에, 미리 설정된 IntentSender가 실행됩니다.
            
### **왜 조심해야 하나요?**
            
- 다른 앱에 IntentSender를 넘기면, **다른 앱이 마치 나인 것처럼 내 작업을 수행할 수 있는 권한**을 갖게 됩니다.
            
- 그래서 보통 IntentSender는 **내 앱의 특정 컴포넌트(예: 내 화면이나 서비스)로만 연결되도록** 설정하는 것이 안전합니다.
            
### IntentSender와 PendingIntent의 관계
            
- IntentSender는 PendingIntent**에서 만들어집니다**. 즉, PendingIntent.getIntentSender()를 호출해 IntentSender를 가져올 수 있습니다.
            
</details>
            
- 반환 타입 : IntentSenderRequest
    - 이 타입은 registerForActivityResult 에 사용됨