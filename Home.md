<h1>실행 및 설정 가이드</h1>
<p>Discord 필터링 봇을 <strong>직접 실행하기 위해 필요한 모든 절차</strong>를 안내합니다.</p>
<hr>
<h3>1️⃣ Discord 봇 생성 및 토큰 발급</h3>
<ol>
<li>Discord Developer Portal 접속</li>
<li><strong>[New Application] → 이름 입력 → [Create]</strong></li>
<li>왼쪽 메뉴에서 <strong>[Bot] → [Add Bot] → Yes, do it!</strong></li>
<li><strong>토큰 발급</strong>
<ul>
<li>&quot;Click to Reveal Token&quot; 클릭</li>
<li>이 값을 <code>.env</code>의 <code>DISCORD_TOKEN</code>에 넣을 예정이므로 복사해두세요.</li>
</ul>
</li>
</ol>
<hr>
<h3>2️⃣ 봇을 Discord 서버에 초대</h3>
<ol>
<li>좌측 메뉴 <strong>[OAuth2] → [URL Generator]</strong> 클릭</li>
<li><strong>Scopes</strong>: <code>bot</code></li>
<li><strong>Bot Permissions</strong>:
<ul>
<li><code>Read Messages/View Channels</code></li>
<li><code>Send Messages</code></li>
<li><code>Manage Webhooks</code></li>
<li><code>Read Message History</code></li>
<li><code>Manage Messages</code></li>
</ul>
</li>
<li>생성된 URL을 열어 자신이 관리하는 서버에 봇을 초대하세요.</li>
</ol>
<hr>
<h3>3️⃣ 프로젝트 클론 및 의존성 설치</h3>
<pre><code class="language-bash">git clone &lt;https://github.com/ROOM1ghouls/discord_bot.git&gt;
cd discord_bot
pip install -r requirements.txt
</code></pre>
<blockquote>
<p>Python 3.11 이상이 설치되어 있어야 하며, requirements.txt에 필요한 모든 라이브러리가 포함되어 있습니다.</p>
</blockquote>
<hr>
<h3>4️⃣ 환경 변수 설정 (.env)</h3>
<p>프로젝트 루트 디렉토리에 <code>.env</code> 파일을 만들고 아래처럼 작성합니다:</p>
<pre><code>DISCORD_TOKEN=발급받은_디스코드_봇_토큰
BACKEND_BASE_URL=https://agaricleaner.onrender.com
</code></pre>
<p>예시:</p>
<pre><code>DISCORD_TOKEN=MTE1NzU...0xOT
BACKEND_BASE_URL=https://agaricleaner.onrender.com
</code></pre>
<blockquote>
<p>BACKEND_BASE_URL은 다음과 같은 REST API를 제공하는 백엔드 서버 주소여야 합니다:</p>
<ul>
<li><code>POST /users/{server_id}/{user_id}</code> : 유해성 분석</li>
<li><code>GET /gpt/?content=...</code> : 메시지 순화</li>
</ul>
</blockquote>
<hr>
<h3>5️⃣ 실행</h3>
<pre><code class="language-bash">python main.py
</code></pre>
<p>정상적으로 실행되면 다음과 같은 로그가 출력됩니다:</p>
<pre><code>[Bot Ready] Logged in as FilterBot (id=1234567890123)
</code></pre>
<hr>
<h3>✅ 테스트 방법</h3>
<ol>
<li>봇을 초대한 디스코드 채널에서 일반 유저 계정으로 욕설/악플 메시지 입력</li>
<li>봇이 해당 메시지를 <strong>자동 삭제</strong></li>
<li><code>&quot;⚠️ 악플 검열 중입니다…”</code> 메시지 표시</li>
<li>이후 Webhook을 통해 <strong>원 작성자의 이름/프로필로 순화된 메시지</strong>가 다시 전송되는지 확인</li>
</ol>
<hr>
<h3>🧩 예외 상황 &amp; 해결</h3>

현상 | 원인 및 해결
-- | --
Webhook 메시지 전송 안 됨 | 봇에 Manage Webhooks 권한이 없는 경우 / Webhook이 삭제됨
실행은 되지만 아무 반응 없음 | .env 설정 값이 잘못되었거나 백엔드 서버가 작동하지 않음


<!-- notionvc: 5834c775-9065-424b-8c58-8054648e81a8 -->