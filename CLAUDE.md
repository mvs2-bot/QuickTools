# CLAUDE.md – QuickTools

Urlaubs-Quick-Tools für 197 Länder (Phrasen, Währungsrechner, GPS, Sonnenzeiten, Notfall-Infos) als eine GitHub Page unter `/QuickTools/`, jedes Land einzeln als App installierbar und offline nutzbar.
Kein Build, kein npm, kein Login: reines HTML/CSS/JS. Ausführlich: `README.md` („Was bearbeite ich wo?“).
Sprache in UI, Kommentaren und Commits: Deutsch. Ausführliche Beschreibung: `README.md`.

## Arbeitsweise
- **Git: immer direkt auf `main`** (vorher `git pull --rebase`), keine Feature-Branches, keine Pull Requests, nie Force-Push.
- Nicht das ganze Repo einlesen: per `grep -n` gezielt die betroffene Stelle öffnen.
- Vor dem Push selbst prüfen: JS-Syntax (`node --check`, Inline-Skripte), IDs/Referenzen, Hell + Dunkel, alle drei Anzeigearten.
- **Bei Änderungen an gecachten Dateien die Version in `sw.js` hochzählen** (`qt-vN-` in **allen** `sw.js` (Übersicht + jedes Land) gleich hochzählen, z. B. `sed -i "s/qt-v7-/qt-v8-/" sw.js */sw.js`).
- Bei Änderung an Architektur oder Dateistruktur diese Datei im selben Commit anpassen (max. 150 Zeilen).
- Keine Secrets. Keine Schlüssel oder privaten Daten im Repo.

## Dateien
| Datei | Inhalt |
| --- | --- |
| `shared/app.js` | Aufbau und alle Funktionen – wirkt in allen Ländern |
| `shared/style.css` | Design inkl. Farb-Variablen – wirkt in allen Ländern |
| `shared/icons.js`, `shared/i18n-en.js` | Linien-Symbole, englische Texte für alle |
| `/shared/ios-nav.js` | zentral aus `mvs2-bot.github.io/shared/` (lädt `shared/app.js`; in jedem `sw.js` unter `FILES`), keine Kopie mehr |
| `<land>/data.js`, `<land>/en.js` | Inhalte je Land (von Hand) |
| `<land>/index.html`, `manifest.json`, `sw.js`, `icon.svg`, `apple-touch-icon.png` (180 px aus `icon.svg`, randlos) | erzeugt von `tools/neues_land.py`, nicht von Hand bearbeiten. **Achtung:** die Vorlagen im Skript sind älter als die Dateien (SW ohne `qt-vN-` und ohne `/shared/ios-nav.js`, Markup älter, ohne `apple-touch-icon.png`); vor dem nächsten Lauf Skript an den Stand der Länderdateien angleichen |
| `index.html` (Wurzel) | Übersicht mit Weltkarte (erzeugt) |
| `tools/` | `neues_land.py`, `en_aufteilen.js`, Vorlage `weiterleitung.html` |

## Hinweise
- Nur 4 Dateien in `shared/` ändern Design und Funktion aller Länder; nie 197 Länder-Ordner einzeln anfassen.
- „Deine Länder“ (`#mine`) steht von Hand in `index.html`; bei einem neuen Lauf von `neues_land.py` mitnehmen.
- Reisekasse: `localStorage['qt_<slug>_trip_v1']` und `…budget_v1`; der Euro-Wert `e` wird mit dem Kurs beim Eintragen festgehalten.
- In `data.js` Texte in `'…'` ohne `'` (sonst `"…"`).

## Design
- Apple-Designsprache wie das mvs2-Dashboard: Systemschrift, Karten auf Grau, Linien-Symbole statt Emojis, Theme in `localStorage['overall-theme']`.
- Neue Farben nur als CSS-Variable (hell **und** dunkel), nicht hart im Markup. `prefers-reduced-motion` beachten.

## Anzeigearten (Handy · Tablet · Desktop)
- Umsetzung hier: Länderseiten bewusst eine Spalte (760 px, ab 1600 px 840 px und Schrift 15 px); Hover nur mit Maus, Touch-Block `(pointer: coarse)` am Ende von `shared/style.css`.
- Verbindlich für jede Änderung: `mvs2-bot.github.io/docs/ANZEIGEARTEN.md`. Handy < 768 px · Tablet = iPad Pro hoch und quer (Touch) · Desktop = MacBook (wenig Höhe) und QHD-Monitor (viel Breite, Inhalt begrenzen).
- Layout nach Breite (`768` / `1024` / `1600 px`), Bedienung nach Eingabe: `(pointer: coarse)` → Tippflächen ≥ 44 px, nichts nur per Hover; Hover-Effekte nur bei `(hover: hover) and (pointer: fine)`.
- Vor dem Push alle drei prüfen (Playwright): 390×844 · 834×1194 und 1194×834 mit Touch (iPad Pro 11″) · 1470×830 und 2560×1440.
