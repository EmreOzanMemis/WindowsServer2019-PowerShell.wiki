<div>2019 yılında bir yazımda paylaştığım Windows Terminal Widnows 11 çıkmasıyla işletim sisteminin bir parçası haline geldi. PowerShell, CMD ve Azure Cloud Shell kütapahenelerini içeren tek pencere içinde 3 farklı arayüz üzerinde istediğiniz kadar sekmeler
        açıp çalışamlarınızı sürdürebileceğiniz terminalin kolaylığını Windows Server işletim sisteminde de deneyimlemek isteyen yada kullanmak isteyenler için Windows Terminal'i Windows Server 2022 üzerine nasıl kuracağınızı sizlerle paylaşmak isterim.
        <br>
        </div>
        <div><br>
        </div>
        <div>GitHub üzerinde açık kaynak kodu ile paylaşılan terminalin tüm detaylarını GitHub Microsoft sayfasından yada aşağıdaki linkten erişim sağlayabilirsiniz.
        <br>
        </div>
        <div><br>
        </div>
        <div>
        <div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;"><a href="https://github.com/Microsoft/Terminal">https://github.com/Microsoft/Terminal</a></code></span></div>
        </div>
        </div>
        <div><br>
        </div>
        <div>Windows Terminali Github üzerinden indirip Windows Server 2022 üzerinde powershell ile bir kaç komut ile kurup devreye alabilirsiniz.
        <br>
        </div>
        <div><br>
        </div>
        <div>İlk önce bir powershell penceresi açınız ve aşağıdaki komutu çalıştırınız. Bu komut ile GitHub üzerinden Windows Terminal dosyasının indirme işlemini gerçekleştirebilirsiniz.
        <br>
        </div>
        <div><br>
        </div>
        <div>
        <div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Invoke-WebRequest -Uri
        <a href="https://github.com/microsoft/terminal/releases/download/v1.7.1091.0/Microsoft.WindowsTerminal_1.7.1091.0_8wekyb3d8bbwe.msixbundle">
        https://github.com/microsoft/terminal/releases/download/v1.7.1091.0/Microsoft.WindowsTerminal_1.7.1091.0_8wekyb3d8bbwe.msixbundle</a> -outfile Microsoft.WindowsTerminal_1.7.1091.0_8wekyb3d8bbwe.msixbundle</code></span></div>
        </div>
        </div>
        <div><br>
        </div>
        <div>Komut Uygulaması <br>
        </div>
        <div><br>
        </div>
        <div>
        <div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Windows PowerShell</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Copyright (C) Microsoft Corporation. All rights reserved.</code></span></div>
        <div style="background-color: #ffffff;"><span><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</code><span style="margin-left: 360px !important;"><code style="color: #000000;">Install the
        latest PowerShell for new features and improvements! <a href="https://aka.ms/PSWindows%20">
        https://aka.ms/PSWindows&nbsp;</a>;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; PS C:\Users\emreozanmemis&gt; Invoke-WebRequest -Uri
        <a href="https://github.com/microsoft/terminal/releases/download/v1.7.1091.0/Microsoft.WindowsTerminal_1.7.1091.0_8wekyb3d8bbwe.msixbundle">
        https://github.com/microsoft/terminal/releases/download/v1.7.1091.0/Microsoft.WindowsTerminal_1.7.1091.0_8wekyb3d8bbwe.msixbundle</a> -outfile Microsoft.WindowsTerminal_1.7.1091.0_8wekyb3d8bbwe.msixbundle</code></span></span></div>
        </div>
        </div>
        <div><br>
        </div>
        <div>İndirme tamamlandıktan sonra paketi açmak için aşağdıaki komutu kullanınız <br>
        </div>
        <div><br>
        </div>
        <div>
        <div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Add-AppxPackage -Path .\Microsoft.WindowsTerminal_1.7.1091.0_8wekyb3d8bbwe.msixbundle</code></span></div>
        </div>
        </div>
        <div><br>
        </div>
        <div>Komut Uygulaması <br>
        </div>
        <div><br>
        </div>
        <div>
        <div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Windows PowerShell</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Copyright (C) Microsoft Corporation. All rights reserved.</code></span></div>
        <div style="background-color: #ffffff;"><span><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</code><span style="margin-left: 360px !important;"><code style="color: #000000;">Install the
        latest PowerShell for new features and improvements! <a href="https://aka.ms/PSWindows%20">
        https://aka.ms/PSWindows&nbsp;</a>;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; PS C:\Users\emreozanmemis&gt; Invoke-WebRequest -Uri
        <a href="https://github.com/microsoft/terminal/releases/download/v1.7.1091.0/Microsoft.WindowsTerminal_1.7.1091.0_8wekyb3d8bbwe.msixbundle">
        https://github.com/microsoft/terminal/releases/download/v1.7.1091.0/Microsoft.WindowsTerminal_1.7.1091.0_8wekyb3d8bbwe.msixbundle</a> -outfile Microsoft.WindowsTerminal_1.7.1091.0_8wekyb3d8bbwe.msixbundle</code></span></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PS C:\Users\emreozanmemis&gt; Add-AppxPackage -Path .\Microsoft.WindowsTerminal_1.7.1091.0_8wekyb3d8bbwe.msixbundle</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PS C:\Users\emreozanmemis&gt;</code></span></div>
        </div>
        </div>
        <div><br>
        </div>
        <div>Kurulum tamamlandıktan sonra Windows terminal kullanımınız için hazırdır. <br>
        </div>
        <div><br>
        </div>
        <div><br>
        </div>
        <div><a href="https://social.technet.microsoft.com/wiki/cfs-file.ashx/__key/communityserver-wikis-components-files/00-00-00-00-05/1016.windows-terminal.PNG"><img alt="" src="https://social.technet.microsoft.com/wiki/resized-image.ashx/__size/550x0/__key/communityserver-wikis-components-files/00-00-00-00-05/1016.windows-terminal.PNG" style="border-width: 0px; border-style: solid;"></a></div>
        <div><br>
        </div>
        <div>Widnows Termianl Preview</div>
        <div><br>
        </div>
        <div><a href="https://social.technet.microsoft.com/wiki/cfs-file.ashx/__key/communityserver-wikis-components-files/00-00-00-00-05/5670.2windows-terminal.PNG"><img alt="" src="https://social.technet.microsoft.com/wiki/resized-image.ashx/__size/550x0/__key/communityserver-wikis-components-files/00-00-00-00-05/5670.2windows-terminal.PNG" style="border-width: 0px; border-style: solid;"></a></div>
        <div><br>
        </div>
        <div><br>
        </div>
        <div><br>
        </div>
        <div><br>
        </div>
        <div><br>
        </div>
        <div><br>
        </div>