<p>Windows Server 2008 işletim sisteminde &ccedil;oklu kullanıcı bağlantı gereksinimi ile kurulum alşıkanlıklarımızdan biri olan terminal server yeni versiyon windows server işletim sistemi ile ismi RDS olarak yenilenen bu servis kurması ve yapılandırması dikkat  isteyen ve ek lisans gereksinimi duyulan &ouml;zel bir servistir.</p>
<p>Windows Server 2012, Windows Server 2016 ve Windows Server 2019 i&ccedil;in aşağıdaki PowerShell komutu ile RDSH ve RDL kurulumunu yapabilirsiniz.</p>
<p>&nbsp;</p>
<p>RDSH ve RDL kurulumu:</p>
<p>&nbsp;</p>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>
<span class="hidden">powershell</span>
<pre class="hidden">Install-WindowsFeature Remote-Desktop-Services, RDS-Licensing, RDS-RD-Server -IncludeManagementTools

</pre>
</div>
</div>
</div>
<div class="endscriptcode">RDL yapilandirmasi:</div>
<div class="endscriptcode">RDL yapilandirmasi i&ccedil;in value desğierini 2 olarak tanımlarsanız cihaz bazlı lisanslama 4 olarak tanımlarsanız kullanıcı bazlı lisanslama tanımlamanızı yapabilirsiniz.</div>
<div class="endscriptcode"></div>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>
<span class="hidden">powershell</span>
<pre class="hidden">$obj = gwmi -namespace "Root/CIMV2/TerminalServices" Win32_TerminalServiceSetting
$obj.ChangeMode(value)
$obj.SetSpecifiedLicenseServerList("LicServer")
$obj.GetSpecifiedLicenseServerList()</pre>
