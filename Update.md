---
Title: Update
Category: Administration
---

### Vorab: Backup

**Zur Sicherheit** sollte vor jedem RedMatic-Update ein **Backup der CCU** angelegt und die Flows exportiert werden ([Flow-Export](Flow-Export)). Einen Weg zurück gibt es nur über dieses Backup.

Das Addon vor einem Update **nicht deinstallieren!** Die neue Version wird einfach „darüber" installiert.

Was bei einem Update erhalten bleibt:

* Flows, Credentials, Einstellungen und der Context Store (`/usr/local/addons/redmatic/var` und `etc`)
* Über den Paletten-Manager installierte Nodes
* `etc/settings-user.js` (eigene Node-RED-Einstellungen, siehe [Tipps](Tipps#eigene-node-red-einstellungen))

### Empfohlen: Update direkt aus RedMatic (ab RedMatic 9.2.0)

Steht eine neue Version bereit, zeigt die RedMatic-Einstellungsseite (CCU WebUI → Einstellungen → Systemsteuerung → Zusatzsoftware → RedMatic) einen orangen Hinweis mit dem Button **„Herunterladen und installieren"**.

1. Auf den Button klicken. Es öffnet sich ein Dialog mit der Backup-Warnung und den Release Notes.
2. **„Update starten"**. RedMatic lädt das passende Paket für die Zentrale von GitHub, prüft die Prüfsumme und installiert es genauso, wie es die Zusatzsoftware-Seite der CCU tun würde. Zwei Fortschrittsbalken zeigen Download und Installation.
3. Warten, bis der Dialog „installiert, Node-RED läuft" meldet, dann **„Seite neu laden"**.

Dabei gilt:

* **Kein Neustart der Zentrale nötig**, auch nicht auf der CCU3. Node-RED wird für die Dauer der Installation gestoppt und danach automatisch wieder gestartet; Flows laufen solange nicht.
* Dauer: auf einer **CCU3 rund sieben Minuten** (die Firmware baut für die Installation eine Kopie ihrer Systemdateien auf), auf OpenCCU unter einer Minute. Bitte die Zentrale währenddessen nicht neu starten.
* Die Seite kann während des Updates geschlossen oder neu geladen werden – der Dialog erscheint beim nächsten Öffnen wieder mit dem aktuellen Stand.
* Vor dem Download prüft RedMatic, ob genug freier Speicher und genug freie Datei-Einträge (Inodes) auf `/usr/local` vorhanden sind (CCU3: ca. 550 MB), und räumt Reste abgebrochener Installationen auf. Reicht der Platz nicht, bricht das Update mit einer Meldung ab, bevor etwas verändert wird.
* Schlägt das Update fehl, zeigt der Dialog die Ursache und das Update-Log. Die Zeilen finden sich auch im Syslog der CCU (`redmatic: update:`).
* Angeboten werden nur fertige Releases. Vorabversionen (`alpha`, `beta`, `dev`) sind nur auf der [Release-Seite](https://github.com/rdmtc/RedMatic/releases) zu finden.

### Alternativ: manuell über die Zusatzsoftware-Seite

Der klassische Weg funktioniert weiterhin und ist auch der Weg für Versionen vor 9.2.0: Die Vorgehensweise ist genau die gleiche wie bei einer ersten [Installation](Installation) – das passende `.tar.gz` von der [Release-Seite](https://github.com/rdmtc/RedMatic/releases) laden und unter Zusatzsoftware hochladen.

Auf OpenCCU wird Node-RED nach dem Update direkt wieder gestartet, die CCU3 installiert das Update während des anschließenden Neustarts. Nach erfolgtem Update ist u.U. eine Löschung des Browser-Cache notwendig.

### ⚠️ Update von RedMatic 7.x/8.x auf RedMatic 9

RedMatic 9 ist ein großer Sprung (Node.js 14 → 24, Node-RED 1 → 5, keine vorinstallierten Zusatz-Nodes mehr). Bitte vorher [Migration auf RedMatic 9](RedMatic-9-Migration) lesen. Der integrierte Updater steht erst ab 9.2.0 zur Verfügung – der Sprung von 7.x/8.x läuft manuell.

### Sollte das Update fehlschlagen bitte diesen Artikel lesen: [Faq#redmatic-update-funktioniert-nicht](Faq#redmatic-update-funktioniert-nicht)

### Wann oder wie oft sollte ich Updates durchführen?

Nicht jeder User muss unbedingt jedes Update installieren. Empfehlenswert ist ein Update wenn einer der folgenden Punkte zutrifft:

* Man möchte ein neues, im [Changelog](https://github.com/rdmtc/RedMatic/wiki/CHANGE_HISTORY) genanntes, Feature nutzen.
* Man möchte einen bekannten Bug, von dem man selbst betroffen ist und der laut Issuetracker oder [Changelog](https://github.com/rdmtc/RedMatic/wiki/CHANGE_HISTORY) behoben wurde, loswerden.
* Man möchte um Support bitten.
* Man ist grade eh dabei seine Umgebung auf den neusten Stand zu bringen ;-)

### Wie kommt die Versionsnummer zustande?

Seit RedMatic 9.1: `x.y.0` bringt neue Funktionen oder – automatisch erstellt – eine neue Node.js-, Node-RED- oder CCU-Nodes-Version innerhalb der gleichen Hauptversion, `x.y.z` behebt Fehler, eine neue Hauptversion `x.0.0` ist ein Wechsel der Node.js- oder Node-RED-Hauptversion. Historisches dazu: https://github.com/rdmtc/RedMatic/issues/174
