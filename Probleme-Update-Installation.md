Falls Probleme beim Update/Installation auftreten, bitte folgendes prüfen/beachten

- Geduld: Update/Installation kann je nach Hardware einige Minuten dauern (Hochladen, Entpacken, bei der CCU3 zusätzlich der Neustart)

- Prüfen, ob die richtige Datei für die vorhandene Hardware installiert wurde (siehe [Installation](Installation))

- Prüfen, ob die Firmware-Voraussetzung erfüllt ist (CCU3 ab 3.61.5 oder aktuelles OpenCCU)

- Prüfen, ob ein Node über die Palette installiert wurde, der Binärmodule benötigt. Auf der CCU3 funktioniert das meist nicht, siehe [Nodes mit Binärmodulen](Node-Installation#nodes-mit-binärmodulen)

- Erreichbarkeit prüfen: `http://<ccu-address>/addons/red/` — direkt nach einem Neustart wartet RedMatic 30 Sekunden bevor Node-RED gestartet wird; solange erscheint eine Fehlerseite

- Gegebenenfalls Node-RED im [Safe Mode](Safe-Mode) starten - geht das? Hier können Nodes deinstalliert werden

- Logfile untersuchen ([Log-Level](Loglevel))

  - Konnten die Versionen der einzelnen Komponenten ermittelt werden (Node.js, npm, Node-RED, siehe Reiter _Debug_ in den RedMatic-Einstellungen)?

  - Welche Fehlermeldungen kommen beim Starten von Node-RED?

- Nochmal installieren - schadet üblicherweise nicht

- Gegebenenfalls - nach einer Sicherung - RedMatic de-installieren (siehe [Deinstallation](Deinstallation)) und nochmal installieren.
