# Appliances

Es stehen zur Zeit eine Firewall- und eine Server-Appliance zum Download zur Verfügung:

## Firewall
- OPNsense 17.7
- 10GB HD
- 1. Netzwerkkarte: WAN
- 2. Netzwerkkarte: LAN
- 3. Netzwerkkarte: OPT1
- Root-Passwort: Muster!
- SSH-Zugriff mit Passwort & Key ist aktiviert
- WAN: DHCP
- LAN: 10.0.0.254/16
- OPT1: unkonfiguriert
- Download: [lmn7-opnsense-20170816.ova](https://schmitt.linuxmuster.org/ova/lmn7-opnsense-20170816.ova), MD5: 7faa7696fa5920cde15a193fd128a362

Nach dem Import muss ggf. die Zuordnung der Netzwerkkarten angepasst werden:
- Netzwerkkarte 1: NAT oder Netzwerkbrücke auf externes Interface
- Netzwerkkarte 2: Hostonly oder Netzwerkbrücke auf internes Interface
- Netzwerkkarte 3: Optional für WLAN/Gästenetz, Hostonly oder Netzwerkbrücke auf internes Interface

## Server
- Ubuntu Server 16.04.3, deutsch, ohne Tottasten
- Platte: 200G, root: 196G, swap: 4G
- User: linuxmuster, Passwort: Muster!
- Sicherheitsaktualisierungen automatisch
- SSH-Server installiert
- bash-completion aktiviert
- lxd & dnsmasq-base deinstalliert
- Ein Netzwerk-Interface: IP 10.0.0.1/16, GW/DNS 10.0.0.254
- language-pack-de & -en installiert
- root-Passwort gesetzt: Muster!
- ssh-Rootlogin aktiviert
- lmn7-Repo eingerichtet
- linuxmuster-base7 installiert
- Download: [lmn7-server-20170816.ova](https://schmitt.linuxmuster.org/ova/lmn7-server-20170816.ova), MD5: 41fa83040b36674d61414c91c7199fa6

Nach dem Import muss ggf. die Zuordnung der Netzwerkkarte angepasst werden:  
- Hostonly oder Netzwerkbrücke auf internes Interface

# Ersteinrichtung der OPNsense Firewall
- Vgl. https://docs.opnsense.org/manual/install.html#initial-configuration
- Nach dem ersten Start als _root_ einloggen mit Passwort _Muster!_.
- Das OPNsense Konsolenmenü erscheint:
![](opnsense-menue.png)
- Die Netzwerk-Interfaces müssen neu zugeordnet werden (Menüpunkt 1). Unter KVM heißen die Netzerkinterfaces _vtnet0_, _vtnet1_ usw., sonst _em0_, _em1_ usw.:
  - em0/vtnet0 -> WAN
  - em1/vtnet1 -> LAN
  - em2/vtnet2 -> OPT1
- Die vorgegebene Netzwerkonfiguration kann über Menüpunkt 2 geändert werden. Im Beispiel wird das LAN-Interface auf 10.16.1.254/12 geändert.
![](opnsense-lan-interface.png)
  Der DHCP-Dienst auf dem LAN-Interface sollte auf jeden Fall ausgeschaltet bleiben.
- Schließlich noch unter Menüpunkt 3 das Root-Passwort ändern.
- Firewall neu starten.

# Ersteinrichtung des Servers
- Nach dem ersten Start als _root_ einloggen mit Passwort _Muster!_.
- Root-Passwort kann mit Befehl `passwd` geändert werden.
- Falls die vorgegebene Netzwerkkonfiguration nicht passt, muss diese zunächst neu eingerichtet werden. Das wird mit dem Befehl  
  `# linuxmuster-setup.py -n`  
  erledigt. Dabei muss die Netzwerk-Adresse des Servers in der Form _IP/Netzmaske_ oder _IP/Bitmaske_ eingegeben werden:  
  `10.16.1.1/255.240.0.0` bzw. `10.16.1.1/12`
- Die beiden nächsten Eingaben betreffen Gateway und DNS-Server. Falls die Firewall im vorigen Schritt eingerichtet wurde, kann hier deren IP-Adresse eingegeben werden.
- Danach den Server neu starten und anschließend aktualisieren:  
  `# apt update && apt -y dist-upgrade`

# linuxmuster.net-Setup
Als Voraussetzung für das Setup muss die Firewall wie oben beschrieben eingerichtet sein und Netzwerkverbindung zum Server haben.

- Das Setup wird über den Befehl `linuxmuster-setup.py` gestartet:  
      root@server:~# linuxmuster-setup.py -h  
      Usage: linuxmuster-setup.py [options]
      [options] may be:
      -c <file>, --config=<file> : path to ini file with setup values
      -n,        --netonly       : network only setup (not with -u)
      -u,        --unattended    : unattended mode, do not ask questions
      -s,        --skip-fw       : skip firewall setup per ssh
      -h,        --help          : print this help
- Die config-Option ermöglicht eine Ini-Datei mit Setupwerten anzugeben. Beispiel:  
      [setup]
      servername = server
      domainname = linuxmuster.lan
      basedn =
      serverip = 10.0.0.1
      network = 10.0.0.0
      opsiip = 10.0.0.2
      firewallip = 10.0.0.254
      gatewayip = 10.0.0.254
      netmask = 255.255.0.0
      broadcast = 10.0.255.255
      dhcprange = 10.0.0.100 10.0.0.200
      smtprelay =
      iface = ens33
      adminpw = Muster!
      firewallpw = Muster!
      sambadomain = LINUXMUSTER
      schoolname = Linuxmusterschule
- Zusammen mit der unattended-Option kann damit ein automatisches Setup gestartet werden.
- `linuxmuster-setup.py` ohne Option aufgerufen, fragt zunächst alle benötigten Parameter ab und richtet dann das System inklusive Firewall ein.
- Nach dem das Setup durchgelaufen ist, muss der Server neu gestartet werden.
- Nach dem Setup finden sich die Setupwerte unter _/var/lib/linuxmuster/setup.ini_.

# Firewall - Proxy
- Nach dem Setup gestattet die Firewall nur dem Server ungehinderten Zugriff auf das Internet.
- Clients können nur über den OPNsense-Webproxy ins Internet. Dieser muss im Clientbetriebssystem an der entsprechenden Stelle eingetragen werden:
  - Proxyadresse _firewall:3128_
  - für alle Protokolle (http, https, ftp)
  - Lokales Netz, _server_, _firewall_ ausnehmen
- Die Client-Browser müssen so konfiguriert sein, dass sie die Firewalleinstellungen des Systems verwenden.
- Danach müssen sich die Nutzer für den Internetzugriff authentifizieren.
- Zugriff von außen ist gesperrt. Portweiterleitungsregeln für _ssh_, _https_, _ldaps_, _smtp_ sind angelegt aber nicht aktiviert.
- Zugriff auf das OPNsense-Webgui geschieht über die Adresse _https://firewall_.
Das selbstsignierte Serverzertifikat muss akzeptiert werden.
- AD-Gruppen zur Beschränkung des Internet-Zugangs können im Webgui unter _System | Zugang | Server | linuxmuster | Erweiterte Abfrage_ eingetragen werden.

# Serverzertifikate
Das Setup erzeugt eine CA und mit deren Root-Zertifikat selbstsignierte Serverzertifikate für Server und Firewall. Das Root-Zertifikat ist unter _/etc/linuxmuster/ssl/cacert.crt_ abgelegt und kann auf den Clients importiert werden.  
Der CA-Root-Key liegt unter _/etc/linuxmuster/ssl/cakey.pem_ und ist mit einem Passwort gesichert, das unter _/etc/linuxmuster/.secret/cakey_ abgelegt ist.

# Testuser anlegen
Das Skript  
`/usr/share/linuxmuster/examples/create-testusers.py`  
legt die üblichen Verdächtigen an. Passwort ist für alle User _LinuxMuster!_.

# Domänenbeitritt
Der Domänenbeitritt kann mit dem User _global-admin_ und dem beim Setup angegebenen Administrator-Passwort durchgeführt werden. Alternativ kann der Benutzer _Administrator_ verwendet werden, dessen Passwort unter _/etc/linuxmuster/.secret/administrator_ gespeichert ist.

# Workstationsimport
- wird jetzt so aufgerufen:  
  `# linuxmuster-import-devices.py`
- Die Workstationsdatei für die Default-School liegt unter _/etc/linuxmuster/sophomorix/default-school/devices.csv_.

# LDAP-Bind
LDAP/AD können mit der Benutzer-DN  
`CN=global-binduser,OU=Management,OU=GLOBAL,DC=linuxmuster,DC=lan`
abgefragt werden. Das Passwort ist unter _/etc/linuxmuster/.secret/global-binduser_ abgelegt.

# ToDo
- Schulkonsole
- Maildienst
- Opsiserver
- Anbindung Linux-Client
- ...
