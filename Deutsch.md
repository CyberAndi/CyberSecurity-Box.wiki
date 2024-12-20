<img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/Screenshot_CyberSecBox.png" alt="Logo" width="25%"><br>
# CyberSecurity-Box 
<h4>(inkl. Ad Blocker, <img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/unbound_logo.png" style="max-width: 100%; vertical-align: middle; background-color: rgba(230,230,230,0.7); padding: 0.15em 0.25em; height:1em" height="16px"></img> (DNS), <img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/tor-logo%402x.png" style="max-width: 100%;  padding: 0em; height:1em"  height="16px"> oder optional mit <img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/pihole.png" style="max-width: 100%;  padding: 0em; height:1em"  height="16px"> Pi-Hole(incl. DB) und ntopng) </h4>
<p>
  Lade zuerst den <b><a href="https://brave.com/download/" target="_blank"><img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/brave-logo-sans-text.svg" height="14px"> Brave-Browser</a></b> von der <a href="https://brave.com/" target="_blank">Brave-Website</a> 
<p>
<ol>
<li><h3>Alternative 1 - Installation auf einem <img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/openWRT.png" height="20px" style="max-width: 100%; vertical-align: middle">-Router(<img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/AVM_logo.png" height="20px" style="max-width: 100%; vertical-align: middle; background-color: rgba(230,230,230,0.7)"> Fritz!Box, <img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/tplink-logo-white.svg" height="20px" style="max-width: 100%; vertical-align: middle">, <img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/ASUS_logo.png" height="20px" style="max-width: 100%; vertical-align: middle"> etc.)</h3>
  Gehe zur <a href="https://openwrt.org/" target="_blank"> <img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/openWRT.png" height="14px"> -Seite</a> und lade die passende <b><a href="https://firmware-selector.openwrt.org/" target="_blank">Firmware</a></b> Deines Routermodels runter. Zuvor clicke auf <code>Customize installed packages and/or first boot script</code> und l&ouml;sche den gesamten Inhalt. Danach f&uuml;ge <br><br>  
  <pre><code>ath10k-board-qca4019 ath10k-firmware-qca4019-ct base-files busybox ca-bundle dnsmasq-full dropbear firewall4 fstools kmod-ath10k-ct kmod-gpio-button-hotplug kmod-leds-gpio kmod-nft-offload kmod-usb-dwc3 kmod-usb-dwc3-qcom kmod-usb3 libc libgcc libustream-mbedtls logd mtd netifd nftables odhcp6c odhcpd-ipv6only opkg ppp ppp-mod-pppoe procd procd-seccomp procd-ujail uboot-envtools uci uclient-fetch urandom-seed urngd wpad-basic-mbedtls fritz-tffs fritz-caldata luci stubby tor tor-geoip unbound-daemon unbound-anchor unbound-control-setup unbound-host unbound-checkconf luci-app-unbound tc luci-app-qos luci-app-nft-qos nft-qos kmod-nls-cp437 kmod-nls-iso8859-1 nano wget curl openssh-sftp-server getdns drill bind-dig ca-certificates acme luci-app-acme php8-fpm php8-cgi mwan3 luci-app-mwan3 luci-app-uhttpd</code></pre>
  in das Feld <code>Installed Packages</code> ein.<br><br>
<img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/Make Firmware.gif" alt="Make Firmware" width="50%"> </img>
<br><br>
  <img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/Firmware_Config.png" alt="select_packages" width="50%"> </img><br><br>
Und in das Feld <code>Script to run on first boot (uci-defaults)</code> den folgenden Code<br><br>
   <pre><code>
uci set network.wan6.disabled='1'
uci delete wireless.radio0.disabled
uci delete wireless.radio1.disabled
uci set uhttpd.main.index_page='index.php'
uci set uhttpd.main.interpreter='.php=/usr/bin/php-cgi'
uci commit && reload_config
service network Restart & wait 
wget https://github.com/CyberAndi/CyberSecurity-Box/raw/CyberSecurity-Box/customize_firmware.sh -P /root/ && sh /root/customize_firmware.sh & wait
service network restart
	cat << EOF > /etc/rc.local
		if [ ! -f /root/openWRT23_install.sh ]
			then
        			rm /www/index.html
	  			wget https://github.com/CyberAndi/CyberSecurity-Box/raw/CyberSecurity-Box/customize_firmware.sh -P /root/ && sh /root/customize_firmware.sh & wait
				wget https://github.com/CyberAndi/CyberSecurity-Box/raw/CyberSecurity-Box/openWRT23_install.sh -P /root/
	  			wget https://github.com/CyberAndi/CyberSecurity-Box/raw/CyberSecurity-Box/index.php -P /www/
			else
				rm /root/*.sh
		fi
		if [ ! -f /root/run ] 
			then
                		echo $(date) > /root/run
                		exit 0
		fi
		rm /etc/rc.local
		echo "<?php phpinfo(); ?>" > /www/phpinfo.php
		echo "exit 0" > /etc/rc.local
	EOF
exit 0
</code></pre>
 einfügen.<br><br>
    Dann generiere mit <code>Request Build</code> die Firmware.<br><br>
  <img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/Request_build.png" alt="select_packages" width="50%"> </img>.<br><br>
  Danach lade mit <code>Kernel</code> die Datei runter.<br><br>
  <img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/generate_firmware.png" alt="select_packages" width="50%"> </img>
  <br><br>
  Nach dem Flashen der Firmware benutze SSH oder <a href="https://www.putty.org/">Putty</a> f&uuml;r die Installation und tippe die folgenden Zeilen ein.<br><br>
  <pre><code>ssh [ip-address vom OpenWRT]</code></pre>
  User: <i><b>root</b></i>
  <br>
  Password: <i><b></b></i><br><br>
  Bitte &auml;ndere bitte sofort das Passwort<br><br>
  <pre><code>passwd
[newpassword]
[newpassword]</code></pre>
  Bitte notiere es Dir an einer sicheren Stelle. <i><b>newpassword</b></i>.<br><br>
Jetzt springe zur <a href="#afterreboot">Netzwer&uuml;bersicht</a>.
<br><br><details>
<summary>Wurde der Code nicht bei <code>Script to run on first boot (uci-defaults)</code> eingef&uuml;gt, dann downloade das unten genannte Installationsscript. (F&uuml;r mehr Informationen &ouml;ffne hier). Es startet danach automatisch.</summary><br>Sonst &uuml;bersspringe diesen Bereich und gehe zur <a href="#afterreboot">Netzwerk&uuml;bersicht</a>.<br><br>
  <br>
  Lade das Installscript mit:<br><br>
  f&uuml;r OpenWRT Version 23.x.xx<br><br>
  <pre><code>wget https://github.com/CyberAndi/CyberSecurity-Box/raw/CyberSecurity-Box/Install/openWRT23_install.sh && sh openWRT23_install.sh
  </code></pre>
  <br>
  f&uuml;r OpenWRT Version 22.x.xx<br><br>
  <pre><code>wget https://github.com/CyberAndi/CyberSecurity-Box/raw/CyberSecurity-Box/Install/openWRT22_install.sh && sh openWRT22_install.sh
  </code></pre>
  <br>
  f&uuml;r OpenWRT Version 21.x.xx<br><br>
  <pre><code>wget https://github.com/CyberAndi/CyberSecurity-Box/raw/CyberSecurity-Box/Install/openWRT21_install.sh && sh openWRT21_install.sh
  </code></pre>
  <br>
  f&uuml;r OpenWRT Version 19.x.xx<br><br>
  <pre><code>wget https://github.com/CyberAndi/CyberSecurity-Box/raw/CyberSecurity-Box/Install/openWRT19_install.sh && sh openWRT19_install.sh
  </code></pre>
  herunter und es startet gleich automatisch. <br> <br> Jetzt erscheinen einige Fragen zu Deinem Netzwerk und Deinen Ger&auml;ten.  <b>Achtung: Alle Parameter werden ben&ouml;tigt !!</b>.
  <p>
 <img src="https://user-images.githubusercontent.com/46010442/127338090-c8fa4a0c-c2ec-4e62-938e-9c5b6320bd41.jpg" width=489px></details>
  <p></li>
   <li><h3 id="afterreboot">Nach dem Reboot hast Du folgende Netzwerke angelegt:</h3><br><br>
    <ul>
    <li><b>REPEATER</b> f&uuml;r interne Kommunikation zwischen Router und Repeater auf allen oben angelegten Netzwerken.</li>
    <li><b>VOICE</b> f&uuml;r Amazon Alexa, Google Assistent oder andere Spachassistenten</li>
    <li><b>CONTROL</b> f&uuml;r IR/RF-Steuerung wie z. B. Logitech Harmony, Broadlink etc. </li> 
    <li><b>HCONTROL</b> f&uuml;r Homeautomation oder Smarthome (Heizung, Klimaanlagen, T&uuml;r-, Fenster-Kontakte, smarte Stromschalter etc.)</li>
    <li><b>ENTERTAIN</b> f&uuml;r TVs, PlayStation, X-Box, Mediaplayer, DVD-Player und BlueRay-Player etc.</li>
    <li><b>DMZ</b> f&uuml;r NAS, Netzwerk-Festplatten, PLEX-Server, UPNP/DLNA-Servers, Datenbank-Server, Mail-Server und Web-Server etc.</li>
    <li><b>INET</b> f&uuml;r Clients/PCs mit Zugang zum .onion- und Tor-Netzwerk</li>
    <li><b>GUEST</b> nur f&uuml;r Deine G&auml;ste</li>
  </ul><br>
  Alle WLAN-Netze haben folgendes WiFi-Passwort/-Key: <i><b>Cyber,Sec9ox</b></i><br><br>
  Alle diese separaten Subnetze haben ein eigenes <b>VLAN (Virtuelles LAN)</b>, welches jeweils einen eigenen Ethernet-Port am Router besitzen. Die VLAN-IDs liegen jeweils zwischen <b>VLAN_ID 101</b> und <b>VLAN_ID 106</b>. 
  <p>
  Die passenden Screenshots befinden sich <a href="https://github.com/CyberAndi/CyberSecurity-Box/wiki/Deutsch#screenshots">hier</a>. 
  </li>
  
  <li><h3>Alternative 2 - Installation CyberSecurity-Box ( <img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/RaspBerry.png" height="20px" style="max-width: 100%; vertical-align: middle"></img> Raspberry-Pi)</h3>
  Als erstes braucht man einen Raspberry Pi 3b oder 4 und eine Micro-SD-Card mit mindestens 8 GByte Speicherplatz.
  Daf&uuml;r nehmen wir das passende <b><a href="https://www.raspberrypi.org/downloads/raspbian/" target="_blank">Raspbian-SD-Card-Image</a></b> oder die Datei <b>CyberSecurityBox_2.img</b>. diese ist ein Pi-Hole, UnBound und torrc Image welches sofort nutzbar ist.
  <br>Schreibe eines der beiden genannten Images mit <b><a href="https://www.balena.io/etcher/" target="_blank">balenaEtcher</a></b> auf die SD-Karte. <br>Stecke die SD-Card in den RasPi. Und benutze SSH oder <a href="https://www.putty.org/">Putty</a> f&uuml;r die Installation und tippe folgenden Code ein:.<br><br>
  <pre><code>ssh [ip-address vom RasPi]</code></pre>
  User: <i><b>pi</b></i>
  <br>
  Password: <i><b>raspberry</b></i><br><br>
  &Auml;ndere das Passwort mit dem Befehl:<br><br>
  <pre><code>passwd
[newpassword]
[newpassword]</code></pre>
  Bitte das ge&auml;nderte <i><b>newpassword</b></i> sicher notieren.<br>
  <br>Jetzt mit folgenden Text weitertippen:<br>
  <pre><code>sudo su
apt-get update
apt-get upgrade -y</code></pre>
  <ul>
    <li>
<h4>Tippe zur Installation</h4>
     <pre><code>apt-get install tor unbound privoxy ntopng postfix iptables-persistent netfilter-persistent -y
curl -sSL https://install.pi-hole.net | bash</code></pre>
     und folge den Anweisungen am Bildschirm.<br>
    </li>
    <li>
    <h4>Die Datei <a href="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberAndi-Pi-Hole-5/pi-hole-teleporter_2020-06-07_09-38-48.tar.gz" 
target="_blank">pi-hole-teleporter_2020-06-07_09-38-48.tar.gz</a></h4>
      ist die neuste Version mit <b>PiHole 5.0 und Datenbank-Unterst&uuml;tzung</b>. Diese beinhaltet ein Porn-, Werbe- und Tracking-Sperre f&uuml;r Webseiten.
    </li>
    <li>
    <h4><a href="https://github.com/CyberAndi/CyberSecurity-Box/raw/master/pi-hole-teleporter_CyberSecurity_Box_without_Porn.tar.gz" target="_blank">pi-hole-teleporter_CyberSecurity_Box_without_Porn.tar.gz</a></h4> enth&auml;lt eine White- und Blacklist (Werbung und Malware). <b> f&uuml; Pi-Hole 4 und fr&uuml;her.</b></li>
    <li>
    <h4>Unter <a href="https://github.com/CyberAndi/CyberSecurity-Box/raw/master/pi-hole-teleporter_CyberSecurity_Box_without_Porn.tar.gz" target="_blank">pi-hole-teleporter_CyberSecurity_Box_2018-12-20_.tar.gz</a></h4> sind White- und Blacklist (Werbung, Malware, Tracking und Porn).<b> F&uuml;r Pi-Hole 4 und fr&uuml;her</b></li>
    <li>
    <h4>F&uuml;r Pi-Hole 4 mit <a href="https://github.com/CyberAndi/CyberSecurity-Box/raw/master/regex.list" target="_blank">regex.list</a></h4> enth&auml;lt Blacklist (Werbung, Malware, Tracking und Porn) mit &uuml;ber 40% Sperrrate.</li> 
<li>In der Datei <a href="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberAndi-Pi-Hole-5/pi-hole-teleporter_2020-06-07_09-38-48.tar.gz" target="_blank">pi-hole-teleporter_2020-06-07_09-38-48.tar.gz</a> ist eine REGEX-Liste f&uuml;r Pi-Hole5.
   <p>
    <pre><code>service pihole-FTL stop
service unbound stop
service privoxy stop
service tor stop
curl -sSL --compressed https://github.com/CyberAndi/CyberSecurity-Box/raw/Version2/whitelist_Alexa_Google_Home_Smarthome.txt > whitelist.txt
curl -sSL --compressed https://github.com/CyberAndi/CyberSecurity-Box/raw/Version2/tor/torrc > torrc
curl -sSL --compressed https://github.com/CyberAndi/CyberSecurity-Box/raw/Version2/unbound/root.hints > root.hints
curl -sSL --compressed https://github.com/CyberAndi/CyberSecurity-Box/raw/Version2/unbound/unbound.conf > unbound.conf
curl -sSL --compressed https://github.com/CyberAndi/CyberSecurity-Box/raw/Version2/unbound/unbound.conf.d/test.conf > unbound_tor_pihole.conf
curl -sSL --compressed https://github.com/CyberAndi/CyberSecurity-Box/raw/Version2/unbound.sh > unbound.sh
curl -sSL --compressed https://github.com/CyberAndi/CyberSecurity-Box/raw/Version2/privoxy/config > config
curl -sSL --compressed https://github.com/CyberAndi/CyberSecurity-Box/raw/Version2/boxed-bg.jpg > boxed-bg.jpg
curl -sSL --compressed https://github.com/CyberAndi/CyberSecurity-Box/raw/Version2/boxed-bg.png > boxed-bg.png
curl -sSL --compressed https://github.com/CyberAndi/CyberSecurity-Box/raw/Version2/blockingpage.css > blockingpage.css
curl -sSL --compressed https://github.com/CyberAndi/CyberSecurity-Box/raw/Version2/AdminLTE.min.css > AdminLTE.min.css
curl -sSL --compressed https://github.com/CyberAndi/CyberSecurity-Box/raw/Version2/skin-blue.min.css > skin-blue.min.css
<br>
cp whitelist.txt /etc/pihole/whitelist.txt
cp root.hints /etc/unbound/root.hints
cp unbound.conf /etc/unbound/unbound.conf
cp unbound.sh /etc/cron.weekly
cp unbound_tor_pihole.conf /etc/unbound/unbound.conf.d/unbound_tor_pihole.conf -r -v
cp config /etc/privoxy/config
cp boxed-bg.jpg /var/www/html/admin/img/boxed-bg.jpg
cp *.css /var/www/html/admin/style/vendor/
cp blockingpage.css /var/www/html/pihole/
<br>
service tor start
service privoxy start
service unbound start
service pihole-FTL start
    </code></pre>
   </li>
  </ul>
  
  <li><h3>Option for Alternative 2 Pi_Hole- Konfiguration auf einer AVM FRITZ!Box mit passendem Einstellungen f&uuml;r IT-Sicherheit und Port-Listen</h3>
<h4>Das <a href="https://github.com/CyberAndi/CyberSecurity-Box/blob/master/CyberSecurityBox.zip" target="_blank">Zip-File</a></h4> beinhaltet ein AVM FRITZ!Box-Export f&uuml;r FRITZ OS 6.80 und neuer. Dieser beinhaltet Firewall-Regeln f&uuml;r Amazon Alexa/Echo, Google Assistent, NAS, MS-Servers etc.<br><br>
  <img src="https://github.com/CyberAndi/CyberSecurity-Box/blob/CyberSecurity-Box/wiki_pic/Schema.PNG" width="450px">
  </li>
</ol></p>
<p>
F&uuml;r mehr Informationen besuche <a href="https://cyberandi.tumblr.com/Smarthome">https://cyberandi.tumblr.com/Smarthome</a>
</p>
<hr>
&copy; CyberAndi 2019-2024 

email: [programming@cyberandi.slmail.me](mailto:programming@cyberandi.slmail.me)<br>
https://cyberandi.tumblr.com
<p>
<hr></hr>
<p>
<h3>Screenshots</h3>
<p>
<img src="https://user-images.githubusercontent.com/46010442/127338090-c8fa4a0c-c2ec-4e62-938e-9c5b6320bd41.jpg" width=50%>
<p>
  <img src="https://user-images.githubusercontent.com/46010442/133788783-9ef6d6c9-4428-4bb1-9971-ddb40f524e4b.png"  width=50%>
 <p>
 <img src="https://user-images.githubusercontent.com/46010442/133788864-be55d84f-47d3-44b9-9134-31b903ff1938.png"  width=50%>
 <p>
 <img src="https://user-images.githubusercontent.com/46010442/133788889-e6e42258-6f8d-4d8b-a3f3-2d557e490531.png"  width=50%>
<p>
 <img src="https://user-images.githubusercontent.com/46010442/133786871-56b38494-6326-4194-8e37-1f62a4b30d9d.png"  width=50%>
<p>
 <img src="https://user-images.githubusercontent.com/46010442/133786876-76f2cf7d-5fe4-4a64-81a5-66d1333a52ec.png"  width=50%>
 <p>
 <img src="https://user-images.githubusercontent.com/46010442/133786879-ebaed5be-1853-48c2-b3fa-dc22966e454f.png"  width=50%>
 <p>
 <img src="https://user-images.githubusercontent.com/46010442/133790948-5b2b2d82-c296-4484-831b-9527ed791ba9.png"  width=50%> 
 <p>
 <img src="https://user-images.githubusercontent.com/46010442/133790213-459364b2-5120-491f-8db4-7b009f8ed46b.png"  width=50%>
 <p> 
<img src="https://user-images.githubusercontent.com/46010442/133786886-1caf75ce-e220-40d3-adcb-980bf081a8a9.png"  width=50%>
<p>
<img src="https://user-images.githubusercontent.com/46010442/133786890-071828fc-80dd-4ce6-ab08-15ce47c9f000.png"  width=50%>
<p>
<img src="https://user-images.githubusercontent.com/46010442/133786902-e4167664-97dc-4a85-a491-0698f349a572.png"  width=50%>
<p> 
<img src="https://user-images.githubusercontent.com/46010442/133786905-74f2d27a-8813-46a1-b4f9-bd415abbe14a.png"  width=50%>
<p>
<img src="https://github.com/CyberAndi/CyberSecurity-Box/assets/46010442/d3fcdc8a-b8f0-4531-bca4-b7e9831a020b.png" width=50%>
<p>
<img src="https://github.com/CyberAndi/CyberSecurity-Box/assets/46010442/282b4391-3a9e-4efe-8b8a-73efd6b22dc0.png" width=50%>
<p>
<img src="https://github.com/CyberAndi/CyberSecurity-Box/assets/46010442/5b502b53-1cea-4024-afc5-3847ac6cccca.png" width=50%>
<p>
<img src="https://github.com/CyberAndi/CyberSecurity-Box/assets/46010442/3906e52e-3e02-47ae-9b61-ecb9e498955b.png" width=50%>
