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

<h2>setup.php: "Please change your PHP version to <code>8.0</code> or higher"</h2>
<p>The panel needs certain functions that are only available in PHP 8.0. If you can't upgrade your PHP version, let me know and I'll try to help you out.</p>

<h2>setup.php: "PHP does not have read and write access to <code>usercontent/avatar</code>"</h2>

<p>To resolve this issue, you can set the directory owner to the PHP user using the command <code>sudo chown -R www-data /var/www/</code> on Linux. This will give PHP read and write access to the <code>usercontent/avatar</code> directory.</p>

<h2>Error 500: "Invalid command 'php_flag' perhaps misspelled or defined by a module not included in the server configuration"</h2>

<p>If you encounter this error message, it means that your web space uses apache and does not support the use of the <b>.htaccess</b> file. To fix this issue, you should delete the <b>.htaccess</b> file, as it is not necessary for your web space and may cause problems. The <b>.htaccess</b> file is only used to configure the PHP error log.</p>

<h3>I am always redirected to e.g /panel...</h3>

<p>If you are experiencing issues with incorrect redirects, it is likely due to an incorrect setting in the <b>app/core/Config.php</b> file. Double-check that the subdirectory in this file is set correctly, as this can affect how the application routes requests.</p>

<h3>MySQL Error: "Access denied for user 'username'@'localhost' (using password: YES)"</h3>

<p>This error means the MySQL user lacks the necessary database permissions. Check the username, password, and permissions.</p>


<h3>Do you still have a problem?</h3>

<p>Click <a href="https://github.com/anditv21/panel/issues/new/choose">here</a> to submit a bug report or feature request</p>