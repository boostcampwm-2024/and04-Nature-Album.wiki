일시: 2024-11-20

참석자: 정유진, 임형준, 노진환, 김도윤, 김정호

# 💡 현재 진행 상황 보고

K005_김도윤

- 도감 등록에서 파이어베이스 저장 시 네트워크 유무 확인
- 이미지 리사이징 수정
- 문서화 일부 진행

K012_김정호

- 🪖 국방의 의무 🪖

K020_노진환

- 마커 클러스터링 임시로 완료
- bottom sheet 추가 하야함

K043_임형준

- 리컴포지션 관련 문서화 완료
- 마이페이지 UI 구현
- 개인 학습

K046_정유진

- NoSQL 구조 설계 및 테스트(더 해야 함)

```
USER (Collection)
 ├── UID (Document)
 │     ├── displayName: String              // 사용자 이름
 │     ├── email: String                    // 사용자 이메일
 │     ├── photoUrl: String                 // 사용자 프로필 사진 URL
 │     ├── FRIENDS (Collection)             // 친구 목록
 │     │      ├── [Friend UID] (Document)   // 친구 UID
									 ├── id : 친구의 id (도감 document id로 가져오는거 안하기 위해서 넣음) 
 │     │           ├── addedAt: Timestamp   // 친구가 된 시점(이건 일단 넣어보겠음)
 │     ├── FRIEND_REQUESTS (Collection)     // 친구 요청 정보
 │     │      ├── [Request UID] (Document)  // 요청 상대 UID
									 ├── id :(요청 대상자 서로) 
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

# 💡논의할 사항

- 미사용 브랜치 본인거 각자 지우기 👍
    - 밤 12시까지 브랜치 정리

- 현재 본인이 사용하고 있거나 지우면 안되는 브랜치
    - 

# 💡금일 예정

- 이미지 리사이징 PR → fire-store 머지
- 클러스터링 PR 리뷰 후 머지 → dev
- 네트워크 PR 리뷰 후 머지 →  fire-store 머지

진환

- BottomSheet

유진

- 친구 로직

도윤

- Firebase 이것 저것

형준

- Naver Maps API 클러스터링 뜯어보기

