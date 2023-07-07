<h2><strong>Naming Rules</strong></h2>
<h3>Package</h3>
<ul>
<li>패키지 이름은 소문자로 작성한다. 연결된 단어를 붙여서 사용해야 하는 경우 모두 소문자로 작성한다.</li>
</ul>
<pre><code>package com.festago.domain
</code></pre>
<ul>
<li>camelCase 사용 금지, underscore(<code>_</code>) 사용 금지</li>
</ul>
<pre><code>// WRONG!
package com.festa_go.domain
// WRONG!
package com.festaGo.domain
</code></pre>
<h3>함수 이름</h3>


format | 설명
-- | --
load<MODEL_NAME>() | 서버에서 데이터 불러올 때
save<MODEL_NAME>() | 서버에 저장할 때
get<MODEL_NAME>() | 리턴값이 있는 데이터를 불러올 때
find<MODEL_NAME>() | 특정 객체를 찾을 때
get<MODEL_NAME>s() | 복수형을 가져올 때 s 붙이기
init<WHAT>() | 한 번만 초기화할 때
setUp<WHAT>() | 여러번 초기화(세팅)할 때


<h2><strong>String-array</strong></h2>
<ul>
<li>name = <code>&lt;ARRAY_NAME&gt;_array</code></li>
</ul>
<h3>예시</h3>
<ul>
<li><code>main_permission_dialog_camera_title</code>: 카메라권한을 요구하는 Dialog의 제목</li>
<li><code>main_permission_dialog_camera_description</code>: 카메라권한을 요구하는 Dialog의 설명내용</li>
<li><code>all_yes</code>: 네</li>
<li><code>all_ok_understand</code>: 여러 Dialog에서 <code>네, 알겠습니다</code>로 쓰이는 공통의 텍스트</li>
</ul>
<h3>문단</h3>
<ul>
<li>문단형태의 긴 문자열로 개행(<code>\\\\n</code>)이 필요한 경우, <code>\\\\n</code>을 다음줄의 앞에 쓴다.</li>
</ul>
<pre><code> &lt;string name=&quot;sample&quot;&gt;문단 첫번째줄
        \\n문단 두번째줄
        \\n문단 세번째줄&lt;/string&gt;
</code></pre>
<h2><strong>기타 규칙</strong></h2>
<h3>상수</h3>
<ul>
<li>모두 대문자로 SNAKE_CASE 로 작성한다.</li>
</ul>
