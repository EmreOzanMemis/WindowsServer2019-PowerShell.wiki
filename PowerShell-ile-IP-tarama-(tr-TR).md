<p style="margin: 0in; font-family: Verdana; font-size: 11.0pt; color: black;">PowerShell ile networkunuz IP taraması yaparak kullanılan IP adreslerini &ouml;ğrenebilirsiniz.</p>
<p style="margin: 0in; font-family: Verdana; font-size: 11.0pt; color: black;">&nbsp;</p>
<p style="margin: 0in; font-family: Verdana; font-size: 11.0pt; color: black;">Belirlediğiniz IP aralığında (1..254) yer alan IP adreslerine ping atarak d&ouml;nen sonu&ccedil;ları g&ouml;r&uuml;nt&uuml;leyebilirsiniz.</p>
<p style="margin: 0in; font-family: Verdana; font-size: 11.0pt; color: black;">&nbsp;</p>
<p style="margin: 0in; font-family: Verdana; font-size: 11.0pt; color: black;">&nbsp;</p>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">1..254 | %{ping -n 1 -w 15 192.168.101.$_ | select-string "reply from"}</pre>
<div class="preview">
<pre class="powershell">1..254&nbsp;<span class="powerShell__operator">|</span>&nbsp;%{ping&nbsp;<span class="powerShell__operator">-</span>n&nbsp;1&nbsp;<span class="powerShell__operator">-</span>w&nbsp;15&nbsp;192.168.101.<span class="powerShell__variable">$_</span>&nbsp;<span class="powerShell__operator">|</span>&nbsp;<span class="powerShell__cmdlets">select-string</span>&nbsp;<span class="powerShell__string">"reply&nbsp;from"</span>}</pre>
</div>
</div>
</div>
<p>&nbsp;</p>
<p style="margin: 0in; font-family: Verdana; font-size: 11.0pt;">&nbsp;</p>
<p style="margin: 0in; font-family: Verdana; font-size: 11.0pt; color: black;">Diğer komutumuz ise ping işlemi sonucunda başarılı olan IP adreslerini listeler.</p>
<p style="margin: 0in; font-family: Verdana; font-size: 11.0pt; color: black;">&nbsp;</p>
<p style="margin: 0in; font-family: Verdana; font-size: 11.0pt; color: black;">&nbsp;</p>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">1..255 | foreach-object { (new-object system.net.networkinformation.ping).Send("192.168.101.$_") } | where-object {$_.Status -eq "Success"} | select Address</pre>
<div class="preview">
<pre class="powershell">1..255&nbsp;<span class="powerShell__operator">|</span>&nbsp;<span class="powerShell__keyword">foreach</span><span class="powerShell__operator">-</span>object&nbsp;{&nbsp;(<span class="powerShell__cmdlets">new-object</span>&nbsp;system.net.networkinformation.ping).Send(<span class="powerShell__string">"192.168.101.$_"</span>)&nbsp;}&nbsp;<span class="powerShell__operator">|</span>&nbsp;where<span class="powerShell__operator">-</span>object&nbsp;{<span class="powerShell__variable">$_</span>.Status&nbsp;<span class="powerShell__operator">-</span>eq&nbsp;<span class="powerShell__string">"Success"</span>}&nbsp;<span class="powerShell__operator">|</span>&nbsp;<span class="powerShell__alias">select</span>&nbsp;Address</pre>
</div>
</div>
</div>
<p>&nbsp;</p>
<p style="margin: 0in; font-family: Verdana; font-size: 11.0pt; color: black;">DHCP kullanan network y&ouml;neticileri i&ccedil;in yararlı olacaktır diye d&uuml;ş&uuml;n&uuml;yorum.</p>