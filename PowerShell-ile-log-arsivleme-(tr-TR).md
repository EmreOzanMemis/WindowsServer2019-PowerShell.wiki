<p>Windows Server IIS yada exchange log dosyalarını d&uuml;zenli geriye d&ouml;n&uuml;k arsivlemek icin aşağıdaki scripti kullanabilirsiniz. 7 g&uuml;n sonra geriye d&ouml;n&uuml;k dosyları arsivleyen scriptdeki $LastWrite=(get-date).AddDays(-7).ToString("MM/dd/yyyy")&nbsp;  7 değerini değiştirerek geriye d&ouml;n&uuml;k tutulacak arsiv değerini g&uuml;ncelleyebilirsiniz.</p>
<p>İlgili scripti d&uuml;zenleyip task scheduler &uuml;zerinde tanımlama yaparak kullanabilirsiniz.</p>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>
<span class="hidden">powershell</span>
<pre class="hidden">$LogFolder=&ldquo;Clog_Dosyasi&rdquo; 
$Arcfolder=ClogsArsiv_Log_Dosyasi&rdquo; 
$LastWrite=(get-date).AddDays(-7).ToString(MMddyyyy) 
If ($Logs = get-childitem $LogFolder  Where-Object {$_.LastWriteTime -le $LastWrite -and !($_.PSIsContainer)}  sort-object LastWriteTime) 
{ 
foreach ($L in $Logs) 
{ 
$FullName=$L.FullName 
$WMIFileName= $FullName.Replace(, ) 
$WMIQuery = Get-WmiObject -Query &ldquo;SELECT  FROM CIM_DataFile WHERE Name='$WMIFileName'&ldquo; 
If ($WMIQuery.Compress()) {Write-Host $FullName Arsivleme basarili.-ForegroundColor Green} 
else {Write-Host $FullName Arsivleme hatasi. -ForegroundColor Red}</pre>
