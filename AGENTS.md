# AGENTS.md

Hinweise für KI-Coding-Agenten, die in diesem Repository arbeiten.
Kurz halten: Diese Datei beschreibt Konventionen, nicht die Funktionsweise der App
(die steht in [README.md](README.md)).

## Projekt in einem Satz

Julia's Strickmuster-Editor: ein reiner Browser-Editor für Strickmuster, der komplett
offline per Doppelklick auf `strickmuster.html` läuft – kein Build, kein Server,
keine Abhängigkeiten, keine Installation.

## Technische Leitplanken

- **Kein Build-Schritt, kein Bundler, keine npm-Pakete.** HTML, CSS und JS werden
  direkt ausgeliefert. Neue Bibliotheken nur nach ausdrücklicher Rückfrage.
- **Alles muss per `file://` funktionieren.** Kein `fetch()` für lokale Daten
  (CORS-Blockade in vielen Browsern) – Daten gehören in `<script src="...">`-Dateien.
- Die App-Logik liegt als Inline-`<script>` in `strickmuster.html`; Styling in
  `strickmuster.css`. Bitte im vorhandenen Stil und mit den bestehenden
  CSS-Variablen (`--wine`, `--paper`, `--line`, …) arbeiten.
- Bestehende Muster-`.json`-Dateien müssen weiterhin ladbar bleiben. Neue
  gespeicherte Felder immer optional mit Defaults einlesen.

## Mehrsprachigkeit (wichtig)

- 8 Sprachen: `de, en, ru, es, fr, ja, ko, zh_CN` (siehe `I18N_AVAILABLE` in `lang.js`).
- **Jeder neue UI-Text braucht einen Key in allen 8 Sprachblöcken in `lang.js`** –
  nicht nur in `de`. Fehlt ein Key, fällt die Anzeige auf Deutsch zurück.
- Im HTML `data-i18n` / `data-i18n-title` / `data-i18n-aria-label` verwenden,
  nicht hartkodierte deutsche Texte.
- `edit_dmc_colors_lang.js` gilt analog für das separate DMC-Werkzeug.
- `README.md` ist zweisprachig (deutscher Block zuerst, englischer Block danach).
  Inhaltliche Änderungen an Funktionen in beiden Blöcken ergänzen.

## Versionierung

- `APP_VERSION` in `strickmuster.html` (nahe Zeile 464) bei jeder inhaltlichen
  Änderung nach SemVer hochzählen: Bugfix → Patch, neue Funktion → Minor.
- Die Version erscheint im Footer und sollte zum tatsächlichen Stand passen.

## Commits

- **Commit-Nachrichten auf Englisch, Conventional Commits:**
  `feat:`, `fix:`, `docs:`, `refactor:`, `perf:`, `test:`, `build:`, `chore:`.
  Beispiel: `feat: draw used-color legend in PNG export`
- Kleine, thematisch geschlossene Commits pro abgeschlossenem Schritt.
- **Nur die Dateien stagen, die zur Änderung gehören** (`git add <pfad>`),
  kein pauschales `git add -A`.
- **`dmc_colors.js` nicht committen**, solange nicht ausdrücklich gewünscht:
  Der Inhalt ändert sich während Tests (aktive/inaktive DMC-Farben) und ist
  Testzustand, keine Produktänderung.
- **Nicht pushen ohne ausdrückliche Bestätigung.** Committen ist in Ordnung,
  `git push` nur nach Rückfrage.

## Prüfen vor dem Abschluss

- Syntax-Check des Inline-Skripts (z. B. extrahieren und `node --check`) und
  von `lang.js`.
- Für UI-/Export-Änderungen nach Möglichkeit im Browser gegenprüfen
  (PNG-Export, Sprachwechsel, Laden einer bestehenden Musterdatei).
- Wenn etwas nicht geprüft werden konnte, das offen benennen statt zu behaupten,
  es funktioniere.
