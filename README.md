# {{PROJECT_NAME}}

Eine browserbasierte HTML-Anwendung, veröffentlicht mit GitHub Pages.

> **Vor der ersten Nutzung:** GitHub-Vorlagen ersetzen Platzhalter nicht automatisch. Ersetze `{{PROJECT_NAME}}`, `{{REPO_NAME}}` und die Beispielwerte in `apps-script/Code.gs.template` durch deine Projektwerte.

## Projektstart

- Einstiegspunkt: `index.html` im Repository-Wurzelverzeichnis.
- Pages-Quelle: Branch `main`, Ordner `/(root)`.
- Nutzerseitige Änderungen: `CHANGELOG.md`.
- Die App kann als einzelne HTML-Datei ohne Build-Schritt betrieben werden.

## Einrichten nach „Use this template“

1. Erstelle mit **Use this template** ein neues Repository unter der passenden Organisation.
2. Ersetze Projektname und gegebenenfalls Repositoryname in `README.md`, `index.html` und den HTML-Metadaten.
3. Füge die App in `index.html` ein und pushe den ersten Stand nach `main`.
4. Aktiviere unter **Settings → Pages** die Veröffentlichung von `main` aus `/(root)`.
5. Unter **Settings → Actions → General** GitHub Actions aktivieren. Wenn GitHub die automatische Erstellung oder den Merge von PRs blockiert, **Allow GitHub Actions to create and approve pull requests** aktivieren.
6. Lege das Repository-Secret `COPILOT_GITHUB_TOKEN` an, damit die Doku-Automation README und Changelog aktualisieren kann.
7. Prüfe, dass Actions-Richtlinien `pull_request_target` für `.github/workflows/validate-pages-pr.yml` im neuen öffentlichen Repository zulassen. Einschränkungen auf Organisationsebene können zusätzliche Freigabe erfordern.
8. Für Drive-Importe: Script Properties und `TARGETS` in `apps-script/Code.gs.template` wie in [`apps-script/README.md`](apps-script/README.md) beschrieben einrichten.

Die Pages-URL lautet üblicherweise `https://{{GITHUB_OWNER}}.github.io/{{REPO_NAME}}/`.

## Automatische Dokumentation und Pages-Prüfung

Die Workflows unter `.github/workflows/` rufen wiederverwendbare Workflows aus [`organizer2012/app-workflow-templates`](https://github.com/organizer2012/app-workflow-templates) auf:

- Änderungen an `index.html` auf `main` starten die Aktualisierung von README und Changelog. Die Doku-Automation öffnet einen PR; die Validierung kann passende Doku-PRs nach erfolgreichem Build automatisch mergen.
- PRs werden mit dem GitHub-Pages-Jekyll-Builder geprüft.
- Automatisches Mergen ist auf Branch-/Dateiregeln beschränkt: `docs/auto-update-*` darf README und Changelog ändern; `drive-import-*` darf nur `index.html` ändern.

Das Secret `COPILOT_GITHUB_TOKEN` authentifiziert Copilot CLI im Doku-Workflow. Token nie in Dateien committen oder in HTML einbetten.

## Google Drive

`apps-script/Code.gs.template` ist eine kopierbare Vorlage für einen Apps-Script-Scanner mit mehreren Drive-Ordnern und Ziel-Repositories. Der Scanner benötigt die Drive-Ordner-IDs und ein separat in den Script Properties gespeichertes GitHub-Token. Die Vorlage enthält keine echten IDs oder Token.

Der Scanner sucht nach neu erstellten HTML-Dateien, nicht nach Änderungen bereits vorhandener Dateien. Siehe [`apps-script/README.md`](apps-script/README.md) für Zeitmarken, Verarbeitungsmarkierungen und sichere Token-Einrichtung.
