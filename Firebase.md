## 파이어베이스

[FireStore | Firebase 공식 문서 ](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://firebase.google.com/docs/firestore%3Fhl%3Dko&ved=2ahUKEwjR-66t4b-JAxUglK8BHUnWOAIQFnoECBUQAQ&usg=AOvVaw3Rkzy_R1MnBrQU1NzU7wZ7)

Firebase는 NoSQL!

**Q. NoSQL?**

- Not Only SQL의 약어
- RDBMS가 클라이언트/서버 환경에 맞는 방식이라면 NoSQL은 클라우드 환경에 맞는 방식
- 왜 NoSQL이 등장했을 까?
    - 빅데이터를 다룰 때, RDBMS의 성능으로는 트래픽을 다루기 어려웠음.
    - 수많은 데이터를 다루기에는 RDBMS의 처리 방식은 복잡함(Join, 트랜잭션 처리)
        - RDBMS는 수직적 확장 방식임 (서버의 하드웨어 성능을 높이는 방식)
        - NoSQL은 수평적 확장 방식으로 서버의 수를 늘리면 그만!
- 데이터가 Key-Value
    - 즉, 수많은 데이터를 탐색하는데 도움이 된다!
    - 막 조인하고~ 참조테이블 확인하고~~ 어휴

### **Firestore DB 데이터 저장 방식**

- 각 Document에는 키-값 쌍으로 데이터가 저장되어 있다.
- 모든 Document는 Collection에 저장되어 있어야 한다.
<details>
  <summary>예시</summary>

    ↓ (feat ChatGPT)
    
    ```
    /users (컬렉션)
        ├── userId_1 (문서)
        │      ├── name: "Alice"
        │      ├── email: "alice@example.com"
        │      ├── profilePicture: "url_to_profile_picture"
        │      ├── posts (하위 컬렉션)
        │           ├── postId_1 (문서)
        │           │      ├── content: "Hello, world!"
        │           │      ├── createdAt: "2024-11-03T12:34:56Z"
        │           │      ├── likes: 5
        │           │      ├── comments (하위 컬렉션)
        │           │           ├── commentId_1 (문서)
        │           │           │      ├── userId: "userId_2"
        │           │           │      ├── content: "Nice post!"
        │           │           │      ├── createdAt: "2024-11-03T12:35:10Z"
        │           │           ├── commentId_2 (문서)
        │           │           │      ├── userId: "userId_3"
        │           │           │      ├── content: "I agree!"
        │           │           │      ├── createdAt: "2024-11-03T12:36:00Z"
        │           ├── postId_2 (문서)
        │           │      ├── content: "Just had a great lunch!"
        │           │      ├── createdAt: "2024-11-03T12:45:00Z"
        │           │      ├── likes: 3
        │           │      ├── comments (하위 컬렉션)
        │           │           ├── commentId_3 (문서)
        │           │           │      ├── userId: "userId_4"
        │           │           │      ├── content: "Yum!"
        │           │           │      ├── createdAt: "2024-11-03T12:46:00Z"
        │           
        ├── userId_2 (문서)
        │      ├── name: "Bob"
        │      ├── email: "bob@example.com"
        │      ├── profilePicture: "url_to_profile_picture"
        │      ├── posts (하위 컬렉션)
        │           ├── postId_3 (문서)
        │           │      ├── content: "Excited for the weekend!"
        │           │      ├── createdAt: "2024-11-02T10:00:00Z"
        │           │      ├── likes: 10
        │           │      ├── comments (하위 컬렉션)
        │           │           ├── commentId_4 (문서)
        │           │           │      ├── userId: "userId_1"
        │           │           │      ├── content: "Me too!"
        │           │           │      ├── createdAt: "2024-11-02T10:05:00Z"
    ```
    
</details>

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/57277cbd-2118-4a11-afad-465bcc68ecec/image.png)

공식 문서에 자세하게 나와있다! 한번씩 읽어보면 좋을 것 같다.

FirebaseDatabase의 인스턴스를 가져와서 Collection, Document 이름으로 값들을 가져올 수 있는 것 같다.

### 파이어베이스 로그인

![스크린샷 2024-11-03 19-43-32.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/4c41df20-e9c4-4dbc-896b-251865bec274/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-03_19-43-32.png)

파이어베이스 인증과 연동된 서비스 목록, 각 문서에 가이드 포함되어있음.

네이버, 카카오는 x

비회원? 익명 로그인??

[익명인증](https://firebase.google.com/docs/auth/android/anonymous-auth?_gl=1*1cngj5k*_up*MQ..*_ga*MTY0NzkwMjQ5Ni4xNzMwNjMwNzE2*_ga_CW55HF8NVT*MTczMDYzMDcxNi4xLjAuMTczMDYzMDcxNi4wLjAuMA..)

임시 회원도 파이어베이스의 FireStore등 로그인 유저와 동일하게 관리할 수 있음

임시회원으로 활동하다 신규 계정을 생성해 작업을 이어서 할 수 있음

Crashlytics