<h2>C# Example: Error CS0246 The type or namespace name '....' could not be found...</h2>
<p>
<details>
<summary>Click to see fix</summary>
<ol>
  <li>Right-click on the project name to open a context menu.</li>
  <li>In the context menu, select "Manage NuGet Packages..." option.</li>
  <li>This will open the "NuGet Package Manager" window.</li>
  <li>Click on the "Restore" button in the top-right corner of the "NuGet Package Manager" window.</li>
</ol> 
</details>
</p>

<h2>Discord Bot Example: Value error: Invalid response format: 'status' not found or not 'success'</h2>
<p>
<details>
<summary>Click to see fix for Linux</summary>

<ol>
  <h1>Linux:</h1>
  <li>Run <code>ifconfig | grep -oE 'inet [0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' | awk '{print $2}'
</code>
or
<code>ip addr | grep -oE 'inet [0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' | awk '{print $2}'
</code>
</li>

  <li>Copy your IP Address.</li>
  <li>Click on Admin in the panel navbar.</li>
  <li>Click on IP Whitelist.</li>
  <li>Add the IP Address you copied before.</li>
</ol> 
</details>
</p>


<p>
<details>
<summary>Click to see fix for Windows</summary>

<ol>
  <h1>Windows:</h1>
  <li>Run the bot on the same server as the api.</li>
  or
  <li>Go to <a href="https://www.ipchicken.com/">IP Chicken</a> on the device on which the bot should run.</li>
  <li>Click on Admin in the panel navbar.</li>
  <li>Click on IP Whitelist.</li>
  <li>Add the IP Address from IP Chicken.</li>
</ol> 
</details>
</p>


<h2>setup.php: "Please change your PHP version to <code>8.0</code> or higher"</h2>
<p>The panel needs certain functions that are only available in PHP 8.0.x</p>

<h2>setup.php: "PHP does not have read and write access to <code>usercontent/avatar</code>"</h2>

<p>To resolve this issue, you can set the directory owner to the PHP user using the command <code>sudo chown -R www-data /var/www/</code> on Linux. This will give PHP read and write access to the <code>usercontent/avatar</code> directory.</p>

<h2>Error 500: "Invalid command 'php_flag' perhaps misspelled or defined by a module not included in the server configuration"</h2>

<p>If you encounter this error message, it means that your web space uses apache and does not support the use of the <b>.htaccess</b> file. To fix this issue, you should delete the <b>.htaccess</b> file, as it is not necessary for your web space and may cause problems. The <b>.htaccess</b> file is only used to configure the PHP error log.</p>
<hr>
<h3>I am always getting redirected to e.g /panel...</h3>

<p>If you are experiencing issues with incorrect redirects, it is likely due to an incorrect setting in the <b>app/core/Config.php</b> file. Double-check that the subdirectory in this file is set correctly, as this can affect how the application routes requests. (and check the setup.php)</p>
<hr>
<h3>MySQL Error: "Access denied for user 'username'@'localhost' (using password: YES)"</h3>
<p>This error means the MySQL user lacks the necessary database permissions. Check the username, password, and permissions.</p>
<hr>
<h3>"No such file or directory in C:\xampp\htdocs\..."</h3>
<p>The panel doesn't work with xampp. Please use a free hoster if you want to test it.</p>
<hr>
<h3>Other problems when using free hoster</h3>
<p>
The hosters <b>infinityfree </b> and <b>epizy</b> can <b>NOT</b> be used to host the panel.

<h1>Free host alternatives:</h1>

<a href="https://www.000webhost.com/">000webhost</a>
<br>
<a href="https://www.awardspace.com/">awardspace</a>
<br>
<a href="https://byet.host/">byte-host</a>
</p>

<h1>Cheap paid host alternatives:</h1>

<a href="https://www.hetzner.com/webhosting/">Hetzner</a>
<br>
<a href="https://www.digitalocean.com/products/cloudways/">Digital Ocean</a>
<br>
<a href="https://www.ionos.com/hosting/web-hosting/">IONOS</a>
</p>
<hr>
<h3>Do you still have a problem?</h3>

<p>Click <a href="https://github.com/anditv21/panel/issues/new/choose">here</a> to submit a bug report or feature request</p>