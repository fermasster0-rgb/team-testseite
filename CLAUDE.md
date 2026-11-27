# Team-Testseite – Regeln für Claude

Dieses Projekt wird von **zwei Personen** gleichzeitig bearbeitet, jede mit
ihrem eigenen Claude Code: Ferdinand (Windows-PC) und sein Freund (MacBook).
Der gemeinsame Stand liegt auf GitHub. Diese Datei lesen beide Claudes.

## Sprache
- Antworten auf Deutsch, einfach erklärt. Beide programmieren nicht selbst.

## Ablauf bei JEDER Sitzung
1. **Vor dem Arbeiten:** `git pull`, um den neuesten Stand zu holen. Kurz
   sagen, was der andere seit dem letzten Mal geändert hat (`git log`).
2. **Arbeiten:** nur das Verlangte ändern.
3. **Danach:** committen mit einer kurzen deutschen Beschreibung, was geändert
   wurde, dann `git push`. Wenn der Push abgelehnt wird: zuerst `git pull`,
   Konflikte lösen, dann erneut pushen. Nie `--force` verwenden.

## Wer macht was
- Bereich `#ferdinand` in `index.html` → Ferdinand
- Bereich `#freund` in `index.html` → der Freund
- Gemeinsame Dateien (`style.css`, diese Datei): vorher kurz absprechen.

## Online
- Die Seite läuft über GitHub Pages und aktualisiert sich ~1 Minute nach
  jedem Push automatisch: https://fermasster0-rgb.github.io/team-testseite/

## Tabu
- Keine Passwörter, API-Schlüssel oder `.env`-Dateien committen.
- Das Repo ist öffentlich – nichts Privates hineinlegen.
