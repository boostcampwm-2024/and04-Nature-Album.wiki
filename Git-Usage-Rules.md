<html>
<body>
<!--StartFragment--><h1>✅ Git 커밋 메세지 규칙</h1>
<ul>
<li><strong>[타입명 대문자로 시작] 메세지 내용</strong>
<ul>
<li>의견 조율 결과 : [Feat]과 같이 대괄호 + 첫글자 대문자로 혼합하여 사용하자!</li>
<li>메세지 내용 한글로 작성</li>
<li>특이사항 or 추가 설명 작성이 더 필요할 경우 내용에 추가 작성하기</li>
</ul>
</li>
<li><strong>Commit 크기 : 기능 단위</strong></li>
</ul>

타입 이름 | 내용
-- | --
Feat | 새로운 기능에 대한 커밋
Design | xml파일 수정 및 UI 테마 관련 작업
Bugs | 버그 발생
Fix | 버그 수정에 대한 커밋
Build | 빌드 관련 파일 수정 / 모듈 설치 또는 삭제에 대한 커밋
Chore | 그 외 자잘한 수정에 대한 커밋
Ci | ci 관련 설정 수정에 대한 커밋
Docs | 문서 수정에 대한 커밋
Style | 코드 스타일 혹은 포맷 등에 관한 커밋
Refactor | 코드 리팩토링에 대한 커밋, 패키지 이동
Test | 테스트 코드 수정에 대한 커밋
Perf | 성능 개선에 대한 커밋


<h1>✅ merge를 우선적으로 진행</h1>
<ul>
<li>merge를 우선으로 하고 rebase는 필요한 경우에 진행</li>
<li>rebase할 때 왜 필요한지 팀원에게 말하고 하기</li>
</ul>
<h1>✅ PR 규칙 : 리뷰 후 merge</h1>
<p>PR ⇒ 리뷰 ⇒ Merge 순서로 진행</p>
<ul>
<li>지금까지 해온 것처럼 PR 작성</li>
<li>팀원들과 함께 리뷰 하고 확인 후 merge 진행</li>
<li><strong>스스로 merge하지 말 것!</strong></li>
</ul>
<h3>PR Merge의 마지노선 시간</h3>
<ul>
<li>딜레이 될 경우</li>
<li>데일리 스크럼에서 바로 머지 되는 경우⇒ 머지</li>
<li>수정이 필요할 경우 <strong>당일 7시 전까지 수정 후 다시 리뷰 후 머지</strong></li>
</ul>
<h1>✅ branch 규칙</h1>
<h3>PR: feature ⇒ dev ⇒ main</h3>
<ul>
<li>main : default</li>
<li>dev : dev ⇒ main으로 PR 리뷰 merge</li>
<li>feature ⇒ dev : PR 후 리뷰하여 merge
<ul>
<li>feature/ui-deisgn  작업 후 완성 ⇒ dev로 PR ⇒ 데일리 스크럼에서 함께 확인 후 merge</li>
</ul>
</li>
<li>dev ⇒ main : PR
<ul>
<li>Minimally Viable Product (MVP) 완성되면 dev에서 main으로 PR 후 확인하여 MERGE</li>
<li>버전 업 될 때마다 릴리즈 추가하기</li>
</ul>
</li>
</ul>
<h3>feature 네이밍</h3>
<ul>
<li>feature/ui-design
<ul>
<li>폴더 구조가 생기면 좋은 점은?
<ul>
<li>하위를 볼 수 있다.</li>
</ul>
</li>
</ul>
</li>
</ul>
<h1>✅ 여러 작성자와 커밋 만들기</h1>
<p><a href="https://docs.github.com/ko/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/creating-a-commit-with-multiple-authors">https://docs.github.com/ko/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/creating-a-commit-with-multiple-authors</a></p>
<pre><code class="language-bash">$ git commit -m &quot;Refactor usability tests.
&gt;
&gt;
Co-authored-by: Yujin Jeong &lt;yujin45@sookmyung.ac.kr&gt;
Co-authored-by: 이름 &lt;grand2181@gmail.com&gt;
Co-authored-by: 이름 &lt;깃헙메일주소&gt;
Co-authored-by: 이름 &lt;깃헙메일주소&gt;
Co-authored-by: 이름 &lt;깃헙메일주소&gt;&quot;
</code></pre>
<!-- notionvc: 9a8eb86e-feb2-4782-94d9-5c4a0400e864 --><!--EndFragment-->
</body>
</html>

![image](https://github.com/user-attachments/assets/241dd4cc-e024-4265-a546-9901c24eb507)
