<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Email Service</h1><h2>Overview</h2><p>The Email Service module enables AI Debugger Assistant to send transactional emails using <strong>Nodemailer</strong> with <strong>Google OAuth2 Authentication</strong>.</p><p>This service is responsible for:</p><ul><li><p>User registration emails</p></li><li><p>Welcome messages</p></li><li><p>Account notifications</p></li><li><p>Future password reset emails</p></li><li><p>Security and verification emails</p></li></ul><p>Instead of storing an email password, OAuth2 is used to provide secure access to Gmail.</p><hr><h2>Features</h2><ul><li><p>Gmail OAuth2 Authentication</p></li><li><p>Secure email delivery</p></li><li><p>HTML and Plain Text support</p></li><li><p>Registration welcome emails</p></li><li><p>Environment variable configuration</p></li><li><p>Connection verification on startup</p></li></ul><hr><h2>Architecture</h2><pre><code class="language-text">User Registration
        │
        ▼
AI Debugger Assistant
        │
        ▼
Email Service (Nodemailer)
        │
        ▼
Google OAuth2
        │
        ▼
Gmail SMTP Server
        │
        ▼
Recipient Inbox
</code></pre><hr><h2>Environment Variables</h2><p>Create a <code inline="">.env</code> file and configure the following variables:</p><pre><code class="language-env">EMAIL_USER=your-email@gmail.com

CLIENT_ID=your-google-client-id

CLIENT_SECRET=your-google-client-secret

REFRESH_TOKEN=your-google-refresh-token
</code></pre><hr><h2>Email Transport Configuration</h2><p>The service uses Gmail with OAuth2 authentication.</p><pre><code class="language-javascript">const transporter = nodemailer.createTransport({
  service: "gmail",
  auth: {
    type: "OAuth2",
    user: process.env.EMAIL_USER,
    clientId: process.env.CLIENT_ID,
    clientSecret: process.env.CLIENT_SECRET,
    refreshToken: process.env.REFRESH_TOKEN,
  },
});
</code></pre><hr><h2>Connection Verification</h2><p>Before sending emails, the transporter verifies the connection.</p><pre><code class="language-javascript">transporter.verify((error, success) =&gt; {
  if (error) {
    console.error(error);
  } else {
    console.log("Email server is ready");
  }
});
</code></pre><p>This ensures that OAuth credentials are valid and Gmail is reachable.</p><hr><h2>Sending Emails</h2><p>The <code inline="">sendEmail()</code> helper function is responsible for sending emails.</p><h3>Parameters</h3>
Parameter | Description
-- | --
to | Recipient email address
subject | Email subject
text | Plain text content
html | HTML email content

<h3>Example</h3><pre><code class="language-javascript">await sendEmail(
  "user@example.com",
  "Welcome",
  "Welcome to AI Debugger Assistant",
  "&lt;h1&gt;Welcome&lt;/h1&gt;"
);
</code></pre><hr><h2>Registration Email Workflow</h2><p>When a user successfully registers:</p><ol><li><p>Registration is completed.</p></li><li><p>User details are stored.</p></li><li><p><code inline="">sendRegistrationEmail()</code> is executed.</p></li><li><p>A welcome email is delivered.</p></li></ol><h3>Workflow</h3><pre><code class="language-text">User Signup
      │
      ▼
Account Created
      │
      ▼
sendRegistrationEmail()
      │
      ▼
sendEmail()
      │
      ▼
Gmail OAuth2
      │
      ▼
User Receives Welcome Email
</code></pre><hr><h2>Welcome Email Template</h2><h3>Subject</h3><pre><code class="language-text">Welcome to AI Debugger Assistant
</code></pre><h3>Email Content</h3><pre><code class="language-html">&lt;p&gt;Hello User,&lt;/p&gt;

&lt;p&gt;
Thank you for registering at AI Debugger Assistant.
We're excited to have you on board!
&lt;/p&gt;

&lt;p&gt;
Best Regards,&lt;br&gt;
The AI Team
&lt;/p&gt;
</code></pre><hr><h2>Security Considerations</h2><h3>OAuth2 Authentication</h3><p>OAuth2 eliminates the need to store Gmail passwords directly.</p><h3>Environment Variables</h3><p>Store all credentials in environment variables.</p><p>Never commit:</p><pre><code class="language-text">CLIENT_SECRET
REFRESH_TOKEN
EMAIL_USER
</code></pre><p>to a public repository.</p><h3>Git Ignore</h3><pre><code class="language-gitignore">.env
</code></pre><hr><h2>Error Handling</h2><p>Email delivery errors are captured and logged.</p><pre><code class="language-javascript">catch(error){
   console.error("Error sending email:", error);
}
</code></pre><p>This helps diagnose:</p><ul><li><p>Invalid OAuth credentials</p></li><li><p>Gmail authentication failures</p></li><li><p>Network issues</p></li><li><p>Expired refresh tokens</p></li></ul><hr><h2>Future Enhancements</h2><ul><li><p>Password reset emails</p></li><li><p>Email verification system</p></li><li><p>Bug report delivery</p></li><li><p>Debug analysis reports</p></li><li><p>Admin alert notifications</p></li><li><p>Email templates using Handlebars</p></li><li><p>Queue-based email processing</p></li></ul><hr><h2>Related Pages</h2><ul><li><p>Authentication</p></li><li><p>User Management</p></li><li><p>API Reference</p></li><li><p>Deployment</p></li><li><p>Security</p></li></ul></body></html><!--EndFragment-->
</body>
</html>