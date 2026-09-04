# FAQ - Häufig gestellte Fragen

* [Hilfe! Nach der Installation fährt meine CCU nicht mehr hoch!](#hilfe-nach-der-installation-fährt-meine-ccu-nicht-mehr-hoch)
* [Wo ist der Reiter "Pakete" geblieben? Wo sind Dashboard und HomeKit?](#wo-ist-der-reiter-pakete-geblieben-wo-sind-dashboard-und-homekit)
* [Ein Node lässt sich nicht installieren (gyp ERR!)](#ein-node-lässt-sich-nicht-installieren-gyp-err)
* [RedMatic Update funktioniert nicht!](#redmatic-update-funktioniert-nicht)
* [HmIP - Tastendruck erzeugt keine Events](#hmip---tastendruck-erzeugt-keine-events)
* [Bei anhaltendem Tastendruck werden keine PRESS_CONT Events empfangen](#bei-anhaltendem-tastendruck-werden-keine-press_cont-events-empfangen)
* [Beim Auswählen der Schnittstelle ist CUxD (oder BidCos-Wired) nicht auswählbar](#beim-auswählen-der-schnittstelle-ist-cuxd-oder-bidcos-wired-nicht-auswählbar)
* [Bis Änderungen von Systemvariablen in RedMatic ankommen vergeht sehr viel Zeit. Wie kann man das beschleunigen?](#bis-Änderungen-von-systemvariablen-in-redmatic-ankommen-vergeht-sehr-viel-zeit-wie-kann-man-das-beschleunigen)
* [Ich möchte meine Flows unabhängig vom CCU-Backup sichern. Welche Dateien sind relevant?](#ich-möchte-meine-flows-unabhängig-vom-ccu-backup-sichern-welche-dateien-sind-relevant)
* [Besser CCU3/OpenCCU und RedMatic oder piVCCU/Debmatic und Node-RED (im Container) ...?](#besser-ccu3openccu-und-redmatic-oder-pivccudebmatic-und-node-red-im-container-)
* [Wo liegt nun der Unterschied zu ioBroker, HASS, OpenHAB, ...?﻿](#wo-liegt-nun-der-unterschied-zu-iobroker-hass-openhab-)
* [Wie kann ich mich erkenntlich zeigen?](#wie-kann-ich-mich-erkenntlich-zeigen)


## Hilfe! Nach der Installation fährt meine CCU nicht mehr hoch!

Bitte erst Sorgen machen und Maßnahmen einleiten falls der Neustart nach der Installation länger als 15 Minuten her ist.

RedMatic ist für ein Homematic Addon relativ groß und besteht aus sehr vielen Dateien. Die CCU3 entpackt das Archiv und installiert das Addon während des Neustarts, das ist je nach CPU und SD-Karten-Performance zeitintensiv. Hier ist Geduld erforderlich. Nach dem Neustart wartet RedMatic zusätzlich 30 Sekunden bevor Node-RED gestartet wird.

## Wo ist der Reiter "Pakete" geblieben? Wo sind Dashboard und HomeKit?

Ab RedMatic 9 gibt es den RedMatic-Paketmanager nicht mehr, und außer den CCU Nodes ist nichts mehr vorinstalliert. Dashboard, HomeKit und alle anderen Nodes werden über den Paletten-Manager von Node-RED installiert, siehe [Zusätzliche Nodes installieren](Node-Installation). Bei einem Update von 7.x/8.x bleiben bereits installierte Nodes erhalten und können im Paletten-Manager verwaltet werden. Details: [Migration auf RedMatic 9](RedMatic-9-Migration).

## Ein Node lässt sich nicht installieren (gyp ERR!)

Der Node benötigt Binärmodule, die auf der CCU nicht compiliert werden können. Das ist eine bekannte Einschränkung, siehe [Nodes mit Binärmodulen](Node-Installation#nodes-mit-binärmodulen).


## RedMatic Update funktioniert nicht

* Geduld: Update/Installation kann einige Minuten dauern.
* Prüfen, ob die richtige Datei für die genutzte Hardware bzw. OpenCCU Variante installiert wurde ([Installation](Installation)).
* Prüfen, ob die Firmware-Voraussetzung erfüllt ist (CCU3 ab 3.61.5 oder aktuelles OpenCCU).

Wenn das Update trotzdem nicht funktioniert ist die Ursache hierfür oft zu wenig verfügbares RAM. Es kann zum Erfolg führen Node-RED vor dem Update zu stoppen. Oft ist das Problem auch dass RedMatic _und_ Mediola oder andere speicherintensive Addons (HVL, HAP-HomeMatic, CCU-Historian, ...) genutzt werden - davon ist auf Systemen mit 1 GB RAM abzuraten. Diese Node.js und Java basierten Addons haben einen relativ hohen Speicherbedarf.

Weitere Hinweise: [Probleme bei Update/Installation](Probleme-Update-Installation).

Sollte es nach dem Update zu Problemen mit dem RedMatic UI kommen (z.B.: Node-RED Prozess zeigt "stopped" an obwohl er läuft) kann es helfen den Browser-Cache zu leeren.







## HmIP - Tastendruck erzeugt keine Events

Dem HmIP-Schnittstellenprozess muss mitgeteilt werden, dass sich jemand für diese Events "interessiert" (er legt dann "hinter den Kulissen" eine Verknüpfung von der Taste zum sogenannten "Central Device" an die notwendig ist um die Events von Tasten zu erhalten). Dies kann über eine der folgenden beiden Möglichkeiten bewerkstelligt werden:

1. Für jeden Kanal ein "Dummy" CCU-Programm anlegen. Einfach ein Programm das auf Tastendruck reagiert (egal ob PRESS_SHORT oder PRESS_LONG) und nichts tut.
2. Den Homematic-Manager installieren, im Reiter Geräte das Gerät über das + in der Spalte links "aufklappen" und dann auf die Kanäle rechtsklicken und "reportValueUsage" anklicken.


## Bei anhaltendem Tastendruck werden keine PRESS_CONT Events empfangen

Bei BidCos-RF Aktoren muss die gesicherte Übertragung deaktiviert werden damit PRESS_CONT Events genutzt werden können.


## Beim Auswählen der Schnittstelle ist CUxD (oder BidCos-Wired) nicht auswählbar

CUxD und BidCos-Wired müssen manuell im CCU Connection Node aktiviert werden. Siehe
https://github.com/rdmtc/RedMatic/wiki/CCU-Nodes#ccu-connection-node
Nach dem Setzen der Checkbox ist ein Deploy notwendig bevor diese Schnittstellen ausgewählt werden können.


## Bis Änderungen von Systemvariablen in RedMatic "ankommen" vergeht sehr viel Zeit. Wie kann man das beschleunigen?

Per Default Settings werden CCU-Variablen alle 30 Sekunden von der Rega abgeholt. Dieser Intervall lässt sich zwar verkürzen, hiermit wird aber die Belastung der "Rega" erhöht. Mit dem "poll" Node (unter CCU) kann man eleganter eine quasi-sofortige Abfrage erzwingen und die Latenz beim Empfang von Änderungen an Systemvariablen beschleunigen, man baut einen "Pseudo-Push" Mechanismus. Kurze Latenzen könnten z.B. gewünscht sein, wenn man eine Alarmanlage mit CCU-Variablen steuern will.

#### Umsetzung:

* "poll" Node anlegen, CCU auswählen und eventuell den Node benennen
* Mittels eines "value" oder "rpc event" nodes einen virtuellen Taster der CCU abfragen (z.B. den BidCoS-RF:1 HM-RCV-50 
BidCoS-RF:1) und mit dem "poll" Node verbinden.
* Ein Programm in der CCU-Anlegen, das bei Änderung einer der relevanten Variablen den virtuellen Taster auslöst.


## Ich möchte meine Flows unabhängig vom CCU-Backup sichern. Welche Dateien sind relevant?

Für eine Sicherung der Flows sind folgende Ordner/Dateien relevant:

* `/usr/local/addons/redmatic/var/flows.json`
* `/usr/local/addons/redmatic/var/flows_cred.json`
* `/usr/local/addons/redmatic/etc/credentials.key`
* `/usr/local/addons/redmatic/etc/settings.json`
* Falls Node-RED "Projects" aktiviert ist: `/usr/local/addons/redmatic/var/projects`
* Falls RedMatic-HomeKit genutzt wird: `/usr/local/addons/redmatic/var/homekit`
* Falls node-red-contrib-zigbee genutzt wurde: `/usr/local/addons/redmatic/var/zigbee`
* Über den Paletten-Manager installierte Nodes stehen in `/usr/local/addons/redmatic/var/package.json` und werden nach einer Neuinstallation über den Paletten-Manager wieder installiert

## Besser CCU3/OpenCCU und RedMatic oder piVCCU/Debmatic und Node-RED (im Container) ...?

Eine Diskussion dazu ist im Homematic-Forum zu finden: https://homematic-forum.de/forum/viewtopic.php?f=77&t=49409


## Wo liegt nun der Unterschied zu ioBroker, HASS, OpenHAB, ...?﻿

Node-RED beschäftigt sich primär mit dem Empfang, der Weiterleitung, dem Senden und der Manipulation von Nachrichten 
innerhalb Node-RED oder über bestimmte Nodes auch mit unzähligen externen Services und Systemen. Ein Aspekt den 
"ausgewachsene" Smart Home Systeme wie ioBroker abdecken bleibt bei Node-RED gänzlich unbeachtet: die komfortable 
Verwaltung von Metadaten die alle Geräte unter einem Dach und gemeinsamen Schema beschreiben. 

Das Fehlen dieses Aspektes führt dazu dass in Node-RED viele Flows ganz spezifisch für die Zielsysteme angepasst sind 
und völlig andere Nachrichtenstrukturen nutzen. _Beispiel_: ein Node der LED Lampen vom Hersteller "A" ansteuert 
benötigt z.B. im Payload eine JSON Struktur die die Farbe/Helligkeit/Sättigung nach dem HSL Modell enthält. Ein anderer 
Node der Lampen vom Hersteller "B" steuert braucht aber im Payload einfach nur einen numerischen Wert zwischen 0 und 1 
für die Helligkeit und die Strings "red", "blue", ... am Eingang eines weiteren Nodes.

Smart Home Software wie ioBroker setzen zur Vermeidung der oben genannten Eigenschaft zusätzlich darauf alle Geräte 
möglichst generisch mittels eines eigenen Schemas zu beschreiben und somit den User davon entlasten sich mit den 
speziellen Eigenheiten eines Gerätes oder einer API auseinanderzusetzen. Außerdem entsteht damit auch der Vorteil dem 
User komfortable Funktionen zu bieten bei denen Geräte unterschiedlicher Hersteller alle "gleichberechtigt" und vor 
allem auf die gleiche Weise ausgewählt, verbunden, angezeigt oder gesteuert werden können. Auch die automatische 
Erzeugung von User Interfaces fußt darauf dass eine Datenbank aller Geräte mittels eines einheitlichen Schemas 
beschrieben werden können.

Node-RED hat auf der Gegenseite jedoch den Vorteil wesentlich "leichtgewichtiger" als ioBroker zu sein, alles läuft in 
einem Prozess und durch den vielfach geringeren RAM-Bedarf ist die Möglichkeit RedMatic bzw. Node-RED auf einer 
"normalen" CCU3 zu betreiben gegeben. Somit ist RedMatic unter der Prämisse "ich möchte es als alternative zu einer 
Software wie z.B. ioBroker einsetzen" ganz besonders für diejenigen Interessant die neben der CCU keinen weiteren 
Server/Raspberry 24 Stunden laufen lassen wollen - es aber in Kauf nehmen können/wollen, dass sie sich mehr mit den 
speziellen Eigenschaften aller angebundenen System auseinandersetzen müssen.

Eine weitere Abgrenzung ergibt sich bei RedMatic auch durch ein paar andere Anwendungsfälle die gar nicht mit einer 
"ausgewachsenen" Smart Home Software konkurrieren. RedMatic kann z.B. eine sehr sinnvolle Ergänzung in einem MQTT 
basierten Smart Home dienen und ermöglicht es die Geräte der CCU sehr einfach an MQTT anzubinden. Dabei wäre es 
vorstellbar dass außer dem Homematic-MQTT Node eigentlich nichts in Node-RED gemacht wird, RedMatic also zu einem 
schlichten Homematic-MQTT-Adapter "degradiert" wurde. 

Für Apple User können sich die interessanten Features von RedMatic sich durchaus nur auf HomeKit beschränken, der Nutzer
hat dann auch hier möglicherweise außer einem einzigen Homematic-HomeKit Node gar nichts in RedMatic konfiguriert, 
RedMatic ist hierbei dann eher mit dem Homebridge Projekt in Konkurrenz als z.B. mit ioBroker.

Viele User ersetzen mit RedMatic ihre Homematic-Scripte und -Programme, haben aber dennoch noch weitere Software laufen
oder betreiben Mischformen in dem die Automatisierung auf mehreren Ebenen implementiert ist. 

Auch denkbar ist es RedMatic in Kombination mit Software wie HASS oder ioBroker zu betreiben und nur ganz bestimmte 
Anwendungsfälle wie z.B. das timing-kritische Dimmen mit langem Tastendruck über Schnittstellen-Grenzen hinweg mit 
RedMatic realisieren.


## Wie kann ich mich erkenntlich zeigen?

Das ist lieb gemeint - aber ich möchte aus mehreren Gründen keine Spenden annehmen:    

Da wird aus einem Hobby ganz schnell eine genehmigungspflichtige Nebentätigkeit, es erhöht den Druck die Erwartungen der Spender an Support und Updates zu erfüllen und außerdem wird es sehr schwierig sobald sich mehr Leute am Projekt beteiligen eine faire Verteilung der Spenden zu bewerkstelligen. Bei diesem speziellen Projekt kommt dann auch noch dazu dass es in großen Teilen "nur eine Verpackung" bereits vorhandener Open Source Software anderer Autoren ist.    

Lieber wäre mir es wenn sich die User durch Mitarbeit erkenntlich zu zeigen - und sei es "nur" die Verbesserung von Rechtschreibfehlern im Wiki. Auch freue ich mich wenn das Projekt auf Github mit einem "Star" ausgezeichnet wird.
;-)



