<html>
<body>
<!--StartFragment--><h1>💡 Maps API 기술 선정 개요</h1>
<ul>
<li>지도 API를 선택하는 과정에서 Google Maps, Naver Maps, Kakao Maps API를 검토하였다. 본 프로젝트는 한국 지역을 주로 다루며, 특정 위치에서 촬영된 생물의 정확한 위치를 지도에 표시하고, 사용자에게 직관적이고 정확한 지도 경험을 제공하는 것이 중요하다. 이를 바탕으로 기술 선정을 진행하였다.</li>
</ul>
<h1>💡 Maps API 3가지 비교</h1>
<h2><strong>1. Google Maps API</strong></h2>
<ul>
<li>
<p><strong>최소 지원 API 버전</strong>: Android 4.1 (API 레벨 16) 이상</p>
</li>
<li>
<p><strong>최신 릴리즈</strong>: 2024년 10월 기준</p>
</li>
<li>
<p><strong>UI 및 기능</strong>:</p>
<ul>
<li>글로벌 커버리지와 높은 데이터 정확도</li>
<li>다양한 지도 유형(일반, 위성, 지형 등) 제공</li>
<li>지오코딩, 역지오코딩, 경로 안내, 장소 검색 등 광범위한 기능</li>
<li>실시간 교통 정보 및 거리뷰 지원</li>
</ul>
</li>
<li>
<p><strong>Compose 지원 여부</strong>:</p>
<p><a href="https://github.com/googlemaps/android-maps-compose">https://github.com/googlemaps/android-maps-compose</a></p>
</li>
<li>
<p><strong>공식 문서</strong>: <a href="https://developers.google.com/maps/documentation/android-sdk/overview">Google Maps Platform</a></p>
</li>
</ul>
<h2><strong>2. Naver Maps API</strong></h2>
<ul>
<li><strong>최소 지원 API 버전</strong>: Android 5.0 (API 레벨 21) 이상</li>
<li><strong>최신 릴리즈</strong>: 2024년 8월 기준</li>
<li><strong>UI 및 기능</strong>:
<ul>
<li>한국 지역에 특화된 상세한 지도 데이터와 높은 정확도</li>
<li>다양한 지도 유형과 레이어(교통, 지형 등) 제공</li>
<li>지오코딩, 역지오코딩, 경로 안내, 장소 검색 등 다양한 기능</li>
<li>실내 지도 및 3D 뷰 지원</li>
</ul>
</li>
<li><strong>Compose 지원 여부</strong>: 공식적으로 Jetpack Compose를 지원하지 않으며, XML 기반의 뷰 시스템을 주로 사용</li>
<li><strong>공식 문서</strong>: <a href="https://navermaps.github.io/android-map-sdk/guide-ko/1.html">Naver Maps Android SDK</a></li>
</ul>
<h2><strong>3. Kakao Maps API</strong></h2>
<ul>
<li><strong>최소 지원 API 버전</strong>: Android 6.0 (API 레벨 23) 이상</li>
<li><strong>최신 릴리즈</strong>: 2024년 10월 기준</li>
<li><strong>UI 및 기능</strong>:
<ul>
<li>한국 지역에 특화된 지도 데이터와 높은 정확도</li>
<li>다양한 지도 유형과 레이어(교통, 자전거 등) 제공</li>
<li>지오코딩, 역지오코딩, 장소 검색 등 다양한 기능</li>
<li>실시간 교통 정보 및 로드뷰 지원</li>
</ul>
</li>
<li><strong>Compose 지원 여부</strong>: X</li>
<li><strong>공식 문서</strong>: <a href="https://apis.map.kakao.com/android/guide/">Kakao Maps Android SDK</a></li>
</ul>
<p><strong>비교 요약</strong></p>

항목 | Google Maps API | Naver Maps API | Kakao Maps API
-- | -- | -- | --
최소 지원 API | 16 | 21 | 23
최신 릴리즈 | 2024년 10월 | 2024년 8월 | 2024년 10월
한국 지역 지원 | 제한적 | 우수 | 우수
글로벌 커버리지 | 우수 | 제한적 | 제한적
Jetpack Compose 지원 | 미지원 |   |  
따로 라이브러리 존재 | 미지원 | 미지원 |  
주요 기능 | 다양한 지도 유형, 지오코딩, 경로 안내 등 | 상세한 한국 지도, 실내 지도, 3D 뷰 등 | 상세한 한국 지도, 로드뷰, 실시간 교통 정보 등


<h1>💡 기술 선택 결론 ⇒ Naver Maps</h1>
<p>현재 프로젝트가 Android 6.0(API 레벨 23) 이상을 타겟으로 하고, Jetpack Compose를 주로 사용하지만 지도 API가 XML만 지원된다면 부분적으로 XML을 적용할 계획이므로, 한국 지역에 특화된 지도 데이터를 제공하는 Naver Maps API나 Kakao Maps API를 고려하는 것이 좋다고 판단했다.</p>
<p>두 API 모두 Jetpack Compose를 공식적으로 지원하지 않으므로, XML 기반의 뷰 시스템을 일부 도입하여 지도를 구현해야 한다.</p>
<p>Naver Maps는 실내 지도가 더 풍부하고 커스터마이징 옵션이 다양하여, 특정 실내 공간 내에서도 상세한 위치 표시가 필요한 프로젝트에 유리하다. 반면, Kakao Maps는 대중교통 정보와 장소 검색에 강점을 가지고 있다.</p>
<p>특히, 실내 지도가 풍부한 Naver Maps는 실내에서 촬영된 생물의 위치를 보다 정확하게 표시하는 데 유리하다. 예를 들어 대형 쇼핑몰, 박물관, 공항 등에서 층별로 세밀하게 위치를 확인할 수 있어, 해당 공간 내에서 특정 위치를 확대해 정확히 확인할 수 있다.</p>
<p>이러한 이유로 우리 프로젝트는 지도 위치 표시와 커스터마이징이 중요한 요소이므로 Naver Maps가 더 적합하다고 결론 내렸다.</p>
<!-- notionvc: b4bb175b-29d3-4a9e-9dd5-e4674bb78b7d --><!--EndFragment-->
</body>
</html># 💡 Maps API 기술 선정 개요

- 지도 API를 선택하는 과정에서 Google Maps, Naver Maps, Kakao Maps API를 검토하였다. 본 프로젝트는 한국 지역을 주로 다루며, 특정 위치에서 촬영된 생물의 정확한 위치를 지도에 표시하고, 사용자에게 직관적이고 정확한 지도 경험을 제공하는 것이 중요하다. 이를 바탕으로 기술 선정을 진행하였다.

# 💡 Maps API 3가지 비교

## **1. Google Maps API**

- **최소 지원 API 버전**: Android 4.1 (API 레벨 16) 이상
- **최신 릴리즈**: 2024년 10월 기준
- **UI 및 기능**:
    - 글로벌 커버리지와 높은 데이터 정확도
    - 다양한 지도 유형(일반, 위성, 지형 등) 제공
    - 지오코딩, 역지오코딩, 경로 안내, 장소 검색 등 광범위한 기능
    - 실시간 교통 정보 및 거리뷰 지원
- **Compose 지원 여부**:
    
    https://github.com/googlemaps/android-maps-compose
    
- **공식 문서**: [[Google Maps Platform](https://developers.google.com/maps/documentation/android-sdk/overview)](https://developers.google.com/maps/documentation/android-sdk/overview)

## **2. Naver Maps API**

- **최소 지원 API 버전**: Android 5.0 (API 레벨 21) 이상
- **최신 릴리즈**: 2024년 8월 기준
- **UI 및 기능**:
    - 한국 지역에 특화된 상세한 지도 데이터와 높은 정확도
    - 다양한 지도 유형과 레이어(교통, 지형 등) 제공
    - 지오코딩, 역지오코딩, 경로 안내, 장소 검색 등 다양한 기능
    - 실내 지도 및 3D 뷰 지원
- **Compose 지원 여부**: 공식적으로 Jetpack Compose를 지원하지 않으며, XML 기반의 뷰 시스템을 주로 사용
- **공식 문서**: [[Naver Maps Android SDK](https://navermaps.github.io/android-map-sdk/guide-ko/1.html)](https://navermaps.github.io/android-map-sdk/guide-ko/1.html)

## **3. Kakao Maps API**

- **최소 지원 API 버전**: Android 6.0 (API 레벨 23) 이상
- **최신 릴리즈**: 2024년 10월 기준
- **UI 및 기능**:
    - 한국 지역에 특화된 지도 데이터와 높은 정확도
    - 다양한 지도 유형과 레이어(교통, 자전거 등) 제공
    - 지오코딩, 역지오코딩, 장소 검색 등 다양한 기능
    - 실시간 교통 정보 및 로드뷰 지원
- **Compose 지원 여부**: X
- **공식 문서**: [[Kakao Maps Android SDK](https://apis.map.kakao.com/android/guide/)](https://apis.map.kakao.com/android/guide/)

**비교 요약**

| 항목 | Google Maps API | Naver Maps API | Kakao Maps API |
| --- | --- | --- | --- |
| 최소 지원 API | 16 | 21 | 23 |
| 최신 릴리즈 | 2024년 10월 | 2024년 8월 | 2024년 10월 |
| 한국 지역 지원 | 제한적 | 우수 | 우수 |
| 글로벌 커버리지 | 우수 | 제한적 | 제한적 |
| Jetpack Compose 지원 | 미지원
따로 라이브러리 존재 | 미지원 | 미지원 |
| 주요 기능 | 다양한 지도 유형, 지오코딩, 경로 안내 등 | 상세한 한국 지도, 실내 지도, 3D 뷰 등 | 상세한 한국 지도, 로드뷰, 실시간 교통 정보 등 |

# 💡 기술 선택 결론 ⇒ Naver Maps

현재 프로젝트가 Android 6.0(API 레벨 23) 이상을 타겟으로 하고, Jetpack Compose를 주로 사용하지만 지도 API가 XML만 지원된다면 부분적으로 XML을 적용할 계획이므로, 한국 지역에 특화된 지도 데이터를 제공하는 Naver Maps API나 Kakao Maps API를 고려하는 것이 좋다고 판단했다.

두 API 모두 Jetpack Compose를 공식적으로 지원하지 않으므로, XML 기반의 뷰 시스템을 일부 도입하여 지도를 구현해야 한다.

Naver Maps는 실내 지도가 더 풍부하고 커스터마이징 옵션이 다양하여, 특정 실내 공간 내에서도 상세한 위치 표시가 필요한 프로젝트에 유리하다. 반면, Kakao Maps는 대중교통 정보와 장소 검색에 강점을 가지고 있다.

특히, 실내 지도가 풍부한 Naver Maps는 실내에서 촬영된 생물의 위치를 보다 정확하게 표시하는 데 유리하다. 예를 들어 대형 쇼핑몰, 박물관, 공항 등에서 층별로 세밀하게 위치를 확인할 수 있어, 해당 공간 내에서 특정 위치를 확대해 정확히 확인할 수 있다.

이러한 이유로 우리 프로젝트는 지도 위치 표시와 커스터마이징이 중요한 요소이므로 Naver Maps가 더 적합하다고 결론 내렸다.