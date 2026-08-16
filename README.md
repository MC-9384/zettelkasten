# Zettelkasten

PWA zum schnellen Erfassen von Notizen unterwegs — kategorisieren, sammeln und wöchentlich als Markdown-Bericht ins Second Brain exportieren.

## Funktionen

- **Erfassen:** Notiz tippen, Art + Kategorie antippen, speichern — minimale Reibung. Die zuletzt genutzte Kategorie bleibt vorausgewählt.
- **Notizarten** (nach Luhmann/Ahrens): ⚡ Flüchtig (Standard, keine Zusatzfelder), 📁 Projekt (mit Projektauswahl), 💡 Idee (dauerhaft, mit Pflicht-Titel), 📚 Lektüre (dauerhaft, mit Quellenangabe: Titel, Autor, Jahr, Stelle — die letzte Quelle bleibt vorbelegt). Felder erscheinen nur je nach gewählter Art.
- **Notizen:** Liste aller Notizen, gruppiert nach Tag, filterbar nach Kategorie. Antippen zum Bearbeiten oder Löschen.
- **Export:** Wochenbericht (Mo–So, per ‹ › navigierbar) als MD-Datei — auf dem Handy per Teilen-Dialog, sonst als Download. Notizen werden als exportiert markiert. Die Datei kommt in `00 - Inbox` des Second Brain; die Inbox-Verarbeitung verteilt die Inhalte.
- **Mehr:** Kategorien und Projekte frei konfigurierbar (Start-Sets = die sechs Second-Brain-Bereiche + Sonstiges bzw. die Projekte aus `10 - Projekte`), JSON-Backup (Export/Import), alles lokal im Browser (localStorage, Key `zettelkasten-v1`).

## Berichtsformat

Der Wochenbericht ist nach Notizart gegliedert und nennt je Abschnitt das Ziel im PARA-System:

- **⚡ Flüchtige Notizen** → bei der Inbox-Verarbeitung verteilen oder verwerfen
- **📁 Projektnotizen** → nach Projekt gruppiert, Ziel `10 - Projekte\<Projekt>`
- **💡 Permanente Notizen (Ideen)** → je Idee ein fertiger ```markdown-Block mit YAML-Frontmatter (titel, datum, typ, bereich, tags) — direkt als atomare Datei in `20 - Bereiche` übernehmbar
- **📚 Literaturnotizen** → je Notiz ein Block im Format von `99 - Vorlagen\Vorlage-Literatur.md` (autor, jahr, stelle), Ziel `30 - Ressourcen`

## Technik

Eine `index.html` mit allem inline, `manifest.json`, `sw.js` (Network-first mit Offline-Cache), `icon.svg`. Keine Abhängigkeiten, kein Build. Lokal starten:

```bash
python -m http.server 8648 --directory Projects/zettelkasten
```
