일시: 2024-10-29
참석자: 정유진, 임형준, 노진환, 김도윤, 김정호

# 데일리 스크럼 논의 안건

1. 네이버 maps API
2. 프로젝트 명

# 💡 네이버 MAPS API 확인 사항

## 1️⃣ Maps 확인 사항

https://guide.ncloud-docs.com/docs/maps-overview

https://navermaps.github.io/android-map-sdk/guide-ko/5-7.html

- 지도 API Fragment/View에서 사용 가능 **(Compose 지원 X)**
- Compose에서 Fragment를 넣기 가능
    - Composable 내에 android viewbinding이 존재
- Fragment 내에 compose 삽입 가능
- sdk21부터 사용 가능

### **결론**

**Fragment를 권장하며 Compose를 지원하지 않는다.** 

**그렇다면 Compose로 만드려면 어떻게 해야 할까?**

## 2️⃣ Compose 용도 라이브러리 존재

### Compose에 Maps을 구현하기 위해 라이브러리들이 존재

- https://github.com/fornewid/naver-map-compose
    - compose로 네이버 맵 사용하기
    - 공식 라이브러리는 아니다…
    - **Clustering Marker 에 대한 Icon Custom Design 지원**은 안되는 것 같다
    - 만약 사용하게 된다면 검토해야할 부분이 많을 것
- https://github.com/ParkSangGwon/TedNaverMapClustering
    - 클러스터링 라이브러리 공식 X
    - 마지막 업데이트가 3년 전이기에 직접 확인해봐야할 것

### 결론

우리가 사용해야 하는 Clustering 부분에 대한 문제가 있어 사용하기에 적합하지 않다. 또한, Maps에 마커 클러스터링 부분으로 클러스터링은 해결 가능하다. 그러므로 네이버에서 지원하는 Maps의 API를 그대로 사용하도록 하자. 

## 3️⃣ Maps를 View vs Fragment 어느 것을 사용하여 구현할까? ➡️

- 네이버에서는 Fragment를 권장한다.(`FragmentContainerView`)
- 그러나 Fragment를 사용하지 않고 MapView를 바로 사용할 수 있다. MapView로 Compose에 삽입하는 등으로 구현할 수 있을 것으로 보인다.

### 결론

Maps에서는 xml을 사용해야 하기에 이후 UI/UX 기획하고서 Compose와 xml을 어떻게 적절히 혼용할 것이지 논의가 필요함.

# 💡프로젝트 명

- repo 명 후보 받습니다.
    - 생물 도감
    - Nature Album 👍👍👍👍👍 (만장일치)
        - 단어가 쉽고 직관적이다.
        - 단어가 쉽고, Map << Album
        - 생물 도감이랑 잘 맞는 이름
    - Discovery Map 👍
        - 이거 할 거면 Discovery 👍
    - *EcoQuest* (생태 탐험과 발견을 의미하는 이름으로, 자연 관찰의 재미를 더할 수 있도록 유도)
    - EcoDiary
    - **an ecological drawing**

### 결론: 앱 이름 ⇒ Nature Album

# 💡 splash나 ppt 등에서 활용

나만의 작은 생태계 

     Nature Album