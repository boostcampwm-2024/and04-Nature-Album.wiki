# Camera API 조사

-----

https://developer.android.com/media/camera/choose-camera-library?hl=ko

공식문서에도 나와있듯이 CameraX는 Camera2 패키지를 기반으로 빌드된다.

Camera2는 복잡한 사용 사례를 지원하기 위해 **하위 수준**의 카메라 제어가 필요한 경우 사용된다.

문제는 Camera2의 API는 CameraX보다 더 복잡하다.

공식문서에도 나와 있듯이 하위 수준의 카메라 제어가 필요한 경우가 아닌 **대부분의 상황에서 CameraX의 사용이 권장**된다고 나와있다.

우리가 선택할 수 있는 선택지는 그럼 2가지이다. 

1. Intent를 통해 내장 카메라 기능 사용
2. CameraX를 통해 커스텀

**Q. 우리 앱에서는 어떤 것을 사용하는 것이 좋을까?**

1. Intent를 통한 내장 카메라 기능 사용
    - Intent를 통해 구현하므로 쉽게 구현할 수 있다.
    - 다만, 내장 카메라를 사용하므로 찍은 사진이 기기 갤러리에 저장되는 **단점**이 있다.
        - 우리가 생각한 기능 중 하나는 갤러리에 저장하지 않고 앱 내 도감에만 저장하는 것.
        - 또 찾아보니 무조건 갤러리에 저장되는 것은 아니었음!!! 아마두,,,
        - 어디에 저장되는 건지 직접 해봐야할 것 같다
2. CameraX를 통해 구현하는 방법
    - 구현이 조금 복잡할 수 있다.
    - 다만 CameraX를 사용하면서 얻는 이점이 있다.
        - 사진 촬영 기능을 구현해도 자동으로 갤러리에 저장하지 않으므로 생각했던 기능을 구현할 수 있다.
        - 우리가 회의에서 생각한 GPS 관련 처리를 할 수 있다.
            - 즉, 카메라를 눌렀을 때, 라벨을 지정할 때 두 번 확인하는 작업을 할 필요가 없을 것 같다.
            - 그냥 카메라 촬영화면에서 네트워크가 끊겼을 때처럼 상단에 [GPS가 꺼져있습니다] 와 같이 사용자에게 알려주고 사진 촬영 버튼을 막으면 쉽게 처리할 수 있을 것 같다.

### CameraX 시작하기

https://developer.android.com/codelabs/camerax-getting-started?hl=ko#0

https://developer.android.com/media/camera/camerax/preview?hl=ko

CameraX를 사용하기 위해서는 `PreviewView` 를 사용해야 한다.

즉, XML 을 통해 구현해야 하는 것 같다.

**카메라 미리보기**

1. PreviewView를 레이아웃에 추가
2. CameraProvider 요청
3. CameraProvider 사용 가능 여부 확인

**이미지 캡쳐 → 갤러리에 저장하는 과정**

1. ImageCapture 사용 사례에 대한 참조 가져오기
2. 이미지를 보관할 MediaStore 콘텐츠 값을 만들기
3. OutputFileOptions 객체 만들어서 출력을 MediaStore에 저장하여 다른 앱에서 표시할 수 있도록 MediaStore 항목을 추가

위 과정에서 2번, 3번 과정을 하지 않고 1번 과정에서의 결과물만 가져오면 된다.

1번 과정의 결과물은 `ImageProxy` 이고, 이것을 비트맵으로 변환해서 사용해야할 것 같다.

**1번 과정에서 이미지 결과물 가져오기**

https://developer.android.com/reference/androidx/camera/core/ImageCapture.OnImageCapturedCallback

`ImageCapture.OnImageCapturedCallback` 에서 `onCaptureSuccess` 콜백 이용하기

- 관련 이미지
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/dbc8f768-65dd-4fb7-b46d-76dd82c8ac13/image.png)
    

단, `ImageProxy` 를 비트맵으로 변환하는 추가 작업이 필요하다.

- 참고 : https://stackoverflow.com/questions/57432526/convert-camerax-captured-imageproxy-to-bitmap

**Q. Compose로 구현이 가능할까?**

- 불가능하지는 않은 것 같다.
    - **AndroidView** 활용
    - 자세한 것을 직접 해봐야할 것 같다.
    - 여러 블로그에서 성공 사례가 있음
        - https://medium.com/deuk/from-setup-to-preview-camerax-integration-in-jetpack-compose-b74c18872693
    - **참고 이미지**
        
        ![image](https://github.com/user-attachments/assets/14342cb9-7a41-4051-9878-b354cba2df66)
        
- `val previewView = remember { mutableStateOf<PreviewView>() }`  이런 식으로 받아와서 사용하는 것 같다.

**Q. AndroidView???**

https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/views-in-compose?hl=ko

- Compose UI 내에 기존 Android View를 통합할 수 있도록 하는 컴포저블
    - Compose에서 아직 사용할 수 없는 UI 요소를 사용하려는 경우에 특히 유용

**Q. 그렇다면 NaverMap API을 Compose에서 사용가능할까?**

A. 가능하다..! ← 물론 복잡하고 어려움… 안그래도 복잡한 map api를 4주안에 컴포즈로 구현가능할 것 같지는 않다.

- 실제로 회의에서 이야기나온 https://github.com/fornewid/naver-map-compose 라이브러리도 AndroidView를 활용한 것
- 위에서도 말했던 `val mapView = remember { MapView(context, NaverMapOptions()) }` 방식으로 MapView를 받아와 사용하는 것 같다.
- **참고 이미지**
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/185f7191-0498-4495-a029-9c762d1ce7e1/image.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/a6f6f91d-eda6-4882-9aeb-db65f6ea951f/image.png)
    

### 내가 생각한 결론!

시간이 된다면 CameraX 를 사용하는 것이 더 좋지 않을까?

이유

- GPS 권한 혹은 GPS 켜짐/꺼짐 에 관한 처리하기 용이할 것 같다.
    - 카메라 미리보기에서 GPS가 꺼져있다면 사용자에게 알림과 동시에 촬영 버튼 비활성화
    - 이 외에도 촬영된 사진을 갤러리가 아님 우리 앱 내 도감에만 저장하기.
- 이후 AI 도입을 생각한다면 CameraX 사용하는 것이 적절하다.
    - 공식문서에 ML Kit로 전달하는 경우와 같이 알고리즘에 사용할 수 있도록 버퍼에 원활하게 액세스한다고 나와있다!

라고 생각했지만… 그냥 내장 카메라 사용하는 것이 더 나을 것 같기도 하다…

https://developer.android.com/media/camera/camera-intents?hl=ko

근데 웃긴게 공식문서 코드가 deprecated 된 코드이다 엥..

startActivityForResult → registerForActivityResult 로 사용하면 될 것 같다.

## 메타데이터 관련

**1. CameraX를 사용한다면**

만약 CameraX를 사용한다면 메타데이터에 접근할 필요가 없다.

우선 사진 촬영 후 반환값은 `ImageProxy` 이다.

이것을 비트맵으로 전환해서 사용하는 것이다.

그렇다면 Firebase서버에 (비트맵, 위치, 시간, 사진 제목)을 저장해야 하며,

이후에 갤러리에 저장하기 위해서는 해당 비트맵에 메타데이터를 추가하여 저장하는 것.

에초에 비트맵에는 메타데이터가 존재할 수 없음.

비트맵 : **안드로이드에서 이미지를 표현하기 위해 사용되는 객체**

비트맵은 픽셀 정보를 다 저장해야 하기에 용량이 크고 처리 속도가 느리다.

그렇기에 압축하여 사용하는 것?

메타데이터는 jpeg, jpg같은 파일의 헤더 부분에 저장되는 것이다.

그래서 별도로 `ExifInterface` 를 사용하여 메타데이터를 직접 추가하여 갤러리에 저장하는 작업이 필요하다.

**2. Intent 카메라를 사용한다면?**

GPS가 켜져있어야 메타데이터가 위치 정보가 저장되는 것 같다.

근데 어쩌피 친구 이미지 가져오려면 비트맵으로 저장해야하지 않나? 아니면 이미지를 스토리지에 저장하고 해당 uri를 firestore에 저장하는 방식을 이용하거나.

아무튼… 앱 내부 저장소를 이용하면 갤러리에 표시되지 않고도 Uri를 가져올 수 있다?

(좀 더 조사 필요)

1. `MediaStore`를 통해 이미지 uri 가져오기
2. `ExifInterface` 를 통해 메타데이터에 접근하기.
    - https://developer.android.com/reference/android/media/ExifInterface
    - 촬영된 시간 : [**[TAG_DATETIME](https://developer.android.com/reference/android/media/ExifInterface#TAG_DATETIME)**](https://developer.android.com/reference/android/media/ExifInterface#TAG_DATETIME)
    - 위치
        - 위도 : [**[TAG_GPS_LATITUDE](https://developer.android.com/reference/android/media/ExifInterface#TAG_GPS_DEST_LATITUDE)**](https://developer.android.com/reference/android/media/ExifInterface#TAG_GPS_DEST_LATITUDE)
        - 경도 : [**[TAG_GPS_DEST_LONGITUDE](https://developer.android.com/reference/android/media/ExifInterface#TAG_GPS_DEST_LONGITUDE)**](https://developer.android.com/reference/android/media/ExifInterface#TAG_GPS_DEST_LONGITUDE)


-----

## CameraX   vs  기본 카메라

- CameraX

CameraX 문서에 GPS에 관한 글이 없다.

gpt가 CameraX로 찍은 사진의 메타데이터에 gps가 없다고 했다.

그래도 혹시나해서 간단하게 구현하고 메타데이터에 gps값이 있는지 확인해봤는데 안나왔다.

![image](https://github.com/user-attachments/assets/d9586ec2-e641-49cc-b71a-299b2d72711e)


사진 찍고 위치 값을 넣어줘야 할듯..?

- 기본 카메라

기본 카메라를 켜서 위치 태크를 활성화 해주면 사진의 메타데이터에 gps 정보가 있다.

참고) 카톡, 슬렉 → 기본 카메라로 연결

## 장단점 정리

- CameraX
    - 장점
        - 앱 내에서 실시간 카메라 화면을  확인할 수 있는 색다른 ux 제공
        - 커스텀 가능
        - 나중에 객체 인식할 때 도움이 될 수도
    - 단점
        - 길어지는 코드 수….
        - 위치 정보를 직접 넣어줘야 함
- 기본 카메라
    - 장점
        - 간단한 구현
        - 위치 태그를 활성화 하고 찍으면 메타데이터에 위치 정보가 있음
    - 단점
        - 사용자가 직접 위치 태그를 활성화 해야함
    
-----
    
    extension기능(카메라 모드: Auto, Bokeh, Face Retouch, HDR, Night)은 sdk31|32이상 지원
    
    Camera2/x 각각은 sdk 21이상
    
    Intent 카메라 : 앱 자체의 GPS권한이 꺼져 있을 때 위치태그 설정 불가
    
    ![image](https://github.com/user-attachments/assets/c82b657a-e39d-497a-af05-1ebb9860ac01)
    
    내부 저장(≠DB)
    
    ![image](https://github.com/user-attachments/assets/902ef588-1406-4667-9a86-77a222b8599c)
    
    ~~외부 저장소에 저장하지 않고 내부 저장소에 저장 가능. BUT, Bitmap만을 Intent로 받아와 메타데이터x~~
    
    ~~⇒ Intent를 사용한다면~~
    
    1. ~~외부 저장소에 사진(+메타데이터) 저장후 Bundle로 URI를 받아와 앱 내부에서 파일 읽기~~
    2. ~~Bundle로 Bitmap을 받아오고, 시간/위치 정보는 앱 내부에서 생성 및 저장~~
    
    ~~추가로 고민할 부분~~
    
    - ~~DB에 Bitmap으로 저장? → 압축x, 용량 커짐, 비트맵을 바로 그릴 수 있음~~
    - ~~내부 저장소에 JPEG로 저장? → 압축o, 용량 줄어듬, DB에 URI를 저장해 불러올때 한단계를 더 거침~~
    
    ![image](https://github.com/user-attachments/assets/077beddb-889c-4b7f-8c18-9e111065d4de)
    
    메타 데이터 포함해 사진 저장 가능!!!!!!!!!


-----
<html>
<body>
<!--StartFragment-->
API | 지원 시작 버전 | 현재 상태 | 주요 특징 | 권장 사용 여부
-- | -- | -- | -- | --
내장 카메라 | 모든 버전 | 활성 | 시스템 기본 카메라 앱을 호출하여 사진 또는 동영상을 촬영함. | 특정 상황에서 사용 가능
Camera1 | API 레벨 1 | 사용 중단됨 | 초기 카메라 API로, 제한된 기능과 복잡한 사용법을 가짐. | 사용 권장되지 않음
Camera2 | API 레벨 21 | 활성 | 향상된 기능과 세밀한 제어를 제공하지만, 구현이 복잡함. | 고급 기능 필요 시 사용
CameraX | API 레벨 21 | 활성 | Camera2를 기반으로 한 Jetpack 라이브러리로, 사용이 간편하고 기기 호환성이 높음. | 일반적으로 권장됨


<p><strong>1. 어떤 라이브러리가 먼저 나오고 확장되었는가?</strong></p>
<ul>
<li>
<p><strong>Camera1</strong>이 가장 먼저 도입되었으며, 이후 <strong>Camera2</strong>가 1을 대체</p>
</li>
<li>
<p><strong>CameraX</strong>는 <strong>Camera2</strong>를 기반으로 개발된 Jetpack 라이브러리</p>
<blockquote>
<p>앱에서 <a href="https://developer.android.com/about/versions/lollipop?hl=ko">Android 5.0(API 수준 21)</a>부터 지원 중단된 원래 <a href="https://developer.android.com/reference/android/hardware/Camera?hl=ko"><code>Camera</code></a> 클래스('Camera1')를 사용하는 경우 최신 Android 카메라 API로 업데이트하는 것이 좋습니다.</p>
</blockquote>
<p><a href="https://developer.android.com/media/camera/camerax/camera1-to-camerax?hl=ko">https://developer.android.com/media/camera/camerax/camera1-to-camerax?hl=ko</a></p>
</li>
</ul>
<p><strong>2. 공식 문서는 어떤 카메라 라이브러리를 권장하는가?</strong></p>
<ul>
<li>
<p>안드로이드 공식 문서는 <strong>CameraX</strong> 사용을 권장</p>
</li>
<li>
<p>사용 편의성, 기기 간 일관성, 호환성 등의 이유</p>
<blockquote>
<p>CameraX는 <a href="https://developer.android.com/about/versions/lollipop?hl=ko">Android 5.0(API 수준 21)</a> 이상을 실행하는 기기를 지원합니다. 이는 기존 Android 기기의 98%가 넘습니다.</p>
</blockquote>
<p><a href="https://developer.android.com/media/camera/camerax/camera1-to-camerax?hl=ko">https://developer.android.com/media/camera/camerax/camera1-to-camerax?hl=ko</a></p>
<ul>
<li>또한, 1과 달리 X는 아래처럼 개념적으로 더 편리함</li>
</ul>
</li>
</ul>
<!-- notionvc: 696cd561-a5aa-40c8-9f61-59187cab8b0c --><!--EndFragment-->
</body>
</html>

| API | 지원 시작 버전 | 현재 상태 | 주요 특징 | 권장 사용 여부 |
| --- | --- | --- | --- | --- |
| 내장 카메라 | 모든 버전 | 활성 | 시스템 기본 카메라 앱을 호출하여 사진 또는 동영상을 촬영함. | 특정 상황에서 사용 가능 |
| Camera1 | API 레벨 1 | 사용 중단됨 | 초기 카메라 API로, 제한된 기능과 복잡한 사용법을 가짐. | 사용 권장되지 않음 |
| Camera2 | API 레벨 21 | 활성 | 향상된 기능과 세밀한 제어를 제공하지만, 구현이 복잡함. | 고급 기능 필요 시 사용 |
| CameraX | API 레벨 21 | 활성 | Camera2를 기반으로 한 Jetpack 라이브러리로, 사용이 간편하고 기기 호환성이 높음. | 일반적으로 권장됨 |

**1. 어떤 라이브러리가 먼저 나오고 확장되었는가?**

- **Camera1**이 가장 먼저 도입되었으며, 이후 **Camera2**가 1을 대체
- **CameraX**는 **Camera2**를 기반으로 개발된 Jetpack 라이브러리
    
    > 앱에서 [[Android 5.0(API 수준 21)](https://developer.android.com/about/versions/lollipop?hl=ko)](https://developer.android.com/about/versions/lollipop?hl=ko)부터 지원 중단된 원래 [`[Camera](https://developer.android.com/reference/android/hardware/Camera?hl=ko)`](https://developer.android.com/reference/android/hardware/Camera?hl=ko) 클래스('Camera1')를 사용하는 경우 최신 Android 카메라 API로 업데이트하는 것이 좋습니다.
    > 
    
    https://developer.android.com/media/camera/camerax/camera1-to-camerax?hl=ko
    

**2. 공식 문서는 어떤 카메라 라이브러리를 권장하는가?**

- 안드로이드 공식 문서는 **CameraX** 사용을 권장
- 사용 편의성, 기기 간 일관성, 호환성 등의 이유
    
    > CameraX는 [[Android 5.0(API 수준 21)](https://developer.android.com/about/versions/lollipop?hl=ko)](https://developer.android.com/about/versions/lollipop?hl=ko) 이상을 실행하는 기기를 지원합니다. 이는 기존 Android 기기의 98%가 넘습니다.
    > 
    
    https://developer.android.com/media/camera/camerax/camera1-to-camerax?hl=ko
    
    - 또한, 1과 달리 X는 아래처럼 개념적으로 더 편리함


![image](https://github.com/user-attachments/assets/32d90e80-ffc4-474e-9a4c-0fe89f30b0e6)


**3. 내장 카메라와 라이브러리는 무엇이 다른가?**

- **내장 카메라**는 시스템의 기본 카메라 앱을 호출하여 사진이나 동영상을 촬영하는 방식
- **카메라 라이브러리**는 앱 내에서 직접 카메라 기능을 구현하여 사용자 경험을 커스터마이징할 수 있음

**3-1. 내장 카메라로 사진 찍고 저장, 위치 값 저장 등은 어떻게 구현하는가?**

- **내장 카메라**를 사용하려면 `Intent`를 통해 시스템의 카메라 앱을 호출하고, 결과를 받아와 처리
- 위치 정보는 별도로 `LocationManager`를 통해 획득하여 저장해야 함
    - **안드로이드 시스템 카메라의 사용 (**https://m.blog.naver.com/kimbic_/223122736210**)**
    - **안드로이드 카메라X : 미리보기, 프리뷰(**https://m.blog.naver.com/kimbic_/223158937894)
        - 카메라X는 미리보기, 이미지분석, 이미지캡쳐, 비디오 캡처를 사용할 수 있음

Q. 근데 이전 LG 핸드폰은 위치 태그 있었나?

https://www.samsungsvc.co.kr/solution/37015

**3-2. 라이브러리로는 어떻게 사진 찍고 저장, 위치값 저장을 구현하는가?**

- **CameraX**와 같은 라이브러리를 사용하면 앱 내에서 직접 사진 촬영 기능을 구현 가능
- 위치 정보는 `LocationManager`를 통해 획득한 후, 촬영한 이미지의 메타데이터에 추가하여 저장

**3-3. 내장 카메라와 라이브러리는 어떤 차이가 있는가?**

- **내장 카메라**는 구현이 간단하지만 커스터마이징 어려움
- **카메라 라이브러리**를 사용하면 커스터마이징 가능

**4. Compose로 화면을 구성한다면 내장 카메라와 라이브러리 중 어떠한 것이 적합한가?**

- **Jetpack Compose**로 화면을 구성할 때는 **CameraX**와 같은 라이브러리를 사용하는 것이 적합할 것으로 보인다. CameraX도 Jetpack 라이브러리이다.
    
    https://developer.android.com/jetpack/androidx/releases/camera?hl=ko
    
    **Camera Viewfinder Compose 버전 1.0**
    
    https://android.googlesource.com/platform/frameworks/support/+log/c7d2a9b0f7f27c85a187b05044b5fb8f1281a191..97ce0972adadb34722870dfe4d0a6bb0540d13e7/camera/camera-viewfinder-compose
    
1. CameraX로 UI 커스터마이징 어떻게 하나?
- **CameraX**를 사용하면 내장 카메라 앱과 달리 카메라 미리보기 화면과 사진 촬영 버튼을 포함한 UI 요소를 자유롭게 커스터마이즈할 수 있어서 우리 앱 만의 카메라를 구현할 수 있을 듯함.
- **촬영 버튼 및 UI 요소의 디자인**: 사진 촬영 버튼, 동영상 녹화 버튼 등 다양한 UI 요소를 직접 디자인하고 배치 가능하여 이를 통해 우리 프로젝트 아이덴티티에 맞는 고유한 사용자 인터페이스를 제공할 수 있을 것으로 보임
- 줌, 플래시, 필터 등 다양한 기능을 제어할 수도 있다고 함.
- https://developer.android.com/codelabs/camerax-getting-started?hl=ko#8

![image](https://github.com/user-attachments/assets/4ef1bc0a-eaad-4634-8949-608d217ac98d)

<html>
<body>
<!--StartFragment--><ul>
<li><a href="https://www.youtube.com/watch?v=XUN6mUQiDpg">https://www.youtube.com/watch?v=XUN6mUQiDpg</a></li>
<li><a href="https://youtu.be/2tHhfmga6ZA?si=q6z8dlPtUbVRleiD">https://youtu.be/2tHhfmga6ZA?si=q6z8dlPtUbVRleiD</a></li>
<li><a href="https://velog.io/@lyh990517/Android-CameraX-%EB%A5%BC-Jetpack-Compose%EC%97%90%EC%84%9C-%ED%99%9C%EC%9A%A9%ED%95%B4%EB%B3%B4%EC%9E%90">https://velog.io/@lyh990517/Android-CameraX-를-Jetpack-Compose에서-활용해보자</a>
<ul>
<li>이 사람 것 나중에 참고해보기</li>
</ul>
</li>
</ul>
<ol>
<li>CameraX를 사용하여 사진을 촬영할 때, 위치 정보를 메타데이터에 포함시키려면?</li>
</ol>
<ul>
<li>
<p>ImageCapture.Metadata</p>
<ul>
<li><a href="https://developer.android.com/reference/androidx/camera/core/ImageCapture.Metadata">https://developer.android.com/reference/androidx/camera/core/ImageCapture.Metadata</a></li>
</ul>
<p>[<code>getLocation](&lt;https://developer.android.com/reference/androidx/camera/core/ImageCapture.Metadata#getLocation()&gt;)()</code></p>
<p>Gets the geographic location of the capture.</p>
<ol>
<li><strong>위치 권한 요청 및 위치 정보 획득</strong>:</li>
</ol>
<ul>
<li><code>ACCESS_FINE_LOCATION</code> 권한을 매니페스트에 선언</li>
<li>런타임에 사용자로부터 해당 권한을 요청</li>
<li><code>LocationManager</code> 또는 <code>FusedLocationProviderClient</code>를 사용하여 현재 위치를 가져오기</li>
</ul>
<ol>
<li><strong>촬영 시 위치 정보 포함</strong>:</li>
</ol>
<ul>
<li><code>ImageCapture.OutputFileOptions.Builder</code>를 사용하여 사진 저장 옵션을 설정할 때, <code>setMetadata()</code> 메서드를 통해 위치 정보를 포함</li>
<li><code>ImageCapture.Metadata</code> 객체를 생성하고, <code>setLocation()</code> 메서드를 사용하여 획득한 위치 정보를 설정</li>
</ul>
</li>
</ul>
<ol>
<li>
<p><strong>LocationManager와 FusedLocationProvider의 차이점</strong></p>
<ul>
<li><a href="https://saucecode.tistory.com/39">https://saucecode.tistory.com/39</a></li>
</ul>

항목 | LocationManager | FusedLocationProviderClient
-- | -- | --
제공 주체 | 안드로이드 프레임워크의 기본 위치 서비스 | Google Play 서비스의 위치 API
위치 정보 수집 방식 | GPS, 네트워크 등 개별 프로바이더를 통해 수집 | GPS, Wi-Fi, 가속도계 등 다양한 센서와 신호를 지능적으로 결합하여 수집
정확도 | 프로바이더에 따라 다르며, 개발자가 직접 관리해야 함 | 여러 소스를 통합하여 높은 정확도의 위치 정보를 제공
배터리 효율성 | 프로바이더 사용에 따라 배터리 소모가 클 수 있음 | 배터리 사용량을 최적화하여 효율적인 위치 정보를 제공
사용 편의성 | 설정과 관리가 복잡하여 구현이 어려울 수 있음 | 간단한 API로 구현이 용이하며, 다양한 상황에 맞는 위치 요청 옵션을 제공
지원 범위 | 모든 안드로이드 기기에서 사용 가능 | Google Play 서비스가 설치된 기기에서 사용 가능
업데이트 및 유지보수 | 안드로이드 OS 업데이트를 통해 유지보수되며, 업데이트 주기가 비교적 김 | Google Play 서비스 업데이트를 통해 지속적으로 개선되며, 새로운 기능이 빠르게 추가됨


<p>최신 안드로이드 개발에서는 <strong>FusedLocationProviderClient</strong>를 사용하는 것이 일반적으로 권장된다고 함. 더 효율적이고 정확한 위치 정보 때문이다.</p>
<ul>
<li><a href="https://krrong.tistory.com/295">https://krrong.tistory.com/295</a></li>
<li><a href="https://chanho-study.tistory.com/91">https://chanho-study.tistory.com/91</a>
<ul>
<li>이 사람은 프로젝트에서 LocationManager 사용했는데, 위치 제대로 못받아오는 문제 있어서 <strong>Fused Location Provider 라이브러리</strong> 사용했다고 함.</li>
<li><a href="https://developers.google.com/location-context/fused-location-provider?hl=ko">https://developers.google.com/location-context/fused-location-provider?hl=ko</a></li>
<li><a href="https://developer.android.com/develop/sensors-and-location/location/retrieve-current?hl=ko">https://developer.android.com/develop/sensors-and-location/location/retrieve-current?hl=ko</a></li>
</ul>
</li>
</ul>
</li>
</ol>
<h3>✅ <strong>CameraX를 선택하고 싶다.</strong></h3>
<ol>
<li><strong>간편한 사용성과 높은 호환성</strong>
<ul>
<li>CameraX는 Jetpack 라이브러리로 Camera2의 복잡함을 간소화하여 개발자 친화적인 API를 제공</li>
<li>안드로이드 5.0(API 레벨 21) 이상을 지원해 대부분의 기기에서 사용할 수 있음</li>
</ul>
</li>
<li><strong>UI 커스터마이징의 용이성</strong>
<ul>
<li>CameraX는 Camera2와 달리, Jetpack Compose와의 연동을 통해 미리보기 화면, 촬영 버튼 등의 UI 요소를 쉽게 커스터마이징할 수 있어 프로젝트의 고유한 사용자 경험을 제공</li>
<li>GPS 연결 여부나 기타 표시하면 좋을 것도 UI로 커스터마이징 해서 표시 가능</li>
</ul>
</li>
<li><strong>위치 정보 저장 기능</strong>
<ul>
<li>CameraX를 사용하여 사진을 촬영할 때, <code>FusedLocationProviderClient</code>로 획득한 위치 정보를 메타데이터에 포함시킬 수 있어, 사진에 촬영 위치를 기록할 수 있음
<ul>
<li>FusedLocationProviderClient는 GPS, Wi-Fi, 가속도계 등 다양한 센서를 결합해 높은 정확도의 위치 정보를 제공하며, 배터리 효율성 또한 우수하다고 함. Google Play 서비스의 위치 API로 최신 업데이트가 반영됨</li>
</ul>
</li>
</ul>
</li>
</ol>
<ul>
<li><strong>[Android] CameraX 를 Jetpack Compose에서 활용해보자!</strong></li>
<li><a href="https://velog.io/@lyh990517/Android-CameraX-%EB%A5%BC-Jetpack-Compose%EC%97%90%EC%84%9C-%ED%99%9C%EC%9A%A9%ED%95%B4%EB%B3%B4%EC%9E%90">https://velog.io/@lyh990517/Android-CameraX-를-Jetpack-Compose에서-활용해보자</a></li>
<li><a href="https://developer.android.com/media/camera/camera2/multi-camera?hl=ko">https://developer.android.com/media/camera/camera2/multi-camera?hl=ko</a></li>
<li><a href="https://developers-kr.googleblog.com/2020/03/whats-new-in-camerax.html">https://developers-kr.googleblog.com/2020/03/whats-new-in-camerax.html</a></li>
</ul>
<!-- notionvc: 00500a7b-fa22-47fb-99d3-c7c95ac7c9e0 --><!--EndFragment-->
</body>
</html>

------
참고용 코드
```
```kotlin
fun getPhotoLocation(context: Context, uri: Uri): Pair<Double, Double>? {
        return try {
            // URI에서 InputStream을 얻어 ExifInterface 생성
            val inputStream = context.contentResolver.openInputStream(uri)
            val exif = inputStream?.let { ExifInterface(it) }
            inputStream?.close()

            // GPS 위도와 경도 값 가져오기
            val lat = exif?.getAttribute(ExifInterface.TAG_GPS_LATITUDE)
            val latRef = exif?.getAttribute(ExifInterface.TAG_GPS_LATITUDE_REF)
            val lon = exif?.getAttribute(ExifInterface.TAG_GPS_LONGITUDE)
            val lonRef = exif?.getAttribute(ExifInterface.TAG_GPS_LONGITUDE_REF)

            if (lat != null && lon != null && latRef != null && lonRef != null) {
                // 위도 및 경도 변환
                val latitude = convertToDegree(lat, latRef)
                val longitude = convertToDegree(lon, lonRef)
                Log.d("GPSInfo","${latitude} - ${longitude}")
                Pair(latitude, longitude)
            } else {
                Log.d("GPSInfo", "위치 정보가 존재하지 않습니다.")
                null
            }
        } catch (e: Exception) {
            e.printStackTrace()
            Log.d("GPSInfo","error")
            null
        }
    }
    private fun convertToDegree(value: String, ref: String): Double {
        val parts = value.split(",")

        // 각 부분을 분수 형식으로 변환
        val degrees = convertToDouble(parts[0].trim())
        val minutes = convertToDouble(parts[1].trim()) / 60
        val seconds = convertToDouble(parts[2].trim()) / 3600

        val result = degrees + minutes + seconds
        return if (ref == "S" || ref == "W") -result else result
    }

    private fun convertToDouble(value: String): Double {
        return if (value.contains("/")) {
            // 분수 형식 처리
            val fraction = value.split("/")
            if (fraction.size == 2) {
                fraction[0].toDouble() / fraction[1].toDouble()
            } else {
                0.0
            }
        } else {
            // 일반 형식 처리
            value.toDoubleOrNull() ?: 0.0
        }
    }
```
```
