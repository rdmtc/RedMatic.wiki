---
Title: Deinstallation
Category: Administration
---
Im Homematic WebUI unter _Systemsteuerung_ - _Zusatzsoftware_ auf _Deinstallieren_ klicken:
![](images/uninstall.png)

Das Addon sollte nach einigen Sekunden - selbst ohne Reboot - vollständig entfernt worden sein.

__Achtung__: Hierbei werden auch die Node-RED Flows und alle über den Paletten-Manager installierten Nodes gelöscht. Wenn man die Flows vor der Deinstallation sichern möchte sind folgende Dateien relevant (siehe auch [Backup](Backup)):
* `/usr/local/addons/redmatic/var/flows.json`
* `/usr/local/addons/redmatic/var/flows_cred.json`
* `/usr/local/addons/redmatic/etc/credentials.key`

Es ist auch möglich das Addon über die Kommandozeile zu entfernen: `/usr/local/etc/config/rc.d/redmatic uninstall`

Folgende Dateien und Ordner werden vom Addon auf der CCU installiert, sollte eine Deinstallation nicht fehlerfrei ablaufen, können diese auch manuell gelöscht werden:

* `/usr/local/addons/redmatic`
* `/usr/local/etc/config/addons/www/redmatic`
* `/usr/local/etc/config/lighttpd/redmatic.conf`
* `/usr/local/etc/config/rc.d/redmatic`
* `/usr/local/etc/monit-redmatic.cfg` (nur OpenCCU)
* Abschnitt `redmatic` in `/usr/local/etc/config/hm_addons.cfg`

RedMatic 9 verändert keine Dateien der Firmware mehr. Ältere Versionen haben `/etc/lighttpd/lighttpd.conf` und `/www/config/cp_security.cgi` gepatcht und dabei `.orig`-Kopien angelegt; diese liegen auf dem schreibgeschützten Root-Dateisystem, sind wirkungslos und verschwinden mit dem nächsten Firmware-Update.
