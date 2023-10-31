<h1>Please check <b>setup.php</b> and <a href="https://github.com/anditv21/panel/wiki/Common-issues">Common issues</a> after you are done with the setup before you contact me/create an issue.</h1>
<details>
<summary>Setup</summary>
<ol>
  <li>Download the latest Release ZIP and the db.sql file from <a href="https://github.com/anditv21/panel/releases/latest/">here.</a></li>
  <li>Extract the files and upload them to your PHP host.</li>
  <li>Create a new database in PHPMyAdmin, import the contents of the db.sql.</li>
  <li>Rename Database file to Database.php.</li>
  <li>Edit the Database.php file to include your database credentials.</li>
  <li>Upload the x.exe file in the panel's main directory.</li>
  <li>Log in to the panel using default credentials, then change the password to a secure one.</li>
  <li>Edit the Config.php file to set the name and description of your website, and set a secure API key for authenticating requests.</li>
  <li>Rename the DiscordConfig file to DiscordConfig.php.</li>
  <li>Create a new Discord application to integrate with the panel.</li>
  <li>Copy the panel's profile URL and add it as a redirect URL in the Discord application.</li>
  <li>Fill in your Discord logging webhook URL(s) in the DiscordConfig.php file to allow the panel to send messages to Discord.</li>
</ol>

  
<p>NOTE: Make sure php has full access to /usercontent/avatar otherwise no avatar can be downloaded from discord.</p>
</details>

<details>
  <summary>Setup-Video</summary>
  <a href="https://youtu.be/dnluF-0eRp0" target="_blanlk">Watch the Setup Tutorial on YouTube</a>
</details>
<hr>
  <details>
  <summary>Setup Cloudflare Turnstile captcha</summary>
  <ol>
  <li>Got to your cloudflare <a href="https://dash.cloudflare.com/">dashboard</a>.</li>
  <li>Click in the sidebar on the left side on Turnstile.</li>
  <li>Click on "Add Site". Enter a nickname for the site and the domain you are using.</li>
  <li>Select your prefered widget mode & click "Save".</li>
  <li>Go to the system settings in the panel.</li>
  <li>Paste your Site secret and click "update."</li>
  <li>Paste your Site key and click "update".</li>
  </ol>
</details>
  <details>
  <summary>Setup hCaptcha</summary>
  <ol>
  <li>Got to your hCaptcha <a href="https://dashboard.hcaptcha.com/">dashboard</a>.</li>
  <li>Click on "Add Site". Enter a nickname for the site and the domain you are using.</li>
  <li>Select your prefered passing Threshold & click "Save".</li>
  <li>Go to the system settings in the panel.</li>
  <li>Paste your Site secret and click "update".</li>
  <li>Paste your Site key and click "update".</li>
  </ol>
</details>
  <details>
  <summary>Setup reCaptcha</summary>
  <ol>
  <li>Got to your reCaptcha <a href="https://www.google.com/recaptcha/admin">admin console</a>.</li>
  <li>Click on the + icon in the top right corner.</li>
  <li>Enter a label for your domain.</li>
  <li>Select your prefered reCaptcha type.</li>
  <li>Enter he domain you are using & press "Submit".</li>
  <li>Go to the system settings in the panel.</li>
  <li>Paste your Site secret and click "update".</li>
  <li>Paste your Site key and click "update".</li>
  </ol>
</details>





