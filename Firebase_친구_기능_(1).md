<html>
<body>
<!--StartFragment--><h1>✅ 진행한 기능</h1>
<h2>1. Firebase Firestore 구조 설계</h2>
<ul>
<li>
<p><strong>목적</strong>: 친구 요청, 친구 목록, 요청 상태 등을 관리하기 위해 NoSQL 기반 데이터베이스 구조 설계.</p>
</li>
<li>
<p><strong>구조</strong>:</p>
<pre><code class="language-arduino">Firestore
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
│   │   │   │   ├── status: String (&quot;sent&quot; or &quot;received&quot;)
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

</code></pre>
</li>
</ul>
<h2>2. Firestore 데이터 초기화 및 더미 데이터 생성</h2>
<ul>
<li>테스트 환경 구축을 위해 Firestore에 더미 데이터를 생성.</li>
<li><code>FriendTestScreen</code> 에서 <code>FriendViewModel</code> 테스트 진행.</li>
</ul>
<h2>3. 친구 관련 기능</h2>
<p><strong>1. 친구 요청 보내기 (<code>sendFriendRequest</code>)</strong></p>
<ul>
<li>특정 사용자에게 친구 요청을 보낸다.</li>
<li>요청자와 대상자의 요청 데이터를 각각 생성하여 Firestore 트랜잭션으로 저장.</li>
</ul>
<p><strong>2. 친구 요청 수락하기 (<code>acceptFriendRequest</code>)</strong></p>
<ul>
<li>받은 친구 요청을 수락하여 친구 관계를 형성한다.</li>
<li>Firestore 트랜잭션으로 다음 작업 수행:
<ol>
<li>요청자와 대상자의 친구 리스트에 데이터 추가.</li>
<li>양쪽의 요청 상태 제거.</li>
</ol>
</li>
</ul>
<p><strong>3. 친구 요청 거절하기 (<code>rejectFriendRequest</code>)</strong></p>
<ul>
<li>받은 친구 요청을 거절한다.</li>
<li>Firestore 트랜잭션으로 양쪽의 요청 상태를 삭제.</li>
</ul>
<p><strong>4. 친구 리스트 조회 (<code>getFriends</code>)</strong></p>
<ul>
<li>현재 사용자의 친구 리스트를 반환한다.</li>
<li>Firestore에서 친구 데이터를 가져와 <code>FirebaseFriend</code> 객체로 직렬화.</li>
</ul>
<p><strong>5. 받은 친구 요청 조회 (<code>getFriendRequests</code>)</strong></p>
<ul>
<li>현재 사용자가 받은 모든 친구 요청 데이터를 반환한다.</li>
<li>Firestore에서 데이터를 가져와 <code>FirebaseFriendRequest</code> 객체로 매핑.</li>
</ul>
<p><strong>6. 받은 친구 요청 중 <code>RECEIVED</code> 상태 조회 (<code>getReceivedFriendRequests</code>)</strong></p>
<ul>
<li>받은 친구 요청 중 상태가 <code>RECEIVED</code>인 요청만 반환한다.</li>
<li>Firestore에서 요청 데이터를 가져와 필터링 처리.</li>
</ul>
<p><strong>7. 모든 사용자 정보와 친구 상태 조회 (<code>getAllUsersInfo</code>)</strong></p>
<ul>
<li>Firestore에 저장된 모든 사용자 데이터를 가져오며, 현재 사용자와의 친구 상태를 반환.</li>
<li>상태 종류:
<ul>
<li><code>NORMAL</code>: 친구 아님.</li>
<li><code>SENT</code>: 내가 친구 요청 보냄.</li>
<li><code>RECEIVED</code>: 내가 친구 요청 받음.</li>
<li><code>FRIEND</code>: 친구 관계.</li>
</ul>
</li>
</ul>
<h1>💡문제 해결 과정 기록</h1>
<h2>프로젝트 구조 파악 및 Firebase NoSQL 파악</h2>
<ul>
<li>친구 추가 기능 진행 전 현재 프로젝트 구조와 NoSQL를 파악했다. 어떻게 구조를 짜야할지 생각해보기 위함이다.</li>
<li><a href="https://www.notion.so/14304a26712d80ba9d07c7da674502a1?pvs=21">프로젝트의 전체 구조 분석</a></li>
</ul>
<hr>
<h3>현재 Firebase Firestore 구조</h3>
<pre><code>USER (Collection)
 ├── UID (Document)
 │     ├── LABEL (Collection)
 │     │      ├── [Label Name] (Document)
 │     │      │      ├── BackgroundColor: String
 │     │      │      ├── Thumbnail: String
 │     ├── PHOTOS (Collection)
 │     │      ├── [Image File Name] (Document)
 │     │      │      ├── uri: String
 │     │      │      ├── filename: String
 │     │      │      ├── label: String
 │     │      │      ├── latitude: Double
 │     │      │      ├── longitude: Double
 │     │      │      ├── description: String
 │     │      │      ├── datetime: LocalDateTime

</code></pre>
<hr>
<h3><strong>각 요소 설명</strong></h3>
<ol>
<li><strong>USER Collection</strong>:
<ul>
<li>사용자 정보를 관리하는 최상위 컬렉션</li>
<li>각 사용자는 <strong>UID</strong>(고유 식별자)를 문서 이름으로 사용</li>
</ul>
</li>
<li><strong>LABEL Collection</strong>:
<ul>
<li>UID 하위에 존재하며, 사용자별 라벨 데이터를 관리</li>
<li>각 문서는 라벨 이름을 키로 가지며, 라벨의 색상(<code>BackgroundColor</code>)과 썸네일(<code>Thumbnail</code>) 데이터를 저장</li>
</ul>
</li>
<li><strong>PHOTOS Collection</strong>:
<ul>
<li>UID 하위에 존재하며, 사용자가 업로드한 사진 데이터를 관리</li>
<li>각 문서는 파일 이름을 키로 가지며, 사진의 URI, 파일명, 라벨 정보, 위치, 설명, 그리고 날짜 데이터를 저장</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>시각화된 다이어그램</strong></h3>
<pre><code>USER (Collection)
  ├── UID_1 (Document)
  │     ├── LABEL (Collection)
  │     │      ├── &quot;Nature&quot; (Document)
  │     │      │      ├── BackgroundColor: &quot;#00FF00&quot;
  │     │      │      ├── Thumbnail: &quot;&lt;https://example.com/thumbnail.jpg&gt;&quot;
  │     │      ├── &quot;Urban&quot; (Document)
  │     │             ├── BackgroundColor: &quot;#FF5733&quot;
  │     │             ├── Thumbnail: &quot;&lt;https://example.com/urban_thumbnail.jpg&gt;&quot;
  │     ├── PHOTOS (Collection)
  │     │      ├── &quot;photo_001.jpg&quot; (Document)
  │     │      │      ├── uri: &quot;&lt;https://example.com/photo_001.jpg&gt;&quot;
  │     │      │      ├── filename: &quot;photo_001.jpg&quot;
  │     │      │      ├── label: &quot;Nature&quot;
  │     │      │      ├── latitude: 37.7749
  │     │      │      ├── longitude: -122.4194
  │     │      │      ├── description: &quot;A beautiful forest&quot;
  │     │      │      ├── datetime: &quot;2024-11-19T12:34:56&quot;
  │     │      ├── &quot;photo_002.jpg&quot; (Document)
  │     │             ├── uri: &quot;&lt;https://example.com/photo_002.jpg&gt;&quot;
  │     │             ├── filename: &quot;photo_002.jpg&quot;
  │     │             ├── label: &quot;Urban&quot;
  │     │             ├── latitude: 40.7128
  │     │             ├── longitude: -74.0060
  │     │             ├── description: &quot;A bustling city street&quot;
  │     │             ├── datetime: &quot;2024-11-20T08:00:00&quot;

</code></pre>
<hr>
<h3><strong>확장 계획</strong></h3>
<p>이 구조를 기반으로 친구 추가 및 관리 기능을 위해 다음과 같은 컬렉션/문서를 추가해볼 계획이다.</p>
<ol>
<li><strong>FRIENDS Collection</strong>:
<ul>
<li>친구 목록과 상태 정보를 관리하는 추가 컬렉션.</li>
</ul>
</li>
<li><strong>NOTIFICATIONS Collection</strong>:
<ul>
<li>친구 요청 등의 알림 데이터를 관리하는 추가 컬렉션.</li>
</ul>
</li>
</ol>
<hr>
<h1>❓ 로그인하면 UID가 어떻게 되는가?</h1>
<p>사람들이 Firebase Authentication을 통해 로그인하면, 각 사용자의 고유 <strong>UID</strong>가 Firebase Authentication에서 생성된다. 이 <strong>UID</strong>를 기준으로 Firestore의 <code>USER</code> Collection 안에 사용자별 Document를 생성하는 방식이다.</p>
<p>즉:</p>
<ul>
<li><code>USER</code>는 Collection.</li>
<li>각 사용자의 <strong>UID</strong>는 <code>USER</code> Collection 안의 Document 이름으로 사용된다.</li>
</ul>
<hr>
<h3><strong>로그인 흐름</strong></h3>
<ol>
<li>사용자가 로그인한다.
<ul>
<li>Firebase Authentication에서 고유한 <strong>UID</strong>를 생성하거나 반환한다.</li>
</ul>
</li>
<li>이 <strong>UID</strong>를 이용해 <code>USER</code> Collection에 사용자 정보를 저장한다.
<ul>
<li>
<p>예를 들어, 사용자가 처음 로그인하면:</p>
<pre><code>USER Collection
 ├── UID_12345 (Document)

</code></pre>
</li>
<li>
<p>기존 사용자라면 해당 <strong>UID</strong>를 Document 이름으로 하여 기존 데이터를 가져온다.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>예제</strong></h3>
<h3><strong>신규 사용자 로그인 시</strong></h3>
<pre><code>USER (Collection)
 ├── UID_12345 (Document)
      ├── LABEL (Collection) 
      ├── PHOTOS (Collection) 

</code></pre>
<h3><strong>기존 사용자 로그인 시</strong></h3>
<ul>
<li>이미 만들어진 <strong>UID</strong> Document에 접근하여 데이터를 읽거나 추가/수정.</li>
</ul>
<hr>
<h3><strong>UID 기반 데이터 분리의 장점</strong></h3>
<ol>
<li><strong>보안</strong>: 각 사용자는 자신의 UID로만 데이터를 관리하므로, 다른 사용자의 데이터에 접근할 수 없다.</li>
<li><strong>확장성</strong>: Firebase에서 자동 생성된 <strong>UID</strong>는 전 세계적으로 유일하므로, 중복될 가능성이 없다.</li>
<li><strong>관리 용이성</strong>: 데이터가 사용자별로 분리되어 있기 때문에 구조적으로 간결하고 이해하기 쉽다.</li>
</ol>
<hr>
<h3><strong>관련 코드 설명</strong></h3>
<p><code>FirebaseRepositoryImpl</code> 클래스:</p>
<pre><code class="language-kotlin">fireStore.collection(&quot;USER&quot;).document(uid).collection(&quot;LABEL&quot;).get()
</code></pre>
<p>이 코드에서 <code>uid</code>는 Firebase Authentication에서 받은 <strong>UID</strong>이며, 해당 사용자의 <code>LABEL</code> 데이터를 가져오는 로직이다.</p>
<p>결론적으로, 로그인할 때마다 Firestore의 <code>USER</code> Collection에 사용자의 <strong>UID</strong> Document가 생성되거나 업데이트된다.</p>
<hr>
<h3>Collection이름이 USER라서 잠시 혼동했다. 그래서 정리했다.</h3>
<p><a href="https://www.notion.so/Firestore-NoSQL-14304a26712d80af97e8c5226c2b3de8?pvs=21">Firestore(NoSQL) 구조 이해하기</a></p>
<hr>
<h3>Firebase Authentication에서 제공하는 사용자 정보</h3>
<p>Firebase <code>auth</code> 객체를 통해 로그인된 사용자 정보를 확인할 수 있다. 대표적으로 다음 정보를 가져올 수 있다:</p>
<h3><strong>사용자 정보</strong></h3>

속성 | 설명 | 예제
-- | -- | --
uid | 사용자 고유 식별자 | "abc123xyz456"
displayName | 사용자의 이름 또는 별명 | "John Doe"
email | 사용자의 이메일 주소 | "johndoe@gmail.com"
photoUrl | 사용자 프로필 사진 URL | "<https://example.com/photo.jpg>"
phoneNumber | 사용자의 전화번호 (SMS 인증 시 제공) | "+1234567890"
providerData | 로그인 제공자 정보 목록 | Google, Facebook, Email 등
isEmailVerified | 이메일이 인증되었는지 여부 | true 또는 false


<hr>
<h3>우리 프로젝트에서 사용할 수 있는 정보</h3>
<h3>1. <strong>프로필 사진 (photoUrl)</strong></h3>
<ul>
<li>Google, Facebook 등의 소셜 로그인 제공자와 통합하면 사용자 프로필 사진을 얻을 수 있다.</li>
<li><code>Firebase.auth.currentUser?.photoUrl</code>로 접근.</li>
</ul>
<h3>2. <strong>이메일 (email)</strong></h3>
<ul>
<li>대부분의 로그인 제공자는 이메일을 반환한다.</li>
<li><code>Firebase.auth.currentUser?.email</code>로 접근.</li>
</ul>
<h3>3. <strong>별명 / 이름 (displayName)</strong></h3>
<ul>
<li>Google 또는 Facebook 로그인 시 사용자 이름(별명)을 반환.</li>
<li><code>Firebase.auth.currentUser?.displayName</code>로 접근.</li>
</ul>
<h3>4. <strong>고유 사용자 ID (uid)</strong></h3>
<ul>
<li>Firebase가 자동으로 생성한 사용자 고유 식별자.</li>
<li>각 사용자의 데이터를 식별하기 위해 활용.</li>
<li><code>Firebase.auth.currentUser?.uid</code>로 접근.</li>
</ul>
<h3>확인 방법</h3>
<p>Firebase Authentication의 현재 사용자 정보는 <code>Firebase.auth.currentUser</code> 객체를 통해 확인할 수 있다.</p>
<h3><strong>사용자 정보 가져오기</strong></h3>
<pre><code class="language-kotlin">import com.google.firebase.auth.ktx.auth
import com.google.firebase.ktx.Firebase

val user = Firebase.auth.currentUser

if (user != null) {
    val uid = user.uid // 사용자 고유 ID
    val name = user.displayName // 사용자 이름 또는 별명
    val email = user.email // 사용자 이메일
    val photoUrl = user.photoUrl // 사용자 프로필 사진 URL

    println(&quot;UID: $uid&quot;)
    println(&quot;이름: $name&quot;)
    println(&quot;이메일: $email&quot;)
    println(&quot;프로필 사진: $photoUrl&quot;)
} else {
    println(&quot;사용자가 로그인되어 있지 않습니다.&quot;)
}

</code></pre>
<h3>Firebase Authentication 데이터 활용</h3>
<ol>
<li><strong>Firestore 데이터베이스와 연동</strong>
<ul>
<li>로그인한 사용자의 UID를 기반으로 Firestore의 사용자 데이터를 관리.</li>
<li>예: <code>firestore.collection(&quot;USER&quot;).document(uid)</code>.</li>
</ul>
</li>
<li><strong>앱 내 프로필 정보 표시</strong>
<ul>
<li>사용자 이름과 프로필 사진을 앱의 UI에 표시.</li>
</ul>
</li>
<li><strong>친구 추가 기능</strong>
<ul>
<li>사용자 이메일이나 UID를 검색하여 친구 추가.</li>
</ul>
</li>
</ol>
<hr>
<h3>로그인해서 진행하려다가 트러블 슈팅</h3>
<p><a href="https://www.notion.so/14304a26712d8047b18bd6a57571a962?pvs=21">로그인 버튼 누르면 실패 에러</a></p>
<hr>
<h1>💡 친구 기능 추가에 따른 NoSQL 구조 개선</h1>
<h2>❓ 의문 사항</h2>
<ol>
<li><strong>Firestore 상태 저장 vs 클라이언트 계산 방식</strong>
<ul>
<li>친구 상태(<code>friend</code>, <code>sent</code>, <code>received</code>)를 클라이언트에서 계산하거나 Firestore에 저장 중 어떤 방식이 유리한가?</li>
<li>현재는 클라이언트에서 계산 중이며, Firestore에 저장하는 방식으로 전환 여부 고려.</li>
</ul>
</li>
<li><strong>Cloud Functions 도입</strong>
<ul>
<li>Firestore 쿼리 비용이 증가함에 따라 서버에서 데이터를 처리하고 반환하는 방식이 더 적합한가?</li>
</ul>
</li>
</ol>
<hr>
<h2><strong>클라이언트 계산 방식 vs Firestore 상태 저장 방식</strong></h2>
<h3><strong>클라이언트 계산 방식</strong></h3>
<ul>
<li><strong>특징</strong>:
<ul>
<li><code>FRIENDS</code>, <code>FRIEND_REQUESTS</code> Collection의 데이터를 가져온 후 클라이언트에서 상태를 계산.</li>
<li>쿼리 호출이 많아질 수 있지만, 상태를 명시적으로 저장하지 않아 데이터 간 일관성 유지가 쉬움.</li>
<li>상태 계산은 클라이언트 로직에 의존.</li>
</ul>
</li>
<li><strong>장점</strong>:
<ul>
<li>데이터 구조가 단순하고 동적인 상태 계산 가능.</li>
<li>Firestore 트랜잭션 관리가 간단.</li>
</ul>
</li>
<li><strong>단점</strong>:
<ul>
<li>쿼리가 많아지고 성능이 저하될 가능성.</li>
<li>클라이언트 코드 복잡도 증가.</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Firestore 상태 저장 방식</strong></h3>
<ul>
<li><strong>특징</strong>:
<ul>
<li>상태 정보(<code>status</code>)를 Firestore에 명시적으로 기록.</li>
<li>클라이언트는 상태 정보를 직접 쿼리로 가져옴.</li>
<li>상태 저장 시 데이터 동기화가 필요. ⇒ 걸리는 부분</li>
</ul>
</li>
<li><strong>장점</strong>:
<ul>
<li>상태를 쿼리로 바로 가져올 수 있어 클라이언트 로직 단순화.</li>
<li>성능 최적화: 불필요한 쿼리를 줄이고 빠른 조회 가능.</li>
</ul>
</li>
<li><strong>단점</strong>:
<ul>
<li>상태 정보 저장 시 데이터 불일치(일관성 문제) 가능성.</li>
<li>상태 변경 시 트랜잭션이나 동기화 로직이 필요.</li>
</ul>
</li>
</ul>
<hr>
<h2><strong>Firestore 상태 저장 방식 예시</strong></h2>
<h3><strong>Firestore 구조</strong></h3>
<pre><code>USER (Collection)
 ├── UID (Document)
 │     ├── displayName: String
 │     ├── email: String
 │     ├── photoUrl: String
 │     ├── FRIENDS (Collection)
 │     │      ├── [Friend UID] (Document)
 │     │           ├── addedAt: Timestamp
 │     │           ├── status: &quot;친구&quot; // 상태 저장
 │     ├── FRIEND_REQUESTS (Collection)
 │     │      ├── [Request UID] (Document)
 │     │           ├── requestedAt: Timestamp
 │     │           ├── status: &quot;대기중&quot; // 상태 저장

</code></pre>
<hr>
<h2><strong>클라이언트 계산 vs 상태 저장 방식의 선택 기준</strong></h2>
<h3><strong>클라이언트 계산 방식을 선택해야 할 경우</strong></h3>
<ul>
<li>프로젝트 초기 단계로 데이터 구조가 간단하고, 동적 상태 계산이 유리할 때.</li>
<li>사용자가 많지 않고, 쿼리 비용이 상대적으로 적은 경우.</li>
</ul>
<h3><strong>Firestore 상태 저장 방식을 선택해야 할 경우</strong></h3>
<ul>
<li>사용자가 많아지고 데이터베이스 쿼리 비용이 증가한 경우.</li>
<li>성능 최적화가 필요하고, 상태 확인 속도가 중요할 때.</li>
<li>상태 계산 로직을 중앙화하여 클라이언트 코드 복잡도를 줄이고 싶을 때.</li>
</ul>
<hr>
<p><strong>커뮤니티 앱에서 상태 저장의 일반적인 방식</strong></p>
<h3><strong>서버에서 상태 저장</strong></h3>
<ul>
<li>서버가 사용자 간 관계(예: 친구, 팔로우, 블록 등)와 요청 상태(예: 친구 요청, 팔로우 요청 등)를 <strong>명시적으로 저장</strong></li>
<li>클라이언트는 서버에서 상태 데이터를 읽어와 화면에 표시하고, 필요한 작업(요청, 수락, 거절 등)을 서버로 요청</li>
</ul>
<h3><strong>왜 서버에서 상태를 저장할까?</strong></h3>
<h3><strong>1. 데이터 일관성 보장</strong></h3>
<ul>
<li>친구 관계나 요청 상태는 <strong>다수의 클라이언트 간</strong>에 공유되는 데이터</li>
<li>상태를 서버에 저장하면 여러 클라이언트에서 같은 데이터를 일관되게 볼 수 있다.</li>
<li>예: A가 B에게 친구 요청을 보냈을 때, A와 B 모두 같은 상태(&quot;대기중&quot;)를 확인.</li>
</ul>
<h3><strong>2. 성능 최적화</strong></h3>
<ul>
<li>클라이언트에서 상태를 계산하면 불필요한 데이터 요청 및 계산 로직이 필요</li>
<li>서버에서 상태를 계산하여 저장하면, 클라이언트가 단순히 저장된 상태를 가져오는 것으로 충분.</li>
<li>예: &quot;친구 목록&quot;, &quot;받은 친구 요청&quot; 등을 빠르게 쿼리 가능.</li>
</ul>
<h3><strong>3. 클라이언트 코드 단순화</strong></h3>
<ul>
<li>상태 관리 로직이 서버에 집중되므로 클라이언트 코드가 단순화</li>
<li>상태 업데이트 로직도 서버에서 처리되어 클라이언트에서 여러 케이스를 처리할 필요가 없음.</li>
<li>예: 친구 요청을 수락하면 서버에서 양쪽 사용자의 친구 목록을 업데이트.</li>
</ul>
<h3><strong>4. 보안 관리</strong></h3>
<ul>
<li>상태 정보를 클라이언트에서 관리하면 악의적인 조작 가능성이 존재</li>
<li>서버에서 상태를 저장하고 변경 작업도 서버에서만 가능하도록 제한하면, 데이터 무결성을 유지</li>
<li>예: 친구 요청 상태를 &quot;친구&quot;로 변경하는 작업을 클라이언트에서 수행하지 않음.</li>
</ul>
<hr>
<h2>💡 의문 해결</h2>
<ol>
<li><strong>Firestore 상태 저장 방식 채택</strong>
<ul>
<li>상태를 명시적으로 저장하여 클라이언트 로직을 단순화.</li>
<li>성능 최적화를 위해 서버에서 상태를 관리하도록 변경 계획.</li>
</ul>
</li>
</ol>
<hr>
<h2>❓ 사용자 생성 및 Firebase Firestore 연결에 대한 고민</h2>
<h2><strong>도윤님께 여쭤본 내용</strong></h2>
<p>도윤님께 여쭤본 결과, 도감에 등록할 때 Firebase와 연결한다고 하셨다. Firestore의 경우 데이터를 확인하고, 내용이 없으면 새로 만들어 쓴다고 한다. 개인적으로 NoSQL 구조가 아직 익숙하지 않아서 어렵게 느껴졌다.</p>
<h2><strong>사용자 생성 관련 고민</strong></h2>
<p>Firebase Authentication을 통해 사용자가 처음 로그인할 때, <code>Firebase.auth.currentUser?.uid</code>로 <code>uid</code>를 가져와야 한다는 점은 이해했다. 하지만 그 <code>uid</code>를 기반으로 Firestore에 <code>USER</code> 컬렉션에 Document를 생성해야 하는 시점이 헷갈렸다.</p>
<h3><strong>고민했던 부분</strong></h3>
<ol>
<li><strong>로그인 직후 생성해야 할까?</strong>
<ul>
<li>사용자가 처음 로그인한 시점에서 <code>uid</code>로 Firestore에 사용자 정보를 바로 만들어야 하는지 고민됐다. 도윤님 말로는 Firestore에 이미 Document가 존재하는지 확인 후 없으면 새로 생성해야 한다고 하셨다. 이 부분이 Firestore에서 데이터를 읽고 확인하는 로직을 작성해야 한다는 의미로 들렸다.</li>
</ul>
</li>
<li><strong>Document 생성 여부 확인 방식</strong>
<ul>
<li>Firestore의 구조를 보면, 컬렉션(<code>USER</code>) 안에 각 사용자의 <code>uid</code>로 된 Document가 존재해야 한다. 따라서 Document를 먼저 조회하고 없으면 생성해야 하는 흐름이 맞다고 생각했다.</li>
<li>&quot;NoSQL은 구조를 미리 정하지 않아도 된다&quot;는 점이 직관적으로 와닿지 않아서 계속 의문이 생겼다.</li>
</ul>
</li>
</ol>
<hr>
<h2><strong>결론</strong></h2>
<p>사용자가 처음 로그인했을 때, 아래와 같은 방식으로 진행해야 한다고 정리했다:</p>
<ol>
<li><strong>Firebase Authentication으로 로그인</strong>
<ul>
<li><code>Firebase.auth.currentUser?.uid</code>로 <code>uid</code>를 가져온다.</li>
</ul>
</li>
<li><strong>Firestore에 사용자 Document 존재 여부 확인</strong>
<ul>
<li><code>USER</code> 컬렉션에서 해당 <code>uid</code>를 조회한다.</li>
</ul>
</li>
<li><strong>Document가 없을 경우 생성</strong>
<ul>
<li>기본 사용자 데이터를 바탕으로 Firestore에 새로운 Document를 추가한다.</li>
</ul>
</li>
</ol>
<h2><strong>느낀 점</strong></h2>
<p>Firestore와 NoSQL 구조를 이해하는 데 시간이 걸릴 것 같다. 도윤님이 관련 문서를 읽으라고 하셨는데, 결국 물어보면서 배우는 게 더 잘 와닿았다. 하지만 문서도 천천히 읽어볼 생각이다. Firestore에서 데이터를 가져오고 관리하는 흐름은 구현하면서 점점 익숙해질 거라고 믿는다.</p>
<hr>
<p><a href="https://www.notion.so/suspend-14404a26712d80e8a676e5867d26be99?pvs=21"><strong>코루틴 스코프와 suspend 함수 호출 문제</strong></a></p>
<h2>로그인 할 때 Firestore에 user 정보 등록 추가</h2>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/7fe59140-2804-41bb-ab05-fb177b167860/image.png" alt="image.png"></p>
<ul>
<li>다른 계정으로 로그인 했을 때 screen 값은 안 바뀌는데 테스트 할 때 필요해서 작업을 진행했다.</li>
</ul>
<p><a href="https://www.notion.so/ViewModel-UI-14304a26712d80c1bb1cf66be21bde7d?pvs=21">마이페이지 ViewModel을 통한 UI 상태 관리</a></p>
<p><a href="https://www.notion.so/Firebase-14404a26712d8025bbfdca65cccdbc01?pvs=21">Firebase 데이터 직렬화 문제 해결</a></p>
<hr>
<h2>💥 id 초기화 문제</h2>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/c087e02a-265f-4d71-85d5-94de4e54b029/image.png" alt="image.png"></p>
<h3>현재 <strong>문제 발생 원인</strong></h3>
<ul>
<li>
<p><code>sendFriendRequest</code> 메서드에서 <code>FirebaseFriendRequest</code>를 생성할 때 <code>id</code> 필드를 초기화하지 않고 있음.</p>
</li>
<li>
<p>따라서 <code>id</code> 필드는 Firestore에 빈 문자열 <code>&quot;&quot;</code>로 저장됨.</p>
</li>
<li>
<p>하지만, 앱에서 <code>document.id</code>를 사용해 데이터를 가져오므로, 앱 로직에서 <code>id</code>는 실제 Firestore 문서 ID를 가져오게 됨</p>
<pre><code class="language-kotlin">override suspend fun getFriendRequests(uid: String): List&lt;FirebaseFriendRequest&gt; {
        return try {
            fireStore.collection(USER)
                .document(uid)
                .collection(FRIEND_REQUESTS)
                .get()
                .await()
                .documents.map { document -&gt;
                    val request = document.toObject(FirebaseFriendRequest::class.java)
                    request?.copy(id = document.id) ?: FirebaseFriendRequest()
                }
        } catch (e: Exception) {
            emptyList()
        }
    }
</code></pre>
</li>
<li>
<p>Firestore에서는 **필드 값으로 저장된 <code>id</code>*와 <strong>문서 ID</strong>가 일치하지 않음.</p>
</li>
</ul>
<h3>해결 방법</h3>
<p><code>sendFriendRequest</code>에서 <code>FirebaseFriendRequest</code>를 생성할 때, <code>id</code> 필드를 명시적으로 <strong>문서 ID와 동일하게 설정</strong></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/7e5e37a4-014c-4ef8-a2e0-1576965687f5/image.png" alt="image.png"></p>
<p>가져올 때도 이제는 document id로 가져오는 연산 제외하고 그대로 가져와도 됨</p>
<pre><code class="language-kotlin">    override suspend fun getFriendRequests(uid: String): List&lt;FirebaseFriendRequest&gt; {
        return fireStore.collection(USER)
            .document(uid)
            .collection(FRIEND_REQUESTS)
            .get()
            .await()
            .toObjects(FirebaseFriendRequest::class.java)
    }
</code></pre>
<hr>
<h3><strong>현재까지 구현된 내용 요약 (2024-11-19-화)</strong></h3>
<hr>
<h3><strong>1. 구현된 기능</strong></h3>
<ol>
<li><strong>친구 요청 보내기</strong>
<ul>
<li>사용자가 다른 사용자에게 친구 요청을 보낼 수 있음.</li>
<li>요청 상태(<code>sent</code>, <code>received</code>)로 각각의 상태를 Firestore에 저장.</li>
</ul>
</li>
<li><strong>친구 요청 수락/거절</strong>
<ul>
<li>요청을 수락하면 서로의 친구 목록에 추가되고 요청 목록에서 삭제.</li>
<li>요청을 거절하면 요청 목록에서 삭제.</li>
</ul>
</li>
<li><strong>친구 목록 보기</strong>
<ul>
<li>Firestore에 저장된 친구 목록을 가져와 확인 가능.</li>
</ul>
</li>
<li><strong>친구 요청 목록 보기</strong>
<ul>
<li>Firestore에서 현재 사용자에게 받은 요청 목록을 가져와 확인 가능.</li>
</ul>
</li>
<li><strong>모든 사용자 보기</strong>
<ul>
<li>Firestore에 저장된 전체 사용자 목록을 가져옴.</li>
</ul>
</li>
<li><strong>데이터 상태 확인</strong>
<ul>
<li>친구 요청, 친구 목록, 요청 상태를 각각 로그로 출력하여 확인 가능.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>2. 해결된 문제</strong></h3>
<ol>
<li><strong>Firebase 데이터 매핑</strong>
<ul>
<li><code>toObjects()</code>로 데이터를 바로 매핑하지 않고, <code>document.id</code>를 <code>id</code> 필드에 추가해 객체에 저장.</li>
<li><code>FirebaseFriend</code>와 <code>FirebaseFriendRequest</code> 클래스에 기본 생성자를 추가하여 매핑 오류 해결.</li>
</ul>
</li>
<li><strong>문자열로 저장된 시간 관리</strong>
<ul>
<li><code>LocalDateTime</code> 대신 문자열(<code>String</code>)로 저장해 Firebase와의 직렬화 문제 해결.</li>
</ul>
</li>
<li><strong>친구 요청 처리 중 상태 오류</strong>
<ul>
<li>수락/거절 시, 상대방의 상태가 잘못 저장되던 문제 해결:
<ul>
<li>요청을 보낸 사용자와 받은 사용자 각각에 올바른 ID를 저장하도록 로직 수정.</li>
</ul>
</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>3. 현재 살펴봐야 하는 문제</strong></h3>
<ol>
<li><strong>동시 친구 요청 처리</strong>
<ul>
<li>두 사용자가 서로 동시에 친구 요청을 보낼 경우:
<ul>
<li>최근 요청만 저장되어 한쪽 요청이 무시됨.</li>
<li>Firebase 트랜잭션에서 요청 상태를 미리 확인하고 중복 요청을 방지하도록 로직 개선 필요.</li>
</ul>
</li>
</ul>
</li>
<li><strong>친구가 된 후에도 친구 요청 가능</strong>
<ul>
<li>이미 친구 관계가 형성된 사용자에게 친구 요청을 보낼 수 있음.</li>
<li><strong>UI에서 버튼 활성화 조건</strong>을 추가하여 이미 친구인 사용자에게는 요청 버튼을 비활성화하도록 처리해야 함.</li>
</ul>
</li>
<li><strong>사용자 상태 표시</strong>
<ul>
<li>사용자 목록을 볼 때, 각 사용자의 상태(친구, 요청 보냄, 요청 받음, 상태 없음)를 함께 보여주는 기능 필요.</li>
<li>사용자 데이터를 가져올 때, 친구 목록과 요청 목록을 병합하여 상태를 판단하는 로직이 추가되어야 함.</li>
</ul>
</li>
<li><strong>에러 처리 개선</strong>
<ul>
<li>Firebase와 통신 실패 시 로그만 출력되고 있어, 사용자에게 명확한 에러 메시지 표시 필요.</li>
<li>네트워크 오류 시 적절한 리트라이(retry) 로직 추가 고려.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>4. 앞으로 추가 구현해야 할 기능</strong></h3>
<ol>
<li><strong>UI와 상태 통합</strong>
<ul>
<li>현재 구현된 Firebase 연동 로직을 기반으로, 친구 요청, 수락/거절, 목록 확인 기능을 UI와 연결.</li>
<li>사용자 상태에 따라 UI의 버튼 활성화/비활성화 처리.</li>
</ul>
</li>
<li><strong>추가 상태 처리</strong>
<ul>
<li>친구 요청 상태가 <code>sent</code> 또는 <code>received</code>일 때, 요청 목록에 추가 표시.</li>
<li>친구 관계인 경우 친구 목록에서만 표시되도록 로직 구현.</li>
</ul>
</li>
<li><strong>테스트 시나리오 확장</strong>
<ul>
<li>동시 요청 처리, 요청 취소, 잘못된 데이터 처리 등 다양한 상황을 테스트하여 로직 안정성 확보.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>현재 상태</strong></h3>
<ul>
<li>기본적인 친구 요청, 수락/거절, 목록 가져오기 기능은 구현 완료.</li>
<li>UI와 상태 통합, 에러 처리 및 동시 요청 문제 해결을 통해 기능 완성도를 높여야 함.</li>
</ul>
<hr>
<h1>2024-11-20-수</h1>
<hr>
<h1><strong>Firestore 데이터 처리와 Cloud Functions 고민</strong></h1>
<hr>
<h2><strong>현재 상황</strong></h2>
<ul>
<li><strong>Firestore 쿼리 작업</strong>: 현재 Android에서 Firestore 쿼리를 활용해 <code>Repository</code>에서 데이터를 가져오는 방식으로 구현 중이다.</li>
<li><strong>Cloud Functions 발견</strong>: Firebase Cloud Functions를 통해 API를 만들 수 있다는 것을 알게 되었으나, Node.js 기반으로 TypeScript와 JavaScript를 사용해야 하는 점이 부담이 됨.</li>
</ul>
<hr>
<h2><strong>결론</strong></h2>
<ul>
<li><strong>현재 방식</strong>: Firestore <strong>쿼리</strong>를 통해 데이터를 처리하며 진행.</li>
<li><strong>추후 변경 가능성</strong>: Firebase Cloud Functions를 활용한 API 방식은 나중에 작업할 수 있도록 주말 이후로 검토 예정.</li>
<li><strong>당장의 작업 방향</strong>: Firestore 쿼리를 적절히 작성해 필요한 데이터를 처리하는 방식 유지.</li>
</ul>
<p>이로써 현재 구조에서는 Firestore 쿼리를 최대한 활용하여 진행하는 것이 효율적이다. Cloud Functions는 추가적인 작업으로 고려할 예정이다.</p>
<hr>
<h1>진행 상황 점검</h1>
<p><a href="https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/cbec8330-d3f0-4073-8b57-34adb4ec276e/%EC%B9%9C%EA%B5%AC_%EA%B8%B0%EB%8A%A5_%ED%85%8C%EC%8A%A4%ED%8A%B8.webm">친구 기능 테스트.webm</a></p>
<ul>
<li>getAllUsersInfo에서 uid 기준으로 friendStatus 처리 로직 수정
<ul>
<li>친구 요청 상태를 &quot;sent&quot;와 &quot;received&quot;로 구분하여 UI에서 적절히 표시 가능하도록 개선</li>
<li>친구 관계 확인 및 상태 업데이트 로직 추가</li>
</ul>
</li>
<li>FriendTestScreen 버튼 2열 레이아웃으로 개선
<ul>
<li>버튼 그룹이 화면을 가리지 않도록 수정</li>
</ul>
</li>
<li>UI에서 사용자 상태별 정보 표시 로직 추가
<ul>
<li>&quot;sent&quot;, &quot;received&quot;, &quot;friend&quot;, &quot;normal&quot; 상태에 따라 화면에 반영</li>
</ul>
</li>
</ul>
<hr>
<h1>UI에 필요한 데이터 추가해서 구조 수정</h1>
<p><a href="https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/dc3e55d7-c035-497c-8f45-a7cb94283c65/%ED%85%8C%EC%8A%A4%ED%8A%B8.mp4">테스트.mp4</a></p>
<h3>이후 진행해야 하는 것</h3>
<ul>
<li>검색 기능은 안되어 있음 전체 보기로 되어 있음 ⇒ 검색 구현</li>
<li>버튼 누르고서 바로 UI 업데이트 되지는 않음 ⇒ UI 제어 필요</li>
<li>서로 동시에 친구 요청을 보낼 경우도 처리 필요: 트랜잭션 활용해보기</li>
</ul>
<hr>
<!-- notionvc: 58084af7-2ab0-4d75-b72e-2490334dc0db --><!--EndFragment-->
</body>
</html># ✅ 진행한 기능

## 1. Firebase Firestore 구조 설계

- **목적**: 친구 요청, 친구 목록, 요청 상태 등을 관리하기 위해 NoSQL 기반 데이터베이스 구조 설계.
- **구조**:
    
    ```arduino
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
    

## 2. Firestore 데이터 초기화 및 더미 데이터 생성

- 테스트 환경 구축을 위해 Firestore에 더미 데이터를 생성.
- `FriendTestScreen` 에서 `FriendViewModel` 테스트 진행.

## 3. 친구 관련 기능

**1. 친구 요청 보내기 (`sendFriendRequest`)**

- 특정 사용자에게 친구 요청을 보낸다.
- 요청자와 대상자의 요청 데이터를 각각 생성하여 Firestore 트랜잭션으로 저장.

**2. 친구 요청 수락하기 (`acceptFriendRequest`)**

- 받은 친구 요청을 수락하여 친구 관계를 형성한다.
- Firestore 트랜잭션으로 다음 작업 수행:
    1. 요청자와 대상자의 친구 리스트에 데이터 추가.
    2. 양쪽의 요청 상태 제거.

**3. 친구 요청 거절하기 (`rejectFriendRequest`)**

- 받은 친구 요청을 거절한다.
- Firestore 트랜잭션으로 양쪽의 요청 상태를 삭제.

**4. 친구 리스트 조회 (`getFriends`)**

- 현재 사용자의 친구 리스트를 반환한다.
- Firestore에서 친구 데이터를 가져와 `FirebaseFriend` 객체로 직렬화.

**5. 받은 친구 요청 조회 (`getFriendRequests`)**

- 현재 사용자가 받은 모든 친구 요청 데이터를 반환한다.
- Firestore에서 데이터를 가져와 `FirebaseFriendRequest` 객체로 매핑.

**6. 받은 친구 요청 중 `RECEIVED` 상태 조회 (`getReceivedFriendRequests`)**

- 받은 친구 요청 중 상태가 `RECEIVED`인 요청만 반환한다.
- Firestore에서 요청 데이터를 가져와 필터링 처리.

**7. 모든 사용자 정보와 친구 상태 조회 (`getAllUsersInfo`)**

- Firestore에 저장된 모든 사용자 데이터를 가져오며, 현재 사용자와의 친구 상태를 반환.
- 상태 종류:
    - `NORMAL`: 친구 아님.
    - `SENT`: 내가 친구 요청 보냄.
    - `RECEIVED`: 내가 친구 요청 받음.
    - `FRIEND`: 친구 관계.

# 💡문제 해결 과정 기록

## 프로젝트 구조 파악 및 Firebase NoSQL 파악

- 친구 추가 기능 진행 전 현재 프로젝트 구조와 NoSQL를 파악했다. 어떻게 구조를 짜야할지 생각해보기 위함이다.
- [[프로젝트의 전체 구조 분석](https://www.notion.so/14304a26712d80ba9d07c7da674502a1?pvs=21)](https://www.notion.so/14304a26712d80ba9d07c7da674502a1?pvs=21)

---

### 현재 Firebase Firestore 구조

```
USER (Collection)
 ├── UID (Document)
 │     ├── LABEL (Collection)
 │     │      ├── [Label Name] (Document)
 │     │      │      ├── BackgroundColor: String
 │     │      │      ├── Thumbnail: String
 │     ├── PHOTOS (Collection)
 │     │      ├── [Image File Name] (Document)
 │     │      │      ├── uri: String
 │     │      │      ├── filename: String
 │     │      │      ├── label: String
 │     │      │      ├── latitude: Double
 │     │      │      ├── longitude: Double
 │     │      │      ├── description: String
 │     │      │      ├── datetime: LocalDateTime

```

---

### **각 요소 설명**

1. **USER Collection**:
    - 사용자 정보를 관리하는 최상위 컬렉션
    - 각 사용자는 **UID**(고유 식별자)를 문서 이름으로 사용
2. **LABEL Collection**:
    - UID 하위에 존재하며, 사용자별 라벨 데이터를 관리
    - 각 문서는 라벨 이름을 키로 가지며, 라벨의 색상(`BackgroundColor`)과 썸네일(`Thumbnail`) 데이터를 저장
3. **PHOTOS Collection**:
    - UID 하위에 존재하며, 사용자가 업로드한 사진 데이터를 관리
    - 각 문서는 파일 이름을 키로 가지며, 사진의 URI, 파일명, 라벨 정보, 위치, 설명, 그리고 날짜 데이터를 저장

---

### **시각화된 다이어그램**

```
USER (Collection)
  ├── UID_1 (Document)
  │     ├── LABEL (Collection)
  │     │      ├── "Nature" (Document)
  │     │      │      ├── BackgroundColor: "#00FF00"
  │     │      │      ├── Thumbnail: "<https://example.com/thumbnail.jpg>"
  │     │      ├── "Urban" (Document)
  │     │             ├── BackgroundColor: "#FF5733"
  │     │             ├── Thumbnail: "<https://example.com/urban_thumbnail.jpg>"
  │     ├── PHOTOS (Collection)
  │     │      ├── "photo_001.jpg" (Document)
  │     │      │      ├── uri: "<https://example.com/photo_001.jpg>"
  │     │      │      ├── filename: "photo_001.jpg"
  │     │      │      ├── label: "Nature"
  │     │      │      ├── latitude: 37.7749
  │     │      │      ├── longitude: -122.4194
  │     │      │      ├── description: "A beautiful forest"
  │     │      │      ├── datetime: "2024-11-19T12:34:56"
  │     │      ├── "photo_002.jpg" (Document)
  │     │             ├── uri: "<https://example.com/photo_002.jpg>"
  │     │             ├── filename: "photo_002.jpg"
  │     │             ├── label: "Urban"
  │     │             ├── latitude: 40.7128
  │     │             ├── longitude: -74.0060
  │     │             ├── description: "A bustling city street"
  │     │             ├── datetime: "2024-11-20T08:00:00"

```

---

### **확장 계획**

이 구조를 기반으로 친구 추가 및 관리 기능을 위해 다음과 같은 컬렉션/문서를 추가해볼 계획이다.

1. **FRIENDS Collection**:
    - 친구 목록과 상태 정보를 관리하는 추가 컬렉션.
2. **NOTIFICATIONS Collection**:
    - 친구 요청 등의 알림 데이터를 관리하는 추가 컬렉션.

---

# ❓ 로그인하면 UID가 어떻게 되는가?

사람들이 Firebase Authentication을 통해 로그인하면, 각 사용자의 고유 **UID**가 Firebase Authentication에서 생성된다. 이 **UID**를 기준으로 Firestore의 `USER` Collection 안에 사용자별 Document를 생성하는 방식이다.

즉:

- `USER`는 Collection.
- 각 사용자의 **UID**는 `USER` Collection 안의 Document 이름으로 사용된다.

---

### **로그인 흐름**

1. 사용자가 로그인한다.
    - Firebase Authentication에서 고유한 **UID**를 생성하거나 반환한다.
2. 이 **UID**를 이용해 `USER` Collection에 사용자 정보를 저장한다.
    - 예를 들어, 사용자가 처음 로그인하면:
        
        ```
        USER Collection
         ├── UID_12345 (Document)
        
        ```
        
    - 기존 사용자라면 해당 **UID**를 Document 이름으로 하여 기존 데이터를 가져온다.

---

### **예제**

### **신규 사용자 로그인 시**

```
USER (Collection)
 ├── UID_12345 (Document)
      ├── LABEL (Collection) 
      ├── PHOTOS (Collection) 

```

### **기존 사용자 로그인 시**

- 이미 만들어진 **UID** Document에 접근하여 데이터를 읽거나 추가/수정.

---

### **UID 기반 데이터 분리의 장점**

1. **보안**: 각 사용자는 자신의 UID로만 데이터를 관리하므로, 다른 사용자의 데이터에 접근할 수 없다.
2. **확장성**: Firebase에서 자동 생성된 **UID**는 전 세계적으로 유일하므로, 중복될 가능성이 없다.
3. **관리 용이성**: 데이터가 사용자별로 분리되어 있기 때문에 구조적으로 간결하고 이해하기 쉽다.

---

### **관련 코드 설명**

`FirebaseRepositoryImpl` 클래스:

```kotlin
fireStore.collection("USER").document(uid).collection("LABEL").get()
```

이 코드에서 `uid`는 Firebase Authentication에서 받은 **UID**이며, 해당 사용자의 `LABEL` 데이터를 가져오는 로직이다.

결론적으로, 로그인할 때마다 Firestore의 `USER` Collection에 사용자의 **UID** Document가 생성되거나 업데이트된다.

---

### Collection이름이 USER라서 잠시 혼동했다. 그래서 정리했다.

[[Firestore(NoSQL) 구조 이해하기](https://www.notion.so/Firestore-NoSQL-14304a26712d80af97e8c5226c2b3de8?pvs=21)](https://www.notion.so/Firestore-NoSQL-14304a26712d80af97e8c5226c2b3de8?pvs=21) 

---

### Firebase Authentication에서 제공하는 사용자 정보

Firebase `auth` 객체를 통해 로그인된 사용자 정보를 확인할 수 있다. 대표적으로 다음 정보를 가져올 수 있다:

### **사용자 정보**

| **속성** | **설명** | **예제** |
| --- | --- | --- |
| `uid` | 사용자 고유 식별자 | `"abc123xyz456"` |
| `displayName` | 사용자의 이름 또는 별명 | `"John Doe"` |
| `email` | 사용자의 이메일 주소 | `"johndoe@gmail.com"` |
| `photoUrl` | 사용자 프로필 사진 URL | `"https://example.com/photo.jpg"` |
| `phoneNumber` | 사용자의 전화번호 (SMS 인증 시 제공) | `"+1234567890"` |
| `providerData` | 로그인 제공자 정보 목록 | Google, Facebook, Email 등 |
| `isEmailVerified` | 이메일이 인증되었는지 여부 | `true` 또는 `false`  |

---

### 우리 프로젝트에서 사용할 수 있는 정보

### 1. **프로필 사진 (photoUrl)**

- Google, Facebook 등의 소셜 로그인 제공자와 통합하면 사용자 프로필 사진을 얻을 수 있다.
- `Firebase.auth.currentUser?.photoUrl`로 접근.

### 2. **이메일 (email)**

- 대부분의 로그인 제공자는 이메일을 반환한다.
- `Firebase.auth.currentUser?.email`로 접근.

### 3. **별명 / 이름 (displayName)**

- Google 또는 Facebook 로그인 시 사용자 이름(별명)을 반환.
- `Firebase.auth.currentUser?.displayName`로 접근.

### 4. **고유 사용자 ID (uid)**

- Firebase가 자동으로 생성한 사용자 고유 식별자.
- 각 사용자의 데이터를 식별하기 위해 활용.
- `Firebase.auth.currentUser?.uid`로 접근.

### 확인 방법

Firebase Authentication의 현재 사용자 정보는 `Firebase.auth.currentUser` 객체를 통해 확인할 수 있다.

### **사용자 정보 가져오기**

```kotlin
import com.google.firebase.auth.ktx.auth
import com.google.firebase.ktx.Firebase

val user = Firebase.auth.currentUser

if (user != null) {
    val uid = user.uid // 사용자 고유 ID
    val name = user.displayName // 사용자 이름 또는 별명
    val email = user.email // 사용자 이메일
    val photoUrl = user.photoUrl // 사용자 프로필 사진 URL

    println("UID: $uid")
    println("이름: $name")
    println("이메일: $email")
    println("프로필 사진: $photoUrl")
} else {
    println("사용자가 로그인되어 있지 않습니다.")
}

```

### Firebase Authentication 데이터 활용

1. **Firestore 데이터베이스와 연동**
    - 로그인한 사용자의 UID를 기반으로 Firestore의 사용자 데이터를 관리.
    - 예: `firestore.collection("USER").document(uid)`.
2. **앱 내 프로필 정보 표시**
    - 사용자 이름과 프로필 사진을 앱의 UI에 표시.
3. **친구 추가 기능**
    - 사용자 이메일이나 UID를 검색하여 친구 추가.

---

### 로그인해서 진행하려다가 트러블 슈팅

[[로그인 버튼 누르면 실패 에러](https://www.notion.so/14304a26712d8047b18bd6a57571a962?pvs=21)](https://www.notion.so/14304a26712d8047b18bd6a57571a962?pvs=21) 

---

# 💡 친구 기능 추가에 따른 NoSQL 구조 개선

## ❓ 의문 사항

1. **Firestore 상태 저장 vs 클라이언트 계산 방식**
    - 친구 상태(`friend`, `sent`, `received`)를 클라이언트에서 계산하거나 Firestore에 저장 중 어떤 방식이 유리한가?
    - 현재는 클라이언트에서 계산 중이며, Firestore에 저장하는 방식으로 전환 여부 고려.
2. **Cloud Functions 도입**
    - Firestore 쿼리 비용이 증가함에 따라 서버에서 데이터를 처리하고 반환하는 방식이 더 적합한가?

---

## **클라이언트 계산 방식 vs Firestore 상태 저장 방식**

### **클라이언트 계산 방식**

- **특징**:
    - `FRIENDS`, `FRIEND_REQUESTS` Collection의 데이터를 가져온 후 클라이언트에서 상태를 계산.
    - 쿼리 호출이 많아질 수 있지만, 상태를 명시적으로 저장하지 않아 데이터 간 일관성 유지가 쉬움.
    - 상태 계산은 클라이언트 로직에 의존.
- **장점**:
    - 데이터 구조가 단순하고 동적인 상태 계산 가능.
    - Firestore 트랜잭션 관리가 간단.
- **단점**:
    - 쿼리가 많아지고 성능이 저하될 가능성.
    - 클라이언트 코드 복잡도 증가.

---

### **Firestore 상태 저장 방식**

- **특징**:
    - 상태 정보(`status`)를 Firestore에 명시적으로 기록.
    - 클라이언트는 상태 정보를 직접 쿼리로 가져옴.
    - 상태 저장 시 데이터 동기화가 필요. ⇒ 걸리는 부분
- **장점**:
    - 상태를 쿼리로 바로 가져올 수 있어 클라이언트 로직 단순화.
    - 성능 최적화: 불필요한 쿼리를 줄이고 빠른 조회 가능.
- **단점**:
    - 상태 정보 저장 시 데이터 불일치(일관성 문제) 가능성.
    - 상태 변경 시 트랜잭션이나 동기화 로직이 필요.

---

## **Firestore 상태 저장 방식 예시**

### **Firestore 구조**

```
USER (Collection)
 ├── UID (Document)
 │     ├── displayName: String
 │     ├── email: String
 │     ├── photoUrl: String
 │     ├── FRIENDS (Collection)
 │     │      ├── [Friend UID] (Document)
 │     │           ├── addedAt: Timestamp
 │     │           ├── status: "친구" // 상태 저장
 │     ├── FRIEND_REQUESTS (Collection)
 │     │      ├── [Request UID] (Document)
 │     │           ├── requestedAt: Timestamp
 │     │           ├── status: "대기중" // 상태 저장

```

---

## **클라이언트 계산 vs 상태 저장 방식의 선택 기준**

### **클라이언트 계산 방식을 선택해야 할 경우**

- 프로젝트 초기 단계로 데이터 구조가 간단하고, 동적 상태 계산이 유리할 때.
- 사용자가 많지 않고, 쿼리 비용이 상대적으로 적은 경우.

### **Firestore 상태 저장 방식을 선택해야 할 경우**

- 사용자가 많아지고 데이터베이스 쿼리 비용이 증가한 경우.
- 성능 최적화가 필요하고, 상태 확인 속도가 중요할 때.
- 상태 계산 로직을 중앙화하여 클라이언트 코드 복잡도를 줄이고 싶을 때.

---

**커뮤니티 앱에서 상태 저장의 일반적인 방식**

### **서버에서 상태 저장**

- 서버가 사용자 간 관계(예: 친구, 팔로우, 블록 등)와 요청 상태(예: 친구 요청, 팔로우 요청 등)를 **명시적으로 저장**
- 클라이언트는 서버에서 상태 데이터를 읽어와 화면에 표시하고, 필요한 작업(요청, 수락, 거절 등)을 서버로 요청

### **왜 서버에서 상태를 저장할까?**

### **1. 데이터 일관성 보장**

- 친구 관계나 요청 상태는 **다수의 클라이언트 간**에 공유되는 데이터
- 상태를 서버에 저장하면 여러 클라이언트에서 같은 데이터를 일관되게 볼 수 있다.
- 예: A가 B에게 친구 요청을 보냈을 때, A와 B 모두 같은 상태("대기중")를 확인.

### **2. 성능 최적화**

- 클라이언트에서 상태를 계산하면 불필요한 데이터 요청 및 계산 로직이 필요
- 서버에서 상태를 계산하여 저장하면, 클라이언트가 단순히 저장된 상태를 가져오는 것으로 충분.
- 예: "친구 목록", "받은 친구 요청" 등을 빠르게 쿼리 가능.

### **3. 클라이언트 코드 단순화**

- 상태 관리 로직이 서버에 집중되므로 클라이언트 코드가 단순화
- 상태 업데이트 로직도 서버에서 처리되어 클라이언트에서 여러 케이스를 처리할 필요가 없음.
- 예: 친구 요청을 수락하면 서버에서 양쪽 사용자의 친구 목록을 업데이트.

### **4. 보안 관리**

- 상태 정보를 클라이언트에서 관리하면 악의적인 조작 가능성이 존재
- 서버에서 상태를 저장하고 변경 작업도 서버에서만 가능하도록 제한하면, 데이터 무결성을 유지
- 예: 친구 요청 상태를 "친구"로 변경하는 작업을 클라이언트에서 수행하지 않음.

---

## 💡 의문 해결

1. **Firestore 상태 저장 방식 채택**
    - 상태를 명시적으로 저장하여 클라이언트 로직을 단순화.
    - 성능 최적화를 위해 서버에서 상태를 관리하도록 변경 계획.

---

## ❓ 사용자 생성 및 Firebase Firestore 연결에 대한 고민

## **도윤님께 여쭤본 내용**

도윤님께 여쭤본 결과, 도감에 등록할 때 Firebase와 연결한다고 하셨다. Firestore의 경우 데이터를 확인하고, 내용이 없으면 새로 만들어 쓴다고 한다. 개인적으로 NoSQL 구조가 아직 익숙하지 않아서 어렵게 느껴졌다. 

## **사용자 생성 관련 고민**

Firebase Authentication을 통해 사용자가 처음 로그인할 때, `Firebase.auth.currentUser?.uid`로 `uid`를 가져와야 한다는 점은 이해했다. 하지만 그 `uid`를 기반으로 Firestore에 `USER` 컬렉션에 Document를 생성해야 하는 시점이 헷갈렸다.

### **고민했던 부분**

1. **로그인 직후 생성해야 할까?**
    - 사용자가 처음 로그인한 시점에서 `uid`로 Firestore에 사용자 정보를 바로 만들어야 하는지 고민됐다. 도윤님 말로는 Firestore에 이미 Document가 존재하는지 확인 후 없으면 새로 생성해야 한다고 하셨다. 이 부분이 Firestore에서 데이터를 읽고 확인하는 로직을 작성해야 한다는 의미로 들렸다.
2. **Document 생성 여부 확인 방식**
    - Firestore의 구조를 보면, 컬렉션(`USER`) 안에 각 사용자의 `uid`로 된 Document가 존재해야 한다. 따라서 Document를 먼저 조회하고 없으면 생성해야 하는 흐름이 맞다고 생각했다.
    - "NoSQL은 구조를 미리 정하지 않아도 된다"는 점이 직관적으로 와닿지 않아서 계속 의문이 생겼다.

---

## **결론**

사용자가 처음 로그인했을 때, 아래와 같은 방식으로 진행해야 한다고 정리했다:

1. **Firebase Authentication으로 로그인**
    - `Firebase.auth.currentUser?.uid`로 `uid`를 가져온다.
2. **Firestore에 사용자 Document 존재 여부 확인**
    - `USER` 컬렉션에서 해당 `uid`를 조회한다.
3. **Document가 없을 경우 생성**
    - 기본 사용자 데이터를 바탕으로 Firestore에 새로운 Document를 추가한다.

## **느낀 점**

Firestore와 NoSQL 구조를 이해하는 데 시간이 걸릴 것 같다. 도윤님이 관련 문서를 읽으라고 하셨는데, 결국 물어보면서 배우는 게 더 잘 와닿았다. 하지만 문서도 천천히 읽어볼 생각이다. Firestore에서 데이터를 가져오고 관리하는 흐름은 구현하면서 점점 익숙해질 거라고 믿는다.

---

[**[코루틴 스코프와 suspend 함수 호출 문제](https://www.notion.so/suspend-14404a26712d80e8a676e5867d26be99?pvs=21)**](https://www.notion.so/suspend-14404a26712d80e8a676e5867d26be99?pvs=21) 

## 로그인 할 때 Firestore에 user 정보 등록 추가

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/7fe59140-2804-41bb-ab05-fb177b167860/image.png)

- 다른 계정으로 로그인 했을 때 screen 값은 안 바뀌는데 테스트 할 때 필요해서 작업을 진행했다.

[[마이페이지 ViewModel을 통한 UI 상태 관리](https://www.notion.so/ViewModel-UI-14304a26712d80c1bb1cf66be21bde7d?pvs=21)](https://www.notion.so/ViewModel-UI-14304a26712d80c1bb1cf66be21bde7d?pvs=21) 

[[Firebase 데이터 직렬화 문제 해결](https://www.notion.so/Firebase-14404a26712d8025bbfdca65cccdbc01?pvs=21)](https://www.notion.so/Firebase-14404a26712d8025bbfdca65cccdbc01?pvs=21) 

---

## 💥 id 초기화 문제

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/c087e02a-265f-4d71-85d5-94de4e54b029/image.png)

### 현재 **문제 발생 원인**

- `sendFriendRequest` 메서드에서 `FirebaseFriendRequest`를 생성할 때 `id` 필드를 초기화하지 않고 있음.
- 따라서 `id` 필드는 Firestore에 빈 문자열 `""`로 저장됨.
- 하지만, 앱에서 `document.id`를 사용해 데이터를 가져오므로, 앱 로직에서 `id`는 실제 Firestore 문서 ID를 가져오게 됨
    
    ```kotlin
    override suspend fun getFriendRequests(uid: String): List<FirebaseFriendRequest> {
            return try {
                fireStore.collection(USER)
                    .document(uid)
                    .collection(FRIEND_REQUESTS)
                    .get()
                    .await()
                    .documents.map { document ->
                        val request = document.toObject(FirebaseFriendRequest::class.java)
                        request?.copy(id = document.id) ?: FirebaseFriendRequest()
                    }
            } catch (e: Exception) {
                emptyList()
            }
        }
    ```
    
- Firestore에서는 **필드 값으로 저장된 `id`*와 **문서 ID**가 일치하지 않음.

### 해결 방법

`sendFriendRequest`에서 `FirebaseFriendRequest`를 생성할 때, `id` 필드를 명시적으로 **문서 ID와 동일하게 설정**

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/7e5e37a4-014c-4ef8-a2e0-1576965687f5/image.png)

가져올 때도 이제는 document id로 가져오는 연산 제외하고 그대로 가져와도 됨

```kotlin
    override suspend fun getFriendRequests(uid: String): List<FirebaseFriendRequest> {
        return fireStore.collection(USER)
            .document(uid)
            .collection(FRIEND_REQUESTS)
            .get()
            .await()
            .toObjects(FirebaseFriendRequest::class.java)
    }
```

---

### **현재까지 구현된 내용 요약 (2024-11-19-화)**

---

### **1. 구현된 기능**

1. **친구 요청 보내기**
    - 사용자가 다른 사용자에게 친구 요청을 보낼 수 있음.
    - 요청 상태(`sent`, `received`)로 각각의 상태를 Firestore에 저장.
2. **친구 요청 수락/거절**
    - 요청을 수락하면 서로의 친구 목록에 추가되고 요청 목록에서 삭제.
    - 요청을 거절하면 요청 목록에서 삭제.
3. **친구 목록 보기**
    - Firestore에 저장된 친구 목록을 가져와 확인 가능.
4. **친구 요청 목록 보기**
    - Firestore에서 현재 사용자에게 받은 요청 목록을 가져와 확인 가능.
5. **모든 사용자 보기**
    - Firestore에 저장된 전체 사용자 목록을 가져옴.
6. **데이터 상태 확인**
    - 친구 요청, 친구 목록, 요청 상태를 각각 로그로 출력하여 확인 가능.

---

### **2. 해결된 문제**

1. **Firebase 데이터 매핑**
    - `toObjects()`로 데이터를 바로 매핑하지 않고, `document.id`를 `id` 필드에 추가해 객체에 저장.
    - `FirebaseFriend`와 `FirebaseFriendRequest` 클래스에 기본 생성자를 추가하여 매핑 오류 해결.
2. **문자열로 저장된 시간 관리**
    - `LocalDateTime` 대신 문자열(`String`)로 저장해 Firebase와의 직렬화 문제 해결.
3. **친구 요청 처리 중 상태 오류**
    - 수락/거절 시, 상대방의 상태가 잘못 저장되던 문제 해결:
        - 요청을 보낸 사용자와 받은 사용자 각각에 올바른 ID를 저장하도록 로직 수정.

---

### **3. 현재 살펴봐야 하는 문제**

1. **동시 친구 요청 처리**
    - 두 사용자가 서로 동시에 친구 요청을 보낼 경우:
        - 최근 요청만 저장되어 한쪽 요청이 무시됨.
        - Firebase 트랜잭션에서 요청 상태를 미리 확인하고 중복 요청을 방지하도록 로직 개선 필요.
2. **친구가 된 후에도 친구 요청 가능**
    - 이미 친구 관계가 형성된 사용자에게 친구 요청을 보낼 수 있음.
    - **UI에서 버튼 활성화 조건**을 추가하여 이미 친구인 사용자에게는 요청 버튼을 비활성화하도록 처리해야 함.
3. **사용자 상태 표시**
    - 사용자 목록을 볼 때, 각 사용자의 상태(친구, 요청 보냄, 요청 받음, 상태 없음)를 함께 보여주는 기능 필요.
    - 사용자 데이터를 가져올 때, 친구 목록과 요청 목록을 병합하여 상태를 판단하는 로직이 추가되어야 함.
4. **에러 처리 개선**
    - Firebase와 통신 실패 시 로그만 출력되고 있어, 사용자에게 명확한 에러 메시지 표시 필요.
    - 네트워크 오류 시 적절한 리트라이(retry) 로직 추가 고려.

---

### **4. 앞으로 추가 구현해야 할 기능**

1. **UI와 상태 통합**
    - 현재 구현된 Firebase 연동 로직을 기반으로, 친구 요청, 수락/거절, 목록 확인 기능을 UI와 연결.
    - 사용자 상태에 따라 UI의 버튼 활성화/비활성화 처리.
2. **추가 상태 처리**
    - 친구 요청 상태가 `sent` 또는 `received`일 때, 요청 목록에 추가 표시.
    - 친구 관계인 경우 친구 목록에서만 표시되도록 로직 구현.
3. **테스트 시나리오 확장**
    - 동시 요청 처리, 요청 취소, 잘못된 데이터 처리 등 다양한 상황을 테스트하여 로직 안정성 확보.

---

### **현재 상태**

- 기본적인 친구 요청, 수락/거절, 목록 가져오기 기능은 구현 완료.
- UI와 상태 통합, 에러 처리 및 동시 요청 문제 해결을 통해 기능 완성도를 높여야 함.

---

# 2024-11-20-수

---

# **Firestore 데이터 처리와 Cloud Functions 고민**

---

## **현재 상황**

- **Firestore 쿼리 작업**: 현재 Android에서 Firestore 쿼리를 활용해 `Repository`에서 데이터를 가져오는 방식으로 구현 중이다.
- **Cloud Functions 발견**: Firebase Cloud Functions를 통해 API를 만들 수 있다는 것을 알게 되었으나, Node.js 기반으로 TypeScript와 JavaScript를 사용해야 하는 점이 부담이 됨.

---

## **결론**

- **현재 방식**: Firestore **쿼리**를 통해 데이터를 처리하며 진행.
- **추후 변경 가능성**: Firebase Cloud Functions를 활용한 API 방식은 나중에 작업할 수 있도록 주말 이후로 검토 예정.
- **당장의 작업 방향**: Firestore 쿼리를 적절히 작성해 필요한 데이터를 처리하는 방식 유지.

이로써 현재 구조에서는 Firestore 쿼리를 최대한 활용하여 진행하는 것이 효율적이다. Cloud Functions는 추가적인 작업으로 고려할 예정이다.

---

# 진행 상황 점검

[[친구 기능 테스트.webm](https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/cbec8330-d3f0-4073-8b57-34adb4ec276e/%EC%B9%9C%EA%B5%AC_%EA%B8%B0%EB%8A%A5_%ED%85%8C%EC%8A%A4%ED%8A%B8.webm)](https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/cbec8330-d3f0-4073-8b57-34adb4ec276e/%EC%B9%9C%EA%B5%AC_%EA%B8%B0%EB%8A%A5_%ED%85%8C%EC%8A%A4%ED%8A%B8.webm)

- getAllUsersInfo에서 uid 기준으로 friendStatus 처리 로직 수정
    - 친구 요청 상태를 "sent"와 "received"로 구분하여 UI에서 적절히 표시 가능하도록 개선
    - 친구 관계 확인 및 상태 업데이트 로직 추가
- FriendTestScreen 버튼 2열 레이아웃으로 개선
    - 버튼 그룹이 화면을 가리지 않도록 수정
- UI에서 사용자 상태별 정보 표시 로직 추가
    - "sent", "received", "friend", "normal" 상태에 따라 화면에 반영

---

# UI에 필요한 데이터 추가해서 구조 수정

[[테스트.mp4](https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/dc3e55d7-c035-497c-8f45-a7cb94283c65/%ED%85%8C%EC%8A%A4%ED%8A%B8.mp4)](https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/dc3e55d7-c035-497c-8f45-a7cb94283c65/%ED%85%8C%EC%8A%A4%ED%8A%B8.mp4)

### 이후 진행해야 하는 것

- 검색 기능은 안되어 있음 전체 보기로 되어 있음 ⇒ 검색 구현
- 버튼 누르고서 바로 UI 업데이트 되지는 않음 ⇒ UI 제어 필요
- 서로 동시에 친구 요청을 보낼 경우도 처리 필요: 트랜잭션 활용해보기

---