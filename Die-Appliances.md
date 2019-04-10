Es stehen Firewall-, Server-, Opsi- und Docker-Appliances zum Download zur Verfügung. Opsi- und  Docker-Appliances sind optional. Die Docker-Appliance dient zur Einrichtung eines Mailservers während des Setups.

Wer wissen will, wie die hier zum Download angebotenen Appliances vorbereitet wurden, kann [hier](https://github.com/linuxmuster/linuxmuster-prepare/blob/master/README.md) nachschauen.

## Firewall
Release 20190319
- OPNsense 18.7.10
- mit Plugin web-proxy-sso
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
- Zweite Konsole aktiviert (seriell)
- Download: [lmn7-opnsense-20190319.ova](https://download.linuxmuster.net/ova/v7/201903/lmn7-opnsense-20190319.ova), 385M, SHA: b2e40419adc7490fd6a18ddf4f4b1c79b5b24139

Nach dem Import muss ggf. die Zuordnung der Netzwerkkarten angepasst werden:
- Netzwerkkarte 1: Hostonly oder Netzwerkbrücke auf internes Interface
- Netzwerkkarte 2: NAT oder Netzwerkbrücke auf externes Interface
- Netzwerkkarte 3: Optional für WLAN/Gästenetz, Hostonly oder Netzwerkbrücke auf internes Interface

## Server
Release 20190320
- Ubuntu Server 18.04.2, deutsch, ohne Tottasten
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
- serielle Schnittstelle auf /dev/ttyS0 aktiviert
- Netzwerk-Interface-Name auf eth0 gepinnt
- Download: [lmn7-server-20190320.ova](https://download.linuxmuster.net/ova/v7/201903/lmn7-server-20190320.ova), 1.7G, SHA: 43a97aca8e6090a0dd4c84278e2a110919b532a0

## Opsi
Release 20190320
- Ubuntu Server 18.04.2 LTS, deutsch, ohne Tottasten
- opsi 4.1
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
- serielle Schnittstelle auf /dev/ttyS0 aktiviert
- Netzwerk-Interface-Name auf eth0 gepinnt
- Download: [lmn7-opsi-20190320.ova](https://download.linuxmuster.net/ova/v7/201903/lmn7-opsi-20190320.ova), 1.7G, SHA: 502986ad41c6569fa5c58b9f8d2ab2e8be40f7ad

## Dockerhost
Release 20190320
- Ubuntu Server 18.04.2, deutsch, ohne Tottasten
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
- serielle Schnittstelle auf /dev/ttyS0 aktiviert
- Netzwerk-Interface-Name auf eth0 gepinnt
- Download: [lmn7-docker-20190320.ova](https://download.linuxmuster.net/ova/v7/201903/lmn7-docker-20190320.ova), 1.2G, SHA: f6952034bc4fe5a3809c435ffb1fa3fb44b47abb
