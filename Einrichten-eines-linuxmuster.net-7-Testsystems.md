# Appliances

Es stehen zur Zeit eine Firewall-, eine Server und eine Docker-Appliance zum Download zur Verfügung. Der Dockerhost ist optional und dient zur Einrichtung eines Mailservers beim Setup.

## Firewall
- OPNsense 17.7
- 10GB HD
- Netzwerkkarte 1: LAN, 10.0.0.254/16
- Netzwerkkarte 2: WAN, DHCP
- Netzwerkkarte 3: OPT1, unkonfiguriert
- Root-Passwort: Muster!
- SSH-Zugriff mit Passwort & Key ist aktiviert
- Download: [lmn7-opnsense-20171123.ova](http://fleischsalat.linuxmuster.org/ova/lmn7-opnsense-20171123.ova), 600M, MD5: e31ce8aebe66704c682ccfce492b6d4a

Nach dem Import muss ggf. die Zuordnung der Netzwerkkarten angepasst werden:
- Netzwerkkarte 1: Hostonly oder Netzwerkbrücke auf internes Interface
- Netzwerkkarte 2: NAT oder Netzwerkbrücke auf externes Interface
- Netzwerkkarte 3: Optional für WLAN/Gästenetz, Hostonly oder Netzwerkbrücke auf internes Interface

## Server
- Ubuntu Server 17.10, deutsch, ohne Tottasten
- Platte: 200G, 1 Partition, Swapfile 2G
- User: linuxmuster, Passwort: Muster!
- SSH-Server installiert
- bash-completion aktiviert
- Netzwerk: IP 10.0.0.1/16, GW/DNS 10.0.0.254
- Hostname: server.linuxmuster.lan
- language-pack-de & -en installiert
- Zeit: UTC, Zone Europe/Berlin
- root-Passwort gesetzt: Muster!
- ssh-Rootlogin aktiviert
- lmn7-Repo eingerichtet
- linuxmuster-base7 7.0.0-28 vorinstalliert
- Download: [lmn7-server-20171130.ova](http://fleischsalat.linuxmuster.org/ova/lmn7-server-20171130.ova), 2.2G, MD5: 72bd246b05b2f30d07034a9927fa48e9

## Dockerhost
- Ubuntu Server 17.10, deutsch, ohne Tottasten
- Platte: 200G, 1 Partition, Swapfile 2G
- User: linuxmuster, Passwort: Muster!
- SSH-Server installiert
- bash-completion aktiviert
- Netzwerk: IP 10.0.0.3/16, GW/DNS 10.0.0.254
- Hostname: docker.linuxmuster.lan
- language-pack-de & -en installiert
- Zeit: UTC, Zone Europe/Berlin
- root-Passwort gesetzt: Muster!
- ssh-Rootlogin aktiviert
- lmn7-Repo eingerichtet
- docker & docker-compose installiert
- Download: [lmn7-docker-20171130.ova](http://fleischsalat.linuxmuster.org/ova/lmn7-docker-20171130.ova), 1.6G, MD5: c1326760a62af339aa36627e18ede21d

Nach dem Import muss ggf. die Zuordnung der Netzwerkkarte angepasst werden:  
- Hostonly oder Netzwerkbrücke auf internes Interface

# Ersteinrichtung der OPNsense Firewall
- Vgl. https://docs.opnsense.org/manual/install.html#initial-configuration
- Nach dem ersten Start als _root_ einloggen mit Passwort _Muster!_.
- Das OPNsense Konsolenmenü erscheint:
![](opnsense-menue.png)
- Die Netzwerk-Interfaces müssen neu zugeordnet werden (Menüpunkt 1). Unter KVM/VirtualBox heißen die Netzerkinterfaces _vtnet0_, _vtnet1_ usw., sonst _em0_, _em1_ usw.:
  - em0/vtnet0 -> LAN
  - em1/vtnet1 -> WAN
  - em2/vtnet2 -> OPT1
- Die vorgegebene Netzwerkonfiguration kann über Menüpunkt 2 geändert werden. Im Beispiel wird das LAN-Interface auf 10.16.1.254/12 geändert.
![](opnsense-lan-interface.png)
  Der DHCP-Dienst auf dem LAN-Interface sollte auf jeden Fall ausgeschaltet bleiben.
- Schließlich noch unter Menüpunkt 3 das Root-Passwort ändern.
- Firewall neu starten.

# Ersteinrichtung von Server/Docker
- Nach dem ersten Start als _root_ einloggen mit Passwort _Muster!_.
- Danach kann mit dem Skript `linuxmuster-prepare.py` die Appliance personalisiert werden (Netzwerkeinstellungen, root-Passwort, SSH-Keys).
- Das Skript wird mit dem Parameter _-p_ aufgerufen, um das Appliance-Profil (_server_, _opsi_ oder _docker_) vorzugeben, also zum Beispiel `linuxmuster-prepare -p server`.
- Danach fragt das Skript alle relevanten Daten ab:  
![](linuxmuster-prepare.png)  
ENTER ohne Eingabe übernimmt die in eckigen Klammern stehenden Defaultwerte.
- Ist das Skript durchgelaufen, muss die Appliance neu gestartet werden.
- Anschließend sollte die Appliance aktualisiert werden:  
  `# apt update && apt -y dist-upgrade`

# linuxmuster.net-Setup
Als Voraussetzung für das Setup muss die Firewall wie oben beschrieben eingerichtet sein und alle Appliances über das interne Netz verbunden sein und Internetverbindung haben.

- Das Setup wird über den Befehl `linuxmuster-setup.py` gestartet:  
      `root@server:~# linuxmuster-setup.py -h`  
      `Usage: linuxmuster-setup.py [options]`  
      `[options] may be:`  
      `-c <file>, --config=<file> : path to ini file with setup values`  
      `-u,        --unattended    : unattended mode, do not ask questions`  
      `-s,        --skip-fw       : skip firewall setup per ssh`  
      `-h,        --help          : print this help`  
- Die config-Option ermöglicht eine Ini-Datei mit Setupwerten anzugeben. Beispiel:  
      `[setup]`  
      `servername = server`  
      `domainname = linuxmuster.lan`  
      `serverip = 10.0.0.1`  
      `network = 10.0.0.0`  
      `opsiip = 10.0.0.2`  
      `dockerip = 10.0.0.3`  
      `mailip = 10.0.0.3`  
      `firewallip = 10.0.0.254`  
      `netmask = 255.255.0.0`  
      `broadcast = 10.0.255.255`  
      `dhcprange = 10.0.0.100 10.0.0.200`  
      `smtprelay =`  
      `smtpuser =`  
      `smtppw =`  
      `iface = ens33`  
      `adminpw = Muster!`  
      `firewallpw = Muster!`  
      `opsipw = Muster!`  
      `dockerpw = Muster!`  
      `sambadomain = LINUXMUSTER`  
      `schoolname = Linuxmusterschule`  

- Zusammen mit der unattended-Option kann damit ein automatisches Setup gestartet werden.
- `linuxmuster-setup.py` ohne Option aufgerufen, fragt zunächst alle benötigten Parameter ab und richtet dann das System inklusive Firewall ein.
- Um den Dockerhost zu konfigurieren, gibt man einfach an der entsprechende Stelle im Setup die zuvor vergebene IP-Adresse der Docker-Appliance ein:  
![](dockerhost-setup.png)
- Der Docker-Mailserver wird eingerichtet, wenn man beim Setup die Appliance auswählt, auf der er gehostet werden soll:  
![](mailserver-setup.png)  
Es ist also auch möglich den Mailserver auf der Server-Appliance einzurichten.
- Nach dem das Setup durchgelaufen ist, muss der Server neu gestartet werden.
- Die Setupwerte werden unter _/var/lib/linuxmuster/setup.ini_ gesichert.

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

# Known Issues
- Eine vom Standard (10.0.0.0/16) abweichende Netzwerkkonfiguration führt im Moment noch zu einem fehlerhaften Setup.
- Opsi-Appliance kann noch nicht eingerichtet werden.

# ToDo
- externer Domainname
- Setup:
  - Standardrange: 10.0.255.1 - 254
  - Standardrange: kein Setupeintrag, keine freie Range
  - Gatewayabfrage sinnlos
  - Abfrage smtp authentifizierung /Username/Passwort
- Maildienst
  - Anmeldung ohne Domänenname (frayka statt frayka@linuxmuster.lan)
  - userfilter für Mailbenutzung (memberof=mail/internet)
  - spätere Änderung der Maildomäne über Tool (postconf -e oder main.cf)
- LINBO:
  - VirtualBox Icon f. Gui.
- Opsiserver
  - Appliance bereitstellen
  - rechnergruppen aus devices.csv, räume, linbogruppen
  - wiederherstellen der Softwarekonfiguration nach Sync
- Anbindung Linux-Client
- ...
