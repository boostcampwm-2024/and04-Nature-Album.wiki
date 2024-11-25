<html>
<body>
<!--StartFragment--><h1>1️⃣ Firestore에서 <code>startsWith</code>를 구현하는 방법</h1>
<p>Firestore는 기본적으로 <code>startsWith</code>와 같은 문자열 검색 기능을 직접 제공하지 않는다. 하지만 문자열의 범위를 설정하는 쿼리를 조합하여 유사한 동작을 구현할 수 있다.</p>
<h2>💡 <code>whereGreaterThanOrEqualTo</code>와 <code>whereLessThanOrEqualTo</code>를 함께 사용하는 방법</h2>
<p>Firestore는 문자열 비교를 사전순으로 처리하며, <code>whereGreaterThanOrEqualTo</code>와 <code>whereLessThanOrEqualTo</code>를 조합하여 특정 접두사로 시작하는 항목을 검색할 수 있다.</p>
<h3><strong>구현 방법</strong></h3>
<pre><code class="language-kotlin">fireStore.collection(&quot;USER&quot;)
    .whereGreaterThanOrEqualTo(&quot;displayName&quot;, &quot;Jo&quot;)
    .whereLessThanOrEqualTo(&quot;displayName&quot;, &quot;Jo\\uf8ff&quot;)
    .get()
    .await()

</code></pre>
<h3><strong>작동 원리</strong></h3>
<ol>
<li><strong><code>whereGreaterThanOrEqualTo(&quot;Jo&quot;)</code></strong>: <code>displayName</code> 필드가 <code>&quot;Jo&quot;</code>와 같거나 그보다 사전순으로 큰 값만 포함한다.</li>
<li><strong><code>whereLessThanOrEqualTo(&quot;Jo\\uf8ff&quot;)</code></strong>: <code>displayName</code> 필드가 <code>&quot;Jo&quot;</code>로 시작하는 값 중 가장 큰 범위까지만 포함한다.</li>
<li>위 두 조건을 조합하면 <code>&quot;Jo&quot;</code>로 시작하는 값(예: <code>&quot;Jo&quot;</code>, <code>&quot;John&quot;</code>, <code>&quot;Johnny&quot;</code>)만 가져온다.</li>
</ol>
<h3><strong>주의 사항</strong></h3>
<ul>
<li>Firestore는 문자열 검색에서 대소문자를 구분하므로 <code>&quot;jo&quot;</code>와 <code>&quot;Jo&quot;</code>는 다른 값으로 인식된다.</li>
<li><code>\\uf8ff</code>는 유니코드 문자 중 가장 큰 값을 나타내며, 문자열 검색의 끝 범위를 설정할 때 사용된다.</li>
</ul>
<h2>❓ 왜 2가지를 함께 써줘야 할까?</h2>
<h3><strong>1. <code>whereGreaterThanOrEqualTo</code>만 사용하는 경우</strong></h3>
<pre><code class="language-kotlin">fireStore.collection(&quot;USER&quot;)
    .whereGreaterThanOrEqualTo(&quot;displayName&quot;, &quot;Jo&quot;)
    .get()
    .await()
</code></pre>
<h3><strong>결과</strong></h3>
<ul>
<li>이 쿼리는 <code>displayName</code>이 &quot;Jo&quot;와 같거나 <strong>사전순으로 더 큰 값</strong>을 모두 가져옴</li>
<li>즉, <code>&quot;Jo&quot;</code>, <code>&quot;John&quot;</code>, <code>&quot;Johnny&quot;</code>, <code>&quot;Michael&quot;</code> 등이 포함</li>
</ul>
<h3><strong>문제점</strong></h3>
<ul>
<li><code>&quot;Jo&quot;</code>로 시작하지 않는 <code>&quot;Michael&quot;</code>, <code>&quot;Zoe&quot;</code>와 같은 값도 포함될 수 있음</li>
<li>따라서 <code>startsWith</code>와 동일한 동작이 아니며, 범위를 좁히는 추가 조건이 필요</li>
</ul>
<h3><strong>2. <code>whereLessThanOrEqualTo</code>만 사용하는 경우</strong></h3>
<pre><code class="language-kotlin">fireStore.collection(&quot;USER&quot;)
    .whereLessThanOrEqualTo(&quot;displayName&quot;, &quot;Jo\\uf8ff&quot;)
    .get()
    .await()
</code></pre>
<h3><strong>결과</strong></h3>
<ul>
<li>이 쿼리는 <code>displayName</code>이 <code>&quot;Jo\\uf8ff&quot;</code>보다 작거나 같은 모든 값을 가져옴</li>
<li>Firestore에서 문자열은 사전순으로 정렬되므로, &quot;Jo&quot;로 시작하는 항목만 포함. <code>&quot;Jo&quot;</code>, <code>&quot;John&quot;</code>, <code>&quot;Johnny&quot;</code>는 포함되지만, <code>&quot;Joker&quot;</code>, <code>&quot;Michael&quot;</code> 등은 포함되지 않음.</li>
</ul>
<h3><strong>문제점</strong></h3>
<ul>
<li>시작점을 지정하지 않았기 때문에 <code>&quot;Ja&quot;</code>, <code>&quot;Jack&quot;</code>과 같은 <strong>&quot;Jo&quot;보다 작은 값</strong>도 포함될 수 있다.</li>
</ul>
<h3><strong>3. 두 조건을 함께 사용할 때의 동작</strong></h3>
<pre><code class="language-kotlin">fireStore.collection(&quot;USER&quot;)
    .whereGreaterThanOrEqualTo(&quot;displayName&quot;, &quot;Jo&quot;)
    .whereLessThanOrEqualTo(&quot;displayName&quot;, &quot;Jo\\uf8ff&quot;)
    .get()
    .await()

</code></pre>
<h3><strong>결과</strong></h3>
<ul>
<li>이 쿼리는 <code>displayName</code>이 &quot;Jo&quot;로 시작하는 항목만 정확히 검색.</li>
<li><code>&quot;Jo&quot;</code>, <code>&quot;John&quot;</code>, <code>&quot;Johnny&quot;</code>는 포함</li>
<li><code>&quot;Joker&quot;</code>, <code>&quot;Michael&quot;</code>, <code>&quot;Ja&quot;</code> 등 <strong>&quot;Jo&quot;로 시작하지 않는 값</strong>은 제외.</li>
</ul>
<h3><strong>왜 필요한가?</strong></h3>
<ul>
<li><code>whereGreaterThanOrEqualTo(&quot;Jo&quot;)</code>: &quot;Jo&quot;와 같거나 더 큰 값부터 검색을 시작.</li>
<li><code>whereLessThanOrEqualTo(&quot;Jo\\uf8ff&quot;)</code>: &quot;Jo&quot;로 시작하는 문자열 범위의 끝을 지정.</li>
<li>두 조건이 함께 있어야 <strong>&quot;Jo&quot;로 시작하는 값만 정확히 포함</strong>.</li>
</ul>
<hr>
<h3><strong>4. 요약</strong></h3>

조건 사용 | 동작 설명 | 결과
-- | -- | --
whereGreaterThanOrEqualTo만 사용 | 시작 범위만 지정, 끝 범위 없음 | "Jo", "John", "Johnny", "Michael" 포함
whereLessThanOrEqualTo만 사용 | 끝 범위만 지정, 시작 범위 없음 | "Ja", "Jack", "Jo", "John", "Johnny" 포함
둘 다 사용 | 시작과 끝 범위를 모두 지정하여 정확히 startsWith 흉내 냄 | "Jo", "John", "Johnny"만 포함


<hr>
<h3><strong>결론</strong></h3>
<ul>
<li><code>startsWith</code>와 같은 동작 구현하려면 둘 다 필요.</li>
</ul>
<hr>
<h2>2️⃣ 두 필드를 검색하는 방법 (<code>OR</code> 조건 구현)</h2>
<p>Firestore는 기본적으로 <code>OR</code> 조건을 지원하지 않으므로, 두 개의 쿼리를 별도로 실행한 후 결과를 병합해야 한다.</p>
<h3><strong>구현 방법</strong></h3>
<pre><code class="language-kotlin">suspend fun searchUsers(query: String): List&lt;FirestoreUser&gt; {
    val displayNameResults = fireStore.collection(&quot;USER&quot;)
        .whereGreaterThanOrEqualTo(&quot;displayName&quot;, query)
        .whereLessThanOrEqualTo(&quot;displayName&quot;, query + &quot;\\uf8ff&quot;)
        .get()
        .await()
        .toObjects(FirestoreUser::class.java)

    val emailResults = fireStore.collection(&quot;USER&quot;)
        .whereGreaterThanOrEqualTo(&quot;email&quot;, query)
        .whereLessThanOrEqualTo(&quot;email&quot;, query + &quot;\\uf8ff&quot;)
        .get()
        .await()
        .toObjects(FirestoreUser::class.java)

    return (displayNameResults + emailResults).distinctBy { it.uid }
}

</code></pre>
<h3><strong>작동 원리</strong></h3>
<ol>
<li><code>displayName</code> 필드와 <code>email</code> 필드 각각에 대해 검색 쿼리를 실행한다.</li>
<li>결과를 병합하고, 동일한 <code>uid</code> 값을 가진 중복 항목은 제거한다.</li>
<li>이를 통해 <code>query</code>로 시작하는 <code>displayName</code> 또는 <code>email</code> 필드를 검색할 수 있다.</li>
</ol>
<h3><strong>주의 사항</strong></h3>
<ul>
<li>두 개의 쿼리가 실행되므로 네트워크 호출 비용이 늘어난다.</li>
<li>Firestore 쿼리는 항상 특정 필드에 대해 인덱싱이 필요하다.</li>
</ul>
<h3>결론</h3>
<ul>
<li>displayName과 email 둘 다 검색할 수 있게 하기 위해서는 위와 같은 방법을 사용할 수 있다.</li>
<li>그러나 우선은 우리 기획은 email 기반 검색이기에 email 검색만 구현해보도록 하겠다.</li>
</ul>
<!-- notionvc: 19b1ccdc-8257-48e1-8943-842c4167c41a --><!--EndFragment-->
</body>
</html>