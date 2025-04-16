<h1>도입 배경</h1>
<h3><strong>“왜 이 설계를 택했는가 ?”</strong></h3>
<p>YOUTIL 프로젝트는 초기 단계에서는 빠른 기능 테스트와 프로토타입 개발이 핵심이기 때문에, 별도의 자동화 없이 <strong>단일 GCP 인스턴스에 직접 접속해 수동으로 코드를 배포하고 실행하는 방식(Big Bang)</strong> 을 사용합니다.</p>
<ul>
<li>GCP 프리티어를 활용하여 비용을 절감하고,</li>
<li>소규모 팀 내 빠른 실험을 위해 복잡한 배포 구조 없이 단일 서버로 구성합니다.</li>
<li>백엔드는 Spring Boot 기반이며, GCP 인스턴스에서 <code>git pull → 빌드 → 실행</code>하는 방식으로 배포합니다.</li>
<li>프론트는 GCP 인스턴스에서 Nginx 기반으로 수동 배포되며,</li>
<li>AI는 Hugging Face 모델을 저장하고 GCP 인스턴스에서 직접 서빙하는 구조입니다.</li>
</ul>
> ⚠️ **CI/CD는 아직 적용되지 않았습니다.**  
> 추후 GitHub Actions 및 Docker 기반 파이프라인으로 개선할 예정입니다.
<hr>

<h1><strong>배포 절차 설명서</strong></h1>
<h2>프론트 배포</h2>

<details>
<summary><strong>👀 스택</strong></summary>
<p>GCP Compute Engine + Nginx</p>
</details>

<details>
<summary><strong>🪧 구성 개요</strong></summary>

항목 | 설명
-- | --
코드 저장소 | https://github.com/100-hours-a-week/1-team-YouTIL-fe
서버 OS | Ubuntu
서버 사양 | e2-medium (vCPU 2개, 메모리 4GB)
환경 | Node.js 18+, npm
프레임워크 | React or Next.js
웹 서버 | Nginx (정적 파일 서빙)
빌드 위치 | /home/ubuntu/1-team-YouTIL-fe/
정적 배포 경로 | /var/www/youtil-fe/
<details>

<details>
<summary><strong>⚙️ 환경 설정</strong></summary>
<h3>1. 우분투 서버 기본 설정</h3>
<pre><code class="language-bash"># 패키지 업데이트
sudo apt update &amp;&amp; sudo apt upgrade -y

# 필수 유틸리티 설치
sudo apt install -y curl git unzip default-jdk
</code></pre>
<blockquote>
<p>☑️ Java는 OpenJDK 17 이상 필요</p>
<p>☑️ 서버 재부팅 후 <code>java -version</code>으로 설치 확인</p>
</blockquote>
<hr>
<h3>2. Gradle 설치 (Wrapper 방식 권장)</h3>
<pre><code class="language-bash"># Gradle은 프로젝트 내 gradlew로 빌드 가능하므로 별도 설치 생략 가능
# 혹시 수동으로 설치할 경우:

sudo apt install -y gradle
gradle -v  # 설치 확인
</code></pre>
<hr>
<h3>3. GitHub 연동</h3>
<pre><code class="language-bash"># Git 설치 및 사용자 정보 설정
sudo apt install -y git
git config --global user.name &quot;yourname&quot;
git config --global user.email &quot;your-email@example.com&quot;

# 백엔드 저장소 clone
git clone git@github.com:100-hours-a-week/1-team-YouTIL-be.git
</code></pre>
<blockquote>
<p>☑️ SSH 연동 시 ~/.ssh/id_rsa.pub 등록 필요</p>
<p>☑️ 퍼블릭 저장소는 HTTPS로도 clone 가능</p>
</blockquote>
<hr>
<h3>4. 방화벽 포트 열기 (포트 8000)</h3>
<pre><code class="language-bash"># UFW 방화벽이 설정된 경우 (Ubuntu 기본 방화벽 도구)
sudo ufw allow 8000/tcp
</code></pre>
<blockquote>
<p>☑️ GCP 콘솔에서도 VPC 네트워크 → 방화벽 규칙에서</p>
<p>포트 8000 인바운드 규칙을 허용해야 외부 접속 가능</p>
</blockquote>
<hr>
<h3>5. 백엔드 실행 경로 준비</h3>
<pre><code class="language-bash"># 프로젝트 경로 이동
cd ~/1-team-YouTIL-be

# 실행 파일은 build/libs/*.jar 로 생성됨
</code></pre>
<hr>
<h3>6. Spring Boot 실행</h3>
<pre><code class="language-bash">./gradlew build
cd build/libs
nohup java -jar *.jar &gt; ~/youtil-be.log 2&gt;&amp;1 &amp;
</code></pre>
<blockquote>
<p>☑️ 실행 후 tail -f ~/youtil-be.log 로 로그 확인</p>
<p>☑️ 포트 8000 접속 테스트: <code>curl &lt;http://localhost:8000/docs</code>&gt;</p>
</blockquote>

<details>


<h3>🛠 배포 절차</h3>
<h3>1. 서버 접속</h3>
<pre><code class="language-bash">ssh ubuntu@&lt;서버 IP&gt;
conda activate youtil
</code></pre>
<h3>2. Git 저장소 Pull</h3>
<pre><code class="language-bash">cd ~/youtil-be
git pull origin main
</code></pre>
<h3>3. 실행 중인 API 종료 (필요시)</h3>
<pre><code class="language-bash">lsof -i :8000
kill -9 &lt;PID&gt;
</code></pre>
<h3>4. FastAPI 재실행</h3>
<pre><code class="language-bash">nohup uvicorn inference:app --host 0.0.0.0 --port 8000 &gt; ~/youtil-api.log 2&gt;&amp;
</code></pre>
<h3>5. 확인</h3>
<pre><code class="language-bash">curl &lt;http://localhost:8000/docs&gt;
# 또는 http://&lt;서버 IP&gt;:8000/docs
</code></pre>

<details>
<summary><strong>✅ 배포 체크리스트</strong></summary>
<ul>
<li>[ ]  Cloud Storage 모델 최신화</li>
<li>[ ]  서버에 모델 최신화</li>
<li>[ ]  AI 서버 실행 상태</li>
</ul>
<h3>⚠️ 유의사항</h3>
<ul>
<li><strong>다운타임</strong> 발생: 기존 API 중단 후 재기동</li>
<li><strong>버전 관리 어려움</strong>: 로그나 배포 버전 히스토리 불분명</li>
<li><strong>복구 어려움</strong>: 롤백을 위한 아티팩트 관리 필요</li>
<li><strong>환경 오염 위험</strong>: 수동 환경 설정 실수로 의존성 충돌 가능</li>
</ul>
<h3>🔧 향후 개선 제안</h3>
<ul>
<li>GitHub Actions + FastAPI 테스트/배포 자동화</li>
<li><code>Dockerfile</code> 기반 환경 통일 → 컨테이너화 배포 (vllm도 포함)</li>
<li>GCP Cloud Logging + Alert → 디스코드/슬랙 연동</li>
<li>systemd 서비스 등록으로 안정적 재기동 구조 구성</li>
<li>VLLM 서버 → OpenAI compatible endpoint로 추론용 API 제공</li>
<li>ECR + GKE 배포 전환으로 확장성 확보 (멀티 모델 대응 등)</li>
</ul>
<h1><strong>아키텍처 다이어그램</strong></h1>
<h2>아키텍처</h2>
<p><img src="attachment:8df58a87-7eee-415f-9c3c-326adcd5d4aa:image.png" alt="image.png"></p>
<h2>배포 파이프라인</h2>
<p><img src="attachment:ba50de0e-9f6e-475c-aa2f-3248d10f48da:image.png" alt="image.png"></p>
<hr>
<h1>한계</h1>
<ul>
<li>수동 작업으로 인한 인적 오류 : 모든 배포가 Git pull, 빌드, 실행까지 수동으로 이뤄지기 때문에, 명령어 오타, 설정 누락, 빌드 실패 등의 인적 실수 가능성이 큼. 특히 프론트(Nginx 설정), 백엔드(포트 충돌), AI(모델 경로 오류)에서 실수가 발생할 수 있음.</li>
<li>버전 관리 및 가시성 부족 : 어떤 버전이 배포되어 있는지 식별이 어렵고, 롤백 시점이나 배포 이력을 추적할 수 있는 구조가 없음. (ex. <code>.jar</code> 백업 누락, 모델 버전 관리 미흡 등)</li>
<li>다운타임 발생 위험 : 백엔드나 AI 서버 재시작 시 기존 프로세스를 종료한 후 실행하기 때문에, 잠시라도 서비스가 중단됨. 무중단 배포 전략이 없어 실시간 사용자에게 영향 가능성 있음.</li>
<li>운영 자동화 미흡 : CI/CD 구조 없이 배포가 모두 수동이기 때문에, 작은 변경에도 반복적인 수작업이 필요함. 프론트 빌드 후 scp, 백엔드 <code>./gradlew build</code>, AI 모델 업데이트 등 매번 수작업으로 수행해야 함.</li>
<li>확장성 부족 : 단일 인스턴스 구조로 인해 모든 서비스가 하나의 서버에 의존함. 트래픽 증가 시 AI 모델 서빙이나 DB 연결 병목 발생 가능성 큼. 오토스케일링, 로드밸런서 미도입.</li>
<li>보안 설정 및 접근 제어 미흡 : GCP IAM 권한 관리, 방화벽 세분화, 비밀키/환경변수 보안 저장소 미적용 상태. 운영 환경과 테스트 환경이 명확히 분리되지 않아 위험.</li>
<li>서비스 간 통합 테스트 어려움 : 프론트-백엔드-AI가 독립적으로 수작업 배포되기 때문에, 전체 서비스가 연동된 상태에서의 통합 테스트가 어려움. 에러 발생 시 원인 추적이 복잡해짐.</li>
<li>모듈화/재사용성 제한 : Docker 등 컨테이너화가 되어 있지 않기 때문에, 환경 구성이 고정적이고 이식성이 떨어짐. 실험용 모델 배포 또는 새로운 테스트 환경 구성에 제약이 있음.</li>
</ul>
<!-- notionvc: c7e5558f-0063-42d2-99d5-6970a8a6710e -->