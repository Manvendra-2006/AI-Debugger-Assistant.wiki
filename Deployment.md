<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Deployment</h1>
<h2>Overview</h2>
<p>The three services are deployed separately. Deploy them in this order since Backend depends on MCP Server being live first.</p>
<ol>
<li>MCP Server → Render</li>
<li>Backend → Render</li>
<li>Frontend → Vercel</li>
</ol>
<hr>
<h2>MCP Server on Render</h2>
<ol>
<li>Go to Render and create a new Web Service.</li>
<li>Connect your GitHub repository.</li>
<li>Set the Root Directory to <code>MCP Server</code>.</li>
<li>Set the Build Command to <code>npm install</code>.</li>
<li>Set the Start Command to <code>node index.js</code>.</li>
<li>No environment variables are needed.</li>
<li>Deploy and note the URL — you will need it for the Backend.</li>
</ol>
<hr>
<h2>Backend on Render</h2>
<ol>
<li>Create another new Web Service on Render using the same repository.</li>
<li>Set the Root Directory to <code>Backend</code>.</li>
<li>Set the Build Command to <code>npm install</code>.</li>
<li>Set the Start Command to <code>node server.js</code>.</li>
<li>Add the following environment variables in the Render dashboard:</li>
</ol>

Variable | Value
-- | --
PORT | 3000
MONGO_URL | Your MongoDB Atlas connection string
JWT_TOKEN | Your JWT secret key
GROQ_API_KEY | Your Groq API key
MCP_SERVER_URL | The Render URL of your MCP Server


<hr>
<h2>Free Tier Note</h2>
<p>Render free tier services spin down after a period of inactivity. The first request after idle may take 30 to 60 seconds while the service wakes up. This is expected behavior on the free plan.</p></body></html><!--EndFragment-->
</body>
</html>