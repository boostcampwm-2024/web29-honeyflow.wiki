## 🤝 Branch 전략
> GitHub Flow에 dev 브랜치를 추가한 형태

`feature/name` → PR → `dev` → `main`

### Branch 세부설명

`main` | 즉각적으로 배포가 가능한 상태
:---  | :--- 
`dev` | `main` 브랜치에 올라가기 전에 기능을 합치고 문제가 있는지 점검
`feature` / `fix` | `dev` 브랜치를 기준으로 생성 <br /> name은 기능 요약을 영어로 적절히 번역하여 적는다.
| ( `docs` ) | 문서화 작업 용도 |




## 🤝 Commit Message
- `udacity`로 결정 (이모지 사용 X)
- 커밋 메시지 한 줄만 봐도 **명확히 이해**할 수 있도록 적기 !
- **이슈 넘버**는 버그 수정 혹은 이슈를 명시하고 싶을 때 추가
- 한국어로 쓰기

<pre><code class="language-tsx">&lt;커밋_타입&gt;: &lt;수정사항_한줄_요약&gt; (&lt;#이슈넘버&gt;)
  │                           │
  │                           └─⫸ 버그 수정 혹은 이슈를 명시하고 싶을 때
  │
  └─⫸ 태그 종류: feat|fix|style|refactor|test|docs|chore
</code></pre>
<pre><code>feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 변경
style: 포매팅, 누락된 세미콜론 등; 코드 변경 없음
refactor: 프로덕션 코드 리팩토링
test: 테스트 추가, 테스트 리팩토링; 프로덕션 코드 변경 없음
chore: 빌드 작업, 패키지 관리자 구성 업데이트 등; 프로덕션 코드 변경 없음
</code></pre>
<h2>🤝 Issue 생성 기준</h2>

<ul>
<li>프로덕트 백로그는 <code>Epic</code> 을 <code>label</code> 을 설정하여 issue를 생성한다.
<ul>
<li>프로덕트 백로그 issue 는 Github Project에도 연동되어야한다.</li>
</ul>
</li>
<li>버그 픽스와 같은 수정사항은 <code>label</code> 을 fix로 설정하여 issue를 생성한다.
<ul>
<li>가능하면 연관된 issue 링크를 작성한다.</li>
</ul>
</li>
</ul>

<h2>🤝 PR 작성 가이드</h2>
<p><em>11.06 Updated.</em></p>

<ul>
<li><code>main</code> 브랜치는 일반 merge, <strong><code>dev</code> 브랜치는 squash and merge</strong>를 적용한다.</li>
<li>PR 최종 머지할 때도 <strong>커밋 제목 맨 앞에 <code>prefix</code></strong> 를 추가한다.</li>
</ul>
<p>(ex. chore: vite + react + typescript 환경 세팅 (#76))</p>
<ul>
<li>
<p>PR 제목이 이슈가 없는 케이스가 발생하여  자유롭게 작성한다. 단, <strong>어미로 끝나지 않게</strong> 하는 걸로만 정리한다. (ex. vite + react + typescript 환경 세팅)</p>
</li>
<li>
<p>이슈에 없는 내용의 PR일 경우, <strong>적절한 라벨</strong>을 추가한다.</p>
</li>
<li>
<p>PR 템플릿의 <code>관련 이슈</code>는 원래 Github Issue 탭의 <strong>Issue를 링크</strong>하기 위해 작성된 부분이다. (다만 추가적인 이슈 사항(이지만 Issue에 없는 내용)이라면 링크에 더해서 언급 가능) <em><strong>Issue가 링크되어야 PR 머지 시 같이 close된다</strong></em>는 점을 참고.</p>
</li>
</ul>
