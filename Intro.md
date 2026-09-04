_RedMatic_ verpackt [Node-RED](https://nodered.org/about/) als CCU Addon, ein Softwarepaket, das auf einer Homematic CCU3 oder [OpenCCU](https://github.com/jens-maus/OpenCCU) (ehemals RaspberryMatic) als Zusatzsoftware komfortabel über das WebUI installiert werden kann.

Die Grundlage bildet [Node-RED](https://nodered.org/about/) mit den [CCU Nodes für Node-RED](https://github.com/rdmtc/node-red-contrib-ccu). Hiermit ist es auf einfache und visuelle Weise möglich Regeln, Automationen, Scripte und Anbindungen von externen Services und Systemen für ein Homematic System zu realisieren - und das weitgehend auch ohne Programmierkenntnisse. Im [Wiki](https://github.com/rdmtc/RedMatic/wiki) gibt es weitere Informationen zu Node-RED und einige Anwendungsbeispiele (sogenannte _Flows_).

Die Einrichtung und der Betrieb von _RedMatic_ ist sehr benutzerfreundlich, es bedarf keiner Linux-Kenntnisse und es müssen keine Konfigurationsdateien bearbeitet werden.

## RedMatic als Brücke von der CCU zu MQTT, Home Assistant, Matter und HomeKit

_RedMatic_ ist ein guter Weg, eine Homematic CCU an andere Systeme anzubinden -
direkt auf der CCU, ohne zusätzlichen Server:

* **MQTT** - der [ccu-mqtt](https://github.com/rdmtc/node-red-contrib-ccu#mqtt) Node
  publiziert alle Datenpunkte mit frei konfigurierbarer Topic- und Payload-Struktur
  und nimmt Befehle entgegen ([Beispiel-Flow](https://github.com/rdmtc/RedMatic/wiki/Flow-MQTT)).
* **Home Assistant** - der [ccu-homeassistant](https://github.com/rdmtc/node-red-contrib-ccu#home-assistant)
  Node ergänzt ccu-mqtt um MQTT Auto-Discovery: ausgewählte Geräte erscheinen
  automatisch als Entitäten in Home Assistant. _(in Vorbereitung, node-red-contrib-ccu 4.2.0)_
* **Matter** - [RedMatic-Matter](https://github.com/rdmtc/RedMatic-Matter) stellt Homematic-Geräte
  als Matter-Bridge bereit, nutzbar u.a. mit Apple Home, Amazon Alexa und Google Home. 
* **HomeKit** - [RedMatic-HomeKit](https://github.com/rdmtc/RedMatic-HomeKit) stellt Homematic-Geräte
  als HomeKit-Zubehör bereit. (Mögliche Ergänzung zu Matter für Apple Nutzer um den fehlenden 
  Matter-Support für bestimmte Geräte wie z.B. Garagentore oder Bewässerungssysteme zu umschiffen)

Alle Anbindungen laufen über eine einzige `ccu-connection`, die auf der CCU ausgewählte
Geräte per Häkchen freigibt (opt-in). Matter und HomeKit werden über den Node-RED
Paletten-Manager installiert, MQTT und Home Assistant sind in den vorinstallierten CCU Nodes enthalten.

**Warum auf der CCU und nicht mit einem externen Bridge-Projekt?** Es gibt gute
Alternativen wie CCU-Jack, openccu-loom oder matterbridge-homematic. Die
Schnittstellen-Prozesse der CCU (rfd, hs485d, HmIPServer) reagieren jedoch empfindlich
auf viele gleichzeitige RPC-Event-Abonnenten und auf Netzwerkstörungen. RedMatic bündelt
alle Anbindungen in einem einzigen Abonnenten pro Schnittstelle, spricht mit rfd und
hs485d das effizientere BIN-RPC statt XML-RPC und hält den gesamten RPC-Verkehr auf
der Loopback-Schnittstelle der CCU - Netzwerkaussetzer erreichen die CCU-Prozesse so
gar nicht erst.

**Was auf der anderen Seite der MQTT-Brücke sitzen kann** - zwei Projekte des
RedMatic-Autors, die die Discovery-Daten von RedMatic direkt verstehen:

* [feezal](https://github.com/feezal/feezal) - Dashboards und Apps für MQTT visuell im
  Browser bauen (WYSIWYG-Editor, Web Components, PWA, Export als statische Seite oder
  Android/iOS-App). Erkennt die von RedMatic per Auto-Discovery gemeldeten Geräte und
  verdrahtet sie mit einem Klick - ein moderner Ersatz für die entfallene RedMatic-WebApp.
* [she](https://github.com/hobbyquaker/she) - Smart Home Engine: Automationen als
  einfache JavaScript-Scripte mit MQTT, integriertem Matter-Controller, Scheduler und
  Web-IDE mit KI-Assistent. Für alle, die Logik lieber in Code als in Flows schreiben
  oder eine zentrale Engine abseits der üblichen Verdächtigen (z.B. Home Assistant oder 
  ioBroker) suchen 😉

## Automatisieren mit Node-RED

Eine große und aktive Community rund um Node-RED hat zudem eine
[Bibliothek von tausenden zusätzlichen Nodes](https://flows.nodered.org/?type=node&num_pages=1) geschaffen die auf
einfache Weise [installiert werden können](https://github.com/rdmtc/RedMatic/wiki/Node-Installation) und es
ermöglichen spezielle Automatismen zu implementieren und diverse weitere Services und Systeme komfortabel anzubinden - wie z.B. KNX, Loxone, Somfy Tahoma, Velux KLF200, Home Connect Haushaltsgeräte, verschiedene Smart TVs und AV-Receiver, Sonos, Netatmo, Hue, Amazon Alexa, Google Home, diverse Datenbanken wie z.B. InfluxDB oder MySQL, Webservices zur Abfrage von beispielsweise Wetterdaten und vieles mehr.

_RedMatic_ kann damit - insbesondere auch für diejenigen die neben der CCU keinen weiteren Server betreiben möchten - eine Alternative zu einem "ausgewachsenen" Smart Home System wie z.B. Home Assistant oder ioBroker darstellen.
Auch eine Koexistenz mit vorhandener anderer Smart Home Software kann sinnvoll sein.
Nicht zuletzt kann _RedMatic_ auch als stabile und mit wesentlich mehr Möglichkeiten aufwartende Alternative oder Ergänzung zu den WebUI-Programmen und Scripten der CCU Logikschicht "Rega" dienen.


## Voraussetzungen

_RedMatic_ ist geeignet für die **CCU3** (und piVCCU3) mit Firmware ab 3.61.5 sowie für aktuelles **OpenCCU** auf den Architekturen armv7l (z.B. Raspberry Pi 2), aarch64 (z.B. Raspberry Pi 3/4/5) und x86_64 (z.B. _ova_, _intelnuc_, Container).

Auf der CCU1, CCU2 und auf armv6l-Systemen (Raspberry Pi 1/Zero) kann _RedMatic_ nicht verwendet werden.

Für **Matter** ([RedMatic-Matter](https://github.com/rdmtc/RedMatic-Matter)) muss IPv6 im LAN aktiv sein (eine Link-Local-Adresse genügt; RedMatic legt sie auf der CCU3 beim Start an, falls sie fehlt), und der Matter-Controller (Apple TV/HomePod, Echo, Nest Hub, Home Assistant) muss sich im selben Netzsegment wie die CCU befinden.


## Schnellstart

Unter [Releases](https://github.com/rdmtc/RedMatic/releases/latest) steht die Datei `redmatic-<version>.tar.gz`
zum Download zur Verfügung. Nach der Installation des Addons über das Homematic WebUI (Systemsteuerung ->
Zusatzsoftware) und dem darauf folgenden Reboot der CCU ist Node-RED unter `http://<ccu-addresse>/addons/red`
erreichbar. Bei der Installation ist Geduld erforderlich, es kann einige Minuten dauern.


## Support, Mitarbeit

Für Feedback jeglicher Art, Fragen, Vorschläge und Wünsche bitte das [Diskussionsforum](https://github.com/rdmtc/RedMatic/discussions) nutzen. Für Bug Reports bitte den [Issue Tracker](https://github.com/rdmtc/RedMatic/issues) nutzen.

Beteiligung in jeder Form ist willkommen und gewünscht, insbesondere sind alle Nutzer aufgefordert die [Liste erfolgreich getesteter Nodes](https://github.com/rdmtc/RedMatic/wiki/Erfolgreich-getestete-Nodes) zu ergänzen, Beispiel-Flows zu veröffentlichen und an der Verbesserung und Erweiterung der [Dokumentation](https://github.com/rdmtc/RedMatic/wiki) mitzuarbeiten.

Es werden keine Spenden angenommen, ich würde mich jedoch darüber freuen wenn der erfolgreiche Einsatz dieser Software mit einem Github Sternchen ⭐️ honoriert wird (Github Account ist schnell angelegt! ;-)
