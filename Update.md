---
Title: Update
Category: Administration
---

### Update Installation

Das Addon vor einem Update RedMatic **nicht deinstallieren!** Man installiert die neue Version einfach "darüber". Die Vorgehensweise ist genau die gleiche wie bei einer ersten [Installation](https://github.com/rdmtc/RedMatic/wiki/Installation) auch. 

**Zur Sicherheit** sollte auch vor einem RedMatic Update ein **Backup der CCU** angelegt werden.

Nach erfolgtem Update ist u.U. eine Löschung des Browser-Cache notwendig.



### ⚠️ Sollte das Update fehlschlagen bitte diesen Artikel lesen: [Faq#redmatic-update-funktioniert-nicht](Faq#redmatic-update-funktioniert-nicht)



### Wann oder wie oft sollte ich Updates durchführen?

RedMatic Releases kommen manchmal in sehr schneller Folge - aber natürlich muss nicht jeder User unbedingt jedes Update installieren. Ich empfehle Updates nur dann wenn einer der folgenden Punkte zutrifft:

* Man möchte ein neues, im [Changelog](https://github.com/rdmtc/RedMatic/wiki/CHANGE_HISTORY) genanntes, Feature nutzen.
* Man möchte einen bekannten Bug, von dem man selbst betroffen ist und der laut Issuetracker oder [Changelog](https://github.com/rdmtc/RedMatic/wiki/CHANGE_HISTORY) behoben wurde, loswerden.
* Man möchte um Support bitten. 
* Man ist grade eh dabei seine Umgebung auf den neusten Stand zu bringen ;-)

### Wie kommt die Versionsnummer zustande?

Siehe https://github.com/rdmtc/RedMatic/issues/174


***

# Update auf RedMatic Patch 7.4.1 (nur für OpenCCU)
Nicht für original CCU3 Firmware (Node.js zu alt)

![Bild](https://homematic-forum.de/forum/download/file.php?id=123556)

[👉Patch für OpenCCU](https://homematic-forum.de/forum/viewtopic.php?f=77&t=86666)

## Ablauf:
_⚠️ Backup vorher erstellen!_


* ➡️ 1. [RedMatic v7.2.1](https://github.com/rdmtc/RedMatic/releases/tag/v7.2.1) installieren ([falls noch nicht vorhanden](https://github.com/rdmtc/RedMatic/releases/tag/v7.2.1))

* ➡️ 2. [aufgelistete](https://homematic-forum.de/forum/viewtopic.php?f=77&t=86666&p=845376#p845376) nodes checken (falls vorhanden), deinstallieren & RedMatic v7.2.1 neu starten

* ➡️ 3. addon Patch über Zusatzsoftware installieren und WARTEN!....

* ➡️ 4. WARTEN, das kann eine Weile dauern, jeh nach Hardware und vorheriger installierter Pakete aus dem alten RedMatic. Diese werden geprüft & falls installierbar in die node-red Palette übernommen.
_(Bsp: rpi4 und alle 11 Pakete, dauer 10 Minuten)_
_Info: wenn die aufgelisteten Nodes nicht entfernt wurden, entstehen Fehler im node-red Interface. Also besser vorher auch aus den flows entfernen._

* ➡️ 5. RedMatic ist gestartet und läuft, herzlichen Glückwunsch🎉 , node-red ist jetzt auf dem neuesten Stand.
_Im RedMatic Webinterface taucht jetzt kein Pakete Reiter mehr auf. Dafür gibt's jetzt den node-red Updater Reiter._
_Info: Dort wird automatisch geprüft ob es Updates für node-red gibt, falls ja kann easy per Button das Update gestartet werden._
_Dieser Updater stoppt node-red sichert eure settings, installiert die neuste Version von node-red und stellt diese settings wieder her und startet node-red wieder._


<img width="1164" height="1037" alt="redmatic settings 7 4 1" src="https://github.com/user-attachments/assets/2c9070ed-35ee-4a1e-88ef-ec56b0b9547e" />
<img width="1164" height="351" alt="redmatic updater" src="https://github.com/user-attachments/assets/03412491-a551-42e3-998e-0227c9203b82" />

