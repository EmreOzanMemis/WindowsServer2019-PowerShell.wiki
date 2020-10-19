<div>WinRM ile uzak bilgisayara bağlanmak isterseniz aşağıdaki komutlar ile kolayca bağlanabilirsiniz. &Ouml;zelikle Windows Server Core kullananların vazge&ccedil;ilmezi olan WinRM ile bağlantı olduk&ccedil;ca basit bir şekilde yapılandıralabilir.</div>
<div></div>
<div>Bağlanmak istediğiniz sunucu ve client i&ccedil;in aşağıdaki komutları &ccedil;alıştırınız.</div>
<div>"Run as administrator" ile PowerShell &ccedil;alıştırınız. WinRM config işlemini başlatmak i&ccedil;in aşağıdaki komutu &ccedil;alıştırınız.</div>
<div>
<div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">winrm quickconfig</code></span></div>
</div>
</div>
<div></div>
<div>PowerShell Remote aktif etmek i&ccedil;in aşağıdaki komutu &ccedil;alıştırıyoruz.</div>
<div>
<div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">enable-psremoting</code></span></div>
</div>
</div>
<div></div>
<div>Untmayınız yukarıdaki iki komutu hem bağlanmak istediğiniz sunucuya hemde client işletim sisteminde &ccedil;alıştırmanız gerekiyor.</div>
<div>Bu işlemden sonraki adımları client işletim sisteminde yapmanız yeterlidir.</div>
<div>&Ouml;ncelikle WinRM ile bağlanmak istediğimiz sunucuyu aşağıdaki komut ile g&uuml;venilir host olarak ekliyoruz. (IP &ouml;rnek oalrak girilmiştir.)</div>
<div>
<div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">Set-Item wsman:\localhost\Client\TrustedHosts -value 192.168.2.221</code></span></div>
</div>
</div>
<div></div>
<div>G&uuml;venilir host ekledikten sonra kontrol etmek i&ccedil;in aşağıdaki komutu &ccedil;alıştıryoruz.</div>
<div>
<div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">Get-Item wsman:\localhost\Client\TrustedHosts</code></span></div>
</div>
</div>
<div></div>
<div>Aşağıdaki &ccedil;ıktıyı g&ouml;receksinizdir.</div>
<div>
<div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">PS C:\WINDOWS\system32&gt; Get-Item wsman:\localhost\Client\TrustedHosts</code></span></div>
<div style="background-color: #f8f8f8;"><span style="margin-left: 0px!important;">&nbsp;</span></div>
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;">&nbsp;</span></div>
<div style="background-color: #f8f8f8;"><span><code>&nbsp;&nbsp;&nbsp;</code><span style="margin-left: 9px!important;"><code style="color: #000000;">WSManConfig: Microsoft.WSMan.Management\WSMan::localhost\Client</code></span></span></div>
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;">&nbsp;</span></div>
<div style="background-color: #f8f8f8;"><span style="margin-left: 0px!important;"><code style="color: #000000;">Type&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  SourceOfValue&nbsp;&nbsp; Value</code></span></div>
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">----&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ----&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  -------------&nbsp;&nbsp; -----</code></span></div>
<div style="background-color: #f8f8f8;"><span style="margin-left: 0px!important;"><code style="color: #000000;">System.String&nbsp;&nbsp; TrustedHosts&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  192.168.2.221</code></span></div>
</div>
</div>
<div>WinRm ile bağlanmak i&ccedil;in aşağıdaki komut ile bağlantımızı sağlıyoruz.</div>
<div>
<div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">Enter-PSSession -ComputerName 192.168.2.221 -Credential (Get-Credential -UserName administrator -Message "Give me the password please")</code></span></div>
</div>
</div>
<div>Size Kullanıcı adı ve şifre soracaktır. Kullanıcı adı ve şifrenizi girerek Ok butonuna basınız. İşlemimiz tamamdır.</div>
<div>&Ouml;rnek olarak aşağıdaki &ccedil;ıktıyı kontrol edebilirsiniz.</div>
<div>
<div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">PS C:\WINDOWS\system32&gt; winrm quickconfig</code></span></div>
<div style="background-color: #f8f8f8;"><span style="margin-left: 0px!important;"><code style="color: #000000;">WinRM service is already running on this machine.</code></span></div>
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">WinRM is already set up for remote management on this computer.</code></span></div>
<div style="background-color: #f8f8f8;"><span style="margin-left: 0px!important;"><code style="color: #000000;">PS C:\WINDOWS\system32&gt; enable-psremoting</code></span></div>
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;">&nbsp;</span></div>
<div style="background-color: #f8f8f8;"><span style="margin-left: 0px!important;">&nbsp;</span></div>
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">PS C:\WINDOWS\system32&gt; Set-Item wsman:\localhost\Client\TrustedHosts -value 192.168.2.221</code></span></div>
<div style="background-color: #f8f8f8;"><span style="margin-left: 0px!important;">&nbsp;</span></div>
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">WinRM Security Configuration.</code></span></div>
<div style="background-color: #f8f8f8;"><span style="margin-left: 0px!important;"><code style="color: #000000;">This command modifies the TrustedHosts list for the WinRM client. The computers in the TrustedHosts list might not be</code></span></div>
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">authenticated. The client might send credential information to these computers. Are you sure that you want to modify</code></span></div>
<div style="background-color: #f8f8f8;"><span style="margin-left: 0px!important;"><code style="color: #000000;">this list?</code></span></div>
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">[Y] Yes&nbsp; [N] No&nbsp; [S] Suspend&nbsp; [?] Help (default is "Y"): y</code></span></div>
<div style="background-color: #f8f8f8;"><span style="margin-left: 0px!important;"><code style="color: #000000;">PS C:\WINDOWS\system32&gt; Get-Item wsman:\localhost\Client\TrustedHosts</code></span></div>
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;">&nbsp;</span></div>
<div style="background-color: #f8f8f8;"><span style="margin-left: 0px!important;">&nbsp;</span></div>
<div style="background-color: #ffffff;"><span><code>&nbsp;&nbsp;&nbsp;</code><span style="margin-left: 9px!important;"><code style="color: #000000;">WSManConfig: Microsoft.WSMan.Management\WSMan::localhost\Client</code></span></span></div>
<div style="background-color: #f8f8f8;"><span style="margin-left: 0px!important;">&nbsp;</span></div>
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">Type&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  SourceOfValue&nbsp;&nbsp; Value</code></span></div>
<div style="background-color: #f8f8f8;"><span style="margin-left: 0px!important;"><code style="color: #000000;">----&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ----&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  -------------&nbsp;&nbsp; -----</code></span></div>
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">System.String&nbsp;&nbsp; TrustedHosts&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  192.168.2.221</code></span></div>
<div style="background-color: #f8f8f8;"><span style="margin-left: 0px!important;">&nbsp;</span></div>
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;">&nbsp;</span></div>
<div style="background-color: #f8f8f8;"><span style="margin-left: 0px!important;"><code style="color: #000000;">PS C:\WINDOWS\system32&gt; Enter-PSSession -ComputerName 192.168.2.221 -Credential (Get-Credential -UserName administrator -Message "Give me the password  please")</code></span></div>
<div style="background-color: #ffffff;"><span style="margin-left: 0px!important;"><code style="color: #000000;">[178.18.199.237]: PS C:\Users\Administrator\Documents&gt;</code></span></div>
</div>
</div>