## Link

[Version 1.1.0 herunterladen](https://github.com/peter88213/yW2OO/releases/download/v1.1.0/yW2OOv1.1.0.zip)

## Das bekommen Sie

Die yW2OO Software kommt als ZIP-Archiv und umfasst:
* `README.txt`: Kurzbeschreibung des Softwarepakets in englischer Sprache.
* `LIESMICH.txt`: Kurzbeschreibung des Softwarepakets in deutscher Sprache.
* `Install.bat`: Installationsdatei, die alles an den richtigen Ort bringt.
* `Uninstall.bat`: Deinstallationsdatei.
* `yW2OO.py`: Ein Skript, das automatisch abläuft, bevor die HTML-Datei in OpenOffice Writer geöffnet wird.
* `yW2OO.oxt`: OpenOffice-Erweiterung mit einer benötigten Makrobibliothek.
* `Manuscript.ott`: Dokumentvorlage zur freien Verwendung.
* `LICENSE.txt`: Informationen zur Lizensierung dieses Softwarepakets.


## Installieren

1. Entpacken Sie das Archiv `yW2OOv1.1.0.zip` irgendwo in Ihrem Benutzerbereich (z.B. `Dokumente`).  

2. Öffnen Sie den Ordner `yW2OO_Installation_files` und führen Sie `Install.bat` aus (Doppelklick). Dadurch werden alle Programmdateien an den richtigen Ort kopiert und es wird der Extension Manager von OpenOffice gestartet. Falls er von einem Office-Fenster verdeckt wird, verkleinern Sie es einfach. Bestätigen Sie die Installation der Erweiterung `yW2OO.oxt` und beenden Sie OpenOffice.

3. Nun sollten Sie die neu erzeugte Datei `writer.bat` sehen. Kopieren Sie diese Datei in den `Export`-Unterordner Ihres yWriter-Projekts (_Nicht verschieben!_ -- Sie brauchen je eine Kopie von "witer.bat" für jedes einzelne yWriter-Projekt).


## Deinstallieren

1. Öffnen Sie den Ordner `yW2OO_Installation_files` und führen Sie `Uninstall.bat` aus (Doppelklick). Dadurch wird der Ordner `yW2OO` in Ihrem OpenOffice Benutzerprofil gelöscht.

2. Sie werden gefragt, ob die Dokumentvorlage gelöscht werden soll. Falls Sie sie behalten wollen, antworten Sie "N".

3. Starten Sie nun OpenOffice und rufen Sie den Extension Manager auf. Entfernen Sie die Erweiterung `yW2OO2`.


## Benutzung

1. Verfassen Sie Ihren Roman mit yWriter5. Benutzen Sie Kursivschreibung nach Wunsch für Betonung, inneren Monolog, träume, Wünsche, Fremdwörter und Titel (Ausnahme: Liedtitel werden in Anführungszeichen gesetzt). Benutzen Sie Fettschreibung nach Wunsch für laute Ausrufe, Zeitungs- oder Plakattitel, Akronyme und so weiter. Benutzen Sie "--" für Gedankenstriche (mit Leerzeichen davor und/oder danach). 

2. Lassen Sie yWriter Ihr Projekt als `<Ihr Projektordner>\Export\Exported Project.html` exportieren.

3. Das Browserfenster, das "Exported Project.html" anzeigt, können Sie schließen. Ebenso können Sie yWriter beenden.

4. Öffnen Sie den Ordner `<Ihr Projektordner>\Export`.

5. Führen Sie `writer.bat` aus (Doppelklick).

6. Wenn alles klappt, wird OpenOffice Writer automatisch  starten und Ihr Dokument im OpenDocument-Format als "Exported Project.odt" mit hierarchischer Struktur und mit den richtigen Absatz-/Zeichenvorlagen anzeigen (siehe `Merkmale`).

7. Laden Sie eine Dokumentvorlage (empfohlen: `Manuscript.ott`). Die Hilfefunktion beschreibt unter `Vorlagen laden`, wie das geht. Kreuzen Sie im "Vorlagen laden"-Dialog auf jeden Fall alle Kontrollkästchen an! 

9. ich wünsche Ihnen viel Freude mit Ihrem hübschen und ordentlichen Dokument.

