# 2단계 설계 - CI(지속적 통합) 파이프라인 구축 설계

<h1>CI 도입 배경</h1>
<ul>
<li>
<p>가정</p>
<ul>
<li>서버 아키텍처는 1차 설계 구조에서 바뀌지 않는다.</li>
<li>서버 아키텍처는 v3 업데이트 개발 과정에서 수정/확장된다. 따라서 현재의 CD 과정은 v2 업데이트 완료까지 적용된다.</li>
</ul>
</li>
<li>
<p>기간</p>
<ul>
<li>2026.02.09 - 2026.03.08 (4주)</li>
<li>1차 배포 후 v2 업데이트 기간부터 v2 업데이트 완료까지</li>
</ul>
</li>
<li>
<p>문제 상황</p>
<ul>
<li>기존 V1 배포에서는 빠른 기능 검증을 목표로 빅뱅 배포 방식을 선정하였다. 그러나 빅뱅 배포 특성상 배포 시점에 여러 변경 사항이 한 번에 반영되기 때문에, 기능 추가와 수정이 누적될수록 통합 과정에서의 리스크가 증가할 수 있다.</li>
<li>또한 배포 버전과 개발 버전의 관리가 어려워, 어떤 변경 사항이 어떤 시점의 배포에 포함되었는지 추적하기 힘들고 문제 발생 시 원인 파악이 지연될 수 잇다.</li>
</ul>
</li>
<li>
<p>원인</p>
<p>백엔드 개발 인원이 2명인 상황에서 각 개발자의 개별 변경은 로컬 환경에서 검증하더라도 여러 변경 사항이 통합된 상태에서 발생하는 빌드 오류나 기능 간 충돌은 배포 시점에 확인될 가능성이 있다. 이 경우 문제가 발생하면, 어떤 변경에서 원인이 시작되었는지를 추적하는 데 추가적인 시간이 소요될 수 있다.</p>
</li>
<li>
<p>해결 방안</p>
<p>이러한 상황을 사전에 예방하기 위해, 배포 시점에 한 번에 검증하는 방식이 아니라 코드 변경이 발생할 때마다 통합 가능 여부를 자동으로 확인할 수 있는 CI 도입이 필요하다고 판단하였다. CI를 통해 빌드 및 기본적인 검증을 수행함으로써, 빅뱅 배포 환경에서도 통합 리스크를 사전에 분산시키고 검증 비용을 줄이고자 한다.</p>
</li>
</ul>
<h1>CI 도구 선정 - Github Actions</h1>
<ul>
<li>
<p>도구 비교</p>
<ul>
<li>
<p>팀에서 형상 관리 도구를 github로 하기로 하여 github 연계가 가능한 도구들 위주로 비교 진행</p>

비교 항목 | GitHub Actions | Jenkins | Travis CI | Azure Pipelines | Circle CI
-- | -- | -- | -- | -- | --
GitHub 연계 방식 | GitHub 내장 CIPR·커밋 이벤트와 기본 통합 | Webhook 및 GitHub 플러그인 설정 필요 | GitHub OAuth 연동 기반 | GitHub OAuth 연동 기반 | GitHub OAuth 연동 기반
CI 트리거 구성 | push, pull_request 등 이벤트 기반 | Job 및 트리거를 별도 설정 | 기본 push/PR 트리거 제공 | 기본 push/PR 트리거 제공 | 기본 push/PR 트리거 제공
설정 관리 방식 | YAML 기반 워크플로 파일 | Jenkinsfile(Groovy) | .travis.yml 파일 | YAML 기반 파이프라인 설정 | .circleci/config.yml 설정 파일
산출물 관리 | CI 실행 결과를 아티팩트로 저장, 보관 기간 설정 가능 |   |   |   |  
500MB까지 무료 | 아티팩트 보관 가능하나, 스토리지 직접 관리 필요 | 기본 아티팩트 업로드 지원 |   |   |  
서비스 이용 시 무제한 | 아티팩트 저장 및 보관 정책 설정 가능 | 아티팩트 및 워크스페이스 저장 지원 |   |   |  
초기 도입 부담 | 별도 인프라 없이 즉시 사용 가능 | CI 서버 및 러너 인프라 구축 필요 | SaaS 기반으로 간단 | Azure 계정 필요, 비교적 간단한 초기 도입 | SaaS 기반, 초기 설정 간단
  |   |   |   |   |  
유지보수 난이도 | 낮음(GitHub 관리형) | 높음(서버, 플러그인 관리) | 낮음 | 중간(Azure 리소스 관리 필요) | 낮음(관리형 서비스)
비용 | 월 2,000분 무료 |   |   |   |  
추가 $0.008 / 분 |   |   |   |   |  
저장소 : 500MB까지 무료 | 오픈 소스, |   |   |   |  
인프라 비용 직접 부담 | 월 $13.75 |   |   |   |  
저장소 : 무료 | 월 1,800분 무료 (공개 프로젝트 무제한) | 월 6,000 크레딧 무료 |   |   |  


<p>도입 이유</p>
<ul>
<li>GitHub Actions 기본 UI는 실행 로그 중심으로 설계되어 있어, 테스트 결과 리포트나 분석 산출물을 구조적으로 확인·비교하기 어려움.</li>
<li>CI 실패 원인을 명확히 추적하기 위한 별도의 결과 보관 수단이 필요</li>
</ul>
<p>역할</p>
<ul>
<li>CI 실행 과정에서 생성된 테스트 결과 및 분석 로그를 저장</li>
</ul>
<p>기대 효과</p>
<ul>
<li>PR 단계에서 발생한 실패 원인을 빠르게 분석 가능</li>
<li>검증 이력을 기반으로 CI 문제를 추적 가능</li>
</ul>
<h1>파이프라인 단계별 구성 명세</h1>
<h2>초기 설정</h2>
<h3><strong>1) CI 설정 파일 구조</strong></h3>
<p>각 저장소는 .github/workflows/ci.yml 파일로 CI를 정의한다.</p>
<p><strong>주요 구성 요소</strong></p>
<ul>
<li>jobs: 저장소별 CI 작업 정의</li>
<li>steps: 체크아웃 → 환경 세팅 → 정적 분석/빌드/테스트 → 보안/품질 검사→ 아티팩트 업로드</li>
<li>if 조건: PR 대상 브랜치가 develop인지 main인지에 따라 보안/품질 검사 단계를 분기</li>
</ul>
<p><strong>핵심 트리거 설정</strong></p>
<ul>
<li>PR 대상 브랜치가 <strong>develop 또는 main</strong>일 때 실행</li>
<li><strong>develop 브랜치에 merge가 발생하는 경우</strong> push 이벤트로 실행하여 통합 상태를 재검증</li>
<li>PR에 커밋이 추가/수정되면 자동 재실행</li>
</ul>
<hr>
<h3><strong>2) 성공/실패 기준</strong></h3>
<p><strong>성공 조건</strong></p>
<ul>
<li>워크플로 내 실행된 모든 단계가 정상 종료(Exit code 0)</li>
<li>정적 분석에서 규칙 위반이 없을 것</li>
<li>빌드가 성공할 것</li>
<li>테스트가 성공할 것</li>
<li>SonarCloud Quality Gate가 통과할 것</li>
</ul>
<p><strong>실패 조건</strong></p>
<ul>
<li>정적 분석, 빌드, 테스트 중 하나라도 실패하면 워크플로는 실패 처리</li>
<li>SonarCloud Quality Gate가 실패하면 병합을 차단</li>
<li>위 조건 중 하나라도 충족하지 못하면 PR은 병합할 수 없다(Branch Protection의 Required Checks로 적용)</li>
</ul>
<hr>
<h3><strong>3) 캐시 적용 정책</strong></h3>
<ul>
<li>
<p>목적</p>
<ul>
<li>의존성 다운로드 시간을 단축하여 월 2,000분 제한 내에서 CI 효율 극대화</li>
<li>반복 실행 시 가장 많은 시간을 소모하는 의존성 다운로드 단계의 실행 시간을 최소화하는 것을 목표</li>
</ul>
</li>
<li>
<p>Backend (Gradle)</p>
<ul>
<li>캐시 경로: ~/.gradle/caches, ~/.gradle/wrapper</li>
<li>key: ${{ runner.os }}-gradle</li>
</ul>
<pre><code class="language-yaml">      - name: Cache Gradle
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle
</code></pre>
</li>
<li>
<p>Frontend (npm)</p>
<ul>
<li>캐시 경로: ~/.npm</li>
<li>key: ${{ runner.os }}-npm</li>
</ul>
<pre><code class="language-yaml">      - name: Cache npm
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-npm
</code></pre>
</li>
<li>
<p>AI (pip)</p>
<ul>
<li>캐시 경로: ~/.cache/pip</li>
<li>key: ${{ runner.os }}-pip</li>
</ul>
<pre><code class="language-yaml">      - name: Cache pip
        uses: actions/cache@v4
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip
</code></pre>
</li>
</ul>
<hr>
<h3><strong>4) 아티팩트 보관 정책</strong></h3>
<ul>
<li>GitHub Actions Artifacts를 사용한다.</li>
<li>실행 산출물(JAR, dist 등)은 저장하지 않는다.</li>
<li>보관 대상은 검증 이력 중심으로 제한한다.
<ul>
<li>정적 분석 결과(리포트/로그)</li>
<li>테스트 결과 리포트</li>
</ul>
</li>
<li>보관 기간은 GitHub Actions Artifacts 무료 저장 용량을 고려하여 7일으로 설정한다</li>
</ul>
<pre><code class="language-yaml">      - name: Upload Reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: frontend-analysis-test-${{ github.sha }}
          path: |
            reports/eslint-report.json
            coverage/**
            test-results/**
          retention-days: 7
</code></pre>
<hr>
<h3><strong>5) CI 실패 알림 정책(Discord)</strong></h3>
<ul>
<li>CI 실패 시 원인 공유 및 즉시 대응을 위해 Discord 채널로 알림을 전송한다.</li>
<li>알림은 실행 시간이 긴 main branch CI 동작 상황에서만 전송하여 채널 노이즈를 최소화한다.</li>
<li>실행 결과와 Github Actions 실행 링크를 포함하여 빠른 접근이 가능하도록 한다.</li>
</ul>
<pre><code class="language-yaml">       - name: Send Discord Notification
        if: github.event.pull_request.base.ref == 'main'
        run: |
        STATUS=&quot;${{ job.status }}&quot;
          if [ &quot;$STATUS&quot; = &quot;success&quot; ]; then
            MSG=&quot;CI 성공!&quot;
          else
            MSG=&quot;CI 실패! &lt;@&amp;${{ secrets.DISCORD_ROLE_ID }}&gt;&quot;
          fi

          RUN_URL=&quot;&lt;https://github.com/$&gt;{{ github.repository }}/actions/runs/${{ github.run_id }}&quot;
          curl -H &quot;Content-Type: application/json&quot; \\
               -X POST \\
               -d &quot;{\\&quot;content\\&quot;: \\&quot;${MSG}\\n[로그 확인하기](${RUN_URL})\\&quot;}&quot; \\
               ${{ secrets.DISCORD_WEBHOOK_URL }}
</code></pre>
<hr>
<p>백엔드 ci.yml</p>
<pre><code class="language-yaml">name: CI - Backend

on:
  pull_request:
    branches: [develop, main]
  push:
    branches: [develop]

jobs:
  backend-ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: &quot;21&quot;

      - name: Cache Gradle
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          cache-disabled: true

      - name: Static Analysis 
        run: ./gradlew pmdMain pmdTest --no-daemon

      - name: Build
        run: ./gradlew build --no-daemon -x test

      - name: Test
        run: ./gradlew test --no-daemon

      - name: SonarCloud Analysis
        if: github.event.pull_request.base.ref == 'main'
        uses: SonarSource/sonarcloud-github-action@v2
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        with:
          args: &gt;
            -Dsonar.projectKey=${{ secrets.SONAR_PROJECT_KEY }}
            -Dsonar.organization=${{ secrets.SONAR_ORGANIZATION }}

      - name: Upload Reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: backend-analysis-test-${{ github.sha }}
          path: |
            build/reports/pmd/**
            build/test-results/**
          retention-days: 7
          
       - name: Send Discord Notification
        if: github.event.pull_request.base.ref == 'main'
        run: |
          STATUS=&quot;${{ job.status }}&quot;
          if [ &quot;$STATUS&quot; = &quot;success&quot; ]; then
            MSG=&quot;✅ CI 성공!&quot;
          else
            MSG=&quot;❌ CI 실패! &lt;@&amp;${{ secrets.DISCORD_ROLE_ID }}&gt;&quot;
          fi

          RUN_URL=&quot;&lt;https://github.com/$&gt;{{ github.repository }}/actions/runs/${{ github.run_id }}&quot;
          curl -H &quot;Content-Type: application/json&quot; \\
               -X POST \\
               -d &quot;{\\&quot;content\\&quot;: \\&quot;${MSG}\\n🔗 [로그 확인하기](${RUN_URL})\\&quot;}&quot; \\
               ${{ secrets.DISCORD_WEBHOOK_URL }}
</code></pre>
<p>front ci.yml</p>
<pre><code class="language-yaml">name: CI - Frontend

on:
  pull_request:
    branches: [develop, main]
  push:
    branches: [develop]

jobs:
  frontend-ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js 20
        uses: actions/setup-node@v4
        with:
          node-version: &quot;20&quot;

      - name: Cache npm
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-npm

      - name: Install Dependencies
        run: npm ci

      - name: Static Analysis (ESLint -&gt; file)
        run: |
          mkdir -p reports
          npx eslint . -f json -o reports/eslint-report.json

      - name: Build 
        run: npm run build

      - name: Test 
        run: npm test -- --ci

      - name: SonarCloud Analysis 
        if: github.event.pull_request.base.ref == 'main'
        uses: SonarSource/sonarcloud-github-action@v2
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        with:
          args: &gt;
            -Dsonar.projectKey=${{ secrets.SONAR_PROJECT_KEY }}
            -Dsonar.organization=${{ secrets.SONAR_ORGANIZATION }}

      - name: Upload Reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: frontend-analysis-test-${{ github.sha }}
          path: |
            reports/eslint-report.json
            coverage/**
            test-results/**
          retention-days: 7
          
       - name: Send Discord Notification
        if: github.event.pull_request.base.ref == 'main'
        run: |
          STATUS=&quot;${{ job.status }}&quot;
          if [ &quot;$STATUS&quot; = &quot;success&quot; ]; then
            MSG=&quot;CI 성공!&quot;
          else
            MSG=&quot;CI 실패! &lt;@&amp;${{ secrets.DISCORD_ROLE_ID }}&gt;&quot;
          fi

          RUN_URL=&quot;&lt;https://github.com/$&gt;{{ github.repository }}/actions/runs/${{ github.run_id }}&quot;
          curl -H &quot;Content-Type: application/json&quot; \\
               -X POST \\
               -d &quot;{\\&quot;content\\&quot;: \\&quot;${MSG}\\n[로그 확인하기](${RUN_URL})\\&quot;}&quot; \\
               ${{ secrets.DISCORD_WEBHOOK_URL }}
</code></pre>
<p>ai ci.yml</p>
<pre><code class="language-yaml">name: CI - AI

on:
  pull_request:
    branches: [develop, main]
  push:
    branches: [develop]
jobs:
  ai-ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: &quot;3.11&quot;

      - name: Cache pip
        uses: actions/cache@v4
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip

      - name: Install Dependencies
        run: pip install -r requirements.txt

      - name: Static Analysis (Ruff -&gt; file)
        run: |
          mkdir -p reports
          ruff check . --output-format json &gt; reports/ruff-report.json

      - name: Test
        run: pytest -q --junitxml=reports/pytest-report.xml

      - name: SonarCloud Analysis
        if: github.event.pull_request.base.ref == 'main'
        uses: SonarSource/sonarcloud-github-action@v2
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        with:
          args: &gt;
            -Dsonar.projectKey=${{ secrets.SONAR_PROJECT_KEY }}
            -Dsonar.organization=${{ secrets.SONAR_ORGANIZATION }}

      - name: Upload Reports 
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: ai-analysis-test-${{ github.sha }}
          path: reports/**
          retention-days: 7
          
      - name: Send Discord Notification
        if: github.event.pull_request.base.ref == 'main'
        run: |
          STATUS=&quot;${{ job.status }}&quot;
          if [ &quot;$STATUS&quot; = &quot;success&quot; ]; then
            MSG=&quot;CI 성공!&quot;
          else
            MSG=&quot;CI 실패! &lt;@&amp;${{ secrets.DISCORD_ROLE_ID }}&gt;&quot;
          fi

          RUN_URL=&quot;&lt;https://github.com/$&gt;{{ github.repository }}/actions/runs/${{ github.run_id }}&quot;
          curl -H &quot;Content-Type: application/json&quot; \\
               -X POST \\
               -d &quot;{\\&quot;content\\&quot;: \\&quot;${MSG}\\n[로그 확인하기](${RUN_URL})\\&quot;}&quot; \\
               ${{ secrets.DISCORD_WEBHOOK_URL }}
</code></pre>
<h1></h1>
<h1>(추가)CI 도입 전후의 변화(예: 빌드 시간 단축, 버그 발견 개선 사례 등)를 나타내는 지표나 사례.</h1>
<!-- notionvc: 4ed13790-19c6-4d35-b642-512ead635767 -->