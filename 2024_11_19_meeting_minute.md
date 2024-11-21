일시: 2024-11-19

참석자: 정유진, 임형준, 노진환, 김도윤, 김정호

# 💡 진행 상황 공유

- 로그인 하고 Firestore에 user 저장
- 친구 로직 진행

### **Firestore 상태 저장 방식 기반 NoSQL 구조 참고**

```
USER (Collection)
 ├── UID (Document)
 │     ├── displayName: String              // 사용자 이름
 │     ├── email: String                    // 사용자 이메일
 │     ├── photoUrl: String                 // 사용자 프로필 사진 URL
 │     ├── FRIENDS (Collection)             // 친구 목록
 │     │      ├── [Friend UID] (Document)   // 친구 UID
 │     │           ├── addedAt: Timestamp   // 친구가 된 시점(이건 일단 넣어보겠음)
 │     ├── FRIEND_REQUESTS (Collection)     // 친구 요청 정보
 │     │      ├── [Request UID] (Document)  // 요청 상대 UID
 │     │           ├── requestedAt: Timestamp // 요청 시점
 │     │           ├── status: String       // 요청 상태 저장
 │     ├── LABEL (Collection)               // 라벨 데이터
 │     │      ├── [Label Name] (Document)
 │     │           ├── BackgroundColor: String
 │     │           ├── Thumbnail: String
 │     ├── PHOTOS (Collection)              // 사진 데이터
 │     │      ├── [Image File Name] (Document)
 │     │           ├── uri: String
 │     │           ├── filename: String
 │     │           ├── label: String
 │     │           ├── latitude: Double
 │     │           ├── longitude: Double
 │     │           ├── description: String
 │     │           ├── datetime: LocalDateTime

```

[Firebase 친구 기능](https://www.notion.so/Firebase-1-14304a26712d8097bc71d619bb636514?pvs=21)



### 추후 기능 
[NAVER CLOUD PLATFORM](https://www.ncloud.com/product/aiService/greenEye)

- 사용자가 찍은 사진 유해성 검사
- 유해성에 검사에서 유해성 판단되면 해당 사진 도감 저장 불가

<img width="693" alt="image" src="https://github.com/user-attachments/assets/9e58dbfe-020f-4422-8a95-a6fcd6285394">


- 안내 상 일주일 걸린다고 한다.
