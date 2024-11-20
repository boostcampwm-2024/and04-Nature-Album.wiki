<html>
<body>
<!--StartFragment--><h1>Firebase Repository 명세서</h1>
<hr>
<h2><strong>개요</strong></h2>
<p>이 문서는 <code>FireBaseRepository</code> 및 구현체 <code>FireBaseRepositoryImpl</code>에서 제공하는 기능과 설계된 구조를 상세히 설명하고, 테스트용으로 남겨둔 코드 및 최적화가 필요한 부분에 대한 내용을 포함한다. 주요 기능은 사용자, 친구 요청, 친구 관계, 라벨, 사진 정보를 Firestore 및 Firebase Storage를 통해 관리하는 것이다.</p>
<hr>
<h2><strong>인터페이스 정의</strong></h2>
<h3><strong><code>FireBaseRepository</code></strong></h3>
<h3><strong>CREATE</strong></h3>

메서드 | 설명
-- | --
createUserIfNotExists | 주어진 사용자 ID(uid)로 사용자가 존재하지 않으면 Firestore에 사용자 정보를 생성한다.


<hr>
<h2><strong>구현 설명</strong></h2>
<h3><strong>1. 사용자 생성 및 조회</strong></h3>
<h3><strong><code>createUserIfNotExists</code></strong></h3>
<ul>
<li><strong>설명:</strong> 주어진 사용자 ID(<code>uid</code>)로 Firestore에서 사용자를 조회하여, 존재하지 않으면 새로 생성한다.</li>
<li><strong>구현 상세:</strong>
<ol>
<li>Firestore의 <code>USER</code> 컬렉션에서 사용자 문서를 조회한다.</li>
<li>문서가 존재하지 않으면 기본 사용자 정보를 생성하고 저장한다.</li>
</ol>
</li>
<li><strong>에러 처리:</strong> 예외 발생 시 <code>false</code> 반환.</li>
</ul>
<hr>
<h3><strong>2. 라벨 관리</strong></h3>
<h3><strong><code>getLabel</code></strong></h3>
<ul>
<li><strong>설명:</strong> 특정 사용자 ID와 라벨 이름을 기반으로 라벨 데이터를 Firestore에서 가져온다.</li>
</ul>
<h3><strong><code>getLabels</code></strong></h3>
<ul>
<li><strong>설명:</strong> 특정 사용자 ID에 속한 모든 라벨 데이터를 Firestore에서 가져온다.</li>
</ul>
<h3><strong><code>insertLabel</code></strong></h3>
<ul>
<li><strong>설명:</strong> 새로운 라벨 데이터를 Firestore의 <code>USER</code> → <code>LABEL</code> 컬렉션에 저장한다.</li>
</ul>
<hr>
<h3><strong>3. 사진 정보 관리</strong></h3>
<h3><strong><code>saveImageFile</code></strong></h3>
<ul>
<li><strong>설명:</strong> Firebase Storage에 이미지를 저장하고 다운로드 URL을 반환한다.</li>
<li><strong>구현 상세:</strong>
<ol>
<li><code>uid</code>, <code>label</code>, <code>fileName</code>, <code>uri</code>를 기반으로 저장 경로를 결정한다.</li>
<li>Firebase Storage에 이미지를 업로드한 후 다운로드 URL을 반환한다.</li>
</ol>
</li>
</ul>
<h3><strong><code>insertPhotoInfo</code></strong></h3>
<ul>
<li><strong>설명:</strong> Firestore에 사진 정보를 저장한다.</li>
</ul>
<hr>
<h3><strong>4. 친구 요청 및 관계 관리</strong></h3>
<h3><strong><code>sendFriendRequest</code></strong></h3>
<ul>
<li><strong>설명:</strong> 특정 사용자에게 친구 요청을 보낸다.</li>
<li><strong>구현 상세:</strong>
<ol>
<li>요청자와 대상자의 정보를 Firestore에서 가져온다.</li>
<li>요청 데이터와 대상자 데이터로 각각 친구 요청 데이터를 생성한다.</li>
<li>Firestore 트랜잭션을 통해 요청 데이터를 저장한다.</li>
</ol>
</li>
<li><strong>예외 처리:</strong> 데이터가 없거나 저장 중 에러 발생 시 <code>false</code> 반환.</li>
</ul>
<h3><strong><code>acceptFriendRequest</code></strong></h3>
<ul>
<li><strong>설명:</strong> 받은 친구 요청을 수락하여 친구 관계를 형성한다.</li>
<li><strong>구현 상세:</strong>
<ol>
<li>요청자와 대상자의 사용자 정보를 Firestore에서 가져온다.</li>
<li>서로의 친구 리스트에 데이터를 추가한다.</li>
<li>요청 상태를 Firestore에서 제거한다.</li>
</ol>
</li>
</ul>
<h3><strong><code>rejectFriendRequest</code></strong></h3>
<ul>
<li><strong>설명:</strong> 받은 친구 요청을 거절하고 요청 상태를 제거한다.</li>
<li><strong>구현 상세:</strong>
<ol>
<li>요청자와 대상자의 요청 상태를 Firestore에서 삭제한다.</li>
</ol>
</li>
</ul>
<hr>
<h3><strong>5. 전체 데이터 조회</strong></h3>
<h3><strong><code>getAllUsers</code></strong></h3>
<ul>
<li><strong>설명:</strong> Firestore에 저장된 모든 사용자 데이터를 가져온다.</li>
<li><strong>테스트 로그:</strong>
<ul>
<li>모든 사용자 데이터를 <code>FirestoreUser</code>로 변환.</li>
<li>필요 시 데이터 수량 및 가져온 데이터를 로그로 출력.</li>
</ul>
</li>
</ul>
<h3><strong><code>getAllUsersInfo</code></strong></h3>
<ul>
<li><strong>설명:</strong> 모든 사용자 데이터를 가져오며 친구 상태를 함께 반환한다.</li>
<li><strong>친구 상태 판별 로직:</strong>
<ol>
<li>친구 요청 데이터(<code>FRIEND_REQUESTS</code>)에서 <code>SENT</code> 또는 <code>RECEIVED</code> 상태 확인.</li>
<li>친구 리스트 데이터(<code>FRIENDS</code>)에서 친구 관계 여부 확인.</li>
</ol>
</li>
<li><strong>테스트 로그:</strong>
<ul>
<li>
<p>에러 발생 시 로그 출력:</p>
<pre><code class="language-kotlin">Log.e(&quot;FireBaseRepository&quot;, &quot;getAllUsersInfo Error: ${e.message}&quot;)

</code></pre>
</li>
</ul>
</li>
</ul>
<h3><strong><code>getReceivedFriendRequests</code></strong></h3>
<ul>
<li><strong>설명:</strong> 받은 친구 요청 중 <code>RECEIVED</code> 상태만 필터링하여 반환한다.</li>
<li><strong>테스트 로그:</strong>
<ul>
<li>
<p>요청 상태와 데이터를 디버깅하기 위해 로그 출력:</p>
<pre><code class="language-kotlin">Log.d(&quot;getReceivedFriendRequests&quot;, friendRequest.toString())

</code></pre>
</li>
</ul>
</li>
</ul>
<hr>
<h2><strong>테스트용 코드 및 최적화 필요 사항</strong></h2>
<h3><strong>1. 테스트용 로그</strong></h3>
<ul>
<li>로그 메시지 확인 및 필요 시 제거:
<ul>
<li><code>getReceivedFriendRequests</code>와 <code>getFriendRequests</code>의 디버깅 로그.</li>
<li><code>getAllUsersInfo</code> 에러 로그.</li>
</ul>
</li>
</ul>
<h3><strong>2. 데이터 구조 및 쿼리 최적화</strong></h3>
<ul>
<li>현재 서버의 전체 데이터를 가져오는 구조는 비효율적일 수 있음.</li>
<li>최적화 방안:
<ol>
<li>필터링 조건 추가:
<ul>
<li>예: <code>getAllUsers</code>에서 <code>whereEqualTo</code> 조건 추가.</li>
</ul>
</li>
<li>페이징 처리:
<ul>
<li>대규모 데이터 로드 시 페이징 구현.</li>
</ul>
</li>
<li>서버 쿼리 최적화:
<ul>
<li>Firestore에서 상태 필터링 처리 (<code>whereEqualTo</code>).</li>
</ul>
</li>
</ol>
</li>
</ul>
<hr>
<h2><strong>결론 및 권장사항</strong></h2>
<ol>
<li><strong>최적화 필요:</strong>
<ul>
<li>모든 데이터를 가져오는 메서드(<code>getAllUsers</code>, <code>getAllUsersInfo</code>)는 조건 필터링 또는 페이징을 통해 최적화 필요.</li>
<li>디버깅용 로그는 최종 배포 전에 제거.</li>
</ul>
</li>
<li><strong>테스트 후 코드 정리:</strong>
<ul>
<li><code>Log.d</code>, <code>Log.e</code>와 같은 디버깅 로그를 완성 후 제거.</li>
<li>상태 필터링 로직을 Firestore 쿼리로 이전하여 성능 개선.</li>
</ul>
</li>
<li><strong>개선된 데이터 구조 고려:</strong>
<ul>
<li>친구 요청과 관계를 효율적으로 관리할 수 있도록 데이터 구조 조정 검토.</li>
</ul>
</li>
</ol>
<hr>
<h3>최종 업데이트: 2024년 11월 20일</h3>
<h3>비고: <strong>친구 기능이 모두 완성되면 테스트 및 디버깅 로그는 삭제할 예정입니다.</strong></h3>
<!-- notionvc: b1a41173-eeaa-4ceb-a5f4-8880a8a447ab --><!--EndFragment-->
</body>
</html>