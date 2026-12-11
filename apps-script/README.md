# Apps-Script-Scanner einrichten

`Code.gs.template` ist ein generischer Scanner für mehrere Drive-Ordner und GitHub-Repositories. Kopiere den Inhalt in ein eigenes Google-Apps-Script-Projekt und bearbeite nur `TARGETS` sowie Script Properties.

## Einrichtung

1. Erstelle ein eigenständiges Apps-Script-Projekt und füge den Code aus `Code.gs.template` ein.
2. Trage für jedes Projekt in `TARGETS` eine eindeutige `id`, GitHub-Organisation/Benutzer, Repository, Basisbranch und Drive-Ordner-ID ein.
3. Teile jeden Drive-Ordner mit dem Google-Konto, unter dem der Trigger läuft. Der Code scannt nur Dateien direkt im Ordner, nicht Unterordner.
4. Erzeuge ein Fine-grained GitHub PAT mit Zugriff auf alle Ziel-Repositories. Erteile `Contents: Read and write` und `Pull requests: Read and write`; lasse den Token gegebenenfalls von der Organisation genehmigen.
5. Speichere den PAT in **Project Settings → Script Properties** als `GITHUB_TOKEN`. Niemals ins Script selbst schreiben.
6. Führe `setup()` einmal manuell aus und bestätige Drive-/UrlFetch-Berechtigungen. Es richtet einen Trigger ein, der alle fünf Minuten läuft.
7. Lege danach eine neue HTML-Datei in einem überwachten Ordner ab und prüfe **Executions** im Apps-Script-Editor.

## Verhalten und Zustand

- Beim ersten `setup()` setzt der Scanner pro Ziel `STARTED_AT_MS_<id>`. Dateien mit früherem Erstellungsdatum werden ignoriert. Für einen rückwirkenden Import kann diese Script Property vor `setup()` auf einen früheren Unix-Zeitstempel in Millisekunden gesetzt werden.
- Der Scanner prüft `getDateCreated()`, nicht `getLastUpdated()`. Änderungen an vorhandenen Dateien werden nicht erkannt.
- Verarbeitete Dateien werden als `DONE_<id>_<fileId>` markiert. Diese Markierungen und Zeitstempel sind je Ziel getrennt.
- Pro Ziel erstellt der Scanner jeweils nur einen Import-PR. Ein offener PR pausiert weitere Importe dieses Repositories.
- HTML-Dateien werden nach Erstellungszeit aufsteigend bearbeitet. Bei vielen Versionsdateien werden daher alle passenden Dateien nacheinander importiert. Vor dem Start alte Versionen als verarbeitet markieren oder die Auswahlfunktion auf die neueste Datei begrenzen, wenn nur der aktuellste Stand gewünscht ist.
- Jeder Drive-Import überschreibt `index.html` im Ziel-Repository. Der PR-Branch heißt `drive-import-<fileId>`; die Repository-Workflow-Regel erlaubt automatische Merges nur für genau diesen Präfix und `index.html`.
- Das HTML muss ein vollständiges Dokument sein und darf höchstens 1 MB groß sein.

## Mehrere Zielprojekte

Ergänze einen Eintrag in `TARGETS`, ändere aber keine vorhandenen IDs. Der erste Lauf mit einer neuen ID erzeugt eine eigene Startzeitmarke. Stelle sicher, dass der GitHub-Token Zugriff auf dieses Repository hat und im Repository die Pages- und Actions-Workflows wie in der Haupt-README beschrieben eingerichtet sind.
