<h1>🌿 프론트엔드 CD(Continuous Deployment) 구축</h1>
<h2>📌 상황</h2>
<p>초기에는 PR에서 빌드 테스트만 통과하면 수동으로 S3에 업로드하고 CloudFront 캐시를 수동으로 초기화하는 방식으로 배포를 진행했지만,</p>
<p>이 방식은 <strong>작업 속도가 느리고</strong>, <strong>사람에 따라 실수가 발생할 수 있다는 문제</strong>가 있었다.</p>
<p>이를 해결하기 위해 <strong>GitHub Actions</strong>를 활용해 <strong>프론트엔드 자동 배포(CD)</strong> 파이프라인을 구축했다.</p>
<p>코드를 <code>dev</code> 또는 <code>fe</code> 브랜치에 푸시하면 자동으로 빌드가 실행되고, S3 업로드 및 CloudFront 캐시 무효화까지 자동으로 진행된다.</p>
<p>프론트엔드 개발 환경(<code>fe</code>)과 백엔드 통합 개발 환경 (<code>dev</code>), 운영 환경 (<code>main</code>)을 분리하여 배포하려고 했지만, 실제 운영 중인 서비스가 아니며 개발 환경을 두개나 만드는 것은 프로젝트 규모에 비해 리소스가 과하게 들 것이라고 예상되어 fe와 dev 브랜치에 푸시하면 빌드와 배포가 진행된다.</p>
<hr>
<h2>📌 동작 과정</h2>
<h3><strong>1. 동작 트리거</strong></h3>
<pre><code class="language-yaml">on:
  push:
    branches: [dev, fe]
</code></pre>

트리거 | 설명
-- | --
push | dev 또는 fe 브랜치로 코드를 푸시할 때 동작


<p>즉, 개발 환경(<code>fe</code>)과 <strong>운영 환경(<code>dev</code>)</strong> 두 브랜치에 push가 발생할 경우 자동으로 배포 프로세스가 실행된다.</p>
<hr>
<h3><strong>2. 실행 환경</strong></h3>
<pre><code class="language-yaml">runs-on: ubuntu-latest
</code></pre>
<ul>
<li>GitHub Actions에서 제공하는 <strong>최신 Ubuntu 환경</strong>에서 실행</li>
<li>프론트엔드 빌드에 필요한 Node.js, pnpm 등을 자동 설치</li>
</ul>
<hr>
<h3><strong>3. 주요 동작 단계</strong></h3>
<h3><strong>1) 코드 체크아웃</strong></h3>
<pre><code class="language-yaml">- name: Checkout code
  uses: actions/checkout@v4
</code></pre>
<ul>
<li>레포지토리의 소스 코드를 체크아웃</li>
<li>이후 빌드 및 배포 작업에서 이 코드를 사용</li>
</ul>
<hr>
<h3><strong>2) Node.js 설치</strong></h3>
<pre><code class="language-yaml">- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 22
</code></pre>
<ul>
<li>Node.js 22 버전을 설치</li>
</ul>
<hr>
<h3><strong>3) PNPM 설치</strong></h3>
<pre><code class="language-yaml">- name: Install PNPM
  uses: pnpm/action-setup@v2
  with:
    version: latest
</code></pre>
<ul>
<li>최신 버전의 pnpm을 설치</li>
</ul>
<hr>
<h3><strong>4) 프로젝트 의존성 설치</strong></h3>
<pre><code class="language-yaml">- name: Install dependencies
  working-directory: ./frontend
  run: pnpm install
</code></pre>
<ul>
<li><code>frontend</code> 디렉토리에서 <strong>pnpm install</strong>을 실행하여 필요한 패키지를 설치</li>
</ul>
<hr>
<h3><strong>5) 환경 변수(.env) 파일 생성</strong></h3>
<pre><code class="language-yaml">- name: Create .env file
  working-directory: ./frontend
  run: |
    echo &quot;VITE_API_URL=${{ secrets.VITE_API_URL }}&quot; &gt;&gt; .env
    echo &quot;.env file created:&quot;
    cat .env
</code></pre>
<ul>
<li>GitHub Secrets에 저장된 환경 변수(<code>VITE_API_URL</code>)을 사용해 <code>.env</code> 파일을 자동 생성</li>
</ul>
<hr>
<h3><strong>6) 프론트엔드 빌드</strong></h3>
<pre><code class="language-yaml">- name: Build FE
  working-directory: ./frontend
  run: pnpm run build
</code></pre>
<ul>
<li><code>pnpm run build</code> 명령어를 실행해 프로덕션 빌드</li>
<li>빌드 결과물은 <code>frontend/dist</code> 폴더에 생성</li>
</ul>
<hr>
<h3><strong>7) AWS Credentials 설정</strong></h3>
<pre><code class="language-yaml">- name: AWS Credentials 설정
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ secrets.FE_OIDC_ROLE_ARN }}
    aws-region: ${{ secrets.AWS_FE_REGION }}
</code></pre>
<ul>
<li>GitHub Actions에서 AWS IAM Role을 Assume하여 S3와 CloudFront에 접근할 수 있도록 인증을 설정</li>
<li>GitHub Secrets에서 역할 ARN(<code>FE_OIDC_ROLE_ARN</code>)과 AWS 리전(<code>AWS_FE_REGION</code>)을 불러옴</li>
</ul>
<hr>
<h3><strong>8) S3에 배포</strong></h3>
<pre><code class="language-yaml">- name: Sync to S3
  run: |
    if [[ &quot;${{ github.ref }}&quot; == &quot;refs/heads/dev&quot; ]]; then
      BUCKET=${{ secrets.S3_BUCKET_PROD }}
    else
      BUCKET=${{ secrets.S3_BUCKET_DEV }}
    fi
    aws s3 sync frontend/dist/ s3://$BUCKET --delete
</code></pre>
<ul>
<li>빌드된 프론트엔드 파일(<code>frontend/dist</code>)을 S3 버킷에 업로드</li>
<li><code>dev</code> 브랜치와 <code>fe</code> 브랜치에 따라 다른 S3 버킷을 사용</li>
<li><code>-delete</code> 옵션으로 기존 파일을 정리해 항상 최신 상태를 유지</li>
</ul>
<hr>
<h3><strong>9) CloudFront 캐시 무효화</strong></h3>
<pre><code class="language-yaml">- name: Invalidate CloudFront
  run: |
    if [[ &quot;${{ github.ref }}&quot; == &quot;refs/heads/dev&quot; ]]; then
      DISTRIBUTION_ID=${{ secrets.CLOUDFRONT_DISTRIBUTION_ID_PROD }}
    else
      DISTRIBUTION_ID=${{ secrets.CLOUDFRONT_DISTRIBUTION_ID_DEV }}
    fi
    aws cloudfront create-invalidation \\
      --distribution-id $DISTRIBUTION_ID \\
      --paths &quot;/*&quot;
</code></pre>
<ul>
<li>CloudFront 캐시를 무효화하여, 배포 후 즉시 최신 프론트엔드 파일을 제공</li>
<li>운영(<code>dev</code>)과 개발(<code>fe</code>) 브랜치에 따라 별도의 CloudFront 배포 ID를 사용</li>
</ul>
<!-- notionvc: e4ae5972-81b9-4dff-9426-7e1fdd0b6c8b -->