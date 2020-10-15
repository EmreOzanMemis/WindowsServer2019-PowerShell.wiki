<p>S&uuml;rekli ihitya&ccedil; oluşturan dosya yedekeleme işlemleri i&ccedil;in periyodik basit bir &ccedil;&ouml;z&uuml;me ihtiyacınız var ise aşağıdaki script tam sizin i&ccedil;in kaynak ve hedef lokasyonları belirterek istediğiniz saat veya zaman dilimini  planlayıp dosyalarınızın yedekelme işlemini ger&ccedil;ekleştirebilirsiniz.</p>
<p>&nbsp;</p>
<p>Unutmayın yedekleme aynı sistem &uuml;zerinde tutulması doğru bir &ccedil;&ouml;z&uuml;m değildir. Yedekleme yaptığınız yer farklı bir fiziksel cihaz hatta farklı bir lokasyonda olmasını &ouml;neririm.</p>
<p>&nbsp;</p>
<p>Kodumun temelini robocopy ve task scheduler oluşturmaktadır. Task Scheduler ile planladığım taskı robocopy ile hedef lokasyona kopyalıyorum.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>
<span class="hidden">powershell</span>
<pre class="hidden">$Trigger= New-ScheduledTaskTrigger -At 10:00am &ndash;Daily 
$User= "NT AUTHORITY\SYSTEM" 
$Action= New-ScheduledTaskAction -Execute "PowerShell.exe" -Argument "robocopy.exe &lt;SourceDestination&gt; &lt;TargetDestination&gt;  /mir /mt:96 /r:3 /w:3 /np /ts /bytes /xd &gt; c:\log.txt" 
Register-ScheduledTask -TaskName "test" -Trigger $Trigger -User $User -Action $Action -RunLevel Highest &ndash;Force </pre>

<div class="endscriptcode">&nbsp;</div>
<p>&nbsp;</p>
<p>&Ouml;rnek &ccedil;alışma şeklini aşağıda g&ouml;rebilirsiniz.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>
<span class="hidden">powershell</span>
<pre class="hidden">PS C:\Users\Administrator\Desktop&gt; $Trigger= New-ScheduledTaskTrigger -At 10:00am -Daily

PS C:\Users\Administrator\Desktop&gt; $User= "NT AUTHORITY\SYSTEM"

PS C:\Users\Administrator\Desktop&gt; $Action= New-ScheduledTaskAction -Execute "PowerShell.exe" -Argument "robocopy.exe C:\a C:\b /mir /mt:96 /r:3 /w:3 /np /ts /bytes /xd &gt; c:\log.txt"

PS C:\Users\Administrator\Desktop&gt; Register-ScheduledTask -TaskName "test" -Trigger $Trigger -User $User -Action $Action -RunLevel Highest -Force

 

TaskPath                                       TaskName                          State

--------                                       --------                          -----

\                                              test                              Ready

 

 

PS C:\Users\Administrator\Desktop&gt;</pre>
