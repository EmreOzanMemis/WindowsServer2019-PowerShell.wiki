<p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN1.png">
        </p>
        <p>İki farklı lokasyonunuzu aynı networkda gibi çalıştırmak isteyebilirsiniz. iki farklı lokasyonunuz için bu işlemi çeşitli donanım araçları ile sağlayabilirsiniz ancak bu işlemi bir Windows server üzerinde bir kaç işlem ile yapılandırabilrisiniz. Oluşturduğum
        test ortamında yaptığım site to site (s2s) vpn çalışmasını aşağıda inceleyebilrisiniz.
        <br>
        <br>
        s2s VPN yapacağımız sunucular üzerinde ikinci ethernet kartlarının aktif olması gerekmektedir.
        </p>
        <p>Ethernet kartlarının birincisi ile internet bağlantısı ikincisi ile lokal bağlantı sağlanacaktır.
        </p>
        <p>VPN kurulumuna başlamadan önce s2s bağlantı yapacak olan sunucularımızın network kartlarını yapılandırarak IPlerimizi tanımlıyoruz.
        </p>
        <p><strong>VPN Server01 </strong></p>
        <p>İnternet bağlantısı yapacağımız VPN server01'in birinci ethernet kartını yapılandırıyoruz.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN2.png">
        </p>
        <p>lokal bağlantı yapacağımız VPN server01'in ikinci ethernet kartını yapılandırıyoruz.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN3.png">
        </p>
        <p><strong>VPN Server02 </strong></p>
        <p>İnternet bağlantısı yapacağımız VPN server02'in birinci ethernet kartını yapılandırıyoruz.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN4.png">
        </p>
        <p>lokal bağlantı yapacağımız VPN server02'in ikinci ethernet kartını yapılandırıyoruz.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN5.png">
        </p>
        <p>VPN sunucularımız üzerinde server manager dashboard bölümünden add roles and features butonuna tıklayınız.
        </p>
        <p>Server roles kısımından "Remote Access" role seçiniz ve next butonuna basınız.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN6.png">
        </p>
        <p>"Role Services" bölümünden "routing" seçiniz. </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN7.png">
        </p>
        <p>Add features that are reqired for routing penceresinde "add features" butonuna basıyoruz.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN8.png">
        </p>
        <p>Otomatik olarak DirectAccess and VPN (RAS) seçili gelecektir. Routing ile beraber seçili olduğundan emin olup next butonuna basınız.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN9.png">
        </p>
        <p>Role and features özetimizi kontrol edip "Install" butonuna basınız. </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN10.png">
        </p>
        <p>Aynı role s2s VPN yapacak iki sunucuda da yüklü olması gerekmektedir. </p>
        <p>VPN Server01 sunucumuzda VPN role yükleme işlemi tamamlanmıştır. Close butonuna basarak çıkıyoruz.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN11.png">
        </p>
        <p>VPN Server02 sunucumuzda da aynı işlemleri yapıyoruz. </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN12.png">
        </p>
        <p>VPN server01 üzerinde "routing and remote access" uygulamasını çalıştırıyoruz.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN13.png">
        </p>
        <p>Routing and Remote Access uygulamasında sol taraftan sunucumuzu sağ tıklayıp "configure and enable routing and remote access" tıklıyoruz.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN14.png">
        </p>
        <p>Configuration penceresinin ilk ekranında next diyerek bir sonraki ekrana geçiyoruz. "Virtual private network (VPN) Access and NAT" seçiyoruz. Next butonuna basıyoruz.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN15.png">
        </p>
        <p>VPN connection ekranında internete çıkacağımız ethernet kartını seçiyoruz. Next butonuna basıyoruz.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN16.png">
        </p>
        <p>IP Assignment ekranında karşımıza iki seçenek geliyor. Ortamda DHCP server var ise "Automatically" yoksa "from a specifen range of adresses" seçeneğini seçiyoruz. Benim test ortamımda DHCP olmadığı için ikinci seçeneği seçip devam ediyorum.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN17.png">
        </p>
        <p>Adress range assignment ekranı karşımıza gelecektir. New butonuna basarak VPN bağlantısı sağlayacak makinaların alacağı local IP aralığını belirtiyoruz. Next butonuna basıyoruz.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN18.png">
        </p>
        <p>Managing multiple remote access servers ekranında Radius server yapılandırması isteyip istemediğimizi soruyor ortamımızda Radius server olmadığı için "no" seçeneğini seçip next butonuna basıyoruz.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN19.png">
        </p>
        <p>Summary bölümünde yaptığımız işlemleri kontrol edip finish butonuna basıyoruz.
        </p>
        <p>VPN Server02 nolu sunucumuzda aynı işlemleri yapıyoruz. </p>
        <p>VPN Server01 geri dönüyoruz. Routing and remote Access uygulamamızda network interfaces sağ tıklayıp "new demand-dail interface" tıklıyoruz.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN20.png">
        </p>
        <p>Aşağıdaki adımları takip ediyoruz. </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN21.png">
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN22.png">
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN23.png">
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN24.png">
        </p>
        <p>S2s bağlantı kuracağımız diğer VPN serverimizin internet çıkış IPsini giriyoruz.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN25.png">
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN26.png">
        </p>
        <p>Bağlanacağımız VPN serverin lokal network IP adresini belirtiyoruz. </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN27.png">
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN28.png">
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN29.png">
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN30.png">
        </p>
        <p>VPN Server01 yapılandırmamızı tamamladık </p>
        <p>VPN Server02 üzerinde de aynı işlemleri yapıyoruz. </p>
        <p>İşlemlerimiz tamamladıktan sonra </p>
        <p>VPN Server01 geri dönüyoruz. Routing and remote Access uygulamamızda network interface bölümünde oluşturmuş olduğumuz sts interfaceni buluyoruz. Sağ tıklayıp connect butonuna basıyoruz.
        </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN31.png">
        </p>
        <p>Bağlandığını göreceksiniz. </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN32.png">
        </p>
        <p>VPN server02 içinde aynı işlemi gerçekleştiriyoruz. </p>
        <p><img alt="" src="https://www.emreozanmemis.com/wp-content/uploads/2019/06/061019_1239_S2sVPN33.png">
        </p>
        <p>S2s VPN bağlantımız tamamlanmıştır. </p>