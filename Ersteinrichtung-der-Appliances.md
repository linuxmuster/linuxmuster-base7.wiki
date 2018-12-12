## Hinweis
Nach dem Import muss ggf. die Zuordnung der Netzwerkkarte angepasst werden:  
- Hostonly oder Netzwerkbrücke auf internes Interface

## OPNsense Firewall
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

## Server/Opsi/Docker
- Nach dem ersten Start als _root_ einloggen mit Passwort _Muster!_.
- Zunächst muss kontrolliert werden, ob das Netzwerkinterface richtig erkannt wurde.  
  `# ip -4 -br -a addr show | grep -v ^lo`  
  gibt einen Überblick über alle gefundenen Interfaces. Hat das Interface keine IP-Adresse, muss die Netzwerkkonfigurationsdatei angepasst werden:
  - Server & Docker:
    - Interface-Name in  `/etc/netplan/01-netcfg.yaml` anpassen (z. Bsp. _ens33_)  
      ```
      network:  
        ethernets:  
          ens33:  
            ...
      ```
    - Änderungen übernehmen:  
      `# netplan apply`
  - Opsi:
    - Interface-Name in  `/etc/network/interfaces` anpassen (z. Bsp. _ens33_)  
      ```
      auto ens33  
      iface ens33 inet static  
        ...
      ```
    - Änderungen übernehmen:  
      `# ifup ens33`
- Danach muss die Appliance mit dem Skript _linuxmuster-prepare_ für das Setup vorbereitet werden. Netzwerkadressen und Domänenname werden damit gesetzt:
  - Eine eigene IP-/Netzwerkonfiguration übergibt man mit dem Parameter `-n`:  
    `linuxmuster-prepare -s -u -n 192.168.0.1/16` oder  
    `linuxmuster-prepare -s -u -n 192.168.0.1/255.255.0.0`  
  - Einen eigenen Domänennamen übergibt man mit `-d`:  
    `linuxmuster-prepare -s -u -d schule.lan`  
  - Eine abweichende Firewall-IP setzt man mit `-f`:  
    `linuxmuster-prepare -s -u -f 192.168.0.10`  
  - Das alles geht natürlich in einem Aufwasch:  
    `linuxmuster-prepare -s -u -d schule.lan -n 192.168.0.1/16 -f 192.168.0.10`  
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
  - Nach der Vorbereitung mit _linuxmuster-prepare_ muss die Appliance neu gestartet werden.
- Im letzten Vorbereitungsschritt muss die Appliance noch aktualisiert werden:  
  `# apt update && apt -y dist-upgrade`
