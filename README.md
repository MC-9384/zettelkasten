# Zettelkasten

PWA zum schnellen Erfassen von Notizen unterwegs — kategorisieren, sammeln und wöchentlich als Markdown-Bericht ins Second Brain exportieren.

## Funktionen

- **Erfassen:** Notiz tippen, dann bei **jeder** Notiz wählen: 🗃️ Zettelkasten oder 🧠 Second Brain (nie vorbelegt).
  - 🗃️ Zettelkasten: 💡 Zettel (Titel als Aussage) oder 📚 Lektüre (Quellenangabe), dazu Thema und optional der Zettel, dem die Notiz hilft oder widerspricht.
  - 🧠 Second Brain: ⚡ Flüchtig oder 📁 Projekt, dazu der Bereich.
- **Notizen:** Liste aller Notizen, gruppiert nach Tag, filterbar nach Ziel, Art und Kategorie. Antippen zum Bearbeiten oder Löschen.
- **Export:** Wochenbericht (Mo–So, per ‹ › navigierbar) als MD-Datei — auf dem Handy per Teilen-Dialog, sonst als Download. Notizen werden als exportiert markiert. Die Datei kommt in `00 - Inbox` des Second Brain; die Inbox-Verarbeitung verteilt die Inhalte.
- **Mehr:** Kategorien, Projekte und Zettelkasten-Themen frei konfigurierbar (Start-Sets = die sechs Second-Brain-Bereiche + Sonstiges bzw. die Projekte aus `10 - Projekte`), JSON-Backup (Export/Import), alles lokal im Browser (localStorage, Key `zettelkasten-v1`).

## Berichtsformat

Der Wochenbericht ist zuerst nach Ziel, dann nach Art gegliedert:

- **🗃️ Zettel** → je Zettel ein ```markdown-Block, Ziel `Zettelkasten\Zettel`
- **🗃️ Literatur** → Ziel `Zettelkasten\Literatur`
- **🧠 Flüchtige Notizen** → in die Bereiche verteilen oder verwerfen
- **🧠 Projektnotizen** → Ziel `10 - Projekte\<Projekt>`

## Technik

Eine `index.html` mit allem inline, `manifest.json`, `sw.js` (Network-first mit Offline-Cache), `icon.svg`. Keine Abhängigkeiten, kein Build. Lokal starten:

```bash
python -m http.server 8648 --directory Projects/zettelkasten
```
