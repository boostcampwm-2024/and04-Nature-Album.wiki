# Kotlin에서 **리플렉션**(Reflection)

- 프로그램이 런타임에 자신의 구조를 조사하고 조작할 수 있는 기능을 의미
- 코드 실행 중에 클래스, 함수, 프로퍼티 등의 메타데이터에 접근하거나 수정할 수 있다.

```kotlin
import kotlin.reflect.full.*

data class Person(val name: String, val age: Int)

fun main() {
    val person = Person("Alice", 30)
    val kClass = person::class

    // 클래스 이름 출력
    println("클래스 이름: ${kClass.simpleName}")

    // 모든 프로퍼티 정보 출력
    kClass.memberProperties.forEach { property ->
        println("프로퍼티 이름: ${property.name}, 타입: ${property.returnType}")
    }

    // 특정 프로퍼티 값 가져오기
    val nameProperty = kClass.memberProperties.find { it.name == "name" }
    println("이름: ${nameProperty?.get(person)}")
}

```

- 위처럼 프로그램이 실행 중에 자신의 구조를 검사하고 수정할 수 있는 것
- 이를 통해 클래스, 메서드, 필드 등의 정보를 런타임에 동적으로 조회하거나 조작 가능
- 프레임워크나 라이브러리에서 동적 기능을 구현하는 데 유용
- 런타임에 객체를 생성하고 의존성을 주입하는 등

### 리플렉션으로 동적 객체 생성

- 클래스 이름이나 타입 정보를 문자열로 받아 런타임에 해당 클래스를 로드하고 인스턴스를 생성하는 것
    
    ```kotlin
    import kotlin.reflect.full.createInstance
    
    fun main() {
        val className = "com.example.MyClass"
        val kClass = Class.forName(className).kotlin
        val instance = kClass.createInstance()
        println("Created instance: $instance")
    }
    
    ```
    
    - ▲ 클래스 이름을 문자열로 받아 해당 클래스를 로드하고 인스턴스를 생성
    - 리플렉션을 사용하면 컴파일 시점에 구체적인 클래스 타입을 알지 못해도, 런타임에 필요한 객체를 동적으로 생성하고 사용 가능

https://kotlinlang.org/docs/reflection.html