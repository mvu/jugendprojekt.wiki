[Doxygen](http://www.doxygen.nl) erstellt automatisch die Dokumentation für das Programm ausgehend von der Kommentierung im Programm. Damit Doxygen die Kommentare verwendet, ist folgende Formatierung anzuwenden:

## Syntax der Kommentare
* für **mehrzeilige** Kommentare **vor** der Funktion/Klasse:

  ``` /** sinnvole Beschreibung */``` oder ```/*! ausagekräftiger Kommentar */```
* für **einzeilige** Kommentare **vor** der Funktion/Klasse:

  ```//! Kommentar``` oder ```/// Kommentar```
* Für Kommentare **nach** der Funktion ein ```<``` an den Anfang anhängen, z.B.

  ```/*!< Kommentar */``` oder ```//!> Kommentar```

## Doxygen in QtCreator
QtCreator bietet eine sehr gute Integration von Doxygen: Die Autovervollständigung fügt nach ```/*!``` und RETURN ein Framework ein, in das die Infos nur noch eingetragen werden müssen. Genauso werden doxygen Anweisungen mit Syntaxhighlighting und code completion versehen.

## Verwendung
Im root Verzeichnis des Projekts (```ControlPanel-3-0/```) ist der Ordner ```doc``` für die Dokumentation angelegt. Hierin befindet sich das ```Doxyfile``` in dem alle Konfigurationen festgelegt werden. Hier sollten keine Änderungen mehr notwendig sein.

Zunächst doxygen installieren
```
sudo apt install doxygen
```
Dann in ```path/to/ControlPanel-3-0/doc``` wechseln und doxygen ausführen
```
doxygen
```
Anschließend kann die Datei ```index.html``` in ```/path/to/ControlPanel-3-0/doc/html/index.html``` im Browser angesehen werden.
