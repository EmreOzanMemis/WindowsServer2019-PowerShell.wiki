<p>Event log kayıtlarında arama yaparak RDP logon ve logoff kayıtlarını filtreleyebilecek ve size listeleyecek bu script ile bir &ccedil;ok raporlama ger&ccedil;ekleştirebilirsiniz. ID ve type girişlerini d&uuml;zenleyerek scripti kendinize g&ouml;re d&uuml;zenleyebilirsiniz.  Kullanım amacı RDP sessionlarını tespit etmek i&ccedil;in hazırlanan aşağıdaki kod ile hangi kullanıcı hangi tairh ve saatte giriş yapmış ne zaman &ccedil;ıkış yapmış g&ouml;r&uuml;nt&uuml;leyebilirsiniz.</p>
<p>&nbsp;</p>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">$logs = get-eventlog system -ComputerName powershell-ozan -source Microsoft-Windows-Winlogon -After (Get-Date).AddDays(-7);
$res = @(); ForEach ($log in $logs) {if($log.instanceid -eq 7001) {$type = "Logon"} Elseif ($log.instanceid -eq 7002){$type="Logoff"} Else {Continue} $res += New-Object PSObject -Property @{Time = $log.TimeWritten; "Event" = $type; User = (New-Object System.Security.Principal.SecurityIdentifier $Log.ReplacementStrings[1]).Translate([System.Security.Principal.NTAccount])}};
$res</pre>
<div class="preview">
<pre class="powershell"><span class="powerShell__variable">$logs</span>&nbsp;=&nbsp;<span class="powerShell__cmdlets">get-eventlog</span>&nbsp;system&nbsp;<span class="powerShell__operator">-</span>ComputerName&nbsp;powershell<span class="powerShell__operator">-</span>ozan&nbsp;<span class="powerShell__operator">-</span>source&nbsp;Microsoft<span class="powerShell__operator">-</span>Windows<span class="powerShell__operator">-</span>Winlogon&nbsp;<span class="powerShell__operator">-</span>After&nbsp;(<span class="powerShell__cmdlets">Get-Date</span>).AddDays(<span class="powerShell__operator">-</span>7);&nbsp;
<span class="powerShell__variable">$res</span>&nbsp;=&nbsp;@();&nbsp;<span class="powerShell__keyword">ForEach</span>&nbsp;(<span class="powerShell__variable">$log</span>&nbsp;<span class="powerShell__keyword">in</span>&nbsp;<span class="powerShell__variable">$logs</span>)&nbsp;{<span class="powerShell__keyword">if</span>(<span class="powerShell__variable">$log</span>.instanceid&nbsp;<span class="powerShell__operator">-</span>eq&nbsp;7001)&nbsp;{<span class="powerShell__variable">$type</span>&nbsp;=&nbsp;<span class="powerShell__string">"Logon"</span>}&nbsp;<span class="powerShell__keyword">Elseif</span>&nbsp;(<span class="powerShell__variable">$log</span>.instanceid&nbsp;<span class="powerShell__operator">-</span>eq&nbsp;7002){<span class="powerShell__variable">$type</span>=<span class="powerShell__string">"Logoff"</span>}&nbsp;<span class="powerShell__keyword">Else</span>&nbsp;{<span class="powerShell__keyword">Continue</span>}&nbsp;<span class="powerShell__variable">$res</span>&nbsp;<span class="powerShell__operator">+</span>=&nbsp;<span class="powerShell__cmdlets">New-Object</span>&nbsp;PSObject&nbsp;<span class="powerShell__operator">-</span>Property&nbsp;@{Time&nbsp;=&nbsp;<span class="powerShell__variable">$log</span>.TimeWritten;&nbsp;<span class="powerShell__string">"Event"</span>&nbsp;=&nbsp;<span class="powerShell__variable">$type</span>;&nbsp;User&nbsp;=&nbsp;(<span class="powerShell__cmdlets">New-Object</span>&nbsp;System.Security.Principal.SecurityIdentifier&nbsp;<span class="powerShell__variable">$Log</span>.ReplacementStrings[1]).Translate([System.Security.Principal.NTAccount])}};&nbsp;
<span class="powerShell__variable">$res</span></pre>
</div>
</div>
</div>
<div class="endscriptcode">&nbsp;</div>
<p>PowerShell &ccedil;ıktısı aşağıdaki gibidir.</p>
<p>&nbsp;</p>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">PS C:\Users\Administrator&gt; $logs = get-eventlog system -ComputerName powershell-ozan -source Microsoft-Windows-Winlogon -After (Get-Date).AddDays(-7);
PS C:\Users\Administrator&gt; $res = @(); ForEach ($log in $logs) {if($log.instanceid -eq 7001) {$type = "Logon"} Elseif ($log.instanceid -eq 7002){$type="Logoff"} Else {Continue} $res += New-Object PSObject -Property @{Time
 = $log.TimeWritten; "Event" = $type; User = (New-Object System.Security.Principal.SecurityIdentifier $Log.ReplacementStrings[1]).Translate([System.Security.Principal.NTAccount])}};
PS C:\Users\Administrator&gt; $res
 
Time                User                          Event
----                ----                          -----
31.05.2019 09:16:58 POWERSHELL-OZAN\Administrator Logon
30.05.2019 18:11:02 POWERSHELL-OZAN\Administrator Logoff
</pre>
<div class="preview">
<pre class="js">PS&nbsp;C:\Users\Administrator&gt;&nbsp;$logs&nbsp;=&nbsp;get-eventlog&nbsp;system&nbsp;-ComputerName&nbsp;powershell-ozan&nbsp;-source&nbsp;Microsoft-Windows-Winlogon&nbsp;-After&nbsp;(Get-<span class="js__object">Date</span>).AddDays(-<span class="js__num">7</span>);&nbsp;
PS&nbsp;C:\Users\Administrator&gt;&nbsp;$res&nbsp;=&nbsp;@();&nbsp;ForEach&nbsp;($log&nbsp;<span class="js__operator">in</span>&nbsp;$logs)&nbsp;<span class="js__brace">{</span><span class="js__statement">if</span>($log.instanceid&nbsp;-eq&nbsp;<span class="js__num">7001</span>)&nbsp;<span class="js__brace">{</span>$type&nbsp;=&nbsp;<span class="js__string">"Logon"</span><span class="js__brace">}</span>&nbsp;Elseif&nbsp;($log.instanceid&nbsp;-eq&nbsp;<span class="js__num">7002</span>)<span class="js__brace">{</span>$type=<span class="js__string">"Logoff"</span><span class="js__brace">}</span>&nbsp;Else&nbsp;<span class="js__brace">{</span>Continue<span class="js__brace">}</span>&nbsp;$res&nbsp;+=&nbsp;New-<span class="js__object">Object</span>&nbsp;PSObject&nbsp;-Property&nbsp;@<span class="js__brace">{</span>Time&nbsp;
&nbsp;=&nbsp;$log.TimeWritten;&nbsp;<span class="js__string">"Event"</span>&nbsp;=&nbsp;$type;&nbsp;User&nbsp;=&nbsp;(New-<span class="js__object">Object</span>&nbsp;System.Security.Principal.SecurityIdentifier&nbsp;$Log.ReplacementStrings[<span class="js__num">1</span>]).Translate([System.Security.Principal.NTAccount])<span class="js__brace">}</span><span class="js__brace">}</span>;&nbsp;
PS&nbsp;C:\Users\Administrator&gt;&nbsp;$res&nbsp;
&nbsp;&nbsp;
Time&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;User&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Event&nbsp;
----&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;----&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-----&nbsp;
<span class="js__num">31.05</span><span class="js__num">.2019</span>&nbsp;<span class="js__num">09</span>:<span class="js__num">16</span>:<span class="js__num">58</span>&nbsp;POWERSHELL-OZAN\Administrator&nbsp;Logon&nbsp;
<span class="js__num">30.05</span><span class="js__num">.2019</span>&nbsp;<span class="js__num">18</span>:<span class="js__num">11</span>:<span class="js__num">02</span>&nbsp;POWERSHELL-OZAN\Administrator&nbsp;Logoff&nbsp;
</pre>
</div>
</div>
</div>
<div class="endscriptcode">&nbsp;</div>