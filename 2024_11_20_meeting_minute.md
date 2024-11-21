일시: 2024-11-

참석자: 정유진, 임형준, 노진환, 김도윤, 김정호

# 💡 논의할 주제

## AI 기능 관련

1. Clova Green Eye 사용 시 우리 앱은 네트워크 상태에서만 실행 가능한 앱이어야 하는 것 아닌가?
2. AI 기능을 비 네트워크 상태에서 사용 가능한가?

→ 맞다..
- 우리 앱 목표는 비회원, 비 네트워크 상태에도 정상적으로 사용자가 사진을 찍고 도감에 등록할 수 있는 것을 목표로 삼았기에 해당 기능은 우선 보류
- 마찬가지로 AI 를 통해 라벨 Classification 역시 보류

맞아요ㅣ…..

```kotlin
Firestore
├── USERS (Collection)
│   ├── {uid} (Document)
│   │   ├── displayName: String
│   │   ├── email: String
│   │   ├── photoUrl: String
│   │   ├── FRIENDS (Sub-collection)
│   │   │   ├── {friendUid} (Document)
│   │   │   │   ├── user: FirestoreUser (Embedded object)
│   │   │   │   │   ├── uid: String
│   │   │   │   │   ├── displayName: String
│   │   │   │   │   ├── email: String
│   │   │   │   │   ├── photoUrl: String
│   │   │   │   ├── addedAt: String (Timestamp)
│   │   │
│   │   ├── FRIEND_REQUESTS (Sub-collection)
│   │   │   ├── {requestUid} (Document)
│   │   │   │   ├── user: FirestoreUser (Embedded object)
│   │   │   │   │   ├── uid: String
│   │   │   │   │   ├── displayName: String
│   │   │   │   │   ├── email: String
│   │   │   │   │   ├── photoUrl: String
│   │   │   │   ├── requestedAt: String (Timestamp)
│   │   │   │   ├── status: String ("sent" or "received")
│   │   │
│   │   ├── LABEL (Sub-collection)
│   │   │   ├── {labelName} (Document)
│   │   │   │   ├── backgroundColor: String
│   │   │   │   ├── thumbnailUri: String
│   │   │
│   │   ├── PHOTOS (Sub-collection)
│   │   │   ├── {photoId} (Document)
│   │   │   │   ├── uri: String
│   │   │   │   ├── label: String
│   │   │   │   ├── latitude: Double
│   │   │   │   ├── longitude: Double
│   │   │   │   ├── description: String
│   │   │   │   ├── datetime: String (ISO-8601)

```

### 네이버 MAP vs Google MAP
[Naver Maps API](https://navermaps.github.io/maps.js.en/docs/tutorial-1-visualization-heatmap.example.html)


우리가 구현하려고 했던 히트맵 관련 기능을 클러스터링으로 최대한 구현해보려 했으나 쉽지 않은 상태
- 현재는 아래와 같은 상태가 최선의 상태이다.

https://github.com/user-attachments/assets/c68bf107-bfdd-40bf-9043-d6ef9439dc49

네이버 맵에도 히트맵 기능은 제공하나 웹에서만 제공.

하지만 Naver Map이 아닌, Google Map에서는 이미 HeatMap 기능을 제공하고 있다.

그렇기엥 우선 Naver Map과 비교하기 위하여 Google Map 으로 구현 시도 후 익일 비교 예정

