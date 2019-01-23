Um Konsistenz und Lesbarkeit zu fördern, orientieren wir uns am Style Guide für C++ von Google, da das Projekt fast vollständig in C++ programmiert ist. Inbesondere hinsichtlich der Benennung von Variablen, Funktionen und Klassen ist Einheitlichkeit wünschenswert. [Hier](https://google.github.io/styleguide/cppguide.html#Naming) kann der entsprechende Abschnitt eingesehen werden.

## aus dem Google Style Guide
* **Verwende aussagekräftige Bezeichnungen; vermeide Abkürzungen**
* Dateinamen lowercase mit Unterstrichen zur Trennung von Wörtern ```my_file.h```
* Variablen lowercase mit Unterstrichen zur Trennung von Wörtern; private Variablen mit Unterstrichen am Ende. ```int my_variable, my_private_variable_```
* Funktionen in mixed case beginnend mit Kleinbuchstaben ```int myFunc(void)```; accessors and mutators wie Variablen.
* Klassen in mixed case ```class MyClass```
* Macros in Großbuchstaben und mit Unterstrichen: ```#define MY_MACRO```

## projektspezifische Konventionen
* Beschreibung der Funktionen in Klassendefinition
* Kommentare und Dokumentation auf Deutsch
* Klassenbezeichungen und Fensternamen auf Deutsch außer es klingt richtig besch***** ;)
* Funktionen auf Englisch
* Variablen auf Englisch
* in der GUI alle Elemente in der Form ```klasse_name``` benennen ```pushButton_audio``` oder ```label_time```