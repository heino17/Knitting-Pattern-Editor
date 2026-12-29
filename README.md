# 🇩🇪 Julia's Strickmuster-Editor

Ein einfacher, browserbasierter Editor zum Entwerfen von Strickmustern (Karo-/Maschenraster) – läuft komplett offline, ohne Server, ohne Installation. Einfach `strickmuster.html` im Browser öffnen und loslegen.  

Entstanden für den praktischen Einsatz beim Entwerfen von Strickmustern: Raster aufziehen, Maschen einfärben, Muster als Bild oder Datei sichern.  

**8 Sprachen: 🇩🇪 DE, 🇺🇸 US, 🇷🇺 RU, 🇪🇸 ES, 🇫🇷 FR, 🇯🇵 JP, 🇰🇷 KR, 🇨🇳 zh-CN - Schalter in der Menüleiste**  
Die Standard-Sprache kann in Datei [lang.js](lang.js) festgelegt werden  

## Nutzung

1. `strickmuster.html`, `strickmuster.css`, `lang.js`, `dmc_colors.js`, `edit_dmc_colors.html` und `edit_dmc_colors_lang.js` im selben Ordner speichern.  
2. `strickmuster.html` per Doppelklick im Browser öffnen.  
3. Fertig – alles läuft lokal im Browser, es wird nichts an einen Server übertragen.  

## Funktionen

**Raster**
- Frei einstellbares Raster von 50 bis 200 Reihen bzw. Maschen  
- Einstellbare Zellgröße (Zoomstufe), auch per Strg/Cmd + Mausrad direkt über dem Raster – während Strg/Cmd gedrückt gehalten wird, zeigt der Mauszeiger eine Lupe  
- Zeilen-/Spaltenzahlen an allen vier Seiten (jede 10.), ein-/ausblendbar  
- Gitterlinien komplett ein-/ausblendbar, jede 10. Linie optional hervorgehoben  
- **Hintergrundbild**: eigenes Foto oder eine Vorlage hinter das komplette Raster legen (🖼️-Knopf im Header) – wächst/schrumpft beim Zoomen mit dem Raster mit, leere Maschen bleiben transparent, damit das Bild durchscheint; Position per X/Y-Verschiebung (px) im Menü feinjustierbar; wird eingebettet gespeichert und ist auch im PNG-Export enthalten, aber bewusst nicht Teil von Undo/Redo
- **Farb-Highlight-Overlay (Rasterbereich)**: Fähnchen oben rechts im Zeichenbereich öffnet ein Panel mit den aktuell sichtbaren Palettenfarben in zwei Spalten (DMC-Nummer + Kachel); Farbe gedrückt halten hebt alle passenden, bemalten Maschen im Raster hervor und zeigt die Anzahl an.
- **Einstellbare Zell-Hintergrundfarbe**: Hintergrundfarbe für noch nicht bemalte Maschen frei wählbar (Sektion „Farbe", Startwert `#f7f5f0`), wird dauerhaft gemerkt. So bleibt eine bewusst mit Weiß gefärbte Masche klar von einer leeren, unbemalten Masche unterscheidbar – beide sehen sonst identisch aus

**Werkzeuge**
- **Stift**: einzelne Maschen anklicken oder durch Ziehen mehrere am Stück einfärben  
- **Halbzelle `\` und `/`**: eine Zelle diagonal von links oben nach rechts unten (`\`) oder von rechts oben nach links unten (`/`) teilen und jede Dreieckshälfte separat einfärben (inkl. Pipette, Farbe austauschen, Paletten-Highlight, Rückgängig/Wiederherstellen, Speichern/Laden und PNG-Export)  
- **Bereich**: rechteckigen Bereich aufziehen und auf einmal füllen  
- **Ausschnitt (in der Raster-Sektion)**: Bereich markieren, per `Strg+C` / `Strg+V` kopieren und in ein anderes (auch kleineres) Raster einfügen (inkl. Halbzellen, leere Maschen überschreiben), oder direkt **als neues Raster** zuschneiden bzw. **als Datei speichern**  
- **Pipette**: Farbe aus dem Muster aufnehmen (z. B. aus einem importierten Foto) und als aktuelle Farbe übernehmen  
- Passende Mauszeiger für Stift und Pipette  
- Radiergummi zum gezielten Löschen einzelner Maschen oder Bereiche  
- **Kompakte Werkzeugzeile im Header**: Stift, Bereich, Pipette, Radiergummi, Rückgängig und Wiederherstellen zusätzlich als kleine Buttons im Kopfbereich – erscheinen automatisch, sobald die Seitenleiste eingeklappt ist, und bleiben so auch ohne geöffnete Seitenleiste erreichbar  
- Zuletzt verwendete Farben als Schnellzugriff  
- **Farbe austauschen**: eine bestimmte Farbe im gesamten Muster gegen eine andere ersetzen (oder komplett löschen), inkl. Pipette zur Auswahl der alten Farbe direkt im Raster  

**Bild-Import**
- Foto importieren, wird automatisch auf das aktuelle Raster gestreckt und in Pixelfarben umgesetzt (echtes Downsampling per Blockmittelung)  
- **Farbstufen-Reduktion**: Farbtiefe optional auf wenige, klar unterscheidbare Stufen je Kanal begrenzen (Regler) – ergibt ein gröberes, blockigeres Ergebnis statt vieler feiner Zwischentöne  
- **Auf Farbtabelle einrasten**: jede Masche kann statt einer frei berechneten Farbe automatisch die ähnlichste Farbe aus der eigenen Farbtabelle bekommen – ideal, um ein Muster nur mit tatsächlich vorhandenen Wollfarben umzusetzen; beide Optionen sind kombinierbar  
- **Auf DMC-Farbtabelle einrasten**: alternativ kann jede Masche stattdessen die ähnlichste Farbe aus der mitgelieferten DMC-Garnfarbtabelle bekommen (schließt sich mit „Auf Farbtabelle einrasten" gegenseitig aus). DMC ist eine seit 1746 im französischen Mulhouse ansässige Garn-Manufaktur ([dmc.com](https://www.dmc.com)); die Farbtabelle lässt sich online z. B. unter [threadcolors.com](https://threadcolors.com) einsehen. Einzelne DMC-Farben lassen sich über das separate Werkzeug `edit_dmc_colors.html` (✏️-Knopf neben der Checkbox) bequem (de)aktivieren (inkl. Mehrfachsuche z. B. nach `964,3851,518`) – praktisch, wenn ein bestimmtes Garn gerade nicht vorrätig ist  

**Rückgängig / Wiederherstellen**
- Vollständiger Undo/Redo-Verlauf (bis zu 30 Schritte), per Button oder Tastenkombination (Strg+Z / Strg+Umschalt+Z bzw. Strg+Y)  

**Speichern & Exportieren**
- Export als PNG-Bild (inkl. Zeilen-/Spaltenzahlen und Gitterlinien, je nach Ansichtseinstellung)  
- **Palette im PNG** (Checkbox „Palette drucken“ in der Sektion „Ansicht“): links neben dem Raster wird eine Farbkarte der im Muster tatsächlich verwendeten Farben mitgezeichnet – Farbkachel und DMC-Nummer, automatisch in mehrere Spalten aufgeteilt. Ohne bemalte Maschen bleibt der Export unverändert  
- Export/Import als JSON-Datei, um Muster zu sichern oder weiterzugeben  
- 💾/📂-Buttons im Header für schnellen Zugriff auf „Muster speichern"/„Muster laden", ohne die Seitenleiste öffnen zu müssen  
- Warnhinweis beim versehentlichen Neuladen oder Verlassen der Seite, solange ungespeicherte Änderungen vorliegen  

**Notizzettel**
- Frei platzierbare, gelbe Klebezettel auf dem Raster, mit editierbarem Text – unabhängig vom Muster-System  
- Neuer Toolbar-Button 📝 im Header (in beiden Header-Zuständen sichtbar) legt einen neuen Zettel in der Mitte des sichtbaren Bereichs an und springt direkt in den Text  
- **Verschieben**: am oberen Streifen (Ziehgriff) anfassen, damit Klicks in den Text nicht versehentlich als Drag zählen  
- **Text**: direkt reinklicken und tippen  
- **Größe ändern**: Eck-Griff unten rechts ziehen, Zettel wächst/schrumpft von der Mitte aus  
- **Löschen**: kleiner "×"-Knopf am Griff, oder Mehrfachauswahl (Shift-Klick auf den Griff mehrerer Zettel) + Entf-Taste  
- Vollständig in Undo/Redo integriert (Verschieben, Resize, Text, Löschen, Styling zählen jeweils als ein Schritt; Text und Styling erst beim Verlassen des Feldes/Reglers, nicht bei jedem Tastendruck)  
- **Styling pro Zettel** (🎨-Knopf öffnet ein Popover): Hintergrundfarbe (Rahmenton wird automatisch als dunklerer Farbton abgeleitet), Textfarbe, Schriftgröße (10–36px); Änderungen wirken sofort live  
- Position, Größe, Text und Styling jedes Zettels werden mit in die `.json` gespeichert; ältere Muster ohne Notizen laden weiterhin problemlos (Defaults: gelb `#fff6a8`, bräunlicher Text `#5c4a1e`, 11px)  

**Farbtabelle (dauerhafte 7x7-Palette)**
- Eigener, dauerhafter Farbspeicher – getrennt von der flüchtigen "Zuletzt verwendete Farben"-Liste  
- Sitzt in der Sidebar als eigene Gruppe ("Farbtabelle") und zusätzlich als kompakter Streifen im Header  
- **Befüllen**: Pipette-Knopf "Aus Raster aufnehmen" + Klick auf eine Masche, oder manuell per Farbwähler + "Zur Farbtabelle hinzufügen"; wächst dynamisch bis maximal 49 Farben; auch die Farbe Weiß kann aufgenommen werden  
- **Nutzen**: Klick auf eine Farbe aktiviert sie sofort im Stift; kleines "×" (beim Hover) entfernt eine Farbe aus der Sidebar-Tabelle  
- **Sortieren**: Farbfelder per Ziehen frei in die gewünschte Reihenfolge bringen (Maus oder Touch), wirkt sich gleichzeitig auf Sidebar- und Header-Ansicht aus
- **Automatisch in DMC-Reihenfolge**: "Alle Rasterfarben übernehmen" sortiert die neuen Farben – und danach die gesamte Farbtabelle – in der Reihenfolge aus `dmc_colors.js` (nur die Position zählt, `active: true/false` ist dafür egal). Farben, die nicht in der DMC-Tabelle stehen, landen am Ende in ihrer bisherigen Reihenfolge. Manuelles Umsortieren per Ziehen bleibt möglich, bis zum nächsten Übernehmen der Rasterfarben  
- **Speichern/Laden**: eigene `Farbtabelle.json` exportier- und importierbar (unabhängig vom Muster), zusätzlich automatische Sicherung im Browser (localStorage)  
- Bewusst **nicht** Teil von Undo/Redo oder der Muster-`.json` – bleibt musterunabhängig über mehrere Muster hinweg erhalten  
- **Export** der aktuellen Farbtabelle als DMC-Namensliste, der, oder der ähnlichsten Farben unter den DMC-Farben  
  -  Kopieren der DMC-Namensliste in die Zwischenablage, speichern als .txt oder einer farbigen, sortierbaren .html-seite  

**Bedienoberfläche**
- Sprachwahl-Dropdown im Kopfbereich  
- Ein- und ausklappbare Seitenleiste sowie Kopfbereich für mehr Platz auf kleinen Bildschirmen  
- Beim ersten Öffnen ist zunächst nur die Sektion „Farbtabelle" aufgeklappt, alle anderen Sidebar-Sektionen starten eingeklappt für einen übersichtlicheren Einstieg; einmal individuell angepasste Auf-/Zuklapp-Einstellungen werden weiterhin gemerkt  
- Responsives Layout, funktioniert auch auf schmaleren Fenstern/Tablets  
- **Update-Suche (nur auf Wunsch)**: Ein Klick auf "heino17" im Footer öffnet ein kleines Fenster; erst der Knopf "Nach Updates suchen" darin kontaktiert GitHub und vergleicht die Version – automatisch oder offline passiert nichts. Liegt eine neuere Version vor, zeigt das Fenster eine kurze Aktualisierungs-Anleitung mit Link zur GitHub-Tags-Seite (dort die ZIP herunterladen und die vorhandenen Dateien damit überschreiben, die eigene `dmc_colors.js` behalten)  

## Technik

Reines HTML, CSS und JavaScript (Vanilla JS, keine Frameworks oder Build-Tools nötig). Sechs Dateien:  

- `strickmuster.html` – Struktur und Logik  
- `strickmuster.css` – Gestaltung  
- `lang.js` - Sprachendatei  
- `dmc_colors.js` – DMC-Garnfarbtabelle (Quelle für „Auf DMC-Farbtabelle einrasten")  
- `edit_dmc_colors.html` – separates, unverlinktes Werkzeug zum bequemen (De-)Aktivieren einzelner DMC-Farben  
- `edit_dmc_colors_lang.js` – eigene Sprachendatei für `edit_dmc_colors.html`  

## Lizenz

Dieses Projekt steht unter der [GNU General Public License v3.0](LICENSE). Der Quellcode darf frei verwendet, verändert und weitergegeben werden – Weiterentwicklungen müssen ebenfalls unter der GPLv3 offen bleiben.  

Copyright (C) 2026 heino17 https://github.com/heino17/Knitting-Pattern-Editor


---


# 🇺🇸 Julia's Knitting Pattern Editor

A simple, browser‑based editor for designing knitting patterns (grid/stitch charts) – runs completely offline, with no server and no installation required. Just open `strickmuster.html` in your browser and start working.  

Created for practical use when designing knitting patterns: set up a grid, color stitches, and save your pattern as an image or file.  

**8 languages: 🇩🇪 DE, 🇺🇸 US, 🇷🇺 RU, 🇪🇸 ES, 🇫🇷 FR, 🇯🇵 JP, 🇰🇷 KR, 🇨🇳 zh-CN - Switch in menu bar**  
The default language can be set in the [lang.js](lang.js) file  

## **Usage**

1. Save `strickmuster.html`, `strickmuster.css`, `lang.js`, `dmc_colors.js`, `edit_dmc_colors.html` and `edit_dmc_colors_lang.js` in the same folder.  
2. Open `strickmuster.html` in your browser via double‑click.  
3. Done – everything runs locally in the browser, nothing is transmitted to any server.

## **Features**

### **Grid**
- Freely adjustable grid from 50 to 200 rows/stitches  
- Adjustable cell size (zoom level), also via Ctrl/Cmd + mouse wheel directly over the grid – while Ctrl/Cmd is held down, the cursor turns into a magnifying glass  
- Row/column numbers on all four sides (every 10th), toggleable  
- Grid lines fully toggleable, every 10th line optionally highlighted  
- **Background image**: place your own photo or a reference image behind the entire grid (🖼️ button in the header) – grows/shrinks together with the grid when zooming, empty stitches stay transparent so the image shows through; fine-tune position with X/Y offset (px) in the menu; saved embedded and included in the PNG export, but deliberately not part of undo/redo
- **Color highlight overlay (board area)**: a flag button at the top right of the board opens a panel with the currently visible palette colors in two columns (DMC number + swatch); hold a color to highlight all matching painted stitches in the grid and show the count.
- **Adjustable cell background color**: freely pick the background color for not-yet-painted stitches (in the "Color" section, default `#f7f5f0`), remembered permanently. Keeps a stitch deliberately painted white clearly distinguishable from an empty, unpainted one – otherwise the two would look identical

### **Tools**
- **Pen**: click individual stitches or drag to color multiple at once  
- **Half cell `\` and `/`**: split a cell diagonally from top-left to bottom-right (`\`) or top-right to bottom-left (`/`) and color each triangle separately (including eyedropper, replace color, palette highlight, undo/redo, save/load, and PNG export)  
- **Area**: draw a rectangular selection and fill it in one step  
- **Selection (in the Grid section)**: select an area, copy/paste it into another (even smaller) grid via `Ctrl+C` / `Ctrl+V` (including half cells, empty stitches overwrite), or directly crop it **as a new grid** or **save it as a file**  
- **Eyedropper**: pick a color from the pattern (e.g., from an imported photo) and set it as the current color  
- Matching mouse cursors for pen and eyedropper  
- Eraser for targeted removal of individual stitches or areas  
- **Compact toolbar row in the header**: pen, area, eyedropper, eraser, undo, and redo also available as small buttons in the header – appear automatically once the sidebar is collapsed, keeping them reachable without opening the sidebar  
- Recently used colors for quick access  
- **Replace color**: swap one specific color throughout the whole pattern for another (or clear it entirely), with an eyedropper to pick the old color directly from the grid  

### **Image Import**
- Import a photo; it is automatically stretched to the current grid and converted into pixel colors (true downsampling via block averaging)  
- **Color level reduction**: optionally limit the color depth to a few clearly distinct levels per channel (slider) – gives a coarser, blockier result instead of many fine in-between tones  
- **Snap to color table**: each stitch can automatically get the closest match from your own color table instead of a freely computed color – great for working only with yarn colors you actually have; both options can be combined  
- **Snap to DMC color table**: alternatively, each stitch can get the closest match from the built-in DMC thread color table instead (mutually exclusive with "Snap to color table"). DMC is a yarn manufacturer based in Mulhouse, France, since 1746 ([dmc.com](https://www.dmc.com)); the color table can be viewed online e.g. at [threadcolors.com](https://threadcolors.com). Individual DMC colors can be conveniently activated/deactivated with the separate `edit_dmc_colors.html` tool (✏️ button next to the checkbox), with multi-search (e.g. `964,3851,518`) – handy when a particular yarn isn't currently in stock  

### **Undo / Redo**
- Full undo/redo history (up to 30 steps), via button or keyboard shortcuts (Ctrl+Z / Ctrl+Shift+Z or Ctrl+Y)  

### **Saving & Export**
- Export as PNG image (including row/column numbers and grid lines, depending on view settings)  
- **Palette in the PNG** (“Print palette” checkbox in the “View” section): a color card of the colors actually used in the pattern is drawn to the left of the grid – swatch plus DMC number, split into multiple columns automatically. Without painted stitches the export stays unchanged  
- Export/import as JSON file to save or share patterns  
- 💾/📂 buttons in the header for quick access to "save pattern"/"load pattern" without opening the sidebar  
- Warning when accidentally reloading or leaving the page while unsaved changes exist  

### **Sticky Notes**
- Freely placeable, yellow sticky notes on the grid, with editable text – independent of the pattern system  
- New 📝 toolbar button in the header (visible in both header states) creates a new note in the center of the visible area and jumps straight into the text  
- **Move**: grab the strip at the top (drag handle), so clicks in the text aren't accidentally counted as a drag  
- **Text**: click directly into it and type  
- **Resize**: drag the corner handle at the bottom right, the note grows/shrinks from its center  
- **Delete**: small "×" button on the handle, or multi-select (Shift-click the handle of several notes) + Delete key  
- Fully integrated into undo/redo (move, resize, text, delete, and styling each count as one step; text and styling are only committed when leaving the field/slider, not on every keystroke)  
- **Per-note styling** (🎨 button opens a popover): background color (border tone is automatically derived as a darker shade), text color, font size (10–36px); changes apply live immediately  
- Position, size, text, and styling of each note are saved in the `.json` file; older patterns without notes continue to load without issues (defaults: yellow `#fff6a8`, brownish text `#5c4a1e`, 11px)  

### **Color Table (persistent 7x7-slot palette)**
- A dedicated, persistent color store – separate from the transient "recently used colors" list  
- Sits in the sidebar as its own group ("Color Table") and additionally as a compact strip in the header  
- **Filling it**: eyedropper button "Pick from grid" + click a stitch, or manually via the color picker + "Add to color table"; grows dynamically up to a maximum of 49 colors; white can be added too  
- **Using it**: clicking a color in the sidebar palette or header strip activates it immediately in the pen tool; a small "×" (shown on hover) removes a single color from the sidebar table  
- **Reordering**: drag color swatches freely into the order you want (mouse or touch), reflected simultaneously in both the sidebar and header view
- **Automatically in DMC order**: "Add all grid colors" sorts the new colors – and then the whole palette – into the order from `dmc_colors.js` (only the position counts, `active: true/false` does not matter here). Colors that are not in the DMC table end up at the end in their previous order. Manually reordering by dragging remains possible until the next time grid colors are added  
- **Save/Load**: a dedicated `Farbtabelle.json` file can be exported and imported (independent of the pattern), and the palette is also automatically preserved in the browser (localStorage)  
- Deliberately **not** part of undo/redo or the pattern `.json` – it's a pattern-independent, personal collection that stays consistent across multiple patterns  
- **Export** the current color chart as a list of DMC names, or the most similar colors among the DMC colors  
  - Copy the DMC name list to the clipboard, save it as a .txt file, or as a colored, sortable .html page  

### **User Interface**
- Language selection dropdown in header  
- Collapsible sidebar and header area for more space on small screens  
- On first launch, only the "Color Table" section starts expanded; all other sidebar sections start collapsed for a cleaner starting point; once you customize the expand/collapse state yourself, your choice is remembered  
- Responsive layout, works well on narrow windows/tablets  
- **Update check (on request only)**: clicking "heino17" in the footer opens a small dialog; only clicking "Check for updates" there contacts GitHub and compares the version – nothing happens automatically or while offline. If a newer version exists, the dialog shows short update instructions with a link to the GitHub tags page (download the ZIP there and overwrite the existing files, keeping your own `dmc_colors.js`)  

## **Technology**

Pure HTML, CSS, and JavaScript (vanilla JS, no frameworks or build tools required). Six files:

- `strickmuster.html` – structure and logic  
- `strickmuster.css` – styling  
- `lang.js` - languages file  
- `dmc_colors.js` – DMC thread color table (source for "Snap to DMC color table")  
- `edit_dmc_colors.html` – separate, deliberately unlinked tool for conveniently activating/deactivating individual DMC colors  
- `edit_dmc_colors_lang.js` – dedicated languages file for `edit_dmc_colors.html`  

## **License**

This project is licensed under the GNU General Public License v3.0. The source code may be freely used, modified, and distributed - any derivative works must also remain open under the GPLv3.

Copyright (C) 2026 heino17 https://github.com/heino17/Knitting-Pattern-Editor
