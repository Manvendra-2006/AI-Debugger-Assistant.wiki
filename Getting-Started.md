<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started</h1>
<h2>Prerequisites</h2>
<ul>
<li>Node.js v18 or higher</li>
<li>MongoDB (local or Atlas)</li>
<li>Groq API key from https://console.groq.com</li>
<li>Firebase project from https://console.firebase.google.com</li>
</ul>
<h2>Startup Order</h2>
<p>Always start services in this order. Backend depends on MCP Server being available first.</p>
<ol>
<li>MCP Server (port 4000)</li>
<li>Backend (port 3000)</li>
<li>Frontend (port 5173)</li>
</ol>
<h2>MCP Server</h2>
<pre><code class="language-bash">cd "MCP Server"
npm install
npm run dev
</code></pre>
<h2>Backend</h2>
<pre><code class="language-bash">cd Backend
npm install
npm run dev
</code></pre>
<p>Create a <code>.env</code> file inside the <code>Backend</code> folder:</p>
<pre><code>PORT=3000
MONGO_URL=your_mongodb_connection_string
JWT_TOKEN=your_jwt_secret_key
GROQ_API_KEY=your_groq_api_key
MCP_SERVER_URL=http://localhost:4000
</code></pre>
<h2>Frontend</h2>
<pre><code class="language-bash">cd Frontend/Debugger
npm install
npm run dev
</code></pre>
<p>Create a <code>.env</code> file inside the <code>Frontend/Debugger</code> folder:</p>
<pre><code>VITE_API_URL=http://localhost:3000/api
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_APP_ID=your_firebase_app_id
</code></pre>
<h2>Environment Variables</h2>
<h3>Backend</h3>

Variable | Description
-- | --
PORT | Express server port
MONGO_URL | MongoDB connection string
JWT_TOKEN | Secret key for signing JWT tokens
GROQ_API_KEY | Groq AI API key
MCP_SERVER_URL | URL where MCP Server is running

</body></html><!--EndFragment-->
</body>
</html>