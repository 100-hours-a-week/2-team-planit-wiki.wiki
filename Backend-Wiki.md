# ✈️ Planit Backend Wiki

### [[서비스 바로가기]()](여기에_서비스_URL_삽입)

### [[Backend Repository](https://github.com/100-hours-a-week/2-team-serviceName-be)]
<br />

## 목차

> * [[개발 일정]()](#개발-일정)
> * [[컨벤션 룰]()](#컨벤션-룰)
> * [[트러블 슈팅]()](#트러블-슈팅)
> * [[ERD](https://www.erdcloud.com/d/NYSvZB9ddrYWwsXyB)](#ERD)
> * [[API](https://docs.google.com/spreadsheets/d/1piMuSnazdPRsG4V_kLcYimDGz1uQqhjpvcoxWEU_TlE/edit?gid=1878554884#gid=1878554884)](#API)
> * [[배포 환경 및 CI/CD 파이프라인]()](#배포-환경-및-CI/CD-파이프라인)
> * [[코드 품질 관리 도구]()](#코드-품질-관리-도구)

<br />

## 개발 일정

| 기간            | 주요 작업                |
| ------------- | -------------------- |
| 12/22 ~ 01/04 | 서비스 기획, 기술 검토     |
| 01/05 ~ 01/18 | 설계   |
| 01/19 ~ 02/01 | MVP 개발  |
| 02/02 ~ 02/08 | 1차 배포 및 출시 |
| 02/09 ~ 03/01 | v2 업데이트 개발   |
| 03/02 ~ 03/08 | 2차 업데이트          |
| 03/09 ~ 03/22 | v3 업데이트 개발          |
| 03/23 ~ 03/26 | 문서 총 정리   |

<br />

## 컨벤션 룰

<h1>Git 커밋 메시지 구조</h1>
<h2>❗요약❗</h2>
<ol>
<li>Issue &amp; PR <code>[&lt;Prefix&gt;] &lt;description&gt;</code></li>
</ol>
<p>&lt;aside&gt;
<strong>ex)</strong> <code>[feat] Amazon S3 연동</code> , <code>[fix] Hospital Entity Column 수정</code></p>
<p>&lt;/aside&gt;</p>
<ol>
<li>브랜치명 <code>&lt;Prefix&gt;/&lt;Issue_Number&gt;-&lt;Domain or Description&gt;</code></li>
</ol>
<p>&lt;aside&gt;</p>
<p><strong>ex)</strong> <code>feat/#1-setting</code></p>
<p>&lt;/aside&gt;</p>
<ol start="3">
<li>커밋 메세지  <code>[&lt;Prefix&gt;]/&lt;Issue_Number&gt; &lt;description&gt;</code></li>
</ol>
<p>&lt;aside&gt;
ex) <code>[fix] #52 Hospital 엔티티 충돌 해결</code> , <code>[feat] #36 최신순 병원별 리뷰 받아오는 api 추가</code></p>
<p>&lt;/aside&gt;</p>
<hr>
<h2>1. Git Convention</h2>
<h3>1-1. Git-Flow</h3>
<blockquote>
<p>브랜치 전략 : <code>feature</code> (기능) &gt; <code>develop</code> (개발) &gt; <code>main</code> (배포)</p>
<ul>
<li>디벨롭 브랜치 (Develop branch)
<ul>
<li>통합 브랜치의 역할, default 브랜치로 설정함.</li>
</ul>
</li>
<li>피처 브랜치 (Feature branch)
<ul>
<li>기능을 개발하는 브랜치, <code>develop 브랜치로부터 분기</code></li>
<li>브랜치명은 '<code>feat/#이슈번호-설명</code>' 형태로 통일</li>
<li>기능을 다 완성할 때까지 유지하고, 다 완성되면 develop 브랜치로 merge</li>
</ul>
</li>
</ul>
</blockquote>
<hr>
<h3>1-2. 진행 순서</h3>
<blockquote>
<ol>
<li>진행할 Issue 생성한다.</li>
</ol>
</blockquote>
<ol start="2">
<li>
<p>feature branch 생성한다.
(이때 브랜치 명은 “feature/#이슈번호-브랜치명”  ex. <code>feat#/1-setting</code>)</p>
</li>
<li>
<p>피드백이나 도움이 필요할 때, 그리고 merge 준비가 완료되었을 때는 develop 브랜치로 Pull Request를 생성한다.</p>
</li>
<li>
<p>기능에 대한 리뷰와 논의가 끝나면 해당 pr을 올린 사람이 확인 후 develop 브랜치로 merge한다.</p>
</li>
<li>
<p>이전에 merge된 작업이 있을 경우 다른 branch에서 진행하던 작업에 merge된 작업을 pull 받아옵니다.</p>
</li>
<li>
<p>종료된 issue와 pull request의 label을 관리합니다.</p>
</li>
</ol>
<blockquote></blockquote>
<hr>
<h3>1-3. Issue</h3>
<blockquote>
<p>항상 작업을 시작하기 전 개발해야 하는 기능에 해당하는 Issue를 만들고 작업에 들어가야 하며, 목적을 간단히 작성하고 작업할 내용의 진행사항을 체크박스 형식으로 작성 합니다.</p>
</blockquote>
<p>assignee, label을 적용합니다. assignee는 해당 issue 담당자, label은 작업 내용을 추가합니다.</p>
<blockquote></blockquote>
<p>1-3-1. Issue naming rule</p>
<blockquote>
<p><code>[&lt;Prefix&gt;] &lt;description&gt;</code>의 형식을 따르며 이때 Prefix는 <code>commit tag</code>를 따릅니다.</p>
</blockquote>
<p>&lt;aside&gt;
<strong>ex)</strong> <code>[ feat ] Amazon S3 연동</code> , <code>[ fix ] Hospital Entity Column 수정</code></p>
<p>&lt;/aside&gt;</p>
<hr>
<h3>1-4. Branch</h3>
<blockquote>
<p>branch는 작업 단위 &amp; 기능 단위로 생성하며 이는 issue를 기반으로 합니다.</p>
</blockquote>
<p>1-4-1. Branch Naming Rule</p>
<blockquote>
<p>Issue 작성 후 생성되는 번호와 domain 명을 조합하여 branch의 이름을 결정합니다. <code>&lt;Prefix&gt;/&lt;Issue_Number&gt;-&lt;Domain&gt;</code> 의 양식을 준수합니다.</p>
</blockquote>
<p>&lt;aside&gt;</p>
<p>ex) <code>feat/#25-survey</code> , <code>feat/#46-user</code></p>
<p>&lt;/aside&gt;</p>
<hr>
<h3>1-5. Commit</h3>
<p>1-5-1. Commit type</p>

Tag Name | Description | ex)
-- | -- | --
feat | 새로운 기능을 추가 | [feat] #10 병원 조회 api 작성
fix | 코드 버그 수정 | [fix] # 11 검사 종류 enum type 수정
remove | 코드나 파일을 삭제하는 작업만 수행한 경우 | [remove] #12 불필요한 import 제거
refactor | 로직 변경없이 코드를 개선하는 리팩토링 | [refactor] #13 Hospital service 코드 개선
chore | 의존성 추가, yml 추가 및 수정, 패키지 구성 등 업데이트 | [chore] # 14 lombok 의존성 추가
test | 테스트 코드, 리펙토링 테스트 코드 추가 | [test] #15 병원 전체 조회 테스트 코드 작성
docs | readme등의 문서 수정 | [docs] #16 리드미 수정
deploy | 배포 관련 | [deploy] main 브랜치 병합
hotfix | 긴급 버그 수정 |  


<p>1-5-2. Commit naming rule</p>
<blockquote>
<p><code>[&lt;Prefix&gt;] #&lt;Issue_Number&gt; &lt;Description&gt;</code> 의 형식으로 커밋 메시지를 작성합니다.</p>
</blockquote>
<p>&lt;aside&gt;
ex) <code>[fix] #52 Hospital 엔티티 충돌 해결</code> , <code>[feat] #36 최신순 병원별 리뷰 받아오는 api 추가</code></p>
<p>&lt;/aside&gt;</p>
<hr>
<h3>1-6. Pull Request</h3>
<blockquote>
<p>develop &amp; main branch로 merge할 때에는 pull request가 필요합니다. pull request의 내용에는 변경된 사항에 대한 설명을 명시합니다.</p>
</blockquote>
<p>assignee, label을 적용합니다. assignee는 해당 issue 담당자, label은 작업 내용을 추가합니다.
reviewer에 코드 리뷰어를 추가합니다.</p>
<blockquote></blockquote>
<p>1-6-1. Pull request naming rule</p>
<p>&lt;aside&gt;
<strong>ex)</strong> <code>[feat] Amazon S3 연동</code> , <code>[fix] Hospital Entity Column 수정</code>
<code>&lt;Description&gt;</code> 으로 해당 브랜치에서 작업한 내용을 짧게 설명한 제목을 설정합니다.</p>
<p>&lt;/aside&gt;</p>
<!-- notionvc: fe4a9bc0-6da9-45bc-b97c-0da97bb24713 -->

## 트러블 슈팅

* [[AI 응답 포맷 불일치로 인한 파싱 오류 해결]()](링크)
* [[일정 수정 시 기존 데이터 덮어쓰기 문제 해결]()](링크)
* [[N+1 문제 발생 및 Fetch Join 적용]()](링크)

<br />

## ERD

### 핵심 엔티티

* User
* Trip
* ItineraryVersion
* Day
* Place
* DecisionLog

> ERD 이미지 또는 링크 삽입
https://www.erdcloud.com/d/NYSvZB9ddrYWwsXyB

**설계 포인트**

* AI 결과를 덮어쓰지 않고 **버전 단위로 저장**
* 일정 수정 이력을 DecisionLog로 분리하여 개인화에 활용

<br />

## API
https://docs.google.com/spreadsheets/d/1piMuSnazdPRsG4V_kLcYimDGz1uQqhjpvcoxWEU_TlE/edit?gid=1878554884#gid=1878554884

1. **API 인증 흐름**

   * JWT 기반 인증
   * Access Token 기반 요청

2. **API 응답 규격**

```json
{
  "success": true,
  "data": {},
  "error": null
}
```

3. **에러 메시지 목록**

* 400: Invalid Request
* 401: Unauthorized
* 404: Resource Not Found
* 500: Internal Server Error

<br />

## 배포 환경 및 CI/CD 파이프라인

### 배포 환경

* AWS EC2
* AWS RDS (MySQL)
* Docker 기반 컨테이너 운영

### CI/CD 파이프라인

1. GitHub PR 생성
2. GitHub Actions 실행
3. 테스트 및 빌드
4. Docker 이미지 생성
5. EC2 자동 배포

<br />

## 코드 품질 관리 도구

| 도구                 | 역할          | 목적           |
| ------------------ | ----------- | ------------ |
| .editorconfig      | 코드 스타일 통일   | 협업 시 충돌 최소화  |
| Checkstyle         | 코드 규칙 검사    | 일관된 코드 품질 유지 |
| JaCoCo             | 테스트 커버리지 측정 | 테스트 신뢰도 확보   |
| Java Test Fixtures | 테스트 데이터 관리  | 반복 테스트 효율화   |
| SonarQube          | 정적 분석       | 잠재적 버그 사전 제거 |