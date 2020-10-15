<p>Windows Server &uuml;zerinde TLS 1.2 aktif etmek i&ccedil;in tlsregfile.rar dosyasında i&ccedil;inde bulunan 3 dosyayı aşağıdaki sıralama ile &ccedil;alıştırınız.</p>
<p>1. TLS12-active.reg</p>
<p>Not: ikinci adımda .net 3.5 kullanıyorsanız Net35-TLS12.reg eğer .net 4.X kullanıyorsanız Net4X-TLS12.reg dosyasını &ccedil;alıştırınız.</p>
<p>2.1. Net35-TLS12.reg(.net3.5 i&ccedil;in)</p>
<p>2.2. Net4X-TLS12.reg(.net4.X i&ccedil;in)</p>
<p>&nbsp;</p>
<p>Dosya i&ccedil;erikleri aşağıdaki gibidir. kopyalayıp not defterine yapıştırdıktan sonra .reg olarak kaydetip sizde reg dosylarınızı oluşturabilirsiniz.</p>
<p>&nbsp;</p>
<p>TLS12-active.reg</p>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">Windows Registry Editor Version 5.00
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2]
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\Client]
"DisabledByDefault"=dword:00000000
"Enabled"=dword:00000001
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\Server]
"DisabledByDefault"=dword:00000000
"Enabled"=dword:00000001</pre>
<div class="preview">
<pre class="js">Windows&nbsp;Registry&nbsp;Editor&nbsp;Version&nbsp;<span class="js__num">5.00</span>&nbsp;
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS&nbsp;<span class="js__num">1.2</span>]&nbsp;
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS&nbsp;<span class="js__num">1.2</span>\Client]&nbsp;
<span class="js__string">"DisabledByDefault"</span>=dword:<span class="js__num">00000000</span>&nbsp;
<span class="js__string">"Enabled"</span>=dword:<span class="js__num">00000001</span>&nbsp;
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS&nbsp;<span class="js__num">1.2</span>\Server]&nbsp;
<span class="js__string">"DisabledByDefault"</span>=dword:<span class="js__num">00000000</span>&nbsp;
<span class="js__string">"Enabled"</span>=dword:<span class="js__num">00000001</span></pre>
</div>
</div>
</div>
<div class="endscriptcode">&nbsp;Net35-TLS12.reg</div>
<div class="endscriptcode"></div>
<div class="endscriptcode">
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">Windows Registry Editor Version 5.00
[HKEY_LOCAL_MACHINESOFTWAREMicrosoft.NETFrameworkv2.0.50727]
SystemDefaultTlsVersions=dword00000001
[HKEY_LOCAL_MACHINESOFTWAREWow6432NodeMicrosoft.NETFrameworkv2.0.50727]
SystemDefaultTlsVersions=dword00000001</pre>
<div class="preview">
<pre class="js">Windows&nbsp;Registry&nbsp;Editor&nbsp;Version&nbsp;<span class="js__num">5.00</span>&nbsp;
[HKEY_LOCAL_MACHINESOFTWAREMicrosoft.NETFrameworkv2<span class="js__num">.0</span><span class="js__num">.50727</span>]&nbsp;
SystemDefaultTlsVersions=dword00000001&nbsp;
[HKEY_LOCAL_MACHINESOFTWAREWow6432NodeMicrosoft.NETFrameworkv2<span class="js__num">.0</span><span class="js__num">.50727</span>]&nbsp;
SystemDefaultTlsVersions=dword00000001</pre>
</div>
</div>
</div>
<div class="endscriptcode">&nbsp;</div>
</div>
<div class="endscriptcode">Net4X-TLS12.reg</div>
<div class="endscriptcode"></div>
<div class="endscriptcode">
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>

<span class="hidden">powershell</span>
<pre class="hidden">Windows Registry Editor Version 5.00
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\.NETFramework\v4.0.30319]
"SystemDefaultTlsVersions"=dword:00000001
[HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Microsoft\.NETFramework\v4.0.30319]
"SystemDefaultTlsVersions"=dword:00000001</pre>
<div class="preview">
<pre class="js">Windows&nbsp;Registry&nbsp;Editor&nbsp;Version&nbsp;<span class="js__num">5.00</span>&nbsp;
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\.NETFramework\v4<span class="js__num">.0</span><span class="js__num">.30319</span>]&nbsp;
<span class="js__string">"SystemDefaultTlsVersions"</span>=dword:<span class="js__num">00000001</span>&nbsp;
[HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Microsoft\.NETFramework\v4<span class="js__num">.0</span><span class="js__num">.30319</span>]&nbsp;
<span class="js__string">"SystemDefaultTlsVersions"</span>=dword:<span class="js__num">00000001</span></pre>
</div>
</div>
</div>
<div class="endscriptcode">&nbsp;</div>
</div>