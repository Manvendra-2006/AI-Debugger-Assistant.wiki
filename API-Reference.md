<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API Reference</h1>
<p>Base URL (local): <code>http://localhost:3000/api</code><br>
Base URL (production): <code>https://ai-debugger-assistant-2.onrender.com/api</code></p>
<p>Protected routes require an <code>Authorization: Bearer &lt;token&gt;</code> header.</p>
<hr>
<h2>Auth Routes</h2>
<h3>POST /api/auth/register</h3>
<p>Registers a new user with email and password.</p>
<p>Request body:</p>
<pre><code class="language-json">{
  "name": "Manvendra",
  "email": "user@example.com",
  "password": "yourpassword"
}
</code></pre>
<p>Response <code>201</code>:</p>
<pre><code class="language-json">{
  "message": "User registered successfully"
}
</code></pre>
<hr>
<h3>POST /api/auth/login</h3>
<p>Logs in with email and password and returns a JWT token.</p>
<p>Request body:</p>
<pre><code class="language-json">{
  "email": "user@example.com",
  "password": "yourpassword"
}
</code></pre>
<p>Response <code>200</code>:</p>
<pre><code class="language-json">{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "64abc...",
    "name": "Manvendra",
    "email": "user@example.com"
  }
}
</code></pre>
<hr>
<h3>POST /api/auth/google</h3>
<p>Verifies a Firebase Google ID token and returns a JWT token.</p>
<p>Request body:</p>
<pre><code class="language-json">{
  "idToken": "Firebase ID token from signInWithPopup"
}
</code></pre>
<p>Response <code>200</code>:</p>
<pre><code class="language-json">{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "64abc...",
    "name": "Manvendra",
    "email": "user@gmail.com"
  }
}
</code></pre>
<hr>
<h3>POST /api/auth/logout</h3>
<p>Blacklists the current token. Requires authentication.</p>
<p>Response <code>200</code>:</p>
<pre><code class="language-json">{
  "message": "Logged out successfully"
}
</code></pre>
<hr>
<h2>File Routes</h2>
<h3>POST /api/files/upload</h3>
<p>Uploads a project ZIP file with a debug prompt. The backend extracts the project and runs the AI agent loop. Returns the AI's debug report.</p>
<p>Requires authentication. Content type must be <code>multipart/form-data</code>.</p>
<p>Form fields:</p>

Field | Type | Description
-- | -- | --
file | File (.zip) | The project ZIP file
prompt | String | Description of the bug or error

</body></html><!--EndFragment-->
</body>
</html>