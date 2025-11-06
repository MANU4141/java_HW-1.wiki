<html>
<body>
<!--StartFragment--><html><head></head><body><p>좋아, 전체 내용을 <strong>영어로 자연스럽게 기술 문서 스타일로 번역</strong>해줄게.</p>
<hr>
<h1>HW1: Calculator in the Cloud</h1>
<h2>Overview</h2>
<p>This project is a <strong>client-server based calculator application</strong> implemented using Java Socket programming.<br>
The client sends arithmetic operation requests to the server, and the server <strong>performs the computation with proper exception handling</strong> and returns the result.</p>
<hr>
<h2>Project Structure</h2>
<pre><code>HW1_SRC/
 ├─ CN/
 │   ├─ CalculatorClient.java
 │   ├─ CalculatorServer.java
 │   └─ CalculatorTask.java
 └─ server_info.dat
</code></pre>
<p>All components (Client, Server, Worker Task) operate inside the <strong>CN</strong> package.</p>
<hr>
<h2>How to Run</h2>
<h3>1) Compile</h3>
<pre><code class="language-bash">javac CN/*.java
</code></pre>
<h3>2) Start the Server</h3>
<pre><code class="language-bash">java CN.CalculatorServer
</code></pre>
<h3>3) Run the Client (in a separate terminal)</h3>
<pre><code class="language-bash">java CN.CalculatorClient
</code></pre>
<hr>
<h2>Server-Client Communication Protocol (ASCII-based)</h2>

Type | Format | Description | Example
-- | -- | -- | --
Request | OP A B | Operator + two operands | ADD 10 20
Success Response | OK value | Successful result | OK 30
Error Response | ERR CODE | Returns an error code | ERR DIV_BY_ZERO


<hr>
<h2>Example server_info.dat</h2>
<pre><code>server.address=localhost
server.port=1234
</code></pre>
<p>If omitted, defaults to <code inline="">localhost:1234</code>.</p>
<hr>
<h2>Example Run (Terminal Output)</h2>
<pre><code>[Client] Connecting to localhost:1234
[Server] OK READY
&gt; ADD 10 20
[Server] OK 30
&gt; DIV 10 0
[Server] ERR DIV_BY_ZERO
&gt; QUIT
[Server] OK BYE
</code></pre>
<hr>
<p>필요하면 <strong>README.md 형식 + 마크다운 스타일 개선</strong>, 또는 <strong>보고서 형식</strong>으로도 만들어줄까?<br>
말만 해 😊</p></body></html><!--EndFragment-->
</body>
</html>