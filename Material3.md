# 색 규칙

https://m3.material.io/styles/color/roles

- **Surface** – 배경이나 화면의 크고 낮은 강조 영역에 사용되는 역할.
    - 예) card, sheet, dialog
- **Primary, Secondary, Tertiary** – 시각적 강조 역할 (주목해야할 컴포넌트).
    - primary : 가장 중요한 요소(fab),
    - secondary : 보조 강조(filter chips),
    - tertiary : 최종 보조 강조
- **Container** – 버튼과 같은 배경에 채우기 색상으로 사용되는 역할.
    - 텍스트나 아이콘에 사용 금지.
- **On** – 이 용어로 시작하는 역할은 페어링된 부모 색상 위에 있는 텍스트나 아이콘 색상을 의미.
    - primary(버튼) 위에 onPrimary(텍스트)
- **Variant** – 이 용어로 끝나는 역할은 변형되지 않은 쌍에 비해 덜 강조된 대안을 제공.
    - 사용자에게 덜 주목되지만 관련성이 있는 보조 요소에 사용
    - 예) outline : 텍스트 필드의 테두리 같은 중요한 경계선, outline variant : 장식 구분선
- Inverse - 주변 UI의 색상과는 반대되는 색을 적용하여 대비 효과 생성.

# Shapes

https://m3.material.io/styles/shape/shape-scale-tokens

### Shape scale

![image](https://github.com/user-attachments/assets/0a4acfb2-5056-4c32-892b-8d2038d582a5)


### **Shape tokens**

![image](https://github.com/user-attachments/assets/0352fc5c-6c58-486c-bb98-558f1111da68)

## **Define shapes**

- https://developer.android.com/develop/ui/compose/designsystems/material3

### Compose는 M3 [`[Shapes](https://developer.android.com/reference/kotlin/androidx/compose/material3/Shapes?hl=ko)`](https://developer.android.com/reference/kotlin/androidx/compose/material3/Shapes?hl=ko) 클래스에 확장 매개변수를 제공하여 지원

6가지의 크기 지원

- Extra Small
- Small
- Medium
- Large
- Extra Large

### 사용 예시

```kotlin
Card(shape = MaterialTheme.shapes.medium) { /* card content */ }
```