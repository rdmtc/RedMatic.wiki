---
Title: HomeKit
Category: Erweiterungen
---

# RedMatic HomeKit

Bitte einen [Issue anlegen](https://github.com/hobbyquaker/RedMatic-HomeKit/issues) falls ein Gerät nicht unterstützt wird und gewünscht ist. Die bereits unterstützen Geräte sind hier ersichtlich: https://github.com/hobbyquaker/RedMatic-HomeKit/tree/master/homematic-devices

## Inhalt

* [Installation](#installation)
* [Einrichtung](#einrichtung)
* [Nutzungshinweise](#nutzungshinweise)
* [Homematic Fernbedienungen/Tasten in HomeKit nutzen](#tasten)
* [Systemvariablen](#systemvariablen)
* [CCU Programme starten](#programme)
* [Universelles Accessory, Einbinden von nicht-Homematic Geräten](#universal-accessory)
  * [Beispiel ContactSensor](#beispiel-contactsensor)
  * [Beispiel TemperatureSensor](#beispiel-temperaturesensor)
* [Camera Accessory, einbinden von Kameras](#camera-accessory)
* [HomeKit Reset](#reset)

## Installation

Ab RedMatic 9 ist RedMatic-HomeKit nicht mehr vorinstalliert. Installation über den Node-RED Paletten-Manager: Menü → _Palette verwalten_ → _Installieren_ → nach `redmatic-homekit` suchen → _Installieren_ (siehe [Zusätzliche Nodes installieren](Node-Installation)). Es werden keine nativen Module benötigt.

Die für RedMatic 9 / Node-RED 5 überarbeitete Version **4.0.0** von RedMatic-HomeKit ist in Entwicklung; den aktuellen Stand, Änderungen und die Einrichtung in Kürze beschreibt die [README des Projekts](https://github.com/rdmtc/RedMatic-HomeKit#readme). Die folgende Anleitung mit Screenshots stammt aus der Zeit von RedMatic 7, die Bedienung ist im Wesentlichen gleich geblieben.

Bei einem Update von RedMatic 7.x/8.x bleibt ein bereits installiertes RedMatic-HomeKit erhalten und kann über den Paletten-Manager aktualisiert werden.


## Einrichtung

Den Node _RedMatic HomeKit - Homematic_ per Drag&Drop einem Flow hinzufügen    
![](images/homekit/homekit1.png)    

Die Konfiguration des neu hinzugefügten Node per Doppelklick öffnen, den Button mit dem Bleistift-Icon anklicken um eine neue Bridge hinzuzufügen    
![](images/homekit/homekit2.png)    

Die Standardeinstellungen können beibehalten werden, mit einem Klick auf den Button _Add_ wird die Bridge angelegt    
![](images/homekit/homekit3.png)   

Die Konfiguration des _RedMatic HomeKit - Homematic_ mit klick auf _Done_ verlassen und dann den Button _Deploy_ anklicken     
![](images/homekit/homekit4.png)    

Nochmals die Konfiguration des _RedMatic HomeKit - Homematic_ Node per Doppelklick öffnen und nochmal über den Bleistift-Button die Bridge-Konfiguration öffnen    
![](images/homekit/homekit5.png)    

Bei einer erfolgreich aktivierten Bridge wird in dem Bridge Konfigurationsdialog nun ein QR-Code angezeigt    
![](images/homekit/homekit6.png)    

#### CCU-Firewall

Der in der Bridge-Konfiguration angegebene Port (Default: `51826`) und der Port für den mDNS Dienst (`5353`) müssen in der CCU Firewall freigegeben werden (falls diese über die Firewall-Richtlinie "Ports blockiert" aktiviert ist). 
![](images/homekit/homekit-firewall.png)


In der Home App oben rechts über den Plus-Button ein neues Gerät hinzufügen, den QR-Code vom Bildschirm abscannen    
![](images/homekit/homekit7.png)    


Die Sicherheitswarnung bestätigen    
![](images/homekit/homekit8.png)    

Nun sollten alle unterstützen Geräte der CCU in der Home App erscheinen.

**Achtung**: Wenn keine Geräte für HomeKit aktiviert sind (weil z.B. noch gar keine Geräte an der CCU angelernt sind oder die Checkboxen für die Geräte alle deaktiviert wurden) wird die Bridge nicht veröffentlicht und es erscheint _kein_ QR-Code.

### Nutzungshinweise

Nicht alle Änderungen an den in HomeKit bereitgestellten Accessories werden bei einem Deploy in Node-RED übernommen. **Bestimmte Änderungen erfordern nach dem Deploy einen Neustart von RedMatic**:

* Entfernen von Geräten
* Umbenennen von Geräten
* Konfigurationsänderung an Geräten (z.B. entfernen des Boost Switch bei Thermostaten)
* Ändern der Anzahl der Tasten des Event Nodes
* Die konfigurierten Services eines "Universellen Accessory" ändern


### Tasten

**Hinweis:** Damit Events von Tasten in Node-RED ankommen muss https://github.com/rdmtc/RedMatic/wiki/Faq#Tastendruck-erzeugt-keine-Events beachtet werden.

Zum Auslösen von Aktionen in HomeKit über Homematic Fernbedienungen/Taster kann der Node _RedMatic HomeKit - Event_ genutzt werden. Er erwartet an seinem Eingang eine Message die in `msg.topic` die zu drückende Taste und die Art des Tastendrucks (kurz/lang) enthält, z.B. `1/PRESS_LONG` für einen langen Tastendruck auf Taste 1. Dieses Topic kann direkt vom RPC Event Node erzeugt werden in dem man die Topic-Konfiguration auf `${channelIndex}/${datapoint}` setzt und den Datenpunkt mit dem regulären Ausdruck `PRESS_SHORT|PRESS_LONG` filtert:

![](images/homekit/fernbedienung.png)


### Systemvariablen

(Boolsche) Systemvariablen können über den _Redmatic HomeKit - Switch_ Node in HomeKit bereitgestellt werden. Hierzu werden die Ein- und Ausgänge eines _CCU Sysvar_ Nodes über kreuz mit dem _Redmatic HomeKit - Switch_ Node verbunden

![](images/homekit/homekit-sysvar.png)

Bitte beachten: Ein HomeKit Switch Node = Ein Switch in HomeKit, dh. wird der HomeKit Switch Node an mehreren Stellen benötigt, darf er nicht kopiert oder neu angelegt werden, da dies zur Anlage eines weiteren Switch in HomeKit führen würde. Für mehr Übersichtlichkeit und/oder Verwendung über mehrere Flows hinweg können hier die Link-Nodes helfen.

Der HomeKit Switch kann innerhalb von Red geschaltet werden. Eine Schaltung in Red ändert den Zustand des Switch in HomeKit, verursacht aber keinen Output aus dem Switch! Wird der Switch in HomeKit geschaltet, verursacht dies einen True/False Output in Red, der für weitere Aktionen genutzt werden kann. Soll eine Schaltung des Switch in Red gleichzeitig die Aktion in Red auslösen, die beim Schalten in HomeKit ausgelöst würde, muss der True/False Befehl parallel weitergeleitet werden.



### Programme

Leider werden bisher von der Home App und Siri keine Taster unterstützt die einen Einmaligen Event erzeugen. Als Workaround steht mit dem _redmatic homekit - button_ Node ein Schalter zur Verfügung der sich automatisch nach dem Anschalten zurücksetzt und so als "Pseudobutton" genutzt werden kann.

Dieser kann einfach mit einem _ccu - program_ Node verbunden werden, als _Payload_ wird `timestamp` ausgewählt:

![](images/homekit/homekit-pseudobutton.png)

### Universal Accessory

Mit dem Universal Accessory ist es möglich beliebige HomeKit-Geräte zu erzeugen, z.B. um damit auch Geräte abseits von Homematic einzubinden.

Dem Accessory können beliebig viele Services hinzugefügt werden. Siehe dazu auch https://github.com/rdmtc/RedMatic-HomeKit/issues/44

Verfügbare Services sowie die dafür benötigten und optionalen Characteristiken sind in dieser Datei ersichtlich: https://github.com/KhaosT/HAP-NodeJS/blob/master/src/lib/gen/HomeKit.ts

Um eine optionale Characteristic anzulegen müssen dem Accessory direkt beim Start (z.B. über einen _Inject_ Node) Messages gesendet werden. 

#### Beispiel ContactSensor

Es soll ein Accessory mit einem _ContactSensor_ Service angelegt werden. Die `0` vor dem Service gibt den "Subtype" an, dieser wird später benötigt um diesen Service anzusprechen.

![](images/homekit/universal-2.png)

Aus https://github.com/KhaosT/HAP-NodeJS/blob/master/src/lib/gen/HomeKit.ts ist ersichtlich dass der Service _ContactSensor_ eine Charakteristik _ContactSensorState_ benötigt:

![](images/homekit/universal-6.png)

In der Definition dieser Charakteristik ist ersichtlich dass diese den Wert `0` annehmen muss um einen geschlossenen Kontakt zu signalisieren und den Wert `1` um einen offenen Kontakt zu melden:

![](images/homekit/universal-5.png)

Um nun einen geschlossenen Kontakt zu melden muss dem Node eine Message geschickt werden deren `msg.topic` Property sich durch den "Subtype" (siehe oben) und den Namen der Characteristik zusammensetzt, getrennt durch einen Slash: `0/ContactSensorState`. 
Die Property `msg.payload` muss in diesem Fall auf die Number `0` gesetzt werden. Um diese beiden Properties der Message zu setzen kann ein _Change_ Node genutzt werden:

![](images/homekit/universal-3.png)

![](images/homekit/universal-1.png)

##### Flow JSON

```
[{"id":"f3c1ee32.c1bdf","type":"redmatic-homekit-universal","z":"e679be4e.ea888","bridgeConfig":"505f657d.84710c","name":"ContactSensor","services":[{"subtype":"0","service":"ContactSensor","name":"Test"}],"x":580,"y":240,"wires":[[]]},{"id":"26ae9d08.5d6242","type":"change","z":"e679be4e.ea888","name":"CONTACT_DETECTED","rules":[{"t":"set","p":"payload","pt":"msg","to":"0","tot":"num"},{"t":"set","p":"topic","pt":"msg","to":"0/ContactSensorState","tot":"str"}],"action":"","property":"","from":"","to":"","reg":false,"x":340,"y":220,"wires":[["f3c1ee32.c1bdf","55fcb00d.f7a66"]]},{"id":"70eea6a6.faf3f8","type":"change","z":"e679be4e.ea888","name":"CONTACT_NOT_DETECTED","rules":[{"t":"set","p":"payload","pt":"msg","to":"1","tot":"num"},{"t":"set","p":"topic","pt":"msg","to":"0/ContactSensorState","tot":"str"}],"action":"","property":"","from":"","to":"","reg":false,"x":320,"y":260,"wires":[["f3c1ee32.c1bdf","55fcb00d.f7a66"]]},{"id":"92689c97.a698c","type":"inject","z":"e679be4e.ea888","name":"","topic":"","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":100,"y":220,"wires":[["26ae9d08.5d6242"]]},{"id":"7cbf7fe8.59d9","type":"inject","z":"e679be4e.ea888","name":"","topic":"","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":100,"y":260,"wires":[["70eea6a6.faf3f8"]]},{"id":"55fcb00d.f7a66","type":"debug","z":"e679be4e.ea888","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"true","x":560,"y":320,"wires":[]},{"id":"505f657d.84710c","type":"redmatic-homekit-bridge","z":"","name":"RedMatic Test Bridge","username":"CC:22:3D:00:F6:05","pincode":"964-84-514","port":"51826"}]
```

#### Beispiel TemperatureSensor

### Camera Accessory

Anleitung von nicolas-eric: https://github.com/rdmtc/RedMatic/wiki/Homekit-Kamera-einbinden

Siehe auch:
* https://github.com/rdmtc/RedMatic-HomeKit/issues/125#issuecomment-466550728
* [Homematic-Forum - Homekit Popup Bild bei Bewegung](https://homematic-forum.de/forum/viewtopic.php?f=77&t=50935)

### Reset

Um die Bridge im Fall von schwerwiegenden Problemen ("sollte" nicht passieren, aber man weiss ja nie 😉) komplett zurückzusetzen kann wie folgt vorgegangen werden:

* Bridge in iOS Home App löschen
* RedMatic stoppen
* Auf der CCU das Verzeichnis `/usr/local/addons/redmatic/var/homekit` mitsamt Inhalt löschen
* RedMatic starten

Hierbei gehen alle Raum-Zuordnungen sowie Umbenennungen in HomeKit verloren!