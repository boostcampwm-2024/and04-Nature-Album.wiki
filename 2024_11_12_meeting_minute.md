일시: 2024-11-12

참석자: 정유진, 임형준, 노진환, 김도윤, 김정호

# 💡 NoSQL 구조

1. 각각의 유저 Collection에서 도감을 관리

Collection - USER

Document - UID

Collection - LABEL

Document - LABEL NAME

Data

- BackgroundColor
- Thumbnail (대표이미지 Uri)

Collection - Photos

Document - Photo Uri

Data

- Label
- Location
- Decription
- DateTime

![image](https://github.com/user-attachments/assets/0efd451a-bf15-4782-8ed9-baf1e2241a64)

<details>
  <summary>임시 </summary>

```
UserCollection
└── User (UID: USER_ID)
├── LabelCollection
│   └── Label (NAME: LABEL_NAME)
│       ├── BackgroundColor: #FFFFFF
│       └── Thumbnail: uri_to_thumbnail_image
│
└── PhotosCollection
└── Photo (URI: Photo_Uri)
├── Label: Label_Name
├── Location: Location_Info
├── Description: Photo_Description
└── DateTime: Photo_DateTime
```

</details>
    

## 여러분들의 의견 (위의 구조) 남겨주세요

진환 : Photos를 Label 아래로 이동

- 사진 전체에 대한 요청 (지도에서 클러스트링을 위해)을 하는 경우 각 라벨들을 순회하며 사진들에 대한 정보를 얻을수 있음
- 각 라벨에 대한 도감을 보여줄때 전체를 받아와 라벨로 필터링을 하는것보다 오버헤드가 적을듯

정호 : ->

1. 통합하여 관리 [X]

NoSQL

[라벨]

Collection - Label

Document - 고양이

Data

- BackgroundColor (유저마다 다름);;
- userID

[Album]

Album은 결국 유저 별로 관리 해야 함 (대표이미지가 서로 다르기 때문)

Collection - Album

## 💡 발생 문제

- 진환: 사진 촬영 후 사진 저장하고서 도감으로 넘어가는 때에 Recomposition이 많이 일어나는 것을 확인함
    - 오랜시간동안 앨범 페이지가 로딩되지 않음
        
        ⇒ 해결 완료 
        

# 💡 내일 진행 예정

- NoSQL 구조 정하기

- Google 로그인: 형준, 진환
- FireStore : 도윤
- 앨범 : 정호
- 맵 : 유진

---

# 💡 세미나 주제 추천

- Maps ⇒ 언젠가
- **SVG Outline ⇒ No SQL 정하고 진행**
- 로그인
- Firebase NoSQL DB 관리 CRUD (숙제: 문서 읽고 오기)
- 권한