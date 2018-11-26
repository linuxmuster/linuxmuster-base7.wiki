## Subnetze

Subnetze werden in _/etc/linuxmuster/subnets.csv_ definiert, wobei die Syntax gegenüber **linuxmuster.net 6.2** leicht abweicht. Die beiden letzten Felder, die die Zugriffe auf LAN und Internet regelten, fallen weg.

### Servernetz

- Nach dem Setup ist ein (Sub-)Netz definiert: das _Servernetz_. Es wird mit der Netzwerkadresse eingerichtet, die man mit _linuxmuster-prepare_ vor dem Setup angegeben hat.
- Belässt man beim Vorbereiten der Appliances die Netzwerkadresse auf der Standardvorgabe und übernimmt beim Setup den Vorschlag für die DHCP-Range, wird in _subnets.csv_ folgende Servernetz-Definition eingetragen:  
  `# network/bitmask ; router ip (default: firewall ip) ; 1. range ip ; last range ip`  
  `# server subnet definition`  
  `10.0.0.0/16;10.0.0.254;10.0.255.1;10.0.255.254`  
- Das 16er-Netz stellt genügend Netzwerkaddressen bereit (2^16-2=65534), um damit ein Schulnetz betreiben zu können.

### Subnetze definieren

### Subnetze importieren

### VLANs auf dem Switch einrichten
