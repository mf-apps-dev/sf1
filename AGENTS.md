# AGENTS.md — Arbeitsweise & Konventionen

Nur gültige Regeln. Aktueller Stand und offene Punkte: `STATUS.md`. Erledigtes gehört
in die Commit-Texte, nicht hierher.

## Ziel
Selbstrechnender SF1e-Bogen (deutsche Ausgabe) als offline-fähige PWA, in Umfang und
Bedienung auf Augenhöhe mit dem PF1e-Bogen (`pf1`, Schwesterprojekt).

## Eigener Rechenkern
Die Engine ist bewusst getrennt vom Schwesterprojekt, weil Kernmechaniken abweichen:
- zwei Rüstungsklassen (EAC gegen Energie, KAC gegen Kinetik)
- drei Pools: Ausdauer-, Treffer- und Reservepunkte
- Attributssteigerung auf 4 Attribute alle 5 Stufen (+1 ab Wert 17, sonst +2)
- Gegenstandsstufen, Computer, Augmentierungen, Servorüstungen mit eigener Bewegungsrate
- keine Schilde als RK-Quelle, kein KMB/KMV, Zauberklassen wirken spontan
Regeln nie ungeprüft vom Schwesterprojekt übernehmen, immer erst im Regelwerk nachlesen.

## Regel-Autorität
- Quelle ist das Regelwerk-PDF (530 Seiten, nur lokal, gitignored).
- Regeldaten **nie aus dem Gedächtnis** schreiben. Unsichere Stellen in den JSON-Dateien mit
  `"unsicher": true` und Kommentar markieren, nicht raten.
- Es gibt keine fertigen Referenzwerte. Formeln gegen die Rechenbeispiele im Buch und von
  Hand prüfen, Seitenzahl notieren.
- Text holen: `pdftotext -layout -f <von> -l <bis> <PDF> -`. Bei zweispaltigem Satz sind
  Tabellen verlässlicher als Fließtext. Rohtexte liegen in `extraction/` (nur lokal).

| Kapitel | Seite | Kapitel | Seite |
|---|---|---|---|
| 2 Charaktererschaffung | 12 | 7 Ausrüstung | 164 |
| 3 Völker | 38 | 8 Taktische Regeln | 236 |
| 4 Klassen | 56 | 9 Raumschiffe | 288 |
| 5 Fertigkeiten | 130 | 10 Magie und Zauber | 328 |
| 6 Talente | 150 | | |

## Technik
- React + Vite + vite-plugin-pwa in `app/`. Kein Server, kein Login.
- Engine (`app/src/engine/`) ist reines JS ohne UI-Bezug. `characterStats.js` ist die
  einzige Stelle, die alle Kennwerte zusammenführt; alle Tabs lesen von dort.
- `registerHomebrew()` läuft synchron beim Rendern, nicht in `useEffect`, sonst lesen
  Kind-Komponenten veraltete Listen.
- Charaktere liegen in localStorage (`sf1_*`, SL-Profil mit Zusatz `_gm`), optional als
  Backup in einem privaten GitHub-Gist. **Schlüssel und Gist-Dateinamen
  (`sf1-bogen.json`, `sf1-bogen-gm.json`) nicht umbenennen**, sonst werden bestehende
  Daten nicht mehr gefunden.

## Testen
- Lokal: `.claude/launch.json` → `sf1-dev` (Port 5173).
- Nur Testdaten verwenden und im Test **kein** Gist-Backup verbinden.
- Layout vor „fertig“ hoch und quer prüfen, auch in Schriftgröße XL
  (`~/.claude/tools/ios-preview/shoot.js`).
- Den Druck-Knopf im automatisierten Browser nicht anklicken, der Systemdialog blockiert ihn.

## Deploy
- Nach abgeschlossener, getesteter Arbeit selbstständig committen und pushen:
  `./deploy "Beschreibung"`. GitHub Actions veröffentlicht `main`.
- Zerstörende Git-Befehle (`push --force`, `reset --hard`) nur nach Rückfrage.
- Der Build-Pfad steht in `app/vite.config.js` (`base`, `start_url`) und muss dem
  Repo-Namen entsprechen.

## Öffentliches Repo (Pflicht)
- Der Systemname und das deutsche Wort für „Figuren-Datenblatt“ dürfen nirgends vorkommen
  (Code, Kommentare, Doku, Dateinamen, Commit-Texte). Stattdessen „SF1e“, „PF1e“, „Bogen“.
  Pre-Commit-Hook und CI prüfen das. Je Klon einmal: `git config core.hooksPath .githooks`
- Keine echten Namen, E-Mail-Adressen, Firmennamen oder absoluten lokalen Pfade. Commits
  laufen auf den Kontonamen mit GitHubs noreply-Adresse.
- Push nur über den SSH-Alias `github.com-private`, nie über ein anderes Konto. Kein
  `gh auth switch`, keine neuen SSH-Schlüssel ohne ausdrückliche Zustimmung.
- `robots.txt` und `noindex` halten die Seite aus Suchmaschinen heraus.
