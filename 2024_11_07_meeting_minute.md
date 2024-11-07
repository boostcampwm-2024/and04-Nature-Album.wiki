일시: 2024-11-07

장소: 오프라인!

참석자: 정유진, 임형준, 노진환, 김도윤, 김정호

# 💡 사진 저장 및 삭제 관련

- 현재 앱 내부에 사진을 저장하는 방식
- 해당 사진을 저장 취소하면 앱 내부에 저장된 사진도 삭제하고 db에서도 uri 삭제해야 하는 상황
- 이후 고려해볼 사항
    1. 저장 취소할 때 사진 삭제 어떻게 할 것인지 (내부 파일 및 DB 처리)
    2. 앱 내부에 사진을 저장하게 되면 앱의 용량이 커지게 되는 상황 발생
        - 해당 부분 연관된 이전 논의 사항
            - 갤러리에 저장할 경우 갤러리에서 사용자가 사진을 삭제 할 경우 어떻게 할 것이냐? 등의 이유로 앱 내부에 사진을 저장하자고 논의된 상태였음
    

## 💡 Preview 관련 코드

```kotlin
//1
@Preview(showBackground = true, uiMode = UI_MODE_NIGHT_YES)
@Preview(showBackground = true, uiMode = UI_MODE_NIGHT_NO)

//2
@Preview(
    name = "AlbumScreen Light Mode",
    showBackground = true,
    uiMode = Configuration.UI_MODE_NIGHT_NO
)
@Preview(
    name = "AlbumScreen Dark Mode",
    showBackground = true,
    uiMode = Configuration.UI_MODE_NIGHT_YES
)

```

- Preview에서 프리뷰 관련 `name` 을 지정해줄 것인가?
- `uiMode` 에서 **Configuration**을 지정해 줄 것인가?

⇒ 통일하여 Conifguration 없이 지정

# 💡도감 저장 관

![image](https://github.com/user-attachments/assets/d4193abb-f262-462b-951b-74ea17536e22)