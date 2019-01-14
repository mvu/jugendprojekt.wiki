[Doxygen](http://www.doxygen.nl) erstellt automatisch die Dokumentation für das Programm ausgehend von der Kommentierung im Programm. Damit Doxygen die Kommentare verwendet, ist folgende Formatierung anzuwenden:

## Syntax der Kommentare
* für **mehrzeilige** Kommentare **vor** der Funktion/Klasse:

  ``` /** sinnvole Beschreibung */``` oder ```/*! ausagekräftiger Kommentar */```
* für **einzeilige** Kommentare **vor** der Funktion/Klasse:

  ```//! Kommentar``` oder ```/// Kommentar```
* doxygen erlaubt auch Kommtare nach der Funktion, wir platzieren die Kommentare aber konventionsgemäß vor der Funktion oder Klasse.

## Verwendung
Im root Verzeichnis des Projekts (```ControlPanel-3-0/```) ist der Ordner ```doc``` für die Dokumentation angelegt. Hierin befindet sich das ```Doxyfile``` in dem alle Konfigurationen festgelegt werden. Hier sollten keine Änderungen mehr notwendig sein.

Zunächst doxygen installieren
```
sudo apt install doxygen
```
Dann in das Verzeichnis wechseln und doxygen starten
```
doxygen Doxyfile
```
