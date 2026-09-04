---
Title: Update
Category: Administration
---

### Update Installation

Das Addon vor einem Update **nicht deinstallieren!** Man installiert die neue Version einfach "darüber". Die Vorgehensweise ist genau die gleiche wie bei einer ersten [Installation](Installation).

**Zur Sicherheit** sollte vor einem RedMatic Update ein **Backup der CCU** angelegt werden.

Was bei einem Update erhalten bleibt:

* Flows, Credentials, Einstellungen und der Context Store (`/usr/local/addons/redmatic/var` und `etc`)
* Über den Paletten-Manager installierte Nodes
* `etc/settings-user.js` (eigene Node-RED-Einstellungen, siehe [Tipps](Tipps#eigene-node-red-einstellungen))

Auf OpenCCU wird Node-RED nach dem Update direkt wieder gestartet, die CCU3 installiert das Update während des Neustarts. Nach erfolgtem Update ist u.U. eine Löschung des Browser-Cache notwendig.

### ⚠️ Update von RedMatic 7.x/8.x auf RedMatic 9

RedMatic 9 ist ein großer Sprung (Node.js 14 → 24, Node-RED 1 → 5, keine vorinstallierten Zusatz-Nodes mehr). Bitte vorher [Migration auf RedMatic 9](RedMatic-9-Migration) lesen.

### Sollte das Update fehlschlagen bitte diesen Artikel lesen: [Faq#redmatic-update-funktioniert-nicht](Faq#redmatic-update-funktioniert-nicht)

### Wann oder wie oft sollte ich Updates durchführen?

Nicht jeder User muss unbedingt jedes Update installieren. Empfehlenswert ist ein Update wenn einer der folgenden Punkte zutrifft:

* Man möchte ein neues, im [Changelog](https://github.com/rdmtc/RedMatic/wiki/CHANGE_HISTORY) genanntes, Feature nutzen.
* Man möchte einen bekannten Bug, von dem man selbst betroffen ist und der laut Issuetracker oder [Changelog](https://github.com/rdmtc/RedMatic/wiki/CHANGE_HISTORY) behoben wurde, loswerden.
* Man möchte um Support bitten.
* Man ist grade eh dabei seine Umgebung auf den neusten Stand zu bringen ;-)

Vorabversionen (`alpha`, `beta`) werden von der Update-Prüfung in den RedMatic-Einstellungen nicht angeboten; sie sind nur auf der [Release-Seite](https://github.com/rdmtc/RedMatic/releases) zu finden.

### Wie kommt die Versionsnummer zustande?

Siehe https://github.com/rdmtc/RedMatic/issues/174
