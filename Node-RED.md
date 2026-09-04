---
Title: Node-RED Grundlagen
Category: Nutzung
---

## Was ist Node-RED?

[Node-RED](https://nodered.org/about/) ist eine Nachrichtenflussbasierte, visuelle Programmierumgebung für das Internet 
der Dinge.  
Node-RED wurde 2013 bei IBM Emerging Technology begonnen und wird seitdem als Community-Projekt 
entwickelt; es steht als kostenlose Open Source Software unter dem Dach der [OpenJS Foundation](https://openjsf.org/) zur 
Verfügung.    
Node-RED kann durch zusätzliche [Nodes](https://flows.nodered.org/?type=node&num_pages=1) erweitert werden, eine große 
und aktive Community hat Stand Heute bereits weit über 1000 Nodes entwickelt, die unterschiedlichste Services und 
Systeme in Node-RED integrieren.

Rund um das Thema Node-RED lassen sich unzählige Artikel, Tutorials, Dokumentationen, Bücher und Youtube Videos finden.

* [Berichterstattung, Blogbeiträge, Videos zu RedMatic](https://github.com/rdmtc/RedMatic/wiki/Berichterstattung)
* [Links rund um das Thema Node-RED](https://github.com/rdmtc/RedMatic/wiki/Links)

## Crashkurs

Um auf die Node-RED Oberfläche zu gelangen, verwenden Sie folgende URL im Web-Browser: `http://CCU-IP/addons/red`.

![](images/crash-1.png)
* Aus der _Palette_ im linken Bildschirmbereich können _Nodes_ per Drag&Drop im _Flow_ platziert werden
* _Nodes_ können über einen Eingang auf der linken Seite und/oder einen Ausgang auf der rechten Seite mit anderen Nodes verbunden werden
* Nachdem ein _Flow_ verändert wurde müssen die Änderungen per klick auf _Deploy_ übernommen werden
* Der _Inject Node_ erzeugt bei klick auf den Button an seiner linken Seite eine _Message_
* Der _Debug Node_ zeigt eingehende _Messages_ im Debug Fenster an
* Das Debug Fenster befindet sich in der _Sidebar_, diese kann im Menü oben rechts unter "View" durch klick auf "Show Sidebar" angezeigt werden


![](images/crash-2.mov.gif)

#### Editieren von Nodes, Verbindungen und Layout :
* Ein Node oder eine Verbindung kann durch anklicken selektiert werden (oranger Rahmen)
* Mehrere Nodes können durch aufziehen eines Selektionsrahmen (maustaste halten und ziehen) ausgewählt werden. 
* selektierte Nodes können im Paket bewegt werden.
* selektierte Nodes (auch mehrere) und deren Verbindungen könne mit der del-taste gelöscht werden.
* **einzelne** Verbindungen können mit der del-Taste gelöscht werden. 
* mit strg-z kann man eine Änderung/Löschung rückgängig machen. (wenn noch nicht deployed wurde!)


#### Weiterführende Links

* [Ausführliche Beschreibung eines ersten einfachen Flow zum schalten einer Lampe mittels Tastendruck](https://github.com/hobbyquaker/RedMatic/wiki/Flow-simple-toggle-light)
