# ✅ 진행한 기능

카메라 실행 및 촬영,저장 완료시 화면 전환하는 코드를

`HomeScreen` 에서 `NatureAlbumNavHost` 으로 이동

# 💡문제 해결 과정 기록

## ❓ 의문 사항

카메라 실행하는 코드가 HomeScreen에 있으면 사진 저장(앨범추가) 화면에서 뒤로가기 혹은 취소를 눌렀을때 카메라로 바로 돌아가지 못하는게 아닌가??

## 💡 의문 해결

Intent로 실행해 백스택에 남아있지 않아 카메라로 간단히 돌아가지는 못한다…!

`HomeScreen` 에서 `NatureAlbumNavHost` 으로 이동시켜 다른 스크린에서 카메라 촬영을 할수 있도록 하자

## 💥 트러블 슈팅

- `NatureAlbumNavHost` 에 현재 촬영한 사진이 저장될 uri를 저장하고 있고, 런쳐 및 카메라를 실행할 함수 작성
- View에서는 백버튼 클릭시 동작하는 함수를 override할 수 있었는데 컴포즈에서는 어떻게??
    
    ```kotlin
    @OptIn(ExperimentalMaterial3Api::class)
    @Composable
    fun SavePhotoScreen(
        model: Any, // uri, Resource id, bitmap 등등.. 타입이 확정지어지지 않음
        onBack: () -> Unit = {},
        description: String = "",
        label: Label? = null,
        modifier: Modifier = Modifier
    ) {
        BackHandler(onBack = onBack)
        Scaffold(
    		    ...
    ```
    
    `BackHandler` 사용!!
    

- 백스택 관리 (홈과 사진 저장 화면사이에 카메라를 실행해야 해서 백스택 관리가 자동으로 되지 않음)
    
    ```kotlin
    if (result.resultCode == RESULT_OK) {
        navController.navigate(NavigateDestination.SavePhoto.route) {
            launchSingleTop = true
        }
    } else {
        navController.navigate(NavigateDestination.Home.route) {
            popUpTo(NavigateDestination.Home.route) { inclusive = false }
            launchSingleTop = true
        }
    }
    ```
    
    카메라 실행의 결과에 따라 화면 전환
    
    `launchSingleTop = true` : 백스택의 마지막에 현재 루트가 있을경우 백스택에 추가하지 않고 실행
    
    `popUpTo(NavigateDestination.Home.route) { inclusive = false }` : Home 위에 SavePhoto가 있을때 SavePhoto를 제거하고 실행
    

홈 화면에서 카메라 버튼 클릭시 카메라 실행

카메라 촬영 및 저장 완료시 SavePhoto 화면으로 전환

카메라 촬영 취소시 Home 화면으로 전환

SavePhoto 화면에서 백버튼/취소버튼 클릭시 카메라 실행