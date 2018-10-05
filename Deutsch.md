# yW2OO (yWriter to OpenOffice converter)

HTML-Exportdatei von yWriter in ein sauberes OpenOffice Writer-Dokument umwandeln, um Dokument- und Formatvorlagen anwenden zu können.


## Allgemein

[yWriter5](http://www.spacejock.com/yWriter5.html) ist ein kostenloses Schreibprogramm vom australischen Autor und Programmierer Simon Haynes. yWriter ist sehr hilfreich beim Strukturieren und Verfassen von Romanen, aber es ist nicht dafür gedacht, Text typographisch in Form zu bringen. Zur Formatierung durch ein mächtiges Office-Programm sollte er exportiert werden. Je nach Anspruch des Benutzers sind dazu mehrere Zwischenschritte nötig. yW2OO automatisiert diese Schritte weitgehend für [OpenOffice](http://www.openoffice.org) Writer, so dass nur noch wenig Handarbeit übrig bleibt, um ein sauberes und hübsches OpenOffice-Dokument zu erhalten.


## Merkmale

* Automatische Installation: Entpacken Sie die Installationsdateien irgendwo in Ihrem Benutzerbereich und starten Sie `Install.bat`.
* Leicht zu benutzen: Kopieren Sie einfach `writer.bat` in Ihren yWriter Export-Ordner und führen Sie sie dort aus.
* Dokumentvorlagen (ähnlich der [Normseite](https://de.wikipedia.org/wiki/Normseite)) sind dabei und können manuell geladen werden.
* Automatische Deinstallation: Starten Sie einfach `Deinstall.bat`. Dokumentvorlagen bleiben auf Wunsch erhalten.


yW2OO bereinigt die von yWriter5 erzeugte Datei `Exported Project.html` für OpenOffice Writer (V 3.x and 4.x). Die Software
* entfernt etliche hinderliche Tabellen und Schriftartangaben. 
* formatiert Kapitelüberschriften als `Überschrift 2`.
* formatiert Szenenüberschriften als `Überschrift 4`.
* formatiert jeden erste Absatz in Kapitel oder Szene als `Textkörper`.
* formatiert alle anderen Absätze als `Textkörper Einzug`.
* wandelt direkte Formatierung (`kursiv`, `fett`) in Zeichenformate um (`Betont`, `Stark betont`).
* wandelt Geviertstriche in Halbgeviertstriche um, falls Leerzeichen angrenzen ("europäische" Gedankenstriche).
* wandelt Leerzeichen vor Gedankenstrichen und Auslassungspunkten in feste (nicht trennbare) Leerzeichen um.
* entfernt Leerzeilen innerhalb von Szenen.
* speichert das Dokument als `.ODT` ab.


## Systemanforderungen

* __yWriter5__ (yW2OO ist NICHT mit yWriter6 getestet!)
* __Windows__ (yW2OO ist unter Vista (32 Bit) und Win 10 (64 Bit) getestet).
* __OpenOffice.org 3.x oder Apache OpenOffice 4.x__ (nur deutsche oder englische Installation)
* __Java__ (OpenOffice benötigt es, um Makros auszuführen)


## Herunterladen

[[Hier geht's zur deutschen Download-Seite|Herunterladen]]

## Und in Zukunft ...

Ich habe noch einige ideen für yW2OO: [Projektbereich](https://github.com/peter88213/yW2OO/projects).

## Freie Software

yW2OO ist [freie Software](https://www.gnu.org/philosophy/free-sw.html). 
Sie haben die Freiheit, sie zu verwenden, zu kopieren, zu verteilen, sie zu untersuchen und zu verbessern. 
yW2OO wird unter der [MIT License](http://www.opensource.org/licenses/mit-license.php) veröffentlicht.

