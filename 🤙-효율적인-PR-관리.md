<h3>1. <strong>GitHub에서 이슈 생성하기</strong></h3>

```
GitHub에서 이슈란❓

프로젝트의 기획, 작업, 개선 사항, 버그 수정, 새로 추가될 기능 등 모든 것을 이슈 라고 한다.
GitHub 에서는 이 모든 활동에 대해 이슈를 등록하고, 그것을 기반으로 작업을 진행할 수 있다.
```

<p>&lt;/aside&gt;</p>
<ol>
<li><strong>저장소에서 Issues 페이지로 이동</strong>
<ul>
<li>저장소의 상단 메뉴에서 <strong>&quot;Issues&quot;</strong> 탭을 클릭합니다.</li>
</ul>
</li>
<li><strong>New Issue 버튼 클릭</strong>
<ul>
<li><strong>&quot;New Issue&quot;</strong> 버튼을 클릭하여 새로운 이슈를 만듭니다.</li>
</ul>
</li>
<li><strong>이슈 제목 작성</strong>
<ul>
<li>간결하면서도 핵심을 요약한 이슈 제목을 작성합니다. 예) <code>Fix header alignment issue on mobile</code></li>
</ul>
</li>
<li><strong>이슈 설명 작성</strong>
<ul>
<li>이슈의 자세한 내용을 본문에 작성합니다. <strong>목적, 현재 상황, 기대 결과</strong> 등을 포함하여 이슈가 잘 이해될 수 있도록 합니다.</li>
<li>필요 시 <strong>To-Do 목록</strong>이나 <strong>스크린샷</strong>을 포함해도 좋습니다.</li>
</ul>
</li>
<li><strong>Labels, Assignees, 및 Projects 추가</strong>
<ul>
<li><strong>Labels</strong>: 이슈의 성격을 나타내는 라벨을 추가합니다. 예) <code>bug</code>, <code>enhancement</code>, <code>documentation</code>.</li>
<li><strong>Assignees</strong>: 해당 이슈를 담당할 사람을 지정합니다.</li>
<li><strong>Projects</strong>: 오른쪽 패널의 <strong>Projects</strong> 섹션에서 관리하고자 하는 프로젝트를 선택해 이슈를 추가합니다.</li>
</ul>
</li>
<li><strong>Submit new issue</strong>
<ul>
<li><strong>&quot;Submit new issue&quot;</strong> 버튼을 클릭하여 이슈를 생성합니다.</li>
</ul>
</li>
</ol>
<hr>
<h3>2. <strong>Git에서 작업 브랜치 생성 및 이슈 번호를 포함한 커밋</strong></h3>
<ol>
<li>
<p><strong>작업 브랜치 생성</strong></p>
<ul>
<li>터미널에서 작업을 위해 새로운 브랜치를 생성합니다. 브랜치명에 이슈 번호를 포함하여 추적이 쉽게 만듭니다.</li>
</ul>
<pre><code class="language-bash">git checkout -b feature/issue-#&lt;이슈번호&gt;-&lt;작업내용&gt;
# 예시: git checkout -b feature/issue-#12-header-fix
</code></pre>
</li>
<li>
<p><strong>코드 작업 및 커밋</strong></p>
<ul>
<li>코드를 수정하고, 변경 사항을 커밋합니다. 커밋 메시지에 <strong>이슈 번호</strong>를 참조합니다.</li>
</ul>
<pre><code class="language-bash">git add .
git commit -m &quot;Fix header alignment issue. Closes #&lt;이슈번호&gt;&quot;
# 예시: git commit -m &quot;Fix header alignment issue. Closes #12&quot;
</code></pre>
</li>
<li>
<p><strong>원격 저장소로 푸시</strong></p>
<ul>
<li>로컬 브랜치를 원격 저장소에 푸시합니다.</li>
</ul>
<pre><code class="language-bash">git push origin feature/issue-#&lt;이슈번호&gt;-&lt;작업내용&gt;
</code></pre>
</li>
</ol>
<hr>
<h3>3. <strong>Pull Request (PR) 작성하기</strong></h3>
<ol>
<li><strong>GitHub에서 Pull Request 생성</strong>
<ul>
<li>GitHub 저장소에서 <strong>Pull requests</strong> 탭을 클릭하고, <strong>New pull request</strong> 버튼을 누릅니다.</li>
<li>비교할 브랜치를 선택하여 PR을 만듭니다. <code>base</code>는 <strong>main</strong>이나 <strong>dev</strong> 브랜치, <code>compare</code>는 작업 브랜치입니다.</li>
</ul>
</li>
<li><strong>PR 제목과 설명 작성</strong>
<ul>
<li><strong>PR 제목</strong>에는 간결한 내용을 기재합니다. 예) <code>Fix header alignment issue (#12)</code>.</li>
<li><strong>PR 설명</strong>에는 다음 내용을 포함합니다:
<ul>
<li><strong>이슈 번호</strong>: <code>Related to #&lt;이슈번호&gt;</code>.</li>
<li><strong>변경 사항 요약</strong>: 어떤 수정이 있었는지 요약.</li>
<li><strong>테스트 사항</strong>: 변경 사항을 테스트한 내용 (필요 시).</li>
</ul>
</li>
</ul>
</li>
<li><strong>Labels, Assignees, 및 Projects 추가</strong>
<ul>
<li>PR의 오른쪽 패널에서 <strong>Labels</strong>, <strong>Assignees</strong>, <strong>Projects</strong> 항목을 추가하여 이슈와 같은 프로젝트에 PR을 연결합니다.</li>
</ul>
</li>
<li><strong>Reviewers 요청</strong>
<ul>
<li>코드 리뷰가 필요하다면 <strong>Reviewers</strong> 항목에 팀원을 추가합니다.</li>
</ul>
</li>
<li><strong>Create pull request 버튼 클릭</strong>
<ul>
<li><strong>&quot;Create pull request&quot;</strong> 버튼을 클릭하여 PR을 생성합니다.</li>
</ul>
</li>
</ol>
<hr>
<h3>4. <strong>GitHub Project에서 이슈와 PR 관리</strong></h3>
<ol>
<li><strong>GitHub Project로 이동</strong>
<ul>
<li>저장소 상단에서 <strong>Projects</strong> 탭을 클릭하고, 관련 프로젝트를 선택하여 이동합니다.</li>
</ul>
</li>
<li><strong>이슈 및 PR 상태 관리</strong>
<ul>
<li><strong>이슈 및 PR을 할당된 열로 이동</strong>합니다 (예: <code>To Do</code>, <code>In Progress</code>, <code>Review</code>, <code>Done</code>).</li>
<li>작업을 시작한 이슈와 PR은 <code>In Progress</code>로 옮기고, 코드 리뷰 중인 PR은 <code>Review</code> 열로 옮깁니다.</li>
</ul>
</li>
<li><strong>이슈 또는 PR 완료</strong>
<ul>
<li>PR이 승인되고, 메인 브랜치로 병합이 완료되면 해당 이슈와 PR을 <code>Done</code> 열로 옮겨 작업이 완료되었음을 표시합니다.</li>
</ul>
</li>
<li><strong>연결된 이슈 닫기</strong>
<ul>
<li>PR이 병합될 때 이슈가 자동으로 닫히도록 설정되어 있다면, <code>Done</code> 열로 이동하는 즉시 이슈가 닫힙니다.</li>
<li>자동 닫힘 설정을 놓쳤다면, 수동으로 이슈를 닫고 <code>Done</code>으로 이동시킵니다.</li>
</ul>
</li>
</ol>
<hr>
<h2>1. PR Title according to Issue</h2>
<p><code>[#&lt;PR 번호&gt;]</code> 변경 사항</p>
<ul>
<li>예시: [#3] 로그인 기능</li>
<li>예시: [#11] 회원 엔티티 변경</li>
</ul>
<h3>Git Branch</h3>
<p><a href="https://puleugo.tistory.com/107">https://puleugo.tistory.com/107</a></p>
<ul>
<li>
<p><code>Git Flow</code></p>
<ul>
<li>브랜치를 나누는 방법 중에 하나이다.</li>
<li>작업의 성격에 따라 브랜치를 나눌 수 있다.</li>
</ul>

⭐️main(master) | 서비스을 직접 배포하는 역할을 하는 브랜치
-- | --
⭐️feature(기능) | 각 기능 별 개발 브랜치
develop(개발) | feature에서 개발된 내용을 가지고 있는 브랜치
release(배포) | 배포를 하기 전 내용을 QA(품질 검사)하기 위한 브랜치
hotfix(빨리 고치기) | main 브랜치로 배포를 하고 나서 버그가 생겼을 때 빨리 고치기 위한 브랜치입


<ul>
<li>feature 브랜치는 주로 'feat/{기능_이름}'으로 명명
ex) feature/login</li>
</ul>
</li>
<li>
<p><code>Issue</code></p>
<ul>
<li>기능과 관련된 이슈는 Github Project와 PR을 함께 진행상황을 공유 가능</li>
<li>Task list 기능으로 해야 할 일 파악</li>
</ul>
</li>
<li>
<p><code>PR</code></p>
<ul>
<li>제목은 '[#기능 번호] 변경 사항' 구조로 작성할 것</li>
<li>Issue와 연동할 것</li>
<li>예시: [#3] 로그인 기능, [#11] 회원 엔티티 변경</li>
</ul>
</li>
<li>
<p><code>Project</code></p>
<ul>
<li><a href="https://musma.github.io/2023/08/03/github-projects.html">https://musma.github.io/2023/08/03/github-projects.html</a></li>
</ul>
</li>
</ul>
<h2>2. PR 템플릿 추가하기</h2>
<pre><code class="language-jsx">## 개요 :mag:

`어떤 이유에서 이 PR을 시작하게 됐는지에 대한 히스토리를 남겨주세요.`

## 작업사항 :memo:

`해당 이슈사항을 해결하기 위해 어떤 작업을 했는지 남겨주세요.`

## 테스트 방법

`리뷰하는 사람이 어떻게 테스트할 수 있을지 간략히 써주세요.`
</code></pre>
<!-- notionvc: 1509f2c0-25f9-4c03-8cfa-8b1a96f0ad8a -->