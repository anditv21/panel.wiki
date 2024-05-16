<details>
<summary>Examples</summary>
<ul>
  <li><a href="https://github.com/spawnfdgod/znix-panel-loader">C# Console Loader by spawnfdgod</a> (designed for the original panel)</li>
  <li><a href="https://github.com/anditv21/panel/tree/main/.examples/CSharp-API-Example">C# Windows Forms Loader by anditv21</a></li>
  <li><s><a href="https://github.com/Jasmisek/znix-panel-loader">C++ Loader by Jasmisek</a> (designed for the original panel)</s></li>
  <li><a href="https://github.com/anditv21/panel/issues/150">C++ Example by fyta__</a></li>
  <li><a href="https://github.com/anditv21/panel/tree/main/bot">Discord Bot Example by anditv21</a></li>
  <li><a href="https://github.com/anditv21/panel/tree/main/.examples/JavaScript-API-Example">JavaScript API-Example by anditv21</a></li>
  <li><a href="https://github.com/anditv21/panel/tree/main/.examples/Python-API-Example">Python API-Example by anditv21</a></li>
  <li><a href="https://github.com/anditv21/panel/tree/main/.examples/Typescript-API-Example">Typescript API-Example by Ghostboy</a></li>

  
</ul>
</details>
<details>

<summary>API-Usage</summary>

Note: User pass and hwid has to be sent in base64 format.

<ul>

<li>Send user data in JSON format on call</li>
<table>
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Type</th>
      <th>Description</th>
      <th>Required</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>user</td>
      <td>string</td>
      <td>Username</td>
      <td>True</td>
    </tr>
    <tr>
      <td>pass</td>
      <td>string</td>
      <td>Password (base64encoded)</td>
      <td>True</td>
    </tr>
    <tr>
      <td>hwid</td>
      <td>string</td>
      <td>HWID (base64encoded)</td>
      <td>True</td>
    </tr>
    <tr>
      <td>key</td>
      <td>string</td>
      <td>Key from config file</td>
      <td>True</td>
    </tr>
  </tbody>
</table>
<b><code>GET /api.php</code></b>


<ul><li>Usage: <code>api.php?user={username}&pass={password}&hwid={hwid}&key={key}</code></li>

<li>Example: <code>api.php?user=admin&pass=YWRtaW4=&hwid=aHdpZA==&key=yes</code></li></ul>

  

</ul>

<i>There are already <a  href="https://github.com/anditv21/panel/tree/main/.examples/">API examples</a> for some popular languages.</i>

</details>