# Appliances

Es stehen Firewall-, Server-, Opsi- und Docker-Appliances zum Download zur Verfügung. Opsi- und  Docker-Appliances sind optional. Die Docker-Appliance dient zur Einrichtung eines Mailservers während des Setups.

Wer wissen will, wie die hier zum Download angebotenen Appliances vorbereitet wurden, kann [hier](https://github.com/linuxmuster/linuxmuster-prepare/blob/master/README.md) nachschauen.

## Firewall
Release 20180406
- OPNsense 17.7.12
- Lizenz: OPNsense BSD 2-Clause "Simplified" or "FreeBSD" license
- Website: https://opnsense.org
- 10GB HD
- 1GB RAM
- 1 Prozessor
- Netzwerkkarte 1: LAN, 10.0.0.254/16, Host-only
- Netzwerkkarte 2: WAN, DHCP, NAT
- Netzwerkkarte 3: OPT1, unkonfiguriert
- Root-Passwort: Muster!
- SSH-Zugriff mit Passwort & Key ist aktiviert
- Download: [lmn7-opnsense-20180406.ova](http://fleischsalat.linuxmuster.org/ova/lmn7-opnsense-20180406.ova), 706M, MD5: a0327b1aab126f7e2add9796c665067a

Nach dem Import muss ggf. die Zuordnung der Netzwerkkarten angepasst werden:
- Netzwerkkarte 1: Hostonly oder Netzwerkbrücke auf internes Interface
- Netzwerkkarte 2: NAT oder Netzwerkbrücke auf externes Interface
- Netzwerkkarte 3: Optional für WLAN/Gästenetz, Hostonly oder Netzwerkbrücke auf internes Interface

## Server
Release 20180427
- Ubuntu Server 18.04, deutsch, ohne Tottasten
- Lizenz: FOSS, siehe https://www.ubuntu.com/legal/terms-and-policies/intellectual-property-policy
- Website: https://www.ubuntu.com/server
- 4GB RAM
- 2 Prozessoren
- HD1: 25G, 1 Partition, Swapfile 2G
- HD2: 100G, LVM

LV Name | LV Pfad | Mountpoint | Größe  
--------|---------|------------|------  
var | /dev/vg_srv/var | /var | 10G  
linbo | /dev/vg_srv/linbo | /srv/linbo | 40G  
global | /dev/vg_srv/global | /srv/samba/global | 10G  
default-school | /dev/vg_srv/default-school | /srv/samba/schools/default-school | 40G  

- User: linuxmuster, Passwort: Muster!
- SSH-Server installiert
- bash-completion aktiviert
- Netzwerk: Host-only, IP 10.0.0.1/16, GW/DNS 10.0.0.254
- Hostname: server.linuxmuster.lan
- language-pack-de & -en installiert
- Zeit: UTC, Zone Europe/Berlin
- root-Passwort gesetzt: Muster!
- ssh-Rootlogin aktiviert
- lmn7-Repo eingerichtet
- linuxmuster-base7 mit Abhängigkeiten vorinstalliert
- Download: [lmn7-server-20180427.ova](http://fleischsalat.linuxmuster.org/ova/lmn7-server-20180427.ova), 1,7G, MD5: 3a0231fcfa3a2298c501cc9f62f108c6

## Opsi
Release 20180406
- Ubuntu Server 16.04 LTS, deutsch, ohne Tottasten
- Lizenz Ubuntu: FOSS, siehe https://www.ubuntu.com/legal/terms-and-policies/intellectual-property-policy
- Website Ubuntu: https://www.ubuntu.com/server
- Lizenz opsi: AGPLv3, siehe https://uib.de/de/opsi/opsi-lizenz-und-copyright/
- Website opsi: https://uib.de
- 4GB RAM
- 2 Prozessoren
- Platte: 100G, 1 Partition, Swapfile 2G
- User: linuxmuster, Passwort: Muster!
- SSH-Server installiert
- bash-completion aktiviert
- Netzwerk: Host-only, IP 10.0.0.2/16, GW/DNS 10.0.0.254
- Hostname: opsi.linuxmuster.lan
- language-pack-de & -en installiert
- Zeit: UTC, Zone Europe/Berlin
- root-Passwort gesetzt: Muster!
- ssh-Rootlogin aktiviert
- lmn7-Repo eingerichtet
- linuxmuster-opsi mit Abhängigkeiten vorinstalliert
- Download: [lmn7-opsi-20180406.ova](http://fleischsalat.linuxmuster.org/ova/lmn7-opsi-20180406.ova), 1.9G, MD5: 1f7847fe6198d3baecf86f1f01ec1140

## Dockerhost
Release 20180427
- Ubuntu Server 18.04, deutsch, ohne Tottasten
- Lizenz: FOSS, siehe https://www.ubuntu.com/legal/terms-and-policies/intellectual-property-policy
- Website: https://www.ubuntu.com/server
- 4GB RAM
- 2 Prozessoren
- Platte: 100G, 1 Partition, Swapfile 2G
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
- nginx-proxy installiert
- Download: [lmn7-docker-20180427.ova](http://fleischsalat.linuxmuster.org/ova/lmn7-docker-20180427.ova), 927M, MD5: 426efa3ee0e48194b4af9d7522de05f1

Nach dem Import muss ggf. die Zuordnung der Netzwerkkarte angepasst werden:  
- Hostonly oder Netzwerkbrücke auf internes Interface

# Ersteinrichtung der OPNsense Firewall
- Vgl. https://docs.opnsense.org/manual/install.html#initial-configuration
- Nach dem ersten Start als _root_ einloggen mit Passwort _Muster!_.
- Das OPNsense Konsolenmenü erscheint:
![](opnsense-menue.png)
- Die Netzwerk-Interfaces müssen neu zugeordnet werden (Menüpunkt 1). Unter KVM heißen die Netzerkinterfaces _vtnet0_, _vtnet1_ usw., sonst _em0_, _em1_ usw.:
  - em0/vtnet0 -> LAN
  - em1/vtnet1 -> WAN
  - em2/vtnet2 -> OPT1
- Die vorgegebene Netzwerkonfiguration kann über Menüpunkt 2 geändert werden. Im Beispiel wird das LAN-Interface auf 10.16.1.254/12 geändert.
![](opnsense-lan-interface.png)
  Der DHCP-Dienst auf dem LAN-Interface sollte auf jeden Fall ausgeschaltet bleiben.
- Falls der Domänenname geändert werden soll, kann das Später über die [OPNsense-GUI](https://docs.opnsense.org/manual/gui.html#) erledigt werden.
- Abschließend muss die Firewall neu gestartet werden.

# Ersteinrichtung von Server-/Opsi-/Docker-Appliances
- Nach dem ersten Start als _root_ einloggen mit Passwort _Muster!_.
- Zunächst muss die Appliance mit dem Skript _linuxmuster-prepare.py_ für das Setup vorbereitet werden. Netzwerkadressen und Domänenname werden damit gesetzt:
  - Eine eigene IP-/Netzwerkonfiguration übergibt man mit dem Parameter `-n`:  
    `linuxmuster-prepare.py -s -u -n 192.168.0.1/16` oder  
    `linuxmuster-prepare.py -s -u -n 192.168.0.1/255.255.0.0`  
  - Einen eigenen Domänennamen übergibt man mit `-d`:  
    `linuxmuster-prepare.py -s -u -d schule.lan`  
  - Eine abweichende Firewall-IP setzt man mit `-f`:  
    `linuxmuster-prepare.py -s -u -f 192.168.0.10`  
  - Das alles geht natürlich in einem Aufwasch:  
    `linuxmuster-prepare.py -s -u -d schule.lan -n 192.168.0.1/16 -f 192.168.0.10`  
  - Minimaler Aufruf, wenn die Standard-Netzwerkeinstellungen (10.0.0.0/12) verwendet werden sollen:  
    `linuxmuster-prepare -e|--default`  
    Gesetzt wird damit:  
    - Server: IP _10.0.0.1_, Hostname _server_  
    - OPSI: IP _10.0.0.2_, Hostname _opsi_  
    - Docker: IP _10.0.0.3_, Hostname _docker_  
    - Firewall-IP: _10.0.0.254_, Hostname _firewall_  
    - Domänename: _linuxmuster.lan_  
  - Minimaler Aufruf, wenn die Netzwerkeinstellungen wie beim Babo-Release (10.16.0.0/12) verwendet werden sollen:  
    `linuxmuster-prepare -o|--do-it-like-babo`  
    Gesetzt wird damit:  
    - Server: IP _10.16.1.1_, Hostname _server_  
    - OPSI: IP _10.16.1.2_, Hostname _opsi_  
    - Docker: IP _10.16.1.3_, Hostname _docker_  
    - Firewall-IP: _10.16.1.254_, Hostname _firewall_  
    - Domänename: _linuxmuster.lan_  
  - Einen Überblick über alle Optionen erhält man mit dem Parameter `-h`.
  - Wichtig: Das Default-Rootpasswort _Muster!_ darf nicht geändert werden, da die Setuproutine dieses voraussetzt.
  - Nach der Vorbereitung mit _linuxmuster-prepare.py_ muss die Appliance neu gestartet werden.
- Im letzten Vorbereitungsschritt muss die Appliance noch aktualisiert werden:  
  `# apt update && apt -y dist-upgrade`

### Wichtige Zusatzinfo beim Einsatz der Appliance-Releases 20180406
Aufgrund von Änderungen im Paket _linuxmuster-prepare_ (ab Version 0.5.0) muss bei Verwendung der Appliances mit Release-Nr. 20180406 das Skript `linuxmuster-prepare.py` nach der Aktualisierung im letzten Vorbereitungsschritt noch einmal aufgerufen werden (s.o.). Bei späteren Appliance-Releases entfällt dieser zusätzliche Einrichtungsschritt.
Das aktualisierte Skript bietet außerdem neue Optionen:
- Nutzt man das schon eingerichtete Standardnetzwerk 10.0.0.0/16 kann man die Schalter `-e` bzw. `--default` anwenden. Setup- und Unattended-Modi werden dabei automatisch gesetzt. Die Eingabe verkürzt sich dann zum Beispiel auf:  
  `linuxmuster-prepare.py -e -p server`  
  Der Server wird dann mit IP-Adresse 10.0.0.1/16, Hostname _server_, Domänenname _linuxmuster.lan_ und Sambadomäne _LINUXMUSTER_ eingerichtet.
- Will man die Netzwerkeinstellungen der Vorgängerersion **Babo** (10.16.0.0/12) benutzen, verwendet man die Optionen `o` bzw. `--do-it-like-babo`. Hierbei werden Setup- und Unattended-Modi wieder automatisch gesetzt (Beispiel):  
  `linuxmuster-prepare.py --do-it-like-babo -p server -d schule.lan`  
  Der Server wird dann mit IP-Adresse 10.16.1.1/12, Hostname _server_, Domänenname _schule.lan_ und Sambadomäne _SCHULE_ eingerichtet.

# linuxmuster.net-Setup
Als Voraussetzung für das Setup muss die Firewall wie oben beschrieben eingerichtet sein und alle Appliances über das interne Netz verbunden sein und Internetverbindung haben.

- Das Setup wird über den Befehl `linuxmuster-setup.py` gestartet. Es können sämtliche Setup-Werte als Kommandozeilenparameter übergeben werden:  
      `root@server:~# linuxmuster-setup.py -h`  
      `Usage: linuxmuster-setup.py [options]`  
      `[options] may be:`  
      ` -n <hostname>,   --servername=<hostname>   : Set server hostname.`  
      ` -d <domainname>, --domainname=<domainname> : Set domainname.`  
      ` -r <dhcprange>,  --dhcprange=<dhcprange>   : Set dhcp range.`  
      ` -o <opsiip>,     --opsiip=<opsiip>         : Set opsi ip.`  
      ` -k <dockerip>,   --dockerip=<dockerip>     : Set docker ip.`  
      ` -m <mailip>,     --mailip=<mailip>         : Set mailserver ip.`  
      ` -a <adminpw>,    --adminpw=<adminpw>       : Set admin password.`  
      ` -y <smtprelay>,  --smtprelay=<smtprelay>   : Set smtp relay.`  
      ` -t <smtpuser>,   --smtpuser=<smtpuser>     : Set smtp user.`  
      ` -p <smtppw>,     --smtppw=<smtppw>         : Set smtp user password.`  
      ` -e <schoolname>, --schoolname=<schoolname> : Set school name.`  
      ` -l <location>,   --location=<location>     : Set school location.`  
       `-z <country>,    --country=<country>       : Set school country.`  
      ` -v <state>,      --country=<state>         : Set school state.`  
      ` -c <file>,        --config=<file>          : path to ini file with setup values`  
      ` -u,               --unattended             : unattended mode, do not ask questions`  
      ` -s,               --skip-fw                : skip firewall setup per ssh`  
      ` -h,               --help                   : print this help`  
- Außerdem ermöglicht der Parameter _--config_ eine Ini-Datei mit Setupwerten anzugeben. Beispiel:  
      `[setup]`  
      `servername = server`  
      `domainname = linuxmuster.lan`  
      `opsiip = 10.0.0.2`  
      `dockerip = 10.0.0.3`  
      `mailip = 10.0.0.3`  
      `dhcprange = 10.0.0.100 10.0.0.200`  
      `smtprelay = mbox.belwue.de`  
      `smtpuser = smtp@schule.de`  
      `smtppw = @pAssword!`  
      `adminpw = @pAssword!`  
      `schoolname = Linuxmuster`  
      `location = Schönau`  
      `country = DE`  
      `state = BW`  
      `skipfw = False`  

- Zusammen mit dem Parameter _--unattended_ kann mit beiden Optionen ein automatisches Setup gestartet werden.
- `linuxmuster-setup.py` ohne Parameter aufgerufen, fragt zunächst alle benötigten Werte ab und richtet dann das System inklusive Firewall ein.
- Um die Opsi- bzw. Docker-Appliance zu konfigurieren, gibt man einfach an der entsprechende Stelle im Setup die zuvor mit _linuxmuster-prepare_ vergebenen IP-Adressen der Appliances ein:  
![](dockerhost-setup.png)
- Der Docker-Mailserver wird eingerichtet, wenn man beim Setup die IP der Appliance auswählt, auf der er gehostet werden soll:  
![](mailserver-setup.png)  
Es ist also auch möglich den Mailserver auf der Server-Appliance einzurichten.
- Nach dem das Setup durchgelaufen ist, muss der Server neu gestartet werden.
- Die Setupwerte werden unter _/var/lib/linuxmuster/setup.ini_ gesichert.
- **Wichtig**: Das Administrator-Passwort, das beim Setup eingegeben werden muss, wird auf allen Appliances als Rootpasswort und außerdem für den Benutzer _global-admin_  gesetzt.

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
- Docker:
  - Reverse Proxy mit FQDN - Portweiterleitung, alle Container benötigen DNS-Namen.
- Setup:
  - modularisiert (Hauptsetup mit Firewall & Server, einzelne für opsi & docker)
  - quota aktivieren, quota-Paket installieren, usrquota, grpquota aus fstab raus.
- Skript, das weitere Appliances mit Ubuntu-Server nach dem Setup integriert.
- Zweite Platte für Opsi-Appliance.
- linuxmuster-prepare:
  - alle Appliances mit 2. Platte provisionieren.
- Domänenaufnahme der Appliances beim Setup
- Beispielnutzer-Skript:
  - Rückmeldecode sophomorix überprüfen
- linuxmuster-Skript um weitere Schulen anzulegen:
  - linuxmuster-schooladd --local --name='ABC' --size='100G'
- bash ini datei parser
- externer Domainname
- Setup:
  - Standardrange: 10.0.255.1 - 254
  - Standardrange: kein Setupeintrag, keine freie Range
  - Abfrage smtp authentifizierung /Username/Passwort muss noch getestet werden
- Maildienst
  - Anmeldung ohne Domänenname (frayka statt frayka@linuxmuster.lan)
  - userfilter für Mailbenutzung (memberof=mail/internet)
  - spätere Änderung der Maildomäne über Tool (postconf -e oder main.cf)
- Klartext-Passwort des Admins muss am Ende des Setups noch entfernt werden.
- LINBO:
  - VirtualBox Icon f. Gui.
- Moodle: Anpassung enroll-Plugin f. AD
- Anbindung Linux-Client
- ...
