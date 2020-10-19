<p>Windows Server 2019, Windows Server 2016 ve Windows Server 2012 s&uuml;r&uuml;mlerinde kullanabileceğiniz "Hyper-V" i&ccedil;in birden fazla aynı anda vm'i otomatik olarak oluşturabileceğiniz bir scripti sizlerle paylaşmak isterim.</p>
<p>VMismi, VMyeri ve ISOpath tanımlamaları ile başlayacağınız işleme son olarak oluşacak olan vm kaynaklarını belirterek işleme strart verebilirsiniz.</p>
<p>İlgili scripti yapınıza g&ouml;re d&uuml;zenledikten sonra powershell konsolonuza yapıştırabilir yada ps1 dosyası oluşturarak kullanabilirsiniz.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<div class="scriptcode">
<div class="pluginEditHolder" pluginCommand="mceScriptCode">
<div class="title"><span>PowerShell</span></div>
<div class="pluginLinkHolder"><span class="pluginEditHolderLink">Edit</span>|<span class="pluginRemoveHolderLink">Remove</span></div>
<span class="hidden">powershell</span>
<pre class="hidden"># Bu script coklu vm acmak icin hazirlanmistir.

#VM isimlerini okuyacagi dosya tanimlamasini yapiniz
$VMismi = Get-Content (Read-Host "VM isimleri olan dosyanın path giriniz.")

#Kurulum yapacaginiz isletim sistemi ISOsunu tanimlayiniz.
$ISOpath = Read-Host "ISOnuzun bulundugu dosyanın path giriniz."

#VM diskinin olusacagi path belirtiniz.
$VMyeri = "$Home\Hyper-V\Virtural Machines"

#Virtual switch olusturup adini ve  turunu belirleiyin.
New-VMSwitch -Name "PrivateNetwork" -SwitchType Private
$VMNet = "PrivateNetwork"

#VM olusturmak icin disk size, memory size ve pathleri tanimlayiniz.
Foreach($vm in $VMismi) { New-VM -Name $VM -Generation 2 -SwitchName $VMNet 
 New-VHD -Path "$VMyeri\$VM\$vm.vhdx" -Dynamic -SizeBytes 40GB
 ADD-VMHardDiskDrive -VMismi $vm -Path "$VMLOC\$VM\$vm.vhdx"
 Set-VM $VM -MemoryMinimumBytes 1GB
 Add-VMDvdDrive -VMismi $vm -Path $ISOpath
}</pre>
