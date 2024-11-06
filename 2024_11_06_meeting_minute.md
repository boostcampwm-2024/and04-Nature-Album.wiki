일시: 2024-11-06

참석자: 정유진, 임형준, 노진환, 김도윤, 김정호

# 💡 진행 사항

## 1️⃣ [PR] **Room Database 추가 및 Hilt 적용 #83**

- RoomDB+Hilt 관련 PR 코드 리뷰
- 검토 후 dev에 Merge
    - 미사용 클래스 (User, UserDao) 제거
    - 필요없는 Flow 제거
    - 자꾸 등장하는 `it` 제거 (also를 제거하기)
        - **synchronized 활용** ← 하지만 여러 문제 발생 가능성 있음
            - 어떤 문제가 발생하나요?
                - 현재 `synchronized(this)` 로 companion object 잠그고 있는 상황. 클래스의 다른 부분에서 동일한 객체를 동기화 대상으로 사용할 경우 데드락 발생 가능
            
            ```kotlin
               companion object {
                    @Volatile
                    private var INSTANCE: WordRoomDatabase? = null
            
                    fun getDatabase(context: Context): WordRoomDatabase {
                        return INSTANCE ?: synchronized(this) {
                            val instance = Room.databaseBuilder(
                                    context.applicationContext,
                                    WordRoomDatabase::class.java,
                                    "word_database"
                                ).build()
                            INSTANCE = instance
                            
                            // return instance
                            instance
                        }
                    }
               }
            ```
            
            참고 링크
            
            [[Double-checked Locking Pattern (DCLP) 을 쓰지 말아야 하는 이유](https://herdin.github.io/2020/12/25/about-double-check-locking)](https://herdin.github.io/2020/12/25/about-double-check-locking)
            
        - **Holder 활용**
            
            ```kotlin
            class Singleton private constructor() {
                // Singleton 인스턴스
                companion object {
                    // Lazy 초기화를 위한 내부 클래스
                    private class Holder {
                        companion object {
                            val INSTANCE = Singleton()
                        }
                    }
            
                    // 인스턴스에 접근하는 함수
                    val instance: Singleton
                        get() = Holder.INSTANCE
                }
            }
            ```
            
        
        https://yoonda.tistory.com/36
        

## 2️⃣ Hilt 사용 안내

DataRepository에서 labelDao의 반환타입을 확인하여 알아서 주입해줌

그래서 RoomModule의 해당되는 provider가 알아서 주입해주고 있는 것. 

다른 Injection은 Module에 추가하여 관리

ViewModel에서 @Inject 를 작성하면 Repository를 가져와서 주입해줌.

Repository가 여러 개일 경우 Module에 넣어서 관리

## 3️⃣ ContentDescription에는 무엇을 적을까?

⇒ 추후 논의 필요

## 4️⃣ Label에 저장된 #없는 String을 어떻게 Color로?

- 유진

```kotlin
ackage com.and04.naturealbum.utils

import androidx.compose.ui.graphics.Color

fun String.toColor(): Color {
val colorInt = android.graphics.Color.parseColor("#$this")
return Color(colorInt)
}
```

- 진환

```kotlin
fun String.toColor() = Color(this.toLong(16))
```

- 도윤

```kotlin
// color에 # 포함
Color(parseColor(color))
```

⇒ 추후 통일 필요

## 💡 내일 해야할 것

- 각자 개발한 것들 문서 정리 및 wiki 업로드
- 오늘(11/6) PR 보낸 것들 검토하고 dev에 merge
- 전체적인 개발 문서 정리
- GitHub Project 정리(개발 끝난 이슈들 담당자와 시간 입력하여 close)
- 데모 준비하기
    - 데모 관련
        - 매주 프로젝트 진행상황을 공유하고 개선을 위한 피드백을 취합하는 시간입니다.
            - 트랙별로 진행하며, 트랙 편성은 매주 목요일 저녁에 업데이트합니다.
        - 팀 당 발표(15분)와 질의응답(5분)시간을 갖습니다. (총 20분)
            - 목표 기능과 실제 구현 결과 및 기술적 경험에 대해 발표합니다.
            - 매주 1명 이상의 팀원이 돌아가며 발표해야 합니다. (모두가 한 번씩은 발표할 수 있게 해주세요. 한 사람이 연속 발표하는 것을 지양합니다.)
        - 다음 발표 순서인 팀에서 발표시간을 재고 5분, 10분마다 줌 채팅창에 시간을 알려줍니다. (ex. 5분 지났습니다.)
        - **더욱 의미있는 공유를 위해 적극적인 `피드백`이 필요합니다.**
            - 팀 별 피드백을 작성할 수 있는 피드백 노트가 제공됩니다.
            - 발표에 대한 간단한 소감과 함께 아낌없는 격려와 칭찬을 해주세요.
            - 더 좋은 프로젝트가 될 수 있도록 새로운 관점에서 피드백을 남길 수 있습니다.
            - 동료가 밝힌 어려움을 함께 해결하기 위해서 혹은 기술적으로 더 고민하면 좋을만한 내용에 대한 의견 제시는 더욱 좋습니다!
- 발표 자료 만들기
- 발표 준비 하기 ← 형준
- 멘토님과의 맛있는 저녁 메뉴 정하기
- 멘토님과 즐거운 저녁보내기 👍