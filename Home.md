# Feste IPs zuhause in pfsense via WireGuard Tunnel - Administrator
Backup von: https://administrator.de/tutorial/feste-ips-zuhause-in-pfsense-via-wireguard-tunnel-1124828094.html

Feste öffentliche IP-Adressen sollen zuhause am privaten Internetanschluss (mit dynamischer WAN-Adresse) für sämtliche Serverdienste (z.B. Exchange, Webserver, Gameserver etc.) nutzbar sein.

Ich habe bereits vor einiger Zeit eine Anleitung zur Einrichtung eines GRE Tunnels erstellt ([Link](https://administrator.de/tutorial/feste-ips-zuhause-in-pfsense-via-gre-tunnel-567618.html "Link")).  
Es ist zum Verständnis durchaus hilfreich, auch einen Blick auf die GRE Anleitung zu werfen.

Heute soll es um einen WireGuard Tunnel gehen. WireGuard ist ein neues VPN Protokoll, welches trotz Verschlüsselung extrem schnell ist.  
Außerdem ist es direkt im Linux-Kernel integriert.  
Mit dem Release der Version 2.5.2 ist WireGuard nun auch unter pfsense verfügbar.

  

# Einleitung

Die Business Tarife mit einer festen IP-Adresse sind in der Regel unverhältnismäßig teuer und mehr als eine IP oder auch Subnetze gibt es sowieso nicht. So auch in meinem Fall. Ich habe zuhause eine Gigabit FTTH Anbindung von der Telekom. Der Business Tarif wäre monatlich doppelt so teuer und Entertain würde entfallen. Mehrere IP-Adressen und Subnetze sind nur über die unbezahlbare Standleitung (Company Connect, jetzt DeutschlandLAN Connect IP) möglich.

Mit dem GRE Tunnel aus der ersten Anleitung lief dann auch alles zufriedenstellend.  
Nun aber zu WireGuard...

  

# Umsetzung (Einzel IPs via NAT)

Einen Linux VPS bei einem Hoster deiner Wahl anmieten. Am besten in der Nähe deines Wohnorts bzw. einem guten Routing zu deinem Internetprovider.  
Wichtig! Es muss eine VM sein. VPS auf Containerbasis funktionieren meist nicht, da die erforderlichen Kernel-Treiber vom Host nicht zur Verfügung gestellt werden.

Danach müssen noch eine oder auch mehrere zusätzliche IPv4-Adresse(n) oder alternativ ein IPv4-Subnetz beim Hoster gebucht werden.  
In dieser Anleitung wird das Routing für eine feste IP beschrieben.

# Konfiguration VPS Seite

Für ein besseres Verständnis werden folgende Adressen von nun an verwendet  
Haupt IP VPS: 1.1.1.1/32  
Zweite IP VPS: 2.2.2.2/32 (**Das wird später die feste IP für pfsense**)  
WAN IP zuhause: 5.5.5.5 (Unwichtig, da die WAN IP nicht irgendwo fest eingetragen werden muss)  

IP-Tools installieren (idR. vorinstalliert)

```
apt install iptables iproute2 net-tools
```


Packet-Forwarding aktivieren

```
echo 'net.ipv4.ip_forward=1' >> /etc/sysctl.conf  

Wenn IPv6 genutzt werden soll:
echo 'net.ipv6.conf.all.forwarding=1' >> /etc/sysctl.conf  
echo 'net.ipv6.conf.all.proxy_ndp=1' >> /etc/sysctl.conf  

sysctl -p
```


Mein Setup-Skript laden  
[GitHub Link](https://github.com/MokkaSchnalle/PublicIP-Tunnel-Manager "GitHub Link")

Die config\_sample.sh umbenennen in config.sh und mit einem Editor deiner Wahl bearbeiten.  
Hier ein Ausschnitt der Datei:

```
tun_proto="wg"  

##############
# Interfaces #
##############
nic="eth0"  
tun_if="wg0"  

##############
# Addresses  #
##############
# Public IP used for tunnel. Should be the main IP of your VPS
local_ip="1.1.1.1"  
# Tunnel IP + network
tun_local_addr="172.20.1.1/30"  
# Tunnel IP of your home router
tun_remote_addr="172.20.1.2"  

#################
# IPv6 settings #
#################
ipv6="false"  
local_ip6=""  
tun_local_addr6=""  
tun_remote_addr6=""  

###############
# MTU setting #
###############
# GRE: Should be 1476 for normal ethernet WAN and 1468 for PPPoE connections
# WG: 1420 is default for Wireguard
tun_mtu="1420"  

################
# Public IP(s) #
################
# Define your public IPs that will be routed to your home router
# Use an array ( "IP1/CIDR" "IP2 "IP3" ... ) 
public_ip=( "2.2.2.2/32" )  
public_ip6=( )
```


Nun kann das Skript mit

einmal ausgeführt werden. Es wird dann automatisch WireGuard auf dem Server installiert.

WireGuard Keys generieren und in Dateien speichern

```
wg genkey | tee privatekey | wg pubkey > publickey
```


Wir benötigen für die Konfiguration nur den Private-Key des Servers und den Public-Key des Clients.  
Mit

können wir uns den Private-Key ausgeben lassen und in die config.sh einfügen.

Auf der VPS Seite sind wir nun erstmal fertig.  
Später muss dann noch der Public-Key des Clients nachgetragen werden. Weiter geht es zuhause unter pfsense.

Ausführen und Stoppen geht dann später über

# Pfsense Seite

## Packages

Wireguard installieren

[![2021-08-05_09-31-52](https://administrator.de/images/c/2021/08/05/981ee18f12a9354f3714908436eb7455.jpg "2021-08-05_09-31-52 - 981ee18f12a9354f3714908436eb7455 - Klicke auf das Bild, um es zu vergrößern")](https://administrator.de/images/c/2021/08/05/981ee18f12a9354f3714908436eb7455.jpg)

Einen neuen WireGuard Tunnel anlegen und ein Key-Pair generieren. Den Public-Key kopieren wir uns, um ihn in der config.sh des VPS einzutragen.

[![2021-08-05_09-33-37](https://administrator.de/images/c/2021/08/05/24ccf14d5bf4064bb05aa61332ca1c89.jpg "2021-08-05_09-33-37 - 24ccf14d5bf4064bb05aa61332ca1c89 - Klicke auf das Bild, um es zu vergrößern")](https://administrator.de/images/c/2021/08/05/24ccf14d5bf4064bb05aa61332ca1c89.jpg)

Außerdem müssen wir noch den VPS als Peer hinzufügen.  
Wir geben hier 0.0.0.0/0 als Netzwerk an, damit sämtlicher Traffic durch den Tunnel gehen kann. Was dann letztlich durch den Tunnel geht, hängt von den pfsense Rules ab. Es wird also nicht automatisch eine Default Route wie bei "Redirect Gateway" unter OpenVPN erstellt!

[![2021-08-05_09-36-55](https://administrator.de/images/c/2021/08/05/3201f89209d006da61b9577acd09b2f3.jpg "2021-08-05_09-36-55 - 3201f89209d006da61b9577acd09b2f3 - Klicke auf das Bild, um es zu vergrößern")](https://administrator.de/images/c/2021/08/05/3201f89209d006da61b9577acd09b2f3.jpg)

Der WireGuard Tunnel kann nun einem neuem Interface zugeordnet werden.

[![2021-08-05_09-38-30](https://administrator.de/images/c/2021/08/05/60fddd0a2ea200c7432f5debf710a861.jpg "2021-08-05_09-38-30 - 60fddd0a2ea200c7432f5debf710a861 - Klicke auf das Bild, um es zu vergrößern")](https://administrator.de/images/c/2021/08/05/60fddd0a2ea200c7432f5debf710a861.jpg)

Dieses Interface wird mit dem privaten Tunnel-Netzwerk 172.20.1.2/30 konfiguriert und es wird ein neues Gateway 172.20.1.1 erstellt.

[![2021-08-05_09-40-49](https://administrator.de/images/c/2021/08/05/fc56dc44f519c37bb5ce38d5ae8a09ac.jpg "2021-08-05_09-40-49 - fc56dc44f519c37bb5ce38d5ae8a09ac - Klicke auf das Bild, um es zu vergrößern")](https://administrator.de/images/c/2021/08/05/fc56dc44f519c37bb5ce38d5ae8a09ac.jpg)

Damit das Keep-Alive auf dem Tunnel funktioniert, muss noch eine ICMP Regel auf dem Tunnel Interface angelegt werden.

[![2021-08-05_10-25-12](https://administrator.de/images/c/2021/08/05/5e704ceef18d99bb86aa9622acd882c9.jpg "2021-08-05_10-25-12 - 5e704ceef18d99bb86aa9622acd882c9 - Klicke auf das Bild, um es zu vergrößern")](https://administrator.de/images/c/2021/08/05/5e704ceef18d99bb86aa9622acd882c9.jpg)

**MTU**  
Je nach Internetanschluss muss die MTU angepasst werden. Bei meinem Anschluss wird PPPoE für die Einwahl verwendet. Daher liegt die maximal mögliche Einheit bei (1500 Byte -8 Byte PPPoE -20 Byte IPv4 -8 Byte UDP - 40 Bytes WireGuard) 1424 Byte. WireGuard verwendet standardmäßig eine MTU 1420, weshalb das sowohl mit einem Ethernet WAN als auch mit PPPoE funktioniert.  
Einen Rechner gibt es hier: [Link](https://baturin.org/tools/encapcalc/ "Link")  

**Ein Ping zwischen pfsense und dem VPS sollte nun funktionieren.**

Ein weiteres Interface für das DMZ Netzwerk anlegen.  
Hier werden die Server angeschlossen, die öffentliche IPs bekommen sollen, welche dann z.B. per 1:1 NAT zugewiesen werden.  
Hierbei könnte es sich z.B. um eine physische Netzwerkkarte oder auch um ein VLAN Interface handeln.  

## Routing

Die Public IP für pfsense wird als VIP/IP-Alias auf dem WireGuard Interface angelegt.

[![2021-08-05_09-52-01](https://administrator.de/images/c/2021/08/05/03b8e5b8821a16937c3dc389c3c4d197.jpg "2021-08-05_09-52-01 - 03b8e5b8821a16937c3dc389c3c4d197 - Klicke auf das Bild, um es zu vergrößern")](https://administrator.de/images/c/2021/08/05/03b8e5b8821a16937c3dc389c3c4d197.jpg)

Hier zeigt sich ein großer Vorteil gegenüber GRE und IPsec. Das WireGuard wird als normales Ethernet Interface behandelt und kann deshalb auch genauso konfiguriert werden. Floating rules sind hierbei dann nicht nötig.  

## Firewall

Auf dem DMZ Interface muss nun folgende Regel mit der Tunnelgegenstelle als Gateway angelegt werden.  
Außerdem noch Regeln zum Blockieren von Traffic zu weiteren Interfaces bei euch zuhause.

[![2021-08-05_10-23-58](https://administrator.de/images/c/2021/08/05/3bd629c9fcd7c590f06c56a7324aa562.jpg "2021-08-05_10-23-58 - 3bd629c9fcd7c590f06c56a7324aa562 - Klicke auf das Bild, um es zu vergrößern")](https://administrator.de/images/c/2021/08/05/3bd629c9fcd7c590f06c56a7324aa562.jpg)

## NAT

Hier konfiguriert pfsense von Haus aus falsche Einträge. Daher muss das Outbound NAT auf 'Manual' gestellt werden und ein manueller Eintrag erfolgen.  
Die falsch erstellten Einträge müssen entfernt werden, damit sich nichts doppelt.

[![86746c391f429dec7ec23dd05d9e4085.](https://administrator.de/images/c/2021/08/05/67f8f0795448597e09c4dfebd0618028.jpg "86746c391f429dec7ec23dd05d9e4085. - 67f8f0795448597e09c4dfebd0618028 - Klicke auf das Bild, um es zu vergrößern")](https://administrator.de/images/c/2021/08/05/67f8f0795448597e09c4dfebd0618028.jpg)

Außerdem muss natürlich noch das DNAT zum jeweiligen Server eingerichtet werden. Hier als Beispiel mit einem 1:1 NAT. Damit wären sämtliche Ports der öffentlichen IP am Server erreichbar

[![379d1aaf65c3d1a121ecc550b6922ab9.](https://administrator.de/images/c/2021/08/05/cc76a9667641ece3bbc23486379af381.jpg "379d1aaf65c3d1a121ecc550b6922ab9. - cc76a9667641ece3bbc23486379af381 - Klicke auf das Bild, um es zu vergrößern")](https://administrator.de/images/c/2021/08/05/cc76a9667641ece3bbc23486379af381.jpg)

  

# Test

## Traceroute Test

Eingehend

[![700af17c8db801664b35ba2d7c6847d2.](https://administrator.de/images/c/2021/08/05/4198b6106b3b0733160aabc5683a6ea6.jpg "700af17c8db801664b35ba2d7c6847d2. - 4198b6106b3b0733160aabc5683a6ea6 - Klicke auf das Bild, um es zu vergrößern")](https://administrator.de/images/c/2021/08/05/4198b6106b3b0733160aabc5683a6ea6.jpg)

(Hier der zusätzliche Sprung zwischen beiden Adressen auf VPS und pfsense schön zu sehen)

Ausgehend

[![2b7fc7e48476286dc57f23ef88f7e213.](https://administrator.de/images/c/2021/08/05/ec636b6d1abab0a6cbf4d85491b74659.jpg "2b7fc7e48476286dc57f23ef88f7e213. - ec636b6d1abab0a6cbf4d85491b74659 - Klicke auf das Bild, um es zu vergrößern")](https://administrator.de/images/c/2021/08/05/ec636b6d1abab0a6cbf4d85491b74659.jpg)

## Performance Test

Die Geschwindigkeit ist im Vergleich zu sonstigen Lösungen über ein VPN wirklich überragend.  
Auch der Sophos Tunnel erreichte nur knapp die Hälfte der Geschwindigkeit (350Mbit).

![00055334950a4247ce8b26bf5924056d.](https://administrator.de/images/c/2021/08/05/748c6be4a0bd63151ed64859ea4a3a12.jpg "00055334950a4247ce8b26bf5924056d. - 748c6be4a0bd63151ed64859ea4a3a12")

Die übliche Geschwindigkeit des FTTH Anschlusses ohne Tunnel liegt etwa bei 920 Down/540 Up.  
Komplett durchgefallen sind bei mir fertige VPN Lösungen wie von Portunity. Hier waren an guten Tagen 150-200Mbit/s drin.

# Probleme mit dynamischer WAN IP

Leider muss bei GRE auf beiden Seiten eine feste Gegenstelle angegeben werden. Das wird problematisch, sobald sich die WAN IP zuhause durch einen Router-Neustart oder eine Zwangstrennung ändert.

Bei WireGuard ist das nicht notwendig, weil es seine Pakete via UDP verschickt bzw. seinen Peer nicht zwangsläufig kennen muss.  
Deshalb reicht eine Seite mit fester Adresse (in dem Fall der VPS). Ein Peer kann daher dynamisch bleiben.  
Theoretisch könnte man sogar DynDNS Adressen einsetzten, was bei GRE ebenfalls nicht möglich ist.

# Hardware

Aufgrund der Nachfrage hier noch eine kleine Info zur verwendeten Hardware:  

## myLoc VPS

[https://store.servdiscount.com/de/configurate/5456](https://store.servdiscount.com/de/configurate/5456 "https://store.servdiscount.com/de/configurate/5456")  
2 vCores, 2 GB vRAM, 1000 Mbit Uplink  
Ubuntu Server 20.04 LTS

# Heim Router (Selbstbau)

pfsense 2.5.2  
Intel Core i7 4770, 32GB RAM  
Mellanox ConnectX-3 10 Gigabit Adapter  
4 Port Intel Gigabit Adapter

Konfigurierte Netzwerke:  
WAN: PPPoE Verbindung über VLAN 7. Verbunden mit Huawei MA5671A GPON SFP Modem.  
Tarif: "Magenta Giga" 1000 Down/ 500 Up

LAN: Heimnetz  
GUEST: Freifunk mit einem VPN Uplink (VLAN)  
DMZ: Alle Server für öffentliche feste Adressen (zugewiesen per 1:1 NAT)

Auf dem Router laufen sämtliche interne Dienste wie DHCP, DNS, pfblockerNG (Adblocker etc.), Suricata als IPS bzw. DPI und noch ein OpenVPN Server zur Einwahl von unterwegs.

**Gigabit über PPPoE**  
Bzgl. der Hardware-Anforderungen ist dieses Thema zumindest nicht unwichtig. Bei der Deutschen Telekom kommt auch im FTTH Netz für Privatkunden (realisiert über passive Splitter im Haus, siehe [GPON](https://www.elektronik-kompendium.de/sites/kom/1403181.htm "GPON")) leider immer noch PPPoE bei der Einwahl zum Einsatz. Daher läuft sämtlicher Traffic auf der WAN Schnittstelle über nur einen CPU Core. Normalerweise haben Netzwerkkarten heutzutage mehrere sogenannte '[Queues](https://en.wikipedia.org/wiki/Network_interface_controller#Performance_and_advanced_functionality "Queues")', die dann auch Multithreading ermöglichen. Das ist über PPPoE zumindest in pfsense aktuell nicht möglich. Außerdem gibt es einen Bug im FreeBSD Treiber einiger Intel Netzwerkkarten, weshalb einige nicht die volle Performance erreichen.  
Eigentlich wäre für den Betrieb als Server eine gute Multicore-Performance wichtig, in diesem Fall ist aber auch eine gute Single-Core Performance nicht unerheblich. Für einen dedizierten pfsense Router würde ich also eher eine Desktop CPU mit hohem Takt und wenig Kernen bevorzugen.  

  

# Zusammenfassung

Die monatlichen Gesamtkosten liegen bei 5€ + 1€ für jede öffentliche IP bzw. +8€ für ein /29 Subnetz.

**Weitere Vorteile**  
In Zeiten von Internetanschlüssen ohne eigene IPv4 Adresse (z.B. Vodafone Kabel mit CG-NAT) ist so ein Tunnel ebenfalls sehr interessant. Hierzu kann der Tunnel über die IPv6 Verbindung erfolgen, da diese Adressen bei den meisten Providern wie üblich nutzbar und nicht mit anderen geteilt sind.  
Auch um schlechtes oder überlastetes Peering der Provider zu umgehen, kann dieser Tunnel genutzt werden. Das ist sehr häufig im Netz der Deutschen Telekom der Fall (Stichwort: Paid Traffic und kein DE-CIX Peering)  

**Viel Spaß beim Nachbauen!**