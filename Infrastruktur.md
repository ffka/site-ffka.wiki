## Nodes
Jeder Node im Freifunk Karlsruhe wird mit der [Gluon](https://github.com/freifunk-gluon/) Firmware betrieben.  
Auf der offiziellen [Webseite](http://freifunk-karlsruhe.de) werden fertige Images angeboten: [Firmware Stable](http://www.freifunk-karlsruhe.de/firmware/stable/factory/)

Für Geräte von Buffalo sind eigene Images zum installieren per TFTP notwendig. Diese kann man [hier beziehen](https://dev.system.im/Freifunk/images.freifunk-karlsruhe.de/).

## Supernodes
Stand `2015-03-28` nutzen wir zwei sogenannte Supernodes im Netzwerk.

|albufer0||
|--------|------------------:|
| Domain | albufer0.ffka.net |
| IP Adressen | `10.214.0.3`, `78.46.150.244`, `2a01:4f8:d13:54c8::2` |
| Aufgaben | Supernode, freifunk-karlsruhe.de |
| Ansprechpartner | strehi, psy, ... |

|albufer1||
|--------|------------------:|
| Domain | albufer1.ffka.net |
| IP Adressen | `10.214.0.4`, `144.76.47.106`, `2a01:4f8:191:140a::10` |
| Aufgaben | Supernode |
| Ansprechpartner | ..., ..., ...|


|albufer2||
|--------|------------------:|
| Domain | albufer2.ffka.net |
| IP Adressen | `<tba>`, `78.47.79.227`, `2a01:4f8:d16:85c3::2` |
| Aufgaben | Supernode |
| Ansprechpartner | herrbett, ..., ...|


|albufer3||
|--------|------------------:|
| Domain | albufer3.ffka.net |
| IP Adressen | `<tba>`, `78.47.144.219`, `2a01:4f8:d15:308a::2` |
| Aufgaben | Supernode |
| Ansprechpartner | Twi, ..., ...|


|albufer4||
|--------|------------------:|
| Domain | albufer4.ffka.net |
| IP Adressen | `<tba>`, `5.9.128.123`, `2a01:4f8:161:608f:5:9:128:123` |
| Aufgaben | Supernode |
| Ansprechpartner | coacx, ..., ...|


## Backbones 
Backbones, die Systeme welche zwischen unseren Albufern und dem Internet stehen werden vom [Freifunk Rheinland e.V.](http://freifunk-rheinland.net) betrieben. Karlsruhe ist eine Domäne innerhalb des Freifunk Rheinland.  
Wir nutzen dadurch das [AS201701](http://bgp.he.net/AS201701) um vom Freifunk in das Internet zu gelangen.

Die Liste der von uns verwendeten Anbindungen wird hier noch mit Ansprechpartnern aktualisiert.  
Hierzu müssen die Informationen jedoch Seitens des Freifunk Rheinlands [zur Verfügung gestellt werden](https://wiki.freifunk-rheinland.net/Netzwerk/Backbone_Adressierung).

## Webserver

|ffka-web||
|--------|------------------:|
| Domain | ffka.net, freifunk-karlsruhe.de |
| IP Adressen | `<tba>`, `5.9.128.125`, `2a01:4f8:161:608f:5:9:128:125`, `2a01:4f8:161:608f:4672:6569:6675:6e6b` |
| Aufgaben | Supernode |
| Ansprechpartner | coacx, ..., ...|


# Kommunikation
Wir müssen reden.

## Mailserver
|Domain|Server|Ansprechpartner|
|------|------|---------------|
|freifunk-karlsruhe.de|mx.planb.de|strehi|
|ffka.net||||

Die E-Mail Server sollen in Zukunft von Ik4ru5 betreut werden. Die Änderung der DNS wird an strehi weitergeleitet. Dann soll es auch einen MX für ffka.net selbst geben.

## Mailingliste
|Adresse|Info|Ansprechpartner|
|-------|----|---------------|
|freifunk-ka@entropia.de|[freifunk-ka](https://lists.bl0rg.net/cgi-bin/mailman/listinfo/freifunk-ka)|another|

Die Mailingliste wird für wichtige Ankündigungen und auch als eine erste Anlaufstelle für interessierte Freifunker genutzt.

## IRC
* Channel #ffka im Hackint IRC
* [Direktlink](irc://irc.hackint.org/ffka)