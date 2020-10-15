<p>Windows Server core kullananların &ccedil;ok sık kulandığı zaman zaman gui kullanıcılarının da hayatını kolaylaştıran PowerShell komutları ile http, https, ftp &uuml;zerindeki dosyaları indirip y&uuml;kleme işlemini ger&ccedil;ekleştirebilirsiniz. Bu noktada  tek ihtiyacınız olan dosyanızın bulunduğu internet linkini bilmeniz gerekeceltir. Ben genelde kendim i&ccedil;in olduşturduğum komut k&uuml;t&uuml;phanemde PowerShell komutları ile hazırladığım komutlarımla hızlı ve pratik bir şekilde dosyların indirme işlemini  ger&ccedil;ekleştiriyorum.</p>
<p>&nbsp;</p>
<p>&Ouml;rneğin bir linkden dosya indirmek i&ccedil;in aşağıdaki PowerShell scriptini kullanabilirsiniz.</p>
<p>&nbsp;</p>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">$WebClient = New-Object System.Net.WebClient
$WebClient.DownloadFile("http://&lt;download linkinizi yazınız&gt;","C:\dosya isminiz.formatı")</pre>
<div class="preview">
<pre class="powershell"><span class="powerShell__variable">$WebClient</span>&nbsp;=&nbsp;<span class="powerShell__cmdlets">New-Object</span>&nbsp;System.Net.WebClient&nbsp;
<span class="powerShell__variable">$WebClient</span>.DownloadFile(<span class="powerShell__string">"http://&lt;download&nbsp;linkinizi&nbsp;yazınız&gt;"</span>,<span class="powerShell__string">"C:\dosya&nbsp;isminiz.formatı"</span>)</pre>
</div>
</div>
</div>
<p>&nbsp;</p>
<p>&Ouml;rnek uygulama &ccedil;ıktısı i&ccedil;in WAC (windows admin center) download edeceğim.</p>
<p>&nbsp;</p>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">PS C:\Users\Administrator&gt; $WebClient = New-Object System.Net.WebClient
PS C:\Users\Administrator&gt; $WebClient.DownloadFile("http://aka.ms/WACDownload","C:\wac.msi")

PS C:\&gt; dir


    Directory: C:\


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----       15.09.2018     10:19                PerfLogs
d-r---       22.07.2019     19:26                Program Files
d-----       20.06.2019     09:24                Program Files (x86)
d-r---       12.06.2019     07:38                Users
d-----       29.07.2019     09:52                Windows
-a----       12.08.2019     17:31       63909888 wac.msi


PS C:\&gt;</pre>
<div class="preview">
<pre class="powershell"><span class="powerShell__alias">PS</span>&nbsp;C:\Users\Administrator&gt;&nbsp;<span class="powerShell__variable">$WebClient</span>&nbsp;=&nbsp;<span class="powerShell__cmdlets">New-Object</span>&nbsp;System.Net.WebClient&nbsp;
<span class="powerShell__alias">PS</span>&nbsp;C:\Users\Administrator&gt;&nbsp;<span class="powerShell__variable">$WebClient</span>.DownloadFile(<span class="powerShell__string">"http://aka.ms/WACDownload"</span>,<span class="powerShell__string">"C:\wac.msi"</span>)&nbsp;
&nbsp;
<span class="powerShell__alias">PS</span>&nbsp;C:\&gt;&nbsp;<span class="powerShell__alias">dir</span>&nbsp;
&nbsp;
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;Directory:&nbsp;C:\&nbsp;
&nbsp;
&nbsp;
Mode&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LastWriteTime&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length&nbsp;Name&nbsp;
<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;
d<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15.09.2018&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10:19&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PerfLogs&nbsp;
d<span class="powerShell__operator">-</span><span class="powerShell__alias">r</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22.07.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19:26&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Program&nbsp;Files&nbsp;
d<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20.06.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;09:24&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Program&nbsp;Files&nbsp;(x86)&nbsp;
d<span class="powerShell__operator">-</span><span class="powerShell__alias">r</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12.06.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;07:38&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Users&nbsp;
d<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;29.07.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;09:52&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Windows&nbsp;
<strong><span class="powerShell__operator">-</span>a<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12.08.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17:31&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;63909888&nbsp;wac.msi&nbsp;</strong>
&nbsp;
&nbsp;
<span class="powerShell__alias">PS</span>&nbsp;C:\&gt;</pre>
</div>
</div>
</div>
<p>&nbsp;</p>
<p>Script dışında bunu PowerShell komutu ile yapalım.</p>
<p>&nbsp;</p>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">Invoke-WebRequest -Uri "&lt;download linkini giriniz&gt;" -OutFile "C:\dosya adiniz.formati"</pre>
<div class="preview">
<pre class="powershell">Invoke<span class="powerShell__operator">-</span>WebRequest&nbsp;<span class="powerShell__operator">-</span>Uri&nbsp;<span class="powerShell__string">"&lt;download&nbsp;linkini&nbsp;giriniz&gt;"</span>&nbsp;<span class="powerShell__operator">-</span>OutFile&nbsp;<span class="powerShell__string">"C:\dosya&nbsp;adiniz.formati"</span></pre>
</div>
</div>
</div>
<div class="endscriptcode">&nbsp;Uygulamasını aşağıda g&ouml;rebilirsiniz bu &ouml;rnekte de Microsoft &uuml;zerinden MS SQL 2017 download edeceğim.</div>
<div class="endscriptcode"></div>
<div class="endscriptcode">
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>JavaScript</span></div>

<span class="hidden">js</span>
<pre class="hidden">PS C:\&gt; Invoke-WebRequest -Uri "https://go.microsoft.com/fwlink/?linkid=853017" -OutFile "C:\sql2017.exe"

 Writing web request
    Writing request stream... (Number of bytes written: 1701728)




</pre>
<div class="preview">
<pre class="js">PS&nbsp;C:\&gt;&nbsp;Invoke-WebRequest&nbsp;-Uri&nbsp;<span class="js__string">"https://go.microsoft.com/fwlink/?linkid=853017"</span>&nbsp;-OutFile&nbsp;<span class="js__string">"C:\sql2017.exe"</span>&nbsp;
&nbsp;
&nbsp;Writing&nbsp;web&nbsp;request&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;Writing&nbsp;request&nbsp;stream...&nbsp;(<span class="js__object">Number</span>&nbsp;of&nbsp;bytes&nbsp;written:&nbsp;<span class="js__num">1701728</span>)&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
</pre>
</div>
</div>
</div>
<div class="endscriptcode">&nbsp;</div>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">PS C:\&gt; Invoke-WebRequest -Uri "https://go.microsoft.com/fwlink/?linkid=853017" -OutFile "C:\sql2017.exe"
PS C:\&gt; dir


    Directory: C:\


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----       15.09.2018     10:19                PerfLogs
d-r---       22.07.2019     19:26                Program Files
d-----       20.06.2019     09:24                Program Files (x86)
d-r---       12.06.2019     07:38                Users
d-----       29.07.2019     09:52                Windows
-a----       12.08.2019     18:46        5325976 sql2017.exe
-a----       12.08.2019     17:31       63909888 wac.msi


PS C:\&gt;</pre>
<div class="preview">
<pre class="powershell"><span class="powerShell__alias">PS</span>&nbsp;C:\&gt;&nbsp;Invoke<span class="powerShell__operator">-</span>WebRequest&nbsp;<span class="powerShell__operator">-</span>Uri&nbsp;<span class="powerShell__string">"https://go.microsoft.com/fwlink/?linkid=853017"</span>&nbsp;<span class="powerShell__operator">-</span>OutFile&nbsp;<span class="powerShell__string">"C:\sql2017.exe"</span>&nbsp;
<span class="powerShell__alias">PS</span>&nbsp;C:\&gt;&nbsp;<span class="powerShell__alias">dir</span>&nbsp;
&nbsp;
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;Directory:&nbsp;C:\&nbsp;
&nbsp;
&nbsp;
Mode&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LastWriteTime&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length&nbsp;Name&nbsp;
<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;
d<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15.09.2018&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10:19&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PerfLogs&nbsp;
d<span class="powerShell__operator">-</span><span class="powerShell__alias">r</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22.07.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19:26&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Program&nbsp;Files&nbsp;
d<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20.06.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;09:24&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Program&nbsp;Files&nbsp;(x86)&nbsp;
d<span class="powerShell__operator">-</span><span class="powerShell__alias">r</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12.06.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;07:38&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Users&nbsp;
d<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;29.07.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;09:52&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Windows&nbsp;
<strong><span class="powerShell__operator">-</span>a<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12.08.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;18:46&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5325976&nbsp;sql2017.exe&nbsp;</strong>
<span class="powerShell__operator">-</span>a<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12.08.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17:31&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;63909888&nbsp;wac.msi&nbsp;
&nbsp;
&nbsp;
<span class="powerShell__alias">PS</span>&nbsp;C:\&gt;</pre>
</div>
</div>
</div>
<div class="endscriptcode">&nbsp;&Ccedil;alışmalarınız sırasında bir web sayfasının kaynak koduna ihtiyacınız olabilir bunun i&ccedil;in powershell ile dosyayı txt olarak indirip g&ouml;r&uuml;nt&uuml;leyebilirsiniz.</div>
</div>
<div class="endscriptcode"></div>
<div class="endscriptcode">
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">Invoke-WebRequest "web adresi" | Select-Object -ExpandProperty Content | Out-File "C:\dosya ismi.txt"</pre>
<div class="preview">
<pre class="powershell">Invoke<span class="powerShell__operator">-</span>WebRequest&nbsp;<span class="powerShell__string">"web&nbsp;adresi"</span>&nbsp;<span class="powerShell__operator">|</span>&nbsp;<span class="powerShell__cmdlets">Select-Object</span>&nbsp;<span class="powerShell__operator">-</span>ExpandProperty&nbsp;Content&nbsp;<span class="powerShell__operator">|</span>&nbsp;Out<span class="powerShell__operator">-</span>File&nbsp;<span class="powerShell__string">"C:\dosya&nbsp;ismi.txt"</span></pre>
</div>
</div>
</div>
<div class="endscriptcode">
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">PS C:\&gt; Invoke-WebRequest "http://emreozanmemis.com" | Select-Object -ExpandProperty Content | Out-File "C:\emreozanmemis.txt"</pre>
<div class="preview">
<pre class="powershell"><span class="powerShell__alias">PS</span>&nbsp;C:\&gt;&nbsp;Invoke<span class="powerShell__operator">-</span>WebRequest&nbsp;<span class="powerShell__string">"http://emreozanmemis.com"</span>&nbsp;<span class="powerShell__operator">|</span>&nbsp;<span class="powerShell__cmdlets">Select-Object</span>&nbsp;<span class="powerShell__operator">-</span>ExpandProperty&nbsp;Content&nbsp;<span class="powerShell__operator">|</span>&nbsp;Out<span class="powerShell__operator">-</span>File&nbsp;<span class="powerShell__string">"C:\emreozanmemis.txt"</span></pre>
</div>
</div>
</div>
<div class="endscriptcode">
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">PS C:\&gt; Invoke-WebRequest "http://emreozanmemis.com" | Select-Object -ExpandProperty Content | Out-File "C:\emreozanmemis.txt"
PS C:\&gt; dir


    Directory: C:\


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----       15.09.2018     10:19                PerfLogs
d-r---       22.07.2019     19:26                Program Files
d-----       20.06.2019     09:24                Program Files (x86)
d-r---       12.06.2019     07:38                Users
d-----       29.07.2019     09:52                Windows
-a----       12.08.2019     18:48          96270 emreozanmemis.txt
-a----       12.08.2019     18:46        5325976 sql2017.exe
-a----       12.08.2019     17:31       63909888 wac.msi</pre>
<div class="preview">
<pre class="powershell"><span class="powerShell__alias">PS</span>&nbsp;C:\&gt;&nbsp;Invoke<span class="powerShell__operator">-</span>WebRequest&nbsp;<span class="powerShell__string">"http://emreozanmemis.com"</span>&nbsp;<span class="powerShell__operator">|</span>&nbsp;<span class="powerShell__cmdlets">Select-Object</span>&nbsp;<span class="powerShell__operator">-</span>ExpandProperty&nbsp;Content&nbsp;<span class="powerShell__operator">|</span>&nbsp;Out<span class="powerShell__operator">-</span>File&nbsp;<span class="powerShell__string">"C:\emreozanmemis.txt"</span>&nbsp;
<span class="powerShell__alias">PS</span>&nbsp;C:\&gt;&nbsp;<span class="powerShell__alias">dir</span>&nbsp;
&nbsp;
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;Directory:&nbsp;C:\&nbsp;
&nbsp;
&nbsp;
Mode&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LastWriteTime&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length&nbsp;Name&nbsp;
<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;
d<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15.09.2018&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10:19&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PerfLogs&nbsp;
d<span class="powerShell__operator">-</span><span class="powerShell__alias">r</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22.07.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19:26&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Program&nbsp;Files&nbsp;
d<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20.06.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;09:24&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Program&nbsp;Files&nbsp;(x86)&nbsp;
d<span class="powerShell__operator">-</span><span class="powerShell__alias">r</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12.06.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;07:38&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Users&nbsp;
d<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;29.07.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;09:52&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Windows&nbsp;
<span class="powerShell__operator">-</span>a<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12.08.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;18:48&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;96270&nbsp;emreozanmemis.txt&nbsp;
<span class="powerShell__operator">-</span>a<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12.08.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;18:46&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5325976&nbsp;sql2017.exe&nbsp;
<span class="powerShell__operator">-</span>a<span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span><span class="powerShell__operator">-</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12.08.2019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17:31&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;63909888&nbsp;wac.msi</pre>
</div>
</div>
</div>
<div class="endscriptcode">&nbsp;İndirmeden de dosyayı PowerShell &uuml;zerind eg&ouml;r&uuml;nt&uuml;leyebilirsiniz.</div>
<div class="endscriptcode"></div>
<div class="endscriptcode">
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">Invoke-WebRequest "http://www.emreozanmemis.com" -OutFile "file" -PassThru | Select-Object -ExpandProperty Content</pre>
<div class="preview">
<pre class="powershell">Invoke<span class="powerShell__operator">-</span>WebRequest&nbsp;<span class="powerShell__string">"http://www.emreozanmemis.com"</span>&nbsp;<span class="powerShell__operator">-</span>OutFile&nbsp;<span class="powerShell__string">"file"</span>&nbsp;<span class="powerShell__operator">-</span>PassThru&nbsp;<span class="powerShell__operator">|</span>&nbsp;<span class="powerShell__cmdlets">Select-Object</span>&nbsp;<span class="powerShell__operator">-</span>ExpandProperty&nbsp;Content</pre>
</div>
</div>
</div>
<div class="endscriptcode">&nbsp;</div>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">PS C:\&gt; Invoke-WebRequest "http://www.emreozanmemis.com" -OutFile "file" -PassThru | Select-Object -ExpandProperty Content
    &lt;!doctype html&gt;
&lt;html lang="tr" prefix="og: http://ogp.me/ns#"&gt;
    &lt;head&gt;
        &lt;meta charset="UTF-8"&gt;
        &lt;meta name="viewport" content="width=device-width, initial-scale=1"&gt;
        &lt;link rel="profile" href="http://gmpg.org/xfn/11"&gt;
        &lt;title&gt;- Blog by Emre Ozan Memis&lt;/title&gt;
        &lt;style type="text/css"&gt;
                        body .primary-background,
            body button:hover,
            body button:focus,
            body input[type="button"]:hover,
            body input[type="reset"]:hover,
            body input[type="reset"]:focus,
            body input[type="submit"]:hover,
            body input[type="submit"]:focus,
            body .widget .social-widget-menu ul li,
            body .comments-area .comment-list .reply,
            body .slide-categories a:hover,
            body .slide-categories a:focus,
            body .widget .social-widget-menu ul li:hover a:before,
            body .widget .social-widget-menu ul li:focus a:before,
            body .ham,
            body .ham:before,
            body .ham:after,
            body .btn-load-more {
                background: #33363b;
            }

                        body .secondary-background,
            body .wp-block-quote,
            body button,
            body input[type="button"],
            body input[type="reset"],
            body input[type="submit"],
            body .widget.widget_minimal_grid_tab_posts_widget ul.nav-tabs li.active a,
            body .widget.widget_minimal_grid_tab_posts_widget ul.nav-tabs &gt; li &gt; a:focus,
            body .widget.widget_minimal_grid_tab_posts_widget ul.nav-tabs &gt; li &gt; a:hover,
            body .author-info .author-social &gt; a:hover,
            body .author-info .author-social &gt; a:focus,
            body .widget .social-widget-menu ul li a:before,
            body .widget .social-widget-menu ul li:hover,
            body .widget .social-widget-menu ul li:focus,
            body .moretag,
            body .moretag,
            body .thememattic-search-icon:before,
.
.
.
.</pre>
<div class="preview">
<pre class="powershell"><span class="powerShell__alias">PS</span>&nbsp;C:\&gt;&nbsp;Invoke<span class="powerShell__operator">-</span>WebRequest&nbsp;<span class="powerShell__string">"http://www.emreozanmemis.com"</span>&nbsp;<span class="powerShell__operator">-</span>OutFile&nbsp;<span class="powerShell__string">"file"</span>&nbsp;<span class="powerShell__operator">-</span>PassThru&nbsp;<span class="powerShell__operator">|</span>&nbsp;<span class="powerShell__cmdlets">Select-Object</span>&nbsp;<span class="powerShell__operator">-</span>ExpandProperty&nbsp;Content&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;<span class="powerShell__operator">!</span>doctype&nbsp;html&gt;&nbsp;
&lt;html&nbsp;lang=<span class="powerShell__string">"tr"</span>&nbsp;prefix=<span class="powerShell__string">"og:&nbsp;http://ogp.me/ns#"</span>&gt;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;head&gt;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;meta&nbsp;charset=<span class="powerShell__string">"UTF-8"</span>&gt;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;meta&nbsp;name=<span class="powerShell__string">"viewport"</span>&nbsp;content=<span class="powerShell__string">"width=device-width,&nbsp;initial-scale=1"</span>&gt;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;link&nbsp;rel=<span class="powerShell__string">"profile"</span>&nbsp;href=<span class="powerShell__string">"http://gmpg.org/xfn/11"</span>&gt;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;title&gt;<span class="powerShell__operator">-</span>&nbsp;Blog&nbsp;by&nbsp;Emre&nbsp;Ozan&nbsp;Memis&lt;<span class="powerShell__operator">/</span>title&gt;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;style&nbsp;<span class="powerShell__alias">type</span>=<span class="powerShell__string">"text/css"</span>&gt;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.primary<span class="powerShell__operator">-</span>background,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;button:hover,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;button:focus,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;input[<span class="powerShell__alias">type</span>=<span class="powerShell__string">"button"</span>]:hover,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;input[<span class="powerShell__alias">type</span>=<span class="powerShell__string">"reset"</span>]:hover,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;input[<span class="powerShell__alias">type</span>=<span class="powerShell__string">"reset"</span>]:focus,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;input[<span class="powerShell__alias">type</span>=<span class="powerShell__string">"submit"</span>]:hover,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;input[<span class="powerShell__alias">type</span>=<span class="powerShell__string">"submit"</span>]:focus,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.widget&nbsp;.social<span class="powerShell__operator">-</span>widget<span class="powerShell__operator">-</span>menu&nbsp;ul&nbsp;li,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.comments<span class="powerShell__operator">-</span>area&nbsp;.comment<span class="powerShell__operator">-</span>list&nbsp;.reply,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.slide<span class="powerShell__operator">-</span>categories&nbsp;a:hover,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.slide<span class="powerShell__operator">-</span>categories&nbsp;a:focus,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.widget&nbsp;.social<span class="powerShell__operator">-</span>widget<span class="powerShell__operator">-</span>menu&nbsp;ul&nbsp;li:hover&nbsp;a:before,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.widget&nbsp;.social<span class="powerShell__operator">-</span>widget<span class="powerShell__operator">-</span>menu&nbsp;ul&nbsp;li:focus&nbsp;a:before,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.ham,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.ham:before,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.ham:after,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.btn<span class="powerShell__operator">-</span>load<span class="powerShell__operator">-</span>more&nbsp;{&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;background:&nbsp;<span class="powerShell__com">#33363b;</span>&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.secondary<span class="powerShell__operator">-</span>background,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.wp<span class="powerShell__operator">-</span>block<span class="powerShell__operator">-</span>quote,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;button,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;input[<span class="powerShell__alias">type</span>=<span class="powerShell__string">"button"</span>],&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;input[<span class="powerShell__alias">type</span>=<span class="powerShell__string">"reset"</span>],&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;input[<span class="powerShell__alias">type</span>=<span class="powerShell__string">"submit"</span>],&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.widget.widget_minimal_grid_tab_posts_widget&nbsp;ul.nav<span class="powerShell__operator">-</span>tabs&nbsp;li.active&nbsp;a,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.widget.widget_minimal_grid_tab_posts_widget&nbsp;ul.nav<span class="powerShell__operator">-</span>tabs&nbsp;&gt;&nbsp;li&nbsp;&gt;&nbsp;a:focus,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.widget.widget_minimal_grid_tab_posts_widget&nbsp;ul.nav<span class="powerShell__operator">-</span>tabs&nbsp;&gt;&nbsp;li&nbsp;&gt;&nbsp;a:hover,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.author<span class="powerShell__operator">-</span>info&nbsp;.author<span class="powerShell__operator">-</span>social&nbsp;&gt;&nbsp;a:hover,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.author<span class="powerShell__operator">-</span>info&nbsp;.author<span class="powerShell__operator">-</span>social&nbsp;&gt;&nbsp;a:focus,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.widget&nbsp;.social<span class="powerShell__operator">-</span>widget<span class="powerShell__operator">-</span>menu&nbsp;ul&nbsp;li&nbsp;a:before,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.widget&nbsp;.social<span class="powerShell__operator">-</span>widget<span class="powerShell__operator">-</span>menu&nbsp;ul&nbsp;li:hover,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.widget&nbsp;.social<span class="powerShell__operator">-</span>widget<span class="powerShell__operator">-</span>menu&nbsp;ul&nbsp;li:focus,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.moretag,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.moretag,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;body&nbsp;.thememattic<span class="powerShell__operator">-</span>search<span class="powerShell__operator">-</span>icon:before,&nbsp;
.&nbsp;
.&nbsp;
.&nbsp;
.</pre>
</div>
</div>
</div>
<div class="endscriptcode">&nbsp;</div>
Powershell ile web &uuml;zerinde de işlerinizi hızlı ve pratik &ccedil;&ouml;zmek i&ccedil;in basit &ouml;rnekleri paylaşmaya devam edeceğim. Umarım yardımcı olmuştur.</div>
</div>
</div>
</div>