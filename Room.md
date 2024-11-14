**앱 데이터 및 파일** 

[Android Developers 앱 데이터 및 파일](https://developer.android.com/guide/topics/data?hl=ko)

**외부 저장소 사용 권한 및 액세스 권한**

Android에서 정의하는 저장소 관련 권한은 `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE`, `MANAGE_EXTERNAL_STORAGE`입니다.

이전 버전의 Android에서는 앱이 외부 저장소의 앱별 디렉터리 외부에 있는 파일에 액세스할 수 있도록 `READ_EXTERNAL_STORAGE` 권한을 선언해야 했습니다. 또한 앱별 디렉터리 외부의 파일에 쓸 수 있도록 `WRITE_EXTERNAL_STORAGE` 권한도 선언해야 했습니다.

최신 버전의 Android는 앱이 지정된 파일에 액세스하고 파일에 쓰는 기능을 결정하는 데 파일의 위치보다 용도에 더 많이 의존합니다. 특히 앱이 Android 11(API 수준 30) 이상을 타겟팅한면 `WRITE_EXTERNAL_STORAGE` 권한은 앱의 저장소 액세스에 영향을 미치지 않습니다. 이 용도 기반 저장소 모델을 사용하면 앱이 실제로 사용하는 기기의 파일 시스템 영역에만 액세스할 수 있게 되므로 사용자 개인 정보 보호가 향상됩니다.

Android 11에서는 앱별 디렉터리와 `MediaStore` 외부의 파일에 대한 쓰기 액세스를 제공하는 `MANAGE_EXTERNAL_STORAGE` 권한을 도입했습니다. 이 권한에 관해 학습하고 대부분의 앱에서 사용 사례를 처리하기 위해 이를 선언하지 않아도 되는 이유를 알아보려면 저장소 기기에서 모든 파일을 관리하는 방법에 관한 가이드를 참고하세요.

### Room이란?

[[Android] Room](https://ystech.tistory.com/entry/Android-Room)

> **Room이란?**
> 
> Room은 스마트폰 내장(로컬) DB에 데이터를 저장하기 위해 사용되는 라이브러리다.
> 
> 평소 사용자가 메모 저장, 일정 저장 등 사용자의 데이터를 내장 DB에 저장하는 경우가 있다. 이때, SQLite라는 DB를 이용해 데이터를 저장했는데 이를 효과적으로 사용하기 위해 등장한 것이 Room이다.
>

[[Storage] 안드로이드 저장소 정리](https://hellose7.tistory.com/96)

- 안드로이드 시스템에서 **시스템 데이터베이스**와 **애플리케이션 데이터베이스**는 모두 **SQLite**를 기반으로 하지만, 그 역할과 접근 방식에서 차이가 있다.


구분 | 시스템 데이터베이스 | 애플리케이션 데이터베이스
-- | -- | --
역할 | 시스템 설정, 연락처, 미디어 파일 정보 등 시스템 전반의 데이터를 관리 | 특정 애플리케이션의 고유한 데이터를 저장하고 관리
저장 위치 | 안드로이드 시스템 영역에 위치하며, 일반적으로 /data/data/com.android.providers 경로에 있음 | 각 애플리케이션의 전용 디렉토리에 위치하며, /data/data/[패키지명]/databases 경로에 있음
접근 방법 | 콘텐츠 프로바이더(Content Provider)를 통해 접근하며, ContentResolver를 사용 | SQLiteOpenHelper 또는 Room 라이브러리를 통해 직접 접근
보안 및 권한 | 민감한 정보이므로 접근 시 특정 권한이 필요하며, 보안이 강화되어 있음 | 해당 애플리케이션만 접근 가능하며, 다른 앱은 접근할 수 없음
예시 | 연락처, 캘린더, 미디어 파일 정보 등 | 메모 앱의 메모 내용, 게임 앱의 사용자 설정 등

- 이러한 구조를 통해 안드로이드는 시스템 데이터와 애플리케이션 데이터를 분리하여 보안과 데이터 무결성을 유지
- 개발자는 각 데이터베이스의 특성과 접근 방식을 이해하여 적절한 방법으로 데이터를 처리해야 함

### **데이터 레이어 빌드**

[Android Developers 데이터 레이어 빌드](https://developer.android.com/codelabs/building-a-data-layer?hl=ko#3)

![image](https://github.com/user-attachments/assets/d8000c2c-b938-408e-8316-dc8eddef8e14)


[Android Developers SQL을 사용하여 데이터베이스 읽기 및 쓰기](https://developer.android.com/codelabs/basic-android-kotlin-compose-sql?hl=ko#0)

[[Android] 안드로이드 - SQLLiteDatabase 구현하기](https://lktprogrammer.tistory.com/170#google_vignette)

### **SQLiteDatabase**

[Android Developers SQLiteDatabase](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase)

[GDSC HUFS [5팀] 코틀린 안드로이드 기초 강의_41,42 | SQLite, Room](https://gdschufs.tistory.com/98)

### SQLiteOpenHelper에서 Room으로

안드로이드 애플리케이션에서 데이터를 영구적으로 저장하기 위해 초기에는 **`SQLiteOpenHelper`** 클래스를 사용하여 SQLite 데이터베이스를 관리해왔다. `SQLiteOpenHelper`는 데이터베이스 생성과 버전 관리를 담당하며, 데이터를 저장하고 조회하기 위해 SQL 쿼리를 직접 작성해야 한다. 그러나 이러한 방식은 컴파일 시점에서 쿼리의 유효성을 검증할 수 없고, 보일러플레이트 코드가 많아 유지보수와 확장성이 떨어지는 단점이 있다.

▼ 아래처럼 쿼리문을 작성해야 하기 때문

[Android Developers SQLite를 사용하여 데이터 저장](https://developer.android.com/training/data-storage/sqlite?hl=ko)

```sql
private const val SQL_CREATE_ENTRIES =
        "CREATE TABLE ${FeedEntry.TABLE_NAME} (" +
                "${BaseColumns._ID} INTEGER PRIMARY KEY," +
                "${FeedEntry.COLUMN_NAME_TITLE} TEXT," +
                "${FeedEntry.COLUMN_NAME_SUBTITLE} TEXT)"

private const val SQL_DELETE_ENTRIES = "DROP TABLE IF EXISTS ${FeedEntry.TABLE_NAME}"
```

이러한 문제를 해결하기 위해 **Room** 라이브러리가 도입되었다. Room은 SQLite에 대한 추상화 레이어를 제공하여 데이터베이스 작업을 보다 간편하고 안전하게 수행할 수 있도록 돕는다. Room을 사용하면 컴파일 시간에 SQL 쿼리의 유효성을 검증할 수 있어 오류를 줄이고, Entity, DAO, Database로 구성된 구조를 통해 명확한 데이터베이스 구성을 제공한다 . Room은 보일러플레이트 코드를 줄여 코드의 가독성과 유지보수성을 높이며, SQLite보다 현대적인 데이터 관리 방식을 지원한다.

[Android Developers Room을 사용하여 로컬 데이터베이스에 데이터 저장](https://developer.android.com/training/data-storage/room?hl=ko)

Room 지속성 라이브러리는 SQLite를 완벽히 활용하면서 원활한 데이터베이스 액세스가 가능하도록 SQLite의 추상화 계층을 제공합니다. 특히 Room을 사용하면 다음과 같은 이점이 있습니다.

- SQL 쿼리의 컴파일 시간 확인
- 반복적이고 오류가 발생하기 쉬운 상용구 코드를 최소화하는 편의 주석
- 간소화된 데이터베이스 이전 경로

이러한 점을 고려할 때 SQLite API를 직접 사용하는 대신 Room을 사용하는 것이 좋습니다.

![image](https://github.com/user-attachments/assets/2a1e7bb8-5846-4271-a745-af5752391241)

```sql
@Dao
interface UserDao {
    @Query("SELECT * FROM user")
    fun getAll(): List<User>

    @Query("SELECT * FROM user WHERE uid IN (:userIds)")
    fun loadAllByIds(userIds: IntArray): List<User>

    @Query("SELECT * FROM user WHERE first_name LIKE :first AND " +
           "last_name LIKE :last LIMIT 1")
    fun findByName(first: String, last: String): User

    @Insert
    fun insertAll(vararg users: User)

    @Delete
    fun delete(user: User)
}
```

따라서, 기존에 `SQLiteOpenHelper`를 사용하여 애플리케이션 데이터베이스를 관리하던 방식을 Room으로 전환하면 개발 효율성과 코드 품질을 높일 수 있다.