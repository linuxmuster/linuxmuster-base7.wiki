## linuxmuster.net-Setup
Als Voraussetzung für das Setup muss die Firewall wie oben beschrieben eingerichtet sein und alle Appliances über das interne Netz verbunden sein und Internetverbindung haben.

- Das Setup wird über den Befehl `linuxmuster-setup` gestartet. Es können sämtliche Setup-Werte als Kommandozeilenparameter übergeben werden:  
      `root@server:~# linuxmuster-setup -h`  
      `Usage: linuxmuster-setup [options]`  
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
      ` -v <state>,      --state=<state>           : Set school state.`  
      ` -c <file>,       --config=<file>           : path to ini file with setup values`  
      ` -u,              --unattended              : unattended mode, do not ask questions`  
      ` -s,              --skip-fw                 : skip firewall setup per ssh`  
      ` -h,              --help                    : print this help`  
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
- `linuxmuster-setup` ohne Parameter aufgerufen, fragt zunächst alle benötigten Werte ab und richtet dann das System inklusive Firewall ein.
- Um die Opsi- bzw. Docker-Appliance zu konfigurieren, gibt man einfach an der entsprechende Stelle im Setup die zuvor mit _linuxmuster-prepare_ vergebenen IP-Adressen der Appliances ein:  
![](dockerhost-setup.png)
- Der Docker-Mailserver wird eingerichtet, wenn man beim Setup die IP der Appliance auswählt, auf der er gehostet werden soll:  
![](mailserver-setup.png)  
Es ist also auch möglich den Mailserver auf der Server-Appliance einzurichten.
- Nach dem das Setup durchgelaufen ist, muss der Server neu gestartet werden.
- Die Setupwerte werden unter _/var/lib/linuxmuster/setup.ini_ gesichert.
- **Wichtig**: Das Administrator-Passwort, das beim Setup eingegeben werden muss, wird auf allen Appliances als Rootpasswort und außerdem für den Benutzer _global-admin_  gesetzt.

## Firewall

### Zustand nach dem Setup
- Der Zugriff auf das OPNsense-Webgui geschieht z. Bsp. über die Adresse _https://firewall.linuxmuster.lan_ (Domäne ggf. anpassen).
- Das selbstsignierte Serverzertifikat muss akzeptiert werden.
- Zugriff von außen ist gesperrt. Portweiterleitungsregeln unter _Firewall NAT_ für _ssh_, _https_, _ldaps_, _smtp_ sind angelegt aber nicht aktiviert.
![OPNsense NAT](./firewall-nat.png)
- Ebenso eine nicht aktive Regel _Allow entire LAN_ unter _Firewall | Regeln | LAN_, die aus dem _LAN_ uneingeschränkten Internetzugriff erlaubt.
![OPNsense Regeln LAN](./firewall-regeln-lan.png)
- Darüberhinaus ist unter _Firewall | Aliase_ ein _NoProxy_-Alias angelegt, die die ersten zehn IP-Adressen des LAN-Netzwerks und diejenigen der Server enthält. Für die Adressen dieses Aliases ist eine aktive Regel angelegt, die unbeschränkten Zugriff auf das Internet erlaubt. Eine IP-Adresse aus diesem Pool kann z.B. für einen Admin-PC verwendet werden, um die erste Einrichtung nach dem Setup durchführen zu können.
![OPNsense Edit Alias](./firewall-edit-alias.png)

### Proxy-Authentifizierung
- Clients können nur über den OPNsense-Webproxy ins Internet. Dieser muss im Clientbetriebssystem an der entsprechenden Stelle eingetragen werden:
  - Proxyadresse (muss mit FQDN eingetragen werden), z. Bsp. _firewall.linuxmuster.lan:3128_.
  - Für alle Protokolle (http, https, ftp).
  - Lokales Netz, _localhost_ und Internetdomäne (z. Bsp. _*.linuxmuster.net_) ausnehmen.
- Die Client-Browser müssen so konfiguriert sein, dass sie die Firewalleinstellungen des Systems verwenden.
- Danach müssen sich die Nutzer für den Internetzugriff authentifizieren, falls man nicht wie unten beschrieben SSO aktiviert.
- Zusätzliche AD-Gruppen zur Beschränkung des Internet-Zugangs können im Webgui unter _System | Zugang | Server | linuxmuster | Erweiterte Abfrage_ eingetragen werden. Per Default sind alle User in der Gruppe _internet_, die zum Surfen berechtigt.
- Clients, die ohne Proxy-Authentifizierung Internetzugriff haben sollen, trägt man einfach mit ihrer IP-Adresse zusätzlich in das _NoProxy_-Alias ein (s.o.).

### Single Sign-On aktivieren
_Bemerkung: Dieser Schritt entfällt bei Installationen, die ab linuxmuster-base7 Version 7.0.54 (Update-Stand 12.03.2020) gemacht wurden. Der beschriebene Logintest kann selbstverständlich zur Überprüfung der Funktion weiter durchgeführt werden._  
Ab OPNsense 18.1 ist Single Sign-On (SSO) in der Firewall-Appliance vorkonfiguriert. Um es zu aktivieren so vorgehen:
- Im ersten Schritt muss im OPNsense-Webinterface unter _Dienste | Unbound DNS | Überbrückung_ der DNS-Dienst aktualisiert werden. Dazu einfach rechts oben die Aktualisierungsschaltfläche betätigen.
![OPNsense Proxy Reload DNS](./web-proxy-reload-dns.png)
- Danach unter _System | Zugang | Prüfer_ die Authentifizierung testen. Als Authentifizierungsserver _linuxmuster_ auswählen falls noch nicht ausgewählt.
![OPNsense Authentifizierungsprüfer](./web-proxy-auth-test.png)
  Geben Sie einfach einen gültigen Benutzernamen mit Passwort ein und betätigen Sie _Test_.
- Ist der Test erfolgreich kann für den Web-Proxy SSO eingerichtet werden.
- Dazu zunächst unter _Dienste | Web-Proxy | Verwaltung_ sicherstellen, dass der Proxy-Dienst läuft:
![OPNsense Proxy-Verwaltung](./web-proxy-verwaltung.png)
- Anschließend unter _Dienste | Web-Proxy | Single Sign-On_ rechts oben den Reiter _Kerberos Authentication_ auswählen.
- Weiter unten auf der Seite im Bereich _Key Table Creation_ im Feld _AD admin login_ den User _global-admin_ eintragen. Darunter das Admin-Passwort eingeben, das beim Setup vergeben wurde.
- Die Schaltfläche _Create Key Table_ bindet den Web-Proxy an das Samba-AD an.
![OPNsense Proxy-SSO](./web-proxy-sso.png)
- Ob SSO funktioniert kann man danach mit gültigen Accountdaten über die Schaltfläche _Test Kerberos login_ prüfen.
- Nach erfolgreichem Test können die Benutzer nach erfolgter Domänenanmeldung am Client ohne weitere Authentifizierung surfen.

### FreeRADIUS einrichten

Auf Systemen, die mit _linuxmuster-base7_  >= 7.0.41 (23.07.2019) aufgesetzt wurden, ist der Radius-Dienst für das Standardnetz bereits automatisch eingerichtet. In dem Fall ist nur zu berücksichtigen, dass für weitere Subnetze gegebenenfalls entsprechende Clients definiert werden müssen (s.u. _Clients definieren_).  

Auf vor diesem Datum aufgesetzten Systemen muss der Radius-Dienst von Hand eingerichtet werden. Wie das geht, ist im Folgenden dokumentiert.

#### Erweiterung installieren

- Die Erweiterung _os-freeradius_ findet man im Web-UI unter _System | Firmware | Erweiterungen_. Die Installation startet man über die _+_-Schaltfläche rechts in der entsprechenden Zeile.  
![OPNsense Erweiterung os-freeradius](./opnsense-system-firmware-erweiterungen.png)
- Danach lädt man die Seite neu und findet unter _Dienste_ einen neuen Menüpunkt _FreeRADIUS_.
- Unter _Dienste: FreeRADIUS: Allgemein_ ist bei _Aktivieren_ und _Aktiviere LDAP_ ein Haken zu setzen. Anschließend sollte man nicht vergessen die Änderungen zu speichern.  
![OPNsense FreeRADIUS Allgemein](./opnsense-dienste-freeradius-allgemein.png)

#### Clients definieren

- Für jeden Netzbereich, aus dem auf den Dienst zugegriffen werden soll, muss ein sogenannter Client angelegt werden.
- Die zuständige Konfigurationsseite findet man unter _Dienste: FreeRADIUS: Clients_. Über die _+_-Schaltfläche legt man einen neuen Eintrag an.  
![OPNsense FreeRADIUS Clients](./opnsense-dienste-freeradius-clients.png)
- _Name_ und _Geheimnis_ sind frei wählbar. Der Netzbereich muss in [CIDR](https://de.wikipedia.org/wiki/Classless_Inter-Domain_Routing)-Notation eingetragen werden.  
![OPNsense FreeRADIUS Client bearbeiten](./opnsense-dienste-freeradius-client-bearbeiten.png)
- Hier legt man für jedes zu nutzende Subnetz einen Client-Eintrag an.
- Das Betätigen der Schaltfläche _Anwenden_ schließt diesen Konfigurationsschritt ab.

#### EAP konfigurieren

Unter dem Menüpunkt _Dienste: FreeRADIUS: EAP_ wird das [_Extensible Authentication Protocol_](https://de.wikipedia.org/wiki/Extensible_Authentication_Protocol) konfiguriert. Wie sieht man auf dem folgenden Screenshot:  
![OPNsense FreeRADIUS EAP](./opnsense-dienste-freeradius-eap.png)

#### LDAP einrichten

Im letzten Schritt der Radius-Konfiguration muss die Authentifizierung gegen das AD des linuxmuster.net-Servers eingerichtet werden. Zuständig hierfür ist der Menüpunkt _Dienste: FreeRADIUS: LDAP_. Dazu muss man die _Basis DN (BaseDN)_ wissen, die man auf dem Server in der Datei _/var/lib/linuxmuster/setup.ini_ nachschauen kann. Das Passwort des Bind-Users holt man aus _/etc/linuxmuster/.secret/global-binduser_. Ist das System mit der Standarddomäne _linuxmuster.lan_ aufgesetzt, lauten die entsprechenden Einträge wie folgt:  
  ```
  Protokolltyp    LDAPS
  Server          server.linuxmuster.lan
  Bindungsnutzer  CN=global-binduser,OU=Management,OU=GLOBAL,DC=linuxmuster,DC=lan
  Bind Passwort   ****************
  Basis DN        OU=SCHOOLS,DC=linuxmuster,DC=lan
  Benutzerfilter  (&(objectClass=person)(sAMAccountName=%{%{Stripped-User-Name}:-%{User-Name}})(memberOf=CN=wifi*))
  Gruppenfilter   (objectClass=group)
  ```  
  Im _Benutzerfilter_ wird sichergestellt, dass der Benutzer Mitglied der Gruppe _wifi_ ist.  
  ![OPNsense FreeRADIUS LDAP](./opnsense-dienste-freeradius-ldap.png)

#### Firewallregel anlegen

Abschließend muss noch eine Firewall-Regel angelegt werden, die Zugriffe auf den Radius-Port 1812 der Firewall aus dem LAN heraus erlaubt. Das erledigt man unter dem Menüpunkt _Firewall: Regeln: LAN_.
  - Dazu klont man einfach die Regel 2 _Allow Web-Proxy-Access_.  
  ![OPNsense Firewall Regeln LAN klonen](./opnsense-firewall-regeln-lan-klonen.png)
  - In der neuen Regel passt man folgende Werte an:
  ```
  Protokoll            UDP
  Zielportbereich von  1812
  Zielportbereich an   1812
  Beschreibung         Allow FreeRADIUS Authentication
  ```
  ![OPNsense Firewall Regeln LAN Radius](./opnsense-firewall-regeln-lan-radius.png)  

Damit ist die Radius-Konfiguration komplett.

#### Testen der Konfiguration

Zum Testen kann man auf dem Server das Paket _freeradius-utils_ installieren. Ob die Authentifizierung gegen den Radius-Dienst der Firewall funktioniert, testet man mit dem Tool _radclient_ (User-Passwort und Radius-Geheimnis sind anzupassen):  
  ```
  echo "User-Name=zell,User-Password=Muster!" | radclient -x -P udp -s 10.0.0.254:1812 auth "$(cat /etc/linuxmuster/.secret/radiussecret)"  
  ```
  Die erfolgreiche Rückmeldung sieht dann so aus:  
  ```
  Sent Access-Request Id 229 from 0.0.0.0:57233 to 10.0.0.254:1812 length 44
	  User-Name = "zell"
	  User-Password = "Muster!"
	  Cleartext-Password = "Muster!"
  Received Access-Accept Id 229 from 10.0.0.254:1812 to 0.0.0.0:0 length 20
  Packet summary:
	  Accepted      : 1
	  Rejected      : 0
	  Lost          : 0
	  Passed filter : 1
	  Failed filter : 0
  ```  
  Nimmt man jetzt den Benutzer aus der Gruppe _wifi_ raus  
  ```
  sophomorix-managementgroup --nowifi zell
  ```
  und testet dann die Radius-Authentifizierung, sieht man, dass sie fehlschlägt:    
  ```
  echo "User-Name=zell,User-Password=Muster!" | radclient -x -P udp -s 10.0.0.254:1812 auth "Muster!"
  Sent Access-Request Id 10 from 0.0.0.0:34707 to 10.0.0.254:1812 length 44
	  User-Name = "zell"
	  User-Password = "Muster!"
	  Cleartext-Password = "Muster!"
  Received Access-Reject Id 10 from 10.0.0.254:1812 to 0.0.0.0:0 length 20
  (0) -: Expected Access-Accept got Access-Reject
  Packet summary:
	  Accepted      : 0
	  Rejected      : 1
	  Lost          : 0
	  Passed filter : 0
	  Failed filter : 1
  ```

## Serverzertifikate
Das Setup erzeugt eine CA und mit deren Root-Zertifikat selbstsignierte Serverzertifikate für Server und Firewall. Das Root-Zertifikat ist unter _/etc/linuxmuster/ssl/cacert.crt_ abgelegt und kann auf den Clients importiert werden.  
Der CA-Root-Key liegt unter _/etc/linuxmuster/ssl/cakey.pem_ und ist mit einem Passwort gesichert, das unter _/etc/linuxmuster/.secret/cakey_ abgelegt ist.

## Testuser anlegen
Das Skript  
`/usr/share/linuxmuster/examples/create-testusers.py`  
legt die üblichen Verdächtigen an. Passwort ist für alle Testuser das beim Setup gesetzte Adminpasswort.

## Domänenbeitritt
Der Domänenbeitritt kann mit dem User _global-admin_ und dem beim Setup angegebenen Administrator-Passwort durchgeführt werden. Alternativ kann der Benutzer _Administrator_ verwendet werden, dessen Passwort unter _/etc/linuxmuster/.secret/administrator_ gespeichert ist.

## Geräteimport
- wird jetzt so aufgerufen:  
  `# linuxmuster-import-devices`
- Die Workstationsdatei für die Default-School liegt unter _/etc/linuxmuster/sophomorix/default-school/devices.csv_.
- Ein Eintrag für einen Rechner muss z. Bsp so aussehen:  
  `r100;r100-pc01;win10-efi;00:50:56:3E:A5:7C;10.0.100.1;;;;computer;;2`
  Feld 9 enthält die Rolle des Geräts, Feld 10 ist reserviert/ungenutzt. Näheres siehe Manpage von _devices.csv_.

## LDAP-Bind
LDAP/AD können mit der Benutzer-DN  
`CN=global-binduser,OU=Management,OU=GLOBAL,DC=linuxmuster,DC=lan`
abgefragt werden. Das Passwort ist unter _/etc/linuxmuster/.secret/global-binduser_ abgelegt.
